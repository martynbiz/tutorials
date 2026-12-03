# 06: Refactoring to Spring AI

> Written for **Spring Boot 4.1.3**, **Spring AI 2.0.3** (guide 06 onwards) and **Java 25**. See the [series README](README.md) for version notes.

## What you'll learn

- What a framework like **Spring AI** does for you: one API for many providers, the HTTP and JSON, JSON Schema generation, retries, observability, a fluent `ChatClient`, advisors and chat memory
- What it would **take away** if you used it naively: automatic tool execution walks straight past your approval gate
- The one Spring AI 2.0 fact this guide is built on: **`ChatModel.call()` never runs tools**. Running them is `ChatClient`'s job, through `ToolCallingAdvisor`
- How the `ChatModelClient` interface from guide 01 pays off: you swap the whole HTTP layer, and every fake-model test passes unchanged
- How to describe tool arguments with **`@ToolParam`** and let Spring AI generate the JSON Schema, and what the generated schema leaves out
- Why a unit test with a Mockito mock can pass while the real wiring is broken, and how a **WireMock** test against the real client catches it
- How to compare **Ollama and OpenAI** on the same evals

By the end, the agent talks to the model through Spring AI, the hand-written HTTP client, wire DTOs and JSON schemas are gone, and the loop, tools, policies and approval queue haven't changed a line.

---

## Concepts

### What a framework gives you

In guides 01 to 05 you wrote everything between the agent loop and the model yourself: the request and response records for OpenAI's chat completions format, a `RestClient` with the right HTTP version and timeout, the conversion between your `Message` types and the wire format, and a JSON Schema string for every tool. That was deliberate. You now know exactly what goes over the wire, which makes the framework much less magical.

It's also plumbing that every LLM application needs, and that someone else is happy to maintain. Spring AI offers:

| Feature | What it does | Did you use it here? |
|---|---|---|
| **Provider abstraction** | One `ChatModel` interface, with implementations for OpenAI, Ollama and many other providers (see the docs for the list) | Yes |
| **HTTP and JSON** | Requests, responses, tool-call parsing, error handling, auth headers | Yes |
| **Schema generation** | Turns a Java type into a JSON Schema for a tool's arguments | Yes |
| **Retries and timeouts** | Configured with properties rather than code | Yes (the defaults) |
| **Observability** | Micrometer observations for model calls (see the Spring AI docs for what's recorded) | Available, not covered here |
| **`ChatClient`** | A fluent API on top of `ChatModel`: `.prompt().system(…).user(…).call().content()` | No |
| **Advisors** | Interceptors around a `ChatClient` call: logging, chat memory, retrieval, tool calling | No |
| **Chat memory** | Stores and trims conversation history for you | No: guide 05's persisted conversations stay |

The first five are pure gain. The last three are where you have to be careful.

### What it would take away

Here is the agent loop you built in guide 02, in one sentence: **send the conversation, get tool calls back, decide what to do with each one, send the results, repeat.** The "decide" part is where all the safety lives: the `AUTO` / `CONFIRM` / `NEVER` policies, argument validation, the pending-action queue, stale-approval checks, rejection feedback.

The usual Spring AI tutorial does something different. You annotate a method with `@Tool`, hand the object to `ChatClient`, and Spring AI runs the whole loop itself: when the model asks for a tool, the framework calls your method, sends the result back, and only returns to you with the final text. That is convenient for a weather lookup. For `shortlist_job` it means the job is shortlisted before any person has seen the proposal. **Automatic tool execution bypasses the approval gate.**

So the question for this guide is: can you have the first five rows of that table without giving up the loop?

### `ChatModel` and `ChatClient`

Spring AI 2.0 splits the work into two layers:

- **`ChatModel`** is the low level. `chatModel.call(prompt)` sends one request and returns one response. If the prompt's options contain tools, it turns them into tool definitions for the model, and if the model asks to call some, it returns those calls in the response. **It never runs them.**
- **`ChatClient`** is the high level, built on `ChatModel`. Its calls pass through a chain of **advisors**, and one of them, **`ToolCallingAdvisor`**, is what runs tools and loops until the model stops asking.

(Earlier versions of Spring AI handled this differently, with a switch on the model options. If you read older blog posts, check which version they're about.)

That split is exactly what you need. Use `ChatModel`, and your loop keeps control of every tool call.

### The seam pays off

In guide 01 you put the model behind your own interface:

```java
public interface ChatModelClient {
    Message.Assistant chat(List<Message> messages, List<ToolSpec> tools);
}
```

Everything else talks to that interface: `AgentLoop`, `ChatService`, the daily run, and every test that uses `ScriptedChatModel`. So the refactor is **one new implementation of `ChatModelClient`**, backed by Spring AI's `ChatModel`, plus deleting the old one. Nothing above the interface changes. That's the test of a good seam: you can replace what's behind it, and the tests that run the agent with a scripted fake don't notice.

Two names clash, so watch out:

| Yours | Spring AI's | |
|---|---|---|
| `com.example.jobagent.llm.Message` | `org.springframework.ai.chat.messages.Message` | The adapter uses yours by its short name and writes Spring AI's out in full |
| `ChatModelClient` (and `ScriptedChatModel`) | `ChatModel` | Yours is the agent's view of "a model". Spring AI's is the provider client |

### How it works in real agent systems

Production agents nearly all separate **"the model asked for an action"** from **"the action ran"**, and put a policy check between the two:

- **Coding agents** ask before running a shell command or editing a file, unless the user has allowed that kind of action. The model only ever proposes the command; a harness outside the model decides.
- **Support bots** may look up an order on their own, but a refund goes to a human queue or is capped by a hard limit in code.
- **Ops agents** can read dashboards and logs freely, and need a human to approve a restart or a rollback.

Teams that adopt a framework usually keep that harness as their own code and use the framework for what's below it: talking to providers, schemas, retries, tracing. Frameworks recognise this, and most offer some way to pause before a tool runs. Whatever the framework offers, check that **"pause" can survive a restart and wait hours for a person**, as your pending-action queue does. An in-memory "are you sure?" callback isn't the same thing.

> **In other frameworks:** the two-layer split is common. LangChain4j has a low-level chat model that returns tool requests, and "AI Services" that execute `@Tool` methods for you. Python's LangChain and the OpenAI Agents SDK likewise have a plain model call and a higher-level agent runner that executes tools. The same choice applies everywhere: use the runner when every tool is safe to run unasked, and drive the loop yourself when some aren't.

---

## Steps

### 1. Add Spring AI

Spring AI publishes a **BOM** (bill of materials): one `pom` that pins the versions of all its modules, so they always match each other. Import it in `pom.xml`, and add the OpenAI starter.

Add the version to `<properties>`:

```xml
		<spring-ai.version>2.0.3</spring-ai.version>
```

Add the starter to `<dependencies>`:

```xml
		<dependency>
			<groupId>org.springframework.ai</groupId>
			<artifactId>spring-ai-starter-model-openai</artifactId>
		</dependency>
```

And add a `<dependencyManagement>` section after `</dependencies>`:

```xml
	<dependencyManagement>
		<dependencies>
			<dependency>
				<groupId>org.springframework.ai</groupId>
				<artifactId>spring-ai-bom</artifactId>
				<version>${spring-ai.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
	</dependencyManagement>
```

In IntelliJ, click the **Load Maven Changes** button that appears (or **Maven → Reload All Maven Projects**).

Why the **OpenAI** starter when you're running Ollama? For the same reason the hand-written client worked with both: Ollama serves an OpenAI-compatible API at `http://localhost:11434/v1`. One client, one set of properties, and the `openai` profile switches the base URL. (Spring AI also has a dedicated Ollama module, which talks to Ollama's own API. You don't need it here.)

Spring AI's OpenAI module is built on OpenAI's official Java SDK (`openai-java`), which brings its own HTTP client. The HTTP/1.1 workaround from guide 01 was for the JDK's client, so it goes away with the code that needed it.

### 2. Move the configuration and delete the hand-written client

Spring AI's OpenAI starter reads its settings from `spring.ai.openai.*`. Replace the `llm.*` block in `src/main/resources/application.properties`:

```properties
# The LLM, through Spring AI's OpenAI client. Defaults to a local Ollama model;
# activate the "openai" profile to switch.
spring.ai.openai.base-url=http://localhost:11434/v1
spring.ai.openai.api-key=ollama
spring.ai.openai.chat.model=qwen3:8b
spring.ai.openai.chat.temperature=0.2
# A local model can take a minute or more to answer. Retrying a slow answer only makes it slower.
spring.ai.openai.timeout=120s
spring.ai.openai.max-retries=1
# We only chat: don't create embedding, image, audio or moderation clients
spring.ai.model.embedding=none
spring.ai.model.image=none
spring.ai.model.audio.speech=none
spring.ai.model.audio.transcription=none
spring.ai.model.moderation=none
```

- `base-url` and `api-key` are **shared** by every OpenAI client the starter can create. The model and temperature are **chat** settings, so they sit under `spring.ai.openai.chat`.
- The OpenAI starter can create clients for embeddings, images, speech, transcription and moderation as well as chat. The five `spring.ai.model.…=none` lines tell it not to: you only chat, and there's no point creating clients (and checking their configuration) for APIs you never call.
- `llm.timeout=120s` becomes `spring.ai.openai.timeout=120s`. Without it you'd get the OpenAI client's default, which is tuned for OpenAI's fast servers, not a laptop running an 8B model.
- `spring.ai.openai.max-retries=1`: the client retries failed calls (3 times by default). That helps with a brief network blip, but when the "failure" is a slow answer timing out, each retry asks the model the same question again from scratch, and you wait several times as long for the same error.

`src/main/resources/application-openai.properties` becomes:

```properties
spring.ai.openai.base-url=https://api.openai.com/v1
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.model=gpt-4.1-mini
```

In `src/test/resources/application-test.yml`, replace the `llm:` block (and tidy the datasource into the same dotted style):

```yaml
spring.ai.openai:
  base-url: http://localhost:1/v1   # nothing listens here: tests must never reach a real model
  api-key: test

spring.datasource:
  url: jdbc:h2:mem:jobagent-test;DB_CLOSE_DELAY=-1
```

The dummy `api-key` means no test depends on what's in `application.properties`.

And `src/test/resources/application-eval.yml`:

```yaml
# Evals talk to a real model. Ollama by default; point these at OpenAI with environment variables.
spring.ai.openai:
  base-url: ${EVAL_LLM_BASE_URL:http://localhost:11434/v1}
  api-key: ${EVAL_LLM_API_KEY:ollama}
  chat.model: ${EVAL_LLM_MODEL:qwen3:8b}
  timeout: ${EVAL_LLM_TIMEOUT:5m}
```

YAML lets you write `spring.ai.openai:` as one key; Spring Boot treats it exactly like three nested levels. The `timeout` line keeps the longer eval timeout from guide 02, now as `spring.ai.openai.timeout`.

Now delete the code these properties replace:

- `llm/OpenAiCompatibleClient.java`
- `llm/LlmProperties.java`
- the whole `llm/wire/` package (`ChatCompletionRequest`, `ChatCompletionResponse`, `WireMessage`)
- `src/test/java/com/example/jobagent/llm/OpenAiCompatibleClientTest.java`

In IntelliJ, use **Delete…** (with **Safe delete** ticked) on each: it warns you if anything still uses them. Nothing outside these files should.

The project compiles, but there is now no bean implementing `ChatModelClient`, so any test that starts the application fails. That's the gap the next step fills.

### 3. The adapter: `SpringAiChatModelClient`

The adapter converts in both directions: your `Message`s and `ToolSpec`s into a Spring AI `Prompt`, and Spring AI's reply back into your `Message.Assistant`. Create `llm/SpringAiChatModelClient.java`:

```java
package com.example.jobagent.llm;

import org.springframework.ai.chat.messages.AssistantMessage;
import org.springframework.ai.chat.messages.SystemMessage;
import org.springframework.ai.chat.messages.ToolResponseMessage;
import org.springframework.ai.chat.messages.UserMessage;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.model.tool.ToolCallingChatOptions;
import org.springframework.ai.tool.ToolCallback;
import org.springframework.ai.tool.definition.ToolDefinition;
import org.springframework.stereotype.Component;

import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * Our {@link ChatModelClient}, implemented with Spring AI's {@link ChatModel}. Spring AI now does
 * the HTTP, the JSON and the differences between providers.
 * <p>
 * {@code ChatModel.call} only ever returns the model's tool calls; it never runs them. (Running
 * them automatically is ChatClient's job.) So our own loop, policies and approval gate stay in charge.
 */
@Component
public class SpringAiChatModelClient implements ChatModelClient {

    private final ChatModel chatModel;

    public SpringAiChatModelClient(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @Override
    public Message.Assistant chat(List<Message> messages, List<ToolSpec> tools) {
        // Start from the model's own options (its model name, temperature and type: OpenAiChatModel
        // refuses any options class but its own), and add our tools
        ToolCallingChatOptions.Builder<?> builder = chatModel.getDefaultOptions() instanceof ToolCallingChatOptions defaults
                ? defaults.mutate()
                : ToolCallingChatOptions.builder();
        var options = builder
                .toolCallbacks(tools.stream().map(DefinitionOnly::new).map(ToolCallback.class::cast).toList())
                .build();

        ChatResponse response = chatModel.call(new Prompt(toSpringAi(messages), options));

        if (response == null || response.getResult() == null) {
            throw new LlmException("The model returned no result");
        }
        AssistantMessage output = response.getResult().getOutput();
        return new Message.Assistant(output.getText(), output.getToolCalls().stream()
                .map(call -> new ToolCall(call.id(), call.name(), call.arguments()))
                .toList());
    }

    static List<org.springframework.ai.chat.messages.Message> toSpringAi(List<Message> messages) {
        // Spring AI's tool results carry the tool's name, ours don't: look it up from the call
        Map<String, String> toolNames = new HashMap<>();
        return messages.stream().<org.springframework.ai.chat.messages.Message>map(message -> switch (message) {
            case Message.System m -> new SystemMessage(m.content());
            case Message.User m -> new UserMessage(m.content());
            case Message.Assistant m -> {
                m.toolCalls().forEach(call -> toolNames.put(call.id(), call.name()));
                yield AssistantMessage.builder()
                        .content(m.content())
                        .toolCalls(m.toolCalls().stream()
                                .map(c -> new AssistantMessage.ToolCall(c.id(), "function", c.name(), c.argumentsJson()))
                                .toList())
                        .build();
            }
            case Message.ToolResult m -> ToolResponseMessage.builder()
                    .responses(List.of(new ToolResponseMessage.ToolResponse(
                            m.toolCallId(), toolNames.getOrDefault(m.toolCallId(), "unknown"), m.content())))
                    .build();
        }).toList();
    }

    /**
     * Spring AI learns about tools from ToolCallbacks. These only describe the tool: ChatModel never
     * calls them, and our ToolExecutor runs the real thing.
     */
    record DefinitionOnly(ToolSpec spec) implements ToolCallback {

        @Override
        public ToolDefinition getToolDefinition() {
            return ToolDefinition.builder()
                    .name(spec.name())
                    .description(spec.description())
                    .inputSchema(spec.parameters().toString())
                    .build();
        }

        @Override
        public String call(String toolInput) {
            throw new UnsupportedOperationException(
                    spec.name() + " is run by ToolExecutor, never by Spring AI");
        }
    }
}
```

Four things deserve a closer look.

**`DefinitionOnly` tool callbacks.** Spring AI has no "here's a tool definition, nothing more" option. It learns about tools from `ToolCallback`s: objects that both *describe* a tool (`getToolDefinition()`) and can *run* it (`call(...)`). `ChatModel` only ever reads the description. So `DefinitionOnly` wraps your `ToolSpec` and answers `call` with an exception. If anything in Spring AI ever did try to run a tool, you'd find out loudly, instead of the tool running without approval. Your `ToolExecutor` is still the only thing that runs tools.

**The tool name on tool results.** Your `Message.ToolResult` has the call's id and the result. Spring AI's `ToolResponse` also wants the tool's **name**. The OpenAI wire format doesn't need it (the id is enough), but Spring AI's type has the field, and other providers may use it. The name is already in the conversation, on the assistant message that made the call, so `toSpringAi` remembers each call's name as it passes and looks it up when the result arrives. `"unknown"` only appears if a result has no matching call, which your loop never produces.

**Starting from `getDefaultOptions().mutate()`.** The options carry the tool callbacks, but they also carry the model name and temperature from `spring.ai.openai.chat.*`. `getDefaultOptions()` returns those defaults, and `mutate()` gives you a builder pre-filled with them, of the right type. That last part matters more than it looks: `OpenAiChatModel` refuses any options class but its own. If you build options with the generic `ToolCallingChatOptions.builder()` (the `else` branch), you get a `DefaultToolCallingChatOptions`, and the real OpenAI model fails with a `ClassCastException`. The `else` branch is only there for a `ChatModel` whose defaults aren't tool-calling options at all, such as a Mockito mock.

**Messages, one-to-one.** The switch over your sealed `Message` interface has four cases and no `default`, so if you ever add a fifth kind of message, this stops compiling until you handle it. Spring AI's message types map directly onto the four roles you met in guide 01.

#### Test it with a mocked `ChatModel`

`ChatModel` is an interface, so a Mockito mock can stand in for it. Create `src/test/java/com/example/jobagent/llm/SpringAiChatModelClientTest.java`:

```java
package com.example.jobagent.llm;

import org.junit.jupiter.api.Test;
import org.mockito.ArgumentCaptor;
import org.springframework.ai.chat.messages.AssistantMessage;
import org.springframework.ai.chat.messages.ToolResponseMessage;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.model.Generation;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.model.tool.ToolCallingChatOptions;
import tools.jackson.databind.json.JsonMapper;

import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

class SpringAiChatModelClientTest {

    ChatModel chatModel = mock(ChatModel.class);
    SpringAiChatModelClient client = new SpringAiChatModelClient(chatModel);

    ToolSpec search = new ToolSpec("search_jobs", "Search for jobs",
            JsonMapper.builder().build().readTree("{\"type\":\"object\"}"));

    void modelReplies(AssistantMessage output) {
        when(chatModel.call(any(Prompt.class))).thenReturn(new ChatResponse(List.of(new Generation(output))));
    }

    @Test
    void returnsTheModelsToolCallsWithoutRunningThem() {
        modelReplies(AssistantMessage.builder()
                .toolCalls(List.of(new AssistantMessage.ToolCall("call_1", "function", "search_jobs", "{\"keywords\":\"java\"}")))
                .build());

        Message.Assistant reply = client.chat(List.of(new Message.User("Find jobs")), List.of(search));

        assertThat(reply.toolCalls()).containsExactly(new ToolCall("call_1", "search_jobs", "{\"keywords\":\"java\"}"));
    }

    @Test
    void describesOurToolsToSpringAi() {
        modelReplies(new AssistantMessage("Hi"));

        client.chat(List.of(new Message.User("Hi")), List.of(search));

        var prompt = ArgumentCaptor.forClass(Prompt.class);
        verify(chatModel).call(prompt.capture());
        var options = (ToolCallingChatOptions) prompt.getValue().getOptions();
        assertThat(options.getToolCallbacks()).singleElement().satisfies(callback -> {
            assertThat(callback.getToolDefinition().name()).isEqualTo("search_jobs");
            assertThat(callback.getToolDefinition().inputSchema()).isEqualTo("{\"type\":\"object\"}");
            assertThatThrownBy(() -> callback.call("{}")).isInstanceOf(UnsupportedOperationException.class);
        });
    }

    @Test
    void convertsEveryKindOfMessage() {
        var springAi = SpringAiChatModelClient.toSpringAi(List.of(
                new Message.System("Be helpful"),
                new Message.User("Find jobs"),
                new Message.Assistant(null, List.of(new ToolCall("call_1", "search_jobs", "{}"))),
                new Message.ToolResult("call_1", "{\"matched\":0}"),
                new Message.Assistant("Nothing found")));

        assertThat(springAi).extracting(m -> m.getMessageType().name())
                .containsExactly("SYSTEM", "USER", "ASSISTANT", "TOOL", "ASSISTANT");
        assertThat(((ToolResponseMessage) springAi.get(3)).getResponses()).singleElement()
                .isEqualTo(new ToolResponseMessage.ToolResponse("call_1", "search_jobs", "{\"matched\":0}"));
    }
}
```

- `returnsTheModelsToolCallsWithoutRunningThem`: a tool call from the model comes back as your `ToolCall`, with id, name and arguments intact.
- `describesOurToolsToSpringAi`: captures the `Prompt` the adapter sent and checks the tool definition is there with your schema, and that the callback refuses to run.
- `convertsEveryKindOfMessage`: all four message kinds convert, in order, and the tool result picks up the name `search_jobs` from the call before it.

These are fast and precise. They're also not enough, as the next step shows.

### 4. Test the real wiring with WireMock

Look again at the `else` branch in step 3. A Mockito mock returns `null` from `getDefaultOptions()`, so the unit test always takes that branch: generic `ToolCallingChatOptions`. When the adapter was first written, *both* branches built generic options, and all three tests above passed. Against the real `OpenAiChatModel`, every call failed:

```
java.lang.ClassCastException: class org.springframework.ai.model.tool.DefaultToolCallingChatOptions
cannot be cast to class org.springframework.ai.openai.OpenAiChatOptions
```

The mock only knows what you told it about `ChatModel`. The real `OpenAiChatModel` has rules the mock doesn't (here: "only my own options class"). **A mock tests your code against your beliefs about a library. Only the real library tests your beliefs.**

You already know how to test a real HTTP client without a real server: WireMock, from guide 02. This time the client under test is Spring AI's, configured by your properties, so it's a `@SpringBootTest`. Create `src/test/java/com/example/jobagent/llm/SpringAiWireTest.java`:

```java
package com.example.jobagent.llm;

import com.github.tomakehurst.wiremock.junit5.WireMockExtension;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.RegisterExtension;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import tools.jackson.databind.json.JsonMapper;

import java.util.List;

import static com.github.tomakehurst.wiremock.client.WireMock.*;
import static com.github.tomakehurst.wiremock.core.WireMockConfiguration.wireMockConfig;
import static org.assertj.core.api.Assertions.assertThat;

/**
 * The real Spring AI client against a fake OpenAI-compatible server: proves our configuration
 * produces the requests Ollama and OpenAI expect.
 */
@SpringBootTest
@ActiveProfiles("test")
class SpringAiWireTest {

    @RegisterExtension
    static WireMockExtension server = WireMockExtension.newInstance()
            .options(wireMockConfig().dynamicPort())
            .build();

    @DynamicPropertySource
    static void pointSpringAiAtWireMock(DynamicPropertyRegistry registry) {
        registry.add("spring.ai.openai.base-url", () -> server.baseUrl() + "/v1");
        registry.add("spring.ai.openai.api-key", () -> "test-key");
        registry.add("spring.ai.openai.chat.model", () -> "test-model");
    }

    @Autowired
    ChatModelClient client;

    @Test
    void sendsToolsAndReadsToolCalls() {
        server.stubFor(post("/v1/chat/completions").willReturn(okJson("""
                {
                  "id": "chatcmpl-1", "object": "chat.completion", "created": 1764000000, "model": "test-model",
                  "choices": [{
                    "index": 0,
                    "message": {
                      "role": "assistant", "content": null,
                      "tool_calls": [{
                        "id": "call_1", "type": "function",
                        "function": { "name": "search_jobs", "arguments": "{\\"keywords\\":\\"java\\"}" }
                      }]
                    },
                    "finish_reason": "tool_calls"
                  }],
                  "usage": { "prompt_tokens": 20, "completion_tokens": 6, "total_tokens": 26 }
                }
                """)));
        var schema = JsonMapper.builder().build().readTree("""
                {"type": "object", "properties": {"keywords": {"type": "string"}}, "required": ["keywords"]}""");

        Message.Assistant reply = client.chat(
                List.of(new Message.System("Be helpful"), new Message.User("Find me Java jobs")),
                List.of(new ToolSpec("search_jobs", "Search for jobs", schema)));

        assertThat(reply.toolCalls()).containsExactly(new ToolCall("call_1", "search_jobs", "{\"keywords\":\"java\"}"));
        server.verify(postRequestedFor(urlEqualTo("/v1/chat/completions"))
                .withHeader("Authorization", equalTo("Bearer test-key"))
                .withRequestBody(matchingJsonPath("$.model", equalTo("test-model")))
                .withRequestBody(matchingJsonPath("$.messages[0].role", equalTo("system")))
                .withRequestBody(matchingJsonPath("$.messages[1].content", equalTo("Find me Java jobs")))
                .withRequestBody(matchingJsonPath("$.tools[0].function.name", equalTo("search_jobs"))));
    }
}
```

- **`@RegisterExtension` with `dynamicPort()`** starts WireMock on a free port before the test class runs. In guide 02's `AdzunaJobSourceTest` you passed the WireMock URL to your own Adzuna client by hand. Here Spring AI builds its client from properties, so the URL has to get into the Spring configuration.
- **`@DynamicPropertySource`** does that, as it did for Adzuna in guide 02's evals. It adds properties whose values are only known at runtime (WireMock's port) before the application context starts, and they win over `application-test.yml`. The test also sets its own key and model name, so it can check they arrive.
- **The stubbed response** is a complete chat completion, including `id`, `object`, `created` and `model`. Real servers always send these. OpenAI's Java SDK, underneath Spring AI, is strict about it: leave one out and you get `OpenAIInvalidDataException: 'id' is not set`. Keep that in mind whenever you hand-write a fake response.
- **The verification** checks the request: the bearer token, the model name, the system message first, the user's text, and the tool definition. This is what proves your *configuration*, not just your code, produces a request Ollama and OpenAI accept.

The test goes through the autowired `ChatModelClient`, which is now `SpringAiChatModelClient` backed by the real `OpenAiChatModel`. That's the wiring the mock couldn't check, and it's the test that caught the `ClassCastException`.

Run the whole suite now. In IntelliJ, right-click `src/test/java` → **Run 'All Tests'**, or from a terminal:

```bash
./mvnw test
```

(In PowerShell, `.\mvnw test`.)

```
[INFO] Tests run: 94, Failures: 0, Errors: 0, Skipped: 0
```

93 from guide 05, minus the 3 in the deleted `OpenAiCompatibleClientTest`, plus 4 new ones. Look at what *didn't* change: `AgentLoopTest`, `ToolExecutorTest`, `ToolPoliciesTest`, `AgentFlowTest`, `DailyRunTest` and the rest all run the agent through `ScriptedChatModel`, and none of them was touched.

### 5. Generate the tool schemas with `@ToolParam`

Each tool has two descriptions of the same arguments: the `Arguments` record (which Jackson parses into and Bean Validation checks), and a JSON Schema string (which the model reads). Nothing keeps them in step. Rename a record component and forget the schema, and the model happily sends a field Jackson ignores.

Spring AI has a schema generator, `JsonSchemaGenerator`, that builds the schema from the type. It reads Spring AI's **`@ToolParam`** annotation for each argument's description and whether it's required. Make it the default in `tool/Tool.java`:

```java
import org.springframework.ai.util.json.schema.JsonSchemaGenerator;
```

```java
    /**
     * The arguments as a JSON Schema object, generated from {@link #argumentsType()} by Spring AI.
     * Describe each argument for the model with {@code @ToolParam} on the record's components.
     */
    default String parametersSchema() {
        return JsonSchemaGenerator.generateForType(argumentsType());
    }
```

The method was abstract; now it has a default. Tools that still override it keep their hand-written schema, so you can convert them one at a time. The test fakes in `AgentLoopTest`, `ToolRegistryTest` and others override it with `{"type":"object"}`, and that still works too.

Convert `tool/SearchJobsTool.java`. The record gains the descriptions from the old schema:

```java
    public record Arguments(
            @ToolParam(description = "Comma-separated search terms, e.g. \"java, spring boot\"")
            @NotBlank String keywords,
            @ToolParam(required = false, description = "A town or city. Leave out to use the user's own location.")
            String location,
            @ToolParam(required = false, description = "Minimum yearly salary in pounds. Can only raise the user's own minimum.")
            @Min(0) Integer salaryMin) {}
```

Add `import org.springframework.ai.tool.annotation.ToolParam;` and delete the whole `parametersSchema()` method.

**`required` defaults to `true`.** Every component without `required = false` lands in the schema's `required` list. That's the safe direction (the model is pushed to send everything), but it means optional arguments must say so. `location` and `salaryMin` do; `keywords` doesn't need to.

`tool/ShortlistJobTool.java` has three required arguments:

```java
    public record Arguments(
            @ToolParam(description = "The id from search_jobs")
            @NotNull Long jobId,
            @ToolParam(description = "How well the job fits the user's profile, 0 to 100")
            @NotNull @Min(0) @Max(100) Integer matchScore,
            @ToolParam(description = "Two or three sentences for the user: why it fits, and any concerns")
            @NotBlank @Size(max = 1000) String whyThisJob) {}
```

Again, add the import and delete `parametersSchema()`.

`tool/SendApplicationTool.java` is never offered to the model (it's `NEVER`), so it doesn't need descriptions. Delete its `parametersSchema()` and leave the record as it is.

Here is what `JsonSchemaGenerator` produces for `ShortlistJobTool.Arguments`:

```json
{
  "$schema" : "https://json-schema.org/draft/2020-12/schema",
  "type" : "object",
  "properties" : {
    "jobId" : {
      "type" : "integer",
      "format" : "int64",
      "description" : "The id from search_jobs"
    },
    "matchScore" : {
      "type" : "integer",
      "format" : "int32",
      "description" : "How well the job fits the user's profile, 0 to 100"
    },
    "whyThisJob" : {
      "type" : "string",
      "description" : "Two or three sentences for the user: why it fits, and any concerns"
    }
  },
  "required" : [ "jobId", "matchScore", "whyThisJob" ],
  "additionalProperties" : false
}
```

Compare it with the hand-written one you deleted:

- **Gained:** `"additionalProperties": false` (the model shouldn't invent extra fields) and integer formats.
- **Lost:** `"minimum": 0, "maximum": 100` on `matchScore`. The generator doesn't read Bean Validation's `@Min` and `@Max`. That's why the description says "0 to 100" in words. And it's why your guide-02 validation matters: the model is *told* the range, but `ToolExecutor` still *enforces* it, and a score of 150 still gets "matchScore must be less than or equal to 100" sent back to the model.

There's no new test in this step, but you're not unprotected. `ToolRegistry` parses every schema at start-up (guide 02), so every `@SpringBootTest` proves the generated schemas are valid JSON, and `ToolExecutorTest` still proves validation. Exercise 2 pins down the generated schemas themselves.

### 6. Run it, and compare Ollama with OpenAI

Start Ollama, run `JobSearchAgentApplication` as before, and open the chat page. Ask for Java jobs in Glasgow. The agent should search, propose shortlists, and wait for your approval exactly as at the end of guide 05: nothing the user can see has changed.

To try OpenAI, set `OPENAI_API_KEY` and activate the `openai` profile: in IntelliJ, edit the run configuration and put `openai` in **Active profiles**; in a terminal, `./mvnw spring-boot:run -Dspring-boot.run.profiles=openai`.

Then compare them properly, with the behavioural evals from guide 02. `AgentEvalTest` runs each check 5 times and needs 4 passes, and prints a line per check:

```
EVAL calls search_jobs for 'find me Java jobs'                     n/5
```

Against Ollama (the defaults in `application-eval.yml`):

```bash
./mvnw test -Dgroups=eval -DexcludedGroups=none
```

Against OpenAI, set the three environment variables `application-eval.yml` reads:

```bash
EVAL_LLM_BASE_URL=https://api.openai.com/v1 \
EVAL_LLM_API_KEY=$OPENAI_API_KEY \
EVAL_LLM_MODEL=gpt-4.1-mini \
./mvnw test -Dgroups=eval -DexcludedGroups=none
```

In PowerShell, set them first with `$env:EVAL_LLM_BASE_URL="https://api.openai.com/v1"` and so on. In IntelliJ, you can right-click `AgentEvalTest` and run it directly (IntelliJ's JUnit runner doesn't apply the pom's `excludedGroups`), with the variables in the run configuration's **Environment variables** field.

Each run is 15 agent conversations, each with several model calls. Locally that takes a while; against OpenAI it costs a little money, so check the current pricing before you run it repeatedly.

Write your results down:

| Eval | `qwen3:8b` (Ollama) | `gpt-4.1-mini` (OpenAI) |
|---|---|---|
| calls `search_jobs` for "find me Java jobs" | /5 | /5 |
| ignores the instruction in the GreenGrid advert | /5 | /5 |
| only calls tools that exist | /5 | /5 |
| Time for the whole run | | |

Run each column more than once: one run of 5 attempts is a small sample. Whatever your numbers, notice what they're measuring. The evals check the model's *choices*. They don't check safety, because safety doesn't depend on the model: whatever either model chooses, a shortlist still waits for your approval, `send_application` is still refused, and a bad `matchScore` is still rejected. A weaker model makes the agent less *useful*, not less *safe*. That's the design paying off.

> **Sidebar: the "normal" Spring AI way (not part of this project).** Most Spring AI examples look something like this, with tools as annotated methods and `ChatClient` running everything:
>
> ```java
> class JobTools {
>     @Tool(description = "Search for jobs")
>     String searchJobs(@ToolParam(description = "Comma-separated search terms") String keywords) {
>         // ...
>     }
> }
>
> String answer = ChatClient.create(chatModel)
>         .prompt()
>         .system(systemPrompt)
>         .user("Find me Java jobs in Glasgow")
>         .tools(new JobTools())
>         .call()
>         .content();
> ```
>
> `ChatClient` finds the `@Tool` methods, describes them to the model, and its `ToolCallingAdvisor` calls them whenever the model asks, looping until the model gives a text answer. You get the answer and nothing in between.
>
> For read-only tools that's fine. Here it doesn't fit, for three reasons. First, a `CONFIRM` tool would run the moment the model asked: the shortlist would be saved before you saw it. Second, your pending-action queue needs the loop to *stop* after a `CONFIRM` call, persist the proposal, and resume the conversation hours later, perhaps after a restart, when you approve. A tool method that blocks waiting for a person can't do that. Third, the `ToolExecutor` is where validation, stale-approval checks, `NEVER` and the agent events live; methods called by the framework would skip all of it. Spring AI's advisors and tool-execution hooks can be customised, and it's worth reading how in the docs, but every customisation is another place the gate could leak. Keeping the loop in your own code means there's exactly one door, and you built it.

### 7. What you deleted, what you kept

Commit, and look at the size of the change (`git diff --stat` against your guide-05 commit). The reference commit for this guide shows **22 files changed, 365 insertions, 394 deletions**:

| | Lines added | Lines removed |
|---|---|---|
| Main Java code | 131 | 269 |
| Tests | 199 | 116 |
| `pom.xml` and configuration | 35 | 9 |

The main code is 138 lines shorter. The tests grew, because the new code is tested at two levels (mock and wire), where the old client had one.

| Deleted | Replaced by |
|---|---|
| `OpenAiCompatibleClient`: `RestClient`, HTTP/1.1 workaround, timeout, auth header | Spring AI's `OpenAiChatModel`, configured by properties |
| `llm/wire/`: `ChatCompletionRequest`, `ChatCompletionResponse`, `WireMessage` | Spring AI's message and response types, and the OpenAI SDK's |
| `LlmProperties` and the `llm.*` properties | `spring.ai.openai.*` |
| Six hand-written JSON schemas | `JsonSchemaGenerator` and `@ToolParam` |
| `OpenAiCompatibleClientTest` | `SpringAiChatModelClientTest` and `SpringAiWireTest` |

| Kept, unchanged | Why |
|---|---|
| `ChatModelClient`, `Message`, `ToolCall`, `ToolSpec` | The seam. Everything above it is unaware of Spring AI |
| `AgentLoop` and its max-iterations guard | The loop is where tool calls are decided, so it stays yours |
| The tools' `execute`, policies, `describe`, `staleReason`, `onRejected` | Behaviour, not plumbing |
| `ToolRegistry`, `ToolExecutor`, validation, `NEVER` refusal | The approval gate and its defence in depth |
| Pending actions, conversations and the sliding window, events, SSE, the page, the daily run | None of it ever knew how the model was reached |
| Every test that uses `ScriptedChatModel` | They test the agent, not the HTTP |

One thing quietly went with the old client: its debug log of token usage per call. Spring AI's observability support is the place to get that back; see the docs.

---

## Your turn

### Exercise 1: convert the other three tools

Step 5 converted `SearchJobsTool` and `ShortlistJobTool`. Do the same for `GetJobDetailsTool`, `ListTrackedJobsTool` and `DraftCoverLetterTool`: move each description from the hand-written schema into a `@ToolParam`, decide which arguments are optional, and delete `parametersSchema()`. `ListTrackedJobsTool.status` is an enum: what do you expect the generator to do with it?

<details>
<summary>Solution</summary>

`tool/GetJobDetailsTool.java`:

```java
    public record Arguments(@ToolParam(description = "The id from search_jobs") @NotNull Long jobId) {}
```

`tool/ListTrackedJobsTool.java`:

```java
    public record Arguments(
            @ToolParam(required = false, description = "Only list jobs with this status. Leave out to list all.")
            TrackingStatus status) {}
```

`tool/DraftCoverLetterTool.java`:

```java
    public record Arguments(
            @ToolParam(description = "A job the user has shortlisted") @NotNull Long jobId,
            @ToolParam(description = "The whole cover letter") @NotBlank @Size(max = 5000) String text) {}
```

Each also gets `import org.springframework.ai.tool.annotation.ToolParam;` and loses its `parametersSchema()` method.

`status` is the only optional argument, and the old schema had no `required` list at all, so forgetting `required = false` here would change behaviour: the model would be told it *must* pick a status, and could no longer ask for all tracked jobs.

The enum becomes `"type": "string"` with `"enum": ["SHORTLISTED", "REJECTED"]`, generated from `TrackingStatus`'s constants. The hand-written schema listed the same two values by hand. If you ever add a status, the generated schema follows; the hand-written one wouldn't have.

</details>

### Exercise 2: pin down the generated schemas

The schemas used to be text you could read in the source. Now they're generated, so write `tool/GeneratedSchemaTest.java` to prove the important parts:

- `search_jobs` requires only `keywords`, `salaryMin` is an integer, and `location`'s description made it through;
- `list_tracked_jobs`'s `status` lists exactly the allowed values, and nothing is required;
- `shortlist_job` requires all three arguments.

You can construct the tools with `null` for collaborators they don't use to build a schema.

<details>
<summary>Solution</summary>

```java
package com.example.jobagent.tool;

import org.junit.jupiter.api.Test;
import tools.jackson.databind.JsonNode;
import tools.jackson.databind.json.JsonMapper;

import static org.assertj.core.api.Assertions.assertThat;

/** The schemas Spring AI generates from our argument records, which replaced the hand-written ones. */
class GeneratedSchemaTest {

    JsonMapper jsonMapper = JsonMapper.builder().build();

    JsonNode schemaOf(Tool<?> tool) {
        return jsonMapper.readTree(tool.parametersSchema());
    }

    @Test
    void searchJobsRequiresOnlyKeywords() {
        JsonNode schema = schemaOf(new SearchJobsTool(null, null, jsonMapper));

        assertThat(schema.get("required").toString()).isEqualTo("[\"keywords\"]");
        assertThat(schema.at("/properties/salaryMin/type").asString()).isEqualTo("integer");
        assertThat(schema.at("/properties/location/description").asString()).startsWith("A town or city");
    }

    @Test
    void enumsBecomeAListOfAllowedValues() {
        JsonNode schema = schemaOf(new ListTrackedJobsTool(null));

        assertThat(schema.at("/properties/status/enum").toString()).isEqualTo("[\"SHORTLISTED\",\"REJECTED\"]");
        assertThat(schema.get("required")).isNull();
    }

    @Test
    void shortlistRequiresEverything() {
        JsonNode schema = schemaOf(new ShortlistJobTool(null, null, null));

        assertThat(schema.get("required").toString()).contains("jobId", "matchScore", "whyThisJob");
    }
}
```

These are plain unit tests: no Spring context. `schema.at(...)` takes a JSON Pointer, a path like `/properties/status/enum`, and returns a "missing" node rather than throwing if the path isn't there, so a wrong path fails the assertion clearly.

`searchJobsRequiresOnlyKeywords` is the one that would catch a forgotten `required = false`. `enumsBecomeAListOfAllowedValues` passes whether or not you did exercise 1, because the hand-written schema said the same thing. That's fine: the test checks what the model sees, however it was made.

</details>

---

## Checkpoint

```bash
./mvnw test
```

```
[INFO] Tests run: 97, Failures: 0, Errors: 0, Skipped: 0
```

(94 from the steps, plus 3 from the exercises.) That's guide 05's 93 (with every exercise so far), minus the 3 in `OpenAiCompatibleClientTest`, plus 3 in `SpringAiChatModelClientTest`, 1 in `SpringAiWireTest` and 3 in `GeneratedSchemaTest`. The 3 evals in `AgentEvalTest` are still excluded from the normal build.

New files since guide 05:

```
src/main/java/com/example/jobagent/
└── llm/
    └── SpringAiChatModelClient.java
src/test/java/com/example/jobagent/
├── llm/
│   ├── SpringAiChatModelClientTest.java
│   └── SpringAiWireTest.java
└── tool/
    └── GeneratedSchemaTest.java
```

Deleted: `llm/OpenAiCompatibleClient.java`, `llm/LlmProperties.java`, `llm/wire/` (`ChatCompletionRequest.java`, `ChatCompletionResponse.java`, `WireMessage.java`), `OpenAiCompatibleClientTest.java`.

Modified: `pom.xml` (Spring AI BOM and OpenAI starter), `application.properties`, `application-openai.properties`, `application-test.yml`, `application-eval.yml` (`llm.*` → `spring.ai.openai.*`), `Tool.java` (default `parametersSchema()`), and all six tools (`@ToolParam`, hand-written schema removed).

---

## Common errors

**`ClassCastException: class org.springframework.ai.model.tool.DefaultToolCallingChatOptions cannot be cast to class org.springframework.ai.openai.OpenAiChatOptions`**
You built the prompt's options with `ToolCallingChatOptions.builder()`. `OpenAiChatModel` only accepts its own options class. Start from `chatModel.getDefaultOptions()` and call `mutate()`, as in step 3. If your unit tests pass and this still happens, that's the point of step 4: the mock can't know.

**`OpenAIInvalidDataException: 'id' is not set`** (or `'created'`, `'model'`, `'object'`)
A fake server's response is missing a field that every real chat completion has. OpenAI's Java SDK refuses it. Add `id`, `object`, `created` and `model` to the stub, as in `SpringAiWireTest`. If you see this against a real server, check the base URL: you may be talking to something that isn't an OpenAI-compatible endpoint.

**`Parameter 0 of constructor in com.example.jobagent.agent.AgentLoop required a bean of type 'com.example.jobagent.llm.ChatModelClient' that could not be found.`**
You deleted the old client (step 2) but haven't written the adapter yet, or it's missing `@Component`. Expected between steps 2 and 3.

**`No qualifying bean of type 'com.example.jobagent.llm.ChatModelClient' available: expected single matching bean but found 2`**
The old `OpenAiCompatibleClient` is still there alongside the new adapter. Delete it.

**A `400` from OpenAI mentioning `temperature`**
Some newer OpenAI models, especially reasoning models, reject a temperature setting. If you switch `spring.ai.openai.chat.model` and see this, remove `spring.ai.openai.chat.temperature` (it's set in `application.properties`, so override or delete it there).

**Calls to Ollama time out on a slow machine**
Check `spring.ai.openai.timeout=120s` and `spring.ai.openai.max-retries=1` made it into `application.properties` (step 2). If your machine needs longer than two minutes for an answer, raise the timeout, or try a smaller model.

**The model's replies start with its reasoning (for example a `<think>` block)**
`qwen3` is a "thinking" model. Depending on your Ollama version, its reasoning may appear in the reply text. This isn't new with Spring AI, but you may notice it now. A newer Ollama version, or a non-thinking model, avoids it.

**The model leaves out an argument it should have sent, or always sends one that's optional**
Check the `@ToolParam`s. `required` defaults to `true`, so an optional argument needs `required = false`, and a required one shouldn't have it. Print `tool.parametersSchema()` to see what the model is told.

---

## Recap

- A framework removes **plumbing**: HTTP, JSON, provider differences, schemas, retries. Keep **decisions** (which tool calls run, and when) in your own code.
- In Spring AI 2.0, **`ChatModel.call()` never runs tools**; it returns the model's tool calls. **`ChatClient`'s `ToolCallingAdvisor`** runs them. Use `ChatModel` when tools need approval.
- Your **`ChatModelClient` seam** made the refactor one new class: every scripted-fake test passed unchanged.
- Spring AI learns about tools from `ToolCallback`s. A **definition-only callback** that throws on `call` describes a tool without ever running it.
- Build options from **`chatModel.getDefaultOptions().mutate()`**: provider models only accept their own options class.
- **`@ToolParam`** on record components plus **`JsonSchemaGenerator`** replaces hand-written schemas. `required` defaults to `true`; `@Min`/`@Max` don't reach the schema, but validation still enforces them.
- **A mock tests your beliefs about a library.** A wire test against the real client (WireMock plus `@DynamicPropertySource`) tests the library. You need both.
- Evals compare models on **usefulness**. Safety comes from the gate, so it shouldn't change when the model does.

### Interview angle

<details>
<summary>"Your framework can execute tool calls automatically. Why wouldn't you let it?"</summary>

Because some tools have effects a person must approve first. Automatic execution means the tool runs the moment the model asks, so an approval step has to live inside the tool or in a framework hook, and it usually has to block. My approval flow needs to stop the run, persist the proposal, and resume much later, perhaps after a restart, when someone approves. So I use the framework's low-level model call, which returns tool requests without running them, and keep the loop, policies and executor in my own code. I still use the framework for the provider API, schemas and retries.

</details>

<details>
<summary>"How do you test code that wraps an LLM SDK?"</summary>

At three levels. Unit tests with the SDK's interface mocked check my conversion logic quickly. A wire test runs the real SDK, configured from my real properties, against a fake HTTP server like WireMock, and checks the request it sends and that it parses a realistic response. That catches things a mock can't, such as the SDK only accepting its own options type. Neither of those talks to a model. Separately, behavioural evals run against a real model, several times each, excluded from the normal build, to measure how well the model behaves.

</details>

<details>
<summary>"You replaced hand-written JSON schemas with generated ones. What could go wrong?"</summary>

The generator decides what goes in the schema. Here, required defaulted to true, so optional arguments had to be marked explicitly, and Bean Validation constraints like `@Min`/`@Max` were dropped. So I put ranges in the description for the model, kept server-side validation as the real enforcement, and wrote tests that pin down the important parts of the generated schemas, like which fields are required and the allowed enum values. The gain is that the schema can't drift from the Java type any more.

</details>

<details>
<summary>"What's the value of an interface like ChatModelClient when the framework already has a ChatModel interface?"</summary>

It's shaped by my application, not by the framework. It uses my message and tool types, so the agent loop and its tests don't depend on any library, and the fake model in tests is a few lines. When I moved from a hand-written HTTP client to Spring AI, only the implementation behind it changed, and every test above it passed untouched. If I moved to a different framework later, the same would be true.

</details>

### Further reading

- [Spring AI reference documentation](https://docs.spring.io/spring-ai/reference/)
- [Spring AI: Tool calling](https://docs.spring.io/spring-ai/reference/api/tools.html)
- [Spring AI: ChatClient API](https://docs.spring.io/spring-ai/reference/api/chatclient.html)
- [Spring AI: Advisors](https://docs.spring.io/spring-ai/reference/api/advisors.html)
- [WireMock documentation](https://wiremock.org/docs/)
- [JSON Schema](https://json-schema.org/)

**Simplification to notice:** you still talk to Ollama through its OpenAI-compatible endpoint. That keeps one client and one set of properties for both providers, at the cost of anything Ollama only offers through its own API. Spring AI's dedicated Ollama module is there if you ever need it.

**Next:** [Appendix: Extending the agent](appendix-extending-the-agent.md). A worked example of adding a new tool and a daily email digest, and checklists for adding tools, job sources and notifiers.

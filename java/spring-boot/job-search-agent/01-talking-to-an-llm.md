# 01: Talking to an LLM

> Written for **Spring Boot 4.1.3**, **Spring AI 2.0.3** (guide 06 onwards) and **Java 25**. See the [series README](README.md) for version notes.

## What you'll learn

- What a **chat model** is, and why it remembers nothing between requests
- **Messages and roles** (system, user, assistant), **tokens**, the **context window** and **temperature**
- Why one **OpenAI-compatible API** lets the same code talk to a local Ollama model or to OpenAI
- The trade-offs between a **local** and a **hosted** model: privacy, cost, speed and quality
- How to call a chat model yourself with **`RestClient`**, and why the HTTP client needs **HTTP/1.1** and a **long read timeout**
- How to model a conversation as a **sealed interface** of records, kept apart from the JSON on the wire
- Why the rest of the app talks to a **`ChatModelClient` interface** from day one
- How to load a **profile** from a git-ignored file with `spring.config.import`, and keep your real profile out of your tests
- How to test an HTTP client against a fake server with **WireMock**

By the end you'll have a console chat with a model running on your own machine. The model knows who you are and what job you want, because your profile is in its instructions.

---

## Concepts

### What a chat model is

A large language model (LLM) does one thing: given some text, it predicts what text comes next. It does that one small piece at a time, each piece chosen from what's most likely to follow everything before it. Train one on enough text, then train it further on conversations, and you get a **chat model**: give it a conversation and it predicts the next reply.

Two facts follow from that, and the whole series depends on them.

**The model is stateless.** It has no memory between requests. When you send "and in Edinburgh?" it has no idea what you asked a minute ago. Chat apps feel like they remember because **every request carries the whole conversation so far**. Your code keeps the list of messages, appends to it, and sends all of it every time. If your code forgets a message, so does the model.

**The model only predicts text.** It doesn't look anything up, run code or check facts. Anything it "knows" about you, it knows because you put it in the request. Anything it says about the world might be invented, because invented text can be very likely text. In guide 02 you'll give it tools so it can ask *your* code to look things up.

### Messages and roles

A conversation is a list of **messages**. Each has a **role** that says who it's from:

| Role | Who writes it | What it's for |
|---|---|---|
| `system` | You, the developer | Instructions and background. Sent first, every time. The user never sees it. |
| `user` | The person chatting | What they typed |
| `assistant` | The model | What it replied. You store it and send it back next time, so the model can see what it already said. |
| `tool` | Your code | The result of a tool the model asked you to run (guide 02) |

The **system prompt** is where this app puts your profile: your search settings and your description of what you want. The model needs it on every turn, so it goes at the start of every request.

You'll only use `system`, `user` and `assistant` in this guide. The `Message` type you'll write already has a place for **tool calls** (on an assistant message) and **tool results**, though. That's because the API's reply format already contains them, and a model can decide to send a tool call whether or not you were expecting one. Modelling the whole format now means guide 02 adds the agent loop without changing the message types or the HTTP client.

### Tokens and the context window

Models don't read characters or words. They read **tokens**: chunks of text, often a word or part of a word. "Glasgow" might be one token; "Kubernetes" might be three. As a rough rule for English, a token is about three-quarters of a word.

Tokens matter for three reasons:

- **The context window** is the most tokens a model can handle in one request: the whole conversation sent, plus the reply it writes. Because you send the whole conversation every time, a long chat eventually doesn't fit. (Guide 05 trims old messages for this reason.) Ollama may run a model with a smaller window than the model supports; check Ollama's docs for its context length setting.
- **Cost.** Hosted providers charge per token, in and out. Re-sending the conversation means the same tokens are paid for again on every turn.
- **Speed.** More tokens in means a longer wait before the reply starts.

Every response tells you how many tokens it used, under `usage`. The client you'll write logs it.

### Temperature

At each step the model has a list of possible next tokens with a likelihood for each. **Temperature** controls how it picks:

- **Low (near 0):** it nearly always picks the most likely token. Replies are focused and repeatable.
- **High (1 and above):** it picks less likely tokens more often. Replies vary more, and drift more.

A job-search agent should be dull and consistent: it should summarise adverts accurately, and (from guide 02) call tools with sensible arguments. So this app uses **0.2**: low, with a little room so it doesn't get stuck repeating itself. The exact value matters less than keeping it low.

### One API, two providers

OpenAI's **chat completions API** (`POST /v1/chat/completions`) became the format everyone copied. A request is a JSON object with a model name, the list of messages, and options such as temperature. The reply contains the assistant's message and the token usage.

[Ollama](https://ollama.com), which runs open models on your own machine, serves the same API at `http://localhost:11434/v1`. So does a long list of other servers and hosted providers. That gives you a provider switch for free:

| | Ollama (default) | OpenAI |
|---|---|---|
| Base URL | `http://localhost:11434/v1` | `https://api.openai.com/v1` |
| API key | Ignored, but one must be sent | Your key, from an environment variable |
| Model | `qwen3:8b` | `gpt-4.1-mini` |

Same code, same JSON. Only three settings change, and you'll switch them with a Spring profile.

### Local or hosted?

| | Local (Ollama, `qwen3:8b`) | Hosted (OpenAI) |
|---|---|---|
| **Privacy** | Nothing leaves your machine | Your prompts go to the provider |
| **Cost** | Free after the hardware | Pay per token |
| **Speed** | Depends on your machine: seconds to a minute per reply | Usually faster |
| **Quality** | An 8B model is capable but makes more mistakes, especially with tools | Stronger reasoning and more reliable tool calls |
| **Setup** | Install Ollama, download a ~5 GB model, about 8 GB of RAM or VRAM | An account and an API key |

This series defaults to local because it's free and private, and because a smaller model's mistakes teach you more. Code that copes with an 8B model's sloppy output copes with anything.

Whichever you use, think about **what the model sees**. It never sees your CV. It only sees `profile.md`, a short description you write yourself, with **no name, email, phone number or address**. If you switch to OpenAI, that file and your search settings are what get sent. Keep them to things you'd be comfortable putting in a job board's search box.

### Why an interface from day one

The rest of the app will never call Ollama or OpenAI directly. It calls this:

```java
public interface ChatModelClient {

    Message.Assistant chat(List<Message> messages);
}
```

Two reasons:

1. **Tests.** A real model is slow and gives a different answer every time. In guide 02 you'll write a **scripted fake** `ChatModelClient` that returns exactly the replies a test needs ("call `search_jobs`", then "here are three jobs"). Every agent test in the series runs in milliseconds, offline, with no model at all.
2. **The Spring AI swap.** In guide 06 you'll replace the hand-written HTTP client with Spring AI. Because everything depends on `ChatModelClient`, that swap is one new class. The loop, the tools and their tests don't change.

You could start with Spring AI. Writing the client yourself first means you'll know what's in every request, which is what you need when a model does something odd.

### How it works in real agent systems

Coding agents, customer support bots and ops agents are built on exactly the request you'll send today: a system prompt, the conversation so far, a model name and a temperature. What they add is around that request:

- **The system prompt is long and assembled from parts:** the agent's rules, facts about the user or the codebase, today's date, the tools available. It's built by code on every turn, as your `SystemPrompt` class will be.
- **The application owns the conversation.** It stores the messages (often in a database), decides what to send, and trims or summarises old turns to fit the context window and keep costs down. The model only ever sees what the application chooses to send.
- **The model sits behind an interface.** Teams switch models for cost, quality or data-protection reasons, and run the same agent against several models to compare them. Tests use fakes.
- **Personal data is kept out of the prompt** unless it's needed, because whatever is in the prompt may be sent to a third party and may appear in logs.

> **In other frameworks:** LangChain4j (Java) and Python's LangChain both model a conversation as a list of typed messages (system, user, AI, tool result) and hide each provider behind a common chat model interface. That's the same shape you're building here by hand. Seeing it written out once makes those libraries much easier to read.

---

## Steps

### 1. Install Ollama and pull a model

Install Ollama from [ollama.com/download](https://ollama.com/download) for your operating system. On Windows and macOS it runs in the background after installing. On Linux the install script sets it up as a service.

Then download the model. It's about 5 GB, so this takes a while:

```bash
ollama pull qwen3:8b
```

`qwen3:8b` is an 8-billion-parameter model that supports tool calling, which you'll need from guide 02. It needs about 8 GB of RAM or graphics memory. If your machine has a GPU Ollama can use, replies are much faster.

Check the OpenAI-compatible endpoint answers:

```bash
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "qwen3:8b", "messages": [{"role": "user", "content": "Say hello in five words."}]}'
```

The first request loads the model into memory, so it can take a while. You get back JSON, something like:

```json
{
  "id": "chatcmpl-123",
  "object": "chat.completion",
  "created": 1796025600,
  "model": "qwen3:8b",
  "choices": [{
    "index": 0,
    "message": { "role": "assistant", "content": "Hello, nice to meet you!" },
    "finish_reason": "stop"
  }],
  "usage": { "prompt_tokens": 16, "completion_tokens": 8, "total_tokens": 24 }
}
```

That's the whole API you'll use in this guide: messages go in, `choices[0].message` and `usage` come out.

> **Sidebar: thinking models.** `qwen3` is a "thinking" model: it can write out its reasoning before it answers. Depending on your Ollama version, that reasoning may appear in the reply's `content` (often between `<think>` tags) or be kept separate. If you see it, it's harmless for now. Check Ollama's docs for how your version handles thinking.

### 2. Generate the project

Go to [start.spring.io](https://start.spring.io) and choose:

| Setting | Value |
|---|---|
| Project | Maven |
| Language | Java |
| Spring Boot | 4.1.3 (or the latest 4.1.x) |
| Group | `com.example` |
| Artifact | `job-search-agent` |
| Package name | `com.example.jobagent` |
| Packaging | Jar |
| Java | 25 |

Add these dependencies:

| Dependency | Why |
|---|---|
| **Spring Web** | Spring MVC (`spring-boot-starter-webmvc`). Guide 05 serves a web page and an API. |
| **HTTP Client** | `RestClient` (`spring-boot-starter-restclient`). In Boot 4 it's no longer part of the web starter. |
| **Validation** | `@NotBlank`, `@Min` and friends, so bad configuration stops the app at start-up |
| **Spring Configuration Processor** | IntelliJ autocompletes and documents your own properties (`llm.*`, `profile.*`) |

start.spring.io adds a matching test starter for each module (`spring-boot-starter-webmvc-test` and so on), which bring JUnit, AssertJ and Spring's test support.

Click **Generate** and unzip the download so the project folder ends up at:

```
tutorials/workspace/job-search-agent/
```

Open it in IntelliJ with **File → Open…**, choose the `job-search-agent` folder (the one containing `pom.xml`), and trust the project. Check **File → Project Structure → Project → SDK** is set to a Java 25 JDK.

Keep the generated test, `JobSearchAgentApplicationTests.java`. You'll turn it into a useful test in step 11.

### 3. Add WireMock to the pom

You'll test the HTTP client against **WireMock**, a fake HTTP server that runs inside your test. Add it to the `<dependencies>` in `pom.xml`, after the test starters:

```xml
		<dependency>
			<groupId>org.wiremock</groupId>
			<artifactId>wiremock-standalone</artifactId>
			<version>3.13.2</version>
			<scope>test</scope>
		</dependency>
```

The `-standalone` artifact bundles WireMock's own dependencies (Jetty, its own Jackson) inside it, so they can't clash with Spring Boot's versions. 3.13.2 is the latest stable release. 4.x is still in beta.

While you're in the pom, add one property to `<properties>`:

```xml
	<properties>
		<java.version>25</java.version>
		<!-- Behavioural evals talk to a real model: run them on purpose, not on every build -->
		<excludedGroups>eval</excludedGroups>
	</properties>
```

`excludedGroups` tells Maven's test runner (Surefire) to skip any test tagged `@Tag("eval")`. There are none yet. In guide 02 you'll write a few tests that run against the real model, which are slow and not fully predictable, and this keeps them out of `./mvnw test`.

Look at the rest of the pom too. start.spring.io registered the configuration processor as an **annotation processor** in `maven-compiler-plugin`, not as a dependency. It runs while your code compiles, reads your `@ConfigurationProperties` classes, and writes a metadata file that IntelliJ uses for autocompletion. Nothing from it ends up in your app.

Reload Maven (the **Load Maven Changes** button that appears in the editor, or the Maven tool window's reload icon).

### 4. Configure the application

Replace `src/main/resources/application.properties` with:

```properties
spring.application.name=job-search-agent

# Your profile: hard filters in profile.yml, free text in profile.md (both git-ignored)
spring.config.import=optional:file:./profile.yml

# The LLM. Defaults to a local Ollama model; activate the "openai" profile to switch.
llm.base-url=http://localhost:11434/v1
llm.api-key=ollama
llm.model=qwen3:8b
llm.temperature=0.2
llm.timeout=120s

# The console chat runs only when you ask for it (it blocks waiting for input)
jobagent.console.enabled=false
```

- **`spring.config.import=optional:file:./profile.yml`** loads a second configuration file from the folder you run the app in. You'll create it in step 9. `optional:` means a missing file isn't an error at this point (the validation in step 10 catches a missing profile instead, with a clearer message). Values in an imported file take precedence over the file that imports it.
- **`llm.api-key=ollama`**: Ollama ignores the key, but the client always sends an `Authorization` header, and an empty one would be odd. Any non-blank value works.
- **`llm.timeout=120s`**: Spring converts `120s` into a `java.time.Duration`. A local model can take a minute to answer a long prompt, especially on a CPU.
- **`jobagent.console.enabled=false`**: the console chat (step 13) waits for keyboard input, so it must not start in tests or when the app runs as a web server. You'll turn it on in a run configuration.

Now bind the `llm.*` properties to a type. Create `llm/LlmProperties.java`:

```java
package com.example.jobagent.llm;

import jakarta.validation.constraints.DecimalMax;
import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

import java.time.Duration;

@Validated
@ConfigurationProperties("llm")
public record LlmProperties(
        @NotBlank String baseUrl,
        @NotBlank String apiKey,
        @NotBlank String model,
        @DecimalMin("0.0") @DecimalMax("2.0") double temperature,
        @NotNull Duration timeout) {
}
```

- **A record** gives you an immutable settings object. Spring binds `llm.base-url` to `baseUrl` (kebab case in the file, camel case in Java).
- **`@Validated`** checks the constraints when the app starts. A typo such as `llm.modle=qwen3:8b` leaves `model` empty, and the app refuses to start with a message naming the property, instead of failing on the first request with a confusing `400` from the model server.
- **Temperature between 0 and 2** is the range the OpenAI API accepts.

Spring only binds `@ConfigurationProperties` records it's told about. Add **`@ConfigurationPropertiesScan`** to the application class so it finds every one in the package, including the profile you'll add in step 10:

```java
package com.example.jobagent;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.context.properties.ConfigurationPropertiesScan;

@SpringBootApplication
@ConfigurationPropertiesScan
public class JobSearchAgentApplication {

    public static void main(String[] args) {
        SpringApplication.run(JobSearchAgentApplication.class, args);
    }
}
```

### 5. Messages: a sealed interface of records

The rest of the app needs a way to say "a conversation". Create `llm/Message.java`:

```java
package com.example.jobagent.llm;

import java.util.List;

/**
 * One message in a conversation with the model. The four kinds match the four
 * roles in the OpenAI chat format, which Ollama also speaks.
 */
public sealed interface Message {

    record System(String content) implements Message {}

    record User(String content) implements Message {}

    /** What the model said back. It may contain text, tool calls, or both. */
    record Assistant(String content, List<ToolCall> toolCalls) implements Message {
        public Assistant {
            toolCalls = toolCalls == null ? List.of() : List.copyOf(toolCalls);
        }

        public Assistant(String content) {
            this(content, List.of());
        }

        public boolean hasToolCalls() {
            return !toolCalls.isEmpty();
        }
    }

    /** The result of running one tool call, sent back to the model. */
    record ToolResult(String toolCallId, String content) implements Message {}
}
```

And `llm/ToolCall.java`:

```java
package com.example.jobagent.llm;

/**
 * The model asking us to run a tool. {@code argumentsJson} is a JSON object
 * written by the model, so it can be malformed or simply wrong.
 */
public record ToolCall(String id, String name, String argumentsJson) {}
```

- **`sealed`** means these four records are the only kinds of `Message` there can ever be. The records are nested in the interface, so the compiler knows the list without a `permits` clause. The payoff comes in step 7: a `switch` over a `Message` must handle all four, and needs no `default`. If you ever add a fifth kind, every switch that forgets it stops compiling.
- **One record per role** rather than a single class with a `role` string. You can't build a `System` message with tool calls, or a `ToolResult` without an id.
- **The `Assistant` compact constructor** turns a `null` list into an empty one and copies any other list, so `toolCalls()` is never `null` and nobody can change it afterwards. The model's replies usually have no tool calls, so the second constructor saves writing `List.of()` everywhere.
- **`ToolCall` and `ToolResult` aren't used yet.** As the concepts section explained, they're part of the reply format, so they're here from the start. The Javadoc on `argumentsJson` is a warning for guide 02: the model writes that JSON, and an 8B model writes it badly surprisingly often.

> **Sidebar: a record called `System`.** Inside `Message`, the name `System` means `Message.System`, not `java.lang.System`. Everywhere else the app writes `Message.System`, so `System.out` still works. If you ever `import com.example.jobagent.llm.Message.System`, every `System.out.println` in that file stops compiling. Don't import it.

### 6. The wire format

`Message` is how *your* code thinks about a conversation. The JSON the API expects is different: snake_case field names, a `role` string, tool calls nested inside a `function` object with the arguments as a string. Keeping the two apart means the JSON's quirks stay in one package (`llm.wire`), and the rest of the app never sees them. In guide 06, Spring AI takes over the JSON and you'll delete this whole package.

Create the package `com.example.jobagent.llm.wire` and add `llm/wire/WireMessage.java`:

```java
package com.example.jobagent.llm.wire;

import com.fasterxml.jackson.annotation.JsonInclude;
import com.fasterxml.jackson.annotation.JsonProperty;

import java.util.List;

/** One message as it appears on the wire. Most fields are only used by some roles. */
@JsonInclude(JsonInclude.Include.NON_EMPTY)
public record WireMessage(
        String role,
        String content,
        @JsonProperty("tool_calls") List<WireToolCall> toolCalls,
        @JsonProperty("tool_call_id") String toolCallId) {

    public record WireToolCall(String id, String type, Function function) {}

    /** {@code arguments} is a JSON object encoded as a string. */
    public record Function(String name, String arguments) {}
}
```

`llm/wire/ChatCompletionRequest.java`:

```java
package com.example.jobagent.llm.wire;

import com.fasterxml.jackson.annotation.JsonInclude;

import java.util.List;

/** The JSON body of POST /chat/completions, exactly as the API expects it. */
@JsonInclude(JsonInclude.Include.NON_EMPTY)
public record ChatCompletionRequest(
        String model,
        List<WireMessage> messages,
        Double temperature) {
}
```

`llm/wire/ChatCompletionResponse.java`:

```java
package com.example.jobagent.llm.wire;

import com.fasterxml.jackson.annotation.JsonProperty;

import java.util.List;

/** The parts of the /chat/completions response we use. Everything else is ignored. */
public record ChatCompletionResponse(List<Choice> choices, Usage usage) {

    public record Choice(WireMessage message, @JsonProperty("finish_reason") String finishReason) {}

    public record Usage(
            @JsonProperty("prompt_tokens") int promptTokens,
            @JsonProperty("completion_tokens") int completionTokens) {}
}
```

- **`@JsonInclude(NON_EMPTY)`** leaves out fields that are `null` or empty. A user message is sent as `{"role":"user","content":"Hi"}`, not with `"tool_calls": []` and `"tool_call_id": null` alongside. Some servers are fussy about fields that don't belong to a role, so send only what's needed.
- **`@JsonProperty("tool_calls")`** maps the API's snake_case names to Java's camel case, one field at a time.
- **The response records only declare what you use.** The real response has more (`id`, `created`, `index`, `total_tokens` and so on). Jackson 3, which Spring Boot 4 uses, ignores unknown properties by default, so you don't need `@JsonIgnoreProperties(ignoreUnknown = true)` everywhere.
- The annotations are imported from `com.fasterxml.jackson.annotation`. Jackson 3 moved its main classes to `tools.jackson.*`, but kept the annotations where they were.

### 7. The client

First, the interface. Create `llm/ChatModelClient.java`:

```java
package com.example.jobagent.llm;

import java.util.List;

/** Anything that can continue a conversation: a real model, or a fake in tests. */
public interface ChatModelClient {

    Message.Assistant chat(List<Message> messages);
}
```

You give it the whole conversation and get back the next assistant message. The caller owns the list, because the model remembers nothing.

An exception for "the model answered, but not usefully", `llm/LlmException.java`:

```java
package com.example.jobagent.llm;

public class LlmException extends RuntimeException {

    public LlmException(String message) {
        super(message);
    }
}
```

Now the implementation, `llm/OpenAiCompatibleClient.java`:

```java
package com.example.jobagent.llm;

import com.example.jobagent.llm.wire.ChatCompletionRequest;
import com.example.jobagent.llm.wire.ChatCompletionResponse;
import com.example.jobagent.llm.wire.WireMessage;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.MediaType;
import org.springframework.http.client.JdkClientHttpRequestFactory;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

import java.net.http.HttpClient;
import java.util.List;

/**
 * Talks to any server that speaks the OpenAI chat completions API:
 * OpenAI itself, or Ollama's compatibility endpoint at /v1.
 */
@Component
public class OpenAiCompatibleClient implements ChatModelClient {

    private static final Logger log = LoggerFactory.getLogger(OpenAiCompatibleClient.class);

    private final RestClient restClient;
    private final LlmProperties properties;

    public OpenAiCompatibleClient(RestClient.Builder builder, LlmProperties properties) {
        this.properties = properties;
        // HTTP/1.1: Ollama is plain http://, where the JDK's HTTP/2 upgrade attempt causes trouble.
        // The long read timeout is because a local model can take a minute to answer.
        var requestFactory = new JdkClientHttpRequestFactory(
                HttpClient.newBuilder().version(HttpClient.Version.HTTP_1_1).build());
        requestFactory.setReadTimeout(properties.timeout());
        this.restClient = builder
                .baseUrl(properties.baseUrl())
                .defaultHeader("Authorization", "Bearer " + properties.apiKey())
                .requestFactory(requestFactory)
                .build();
    }

    @Override
    public Message.Assistant chat(List<Message> messages) {
        var request = new ChatCompletionRequest(
                properties.model(),
                messages.stream().map(OpenAiCompatibleClient::toWire).toList(),
                properties.temperature());

        ChatCompletionResponse response = restClient.post()
                .uri("/chat/completions")
                .contentType(MediaType.APPLICATION_JSON)
                .body(request)
                .retrieve()
                .body(ChatCompletionResponse.class);

        if (response == null || response.choices() == null || response.choices().isEmpty()) {
            throw new LlmException("The model returned no choices");
        }
        if (response.usage() != null) {
            log.debug("Tokens: {} in, {} out",
                    response.usage().promptTokens(), response.usage().completionTokens());
        }
        return fromWire(response.choices().getFirst().message());
    }

    static WireMessage toWire(Message message) {
        return switch (message) {
            case Message.System m -> new WireMessage("system", m.content(), null, null);
            case Message.User m -> new WireMessage("user", m.content(), null, null);
            case Message.Assistant m -> new WireMessage("assistant", m.content(),
                    m.toolCalls().stream()
                            .map(c -> new WireMessage.WireToolCall(c.id(), "function",
                                    new WireMessage.Function(c.name(), c.argumentsJson())))
                            .toList(),
                    null);
            case Message.ToolResult m -> new WireMessage("tool", m.content(), null, m.toolCallId());
        };
    }

    static Message.Assistant fromWire(WireMessage message) {
        List<ToolCall> calls = message.toolCalls() == null ? List.of()
                : message.toolCalls().stream()
                        .map(c -> new ToolCall(c.id(), c.function().name(), c.function().arguments()))
                        .toList();
        return new Message.Assistant(message.content(), calls);
    }
}
```

The constructor builds the `RestClient` once, from the `RestClient.Builder` Spring Boot provides (it comes with Boot's Jackson setup already applied):

- **HTTP/1.1, on purpose.** `JdkClientHttpRequestFactory` uses the JDK's own `java.net.http.HttpClient`, which prefers HTTP/2. On a plain `http://` URL (Ollama, and WireMock in your tests) it asks the server to *upgrade* the connection to HTTP/2. Some servers handle that badly, and WireMock rejects it, so the request fails with an error such as `EOF reached while reading` or `RST_STREAM`. Fixing the version to HTTP/1.1 avoids the upgrade. OpenAI is fine with HTTP/1.1 too.
- **A 120-second read timeout.** The read timeout is how long to wait for the response once the request is sent. A local model on a laptop can take a minute to write a long reply, so a short timeout would fail requests that were working. If the model server isn't running at all, you find out at once, because the *connection* is refused.
- **`baseUrl` and the `Authorization` header** are set once, so each request only names the path. OpenAI requires `Bearer <key>`; Ollama ignores it.

`chat` does four things:

1. **Converts** each `Message` to a `WireMessage` and builds the request body.
2. **Posts** it. `retrieve()` turns any `4xx` or `5xx` response into an exception (`HttpClientErrorException`, `HttpServerErrorException`), so a wrong model name or a bad key fails loudly.
3. **Checks** there's a reply. `choices` is a list because the API can return several alternative replies; you only ever ask for one, so you take the first.
4. **Logs** the token usage at debug level, and converts the reply back to a `Message.Assistant`.

`toWire` is where the sealed interface earns its place: the `switch` covers all four kinds, with no `default`. `toWire` and `fromWire` are `static` and package-private: pure conversions, easy to test, invisible outside the package.

### 8. Test the client with WireMock

Running a real model in every build would be slow and unpredictable. You don't need one to test the client. What matters is that it sends the right JSON and reads the reply correctly, and a fake server that returns a fixed response proves both.

Create `src/test/java/com/example/jobagent/llm/OpenAiCompatibleClientTest.java`:

```java
package com.example.jobagent.llm;

import com.github.tomakehurst.wiremock.junit5.WireMockExtension;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.RegisterExtension;
import org.springframework.web.client.RestClient;

import java.time.Duration;
import java.util.List;

import static com.github.tomakehurst.wiremock.client.WireMock.*;
import static com.github.tomakehurst.wiremock.core.WireMockConfiguration.wireMockConfig;
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

class OpenAiCompatibleClientTest {

    @RegisterExtension
    static WireMockExtension server = WireMockExtension.newInstance()
            .options(wireMockConfig().dynamicPort())
            .build();

    OpenAiCompatibleClient client;

    @BeforeEach
    void setUp() {
        var properties = new LlmProperties(
                server.baseUrl() + "/v1", "test-key", "test-model", 0.2, Duration.ofSeconds(5));
        client = new OpenAiCompatibleClient(RestClient.builder(), properties);
    }

    @Test
    void sendsTheConversationAndReadsTheReply() {
        server.stubFor(post("/v1/chat/completions").willReturn(okJson("""
                {
                  "choices": [{
                    "message": { "role": "assistant", "content": "Hello! How can I help?" },
                    "finish_reason": "stop"
                  }],
                  "usage": { "prompt_tokens": 20, "completion_tokens": 6 }
                }
                """)));

        Message.Assistant reply = client.chat(List.of(
                new Message.System("You are helpful."),
                new Message.User("Hi")));

        assertThat(reply.content()).isEqualTo("Hello! How can I help?");
        assertThat(reply.hasToolCalls()).isFalse();

        server.verify(postRequestedFor(urlEqualTo("/v1/chat/completions"))
                .withHeader("Authorization", equalTo("Bearer test-key"))
                .withRequestBody(equalToJson("""
                        {
                          "model": "test-model",
                          "temperature": 0.2,
                          "messages": [
                            { "role": "system", "content": "You are helpful." },
                            { "role": "user", "content": "Hi" }
                          ]
                        }
                        """)));
    }

    @Test
    void readsToolCallsWhenTheModelAsksForThem() {
        server.stubFor(post("/v1/chat/completions").willReturn(okJson("""
                {
                  "choices": [{
                    "message": {
                      "role": "assistant",
                      "content": null,
                      "tool_calls": [{
                        "id": "call_1",
                        "type": "function",
                        "function": { "name": "search_jobs", "arguments": "{\\"keywords\\":\\"java\\"}" }
                      }]
                    },
                    "finish_reason": "tool_calls"
                  }]
                }
                """)));

        Message.Assistant reply = client.chat(List.of(new Message.User("Find me Java jobs")));

        assertThat(reply.toolCalls()).containsExactly(
                new ToolCall("call_1", "search_jobs", "{\"keywords\":\"java\"}"));
    }

    @Test
    void anEmptyResponseIsAnError() {
        server.stubFor(post("/v1/chat/completions").willReturn(okJson("""
                { "choices": [] }
                """)));

        assertThatThrownBy(() -> client.chat(List.of(new Message.User("Hi"))))
                .isInstanceOf(LlmException.class)
                .hasMessageContaining("no choices");
    }
}
```

- **`WireMockExtension` with `dynamicPort()`** starts a real HTTP server on a free port before the tests and stops it afterwards. `server.baseUrl()` gives you its address. Because the field is `static`, one server serves every test in the class, and its stubs are reset between tests.
- **`stubFor(post(...).willReturn(okJson(...)))`** says "when a POST arrives at this path, reply `200` with this JSON".
- **No Spring context.** The test builds the client itself from `RestClient.builder()` and an `LlmProperties`. That's the benefit of constructor injection: the class is plain Java, and the test runs in well under a second.

What each test proves:

- **`sendsTheConversationAndReadsTheReply`** checks both directions. The reply is read into a `Message.Assistant` with no tool calls. Then `server.verify(...)` checks what was *sent*: the right path, the `Bearer` header, and a body equal to the expected JSON. `equalToJson` ignores formatting and field order, but by default it does **not** allow extra fields, so this also proves `@JsonInclude(NON_EMPTY)` works: no `"tool_calls": []` or `"tool_call_id": null` on the messages.
- **`readsToolCallsWhenTheModelAsksForThem`** feeds in a reply shaped like a real tool call: `content` is `null`, and the arguments are a JSON object *inside a string* (hence the escaped quotes). It proves `fromWire` unpacks that into a `ToolCall`. Guide 02 depends on this.
- **`anEmptyResponseIsAnError`** proves an empty `choices` list becomes an `LlmException` with a clear message, rather than a `NoSuchElementException` from `getFirst()`.

**Run them in IntelliJ:** click the green arrow in the gutter next to `class OpenAiCompatibleClientTest` → **Run 'OpenAiCompatibleClientTest'**. You should see three green ticks.

**Terminal alternative** (in PowerShell, type `.\mvnw` instead of `./mvnw`):

```bash
./mvnw test -Dtest=OpenAiCompatibleClientTest
```

Try deleting `.version(HttpClient.Version.HTTP_1_1)` from the client and running the tests again. They fail with the HTTP/2 upgrade error described in step 7. Put it back.

### 9. Your profile, kept out of git

Your profile has two halves, in two files in the project root:

| File | What's in it | Who reads it |
|---|---|---|
| `profile.yml` | **Hard filters**: keywords, location, radius, minimum salary | Java. From guide 03, jobs that fail these are dropped before the model sees them. |
| `profile.md` | **Soft preferences**: your experience, what you want, your deal-breakers, as prose | The model, in the system prompt |

Both are personal, so neither is committed. Instead you commit **example** files that show the shape, and each person copies them.

Create `profile.example.yml` in the project root:

```yaml
# Copy to profile.yml and make it yours. profile.yml is git-ignored.
# These are HARD filters: Java enforces them, the model never sees a job that fails them.
profile:
  keywords:
    - java
    - spring boot
  location: Glasgow
  radius-miles: 25
  salary-min: 45000
  # Many adverts don't state a salary. true = keep them (flagged), false = drop them.
  include-unstated-salary: true
  # Drop any job whose title or company contains one of these (case-insensitive)
  exclude-terms:
    - recruitment
    - graduate
  # The free-text half of your profile
  about-file: ./profile.md
```

And `profile.example.md`:

```markdown
<!-- Copy to profile.md and make it yours. profile.md is git-ignored.
     The model reads this. Never put contact details here: no name, email, phone or address. -->

## Experience
Eight years as a Java developer, mostly Spring Boot back ends for public-sector and
higher-education systems. Comfortable with SQL, REST APIs, testing and CI.
Some team-lead experience (three developers).

## What I'm looking for
- A senior or lead back-end role, Java or Kotlin
- Products I can care about: education, health, public good
- Hybrid working, at most two days a week in the office

## Deal-breakers
- Pure front-end roles
- Gambling, defence, or high-frequency trading
- On-call rotas more than one week in six
```

Write `profile.md` the way you'd brief a recruiter you trust: what you're good at, what you want, what you won't do. Don't paste your CV in. The model doesn't need your employment history line by line, and anything in this file is sent to the model on every turn.

Add the real files to the end of `.gitignore`, **before** you create them:

```
### Your personal profile (never commit it) ###
profile.yml
profile.md

### Local database ###
data/
```

(`data/` is for the H2 database file you'll add in guide 03. Adding it now means you can't forget.)

Now copy the examples and make them yours:

```bash
cp profile.example.yml profile.yml
cp profile.example.md profile.md
```

Run `git status`. You should see the two example files, but not `profile.yml` or `profile.md`.

### 10. Load the profile

Bind the hard filters with `profile/CandidateProfile.java`:

```java
package com.example.jobagent.profile;

import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;
import org.springframework.validation.annotation.Validated;

import java.util.List;

/**
 * The hard-filter half of your profile, bound from profile.yml.
 * Java enforces these; the model never gets a say.
 */
@Validated
@ConfigurationProperties("profile")
public record CandidateProfile(
        @NotEmpty List<String> keywords,
        @NotBlank String location,
        @Min(0) int radiusMiles,
        @Min(0) int salaryMin,
        @DefaultValue("true") boolean includeUnstatedSalary,
        @DefaultValue List<String> excludeTerms,
        @DefaultValue("./profile.md") String aboutFile) {
}
```

- **`@NotEmpty keywords` and `@NotBlank location`** are what turn a missing `profile.yml` into a clear start-up failure. Without the file, nothing binds, validation fails, and the message names `profile.keywords`.
- **`@DefaultValue`** gives a record component a value when the property is missing. On a `List` with no value, it means "an empty list", not `null`.
- `includeUnstatedSalary` and `excludeTerms` aren't used until guide 03, when Java starts filtering jobs.

Then a service that gives the rest of the app both halves, `profile/ProfileService.java`:

```java
package com.example.jobagent.profile;

import org.springframework.stereotype.Service;

import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.file.Files;
import java.nio.file.NoSuchFileException;
import java.nio.file.Path;

/** Gives the rest of the app both halves of your profile. */
@Service
public class ProfileService {

    private final CandidateProfile profile;

    public ProfileService(CandidateProfile profile) {
        this.profile = profile;
    }

    public CandidateProfile hardFilters() {
        return profile;
    }

    /** The free-text half, read fresh each time so edits apply without a restart. */
    public String aboutMe() {
        Path path = Path.of(profile.aboutFile());
        try {
            return Files.readString(path).strip();
        } catch (NoSuchFileException e) {
            throw new IllegalStateException(
                    "Profile text not found at " + path.toAbsolutePath()
                            + ". Copy profile.example.md to profile.md.", e);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }
}
```

- **`aboutMe()` reads the file each time it's called**, so when you edit `profile.md`, the next conversation picks it up without restarting the app.
- **A missing file gets a message that says how to fix it**, including the absolute path it looked for. A relative path like `./profile.md` is resolved against the folder the app runs in, which isn't always the one you think. Seeing the full path makes that obvious.
- The profile is **not** something the model can change. There's no setter, and the agent will never have a tool for it. You edit your goals by hand.

### 11. Tests that ignore your real profile

The generated `JobSearchAgentApplicationTests` starts the whole application. Right now it would load *your* `profile.yml`, so the test's result would depend on what you wrote there, and on a fresh clone (with no `profile.yml`) it would fail. Tests need a fixed profile of their own.

Create `src/test/resources/application-test.yml`:

```yaml
# Used by tests that start the whole application (@ActiveProfiles("test")).
# A fixed profile, so tests never depend on your real profile.yml.
profile:
  keywords: [java]
  location: Glasgow
  radius-miles: 20
  salary-min: 40000
  include-unstated-salary: true
  exclude-terms: [recruitment]
  about-file: src/test/resources/profile-test.md

llm:
  base-url: http://localhost:1/v1   # nothing listens here: tests must never reach a real model
```

And `src/test/resources/profile-test.md`:

```markdown
A Java developer who wants a back-end role in Glasgow.
```

A file called `application-test.yml` is only read when the `test` Spring profile is active, and **profile-specific files win over the imported `profile.yml`**. So with the `test` profile on, every value here replaces yours. Lists are replaced whole, not merged: `keywords` becomes `[java]`, not your keywords plus `java`.

The `llm.base-url` points at port 1, where nothing listens. If a test ever calls the real client by mistake, it fails at once instead of quietly talking to your Ollama.

Now replace the generated test with `JobSearchAgentApplicationTests.java`:

```java
package com.example.jobagent;

import com.example.jobagent.profile.CandidateProfile;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
@ActiveProfiles("test")
class JobSearchAgentApplicationTests {

    @Autowired
    CandidateProfile profile;

    @Test
    void bindsTheTestProfileNotYourRealOne() {
        assertThat(profile.location()).isEqualTo("Glasgow");
        assertThat(profile.salaryMin()).isEqualTo(40000);
        assertThat(profile.keywords()).containsExactly("java");
        assertThat(profile.excludeTerms()).containsExactly("recruitment");
    }
}
```

This still proves the application context starts (every bean is created, every `@Validated` record passes), which is what the generated `contextLoads` test did. It also proves the override works. `containsExactly("java")` fails if any of your own keywords leak through, and `salaryMin` is `40000`, not the `45000` from the example profile. To see it, change `salary-min` in your `profile.yml` to something else and run the test: it still passes.

### 12. The system prompt

The model needs your profile on every turn, so it goes in the system prompt. Create `agent/SystemPrompt.java`:

```java
package com.example.jobagent.agent;

import com.example.jobagent.profile.CandidateProfile;
import com.example.jobagent.profile.ProfileService;
import org.springframework.stereotype.Component;

import java.time.LocalDate;

/** Builds the instructions the model sees at the start of every conversation. */
@Component
public class SystemPrompt {

    private final ProfileService profileService;

    public SystemPrompt(ProfileService profileService) {
        this.profileService = profileService;
    }

    public String build(LocalDate today) {
        CandidateProfile p = profileService.hardFilters();
        return """
                You are a job-search assistant working for one person, described below.
                Help them find jobs that suit them and explain clearly why each one fits or doesn't.
                Be concise. Never invent jobs, salaries or companies.

                Today's date: %s

                ## Their search settings
                Keywords: %s
                Location: %s (within %d miles)
                Minimum salary: £%,d

                ## About them, in their own words
                %s
                """.formatted(
                today,
                String.join(", ", p.keywords()),
                p.location(), p.radiusMiles(),
                p.salaryMin(),
                profileService.aboutMe());
    }
}
```

- **A role and a job** in the first line, then rules. "Never invent jobs, salaries or companies" matters: a model asked for jobs with no tools to find any will happily make some up. In guide 02 it gets tools, and this rule pushes it to use them.
- **Today's date.** The model has no clock. Without the date it can't judge whether an advert's closing date has passed.
- **Markdown headings** split the prompt into sections. Models read structure well, and it keeps your words ("in their own words") apart from the instructions.
- **`%,d`** formats `45000` as `45,000`, with the grouping separator of the JVM's default locale.
- **`today` is a parameter**, not `LocalDate.now()` inside the method. The caller passes the real date; a test passes a fixed one and can assert on it.

Test it with `src/test/java/com/example/jobagent/agent/SystemPromptTest.java`:

```java
package com.example.jobagent.agent;

import com.example.jobagent.profile.CandidateProfile;
import com.example.jobagent.profile.ProfileService;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.time.LocalDate;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

class SystemPromptTest {

    @TempDir
    Path dir;

    @Test
    void includesTheSearchSettingsAndTheProfileText() throws IOException {
        Path about = Files.writeString(dir.resolve("profile.md"), "I love Spring Boot.");
        var prompt = new SystemPrompt(new ProfileService(profile(about)));

        String text = prompt.build(LocalDate.of(2026, 11, 30));

        assertThat(text)
                .contains("Today's date: 2026-11-30")
                .contains("Keywords: java, kotlin")
                .contains("Location: Glasgow (within 25 miles)")
                .contains("Minimum salary: £45,000")
                .contains("I love Spring Boot.");
    }

    private static CandidateProfile profile(Path about) {
        return new CandidateProfile(List.of("java", "kotlin"), "Glasgow", 25, 45000,
                true, List.of(), about.toString());
    }
}
```

- **`@TempDir`** gives each test a fresh, empty folder that JUnit deletes afterwards. The test writes its own `profile.md` there, so it never touches yours.
- **No Spring.** `SystemPrompt` and `ProfileService` are plain objects with constructors, so the test builds them directly.
- It checks each piece of the profile reaches the prompt, formatted as the model will see it. It doesn't compare the whole text, so you can reword the instructions without breaking the test.

You'll add a second test, for a missing `profile.md`, in the exercises.

### 13. A console chat

Time to talk to the model. Create `console/ConsoleChat.java`:

```java
package com.example.jobagent.console;

import com.example.jobagent.agent.SystemPrompt;
import com.example.jobagent.llm.ChatModelClient;
import com.example.jobagent.llm.Message;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Component;

import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

/** A chat in the terminal. Only runs with jobagent.console.enabled=true. */
@Component
@ConditionalOnProperty(name = "jobagent.console.enabled", havingValue = "true")
public class ConsoleChat implements CommandLineRunner {

    private final ChatModelClient model;
    private final SystemPrompt systemPrompt;

    public ConsoleChat(ChatModelClient model, SystemPrompt systemPrompt) {
        this.model = model;
        this.systemPrompt = systemPrompt;
    }

    @Override
    public void run(String... args) {
        List<Message> conversation = new ArrayList<>();
        conversation.add(new Message.System(systemPrompt.build(LocalDate.now())));

        var in = new Scanner(System.in);
        System.out.println("Job search agent. Type a message, or 'quit' to exit.");
        while (true) {
            System.out.print("\nyou> ");
            if (!in.hasNextLine()) {
                return;
            }
            String line = in.nextLine().strip();
            if (line.equalsIgnoreCase("quit")) {
                return;
            }
            if (line.isEmpty()) {
                continue;
            }
            conversation.add(new Message.User(line));
            Message.Assistant reply = model.chat(conversation);
            conversation.add(reply);
            System.out.println("\nagent> " + reply.content());
        }
    }
}
```

- **`CommandLineRunner`**: Spring Boot calls `run` once the application has started.
- **`@ConditionalOnProperty`**: the bean only exists when `jobagent.console.enabled=true`. It's `false` in `application.properties`, so the chat never starts in tests (where it would sit waiting for input forever) or when the app runs as a web server in guide 05.
- **The conversation is a plain `ArrayList`**, and this is statelessness in practice: the system prompt goes in first, each line you type is appended, the whole list is sent, and the reply is appended too, so the model sees it next time. Remove `conversation.add(reply)` and the model forgets everything it said.
- **The system prompt is built once**, when the chat starts. If you edit `profile.md`, start a new chat to pick it up.
- `hasNextLine()` returns `false` when input ends (<kbd>Ctrl</kbd>+<kbd>D</kbd>, or a closed pipe), so the loop ends cleanly instead of throwing.
- It depends on `ChatModelClient`, not `OpenAiCompatibleClient`. Spring injects the only implementation there is.

**Create a run configuration in IntelliJ.** The chat needs two program arguments, and you'll run it often, so save them:

1. **Run → Edit Configurations…** → **+** → **Spring Boot** (IntelliJ Ultimate) or **Application** (Community edition).
2. **Name:** `Console chat`.
3. **Main class:** `com.example.jobagent.JobSearchAgentApplication`.
4. **Program arguments** (in Community, it's a field; in Ultimate, open **Modify options → Program arguments** if it isn't shown):
   ```
   --jobagent.console.enabled=true --spring.main.web-application-type=none
   ```
5. **Working directory:** the project folder (`$PROJECT_DIR$`, normally the default). This is where `./profile.yml` and `./profile.md` are looked for.
6. **OK**.

The two arguments:

- `--jobagent.console.enabled=true` creates the `ConsoleChat` bean. Command-line arguments override `application.properties`.
- `--spring.main.web-application-type=none` stops Spring Boot starting its web server. You don't need one for a console chat, and without this argument, typing `quit` ends `run` but the web server keeps the JVM alive, so the program never exits.

**Terminal alternative.** Build the jar, then run it from the project folder with the same arguments:

```bash
./mvnw package -DskipTests
java -jar target/job-search-agent-0.0.1-SNAPSHOT.jar --jobagent.console.enabled=true --spring.main.web-application-type=none
```

### 14. Try it

Make sure Ollama is running (`ollama list` should show `qwen3:8b`), then select **Console chat** in the run configuration drop-down and click **Run**. The Run tool window shows the Spring Boot log, then the prompt. Click in the Run window to type.

The model's words are different every time, so your conversation will differ. It will look something like this:

```
Job search agent. Type a message, or 'quit' to exit.

you> What kind of job am I looking for?

agent> You're after a senior or lead back-end role in Java or Kotlin, within 25 miles of
Glasgow, paying at least £45,000. You'd like hybrid working with no more than two office
days a week, and a product in education, health or the public good. You'd rule out pure
front-end roles, gambling, defence and high-frequency trading, and heavy on-call rotas.

you> Would a front-end React job at a betting company suit me?

agent> No. It fails on two of your deal-breakers: it's a pure front-end role, and it's in
gambling.

you> quit
```

Two things to notice:

- **The model knows your profile** without you mentioning it. That's the system prompt.
- **The second answer depends on the first.** "Suit me" only makes sense because the whole conversation was sent again.

Now ask it to find you some jobs. It can't: it has no tools and no internet. A good reply says so. A worse one invents jobs, despite the instruction not to. That's what guide 02 fixes.

To see the token usage the client logs, add `--logging.level.com.example.jobagent.llm=debug` to the program arguments. Each turn logs a line like `Tokens: 312 in, 85 out`. Watch the "in" number grow with every turn: that's the whole conversation being re-sent.

**Run every test in IntelliJ:** right-click `src/test/java` → **Run 'All Tests'**.

**Terminal alternative:**

```bash
./mvnw test
```

---

## Your turn

### Exercise 1: switch to OpenAI

The concepts section promised that switching provider is configuration only. Prove it.

1. Create a Spring profile called `openai` that points the client at `https://api.openai.com/v1`, uses the model `gpt-4.1-mini`, and reads the API key from an environment variable called `OPENAI_API_KEY`. Leave the temperature and timeout as they are.
2. Get an API key from the OpenAI platform (this needs an account with billing set up; check OpenAI's pricing first).
3. Run the console chat against OpenAI, without changing any Java code, and without putting your key in any file in the project.

<details>
<summary>Hint</summary>

A file called `application-<profile>.properties` is only read when that profile is active, and its values override `application.properties`. Spring resolves `${NAME}` in a property value from environment variables, among other places.

</details>

<details>
<summary>Solution</summary>

Create `src/main/resources/application-openai.properties`:

```properties
llm.base-url=https://api.openai.com/v1
llm.api-key=${OPENAI_API_KEY}
llm.model=gpt-4.1-mini
```

Only the three provider settings change. `llm.temperature` and `llm.timeout` come from `application.properties`.

**In IntelliJ:** copy the `Console chat` run configuration (the **Copy Configuration** icon in **Edit Configurations…**), name it `Console chat (OpenAI)`, and:

- add `--spring.profiles.active=openai` to the program arguments;
- under **Environment variables**, add `OPENAI_API_KEY=<your key>`.

Don't tick **Store as project file** on that run configuration. A stored run configuration is saved under `.run/` in the project, environment variables included, and could be committed. Unstored ones live in `.idea/`, which is git-ignored.

**Terminal alternative:**

```bash
export OPENAI_API_KEY=<your key>
java -jar target/job-search-agent-0.0.1-SNAPSHOT.jar --spring.profiles.active=openai --jobagent.console.enabled=true --spring.main.web-application-type=none
```

(In PowerShell: `$env:OPENAI_API_KEY="<your key>"`.)

Ask the same questions as in step 14. Replies usually arrive faster. Remember what's being sent: the system prompt, so your search settings and `profile.md`, goes to OpenAI on every turn.

If you try a different OpenAI model and get a `400` that mentions `temperature`, that model doesn't accept a temperature setting. This client always sends one (`temperature` is a `double` in `LlmProperties`, so leaving the property out would send `0.0`), so stay with `gpt-4.1-mini` for this series and check OpenAI's model docs before switching.

</details>

### Exercise 2: test the missing-file message

`ProfileService.aboutMe()` throws an `IllegalStateException` that tells you to copy `profile.example.md` when `profile.md` is missing. Nothing tests that yet. Add a test to `SystemPromptTest` that builds a prompt whose profile points at a file that doesn't exist, and checks the exception message says how to fix it.

<details>
<summary>Hint</summary>

`dir.resolve("missing.md")` is a path inside the temporary folder that nothing has created. `assertThatThrownBy` is in `org.assertj.core.api.Assertions`.

</details>

<details>
<summary>Solution</summary>

Add the import:

```java
import static org.assertj.core.api.Assertions.assertThatThrownBy;
```

And the test:

```java
    @Test
    void explainsHowToFixAMissingProfileFile() {
        var prompt = new SystemPrompt(new ProfileService(profile(dir.resolve("missing.md"))));

        assertThatThrownBy(() -> prompt.build(LocalDate.now()))
                .hasMessageContaining("Copy profile.example.md to profile.md");
    }
```

It tests through `SystemPrompt`, because that's where a missing file is actually discovered: the app starts without `profile.md`, and fails when a conversation begins. The test checks the part of the message that tells you what to do, not the absolute path, which differs on every machine.

</details>

---

## Checkpoint

All tests pass:

```bash
./mvnw test
```

```
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
```

(5 from the steps: 3 in `OpenAiCompatibleClientTest`, 1 in `JobSearchAgentApplicationTests` and 1 in `SystemPromptTest`; plus 1 from exercise 2, the second `SystemPromptTest`.)

You can chat with `qwen3:8b` in the console, it knows your profile, and one Spring profile switches it to OpenAI.

Your project should look like this:

```
job-search-agent/
├── pom.xml
├── profile.example.md
├── profile.example.yml
├── profile.md                 (yours, git-ignored)
├── profile.yml                (yours, git-ignored)
└── src/
    ├── main/
    │   ├── java/com/example/jobagent/
    │   │   ├── JobSearchAgentApplication.java
    │   │   ├── agent/
    │   │   │   └── SystemPrompt.java
    │   │   ├── console/
    │   │   │   └── ConsoleChat.java
    │   │   ├── llm/
    │   │   │   ├── ChatModelClient.java
    │   │   │   ├── LlmException.java
    │   │   │   ├── LlmProperties.java
    │   │   │   ├── Message.java
    │   │   │   ├── OpenAiCompatibleClient.java
    │   │   │   ├── ToolCall.java
    │   │   │   └── wire/
    │   │   │       ├── ChatCompletionRequest.java
    │   │   │       ├── ChatCompletionResponse.java
    │   │   │       └── WireMessage.java
    │   │   └── profile/
    │   │       ├── CandidateProfile.java
    │   │       └── ProfileService.java
    │   └── resources/
    │       ├── application-openai.properties
    │       └── application.properties
    └── test/
        ├── java/com/example/jobagent/
        │   ├── JobSearchAgentApplicationTests.java
        │   ├── agent/
        │   │   └── SystemPromptTest.java
        │   └── llm/
        │       └── OpenAiCompatibleClientTest.java
        └── resources/
            ├── application-test.yml
            └── profile-test.md
```

---

## Common errors

**`I/O error on POST request for "http://localhost:11434/v1/chat/completions": Connection refused`**
Ollama isn't running. Start it (open the Ollama app, or `ollama serve` in a terminal) and check with `ollama list`. The chat ends when this happens, because nothing catches the exception yet (guide 02 adds a `catch` so the chat survives): start it again once Ollama is up.

**`404 Not Found` on `POST .../chat/completions`, from Ollama**
The model named in `llm.model` hasn't been downloaded, or the name is spelled differently. Run `ollama list` and compare. `ollama pull qwen3:8b` fixes it.

**`I/O error on POST request ... EOF reached while reading` (or a message mentioning `RST_STREAM`) in `OpenAiCompatibleClientTest`**
The JDK `HttpClient` tried to upgrade the plain `http://` connection to HTTP/2, and WireMock refused. Check the client builds its `HttpClient` with `.version(HttpClient.Version.HTTP_1_1)`.

**`I/O error on POST request ... Request cancelled`**
The model took longer than `llm.timeout` to reply, and the client gave up. A local model on a CPU can be slow, especially on the first request, when it loads into memory. Run `ollama ps` while the model is loaded: `100% CPU` in the `PROCESSOR` column means no GPU is helping. Try the request again, or raise the timeout by adding `--llm.timeout=5m` to the run configuration's program arguments.

**`Binding to target ... CandidateProfile failed` with `Property: profile.keywords ... must not be empty`**
There's no `profile.yml` where the app is running, or it has no `keywords`. Copy `profile.example.yml` to `profile.yml` in the project root, and check the run configuration's working directory is the project folder.

**`Profile text not found at /some/path/profile.md. Copy profile.example.md to profile.md.`**
The app started, but `profile.md` isn't at the path shown. Either create it, or set `about-file` in `profile.yml` to where it really is.

**`Could not resolve placeholder 'OPENAI_API_KEY' in value "${OPENAI_API_KEY}"`**
You activated the `openai` profile but the environment variable isn't set in the process that runs the app. In IntelliJ, set it in the run configuration's **Environment variables**. In a terminal, `export` it in the same shell.

**`401 Unauthorized` from `api.openai.com`**
The key is wrong, revoked, or has a stray space or quote around it. Check it on the OpenAI platform.

**The console chat never starts: the app logs `Tomcat started on port 8080` and waits**
`jobagent.console.enabled=true` isn't reaching the app. Check it's in **Program arguments**, not **VM options** (VM options need `-D`, not `--`).

**After typing `quit`, the program doesn't exit**
You left out `--spring.main.web-application-type=none`, so the web server is still running. Stop it with the red square, and add the argument.

**`Web server failed to start. Port 8080 was already in use.`**
The same cause: without `--spring.main.web-application-type=none` every console run starts a web server, and a second run clashes with the first. Add the argument.

**`SystemPromptTest` fails: expected `Minimum salary: £45,000` but the text has `£45.000` (or `£45 000`)**
`%,d` uses the grouping separator of your JVM's default locale, and the test assumes a comma (UK or US English). Run the tests with `-Duser.language=en -Duser.country=GB`, or set the same in IntelliJ's JUnit run configuration template.

**The reply starts with `<think>` and a page of reasoning**
`qwen3` is a thinking model, and your Ollama version is putting its reasoning in the reply's content. It's harmless, if noisy. Check Ollama's docs for its thinking setting.

**`Cannot resolve method 'println'` after an import change**
You imported `com.example.jobagent.llm.Message.System`, so `System` now means the record. Remove the import and write `Message.System`.

---

## Recap

- A **chat model predicts text**. It's **stateless**: every request carries the whole conversation, and your code owns that list.
- A conversation is a list of **messages with roles**: `system` (your instructions, sent every time), `user`, `assistant`, and (from guide 02) `tool`.
- Models count in **tokens**. The **context window** limits how much fits in one request, and hosted providers charge for every token, including the conversation you re-send each turn.
- **Low temperature** (0.2 here) makes replies focused and repeatable, which is what an agent wants.
- **One OpenAI-compatible API** serves Ollama and OpenAI, so the provider is three properties in a Spring profile.
- **Local models** keep your data on your machine and cost nothing per request; **hosted models** are usually faster and better. Either way, the model only sees `profile.md`, never your CV or contact details.
- **Keep the domain and the wire format apart:** a sealed `Message` interface for your code, `llm.wire` records for the JSON.
- The JDK `HttpClient` needs **HTTP/1.1** for plain `http://` servers like Ollama and WireMock, and a local model needs a **long read timeout**.
- **`ChatModelClient` is an interface** so tests can use fakes and guide 06 can swap in Spring AI.
- Personal settings live in **git-ignored files** loaded with `spring.config.import`, and **`application-test.yml`** gives tests a fixed profile that overrides yours.

### Interview angle

<details>
<summary>"An LLM API is stateless. What does that mean for an application built on it?"</summary>

The model keeps nothing between requests, so the application must send the whole relevant conversation every time: the system prompt, earlier user messages, and the model's own earlier replies. The application owns the conversation and must store it (in memory for a console, in a database for a real service). Because every request re-sends the history, cost and latency grow with the conversation's length, and eventually it won't fit in the context window, so the application has to trim or summarise old turns. It also means the application controls exactly what the model sees, which is useful for privacy and for testing.

</details>

<details>
<summary>"How would you unit-test code that calls an LLM?"</summary>

Split it in two. The HTTP client is tested against a fake server such as WireMock with fixed responses: check the request body, the headers, and how replies, tool calls and errors are parsed. Everything that *uses* the model depends on an interface, so its tests use a scripted fake that returns exactly the replies each test needs. Those tests are fast, offline and deterministic. Separately, a small number of behavioural evaluations run against the real model, outside the normal build, and check properties of its behaviour rather than exact text.

</details>

<details>
<summary>"When would you run a model locally rather than use a hosted API?"</summary>

When data must not leave your infrastructure, when you want no per-request cost, or when you need to work offline. The trade-offs are hardware (memory and ideally a GPU), slower responses on ordinary machines, and lower quality from smaller models, especially for multi-step reasoning and tool calling. Using an OpenAI-compatible API on both sides keeps the choice open: the same code can switch between them by configuration, and you can compare them on the same task.

</details>

<details>
<summary>"What goes in a system prompt, and what shouldn't?"</summary>

The model's role, its rules ("never invent jobs"), and the context it needs on every turn: here, the user's preferences and today's date. It should be built by code so it stays current. It shouldn't contain secrets, or personal data the task doesn't need, because it's sent with every request, possibly to a third party, and may appear in logs. And it isn't a security boundary: a rule in the prompt is a strong suggestion, not a guarantee, so anything that must never happen has to be enforced in code (guide 04).

</details>

### Further reading

- [Ollama](https://ollama.com): downloads, the model library, and the docs on its OpenAI compatibility and settings
- [OpenAI API reference: chat completions](https://platform.openai.com/docs/api-reference/chat)
- [Spring Framework reference: REST clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
- [Spring Boot reference: externalized configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html), including `spring.config.import` and profile-specific files
- [WireMock documentation](https://wiremock.org/docs/)
- [JEP 409: Sealed classes](https://openjdk.org/jeps/409)

**Next:** [02: Tools and the agent loop](02-tools-and-the-agent-loop.md). The model stops making things up and starts asking your code to search for jobs.

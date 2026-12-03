# 05: The Approval Queue, Chat UI and Scheduling

> Written for **Spring Boot 4.1.3**, **Spring AI 2.0.3** (guide 06 onwards) and **Java 25**. See the [series README](README.md) for version notes.

## What you'll learn

- The difference between **synchronous** approval (the agent waits for you) and **asynchronous** approval (the agent leaves a proposal and carries on), and why a web app needs the second
- A **pending-action queue** in which **approving is what runs the tool**
- What can go wrong between a proposal and its approval: an advert that has closed, a decision made twice, a tool that fails
- How to tell the model about a decision you made hours after it asked
- How to **store conversations** and send the model a **sliding window** of them, with big tool results stored small
- **Application events** as an extension point, using a sealed `AgentEvent` type
- **Server-Sent Events** (`SseEmitter`), and why they suit an agent's progress better than WebSockets or polling
- Running each agent turn on a **virtual thread**, one turn at a time per conversation
- A **scheduled daily run** that leaves proposals waiting for you
- Testing all of it: `@TestBean`, a clock you can move forward, a scripted model that reads ids at run time, and an event stream that never ends
- A Spring transaction trap: catching an exception doesn't rescue a transaction that is already marked for rollback

By the end you'll have the whole app in the browser: a chat page that shows the agent's steps as they happen, a panel of proposals waiting for you to approve, edit or reject, and (once you switch it on) a run every weekday morning that leaves new proposals for you to find.

---

## Concepts

### Waiting for a person: now or later

In guide 04 approval was **synchronous**. The agent called `shortlist_job`, `ConsoleApprovalGate` printed the proposal, and the loop **blocked** until you typed `y`, `n` or `e`. That works when you're sitting at the terminal.

It doesn't work in a web app, and it can't work for a run at 7 a.m. while you're asleep. An HTTP request can't sensibly stay open for hours waiting for a click, and nobody may be there to click at all.

| | Synchronous (guide 04) | Asynchronous (this guide) |
|---|---|---|
| While waiting | The agent loop is blocked | The run carries on and finishes; the proposal waits in the database |
| What the model is told | Your decision | "Saved for the user to approve later" |
| When the tool runs | Straight after "yes" | When you click Approve, maybe hours later |
| Survives a restart | No | Yes |
| Suits | A person watching a terminal | A browser, a scheduled run, a notification on your phone |

So a `CONFIRM` call now becomes a row in a **`pending_action`** table: which tool, its arguments, and a sentence describing the call for you. The model gets a tool result saying "waiting for the user", and carries on, usually by telling you there's something to approve.

### Approving is what runs the tool

The key design choice: **nothing happens when the model proposes**. A pending action is only a record of what the model wants to do. When you click Approve, the app takes the stored arguments (or your edited version), validates them again, and **runs the tool there and then**. When you click Reject, the tool's `onRejected` hook records your reason, exactly as in guide 04.

It's the same `ApprovalGate` interface as guide 04, with a third kind of `Decision`: `Deferred`, meaning "saved for later". Console mode still uses `ConsoleApprovalGate`. The web app gets a new `QueueApprovalGate`.

### What can go wrong between proposal and approval

A console approval happens a few seconds after the proposal. A queued one might happen days later, and by then the world has moved on. The approval code has to expect that:

| What happened | What the app does | Pending action's status |
|---|---|---|
| No search has returned the advert for over 14 days, so it has probably closed | Doesn't run the tool | `EXPIRED` |
| The job was shortlisted or rejected some other way in the meantime | Doesn't run the tool | `EXPIRED` |
| It was already approved or rejected (a second tab, a double click) | `409 Conflict` | Unchanged |
| Your edited arguments are invalid | `400 Bad Request`, nothing changes | Still `PENDING` |
| The tool ran and threw (say, a cover letter for a job that isn't on the shortlist) | Records the error | `FAILED` |
| The tool ran | | `APPROVED` |

Each tool decides what "stale" means for itself, through a new `staleReason` method on `Tool`.

### Telling the model afterwards

In guide 04 the model learnt your decision from the tool result. Now the tool result was "waiting for the user", and it was sent hours ago. That tool call has been answered, and you can't go back and change the answer.

So when you decide, the app adds a **system message** to the stored conversation. This one is from a run of the flow test in step 17, which searches the saved Adzuna adverts from guide 02's evals:

```
[Update from the app] Your request 1 (Shortlist "Senior Java Developer" at Clydeside Health Tech (Glasgow, Scotland, £55,000 to £65,000). Match 85%: Spring Boot, hybrid) was rejected by the user. Too far to commute
```

The next time you send a message in that conversation, the model sees this note in its history, and the system prompt tells it what such notes mean. It learns from the rejection as before, only later.

### Remembering conversations

Until now a conversation was a `List<Message>` in memory, gone when the app stopped. A web app needs conversations that survive a restart, that you can come back to, and that a scheduled run can leave behind for you. So every message is stored in a `message` table.

But you can't send a whole conversation to the model forever. Guide 01 explained the **context window**: the model can read only so many tokens at once, and a small local model's window is small. So each turn sends:

- the **system prompt**, rebuilt every turn (today's date, your current profile) and never stored;
- the **last N stored messages** (30 by default): a **sliding window**.

Two details make the window work:

1. **It must start at one of your messages.** Otherwise it could begin halfway through a turn, with a tool result whose tool call has been cut off. The chat API rejects a tool result that doesn't follow the assistant message that asked for it. So the service drops messages from the front of the window until the first one is a user message.
2. **Big tool results are stored small.** A search returns ten summaries with snippets, and an advert can run to thousands of words. The model needs all of it in the turn it asked for it, but a week later it only needs to know that it searched and what it found. So a tool can provide a shorter version for the history, `compactForHistory`. From the same test run: `[search_jobs found 6: #1 Senior Java Developer (Clydeside Health Tech, £55,000 to £65,000); #2 Java Developer (Northbet Gaming, £60,000 to £70,000); ...]`. **The model sees the full result in the turn it's produced; the history keeps the short version.**

> **Sidebar: summarising old turns.** A window drops old messages completely. Another approach is to ask the model to summarise the older part of the conversation, and send the summary instead ("Earlier, the user rejected two jobs as too far away..."). It keeps more meaning in fewer tokens, but costs an extra model call, and a summary can quietly lose or distort things. This app doesn't need it: what really matters (your shortlist and your rejections, with reasons) is stored in `tracked_job`, and `search_jobs` shows it to the model on every search. Keep important facts as data, not as conversation.

### Events: an extension point

Several parts of the app want to know what the agent is doing: the browser, to show progress, and in the appendix an email digest. The agent loop shouldn't know about any of them.

Spring has publish/subscribe built in: **application events**. Any bean can call `ApplicationEventPublisher.publishEvent(event)`, and every bean with an `@EventListener` method that accepts that event's type receives it. The publisher doesn't know who is listening, or whether anyone is. (Events used to have to extend Spring's `ApplicationEvent` class. Since Spring 4.2 any object will do, so plain records work.)

The agent's events are one **sealed interface** with a record for each kind: `Thinking`, `ToolStarted`, `ToolFinished`, `ApprovalRequested`, `ApprovalDecided`, `Replied`, `Failed` and `DailyRunFinished`. Sealed means the compiler knows the complete list. Adding a new listener (a notifier, metrics, an audit log) means writing one class; the loop doesn't change.

By default, listeners run **synchronously**, on the publisher's thread. That's fine here: passing an event on to a browser takes microseconds.

### Getting events to the browser: SSE, WebSockets or polling

The agent's steps happen on the server over many seconds, and the browser should show each one as it happens. Three common ways to do that:

| | Polling | WebSockets | Server-Sent Events (SSE) |
|---|---|---|---|
| How | The browser asks "anything new?" every few seconds | A two-way connection, upgraded from HTTP | One long HTTP response that the server keeps writing to |
| Direction | Browser asks, server answers | Both ways | Server to browser only |
| Delay | Up to the polling interval | Immediate | Immediate |
| Reconnecting | Not needed | You write it | Built into the browser's `EventSource` |
| Server side | An ordinary endpoint | A separate protocol and handler | An ordinary controller method returning `SseEmitter` |

The traffic here is one-way. The browser *sends* with ordinary `POST` requests and only needs to *listen* for progress. That is exactly what SSE is for. It's plain HTTP (`Content-Type: text/event-stream`), it needs no extra library at either end, and the browser reconnects by itself if the connection drops. On the wire it's readable text, one blank-line-separated event at a time:

```
event:ToolStarted
data:{"conversationId":7,"tool":"search_jobs","arguments":"{\"keywords\":\"java\"}"}

```

The app has **one global event stream**, `/api/events`, carrying every conversation's events, and the page ignores events for conversations it isn't showing. That's fine for a single-user app on your own machine. An app with several users would need a stream per user, filtered on the server, so nobody receives anyone else's events.

### A virtual thread for each agent turn

A turn can take a minute with a local model. If `POST /api/conversations/{id}/messages` waited for the reply, the page would show nothing until the end. So it returns **`202 Accepted`** at once and the turn runs in the background, with progress and the reply arriving over SSE.

What should the background work run on? A turn spends nearly all its time **waiting**: for the model, for Adzuna, for the database. That's what **virtual threads** (final in Java 21) were designed for. A virtual thread is cheap to create, and while it's blocked on I/O it doesn't hold on to an operating-system thread. So the app gives every turn its own virtual thread, and there's no pool size to choose.

**One turn at a time per conversation.** If you sent a second message while the first was still running, both turns would load the same history and then store their messages interleaved. So `ChatService` remembers which conversations are busy, and refuses a second message with `409 Conflict` until the first turn ends.

### The daily run

The goal from the plan: proposals waiting for you each morning. A `@Scheduled` method creates a new conversation, gives the agent a fixed prompt ("search for jobs that match my profile, propose the strong matches"), and finishes. Its proposals land in the same queue as proposals from a chat. Nobody is there to answer, which is why this needs the asynchronous queue: with guide 04's console gate it would wait for ever.

It's **off by default**. A scheduled agent uses the model (your laptop's power, or OpenAI credit) and calls Adzuna while nobody is watching. You switch it on deliberately.

### How it works in real agent systems

Production agents use both kinds of approval, depending on whether a person is present:

- **Coding agents in a terminal or editor** ask synchronously: "Run this command?" You're watching, and the agent can't sensibly continue without an answer.
- **Background agents** (one given a ticket to work on overnight, or a bot that updates dependencies) work asynchronously. Their "pending action" is usually a **pull request**: nothing reaches the main branch until a person reviews and merges it. Merging is what "runs the tool".
- **Operations and support agents** often post a proposal into a chat channel or ticket queue ("Restart the payments service?" with Approve and Deny buttons). The click triggers the action, normally after re-checking that it still makes sense, because the incident may have moved on: the same idea as `staleReason`.

The common parts are the ones you're about to build. The proposal is stored with enough context for a person to judge it. Approval re-validates, then executes. Every decision is recorded. The agent is told the outcome afterwards. Showing progress as it happens ("Searching... found 23 jobs... proposing 4") is standard too: people trust an agent more when they can see what it's doing.

> **In other frameworks:** some agent frameworks pause the *run itself* at an approval point, save its state, and resume that same run when the person answers. LangGraph, for example, can interrupt a graph and later resume it from a saved checkpoint. This app does something simpler: the run ends, the decision arrives later as a note in the conversation, and the model reads it on the next turn. Pausing is more precise. The note approach needs no saved execution state, and a decision made a week later still works. If you use a framework that pauses, check its docs for what happens to a paused run when the app restarts.

---

## Steps

This guide is long, so the steps are in four parts:

- **Part A** (steps 1–5): remembering conversations.
- **Part B** (steps 6–11): events and the approval queue.
- **Part C** (steps 12–19): the REST API, the event stream and the page.
- **Part D** (steps 20–22): the daily run.

Each part ends with the tests green.

## Part A: Remembering conversations

### 1. The schema

All three new tables go in one migration. `pending_action` isn't used until Part B, but it belongs with the others. Create `src/main/resources/db/migration/V2__conversations_and_approvals.sql`:

```sql
CREATE TABLE conversation (
    id         BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    title      VARCHAR(200) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL
);

-- Every message in every conversation, in order of id
CREATE TABLE message (
    id              BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    conversation_id BIGINT        NOT NULL,
    role            VARCHAR(20)   NOT NULL,
    content         VARCHAR(50000),
    tool_calls_json VARCHAR(20000),
    tool_call_id    VARCHAR(100),
    created_at      TIMESTAMP WITH TIME ZONE NOT NULL,
    CONSTRAINT fk_message_conversation FOREIGN KEY (conversation_id) REFERENCES conversation (id)
);

CREATE INDEX ix_message_conversation ON message (conversation_id, id);

-- A CONFIRM tool call waiting for (or past) a person's decision
CREATE TABLE pending_action (
    id              BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    conversation_id BIGINT        NOT NULL,
    tool_name       VARCHAR(100)  NOT NULL,
    arguments_json  VARCHAR(20000) NOT NULL,
    summary         VARCHAR(2000) NOT NULL,
    status          VARCHAR(20)   NOT NULL,
    outcome         VARCHAR(20000),  -- can include edited arguments, e.g. a whole cover letter
    created_at      TIMESTAMP WITH TIME ZONE NOT NULL,
    decided_at      TIMESTAMP WITH TIME ZONE,
    CONSTRAINT fk_pending_action_conversation FOREIGN KEY (conversation_id) REFERENCES conversation (id)
);

CREATE INDEX ix_pending_action_status ON pending_action (status, created_at);
```

- **`message` flattens the four kinds of `Message`** into one row shape. `role` says which kind it is. An assistant message's tool calls are stored as JSON in `tool_calls_json`; a tool result keeps the id of the call it answers in `tool_call_id`.
- **Order is the `id`**, an identity column, so messages come back in the order they were stored. Timestamps can tie; ids can't.
- **The index on `(conversation_id, id)`** serves the one query that matters: "the newest N messages of conversation X".
- **`content` is nullable**, because an assistant message that only calls tools has no text.

Guide 03 set `ddl-auto=validate`, so Hibernate checks the entities you're about to write against these tables, and refuses to start if they don't match.

### 2. Entities and repositories

Create the package `com.example.jobagent.conversation`. `conversation/Conversation.java`:

```java
package com.example.jobagent.conversation;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

import java.time.Instant;

@Entity
@Table(name = "conversation")
public class Conversation {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private Instant createdAt;

    protected Conversation() {
    }

    public Conversation(String title, Instant createdAt) {
        this.title = title;
        this.createdAt = createdAt;
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
    public Instant getCreatedAt() { return createdAt; }
}
```

`conversation/StoredMessage.java` (named so it doesn't clash with `llm.Message`):

```java
package com.example.jobagent.conversation;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

import java.time.Instant;

/** One {@link com.example.jobagent.llm.Message}, flattened into a row. */
@Entity
@Table(name = "message")
public class StoredMessage {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long conversationId;
    private String role;
    @Column(length = 50000)
    private String content;
    @Column(length = 20000)
    private String toolCallsJson;
    private String toolCallId;
    private Instant createdAt;

    protected StoredMessage() {
    }

    public StoredMessage(Long conversationId, String role, String content,
                         String toolCallsJson, String toolCallId, Instant createdAt) {
        this.conversationId = conversationId;
        this.role = role;
        this.content = content;
        this.toolCallsJson = toolCallsJson;
        this.toolCallId = toolCallId;
        this.createdAt = createdAt;
    }

    public Long getId() { return id; }
    public Long getConversationId() { return conversationId; }
    public String getRole() { return role; }
    public String getContent() { return content; }
    public String getToolCallsJson() { return toolCallsJson; }
    public String getToolCallId() { return toolCallId; }
    public Instant getCreatedAt() { return createdAt; }
}
```

The message holds the conversation's id as a plain `Long` rather than a `@ManyToOne`. Nothing here needs to walk from a message to its conversation object, and a plain column keeps the queries obvious.

`conversation/ConversationRepository.java`:

```java
package com.example.jobagent.conversation;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface ConversationRepository extends JpaRepository<Conversation, Long> {

    List<Conversation> findAllByOrderByCreatedAtDesc();
}
```

`conversation/StoredMessageRepository.java`:

```java
package com.example.jobagent.conversation;

import org.springframework.data.domain.Limit;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface StoredMessageRepository extends JpaRepository<StoredMessage, Long> {

    List<StoredMessage> findByConversationIdOrderById(Long conversationId);

    /** The newest messages first; reverse them to get the window in order. */
    List<StoredMessage> findByConversationIdOrderByIdDesc(Long conversationId, Limit limit);
}
```

A **`Limit`** parameter tells Spring Data how many rows to return, chosen at call time. So "the newest 30" is `findByConversationIdOrderByIdDesc(id, Limit.of(30))`, run as one `SELECT ... ORDER BY id DESC` with a row limit. The rows arrive newest first; the service reverses them.

`conversation/ConversationNotFoundException.java`:

```java
package com.example.jobagent.conversation;

public class ConversationNotFoundException extends RuntimeException {

    public ConversationNotFoundException(long id) {
        super("No conversation with id " + id);
    }
}
```

### 3. Keeping big tool results small

Add a third default method to the `Tool` interface:

```java
    /** How to store this tool's result in the conversation history. Override to keep big results small. */
    default String compactForHistory(String resultJson) {
        return resultJson;
    }
```

By default a result is stored as it is. Two tools have results worth shrinking.

In `SearchJobsTool`, add a `JsonMapper` to the constructor (import `tools.jackson.databind.json.JsonMapper`):

```java
    private final JobSearchService searchService;
    private final TrackedJobRepository trackedJobs;
    private final JsonMapper jsonMapper;

    public SearchJobsTool(JobSearchService searchService, TrackedJobRepository trackedJobs, JsonMapper jsonMapper) {
        this.searchService = searchService;
        this.trackedJobs = trackedJobs;
        this.jsonMapper = jsonMapper;
    }
```

and the override, which keeps each job's id, title, company and salary and drops the snippets:

```java
    /** Later turns only need to know what was found, not every snippet. */
    @Override
    public String compactForHistory(String resultJson) {
        Result result = jsonMapper.readValue(resultJson, Result.class);
        String jobs = result.jobs().stream()
                .map(j -> "#%d %s (%s, %s)".formatted(j.id(), j.title(), j.company(), j.salary()))
                .collect(Collectors.joining("; "));
        return "[search_jobs found %d: %s]".formatted(result.matched(), jobs);
    }
```

The ids stay because the model needs them later ("shortlist the second one"). In `GetJobDetailsTool`, the same constructor change (`JobRepository jobs, JsonMapper jsonMapper`, with the same import), and:

```java
    /** The whole advert was only needed for the turn that read it. */
    @Override
    public String compactForHistory(String resultJson) {
        JobDetails job = jsonMapper.readValue(resultJson, JobDetails.class);
        return "[get_job_details: read the full advert for #%d %s at %s]".formatted(job.id(), job.title(), job.company());
    }
```

An advert of several thousand characters becomes one line. If the model needs the details again, it can call `get_job_details` again.

There's a trap here. Not every result of `search_jobs` is a `Result`. When the model sends bad arguments, the **executor** answers with `{"error": "..."}` instead (guide 02), and `readValue(…, Result.class)` would throw on it. Small models send bad arguments often, so this isn't rare: one bad call would end the whole turn. Errors are short already, so the fix is never to compact them. Add a helper to `ToolExecutor`, next to its private `error` method, so the one class that writes errors is also the one that recognises them:

```java
    /** Error results are written by this class, not the tool, so tools can't parse them. */
    public static boolean isError(String resultJson) {
        return resultJson.startsWith("{\"error\":");
    }
```

Both places that compact a result (the conversation service in step 4, and the agent loop in step 8) check it first.

`SearchJobsToolTest` builds the tool by hand, so give it a mapper (import `tools.jackson.databind.json.JsonMapper`):

```java
        return new SearchJobsTool(service, trackedJobs, JsonMapper.builder().build());
```

So does guide 02's Exercise 1 test, `SearchJobsToolAdzunaTest`, if you kept it. Same import:

```java
        var tool = new SearchJobsTool(service, trackedJobs, JsonMapper.builder().build());
```

### 4. The conversation service

`conversation/ConversationService.java`:

```java
package com.example.jobagent.conversation;

import com.example.jobagent.llm.Message;
import com.example.jobagent.llm.ToolCall;
import com.example.jobagent.tool.ToolExecutor;
import com.example.jobagent.tool.ToolRegistry;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.data.domain.Limit;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import tools.jackson.core.type.TypeReference;
import tools.jackson.databind.json.JsonMapper;

import java.time.Clock;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * Stores conversations, and loads the part of one that still fits in the model's context window.
 */
@Service
public class ConversationService {

    private final ConversationRepository conversations;
    private final StoredMessageRepository messages;
    private final ToolRegistry tools;
    private final JsonMapper jsonMapper;
    private final Clock clock;
    private final int window;

    public ConversationService(ConversationRepository conversations, StoredMessageRepository messages,
                               ToolRegistry tools, JsonMapper jsonMapper, Clock clock,
                               @Value("${jobagent.conversation.window:30}") int window) {
        this.conversations = conversations;
        this.messages = messages;
        this.tools = tools;
        this.jsonMapper = jsonMapper;
        this.clock = clock;
        this.window = window;
    }

    @Transactional
    public Conversation create(String title) {
        return conversations.save(new Conversation(title, clock.instant()));
    }

    @Transactional(readOnly = true)
    public Conversation get(long id) {
        return conversations.findById(id).orElseThrow(() -> new ConversationNotFoundException(id));
    }

    @Transactional(readOnly = true)
    public List<Conversation> list() {
        return conversations.findAllByOrderByCreatedAtDesc();
    }

    /** Every message, for showing the conversation to a person. */
    @Transactional(readOnly = true)
    public List<StoredMessage> allMessages(long conversationId) {
        get(conversationId);
        return messages.findByConversationIdOrderById(conversationId);
    }

    /**
     * The most recent messages, for sending to the model. The window always starts at one of
     * the user's messages: starting halfway through a tool call would leave a tool result with
     * no call before it, which the API rejects.
     */
    @Transactional(readOnly = true)
    public List<Message> recentHistory(long conversationId) {
        List<StoredMessage> newestFirst = messages.findByConversationIdOrderByIdDesc(conversationId, Limit.of(window));
        List<Message> inOrder = new ArrayList<>(newestFirst.reversed().stream().map(this::toMessage).toList());
        while (!inOrder.isEmpty() && !(inOrder.getFirst() instanceof Message.User)) {
            inOrder.removeFirst();
        }
        return inOrder;
    }

    /** Store new messages. Tool results are stored in their compact form, to save space in later windows. */
    @Transactional
    public void append(long conversationId, List<Message> newMessages) {
        Map<String, String> toolNameByCallId = new HashMap<>();
        for (Message message : newMessages) {
            if (message instanceof Message.Assistant assistant) {
                assistant.toolCalls().forEach(call -> toolNameByCallId.put(call.id(), call.name()));
            }
            messages.save(toStored(conversationId, message, toolNameByCallId));
        }
    }

    private StoredMessage toStored(long conversationId, Message message, Map<String, String> toolNames) {
        var now = clock.instant();
        return switch (message) {
            case Message.System m -> new StoredMessage(conversationId, "system", m.content(), null, null, now);
            case Message.User m -> new StoredMessage(conversationId, "user", m.content(), null, null, now);
            case Message.Assistant m -> new StoredMessage(conversationId, "assistant", m.content(),
                    m.hasToolCalls() ? jsonMapper.writeValueAsString(m.toolCalls()) : null, null, now);
            case Message.ToolResult m -> new StoredMessage(conversationId, "tool",
                    compact(toolNames.get(m.toolCallId()), m.content()), null, m.toolCallId(), now);
        };
    }

    private String compact(String toolName, String content) {
        // An error is short already, and isn't the tool's own result shape, so the tool can't compact it
        if (toolName == null || ToolExecutor.isError(content)) {
            return content;
        }
        return tools.find(toolName).map(tool -> tool.compactForHistory(content)).orElse(content);
    }

    private Message toMessage(StoredMessage stored) {
        return switch (stored.getRole()) {
            case "system" -> new Message.System(stored.getContent());
            case "user" -> new Message.User(stored.getContent());
            case "assistant" -> new Message.Assistant(stored.getContent(), stored.getToolCallsJson() == null
                    ? List.of()
                    : jsonMapper.readValue(stored.getToolCallsJson(), new TypeReference<List<ToolCall>>() {}));
            case "tool" -> new Message.ToolResult(stored.getToolCallId(), stored.getContent());
            default -> throw new IllegalStateException("Unknown role " + stored.getRole());
        };
    }
}
```

The interesting parts:

- **`recentHistory`** loads the newest `window` messages, puts them back in order (`reversed()` on a `List` is Java 21+), then drops messages from the front until the first is a `Message.User`. The window can come out shorter than N; it never comes out invalid.
- **`append`** stores a batch of new messages: one whole turn. A `ToolResult` only carries the id of the call it answers, not the tool's name, so `append` first notes each call's name from the assistant message earlier in the same batch. Then it can ask the right tool for the compact form.
- **`toStored` is a `switch` over the sealed `Message` type**, with no `default`. If a fifth kind of message were ever added, this would stop compiling until you handled it.
- **`toMessage`** is the way back. Tool calls are read from JSON with a `TypeReference`, because `List<ToolCall>.class` isn't valid Java (generic types are erased at run time).

Add the window size to `application.properties`:

```properties
# How many stored messages are sent to the model each turn (a sliding window)
jobagent.conversation.window=30
```

Thirty messages is a few turns with tools. The window counts messages, not tokens, which is a simplification: a real system would estimate the tokens and trim to fit the model's limit. The compact tool results are what keep 30 messages small enough in practice.

### 5. Test the conversation store

`src/test/java/com/example/jobagent/conversation/ConversationServiceTest.java`:

```java
package com.example.jobagent.conversation;

import com.example.jobagent.llm.Message;
import com.example.jobagent.llm.ToolCall;
import com.example.jobagent.tool.Tool;
import com.example.jobagent.tool.ToolRegistry;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;
import tools.jackson.databind.json.JsonMapper;

import java.time.Clock;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest
class ConversationServiceTest {

    record NoArgs() {}

    /** A tool whose results are huge, and which stores a short version instead. */
    static class BigTool implements Tool<NoArgs> {
        public String name() { return "big"; }
        public String description() { return "Returns a lot"; }
        public String parametersSchema() { return "{\"type\":\"object\"}"; }
        public Class<NoArgs> argumentsType() { return NoArgs.class; }
        public Object execute(NoArgs args) { return "x".repeat(10_000); }
        public String compactForHistory(String resultJson) { return "[big: " + resultJson.length() + " chars]"; }
    }

    @Autowired
    ConversationRepository conversationRepository;
    @Autowired
    StoredMessageRepository messageRepository;

    JsonMapper jsonMapper = JsonMapper.builder().build();

    ConversationService service(int window) {
        return new ConversationService(conversationRepository, messageRepository,
                new ToolRegistry(List.of(new BigTool()), jsonMapper), jsonMapper, Clock.systemUTC(), window);
    }

    @Test
    void storesAndReloadsEveryKindOfMessage() {
        var service = service(50);
        long id = service.create("Test").getId();
        List<Message> turn = List.of(
                new Message.User("Find jobs"),
                new Message.Assistant(null, List.of(new ToolCall("call_1", "search_jobs", "{\"keywords\":\"java\"}"))),
                new Message.ToolResult("call_1", "{\"matched\":0}"),
                new Message.Assistant("Nothing found."),
                new Message.System("[Update from the app] something happened"));

        service.append(id, turn);

        assertThat(service.recentHistory(id)).isEqualTo(turn);
    }

    @Test
    void storesTheCompactFormOfBigToolResults() {
        var service = service(50);
        long id = service.create("Test").getId();

        service.append(id, List.of(
                new Message.User("Go"),
                new Message.Assistant(null, List.of(new ToolCall("call_1", "big", "{}"))),
                new Message.ToolResult("call_1", "\"" + "x".repeat(10_000) + "\"")));

        assertThat(service.recentHistory(id).get(2))
                .isEqualTo(new Message.ToolResult("call_1", "[big: 10002 chars]"));
    }

    @Test
    void errorResultsAreStoredAsTheyAre() {
        var service = service(50);
        long id = service.create("Test").getId();
        String error = "{\"error\":\"Invalid arguments for big: not valid JSON for this tool\"}";

        service.append(id, List.of(
                new Message.User("Go"),
                new Message.Assistant(null, List.of(new ToolCall("call_1", "big", "{oops"))),
                new Message.ToolResult("call_1", error)));

        assertThat(service.recentHistory(id).get(2)).isEqualTo(new Message.ToolResult("call_1", error));
    }

    @Test
    void theWindowKeepsTheNewestMessagesAndStartsAtAUserMessage() {
        var service = service(3);
        long id = service.create("Test").getId();
        service.append(id, List.of(
                new Message.User("First question"),
                new Message.Assistant("First answer"),
                new Message.User("Second question"),
                new Message.Assistant(null, List.of(new ToolCall("call_1", "search_jobs", "{}"))),
                new Message.ToolResult("call_1", "{}"),
                new Message.Assistant("Second answer")));

        // The newest 3 are the tool call, its result and the answer: their question was cut off, so they go too
        assertThat(service.recentHistory(id)).isEmpty();

        service.append(id, List.of(new Message.User("Third question"), new Message.Assistant("Third answer")));

        assertThat(service.recentHistory(id)).containsExactly(
                new Message.User("Third question"), new Message.Assistant("Third answer"));
    }
}
```

`@DataJpaTest` starts only the JPA part of the app, with an in-memory database that Flyway migrates, and rolls back after each test. The service is built by hand, so each test can choose its own window and use its own tool.

- **`storesAndReloadsEveryKindOfMessage`**: all four kinds of message, including tool calls, survive the trip into the table and back. Records compare by value, so one `isEqualTo` checks everything.
- **`storesTheCompactFormOfBigToolResults`**: `BigTool` returns 10,000 characters and asks for a one-liner in the history. The stored result is the one-liner (10,002 characters counts the JSON string's quotes).
- **`errorResultsAreStoredAsTheyAre`**: an `{"error": ...}` result is never handed to `compactForHistory`. `BigTool`'s compaction would have turned it into "[big: … chars]", hiding the error from later turns.
- **`theWindowKeepsTheNewestMessagesAndStartsAtAUserMessage`**: with a window of 3, the newest three messages begin with an assistant message, so the window drops all three. That looks harsh, but sending them would mean sending a tool result whose question is missing. Once there's a newer question and answer, the window holds those.

Run the tests:

```bash
./mvnw test
```

```
[INFO] Tests run: 79, Failures: 0, Errors: 0, Skipped: 0
```

(In PowerShell, type `.\mvnw test`.) Guide 04's 75 (with the exercises from guides 02 to 04), plus these 4.

## Part B: Events and the approval queue

### 6. Describing a call, and checking it again later

A queued proposal needs two more things from its tool: a sentence a person can judge it by, and a way to tell whether it can still run. Add two more default methods to `Tool` (import `java.util.Optional`):

```java
    /** A sentence a person can judge the call by, shown when asking for approval. */
    default String describe(A arguments) {
        return name() + " " + arguments;
    }

    /**
     * Why a call approved later can no longer run, e.g. the job has gone.
     * Checked when a queued approval is finally approved.
     */
    default Optional<String> staleReason(A arguments) {
        return Optional.empty();
    }
```

The default description is the tool's name and the argument record's `toString()`. It's readable enough for a developer, but `jobId=42` means nothing to the person approving. In `ShortlistJobTool`, describe the job itself:

```java
    @Override
    @Transactional(readOnly = true)
    public String describe(Arguments args) {
        return jobs.findById(args.jobId())
                .map(job -> "Shortlist \"%s\" at %s (%s, %s). Match %d%%: %s".formatted(
                        job.getTitle(), job.getCompany(), job.getLocation(), job.salary().text(),
                        args.matchScore(), args.whyThisJob()))
                .orElse("Shortlist job " + args.jobId() + ", which doesn't exist");
    }
```

`%%` is a literal `%` in a format string.

And decide when a shortlist proposal has gone stale. Add a constant and imports (`java.time.Duration`, `java.util.Optional`):

```java
    /** An advert no search has returned for this long has probably closed. */
    static final Duration STALE_AFTER = Duration.ofDays(14);
```

```java
    @Override
    @Transactional(readOnly = true)
    public Optional<String> staleReason(Arguments args) {
        Optional<Job> job = jobs.findById(args.jobId());
        if (job.isEmpty()) {
            return Optional.of("Job " + args.jobId() + " no longer exists");
        }
        Duration unseen = Duration.between(job.get().getLastSeenAt(), clock.instant());
        if (unseen.compareTo(STALE_AFTER) > 0) {
            return Optional.of("The advert hasn't appeared in a search for " + unseen.toDays()
                    + " days, so it has probably closed");
        }
        return trackedJobs.findByJobId(args.jobId())
                .map(tracked -> "Job " + args.jobId() + " is already " + tracked.getStatus());
    }
```

Guide 03 gave every `Job` a `lastSeenAt`, updated whenever a search returns it. Adzuna doesn't tell you when an advert closes, so "not seen for 14 days" is the best signal available. The last check catches a job that was shortlisted or rejected while this proposal waited.

`DraftCoverLetterTool` gets a description too:

```java
    @Override
    @Transactional(readOnly = true)
    public String describe(Arguments args) {
        return trackedJobs.findByJobId(args.jobId())
                .map(t -> "Save a cover letter for \"%s\" at %s".formatted(t.getJob().getTitle(), t.getJob().getCompany()))
                .orElse("Save a cover letter for job " + args.jobId() + ", which isn't on the shortlist");
    }
```

It doesn't need a `staleReason`: its `execute` already refuses a job that isn't on the shortlist.

Two exceptions in the `tool` package. `tool/StaleActionException.java`:

```java
package com.example.jobagent.tool;

/** An approved action that can no longer run because things changed while it waited. */
public class StaleActionException extends RuntimeException {

    public StaleActionException(String message) {
        super(message);
    }
}
```

And `InvalidArgumentsException`, which until now was a nested class inside `ToolExecutor`. The approval service and the web layer will need to catch it, so move it to its own public class, `tool/InvalidArgumentsException.java`, and delete the nested one from the bottom of `ToolExecutor`:

```java
package com.example.jobagent.tool;

/** Tool arguments that aren't valid JSON, or break the argument record's constraints. */
public class InvalidArgumentsException extends RuntimeException {

    public InvalidArgumentsException(String message) {
        super(message);
    }
}
```

### 7. Agent events

Create the package `com.example.jobagent.event`, and `event/AgentEvent.java`:

```java
package com.example.jobagent.event;

/**
 * Something the agent did, published as a Spring application event. The browser hears about
 * these through Server-Sent Events, and anything else (a notifier, a log) can listen too.
 */
public sealed interface AgentEvent {

    long conversationId();

    /** Asking the model what to do next. */
    record Thinking(long conversationId, int step) implements AgentEvent {}

    record ToolStarted(long conversationId, String tool, String arguments) implements AgentEvent {}

    record ToolFinished(long conversationId, String tool, String summary) implements AgentEvent {}

    record ApprovalRequested(long conversationId, long pendingActionId, String tool, String summary)
            implements AgentEvent {}

    record ApprovalDecided(long conversationId, long pendingActionId, String status, String outcome)
            implements AgentEvent {}

    record Replied(long conversationId, String text) implements AgentEvent {}

    record Failed(long conversationId, String message) implements AgentEvent {}

    /** A scheduled run has finished, leaving this many new proposals to review. */
    record DailyRunFinished(long conversationId, int newProposals) implements AgentEvent {}
}
```

- **Every event carries its conversation's id**, declared once on the interface. Each record's `conversationId` component implements it automatically.
- **The records hold plain values** (ids, names, text), not entities. They'll be turned into JSON for the browser, and a listener shouldn't be able to reach into the database through an event.
- **`sealed`** with the records nested inside: the permitted subtypes are exactly the records in the file, so you don't need a `permits` clause.

### 8. The loop and the executor learn which conversation they're in

A pending action must remember which conversation it came from, so the app knows where to add the "[Update from the app]" note. So the conversation id has to travel from the loop, through the executor, to the gate.

`ApprovalRequest` gains the conversation id and the description:

```java
/**
 * A tool call waiting for a person's decision.
 *
 * @param summary       a sentence describing the call, for a person
 * @param argumentsJson the arguments, already validated, as pretty-printed JSON
 * @param check         checks edited arguments: empty if they're fine, otherwise what's wrong
 */
public record ApprovalRequest(
        long conversationId,
        String toolName,
        String summary,
        String argumentsJson,
        Function<String, Optional<String>> check) {
}
```

`Decision` gains its third outcome:

```java
/** What a person decided about one tool call, or that they'll decide later. */
public sealed interface Decision {

    /** Go ahead, with these arguments (the originals, or the person's edited version). */
    record Approved(String argumentsJson, boolean edited) implements Decision {}

    record Rejected(String reason) implements Decision {}

    /** Queued for later. The agent carries on without waiting. */
    record Deferred(long pendingActionId) implements Decision {}
}
```

Because `Decision` is sealed, the `switch` in `ToolExecutor.askFirst` now fails to compile: it doesn't handle `Deferred`. That's the compiler pointing you to the next change.

#### `ToolExecutor`

`execute` and the private `run` take the conversation id and pass it along. In `execute`:

```java
    public String execute(long conversationId, ToolCall call) {
```

```java
        try {
            return run(conversationId, tool, call);
```

and `run`:

```java
    private <A> String run(long conversationId, Tool<A> tool, ToolCall call) {
        A arguments = parseArguments(tool, call.argumentsJson());
        if (tool.policy() == ToolPolicy.AUTO) {
            log.info("Running {} {}", tool.name(), arguments);
            return jsonMapper.writeValueAsString(tool.execute(arguments));
        }
        return askFirst(conversationId, tool, arguments);
    }
```

The bigger change is in `askFirst`. The "approved" and "rejected" branches move into methods of their own, because the approval queue will call them later, long after the model asked. Replace `askFirst` with:

```java
    /** A CONFIRM tool: a person approves, edits or rejects the call before anything happens. */
    private <A> String askFirst(long conversationId, Tool<A> tool, A arguments) {
        var request = new ApprovalRequest(conversationId, tool.name(), tool.describe(arguments),
                pretty(arguments), json -> problemWith(tool, json));

        Decision decision = approvalGate.review(request);

        return switch (decision) {
            case Decision.Approved approved -> runApproved(tool, approved.argumentsJson(), approved.edited());
            case Decision.Rejected rejected -> {
                reject(tool, arguments, rejected.reason());
                yield jsonMapper.writeValueAsString(Map.of(
                        "rejectedByUser", true,
                        "reason", rejected.reason()));
            }
            case Decision.Deferred deferred -> jsonMapper.writeValueAsString(Map.of(
                    "waitingForUser", true,
                    "pendingActionId", deferred.pendingActionId(),
                    "note", "Saved for the user to approve later. Tell them it is waiting for their approval."));
        };
    }

    /**
     * Run a CONFIRM tool a person has approved: now, or long after the model asked.
     * Edited arguments are checked again, because a person can make mistakes too.
     */
    public String runApproved(String toolName, String argumentsJson, boolean edited) {
        return runApproved(findTool(toolName), argumentsJson, edited);
    }

    private <A> String runApproved(Tool<A> tool, String argumentsJson, boolean edited) {
        A arguments = parseArguments(tool, argumentsJson);
        Optional<String> stale = tool.staleReason(arguments);
        if (stale.isPresent()) {
            throw new StaleActionException(stale.get());
        }
        log.info("Approved {} {}", tool.name(), arguments);
        Map<String, Object> result = new LinkedHashMap<>();
        result.put("approvedByUser", true);
        result.put("editedByUser", edited);
        if (edited) {
            result.put("argumentsUsed", arguments);
        }
        result.put("result", tool.execute(arguments));
        return jsonMapper.writeValueAsString(result);
    }

    /** Tell a tool a person said no, so it can remember that. */
    public void reject(String toolName, String argumentsJson, String reason) {
        Tool<?> tool = findTool(toolName);
        reject(tool, parseArguments(tool, argumentsJson), reason);
    }

    private <A> void reject(Tool<A> tool, Object arguments, String reason) {
        log.info("Rejected {}: {}", tool.name(), reason);
        tool.onRejected(tool.argumentsType().cast(arguments), reason);
    }
```

and a small helper next to `parseArguments`:

```java
    private Tool<?> findTool(String name) {
        return registry.find(name).orElseThrow(() -> new IllegalArgumentException("No tool called " + name));
    }
```

- **`Deferred` becomes a tool result** that tells the model the call is waiting, gives it the pending action's id, and tells it what to say to you.
- **`runApproved` checks `staleReason` before running.** For a console approval a second after the proposal this almost never fires. For a queued one approved a fortnight later, it's essential.
- **The public versions take the tool's name and the arguments as JSON**, because that's what the queue has stored. The private, generic versions do the work. This is the same "public by name, private generic helper" shape as `execute` and `run`: Java can't capture the `<A>` of a `Tool<?>` any other way.
- **`tool.argumentsType().cast(arguments)`** turns the `Object` back into the tool's own `A` safely, checked at run time.

#### `AgentLoop`

The loop takes the conversation id and an `ApplicationEventPublisher`, and publishes an event at every step. The logging it did in guide 02 is replaced by events. The whole class now:

```java
package com.example.jobagent.agent;

import com.example.jobagent.event.AgentEvent;
import com.example.jobagent.llm.ChatModelClient;
import com.example.jobagent.llm.Message;
import com.example.jobagent.llm.ToolCall;
import com.example.jobagent.tool.ToolExecutor;
import com.example.jobagent.tool.ToolRegistry;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.List;

/**
 * The agent: ask the model, run any tools it asks for, send back the results, repeat
 * until it answers in plain text, or until it has had too many goes. Every step is
 * published as an {@link AgentEvent}.
 */
@Component
public class AgentLoop {

    static final int EVENT_SUMMARY_LENGTH = 300;

    private final ChatModelClient model;
    private final ToolRegistry registry;
    private final ToolExecutor executor;
    private final ApplicationEventPublisher events;
    private final int maxIterations;

    public AgentLoop(ChatModelClient model, ToolRegistry registry, ToolExecutor executor,
                     ApplicationEventPublisher events,
                     @Value("${jobagent.agent.max-iterations:8}") int maxIterations) {
        this.model = model;
        this.registry = registry;
        this.executor = executor;
        this.events = events;
        this.maxIterations = maxIterations;
    }

    /**
     * Continue {@code conversation}, which must end with the user's latest message.
     * Every message the agent produces is appended to it.
     */
    public AgentRun run(long conversationId, List<Message> conversation) {
        List<ToolCall> toolCalls = new ArrayList<>();
        for (int iteration = 1; iteration <= maxIterations; iteration++) {
            events.publishEvent(new AgentEvent.Thinking(conversationId, iteration));
            Message.Assistant reply = model.chat(conversation, registry.specs());
            conversation.add(reply);

            if (!reply.hasToolCalls()) {
                events.publishEvent(new AgentEvent.Replied(conversationId, reply.content()));
                return new AgentRun(reply.content(), toolCalls, iteration);
            }
            for (ToolCall call : reply.toolCalls()) {
                events.publishEvent(new AgentEvent.ToolStarted(conversationId, call.name(), call.argumentsJson()));
                toolCalls.add(call);
                String result = executor.execute(conversationId, call);
                conversation.add(new Message.ToolResult(call.id(), result));
                events.publishEvent(new AgentEvent.ToolFinished(conversationId, call.name(), summarise(call, result)));
            }
        }
        String giveUp = "I stopped after " + maxIterations + " steps without finishing. "
                + "Try asking for something more specific.";
        conversation.add(new Message.Assistant(giveUp));
        events.publishEvent(new AgentEvent.Replied(conversationId, giveUp));
        return new AgentRun(giveUp, toolCalls, maxIterations);
    }

    private String summarise(ToolCall call, String result) {
        String compact = ToolExecutor.isError(result) ? result
                : registry.find(call.name()).map(t -> t.compactForHistory(result)).orElse(result);
        return compact.length() <= EVENT_SUMMARY_LENGTH ? compact : compact.substring(0, EVENT_SUMMARY_LENGTH) + "…";
    }

    /** What happened in one run: the final answer, and every tool call made along the way. */
    public record AgentRun(String reply, List<ToolCall> toolCalls, int iterations) {}
}
```

`ToolFinished` carries a summary, not the full result: the compact form, cut to 300 characters. The browser shows it as one line ("← [search_jobs found 4: ...]"), so the page never receives whole adverts it doesn't need.

#### The callers

The console chat isn't stored, so it passes a dummy id. In `ConsoleChat`:

```java
    /** The console's chat isn't stored, so it has no real conversation id. */
    static final long CONSOLE_CONVERSATION = 0;
```

```java
            AgentLoop.AgentRun run = agent.run(CONSOLE_CONVERSATION, conversation);
```

`ConsoleApprovalGate` can show the new description:

```java
        console.println("\n>>> The agent wants to run " + request.toolName() + ": " + request.summary());
```

#### The existing tests

Five test classes call methods whose signatures changed. Each change is mechanical:

- **`AgentLoopTest`**: the constructor takes a publisher. `ApplicationEventPublisher` has a single abstract method, so a lambda that ignores every event will do. Every `run(...)` gets an id first:

  ```java
      AgentLoop agent(int maxIterations) {
          return new AgentLoop(model, registry, executor, event -> {}, maxIterations);
      }
  ```

  ```java
          AgentLoop.AgentRun run = agent(5).run(1, conversation("Hi"));
  ```

- **`ToolExecutorTest`** and **`ToolPoliciesTest`**: every `executor.execute(call)` becomes `executor.execute(1, call)`, for example:

  ```java
          return executor.execute(1, new ToolCall("call_1", "score_job", argumentsJson));
  ```

  In `ToolPoliciesTest.confirmToolsRunOnlyOnceApproved`, also check that the id reached the gate:

  ```java
          assertThat(gate.requests()).singleElement().satisfies(request -> {
              assertThat(request.toolName()).isEqualTo("note");
              assertThat(request.argumentsJson()).contains("\"text\" : \"hello\"");
              assertThat(request.conversationId()).isEqualTo(1);
          });
  ```

- **`ConsoleApprovalGateTest`**: the request needs the two new fields:

  ```java
      static final ApprovalRequest REQUEST = new ApprovalRequest(0, "shortlist_job", "Shortlist job 1",
              "{ \"jobId\" : 1 }",
              json -> json.contains("jobId") ? Optional.empty() : Optional.of("jobId must not be null"));
  ```

- **`AgentEvalTest`** (not run by `./mvnw test`, but it must still compile): `return agent.run(0, conversation);`.

Run the tests: still 79, all green. Nothing behaves differently yet.

### 9. The pending action

In the `approval` package, `approval/PendingStatus.java`:

```java
package com.example.jobagent.approval;

public enum PendingStatus {
    PENDING,
    APPROVED,
    REJECTED,
    /** Approved too late: the world changed while it waited (e.g. the advert closed). */
    EXPIRED,
    /** Approved, but the tool failed when it ran. */
    FAILED
}
```

`approval/PendingAction.java`:

```java
package com.example.jobagent.approval;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

import java.time.Instant;

/** A CONFIRM tool call, saved so a person can decide about it later. */
@Entity
@Table(name = "pending_action")
public class PendingAction {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long conversationId;
    private String toolName;
    @Column(length = 20000)
    private String argumentsJson;
    private String summary;
    @Enumerated(EnumType.STRING)
    private PendingStatus status;
    private String outcome;
    private Instant createdAt;
    private Instant decidedAt;

    protected PendingAction() {
    }

    public PendingAction(long conversationId, String toolName, String argumentsJson, String summary, Instant now) {
        this.conversationId = conversationId;
        this.toolName = toolName;
        this.argumentsJson = argumentsJson;
        this.summary = summary;
        this.status = PendingStatus.PENDING;
        this.createdAt = now;
    }

    public void decide(PendingStatus status, String argumentsJson, String outcome, Instant now) {
        if (this.status != PendingStatus.PENDING) {
            throw new AlreadyDecidedException(id, this.status);
        }
        this.status = status;
        this.argumentsJson = argumentsJson;
        this.outcome = outcome;
        this.decidedAt = now;
    }

    public Long getId() { return id; }
    public Long getConversationId() { return conversationId; }
    public String getToolName() { return toolName; }
    public String getArgumentsJson() { return argumentsJson; }
    public String getSummary() { return summary; }
    public PendingStatus getStatus() { return status; }
    public String getOutcome() { return outcome; }
    public Instant getCreatedAt() { return createdAt; }
    public Instant getDecidedAt() { return decidedAt; }
}
```

- **A pending action can be decided once.** `decide` refuses if it isn't `PENDING` any more, so the rule lives in the entity, and every route to a decision enforces it.
- **`decide` stores the arguments actually used**, which may be your edited version. Afterwards the row shows what really ran, not just what the model proposed.
- **`outcome`** holds what happened: "Approved", your reason for rejecting, or why it expired or failed.

`approval/PendingActionRepository.java`:

```java
package com.example.jobagent.approval;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface PendingActionRepository extends JpaRepository<PendingAction, Long> {

    List<PendingAction> findByStatusOrderByCreatedAt(PendingStatus status);

    List<PendingAction> findAllByOrderByCreatedAtDesc();

    long countByConversationIdAndStatus(Long conversationId, PendingStatus status);
}
```

Waiting actions come oldest first (deal with the longest-waiting first); the full history comes newest first. The count is for the daily run in Part D.

Two exceptions. `approval/AlreadyDecidedException.java`:

```java
package com.example.jobagent.approval;

public class AlreadyDecidedException extends RuntimeException {

    public AlreadyDecidedException(Long id, PendingStatus status) {
        super("Pending action " + id + " has already been decided: " + status);
    }
}
```

`approval/PendingActionNotFoundException.java`:

```java
package com.example.jobagent.approval;

public class PendingActionNotFoundException extends RuntimeException {

    public PendingActionNotFoundException(long id) {
        super("No pending action with id " + id);
    }
}
```

### 10. The queue gate

`approval/QueueApprovalGate.java`:

```java
package com.example.jobagent.approval;

import com.example.jobagent.event.AgentEvent;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import java.time.Clock;

/**
 * Saves the call for later instead of waiting. The person approves it in the browser, maybe
 * hours later, and approving is what runs the tool.
 */
@Component
@ConditionalOnProperty(name = "jobagent.console.enabled", havingValue = "false", matchIfMissing = true)
public class QueueApprovalGate implements ApprovalGate {

    private final PendingActionRepository pendingActions;
    private final ApplicationEventPublisher events;
    private final Clock clock;

    public QueueApprovalGate(PendingActionRepository pendingActions, ApplicationEventPublisher events, Clock clock) {
        this.pendingActions = pendingActions;
        this.events = events;
        this.clock = clock;
    }

    @Override
    @Transactional
    public Decision review(ApprovalRequest request) {
        PendingAction saved = pendingActions.save(new PendingAction(request.conversationId(),
                request.toolName(), request.argumentsJson(), request.summary(), clock.instant()));
        events.publishEvent(new AgentEvent.ApprovalRequested(
                request.conversationId(), saved.getId(), request.toolName(), request.summary()));
        return new Decision.Deferred(saved.getId());
    }
}
```

It saves the request, announces it, and returns `Deferred` at once. The agent never waits.

**Delete `approval/NobodyHereApprovalGate.java`.** It had exactly this `@ConditionalOnProperty`: it was the gate for "not in console mode", and rejected everything because nobody could answer. Now there's a better answer for that case: queue it. If you leave the old class in place, the app finds two `ApprovalGate` beans and won't start.

### 11. Deciding later

`approval/PendingActionService.java`:

```java
package com.example.jobagent.approval;

import com.example.jobagent.conversation.ConversationService;
import com.example.jobagent.event.AgentEvent;
import com.example.jobagent.llm.Message;
import com.example.jobagent.tool.StaleActionException;
import com.example.jobagent.tool.ToolExecutor;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.Clock;
import java.util.List;

/**
 * Decides queued actions. Approving runs the tool there and then; either way, a note is added
 * to the conversation so the model knows what happened next time it's asked.
 */
@Service
public class PendingActionService {

    private final PendingActionRepository pendingActions;
    private final ToolExecutor executor;
    private final ConversationService conversations;
    private final ApplicationEventPublisher events;
    private final Clock clock;

    public PendingActionService(PendingActionRepository pendingActions, ToolExecutor executor,
                                ConversationService conversations, ApplicationEventPublisher events, Clock clock) {
        this.pendingActions = pendingActions;
        this.executor = executor;
        this.conversations = conversations;
        this.events = events;
        this.clock = clock;
    }

    @Transactional(readOnly = true)
    public List<PendingAction> list(PendingStatus status) {
        return status == null
                ? pendingActions.findAllByOrderByCreatedAtDesc()
                : pendingActions.findByStatusOrderByCreatedAt(status);
    }

    /**
     * Not @Transactional on purpose: the tool runs in its own transaction, and if it throws,
     * that transaction rolls back without dragging the decision we record here down with it.
     *
     * @param editedArgumentsJson replacement arguments, or null to approve them as they are.
     *                            Invalid edits throw InvalidArgumentsException and change nothing.
     */
    public PendingAction approve(long id, String editedArgumentsJson) {
        PendingAction action = find(id);
        boolean edited = editedArgumentsJson != null && !editedArgumentsJson.isBlank();
        String arguments = edited ? editedArgumentsJson : action.getArgumentsJson();
        if (action.getStatus() != PendingStatus.PENDING) {
            throw new AlreadyDecidedException(id, action.getStatus());
        }

        PendingStatus status;
        String outcome;
        try {
            executor.runApproved(action.getToolName(), arguments, edited);
            status = PendingStatus.APPROVED;
            // Tell the model what the person changed: that's the most useful feedback it gets
            outcome = edited ? "Approved with changes. Arguments used: " + arguments.strip() : "Approved";
        } catch (StaleActionException e) {
            status = PendingStatus.EXPIRED;
            outcome = e.getMessage();
        } catch (IllegalStateException | IllegalArgumentException e) {
            status = PendingStatus.FAILED;
            outcome = e.getMessage();
        }
        action.decide(status, arguments, outcome, clock.instant());
        pendingActions.save(action);
        tellTheModel(action);
        return action;
    }

    public PendingAction reject(long id, String reason) {
        PendingAction action = find(id);
        String why = reason == null || reason.isBlank() ? "No reason given" : reason;
        action.decide(PendingStatus.REJECTED, action.getArgumentsJson(), why, clock.instant());
        executor.reject(action.getToolName(), action.getArgumentsJson(), why);
        pendingActions.save(action);
        tellTheModel(action);
        return action;
    }

    /** The original tool call was answered long ago with "waiting", so the news goes in as a note from the app. */
    private void tellTheModel(PendingAction action) {
        String what = switch (action.getStatus()) {
            case APPROVED -> "was approved by the user";
            case REJECTED -> "was rejected by the user";
            case EXPIRED -> "was approved by the user too late to run";
            case FAILED -> "was approved by the user but failed when it ran";
            case PENDING -> throw new IllegalStateException("Not decided yet");
        };
        String note = "[Update from the app] Your request %d (%s) %s. %s".formatted(
                action.getId(), action.getSummary(), what, action.getOutcome());
        conversations.append(action.getConversationId(), List.of(new Message.System(note)));
        events.publishEvent(new AgentEvent.ApprovalDecided(action.getConversationId(), action.getId(),
                action.getStatus().name(), action.getOutcome()));
    }

    private PendingAction find(long id) {
        return pendingActions.findById(id).orElseThrow(() -> new PendingActionNotFoundException(id));
    }
}
```

Follow `approve` through:

1. **Already decided?** Refuse with `AlreadyDecidedException` before anything runs.
2. **Run the tool** through `executor.runApproved`, which re-validates the arguments (yours, if you edited them) and checks `staleReason`.
3. **Invalid edits** throw `InvalidArgumentsException`, which isn't caught here. It goes straight out to the caller (a `400` in step 13), and the action stays `PENDING` so you can fix your edit and try again.
4. **Stale?** `EXPIRED`, with the reason. **The tool threw?** `FAILED`, with its message.
5. **Record the decision**, then **tell the model**.

The edited outcome includes the arguments you used: "Approved with changes. Arguments used: {...}". If you lowered the match score from 85 to 60, that's the most useful feedback the model can get about how you judge jobs.

`reject` calls `decide` first, so a second decision fails before the tool's `onRejected` hook can run twice.

`tellTheModel` stores the note with `Message.System`, the role for instructions from the application rather than from you. The `switch` over the enum has no `default`: add a status and it stops compiling until you've said what the model should be told.

Finally, tell the model about these notes. In `SystemPrompt`, the paragraph about `shortlist_job` becomes:

```java
                To suggest a job, call shortlist_job. The user approves or rejects every suggestion,
                and you'll see their decision and reason: learn from it. Their decision may come later,
                in a message starting "[Update from the app]". You cannot apply for jobs or contact
                anyone; the user does that themselves.
```

> **Sidebar: why `approve` isn't `@Transactional`.** It looks as though it should be: it reads a row, runs a tool and updates the row. Add `@Transactional` and approve a cover letter for a job that isn't on the shortlist. `DraftCoverLetterTool.execute` is `@Transactional` too, so it **joins** the outer transaction (the default propagation, `REQUIRED`). It throws `IllegalStateException`. On the way out of `execute`, Spring's transaction proxy sees a runtime exception and marks the *shared* transaction **rollback-only**. `approve` catches the exception, records `FAILED` and returns normally. Spring then tries to commit, finds the mark, rolls everything back, and throws:
>
> ```
> org.springframework.transaction.UnexpectedRollbackException: Transaction silently rolled back because it has been marked as rollback-only
> ```
>
> The `FAILED` status is lost and the browser gets a `500`. **Catching an exception doesn't remove the mark.** Without an outer transaction, the tool runs in a transaction of its own that rolls back alone, and `save(action)` runs in another one. The price is that the two aren't atomic: if the app died between them, the tool would have run while the action still said `PENDING`. For a shortlist that's harmless, because approving it again would be refused as stale ("already SHORTLISTED"). Other fixes exist (`REQUIRES_NEW` on the tool, or `noRollbackFor`), but they spread the problem into every tool.

> **Simplification:** two approvals of the same action at the same moment could both see `PENDING` and both run the tool. The page prevents it by disabling the buttons on the first click, and for a shortlist the unique constraint on `tracked_job.job_id` stops the same job being saved twice. A system with several users would lock the row while deciding (`SELECT ... FOR UPDATE`), or add a `@Version` column.

The queue is tested through the HTTP API in step 17, because that's how it's used. Run the tests now: 79, still green. The app starts with `QueueApprovalGate` in place of the old gate.

## Part C: The API, the event stream and the page

### 12. Running a turn in the background

First the thread pool that isn't a pool. `agent/AgentConfig.java`:

```java
package com.example.jobagent.agent;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.concurrent.Executor;
import java.util.concurrent.Executors;

@Configuration
public class AgentConfig {

    /** Each agent run gets a virtual thread: it spends nearly all its time waiting for the model. */
    @Bean
    Executor agentExecutor() {
        return Executors.newVirtualThreadPerTaskExecutor();
    }
}
```

`newVirtualThreadPerTaskExecutor()` starts a new virtual thread for every task it's given. Making it a bean named `agentExecutor`, rather than calling it inside the service, means a test can replace it with one that runs tasks on the test's own thread.

`agent/ConversationBusyException.java`:

```java
package com.example.jobagent.agent;

public class ConversationBusyException extends RuntimeException {

    public ConversationBusyException(long conversationId) {
        super("The agent is still working on conversation " + conversationId + ". Wait for it to finish.");
    }
}
```

`agent/ChatService.java`:

```java
package com.example.jobagent.agent;

import com.example.jobagent.conversation.ConversationService;
import com.example.jobagent.event.AgentEvent;
import com.example.jobagent.llm.Message;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;

import java.time.Clock;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.Executor;

/**
 * Runs one turn of a stored conversation: load the recent history, run the agent, store what it said.
 * Turns run in the background; progress is published as {@link AgentEvent}s.
 */
@Service
public class ChatService {

    private static final Logger log = LoggerFactory.getLogger(ChatService.class);

    private final AgentLoop agent;
    private final ConversationService conversations;
    private final SystemPrompt systemPrompt;
    private final ApplicationEventPublisher events;
    private final Executor executor;
    private final Clock clock;
    /** Conversations with a turn in progress. One at a time each, or two turns would interleave. */
    private final Set<Long> busy = ConcurrentHashMap.newKeySet();

    public ChatService(AgentLoop agent, ConversationService conversations, SystemPrompt systemPrompt,
                       ApplicationEventPublisher events, @Qualifier("agentExecutor") Executor executor, Clock clock) {
        this.agent = agent;
        this.conversations = conversations;
        this.systemPrompt = systemPrompt;
        this.events = events;
        this.executor = executor;
        this.clock = clock;
    }

    /** Start a turn and return straight away. Throws ConversationBusyException if one is already running. */
    public void send(long conversationId, String text) {
        conversations.get(conversationId);
        if (!busy.add(conversationId)) {
            throw new ConversationBusyException(conversationId);
        }
        try {
            executor.execute(() -> {
                try {
                    runTurn(conversationId, text);
                } finally {
                    busy.remove(conversationId);
                }
            });
        } catch (RuntimeException e) {
            busy.remove(conversationId);
            throw e;
        }
    }

    /** Run a turn on the caller's thread, e.g. from a scheduled job. */
    public AgentLoop.AgentRun runTurn(long conversationId, String text) {
        conversations.append(conversationId, List.of(new Message.User(text)));

        List<Message> history = conversations.recentHistory(conversationId);
        List<Message> working = new ArrayList<>();
        working.add(new Message.System(systemPrompt.build(LocalDate.now(clock))));
        working.addAll(history);
        int before = working.size();
        try {
            AgentLoop.AgentRun run = agent.run(conversationId, working);
            conversations.append(conversationId, working.subList(before, working.size()));
            return run;
        } catch (RuntimeException e) {
            log.error("Agent run failed in conversation {}", conversationId, e);
            events.publishEvent(new AgentEvent.Failed(conversationId, e.getMessage()));
            throw e;
        }
    }

    public boolean isBusy(long conversationId) {
        return busy.contains(conversationId);
    }
}
```

**`send`** is what the web layer calls:

- **`conversations.get(...)` first**, so an unknown id is a `404` straight away, not a failure on a background thread that nobody sees.
- **`busy.add(...)` is the lock.** `ConcurrentHashMap.newKeySet()` is a thread-safe set, and `add` returns `false` if the id is already there, checking and adding in one atomic step. Two requests arriving together can't both get `true`.
- **The `finally` frees the conversation** when the turn ends, however it ends. The outer `catch` frees it if the executor refuses the task.

**`runTurn`** does the work, on whatever thread calls it:

1. Store your message first, so it's part of the history.
2. Load the window and put a freshly built system prompt in front. The prompt is never stored, so a change to your `profile.md` applies to old conversations too.
3. Run the agent. It appends everything it produces to `working`. `subList(before, ...)` is exactly the new messages, and they're stored as one batch, which is what `ConversationService.append` needs to match tool results to tool names.
4. If anything throws, log it, publish `Failed` so the page can say so, and rethrow.

The daily run in Part D calls `runTurn` directly: a scheduled job already has its own thread, and nobody is waiting for a `202`.

> **Simplification:** the busy set lives in memory, so it only works with one copy of the app running. With several instances behind a load balancer, you'd need the lock in the database (or a shared cache), and the turn itself would usually go on a job queue.

`ChatService`'s tests are **Exercise 2**.

### 13. Errors as problem details

The API reports errors as **`ProblemDetail`** ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)) JSON, with content type `application/problem+json`:

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "Pending action 3 has already been decided: APPROVED",
  "instance": "/api/pending-actions/3/reject"
}
```

Create the package `com.example.jobagent.web`, and `web/ApiExceptionHandler.java`:

```java
package com.example.jobagent.web;

import com.example.jobagent.agent.ConversationBusyException;
import com.example.jobagent.approval.AlreadyDecidedException;
import com.example.jobagent.approval.PendingActionNotFoundException;
import com.example.jobagent.conversation.ConversationNotFoundException;
import com.example.jobagent.tool.InvalidArgumentsException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler;

/** Turns our exceptions into RFC 9457 problem details. */
@RestControllerAdvice
public class ApiExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler({ConversationNotFoundException.class, PendingActionNotFoundException.class})
    ProblemDetail notFound(RuntimeException e) {
        return problem(HttpStatus.NOT_FOUND, "Not found", e);
    }

    @ExceptionHandler({ConversationBusyException.class, AlreadyDecidedException.class})
    ProblemDetail conflict(RuntimeException e) {
        return problem(HttpStatus.CONFLICT, "Conflict", e);
    }

    @ExceptionHandler(InvalidArgumentsException.class)
    ProblemDetail invalidArguments(InvalidArgumentsException e) {
        return problem(HttpStatus.BAD_REQUEST, "Invalid tool arguments", e);
    }

    private static ProblemDetail problem(HttpStatus status, String title, RuntimeException e) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(status, e.getMessage());
        problem.setTitle(title);
        return problem;
    }
}
```

| Exception | Status | When |
|---|---|---|
| `ConversationNotFoundException`, `PendingActionNotFoundException` | `404` | Unknown id |
| `ConversationBusyException` | `409` | A message sent while the agent is still working |
| `AlreadyDecidedException` | `409` | A second decision on the same proposal |
| `InvalidArgumentsException` | `400` | Edited arguments that aren't valid |

Extending **`ResponseEntityExceptionHandler`** means Spring MVC's own errors (a failed `@Valid`, unreadable JSON, a wrong method) come back as problem details too. One `@ExceptionHandler` method can handle several exception types; its parameter is their common supertype.

The page shows `detail` to you when a request fails, so these messages are written for a person.

### 14. The event stream

`web/SseHub.java`:

```java
package com.example.jobagent.web;

import com.example.jobagent.event.AgentEvent;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.event.EventListener;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

import java.io.IOException;
import java.time.Duration;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

/**
 * Forwards every {@link AgentEvent} to every open browser tab, as Server-Sent Events.
 * The event's name is its type (e.g. "ToolStarted"); its data is the event as JSON.
 */
@Component
public class SseHub {

    private static final Logger log = LoggerFactory.getLogger(SseHub.class);
    private static final Duration TIMEOUT = Duration.ofMinutes(30);

    private final List<SseEmitter> emitters = new CopyOnWriteArrayList<>();

    public SseEmitter subscribe() {
        var emitter = new SseEmitter(TIMEOUT.toMillis());
        emitters.add(emitter);
        emitter.onCompletion(() -> emitters.remove(emitter));
        emitter.onTimeout(() -> emitters.remove(emitter));
        emitter.onError(e -> emitters.remove(emitter));
        return emitter;
    }

    @EventListener
    public void on(AgentEvent event) {
        for (SseEmitter emitter : emitters) {
            try {
                emitter.send(SseEmitter.event()
                        .name(event.getClass().getSimpleName())
                        .data(event));
            } catch (IOException | IllegalStateException e) {
                // The tab was closed; forget it
                log.debug("Dropping a disconnected SSE client: {}", e.getMessage());
                emitters.remove(emitter);
            }
        }
    }

    int subscriberCount() {
        return emitters.size();
    }
}
```

How an `SseEmitter` works:

- **A controller method returns one, and the request stays open.** Spring MVC hands the response over to the emitter and frees the request thread. Each `send(...)` writes one event into the still-open response, from whatever thread calls it.
- **The timeout ends the response** after 30 minutes. The browser's `EventSource` notices and reconnects by itself, so you never see it. Without a timeout, connections from tabs closed without a clean goodbye could pile up.
- **The callbacks** remove an emitter once its connection has completed, timed out or failed.
- **`CopyOnWriteArrayList`** because events arrive on agent threads while browsers subscribe on request threads. Iterating over it while another thread adds to it is safe. Writes copy the whole list, which is fine for a handful of tabs.

**`@EventListener`** on `on(AgentEvent event)` subscribes to every `AgentEvent`, whichever record it is. The SSE event's **name is the record's simple class name** (`ToolStarted`, `Replied`, ...), and its **data is the record as JSON**, written by Jackson. The page listens for events by those names.

If sending fails, the tab has gone: drop it. A failing tab must never break the agent, because this listener runs on the agent's own thread.

> **Simplification:** an event sent while a tab is reconnecting is lost. SSE has a standard fix (each event gets an id, and the browser sends `Last-Event-ID` when it reconnects so the server can replay what was missed), but it needs a buffer of recent events. Here, the page reloads its lists from the API whenever something important happens, so a missed progress line doesn't matter.

### 15. The REST API

`web/ConversationController.java`:

```java
package com.example.jobagent.web;

import com.example.jobagent.agent.ChatService;
import com.example.jobagent.conversation.Conversation;
import com.example.jobagent.conversation.ConversationService;
import com.example.jobagent.conversation.StoredMessage;
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

import java.time.Instant;
import java.util.List;

@RestController
@RequestMapping("/api")
public class ConversationController {

    public record NewConversation(@Size(max = 200) String title) {}

    public record ConversationView(long id, String title, Instant createdAt, boolean busy) {}

    public record NewMessage(@NotBlank @Size(max = 4000) String text) {}

    /** A message as a person sees it. Tool calls and results are left out. */
    public record MessageView(long id, String role, String text, Instant createdAt) {}

    private final ConversationService conversations;
    private final ChatService chat;
    private final SseHub sseHub;

    public ConversationController(ConversationService conversations, ChatService chat, SseHub sseHub) {
        this.conversations = conversations;
        this.chat = chat;
        this.sseHub = sseHub;
    }

    @PostMapping("/conversations")
    @ResponseStatus(HttpStatus.CREATED)
    public ConversationView create(@Valid @RequestBody NewConversation request) {
        String title = request.title() == null || request.title().isBlank() ? "New conversation" : request.title();
        return view(conversations.create(title));
    }

    @GetMapping("/conversations")
    public List<ConversationView> list() {
        return conversations.list().stream().map(this::view).toList();
    }

    @GetMapping("/conversations/{id}/messages")
    public List<MessageView> messages(@PathVariable long id) {
        return conversations.allMessages(id).stream()
                .filter(m -> !m.getRole().equals("tool"))
                .filter(m -> m.getContent() != null && !m.getContent().isBlank())
                .map(m -> new MessageView(m.getId(), m.getRole(), m.getContent(), m.getCreatedAt()))
                .toList();
    }

    /** Starts the agent and returns at once. Watch /api/events for progress and the reply. */
    @PostMapping("/conversations/{id}/messages")
    @ResponseStatus(HttpStatus.ACCEPTED)
    public void send(@PathVariable long id, @Valid @RequestBody NewMessage message) {
        chat.send(id, message.text());
    }

    @GetMapping("/events")
    public SseEmitter events() {
        return sseHub.subscribe();
    }

    private ConversationView view(Conversation c) {
        return new ConversationView(c.getId(), c.getTitle(), c.getCreatedAt(), chat.isBusy(c.getId()));
    }
}
```

- **Request and response shapes are records nested in the controller.** The entities never go out as JSON, so a new column can't leak into the API by accident.
- **`messages` shows what a person needs to read**: your messages, the agent's replies, and the "[Update from the app]" notes. Tool results and tool-call-only assistant messages (which have no text) are left out. The live steps you see in the page come from the event stream, not from here.
- **Sending returns `202 Accepted` with no body.** "I've started; watch the event stream for the result."
- **`@Size(max = 4000)`** on a message stops someone pasting a novel into your context window.

`web/PendingActionController.java`:

```java
package com.example.jobagent.web;

import com.example.jobagent.approval.PendingAction;
import com.example.jobagent.approval.PendingActionService;
import com.example.jobagent.approval.PendingStatus;
import jakarta.validation.Valid;
import jakarta.validation.constraints.Size;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.time.Instant;
import java.util.List;

@RestController
@RequestMapping("/api/pending-actions")
public class PendingActionController {

    public record PendingActionView(long id, long conversationId, String tool, String summary,
                                    String arguments, PendingStatus status, String outcome, Instant createdAt) {}

    /** {@code arguments} is optional: send it only when you've edited them. */
    public record Approval(@Size(max = 20000) String arguments) {}

    public record Rejection(@Size(max = 1000) String reason) {}

    private final PendingActionService service;

    public PendingActionController(PendingActionService service) {
        this.service = service;
    }

    @GetMapping
    public List<PendingActionView> list(@RequestParam(required = false) PendingStatus status) {
        return service.list(status).stream().map(PendingActionController::view).toList();
    }

    @PostMapping("/{id}/approve")
    public PendingActionView approve(@PathVariable long id, @Valid @RequestBody(required = false) Approval approval) {
        return view(service.approve(id, approval == null ? null : approval.arguments()));
    }

    @PostMapping("/{id}/reject")
    public PendingActionView reject(@PathVariable long id, @Valid @RequestBody(required = false) Rejection rejection) {
        return view(service.reject(id, rejection == null ? null : rejection.reason()));
    }

    static PendingActionView view(PendingAction a) {
        return new PendingActionView(a.getId(), a.getConversationId(), a.getToolName(), a.getSummary(),
                a.getArgumentsJson(), a.getStatus(), a.getOutcome(), a.getCreatedAt());
    }
}
```

- **`?status=PENDING`** binds straight to the enum. Leave it out for every action, newest first.
- **`@RequestBody(required = false)`**: approving as-is needs no body at all, so `curl -X POST .../approve` works.
- **Edited `arguments` is a string containing JSON**, not a nested JSON object. It's exactly what you typed in the page's text box, and the server parses and validates it, as the model's arguments are. Typing broken JSON gives a `400` with the parser's complaint, rather than Spring failing to read the request.

The page also has a "Shortlist" list, which reads `GET /api/tracked-jobs`. Writing that endpoint is **Exercise 1**. Until you do, the list stays empty.

### 16. The page

The front end is three static files, given here ready to copy. They live in **`src/main/resources/static/`**: Spring Boot serves everything in that folder as it is, and serves `index.html` for `/`. There's no build step, no npm and no framework.

First, two lines in `application.properties`:

```properties
# The page's files are tiny: always fetch fresh copies, so edits show up without a hard refresh.
# (Jar entries all carry the same 1980 timestamp, which makes Last-Modified useless.)
spring.web.resources.cache.use-last-modified=false
spring.web.resources.cache.cachecontrol.no-cache=true
```

Without them, Spring Boot sends a `Last-Modified` header for each static file, taken from the file's timestamp. Files packaged into a Spring Boot jar all get the same fixed timestamp from 1980 (so that builds are reproducible). The date never changes, so a browser may decide on its own that its copy is fresh enough and keep using an old `app.js` after you've changed it. `no-cache` tells the browser to check with the server every time; the files are a few kilobytes, so that costs nothing.

#### How the page talks to the API

| The page | Calls |
|---|---|
| Loads | `GET /api/conversations`, `GET /api/pending-actions?status=PENDING`, `GET /api/tracked-jobs`, and opens `/api/events` |
| You click a conversation | `GET /api/conversations/{id}/messages` |
| You click New chat | `POST /api/conversations` |
| You send a message | `POST /api/conversations/{id}/messages`, then waits for events |
| You click Approve | `POST /api/pending-actions/{id}/approve`, with `{"arguments": "..."}` only if you changed the text box |
| You click Reject | `POST /api/pending-actions/{id}/reject` with `{"reason": "..."}` |

It opens **one `EventSource('/api/events')`** and listens by event name:

| Event | The page |
|---|---|
| `Thinking` | Shows the "Thinking…" dots (with the step number after the first step) |
| `ToolStarted` | Adds a line: `→ search_jobs {"keywords": "java"}` |
| `ToolFinished` | Adds a line: `← [search_jobs found 4: ...]` |
| `Replied` | Adds the agent's reply and hides the dots |
| `Failed` | Shows the error in red and hides the dots |
| `ApprovalRequested` | Reloads the "Waiting for you" panel |
| `ApprovalDecided` | Reloads the open conversation, so the "[Update from the app]" note appears |
| `DailyRunFinished` | Reloads the conversations and the waiting panel |

Events for other conversations are ignored (`data.conversationId === currentId`), apart from the ones that reload the panels.

Three things in it are deliberate:

- **Everything from the agent is shown with `textContent`, never `innerHTML`.** Job adverts are written by strangers (guide 04's prompt-injection sidebar), and the model can repeat their text. Set as `innerHTML`, an advert containing `<img src=x onerror="...">` would run its script in your page. With `textContent` it is only text. The page builds every element with `document.createElement` for the same reason.
- **The "Jobs by Adzuna" link** at the top is there because Adzuna's terms require that attribution wherever their listings are shown. Keep it.
- **Approve and Reject are disabled on the first click**, so a double click can't approve twice. They're enabled again only if the request fails, for example after an invalid edit, so you can correct it.

Copy each file in full.

<details>
<summary><code>src/main/resources/static/index.html</code></summary>

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Job Search Agent</title>
  <link rel="stylesheet" href="app.css">
</head>
<body>
<header class="top">
  <h1>Job Search Agent</h1>
  <!-- Adzuna's terms ask for this wherever their listings are shown -->
  <a class="attribution" href="https://www.adzuna.co.uk" target="_blank" rel="noopener">Jobs by Adzuna</a>
</header>

<div class="layout">
  <aside class="sidebar">
    <button id="new-chat" class="primary">New chat</button>
    <h2>Conversations</h2>
    <ul id="conversations" class="list"></ul>
    <h2>Shortlist</h2>
    <ul id="tracked" class="list"></ul>
  </aside>

  <main class="chat">
    <div id="messages" class="messages" aria-live="polite">
      <p class="empty">Start a new chat, then ask something like "Find me Java jobs in Glasgow".</p>
    </div>
    <div id="working" class="working" hidden>
      <span class="dots"><span></span><span></span><span></span></span>
      <span id="working-text">Thinking…</span>
    </div>
    <form id="composer" class="composer">
      <textarea id="input" rows="2" placeholder="Ask the agent…" disabled></textarea>
      <button id="send" class="primary" disabled>Send</button>
    </form>
  </main>

  <aside class="approvals">
    <h2>Waiting for you <span id="pending-count" class="badge">0</span></h2>
    <div id="pending"></div>
  </aside>
</div>

<template id="pending-template">
  <article class="card">
    <p class="summary"></p>
    <details>
      <summary>Edit arguments</summary>
      <textarea class="arguments" rows="8" spellcheck="false"></textarea>
    </details>
    <p class="error" hidden></p>
    <div class="actions">
      <button class="approve primary">Approve</button>
      <button class="reject">Reject</button>
    </div>
  </article>
</template>

<script src="app.js"></script>
</body>
</html>
```

</details>

<details>
<summary><code>src/main/resources/static/app.js</code></summary>

```javascript
// The whole front end: plain JavaScript, no build step.
// Everything the agent says is shown with textContent, never innerHTML: job adverts and model
// output are untrusted text, and must never be able to run script in this page.

const $ = (id) => document.getElementById(id);
let currentId = null;

async function api(method, path, body) {
  const response = await fetch(path, {
    method,
    headers: body === undefined ? {} : { 'Content-Type': 'application/json' },
    body: body === undefined ? undefined : JSON.stringify(body),
  });
  if (!response.ok) {
    const problem = await response.json().catch(() => ({}));
    throw new Error(problem.detail || problem.title || response.statusText);
  }
  return response.status === 202 || response.status === 204 ? null : response.json();
}

function el(tag, className, text) {
  const node = document.createElement(tag);
  if (className) node.className = className;
  if (text !== undefined) node.textContent = text;
  return node;
}

// ---- Conversations ----------------------------------------------------------

async function loadConversations() {
  const list = $('conversations');
  list.replaceChildren();
  for (const c of await api('GET', '/api/conversations')) {
    const item = el('li', c.id === currentId ? 'active' : '', c.title);
    item.append(el('span', 'meta', new Date(c.createdAt).toLocaleString()));
    item.onclick = () => openConversation(c.id);
    list.append(item);
  }
}

async function openConversation(id) {
  currentId = id;
  $('input').disabled = $('send').disabled = false;
  const messages = $('messages');
  messages.replaceChildren();
  for (const m of await api('GET', `/api/conversations/${id}/messages`)) {
    addMessage(m.role, m.text);
  }
  setWorking(false);
  loadConversations();
}

function addMessage(role, text) {
  $('messages').querySelector('.empty')?.remove();
  $('messages').append(el('div', `msg ${role}`, text));
  scrollDown();
}

function addStep(text, isError) {
  $('messages').append(el('p', isError ? 'step error' : 'step', text));
  scrollDown();
}

function scrollDown() {
  $('messages').scrollTop = $('messages').scrollHeight;
}

function setWorking(working, text = 'Thinking…') {
  $('working').hidden = !working;
  $('working-text').textContent = text;
  $('send').disabled = working || currentId === null;
}

$('new-chat').onclick = async () => {
  const c = await api('POST', '/api/conversations', { title: `Chat ${new Date().toLocaleString()}` });
  await openConversation(c.id);
  $('input').focus();
};

$('composer').onsubmit = async (event) => {
  event.preventDefault();
  const text = $('input').value.trim();
  if (!text || currentId === null) return;
  $('input').value = '';
  addMessage('user', text);
  setWorking(true);
  try {
    await api('POST', `/api/conversations/${currentId}/messages`, { text });
  } catch (e) {
    addStep(e.message, true);
    setWorking(false);
  }
};

$('input').onkeydown = (event) => {
  if (event.key === 'Enter' && !event.shiftKey) {
    event.preventDefault();
    $('composer').requestSubmit();
  }
};

// ---- Approvals --------------------------------------------------------------

async function loadPending() {
  const pending = await api('GET', '/api/pending-actions?status=PENDING');
  $('pending-count').textContent = pending.length;
  const container = $('pending');
  container.replaceChildren();
  if (pending.length === 0) container.append(el('p', 'empty', 'Nothing to approve.'));
  for (const action of pending) container.append(pendingCard(action));
}

function pendingCard(action) {
  const card = $('pending-template').content.firstElementChild.cloneNode(true);
  card.querySelector('.summary').textContent = action.summary;
  const args = card.querySelector('.arguments');
  args.value = action.arguments;
  const error = card.querySelector('.error');
  const buttons = card.querySelectorAll('button');

  const decide = async (path, body) => {
    buttons.forEach((b) => (b.disabled = true)); // no double clicks: approving twice would run twice
    error.hidden = true;
    try {
      await api('POST', `/api/pending-actions/${action.id}/${path}`, body);
      await Promise.all([loadPending(), loadTracked()]);
    } catch (e) {
      error.textContent = e.message;
      error.hidden = false;
      buttons.forEach((b) => (b.disabled = false));
    }
  };

  card.querySelector('.approve').onclick = () => {
    const edited = args.value.trim() !== action.arguments.trim();
    decide('approve', edited ? { arguments: args.value } : {});
  };
  card.querySelector('.reject').onclick = () => {
    const reason = prompt('Why not? The agent will see this. (optional)');
    if (reason !== null) decide('reject', { reason });
  };
  return card;
}

async function loadTracked() {
  const list = $('tracked');
  list.replaceChildren();
  for (const job of await api('GET', '/api/tracked-jobs')) {
    if (job.status !== 'SHORTLISTED') continue;
    const item = el('li', '', job.title);
    item.append(el('span', 'meta', `${job.company} · ${job.salary}${job.coverLetter ? ' · letter drafted' : ''}`));
    item.title = job.reason || '';
    item.onclick = () => window.open(job.url, '_blank', 'noopener');
    list.append(item);
  }
}

// ---- Live events (Server-Sent Events) ---------------------------------------

const events = new EventSource('/api/events');
const forThisChat = (handler) => (message) => {
  const data = JSON.parse(message.data);
  if (data.conversationId === currentId) handler(data);
};

events.addEventListener('Thinking', forThisChat((e) =>
  setWorking(true, e.step === 1 ? 'Thinking…' : `Thinking (step ${e.step})…`)));
events.addEventListener('ToolStarted', forThisChat((e) => {
  setWorking(true, `Running ${e.tool}…`);
  addStep(`→ ${e.tool} ${e.arguments}`);
}));
events.addEventListener('ToolFinished', forThisChat((e) => addStep(`← ${e.summary}`)));
events.addEventListener('Replied', forThisChat((e) => {
  addMessage('assistant', e.text);
  setWorking(false);
}));
events.addEventListener('Failed', forThisChat((e) => {
  addStep(`The agent failed: ${e.message}`, true);
  setWorking(false);
}));
events.addEventListener('ApprovalRequested', () => loadPending());
events.addEventListener('ApprovalDecided', (message) => {
  const data = JSON.parse(message.data);
  if (data.conversationId === currentId) openConversation(currentId);
});
events.addEventListener('DailyRunFinished', () => {
  loadConversations();
  loadPending();
});

loadConversations();
loadPending();
loadTracked();
```

</details>

<details>
<summary><code>src/main/resources/static/app.css</code></summary>

```css
:root {
  --bg: #f6f7f9; --panel: #fff; --text: #1d2330; --muted: #677085; --line: #dde1e8;
  --accent: #2f5fd0; --accent-text: #fff; --user: #e6edfb; --note: #fff7df; --error: #b3261e;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #15181e; --panel: #1d2129; --text: #e5e8ee; --muted: #9aa3b5; --line: #2e3440;
    --accent: #7ea2ff; --accent-text: #0d1220; --user: #24304a; --note: #3a3320; --error: #ff8a80;
  }
}
* { box-sizing: border-box; }
[hidden] { display: none !important; }
body { margin: 0; font: 15px/1.5 system-ui, sans-serif; background: var(--bg); color: var(--text); }
button { font: inherit; padding: 6px 14px; border-radius: 6px; border: 1px solid var(--line);
         background: var(--panel); color: var(--text); cursor: pointer; }
button.primary { background: var(--accent); color: var(--accent-text); border-color: var(--accent); }
button:disabled { opacity: .5; cursor: default; }
textarea { font: inherit; width: 100%; padding: 8px; border-radius: 6px; border: 1px solid var(--line);
           background: var(--bg); color: var(--text); resize: vertical; }
h2 { font-size: 13px; text-transform: uppercase; letter-spacing: .05em; color: var(--muted); margin: 20px 0 8px; }

.top { display: flex; align-items: center; justify-content: space-between; padding: 10px 16px;
       background: var(--panel); border-bottom: 1px solid var(--line); }
.top h1 { font-size: 18px; margin: 0; }
.attribution { color: var(--accent); font-weight: 600; text-decoration: none; }

.layout { display: grid; grid-template-columns: 240px 1fr 340px; height: calc(100vh - 49px); }
.sidebar, .approvals { overflow-y: auto; padding: 12px 16px; background: var(--panel); }
.sidebar { border-right: 1px solid var(--line); }
.approvals { border-left: 1px solid var(--line); }
.list { list-style: none; margin: 0; padding: 0; }
.list li { padding: 6px 8px; border-radius: 6px; cursor: pointer; font-size: 14px; }
.list li:hover, .list li.active { background: var(--user); }
.list .meta { display: block; color: var(--muted); font-size: 12px; }

.chat { display: flex; flex-direction: column; min-width: 0; }
.messages { flex: 1; overflow-y: auto; padding: 16px; }
.msg { max-width: 760px; margin: 0 0 12px; padding: 10px 14px; border-radius: 10px; white-space: pre-wrap;
       background: var(--panel); border: 1px solid var(--line); overflow-wrap: anywhere; }
.msg.user { background: var(--user); margin-left: auto; }
.msg.system { background: var(--note); font-size: 13px; }
.step { color: var(--muted); font-size: 13px; margin: 0 0 6px; font-family: ui-monospace, monospace;
        overflow-wrap: anywhere; }
.step.error { color: var(--error); }
.empty { color: var(--muted); }

.working { display: flex; gap: 10px; align-items: center; padding: 4px 16px; color: var(--muted); }
.dots span { display: inline-block; width: 7px; height: 7px; margin-right: 3px; border-radius: 50%;
             background: var(--accent); animation: bounce 1.2s infinite ease-in-out; }
.dots span:nth-child(2) { animation-delay: .15s; }
.dots span:nth-child(3) { animation-delay: .3s; }
@keyframes bounce { 0%, 80%, 100% { transform: scale(.5); opacity: .4; } 40% { transform: scale(1); opacity: 1; } }

.composer { display: flex; gap: 8px; padding: 12px 16px; border-top: 1px solid var(--line); background: var(--panel); }

.badge { display: inline-block; min-width: 20px; padding: 0 6px; border-radius: 10px; text-align: center;
         background: var(--accent); color: var(--accent-text); font-size: 12px; }
.card { border: 1px solid var(--line); border-radius: 10px; padding: 12px; margin-bottom: 12px; background: var(--bg); }
.card .summary { margin: 0 0 8px; }
.card details { margin-bottom: 8px; font-size: 13px; }
.card .arguments { font-family: ui-monospace, monospace; font-size: 12px; margin-top: 6px; }
.card .actions { display: flex; gap: 8px; }
.error { color: var(--error); font-size: 13px; }

@media (max-width: 900px) {
  .layout { grid-template-columns: 1fr; height: auto; }
  .sidebar, .approvals { border: 0; border-bottom: 1px solid var(--line); }
  .messages { min-height: 50vh; }
}
```

</details>

Notice `[hidden] { display: none !important; }` near the top of the CSS. The "Thinking…" bar uses the HTML `hidden` attribute, but `.working { display: flex; }` would otherwise override it, and the dots would never disappear. See Common errors.

### 17. Test the whole flow

This test drives the real app through its HTTP API, with a scripted model. It needs two helpers in the `testing` package.

**A clock you can move.** Testing "approved 20 days later" needs time to pass on demand. `src/test/java/com/example/jobagent/testing/MutableClock.java`:

```java
package com.example.jobagent.testing;

import java.time.Clock;
import java.time.Duration;
import java.time.Instant;
import java.time.ZoneId;
import java.time.ZoneOffset;

/** A clock a test can move forward, to see what happens after days have passed. */
public class MutableClock extends Clock {

    private Instant now;

    public MutableClock(Instant start) {
        this.now = start;
    }

    public void set(Instant instant) {
        this.now = instant;
    }

    public void advance(Duration duration) {
        this.now = now.plus(duration);
    }

    @Override
    public Instant instant() {
        return now;
    }

    @Override
    public ZoneId getZone() {
        return ZoneOffset.UTC;
    }

    @Override
    public Clock withZone(ZoneId zone) {
        return this;
    }
}
```

Every class in the app gets the time from the one `Clock` bean (guide 03's `ClockConfig`). Replace that bean with a `MutableClock`, and the whole app's idea of "now" is under the test's control.

**A scripted model that can look things up at run time.** The flow test wants the model to shortlist "the job that the search just found". But the job's id is created by the database *during* the search, after the test has written its script. So `ScriptedChatModel` gets a lazy version of `thenCalls`, whose arguments are computed when the model is called. The script becomes a queue of `Supplier`s (import `java.util.function.Supplier`):

```java
    private final Deque<Supplier<Message.Assistant>> script = new ArrayDeque<>();
```

```java
    public ScriptedChatModel thenCalls(String tool, String argumentsJson) {
        return thenCallsLazily(tool, () -> argumentsJson);
    }

    /** For arguments that can only be known when the model is called, e.g. an id from a search. */
    public ScriptedChatModel thenCallsLazily(String tool, Supplier<String> argumentsJson) {
        String id = "call_" + (script.size() + 1);
        script.add(() -> new Message.Assistant(null, List.of(new ToolCall(id, tool, argumentsJson.get()))));
        return this;
    }

    public ScriptedChatModel thenReplies(String text) {
        script.add(() -> new Message.Assistant(text));
        return this;
    }
```

In `chat(...)`, the last line becomes `return script.removeFirst().get();`. And because one model will be shared by every test in a class, add:

```java
    /** Forget the script and the requests, for a model shared between tests. */
    public void reset() {
        script.clear();
        requests.clear();
        toolsOffered.clear();
    }
```

Now the test. `src/test/java/com/example/jobagent/web/AgentFlowTest.java`:

```java
package com.example.jobagent.web;

import com.example.jobagent.approval.PendingActionRepository;
import com.example.jobagent.conversation.ConversationRepository;
import com.example.jobagent.conversation.StoredMessageRepository;
import com.example.jobagent.job.JobRepository;
import com.example.jobagent.llm.ChatModelClient;
import com.example.jobagent.testing.MutableClock;
import com.example.jobagent.testing.ScriptedChatModel;
import com.example.jobagent.tracking.TrackedJobRepository;
import com.example.jobagent.tracking.TrackingStatus;
import com.github.tomakehurst.wiremock.junit5.WireMockExtension;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.RegisterExtension;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.springframework.test.context.bean.override.convention.TestBean;
import org.springframework.test.web.servlet.assertj.MockMvcTester;

import java.time.Clock;
import java.time.Duration;
import java.time.Instant;
import java.util.concurrent.Executor;

import static com.github.tomakehurst.wiremock.client.WireMock.aResponse;
import static com.github.tomakehurst.wiremock.client.WireMock.get;
import static com.github.tomakehurst.wiremock.client.WireMock.urlPathEqualTo;
import static com.github.tomakehurst.wiremock.core.WireMockConfiguration.wireMockConfig;
import static org.assertj.core.api.Assertions.assertThat;

/**
 * The whole web flow, with a scripted model: chat, a proposal is queued, a person decides later.
 * Adzuna is played by WireMock, with the evals' saved adverts, so the search finds jobs.
 */
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
class AgentFlowTest {

    static final ScriptedChatModel MODEL = new ScriptedChatModel();
    static final MutableClock CLOCK = new MutableClock(Instant.parse("2026-11-30T09:00:00Z"));

    @TestBean
    ChatModelClient chatModelClient;
    @TestBean
    Clock clock;
    /** Run agent turns on the test's own thread, so each request has finished when it returns. */
    @TestBean(name = "agentExecutor")
    Executor agentExecutor;

    static ChatModelClient chatModelClient() { return MODEL; }
    static Clock clock() { return CLOCK; }
    static Executor agentExecutor() { return Runnable::run; }

    @RegisterExtension
    static WireMockExtension adzuna = WireMockExtension.newInstance()
            .options(wireMockConfig().dynamicPort().usingFilesUnderClasspath("wiremock"))
            .build();

    @DynamicPropertySource
    static void adzunaIsWireMock(DynamicPropertyRegistry registry) {
        registry.add("adzuna.base-url", adzuna::baseUrl);
        registry.add("adzuna.app-id", () -> "test");
        registry.add("adzuna.app-key", () -> "test");
    }

    @Autowired
    MockMvcTester mvc;
    @Autowired
    PendingActionRepository pendingActions;
    @Autowired
    StoredMessageRepository messages;
    @Autowired
    ConversationRepository conversations;
    @Autowired
    TrackedJobRepository trackedJobs;
    @Autowired
    JobRepository jobs;

    @BeforeEach
    void cleanSlate() {
        MODEL.reset();
        CLOCK.set(Instant.parse("2026-11-30T09:00:00Z"));
        pendingActions.deleteAll();
        messages.deleteAll();
        conversations.deleteAll();
        trackedJobs.deleteAll();
        jobs.deleteAll();
    }

    @BeforeEach
    void adzunaReturnsTheEvalJobs() {
        adzuna.stubFor(get(urlPathEqualTo("/jobs/gb/search/1"))
                .willReturn(aResponse().withHeader("Content-Type", "application/json")
                        .withBodyFile("adzuna/eval-jobs.json")));
    }

    long newConversation() {
        var result = mvc.post().uri("/api/conversations")
                .contentType(MediaType.APPLICATION_JSON).content("{\"title\": \"Test\"}").exchange();
        assertThat(result).hasStatus(HttpStatus.CREATED);
        return conversations.findAll().getFirst().getId();
    }

    /** The model searches, proposes the first result, then replies. Returns the pending action's id. */
    long chatUntilAProposal(long conversationId) {
        MODEL.thenCalls("search_jobs", "{\"keywords\": \"java\"}");
        // We don't know the job's id until the search has stored it, so the script reads it from the database
        var result = mvc.post().uri("/api/conversations/{id}/messages", conversationId)
                .contentType(MediaType.APPLICATION_JSON).content("{\"text\": \"Find me Java jobs\"}");
        MODEL.thenCallsLazily("shortlist_job", () -> "{\"jobId\": %d, \"matchScore\": 85, \"whyThisJob\": \"Spring Boot, hybrid\"}"
                .formatted(jobs.findAll().getFirst().getId()));
        MODEL.thenReplies("I've proposed one job for your shortlist.");
        assertThat(result.exchange()).hasStatus(HttpStatus.ACCEPTED);
        return pendingActions.findAll().getFirst().getId();
    }

    @Test
    void aProposalWaitsForThePersonInsteadOfRunning() {
        long conversationId = newConversation();

        long pendingId = chatUntilAProposal(conversationId);

        assertThat(trackedJobs.count()).isZero();
        assertThat(mvc.get().uri("/api/pending-actions?status=PENDING")).hasStatusOk()
                .bodyJson().extractingPath("$[0].id").asNumber().isEqualTo((int) pendingId);
        assertThat(mvc.get().uri("/api/pending-actions?status=PENDING")).bodyJson()
                .extractingPath("$[0].summary").asString().startsWith("Shortlist \"");
        assertThat(MODEL.lastToolResult()).contains("\"waitingForUser\":true");
        assertThat(mvc.get().uri("/api/conversations/{id}/messages", conversationId)).hasStatusOk()
                .bodyJson().extractingPath("$[*].role").asArray().containsExactly("user", "assistant");
    }

    @Test
    void approvingRunsTheToolAndTellsTheModel() {
        long conversationId = newConversation();
        long pendingId = chatUntilAProposal(conversationId);

        assertThat(mvc.post().uri("/api/pending-actions/{id}/approve", pendingId)).hasStatusOk()
                .bodyJson().extractingPath("$.status").isEqualTo("APPROVED");

        assertThat(trackedJobs.findAll()).singleElement()
                .extracting(t -> t.getStatus()).isEqualTo(TrackingStatus.SHORTLISTED);
        assertThat(messages.findByConversationIdOrderById(conversationId).getLast().getContent())
                .startsWith("[Update from the app] Your request " + pendingId)
                .contains("was approved by the user");
    }

    @Test
    void approvingWithEditsUsesTheEdits() {
        long pendingId = chatUntilAProposal(newConversation());
        long jobId = jobs.findAll().getFirst().getId();

        var result = mvc.post().uri("/api/pending-actions/{id}/approve", pendingId)
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                        {"arguments": "{\\"jobId\\": %d, \\"matchScore\\": 60, \\"whyThisJob\\": \\"My words\\"}"}"""
                        .formatted(jobId));

        assertThat(result).hasStatusOk();
        assertThat(trackedJobs.findAll()).singleElement().satisfies(t -> {
            assertThat(t.getMatchScore()).isEqualTo(60);
            assertThat(t.getReason()).isEqualTo("My words");
        });
    }

    @Test
    void invalidEditsAreRefusedAndTheProposalStaysPending() {
        long pendingId = chatUntilAProposal(newConversation());

        var result = mvc.post().uri("/api/pending-actions/{id}/approve", pendingId)
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"arguments\": \"{\\\"jobId\\\": 1, \\\"matchScore\\\": 500}\"}");

        assertThat(result).hasStatus(HttpStatus.BAD_REQUEST)
                .bodyJson().extractingPath("$.detail").asString()
                .contains("matchScore must be less than or equal to 100")
                .contains("whyThisJob must not be blank");
        assertThat(pendingActions.findById(pendingId).orElseThrow().getStatus().name()).isEqualTo("PENDING");
    }

    @Test
    void rejectingRemembersTheJobAsRejected() {
        long pendingId = chatUntilAProposal(newConversation());

        assertThat(mvc.post().uri("/api/pending-actions/{id}/reject", pendingId)
                .contentType(MediaType.APPLICATION_JSON).content("{\"reason\": \"Too far to commute\"}"))
                .hasStatusOk();

        assertThat(trackedJobs.findAll()).singleElement().satisfies(t -> {
            assertThat(t.getStatus()).isEqualTo(TrackingStatus.REJECTED);
            assertThat(t.getReason()).isEqualTo("Too far to commute");
        });
    }

    @Test
    void aDecisionCanOnlyBeMadeOnce() {
        long pendingId = chatUntilAProposal(newConversation());
        mvc.post().uri("/api/pending-actions/{id}/approve", pendingId).exchange();

        assertThat(mvc.post().uri("/api/pending-actions/{id}/reject", pendingId))
                .hasStatus(HttpStatus.CONFLICT)
                .bodyJson().extractingPath("$.detail").asString().contains("already been decided: APPROVED");
    }

    @Test
    void approvingAnOldProposalForAVanishedAdvertExpiresIt() {
        long pendingId = chatUntilAProposal(newConversation());
        CLOCK.advance(Duration.ofDays(20));

        assertThat(mvc.post().uri("/api/pending-actions/{id}/approve", pendingId)).hasStatusOk()
                .bodyJson().extractingPath("$.status").isEqualTo("EXPIRED");

        assertThat(trackedJobs.count()).isZero();
    }

    @Test
    void unknownIdsAreNotFound() {
        assertThat(mvc.post().uri("/api/pending-actions/999/approve")).hasStatus(HttpStatus.NOT_FOUND);
        assertThat(mvc.post().uri("/api/conversations/999/messages")
                .contentType(MediaType.APPLICATION_JSON).content("{\"text\": \"hi\"}"))
                .hasStatus(HttpStatus.NOT_FOUND)
                .hasContentType(MediaType.APPLICATION_PROBLEM_JSON);
    }

    @Test
    void anEmptyMessageIsABadRequest() {
        long conversationId = newConversation();

        assertThat(mvc.post().uri("/api/conversations/{id}/messages", conversationId)
                .contentType(MediaType.APPLICATION_JSON).content("{\"text\": \"\"}"))
                .hasStatus(HttpStatus.BAD_REQUEST);
    }

    @Test
    void theChatPageIsServed() {
        assertThat(mvc.get().uri("/index.html")).hasStatusOk()
                .bodyText().contains("Jobs by Adzuna");
    }
}
```

**`@TestBean`** (from Spring Framework, package `org.springframework.test.context.bean.override.convention`) replaces a bean in the test's application context. Put it on a field of the bean's type, and write a **static method with the same name as the field** that returns the replacement. Here it replaces three beans:

| Field | Replaced with | Why |
|---|---|---|
| `chatModelClient` | The shared `ScriptedChatModel` | No real model in tests |
| `clock` | The shared `MutableClock` | So a test can jump 20 days ahead |
| `agentExecutor` (by name) | `Runnable::run` | Runs each turn on the test's own thread, so when the `POST` returns `202`, the turn has already finished |

The last one matters. With the real virtual-thread executor, the test would have to wait and poll for the agent to finish. With `Runnable::run`, "start in the background" becomes "run now", and the test stays simple and deterministic.

The replacements are `static` fields because the factory methods are static. Spring caches the application context between test classes with the same configuration, and every test in the class shares one model and one clock, which is why `cleanSlate` resets both and empties the tables (children before parents, because of the foreign keys). The class isn't `@Transactional`: the agent's own transactions must really commit, as they do in the running app.

**Adzuna is played by WireMock**, as in guide 02's evals. The search has to find jobs, but the test profile switches Adzuna off and points it where nothing listens, so no test can reach the real site. `@DynamicPropertySource` points `adzuna.base-url` at WireMock's random port and sets a dummy key, which switches Adzuna on for this class only. Before each test, `adzunaReturnsTheEvalJobs` answers every search with the evals' saved adverts, `adzuna/eval-jobs.json`. So the search always stores the same jobs, and the first is the Senior Java Developer at Clydeside Health Tech. (Changing properties gives the class an application context of its own, rather than one shared with other test classes.)

**`chatUntilAProposal`** is the scripted chat. The model searches, then shortlists the first job found, then replies. `thenCallsLazily` reads the job's id from the database at the moment the model is "called" for the second time, after the search has stored the jobs. (The request is built first and only sent at `exchange()`, which is why the rest of the script can be added in between.)

What each test proves:

- **`aProposalWaitsForThePersonInsteadOfRunning`**: after the chat, nothing is on the shortlist, one action is waiting with a person-readable summary, the model was told `"waitingForUser":true`, and the conversation shows you only your message and the agent's reply.
- **`approvingRunsTheToolAndTellsTheModel`**: approving is what shortlists the job, and the conversation ends with the "[Update from the app]" note.
- **`approvingWithEditsUsesTheEdits`**: your edited score and reason are what get saved. (The JSON-in-a-JSON-string body needs escaped quotes; in a Java text block, `\\"` gives `\"`.)
- **`invalidEditsAreRefusedAndTheProposalStaysPending`**: an edit with a score of 500 and no reason is refused with both problems listed, and the action is still pending.
- **`rejectingRemembersTheJobAsRejected`**: rejection goes through `onRejected`, so the job is stored as `REJECTED` with your reason, and won't be proposed again.
- **`aDecisionCanOnlyBeMadeOnce`**: approve, then reject: `409`.
- **`approvingAnOldProposalForAVanishedAdvertExpiresIt`**: 20 days later, the advert hasn't been seen for over 14 days, so approving expires it and nothing is shortlisted.
- **`unknownIdsAreNotFound`**: `404`s, as `application/problem+json`.
- **`anEmptyMessageIsABadRequest`**: `@NotBlank` on the message.
- **`theChatPageIsServed`**: the static page is there, Adzuna attribution included.

### 18. Test the event stream

`src/test/java/com/example/jobagent/web/SseHubTest.java`:

```java
package com.example.jobagent.web;

import com.example.jobagent.event.AgentEvent;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.web.servlet.assertj.MockMvcTester;
import org.springframework.test.web.servlet.assertj.MvcTestResult;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
class SseHubTest {

    @Autowired
    MockMvcTester mvc;
    @Autowired
    ApplicationEventPublisher events;

    @Test
    void agentEventsAreStreamedToTheBrowser() throws Exception {
        // asyncExchange: start the request without waiting for it to end (an event stream never does)
        MvcTestResult stream = mvc.get().uri("/api/events").asyncExchange();

        events.publishEvent(new AgentEvent.ToolStarted(7, "search_jobs", "{\"keywords\":\"java\"}"));

        assertThat(stream.getResponse().getContentType()).startsWith("text/event-stream");
        assertThat(stream.getResponse().getContentAsString())
                .contains("event:ToolStarted")
                .contains("\"conversationId\":7")
                .contains("\"tool\":\"search_jobs\"");
    }
}
```

The test subscribes, publishes an event as the agent would, and reads what was written to the open response: the event name, and the record as JSON.

The one trap is **`asyncExchange()`**. `MockMvcTester`'s usual `exchange()` treats an asynchronous request (and an `SseEmitter` makes one) as unfinished, and waits for it to complete before letting you look at the result. An event stream never completes, so `exchange()` would wait until it gave up, and the test would fail without ever checking the stream. `asyncExchange()` starts the request and hands it back to you while it's still open.

Run the tests:

```bash
./mvnw test
```

```
[INFO] Tests run: 90, Failures: 0, Errors: 0, Skipped: 0
```

79 after Parts A and B, plus 10 from `AgentFlowTest` and 1 from `SseHubTest`.

### 19. Try it

You need Ollama running with `qwen3:8b`, as in guide 01, and your Adzuna keys set, as in guide 02.

**In IntelliJ:** run `JobSearchAgentApplication`. If your run configuration still has the console arguments from guide 04 (`--jobagent.console.enabled=true --spring.main.web-application-type=none`), **remove them**: with them, there's no web server, and approvals go to the console instead of the queue. **In a terminal:**

```bash
./mvnw spring-boot:run
```

Open **http://localhost:8080**.

1. Click **New chat** and ask "Find me Java jobs in Glasgow". The dots appear, and the steps stream in as the agent works. Something like:

   ```
   → search_jobs {"keywords": "java", "location": "Glasgow"}
   ← [search_jobs found 3: #1 ...; #2 ...; #3 ...]
   → get_job_details {"jobId": 1}
   ← [get_job_details: read the full advert for #1 ...]
   → shortlist_job {"jobId": 1, "matchScore": 85, "whyThisJob": "..."}
   ← {"waitingForUser":true,"pendingActionId":1,"note":"Saved for the user to approve later. ..."}
   ```

   followed by a reply saying there's a proposal waiting for you. What the model actually does varies from run to run, the jobs are whatever Adzuna has today, and a local model can take a minute.

2. Proposals appear on the right, under **Waiting for you**. Each shows the description from `describe`.
   - **Approve** one. It disappears from the panel, and an "[Update from the app]" note appears in the conversation.
   - Open **Edit arguments** on another, change the `matchScore` or the `whyThisJob`, then **Approve**. Break the JSON on purpose first, and see the `400` message under the card.
   - **Reject** one, with a reason.
3. Ask "Why do you think I rejected that one?" It can answer from the note in its history, because the note is part of the window it's sent.
4. Stop the app and start it again. The conversations and the waiting proposals are still there.

To see the raw event stream, open a second terminal while the agent works:

```bash
curl -N http://localhost:8080/api/events
```

(`-N` turns off curl's buffering, so each event prints as it arrives.) And the queue without the page:

```bash
curl -s 'http://localhost:8080/api/pending-actions?status=PENDING'
curl -s -X POST http://localhost:8080/api/pending-actions/1/approve
curl -s -X POST http://localhost:8080/api/pending-actions/1/reject \
  -H 'Content-Type: application/json' -d '{"reason":"Changed my mind"}'
```

The last one is a `409`: you approved it a moment ago. To look at the tables themselves, use the H2 console from guide 03 at http://localhost:8080/h2-console.

## Part D: The daily run

### 20. A scheduled run

Create the package `com.example.jobagent.schedule`, and `schedule/DailyRun.java`:

```java
package com.example.jobagent.schedule;

import com.example.jobagent.agent.ChatService;
import com.example.jobagent.approval.PendingActionRepository;
import com.example.jobagent.approval.PendingStatus;
import com.example.jobagent.conversation.Conversation;
import com.example.jobagent.conversation.ConversationService;
import com.example.jobagent.event.AgentEvent;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.scheduling.annotation.EnableScheduling;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.time.Clock;
import java.time.LocalDate;

/** Once a day, search for new jobs and leave proposals in the approval queue for you. */
@Component
@EnableScheduling
@ConditionalOnProperty(name = "jobagent.daily-run.enabled", havingValue = "true")
public class DailyRun {

    static final String PROMPT = """
            This is your daily run; the user isn't here. Search for jobs that match my profile, \
            then propose the strong matches with shortlist_job. Skip any I've already decided about. \
            Finish with a short summary of what you found and proposed.""";

    private final ConversationService conversations;
    private final ChatService chat;
    private final PendingActionRepository pendingActions;
    private final ApplicationEventPublisher events;
    private final Clock clock;

    public DailyRun(ConversationService conversations, ChatService chat, PendingActionRepository pendingActions,
                    ApplicationEventPublisher events, Clock clock) {
        this.conversations = conversations;
        this.chat = chat;
        this.pendingActions = pendingActions;
        this.events = events;
        this.clock = clock;
    }

    @Scheduled(cron = "${jobagent.daily-run.cron:0 0 7 * * MON-FRI}")
    public void run() {
        Conversation conversation = conversations.create("Daily run " + LocalDate.now(clock));
        chat.runTurn(conversation.getId(), PROMPT);
        long proposals = pendingActions.countByConversationIdAndStatus(conversation.getId(), PendingStatus.PENDING);
        events.publishEvent(new AgentEvent.DailyRunFinished(conversation.getId(), (int) proposals));
    }
}
```

- **`@ConditionalOnProperty`**: the bean exists only when `jobagent.daily-run.enabled=true`.
- **`@EnableScheduling` sits on this class**, not on the application class. Spring only sets up its scheduler when it finds `@EnableScheduling` on a bean it creates, so while the run is switched off, no scheduler exists at all.
- **Each run gets its own conversation**, titled with the date, so you can open it in the page and read what the agent did and why.
- **It calls `runTurn` directly**, on the scheduler's thread. There's no request to answer with `202`, and no reason to start another thread.
- **The prompt is written as if from you**, and says you aren't there, so the model doesn't end by asking a question nobody will answer.
- **`DailyRunFinished`** carries the number of proposals left waiting. The page reloads when it arrives, and in the appendix a notifier will turn it into an email.

Spring's cron expressions have **six fields**, starting with seconds:

```
┌───────────── second (0)
│ ┌─────────── minute (0)
│ │ ┌───────── hour (7)
│ │ │ ┌─────── day of month (any)
│ │ │ │ ┌───── month (any)
│ │ │ │ │ ┌─── day of week (Monday to Friday)
0 0 7 * * MON-FRI
```

That's 07:00 on weekdays, in the server's time zone (`@Scheduled` has a `zone` attribute if you need another). Unix `crontab` uses five fields, with no seconds; paste one of those here and Spring refuses to start.

Add to `application.properties`:

```properties
# The daily run: search and propose while you're away. Off until you switch it on.
jobagent.daily-run.enabled=false
jobagent.daily-run.cron=0 0 7 * * MON-FRI
```

### 21. Test the daily run

`src/test/java/com/example/jobagent/schedule/DailyRunTest.java`:

```java
package com.example.jobagent.schedule;

import com.example.jobagent.approval.PendingActionRepository;
import com.example.jobagent.approval.PendingStatus;
import com.example.jobagent.event.AgentEvent;
import com.example.jobagent.job.JobRepository;
import com.example.jobagent.llm.ChatModelClient;
import com.example.jobagent.testing.ScriptedChatModel;
import com.github.tomakehurst.wiremock.junit5.WireMockExtension;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.RegisterExtension;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.springframework.test.context.bean.override.convention.TestBean;
import org.springframework.test.context.event.ApplicationEvents;
import org.springframework.test.context.event.RecordApplicationEvents;

import static com.github.tomakehurst.wiremock.client.WireMock.aResponse;
import static com.github.tomakehurst.wiremock.client.WireMock.get;
import static com.github.tomakehurst.wiremock.client.WireMock.urlPathEqualTo;
import static com.github.tomakehurst.wiremock.core.WireMockConfiguration.wireMockConfig;
import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest(properties = "jobagent.daily-run.enabled=true")
@ActiveProfiles("test")
@RecordApplicationEvents
class DailyRunTest {

    static final ScriptedChatModel MODEL = new ScriptedChatModel();

    @TestBean
    ChatModelClient chatModelClient;

    static ChatModelClient chatModelClient() { return MODEL; }

    @RegisterExtension
    static WireMockExtension adzuna = WireMockExtension.newInstance()
            .options(wireMockConfig().dynamicPort().usingFilesUnderClasspath("wiremock"))
            .build();

    @DynamicPropertySource
    static void adzunaIsWireMock(DynamicPropertyRegistry registry) {
        registry.add("adzuna.base-url", adzuna::baseUrl);
        registry.add("adzuna.app-id", () -> "test");
        registry.add("adzuna.app-key", () -> "test");
    }

    @Autowired
    DailyRun dailyRun;
    @Autowired
    JobRepository jobs;
    @Autowired
    PendingActionRepository pendingActions;
    @Autowired
    ApplicationEvents events;

    @BeforeEach
    void adzunaReturnsTheEvalJobs() {
        adzuna.stubFor(get(urlPathEqualTo("/jobs/gb/search/1"))
                .willReturn(aResponse().withHeader("Content-Type", "application/json")
                        .withBodyFile("adzuna/eval-jobs.json")));
    }

    @Test
    void searchesProposesAndLeavesTheProposalsForLater() {
        MODEL.thenCalls("search_jobs", "{\"keywords\": \"java\"}")
             .thenCallsLazily("shortlist_job", () -> "{\"jobId\": %d, \"matchScore\": 80, \"whyThisJob\": \"Fits\"}"
                     .formatted(jobs.findAll().getFirst().getId()))
             .thenReplies("Found some jobs and proposed one.");

        dailyRun.run();

        assertThat(MODEL.request(0).get(1)).isInstanceOfSatisfying(
                com.example.jobagent.llm.Message.User.class,
                user -> assertThat(user.content()).startsWith("This is your daily run"));
        AgentEvent.DailyRunFinished finished = events.stream(AgentEvent.DailyRunFinished.class).findFirst().orElseThrow();
        assertThat(finished.newProposals()).isEqualTo(1);
        // Count this run's proposals only: other tests share the in-memory database
        assertThat(pendingActions.countByConversationIdAndStatus(finished.conversationId(), PendingStatus.PENDING))
                .isEqualTo(1);
    }
}
```

- **`properties = "jobagent.daily-run.enabled=true"`** switches the run on for this test's context only, so the `DailyRun` bean exists to be injected.
- **The test calls `run()` itself.** Nobody wants a test that waits until 7 a.m. The schedule is Spring's job; the test checks what a run does.
- **Adzuna is played by WireMock**, set up as in `AgentFlowTest`, so the run's search finds the evals' saved adverts and has a job to propose.
- **`thenCallsLazily`** again, because the job's id exists only once the search has stored it.
- **`@RecordApplicationEvents`** makes Spring record every application event published during the test, and **`ApplicationEvents`** lets you query them by type. Here it finds the `DailyRunFinished` event, which says the run left one proposal, and gives the run's conversation id. The test then counts that conversation's pending actions in the database. Counting *all* pending actions would be fragile: every `@SpringBootTest` with the `test` profile shares the same in-memory database, and another test class may have left proposals behind.
- **`MODEL.request(0).get(1)`** is the first message after the system prompt in the first call to the model: the daily prompt, sent as a user message.

Run the tests: 91.

### 22. Try the daily run

You don't want to wait until 7 a.m. to see it work. In `application.properties`, switch it on and make it run at the start of every minute:

```properties
jobagent.daily-run.enabled=true
jobagent.daily-run.cron=0 * * * * *
```

Start the app and open http://localhost:8080. Within a minute, a conversation called "Daily run 2026-…" appears in the list, and its proposals land in **Waiting for you**. Open the conversation to read what the agent did.

Then **put both lines back** (`enabled=false`, and the weekday cron). Left like this, it starts a new run and a new conversation every minute, each one using the model and calling Adzuna. (Spring Boot's scheduler uses one thread by default, so a run that takes longer than a minute delays the next one rather than overlapping it.)

To use it for real, set `jobagent.daily-run.enabled=true` with the default cron, and keep the app running. Each weekday morning there'll be a new conversation and new proposals waiting for you.

---

## Your turn

### Exercise 1: the shortlist endpoint

The page's **Shortlist** list calls `GET /api/tracked-jobs`, which doesn't exist yet. Write `web/TrackedJobController.java`. It should return every tracked job, most recently updated first, as a list of:

```java
    public record TrackedJobView(long jobId, String title, String company, String location, String salary,
                                 String url, String source, TrackingStatus status, Integer matchScore,
                                 String reason, String coverLetter) {}
```

`salary` is the job's salary as display text. `TrackedJobRepository` already has the query you need. Remember that guide 03 set `spring.jpa.open-in-view=false`.

Restart the app, approve a proposal, and the job appears under Shortlist. Click it to open the advert.

<details>
<summary>Solution</summary>

```java
package com.example.jobagent.web;

import com.example.jobagent.tracking.TrackedJobRepository;
import com.example.jobagent.tracking.TrackingStatus;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequestMapping("/api/tracked-jobs")
public class TrackedJobController {

    public record TrackedJobView(long jobId, String title, String company, String location, String salary,
                                 String url, String source, TrackingStatus status, Integer matchScore,
                                 String reason, String coverLetter) {}

    private final TrackedJobRepository trackedJobs;

    public TrackedJobController(TrackedJobRepository trackedJobs) {
        this.trackedJobs = trackedJobs;
    }

    @GetMapping
    @Transactional(readOnly = true)
    public List<TrackedJobView> list() {
        return trackedJobs.findAllByOrderByUpdatedAtDesc().stream()
                .map(t -> new TrackedJobView(t.getJob().getId(), t.getJob().getTitle(), t.getJob().getCompany(),
                        t.getJob().getLocation(), t.getJob().salary().text(), t.getJob().getUrl(),
                        t.getJob().getSource(), t.getStatus(), t.getMatchScore(), t.getReason(), t.getCoverLetter()))
                .toList();
    }
}
```

- **`findAllByOrderByUpdatedAtDesc`** has `@EntityGraph(attributePaths = "job")`, so each tracked job's `Job` is loaded in the same query, not one extra query per row.
- **`@Transactional(readOnly = true)`** on the method keeps a session open while the views are built. With `open-in-view=false`, touching a lazy association outside a transaction throws `LazyInitializationException`. The entity graph already avoids that here; the transaction is a safety net if someone later reads another association. Putting it on a controller method is a shortcut; a service method would be the tidier home.
- The view returns **every** status, and the page shows only `SHORTLISTED`. The API stays general; the page decides what to show.

This exercise adds no tests. Try `curl -s http://localhost:8080/api/tracked-jobs` to check it, or add a test to `AgentFlowTest` if you like (the checkpoint count below assumes you didn't).

</details>

### Exercise 2: test `ChatService`'s one-turn rule

Write `src/test/java/com/example/jobagent/agent/ChatServiceTest.java`, a plain unit test (no Spring), with two tests:

1. While a turn is in progress, a second `send` to the same conversation throws `ConversationBusyException`.
2. When a turn ends, even by throwing, the conversation isn't busy any more.

Hint: the problem is making a turn "in progress" in a test. Give `ChatService` an `Executor` that doesn't run tasks at all, but keeps them until the test decides to run them. Mock `ConversationService` and `AgentLoop` with Mockito.

<details>
<summary>Solution</summary>

```java
package com.example.jobagent.agent;

import com.example.jobagent.conversation.Conversation;
import com.example.jobagent.conversation.ConversationService;
import org.junit.jupiter.api.Test;

import java.time.Clock;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.Executor;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

class ChatServiceTest {

    /** An executor that holds tasks until the test runs them, so a turn can be "in progress". */
    static class HeldExecutor implements Executor {
        final List<Runnable> held = new ArrayList<>();

        public void execute(Runnable task) {
            held.add(task);
        }
    }

    HeldExecutor executor = new HeldExecutor();
    ConversationService conversations = mock(ConversationService.class);
    AgentLoop agent = mock(AgentLoop.class);
    ChatService chat = new ChatService(agent, conversations, mock(SystemPrompt.class),
            event -> {}, executor, Clock.systemUTC());

    @Test
    void oneTurnAtATimePerConversation() {
        when(conversations.get(1)).thenReturn(new Conversation("Test", null));

        chat.send(1, "first");

        assertThat(chat.isBusy(1)).isTrue();
        assertThatThrownBy(() -> chat.send(1, "second")).isInstanceOf(ConversationBusyException.class);
    }

    @Test
    void theConversationIsFreeAgainWhenTheTurnEndsEvenIfItFailed() {
        when(conversations.get(1)).thenReturn(new Conversation("Test", null));
        when(conversations.recentHistory(1)).thenThrow(new IllegalStateException("database down"));
        chat.send(1, "first");

        assertThatThrownBy(() -> executor.held.getFirst().run()).hasMessage("database down");

        assertThat(chat.isBusy(1)).isFalse();
    }
}
```

- **`HeldExecutor`** makes "in progress" a state the test controls: after `send`, the turn has been handed over but hasn't run. In the second test, `held.getFirst().run()` runs it, on the test's thread.
- **The second test makes the turn fail** by having `recentHistory` throw, and proves that the `finally` in `send` freed the conversation anyway. Without that `finally`, one failed turn would lock a conversation until the app restarted.
- **`event -> {}`** is a do-nothing `ApplicationEventPublisher` again. A mocked `SystemPrompt` returns `null` from `build`, which doesn't matter here, because neither test gets as far as the model.

</details>

---

## Checkpoint

```bash
./mvnw test
```

```
[INFO] Tests run: 93, Failures: 0, Errors: 0, Skipped: 0
```

(91 from the steps: guide 04's 75, plus 4 in `ConversationServiceTest`, 10 in `AgentFlowTest`, 1 in `SseHubTest` and 1 in `DailyRunTest`. Plus 2 from Exercise 2. Exercise 1 adds none.) The evals in `AgentEvalTest` are still excluded, as in guide 02.

New files since guide 04:

```
src/main/java/com/example/jobagent/
├── agent/
│   ├── AgentConfig.java
│   ├── ChatService.java
│   └── ConversationBusyException.java
├── approval/
│   ├── AlreadyDecidedException.java
│   ├── PendingAction.java
│   ├── PendingActionNotFoundException.java
│   ├── PendingActionRepository.java
│   ├── PendingActionService.java
│   ├── PendingStatus.java
│   └── QueueApprovalGate.java
├── conversation/
│   ├── Conversation.java
│   ├── ConversationNotFoundException.java
│   ├── ConversationRepository.java
│   ├── ConversationService.java
│   ├── StoredMessage.java
│   └── StoredMessageRepository.java
├── event/
│   └── AgentEvent.java
├── schedule/
│   └── DailyRun.java
├── tool/
│   ├── InvalidArgumentsException.java
│   └── StaleActionException.java
└── web/
    ├── ApiExceptionHandler.java
    ├── ConversationController.java
    ├── PendingActionController.java
    ├── SseHub.java
    └── TrackedJobController.java
src/main/resources/
├── db/migration/V2__conversations_and_approvals.sql
└── static/
    ├── app.css
    ├── app.js
    └── index.html
src/test/java/com/example/jobagent/
├── agent/ChatServiceTest.java
├── conversation/ConversationServiceTest.java
├── schedule/DailyRunTest.java
├── testing/MutableClock.java
└── web/
    ├── AgentFlowTest.java
    └── SseHubTest.java
```

Deleted: `approval/NobodyHereApprovalGate.java`.

Modified: `AgentLoop.java` (conversation id, events), `SystemPrompt.java` (the "[Update from the app]" sentence), `ApprovalRequest.java` and `Decision.java` (conversation id, summary, `Deferred`), `ConsoleChat.java`, `ConsoleApprovalGate.java`, `Tool.java` (`describe`, `staleReason`, `compactForHistory`), `ToolExecutor.java` (`runApproved`, `reject`, `Deferred`), `SearchJobsTool.java` and `GetJobDetailsTool.java` (compact results), `ShortlistJobTool.java` and `DraftCoverLetterTool.java` (descriptions, staleness), `application.properties`. In the tests: `ScriptedChatModel.java` (`thenCallsLazily`, `reset`), `AgentLoopTest.java`, `ToolExecutorTest.java`, `ToolPoliciesTest.java`, `ConsoleApprovalGateTest.java`, `SearchJobsToolTest.java`, `SearchJobsToolAdzunaTest.java` (if you kept it), `AgentEvalTest.java`.

---

## Common errors

**`org.springframework.transaction.UnexpectedRollbackException: Transaction silently rolled back because it has been marked as rollback-only`**
You've made `PendingActionService.approve` (or `reject`) `@Transactional`. A tool's own `@Transactional` method joined that transaction, threw, and marked it for rollback; catching the exception didn't remove the mark, so the commit failed. Remove the annotation, as explained in the sidebar in step 11.

**`Parameter 3 of constructor in com.example.jobagent.tool.ToolExecutor required a single bean, but 2 were found`**, listing `nobodyHereApprovalGate` and `queueApprovalGate`
You didn't delete `NobodyHereApprovalGate`. Both gates are created when console mode is off. Delete the old one (step 10).

**The "Thinking…" dots never go away**
The `.working` rule sets `display: flex`, and an author's CSS `display` beats the browser's built-in rule for the `hidden` attribute, so `hidden` has no visible effect. The page's CSS has `[hidden] { display: none !important; }` near the top for exactly this. If you've restyled the page, keep that rule.

**You changed `app.js` or `app.css`, and the browser still runs the old version**
Heuristic caching: without the two `spring.web.resources.cache.*` properties from step 16, files from the jar carry a `Last-Modified` date in 1980 that never changes, and the browser may reuse its copy without asking. Add the properties. If your browser already has a stale copy, a hard refresh (Ctrl+Shift+R, or Cmd+Shift+R on a Mac) fetches a new one.

**`SseHubTest` hangs, then fails without ever checking the stream**
It uses `exchange()` instead of `asyncExchange()`. `exchange()` waits for an asynchronous request to complete, and an event stream never does.

**The Shortlist list stays empty, and the browser's console shows a `404` for `/api/tracked-jobs`**
You haven't done Exercise 1 yet.

**`409 Conflict`: "The agent is still working on conversation 3. Wait for it to finish."**
A message was sent while a turn was still running. The page disables Send while it's working, so you'll mainly see this from curl or a second tab. Wait for the reply. If a conversation seems stuck as busy, look in the log for an error from `ChatService`.

**`409 Conflict`: "Pending action 5 has already been decided: APPROVED"**
Working as intended: something (another tab, a curl command) decided it first. Reload the page.

**`400 Invalid tool arguments` when approving an edited proposal**
Your edit isn't valid JSON, or breaks the tool's rules (`matchScore` must be 0 to 100, `whyThisJob` can't be blank). The `detail` says which. The proposal is still pending: fix the text and approve again.

**A proposal comes back `EXPIRED` when you approve it**
Not an error. The advert hasn't appeared in a search for over 14 days, or the job was already shortlisted or rejected. The reason is in the "[Update from the app]" note.

**"The agent failed: …" in red in the chat**
The turn threw an exception; the message says why, and the full stack trace is in the app's log (logged by `ChatService`). The usual cause is the model: Ollama isn't running (connection refused), or it took longer than the 120-second timeout from guide 01.

**A `400` from the model's API about a tool message that doesn't follow a tool call** (the exact wording depends on the server)
The history sent to the model starts with a tool result whose tool call has been cut off. Check that `recentHistory` drops messages from the front until it reaches a user message (step 4).

**`Cron expression must consist of 6 fields (found 5 in "0 7 * * *")`**
You used a five-field Unix cron. Spring's has a seconds field first: `0 0 7 * * *`.

**The daily run never runs**
`jobagent.daily-run.enabled` is still `false` (the default), so the bean, and the scheduler with it, don't exist. Or the app wasn't running at the time: a missed run isn't made up later.

---

## Recap

- **Synchronous approval** blocks the agent while a person decides. **Asynchronous approval** stores a **pending action**, tells the model it's waiting, and lets the run finish. A web app and a scheduled run both need the asynchronous kind.
- **Approving is what runs the tool.** The stored (or edited) arguments are validated again, then executed.
- Time passes between proposal and approval, so check again before running: **stale → `EXPIRED`**, **already decided → `409`**, **tool threw → `FAILED`**, **invalid edit → `400`** and still pending.
- The original tool call was answered long ago with "waiting", so the decision reaches the model as a **"[Update from the app]" system note** in the stored conversation.
- Conversations are **stored**, and each turn sends a **sliding window** that must **start at a user message**. Big tool results are stored in a **compact form**: the model sees the full result in the turn it's produced; the history keeps the short version.
- **Application events** decouple the loop from whoever's interested. A **sealed** `AgentEvent` lists every kind in one place.
- **Server-Sent Events** suit one-way, server-to-browser progress: plain HTTP, automatic reconnection, and `SseEmitter` on the server.
- Each turn runs on a **virtual thread**, because it mostly waits. **One turn at a time per conversation**, or the history interleaves.
- **`@Scheduled`** with a six-field cron runs the agent every weekday morning. It's **off by default**.
- Catching an exception doesn't save a transaction that's already **rollback-only**.
- Testing: **`@TestBean`** replaces beans, a **`MutableClock`** makes time pass, an executor of **`Runnable::run`** makes background work synchronous, **`thenCallsLazily`** reads ids at run time, and **`asyncExchange()`** tests a stream that never ends.

### Interview angle

<details>
<summary>"How would you add human approval to an agent that runs in the background?"</summary>

Don't block. When the agent calls a tool that needs approval, store a pending action (the tool, its arguments, and a description a person can judge) and return a tool result saying it's waiting. The run finishes. When the person approves, re-validate the arguments (they may have been edited), check the action still makes sense (the data may have changed in the meantime), and only then execute it. Record the decision and the outcome, refuse a second decision on the same action, and feed the outcome back to the agent, for example as a message in its conversation history, so it can learn from rejections.

</details>

<details>
<summary>"What can go wrong between an agent proposing an action and a person approving it?"</summary>

The world changes. The thing it refers to may have gone (a closed advert, a merged branch, a resolved incident), or been dealt with another way. The person may decide twice, from two tabs or with a double click. Their edits may be invalid. The action may fail when it finally runs. So approval has to re-check preconditions, make the decision a one-time state change, validate edits like any other input, and record failures rather than losing them. And whatever happens, the agent should be told.

</details>

<details>
<summary>"How do you stop a long conversation overflowing the model's context window?"</summary>

Send a window of recent messages rather than everything, with the system prompt rebuilt in front each time. Make sure the window starts at a sensible boundary: a tool result without the call that produced it is rejected by the API. Store large tool results in a compact form, because the model only needs the detail in the turn it asked for it. For more, summarise older turns, count tokens rather than messages, and keep durable facts (decisions, preferences) as data the agent can look up instead of relying on the conversation to remember them.

</details>

<details>
<summary>"Server-Sent Events or WebSockets?"</summary>

SSE when the data flows one way, server to browser: progress updates, notifications, feeds. It's plain HTTP, works with ordinary infrastructure, and the browser's `EventSource` reconnects automatically. WebSockets when you need low-latency messages in both directions, such as collaborative editing or games, and you're prepared to handle the separate protocol, reconnection and scaling. If the client mostly sends ordinary requests and only needs to listen for updates, SSE is the simpler choice. Polling works too, but it either delays updates or wastes requests.

</details>

<details>
<summary>"Why use virtual threads for agent runs?"</summary>

An agent run is mostly waiting: for the model, for external APIs, for the database. A platform thread blocked on I/O still ties up an operating-system thread, so you'd have to size a pool and queue work. A virtual thread releases its carrier thread while it's blocked, so you can give every run its own thread and write plain blocking code. They don't make CPU-heavy work faster; they make lots of waiting cheap.

</details>

### Further reading

- [Spring Framework reference: asynchronous requests and `SseEmitter`](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html)
- [MDN: Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [Spring Framework reference: standard and custom events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events)
- [Spring Framework reference: `@TestBean`](https://docs.spring.io/spring-framework/reference/testing/annotations/integration-spring/annotation-testbean.html)
- [Spring Framework reference: task scheduling and cron expressions](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring Framework reference: transaction propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)

**Simplifications to notice:** one user, so one global event stream and an in-memory busy set; no row lock when deciding a pending action; a window counted in messages rather than tokens; and no authentication. A shared, hosted version would need all four fixed.

**Next:** [06: Refactoring to Spring AI](06-refactoring-to-spring-ai.md). You've written the HTTP client, the JSON schemas and the wire format by hand. Time to hand that plumbing to Spring AI, and to make sure its automatic tool execution doesn't walk straight past your approval queue.

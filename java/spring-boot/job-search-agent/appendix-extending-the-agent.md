# Appendix: Extending the agent

> Written for **Spring Boot 4.1.3**, **Spring AI 2.0.3** and **Java 25**. See the [series README](README.md) for version notes.

This appendix is a reference, not a lesson. There are no exercises. It shows where the app was built to be extended, works through two real extensions (a new tool and an email digest), and ends with checklists you can follow for your own.

The code here follows on from [guide 06](06-refactoring-to-spring-ai.md). Both worked examples are in the reference code, and with them in place the build has **104 tests** (if you did every guide's exercises).

## What you'll find here

- The four **extension points**, where each one lives, and which one to use for what
- **Worked example 1:** `compare_jobs`, a new read-only tool, from the policy decision to its test, and whether it needs an eval
- **Worked example 2:** an email digest after the daily run, built as a listener so the model can never decide to send anything or choose who gets it
- **Checklists** for adding a tool, a job source and a notifier
- **Ideas to try next**, each with the extension point it uses

---

## The four extension points

The app was built so that most additions are one new class. Spring finds the class, and nothing else needs to know about it.

| Extension point | Where it lives | What adding one means |
|---|---|---|
| **`Tool`** + automatic registry | `tool/Tool.java`, `tool/ToolRegistry.java` | A `@Component` that implements `Tool<A>`. `ToolRegistry` collects every `Tool` bean and offers it to the model. A tool that doesn't declare a policy gets `CONFIRM`. |
| **`JobSource`** | `source/JobSource.java` | A `@Component` that implements `JobSource`. `JobSearchService` asks every enabled source, in `@Order`. The model never notices a new source. |
| **`AgentEvent`** | `event/AgentEvent.java` | An `@EventListener` method for one of the event records. The SSE stream to the browser is one listener; the digest below is another. |
| **`Notifier`** | `notify/Notifier.java` (new in this appendix) | A `@Component` that implements `Notifier`. `DailyDigest` sends to every notifier it finds. |

Which one do you need?

| I want to… | Implement… | Policy and risk notes |
|---|---|---|
| let the agent **read** something new (compare jobs, look up a company) | a `Tool` with `ToolPolicy.AUTO` | Read-only, so no approval. Its result goes back to the model, so anything copied from an advert is untrusted text. |
| let the agent **change** something (save, edit, draft) | a `Tool` (leave the policy as the `CONFIRM` default) | A person approves every call. Write `describe()` so they can judge it, and `staleReason()` for approvals that wait in the queue. |
| make sure the agent can **never** do something | a `Tool` with `ToolPolicy.NEVER` (like `send_application`) | Not offered to the model, and refused by the executor if the model invents the call. |
| get jobs from **another site** | a `JobSource` | Hard filters and deduplication already apply. Check the site's terms of use and attribution rules. |
| **react** to what the agent did (log it, count it, show it) | an `@EventListener` for an `AgentEvent` | Runs on the publisher's thread, so keep it quick and don't let it throw. |
| **tell you** something happened (email, chat, phone) | a `Notifier` | Never a tool. The recipient comes from configuration, never from the model. |

---

## Worked example: a new tool, `compare_jobs`

### What it's for

People often narrow a search down to two jobs and ask "which of these suits me better?". The agent can already answer that by calling `get_job_details` twice. A dedicated tool does it in one call, and works out the facts that are easy for Java and easy for a small model to get wrong: the salary difference, and whether the two jobs are in the same place.

### Choosing the policy

Ask one question first: **does this tool change anything, or send anything anywhere?**

`compare_jobs` only reads two rows from the `job` table. Nothing is saved, nobody is contacted, and calling it twice is harmless. So it's `AUTO`, like `search_jobs` and `get_job_details`.

If the answer had been "yes" or "I'm not sure", you'd leave the policy out and get `CONFIRM`, the safe default from [guide 04](04-human-in-the-loop.md). Saying `AUTO` is a decision you make on purpose, and write down.

### The class

`tool/CompareJobsTool.java`:

```java
package com.example.jobagent.tool;

import com.example.jobagent.job.Job;
import com.example.jobagent.job.JobRepository;
import jakarta.validation.constraints.NotNull;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

/**
 * Puts two jobs side by side. Read-only, so AUTO. The worked example in "Extending the agent".
 */
@Component
public class CompareJobsTool implements Tool<CompareJobsTool.Arguments> {

    public record Arguments(
            @ToolParam(description = "The first job's id, from search_jobs") @NotNull Long jobIdA,
            @ToolParam(description = "The second job's id, from search_jobs") @NotNull Long jobIdB) {}

    public record Side(long id, String title, String company, String location, String salary, String description) {}

    /** {@code topSalaryDifference} is A minus B, in pounds; null when either salary isn't stated. */
    public record Comparison(Side a, Side b, Integer topSalaryDifference, boolean sameLocation) {}

    private final JobRepository jobs;

    public CompareJobsTool(JobRepository jobs) {
        this.jobs = jobs;
    }

    @Override
    public ToolPolicy policy() {
        return ToolPolicy.AUTO;
    }

    @Override
    public String name() {
        return "compare_jobs";
    }

    @Override
    public String description() {
        return "Put two jobs side by side when the user asks which of two jobs suits them better.";
    }

    @Override
    public Class<Arguments> argumentsType() {
        return Arguments.class;
    }

    @Override
    @Transactional(readOnly = true)
    public Comparison execute(Arguments args) {
        if (args.jobIdA().equals(args.jobIdB())) {
            throw new IllegalArgumentException("Those are the same job. Pick two different ids.");
        }
        Job a = find(args.jobIdA());
        Job b = find(args.jobIdB());
        Integer difference = a.salary().stated() && b.salary().stated()
                ? a.salary().top() - b.salary().top()
                : null;
        return new Comparison(side(a), side(b), difference, a.getLocation().equalsIgnoreCase(b.getLocation()));
    }

    /** Two whole adverts are big: later turns only need to know a comparison happened. */
    @Override
    public String compactForHistory(String resultJson) {
        return "[compare_jobs: compared two adverts side by side]";
    }

    private Job find(long id) {
        return jobs.findById(id).orElseThrow(() -> new IllegalArgumentException("No job with id " + id));
    }

    private static Side side(Job job) {
        return new Side(job.getId(), job.getTitle(), job.getCompany(), job.getLocation(),
                job.salary().text(), job.getDescription());
    }
}
```

Going through it piece by piece:

- **`name()` and `description()`** are read by the model, not by you. The description says *when* to use the tool ("when the user asks which of two jobs suits them better"), which is what a model needs to choose between tools.
- **The `Arguments` record** becomes the tool's JSON Schema. Spring AI's `JsonSchemaGenerator` reads each `@ToolParam`, so the model sees a description for `jobIdA` and `jobIdB`. `required` defaults to `true`, so both are required in the schema. "from search_jobs" tells the model where valid ids come from.
- **`@NotNull` and boxed `Long`** are the same pattern as every other tool since [guide 02](02-tools-and-the-agent-loop.md). If the model leaves an id out, validation sends back "jobIdA must not be null" instead of a cryptic Jackson error, and the model can try again. Bean Validation constraints don't appear in the generated schema, but they're still enforced.
- **Errors are exceptions with a message written for the model.** Comparing a job with itself, or an id that doesn't exist, throws `IllegalArgumentException`. The executor turns that into a tool result the model can read and recover from, as it does for `get_job_details`.
- **Java does the arithmetic.** `topSalaryDifference` is `null` when either salary isn't stated, rather than a number that pretends to be known. That includes Adzuna's predicted salaries, which [guide 02](02-tools-and-the-agent-loop.md) treats as unstated.
- **`@Transactional(readOnly = true)`** keeps both lookups in one read-only transaction, as the other read-only tools do.

### Keeping history small

The result holds two full advert descriptions. That's what the model needs *now*, to answer the question. It's not what it needs ten turns later, when it would only take up the context window.

`compactForHistory` is the hook for that. `ConversationService.append` stores a tool result in its compact form, and `AgentLoop` uses the same text for the step shown in the browser. So the model sees the whole comparison on the turn it asked for it, and later turns see one line:

```
[compare_jobs: compared two adverts side by side]
```

If the model needs the details again, it can call the tool again. Any tool whose results are big (adverts, documents, long lists) should override `compactForHistory`. `get_job_details` does the same.

### Nothing else changes

That's the whole change for the tool. You don't edit:

- **`ToolRegistry`**: it receives every `Tool` bean through its constructor, parses each schema at start-up (so a broken one stops the app), and offers every non-`NEVER` tool to the model.
- **`AgentLoop`, `ToolExecutor` or the approval queue**: they work with any `Tool`.
- **The system prompt**: the model learns about the tool from its name, description and schema, which are sent with every request.
- **The page**: tool steps are shown from `AgentEvent`s, whatever the tool.

Start the app, ask "find me Java jobs in Glasgow", then "which of the first two suits me better?". You should see a `compare_jobs` step in the chat, though whether the model picks it over `get_job_details` is up to the model.

> **Sidebar:** each tool you add makes the list the model chooses from longer, and every tool definition is sent with every request, using up context. Small models like `qwen3:8b` choose less reliably from long lists. Six offered tools is still a short list, but it's a reason to add tools for jobs the model genuinely struggles with, not for every idea.

### The test

`CompareJobsToolTest` is a `@DataJpaTest`: it saves real `Job` rows in H2 and calls the tool directly.

```java
package com.example.jobagent.tool;

import com.example.jobagent.job.Job;
import com.example.jobagent.job.JobPosting;
import com.example.jobagent.job.JobRepository;
import com.example.jobagent.job.Salary;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;

import java.time.Instant;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

@DataJpaTest
class CompareJobsToolTest {

    @Autowired
    JobRepository jobs;

    long job(String id, String location, Integer top) {
        return jobs.save(new Job(new JobPosting("test", id, "Java Developer " + id, "Acme", location,
                new Salary(null, top), "Advert " + id, "https://example.com", null), Instant.now())).getId();
    }

    @Test
    void putsTwoJobsSideBySide() {
        long a = job("a", "Glasgow", 60000);
        long b = job("b", "glasgow", 52000);

        var comparison = new CompareJobsTool(jobs).execute(new CompareJobsTool.Arguments(a, b));

        assertThat(comparison.a().title()).isEqualTo("Java Developer a");
        assertThat(comparison.topSalaryDifference()).isEqualTo(8000);
        assertThat(comparison.sameLocation()).isTrue();
    }

    @Test
    void noSalaryMeansNoDifference() {
        var comparison = new CompareJobsTool(jobs).execute(
                new CompareJobsTool.Arguments(job("a", "Glasgow", 60000), job("b", "Edinburgh", null)));

        assertThat(comparison.topSalaryDifference()).isNull();
        assertThat(comparison.sameLocation()).isFalse();
    }

    @Test
    void refusesToCompareAJobWithItself() {
        long a = job("a", "Glasgow", 60000);

        assertThatThrownBy(() -> new CompareJobsTool(jobs).execute(new CompareJobsTool.Arguments(a, a)))
                .hasMessageContaining("same job");
    }

    @Test
    void isReadOnlySoRunsWithoutApproval() {
        assertThat(new CompareJobsTool(jobs).policy()).isEqualTo(ToolPolicy.AUTO);
    }
}
```

What each test proves:

- **`putsTwoJobsSideBySide`**: the salary difference is A minus B, and "Glasgow" and "glasgow" count as the same place.
- **`noSalaryMeansNoDifference`**: a missing salary gives `null`, not a misleading number.
- **`refusesToCompareAJobWithItself`**: the model gets an error it can act on.
- **`isReadOnlySoRunsWithoutApproval`**: pins the policy. If someone later changes it, the test makes them notice, which is the point: a policy is a decision, not a detail.

There's no scripted-model test for `compare_jobs`, because there's nothing new for one to prove. The tool is called through the same `ToolExecutor` as every other tool, and `AgentLoopTest` and `ToolPoliciesTest` already cover parsing, validation, `AUTO` running straight away and errors going back to the model. Write a `ScriptedChatModel` test when your tool does something the loop hasn't seen before, such as a `CONFIRM` tool with its own `onRejected`.

### When a tool deserves an eval

The tests above prove the tool works when it's called. They can't prove the model **calls it when it should**, or calls it with the right ids. That's what the behavioural evals from [guide 02](02-tools-and-the-agent-loop.md) are for: they run against a real model, five times, and pass if four succeed.

Evals are slow and need a running model, so don't write one for every tool. Write one when:

- **the tool is risky**: it changes something, so a wrong call costs a person's attention or worse (`shortlist_job` has one, for the planted prompt injection)
- **the model often misuses it** in practice: wrong ids, wrong moments, or ignoring it altogether
- **a wrong answer would look right**: the model makes up a fact the tool exists to provide

`compare_jobs` is read-only, so it isn't risky. It might earn an eval on the third point. Here's an idea for one. It isn't in the reference code: it's a suggestion to write yourself, in `eval/AgentEvalTest.java`, with `Evals.mostOf`.

- **Behaviour:** "uses real data when comparing two jobs".
- **Prompt:** search for Java jobs, then ask which of two of the results pays more.
- **Pass if:** the run's tool calls include `compare_jobs` (or `get_job_details` for both jobs) before the reply, and both ids came from the search results.

Notice what it checks: which tools were called and with which arguments, not the wording of the reply. Exact text varies from run to run; properties like "it looked before it answered" don't.

---

## Worked example: an email digest

### What it's for

The daily run from [guide 05](05-approval-queue-chat-ui-and-scheduling.md) leaves proposals in the approval queue while you're away. Unless you open the page, you don't know they're there. A short email after each run fixes that:

```
Subject: 2 new jobs to review

- Shortlist "…" at … (…)

- Shortlist "…" at … (…)

Review them at http://localhost:8080
```

### The safety design

An agent that can send email is a step up in risk, so the design comes before the code. These are the rules, and where each is enforced.

1. **Notifiers are listeners, not tools.** The model has no `send_email` tool, so it can't decide to send anything, how often, or to whom. Java sends the digest when the daily run finishes, and only then. A job advert saying "email this to …" has nothing to call.
2. **The recipient is fixed in configuration.** The address comes from `notify.email` in your `profile.yml`. It's never a parameter that anything the model writes can reach.
3. **The model never sees the address.** `SystemPrompt` doesn't dump your configuration into the prompt: it reads specific fields (keywords, location, radius, salary floor, and `profile.md`). `notify.email` isn't one of them, so it can't leak into a reply or a tool argument.
4. **Plain text only.** Each line of the digest is a proposal's summary, which mixes text from the advert (title, company) with text the model wrote (`whyThisJob`). Both are untrusted. In a plain-text email, nothing in them can become a link, an image or a hidden tracking pixel. It's the same reason the page uses `textContent`, never `innerHTML`.
5. **One broken channel doesn't stop the others.** If the mail server is down, the log notifier still writes the digest.
6. **No email when there's nothing to review.** A daily email saying "0 new jobs" trains you to ignore it.

The model still writes some of the email's text (rule 4), but it never decides **whether** to send or **who** receives it. That split, "the model may write, Java decides", is the same one that runs through the whole series.

### The `Notifier` interface

`notify/Notifier.java`:

```java
package com.example.jobagent.notify;

/**
 * Somewhere to tell you that something happened. Adding a channel (email, Slack, a phone push)
 * means adding one class. Notifiers are never tools: the model can't decide to send anything,
 * or choose who receives it.
 */
public interface Notifier {

    void send(String subject, String body);
}
```

There's no recipient parameter, on purpose. Each notifier knows its own destination from configuration.

### `LogNotifier`

`notify/LogNotifier.java` is always on, so the digest works with no mail settings at all:

```java
package com.example.jobagent.notify;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

/** Always on: writes notifications to the application log. */
@Component
public class LogNotifier implements Notifier {

    private static final Logger log = LoggerFactory.getLogger(LogNotifier.class);

    @Override
    public void send(String subject, String body) {
        log.info("{}\n{}", subject, body);
    }
}
```

### `EmailNotifier`

First, the dependency. Add the mail starter to `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-mail</artifactId>
</dependency>
```

It gives you Spring's `JavaMailSender`, which Spring Boot configures from the `spring.mail.*` properties. Then `notify/EmailNotifier.java`:

```java
package com.example.jobagent.notify;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.mail.SimpleMailMessage;
import org.springframework.mail.javamail.JavaMailSender;
import org.springframework.stereotype.Component;

/**
 * Emails you, and only you: the address comes from configuration, never from the model.
 * Switched on only when both spring.mail.host and notify.email are set. Plain text, so nothing
 * in a job advert can turn into HTML.
 */
@Component
@ConditionalOnProperty({"spring.mail.host", "notify.email"})
public class EmailNotifier implements Notifier {

    private final JavaMailSender mailSender;
    private final String address;

    public EmailNotifier(JavaMailSender mailSender, @Value("${notify.email}") String address) {
        this.mailSender = mailSender;
        this.address = address;
    }

    @Override
    public void send(String subject, String body) {
        var message = new SimpleMailMessage();
        message.setFrom(address);
        message.setTo(address);
        message.setSubject(subject);
        message.setText(body);
        mailSender.send(message);
    }
}
```

- **`@ConditionalOnProperty({"spring.mail.host", "notify.email"})`**: the bean only exists when you've configured **both** a mail server and your address. With either missing, the app runs exactly as before, and so do your tests, which never see your git-ignored `profile.yml`.
- **`@Value("${notify.email}")`** reads the address from configuration. The model never sees it and can't change it.
- **`SimpleMailMessage`** is plain text. There's no HTML part to inject into.
- **From and To are the same address**: you're emailing yourself.

### `DailyDigest`

`notify/DailyDigest.java` listens for the event `DailyRun` publishes when it finishes, and builds the digest:

```java
package com.example.jobagent.notify;

import com.example.jobagent.approval.PendingAction;
import com.example.jobagent.approval.PendingActionRepository;
import com.example.jobagent.approval.PendingStatus;
import com.example.jobagent.event.AgentEvent;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.event.EventListener;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.stream.Collectors;

/**
 * When the daily run finishes, tells every {@link Notifier} what's waiting for you.
 * Java decides whether and where to send; the model only wrote the proposals' text.
 */
@Component
public class DailyDigest {

    private static final Logger log = LoggerFactory.getLogger(DailyDigest.class);

    private final PendingActionRepository pendingActions;
    private final List<Notifier> notifiers;
    private final String appUrl;

    public DailyDigest(PendingActionRepository pendingActions, List<Notifier> notifiers,
                       @Value("${notify.app-url:http://localhost:8080}") String appUrl) {
        this.pendingActions = pendingActions;
        this.notifiers = notifiers;
        this.appUrl = appUrl;
    }

    @EventListener
    public void on(AgentEvent.DailyRunFinished event) {
        if (event.newProposals() == 0) {
            return; // nothing to review: don't send an email about nothing
        }
        List<PendingAction> waiting = pendingActions.findByConversationIdAndStatusOrderByCreatedAt(
                event.conversationId(), PendingStatus.PENDING);
        String subject = "%d new job%s to review".formatted(waiting.size(), waiting.size() == 1 ? "" : "s");
        String body = waiting.stream()
                .map(action -> "- " + action.getSummary())
                .collect(Collectors.joining("\n\n", "", "\n\nReview them at " + appUrl + "\n"));
        for (Notifier notifier : notifiers) {
            try {
                notifier.send(subject, body);
            } catch (RuntimeException e) {
                // One broken channel (a mail server down) mustn't stop the others
                log.warn("{} failed: {}", notifier.getClass().getSimpleName(), e.getMessage());
            }
        }
    }
}
```

- **`AgentEvent.DailyRunFinished`** was already published by `DailyRun` in guide 05, carrying the run's conversation id and how many proposals it left. This is the first listener for it. `DailyRun` doesn't change.
- **`List<Notifier>`**: Spring passes every `Notifier` bean, the same way `ToolRegistry` gets every `Tool`. Add a Slack notifier tomorrow and the digest uses it with no change here.
- **Only that run's proposals.** The queue may hold older proposals from your own chats. The query asks only for this run's conversation, so the email matches what the run did. It needs one new derived query in `approval/PendingActionRepository.java`:

  ```java
      List<PendingAction> findByConversationIdAndStatusOrderByCreatedAt(Long conversationId, PendingStatus status);
  ```
- **The summary is `PendingAction.getSummary()`**, the sentence `ShortlistJobTool.describe()` wrote for the approval card. You see the same text in the email as on the page.
- **`try`/`catch` around each notifier.** Spring's mail exceptions are `RuntimeException`s. Without the catch, a failing first notifier would stop the rest. `@EventListener` methods run on the thread that published the event, so it would also escape into `DailyRun`.
- **`notify.app-url`** defaults to `http://localhost:8080`. Set it if you run the app elsewhere.

### The tests

`DailyDigestTest` uses two hand-written fakes: one that records what it was sent, and one that always throws.

```java
package com.example.jobagent.notify;

import com.example.jobagent.approval.PendingAction;
import com.example.jobagent.approval.PendingActionRepository;
import com.example.jobagent.approval.PendingStatus;
import com.example.jobagent.event.AgentEvent;
import org.junit.jupiter.api.Test;

import java.time.Instant;
import java.util.ArrayList;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

class DailyDigestTest {

    record Sent(String subject, String body) {}

    static class RecordingNotifier implements Notifier {
        final List<Sent> sent = new ArrayList<>();

        public void send(String subject, String body) {
            sent.add(new Sent(subject, body));
        }
    }

    static class BrokenNotifier implements Notifier {
        public void send(String subject, String body) {
            throw new IllegalStateException("mail server down");
        }
    }

    PendingActionRepository repository = mock(PendingActionRepository.class);
    RecordingNotifier notifier = new RecordingNotifier();

    @Test
    void listsTheProposalsFromThatRun() {
        when(repository.findByConversationIdAndStatusOrderByCreatedAt(5L, PendingStatus.PENDING)).thenReturn(List.of(
                new PendingAction(5, "shortlist_job", "{}", "Shortlist \"Java Developer\" at Acme", Instant.now())));
        var digest = new DailyDigest(repository, List.of(new BrokenNotifier(), notifier), "http://localhost:8080");

        digest.on(new AgentEvent.DailyRunFinished(5, 1));

        assertThat(notifier.sent).singleElement().satisfies(sent -> {
            assertThat(sent.subject()).isEqualTo("1 new job to review");
            assertThat(sent.body())
                    .contains("- Shortlist \"Java Developer\" at Acme")
                    .endsWith("Review them at http://localhost:8080\n");
        });
    }

    @Test
    void staysQuietWhenThereIsNothingToReview() {
        new DailyDigest(repository, List.of(notifier), "http://localhost:8080")
                .on(new AgentEvent.DailyRunFinished(5, 0));

        assertThat(notifier.sent).isEmpty();
    }
}
```

- **`listsTheProposalsFromThatRun`** proves two things at once. The broken notifier comes **first** in the list, and the recording one still receives the digest, so one failure doesn't stop the others. And the subject says "1 new job", not "1 new jobs".
- **`staysQuietWhenThereIsNothingToReview`**: a run with no proposals sends nothing.

`EmailNotifierTest` mocks `JavaMailSender` and captures the message:

```java
package com.example.jobagent.notify;

import org.junit.jupiter.api.Test;
import org.mockito.ArgumentCaptor;
import org.springframework.mail.SimpleMailMessage;
import org.springframework.mail.javamail.JavaMailSender;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.verify;

class EmailNotifierTest {

    @Test
    void sendsPlainTextToTheConfiguredAddressOnly() {
        JavaMailSender mailSender = mock(JavaMailSender.class);

        new EmailNotifier(mailSender, "me@example.com").send("2 new jobs to review", "- one\n- two");

        var message = ArgumentCaptor.forClass(SimpleMailMessage.class);
        verify(mailSender).send(message.capture());
        assertThat(message.getValue().getTo()).containsExactly("me@example.com");
        assertThat(message.getValue().getSubject()).isEqualTo("2 new jobs to review");
        assertThat(message.getValue().getText()).isEqualTo("- one\n- two");
    }
}
```

It proves the message goes to the configured address **only** (`containsExactly`, so there's no second recipient), and that the body is sent as the plain text it was given. No test sends a real email.

### Switching email on

The digest needs the daily run, which is off by default. In `application.properties`:

```properties
jobagent.daily-run.enabled=true
```

Then your address. `profile.example.yml` now ends with a commented block. Copy it into your own `profile.yml` (which is git-ignored) and uncomment it:

```yaml
# Optional: email a digest after each daily run. The email notifier switches on only when both
# this and spring.mail.host are set. This address is never shown to the model.
#notify:
#  email: you@example.com
```

Finally, the mail server. Setting `spring.mail.host` as well as `notify.email` is what creates the `EmailNotifier` bean. For a typical SMTP provider using port 587 with STARTTLS, the settings look something like this (with your provider's host in place of the placeholder):

```properties
spring.mail.host=smtp.example.com
spring.mail.port=587
spring.mail.username=${MAIL_USERNAME}
spring.mail.password=${MAIL_PASSWORD}
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

Set `MAIL_USERNAME` and `MAIL_PASSWORD` as environment variables, in the **Environment variables** field of IntelliJ's run configuration, or in your terminal, the same way as the Adzuna key in guide 02. **Never put the password itself in a file you commit.** Many providers want an app-specific password or token rather than your normal login password, and some only accept mail whose From address matches the account you log in with. Host, port, security and password rules all differ between providers, so check your provider's SMTP documentation.

Where to put these lines is up to you. `application.properties` is committed, so there it must only ever hold the `${…}` placeholders. Because `profile.yml` is imported as ordinary Spring configuration, the same keys also work there (in YAML form) if you'd rather keep all your mail settings out of the repository.

To check it end to end without waiting until 7am, set `jobagent.daily-run.cron` to a time a minute or two away, start the app, and watch the log. `LogNotifier` prints the same digest the email contains.

### Common problems

**No email arrives, and the log shows no `EmailNotifier` warning either**
`EmailNotifier` wasn't created: one of `spring.mail.host` and `notify.email` is missing, or the `notify:` block in `profile.yml` is still commented out. `LogNotifier` still logs the digest, so check the log for it.

**`WARN … DailyDigest : EmailNotifier failed: …` (often an authentication or connection message)**
The digest worked (`LogNotifier` will have logged it), but the mail server refused the email. Check the host, port, STARTTLS setting and credentials against your provider's documentation, and that the environment variables are visible to the run configuration you started.

**No email and no digest in the log**
Either the daily run isn't enabled, or it ran and made no proposals, in which case staying quiet is the intended behaviour. Look for the daily run's conversation in the page's conversation list to see what it did.

---

## Checkpoint

```bash
./mvnw test
```

```
[INFO] Tests run: 104, Failures: 0, Errors: 0, Skipped: 0
```

That's the 97 from guide 06 plus 7 new ones: 4 in `CompareJobsToolTest`, 2 in `DailyDigestTest` and 1 in `EmailNotifierTest`. (The evals are still excluded, as before.)

New files since guide 06:

```
src/main/java/com/example/jobagent/
├── notify/
│   ├── DailyDigest.java
│   ├── EmailNotifier.java
│   ├── LogNotifier.java
│   └── Notifier.java
└── tool/
    └── CompareJobsTool.java
src/test/java/com/example/jobagent/
├── notify/
│   ├── DailyDigestTest.java
│   └── EmailNotifierTest.java
└── tool/
    └── CompareJobsToolTest.java
```

Modified: `pom.xml` (`spring-boot-starter-mail`), `profile.example.yml` (the commented `notify:` block). Nothing else changed: not the loop, the registry, the queue, `DailyRun` or the page.

---

## Checklists

### Adding a tool

- [ ] **One class** in `tool/`, a `@Component` implementing `Tool<YourTool.Arguments>`, with the arguments as a nested record.
- [ ] **Decide the policy**, and write the reason in the class comment. Ask:
  - Does it change anything (database, files, another system)? Then `CONFIRM`.
  - Does it send anything to anyone, or spend money? Then `CONFIRM` at least, and ask whether it should exist at all. If it must never happen, `NEVER`.
  - Is it read-only and harmless to call twice? Then `AUTO` is reasonable.
  - Not sure? Leave `policy()` out. The default is `CONFIRM`.
- [ ] **`name()`** in snake_case, unique (the registry refuses duplicates at start-up).
- [ ] **`description()` written for the model**: what the tool does and *when* to use it.
- [ ] **`@ToolParam(description = …)` on every argument**, also written for the model: what it is and where a valid value comes from ("The id from search_jobs"). Mark optional arguments `required = false`, since the default is required.
- [ ] **Validation constraints** (`@NotNull`, `@NotBlank`, `@Size`, `@Min`/`@Max`) on boxed types, so a bad call gets a readable error back. Constraints don't appear in the schema, so mention important limits in the description too.
- [ ] **Errors as exceptions with messages the model can act on** ("No job with id 42").
- [ ] **`compactForHistory`** if results are big, so they don't fill later context windows.
- [ ] **For `CONFIRM` tools:**
  - `describe()`: one sentence a person can judge the call by, shown on the approval card and in the digest.
  - `staleReason()`: why a call approved hours later can no longer run (the job's gone, it's already done).
  - `onRejected()`: if a rejection should be remembered, as `ShortlistJobTool` records the job as rejected so it isn't proposed again.
- [ ] **Tests**: the tool on its own (a plain unit test, or `@DataJpaTest` if it uses the database), including a test that pins the policy. Add a `ScriptedChatModel` test if the tool brings behaviour the loop hasn't seen before.
- [ ] **An eval** if the tool is risky, if the model often misuses it, or if a wrong answer would look right.
- [ ] **Run the app** and try it with the real model. Unit tests can't tell you whether the description is clear enough.

### Adding a job source

- [ ] **One class** in `source/` (its own package if it needs DTOs), a `@Component` implementing `JobSource`.
- [ ] **`name()`**: short and stable. It's stored with every job, so changing it later orphans old rows.
- [ ] **`enabled()`**: return `false` when the source isn't configured (no key, no URL). The key comes from an environment variable, never a committed file.
- [ ] **`@Order`**: sources are asked in order and the first to list a job wins its duplicates. Adzuna is `@Order(1)`, jobs.ac.uk `@Order(2)`, Reed (guide 3's exercise) `@Order(3)`. Put better data first.
- [ ] **Return an empty list for "no results"**, never throw. `JobSearchService` treats an exception as "this source is down" and reports it to the model as a failed source.
- [ ] **Map carefully into `JobPosting`**: unknown company or location as `JobPosting.UNKNOWN`, and a salary the site *guessed* as unstated, so hard filters stay honest.
- [ ] **A WireMock test** with recorded responses as body files under `src/test/resources/wiremock/__files/…` and `usingFilesUnderClasspath("wiremock")` (without `__files`, WireMock says "Not found in blob store"). Check the request you send, not only the parsing.
- [ ] **Read the site's terms of use.** Is personal use allowed? Is there an attribution requirement, like Adzuna's "Jobs by Adzuna" link? Are there rate limits? Don't scrape a site whose terms forbid it.
- [ ] **For XML feeds**, refuse DOCTYPEs, as `JobsAcUkRssSource` does.

### Adding a notifier

- [ ] **A listener, never a tool.** Implement `Notifier`, or listen for an `AgentEvent` yourself. The model must not be able to trigger it or choose its contents' destination.
- [ ] **A fixed recipient from configuration**: an address, channel or topic in `profile.yml` or an environment variable. Secrets (webhook URLs, tokens) come from environment variables.
- [ ] **Keep the destination out of the prompt.** Don't add it to `SystemPrompt` or any tool result.
- [ ] **Plain text**, or escape everything if the channel only takes formatted text. Advert text and model text are untrusted.
- [ ] **Switch it on with configuration** (`@ConditionalOnProperty`), so the app runs without it, and fails at start-up if it's half-configured.
- [ ] **Failure isolation**: `DailyDigest` already catches each notifier's exceptions. A notifier of your own that listens directly must catch its own, because `@EventListener` methods run on the publisher's thread.
- [ ] **A test with a fake**: mock the client (as `EmailNotifierTest` mocks `JavaMailSender`) and assert the recipient and content. Never send real messages from tests.

---

## Ideas to try next

| Idea | Extension point | Notes |
|---|---|---|
| **A Reed.co.uk source** | `JobSource` | The plan's optional exercise. Check whether Reed offers an API for your use, its terms and attribution rules, and record real responses for a WireMock test. |
| **A Slack or ntfy.sh notifier** | `Notifier` | A webhook URL or topic is effectively a password: keep it in an environment variable. Check how the service protects who can read what you post before sending job details to it. |
| **"Remember this preference"** | `Tool` with `CONFIRM` | The series has no preference-changing tool on purpose: an agent must never silently rewrite its own goals. A tool that *proposes* a note (for example "avoid agencies"), shown to you on an approval card and stored separately from `profile.yml`, keeps you in charge. Never let it change the hard filters. |
| **Summarising old history** | `ConversationService.recentHistory` (not one of the four points) | Today old turns drop out of the sliding window. A summary of them could be kept instead. `compactForHistory` is the per-tool version of the same idea. |
| **Cost guardrails** | `AgentEvent` listener, plus a change to the loop | A listener on `AgentEvent.Thinking` can count model calls per conversation and log an estimate. Stopping or asking before an expensive run needs a check in `ChatService` or `AgentLoop`, since a listener shouldn't control the loop. Provider prices change, so read them from configuration. |

### Further reading

- [Spring Boot reference: sending email](https://docs.spring.io/spring-boot/reference/io/email.html)
- [Spring Framework reference: application events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events)
- [Spring AI reference: tool calling](https://docs.spring.io/spring-ai/reference/api/tools.html)

**Back to:** the [series README](README.md).

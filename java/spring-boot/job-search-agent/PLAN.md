# Job Search Agent: Plan

A Java tutorial series on building an AI agent with human-in-the-loop checks. The agent searches job sources, matches results against your profile, explains "why this job", and asks before acting.

This is the plan agreed before writing. It is not part of the tutorial itself.

---

## Decisions

### Stack

| Thing | Choice |
|---|---|
| Spring Boot | 4.1.3 (4.1.2 when planned; 4.1.3 was the latest patch when built) |
| Java | 25 |
| Build | Maven, via `mvnw` |
| Database | H2 (file-based) + Flyway, `ddl-auto=validate` |
| IDE | IntelliJ first, terminal second |
| Format | Series of guides, each ending at a working checkpoint, with "Your turn" exercises |

Prerequisites are the same as the banking series. Spring basics are not taught.

### Approach

- The agent loop is **hand-rolled first**: `RestClient` against the OpenAI-compatible `/v1/chat/completions` endpoint, parsing tool calls yourself.
- Then it is **refactored to Spring AI**, keeping the human-in-the-loop gate. (As built: in Spring AI 2.0, `ChatModel.call()` never executes tools; only `ChatClient`'s `ToolCallingAdvisor` does. So guide 06 uses `ChatModel` behind the existing `ChatModelClient` interface, and shows `ChatClient` + `@Tool` as a sidebar.)
- The loop talks to a `ChatModelClient` interface from guide 1. This makes testing and the Spring AI swap clean.

### LLM and privacy

- **Ollama 8B by default** (`qwen3:8b` or `llama3.1:8b`, both support tools). **OpenAI is one config switch away** (base URL + model name).
- A sidebar compares the two on the same task.
- **The model never sees the raw CV.** It only sees a hand-written profile with no contact details.

### Profile and preferences

- `profile.yml`: **hard filters** (location, radius, salary floor, keywords), bound with `@ConfigurationProperties`. Java enforces these before the model sees any results.
- `profile.md`: **soft preferences** (skills, what you want, deal-breakers) as prose, injected into the system prompt. The model interprets these.
- Both are git-ignored. `profile.example.yml` and `profile.example.md` are committed.
- Preferences are edited by hand. The agent never changes them.

### Job sources

- `JobSource` interface. `search_jobs` fans out to every source in Java.
- **Adzuna API** (free key, UK coverage, salary data, location and radius search).
- **Local fixture file** of sample jobs, used from guide 1 so early guides need no keys and tests are deterministic.
- **jobs.ac.uk RSS** as a "Your turn" exercise in guide 3.
- **Reed.co.uk API** as an optional exercise.
- Not Indeed: no public API for new developers, and scraping it is against its terms.

### Tools

| Tool | Policy | Notes |
|---|---|---|
| `search_jobs(keywords, location?, radiusMiles?, salaryMin?)` | AUTO | Queries all sources, deduplicates, applies hard filters in Java |
| `get_job_details(jobId)` | AUTO | Full description |
| `list_tracked_jobs(status?)` | AUTO | Shortlisted, drafted, and rejected-by-you, so jobs aren't re-proposed |
| `shortlist_job(jobId, matchScore, whyThisJob)` | CONFIRM | Holds the "why this job" summary |
| `draft_cover_letter(jobId, text)` | CONFIRM | The user can edit the text before approving |
| `send_application(...)` | NEVER | Registered but never offered to the model. The executor refuses it if the model invents the call anyway (defence in depth) |

- The profile is **not a tool**. It goes in the system prompt because every turn needs it.
- No `reject_job` tool. Rejecting a shortlist proposal in the approval UI is itself the record.
- No `propose_preference_change` tool. It becomes a sidebar on never letting an agent silently rewrite its own goals.
- Five offered tools keeps the list manageable for an 8B model.

### Human in the loop

- Each tool declares a policy: `AUTO`, `CONFIRM` or `NEVER`.
- **A tool with no declared policy defaults to `CONFIRM`** (fails safe).
- The user can **approve, edit or reject**. Edited arguments are re-validated. Rejections are stored and fed back to the model.
- **The agent never sends or applies for anything.**
- **Stage 1 (guide 4):** synchronous console approval. The loop blocks and asks `[y/n/edit]`.
- **Stage 2 (guide 5):** persisted pending-action queue. A `CONFIRM` call writes a pending action (tool + arguments + reasoning) and the model is told "submitted for approval". **Approving is what executes the tool.** It handles stale approvals (e.g. the job has expired) and resumes the conversation to tell the model the outcome.

### UI

- **One page:** static `index.html` + one JS file + one CSS file, vanilla JS, no build step, no npm.
- Given as copy-paste with only a short "how it talks to the API" note.
- **The tutorial teaches the Java side:** a JSON REST API, `ProblemDetail` errors, and **Server-Sent Events** (`SseEmitter`) streaming the agent's steps as they happen ("Searching Adzuna… Found 23 jobs… Proposing 4 for shortlist").
- The page has a chat panel with streamed steps and **inline approval cards** (Approve / Edit / Reject), plus a "Pending approvals" panel for actions left by scheduled runs. Both read from the same pending-actions API.
- No Thymeleaf.

### Conversation memory

- Conversations are **persisted in H2** and resumable.
- **Sliding-window trim:** the system prompt plus the last N turns.
- **Tool results are stored compactly** (e.g. "searched, 23 results, ids […]"), not as full job descriptions.
- Summarising old turns is a "going further" sidebar.

### Testing

Spread through every guide, not a separate testing guide.

1. **Scripted fake model.** A fake `ChatModelClient` returns a scripted sequence of tool calls and answers. It deterministically tests that the loop terminates, `CONFIRM` creates pending actions instead of executing, `NEVER` is refused, edited arguments are re-validated, and the max-iterations guard works.
2. **WireMock for Adzuna.** Recorded JSON responses. Tests deduplication and filtering without a key or network.
3. **Behavioural evals against real Ollama.** 3–4 tests, tagged and excluded from the normal build. They check properties, not exact text, e.g. never shortlists below the salary floor, never calls a non-existent tool, calls `search_jobs` before `shortlist_job`. Each is run 5 times and passes if at least 4 succeed. The same evals are run against OpenAI for comparison.

### Extension points

These are built in deliberately so the app can be extended later.

- **`Tool` interface + automatic registry.** Tools are Spring beans. Adding a tool means writing one class; the loop, queue and UI don't change. After the Spring AI refactor, a tool is one `@Tool` method plus a policy annotation.
- **`JobSource` interface.** Adding a source means writing one class. The model never notices.
- **Agent events**, published as Spring `ApplicationEvent`s (step started, tool called, proposal created, run finished). The SSE stream is one listener.
- **`Notifier` interface.** Notifications are listeners, never tools, so the model can't choose to send or pick a recipient.

---

## Guide outline

| # | Guide | Covers | Checkpoint |
|---|---|---|---|
| 1 | **Talking to an LLM** | `RestClient` against Ollama's OpenAI-compatible endpoint, the `ChatModelClient` interface, the provider switch, loading `profile.yml` and `profile.md` | Console chat that knows your profile |
| 2 | **Tools and the agent loop** | `Tool` interface and registry, JSON schemas, the loop, max iterations, validating the bad arguments 8B models produce. `search_jobs` and `get_job_details` against the fixture | Ask "find me Java jobs in Glasgow" and watch it call tools |
| 3 | **Real job sources** | `JobSource`, Adzuna client, deduplication, hard filters in Java, H2/Flyway, `list_tracked_jobs`, WireMock tests. "Your turn": jobs.ac.uk RSS source | Real Adzuna results, filtered and stored |
| 4 | **Human in the loop** | Tool policies, `shortlist_job` and `draft_cover_letter`, console approve/edit/reject, re-validating edits, telling the model about rejections, `NEVER`. Prompt-injection sidebar | The agent stops and asks you |
| 5 | **The approval queue, chat UI and scheduling** | Pending actions, approval executes later, stale approvals, persisted conversations and sliding window, agent events, REST API, SSE, the copy-paste page, a scheduled daily run | The full app in the browser, with proposals waiting each morning |
| 6 | **Refactoring to Spring AI** | `ChatClient`, `@Tool`, turning off automatic tool execution to keep the approval gate, what was deleted vs what was kept, Ollama vs OpenAI evals | Same app, a fraction of the plumbing |

### Appendix: Extending the agent

A reference rather than a lesson.

- **Worked example: a new tool.** `compare_jobs(jobIdA, jobIdB)` as one class, with a policy chosen and explained, a scripted-fake-model test, and when a tool deserves an eval.
- **Worked example: an email digest.** A `Notifier` that listens for the scheduled run's "finished" event and emails the new proposals to the fixed address in `profile.yml`. The model may write the text but never decides whether to send or who gets it.
- **Checklists:** adding a tool, adding a job source, adding a notifier.

### Sidebars

- Ollama vs OpenAI on the same task (why validation and retries matter)
- Prompt injection: job descriptions are untrusted text, tool results are labelled as data, and the `CONFIRM` gate is the real defence
- Never let an agent silently rewrite its own goals (why there's no preference-change tool)
- Summarising conversation history
- Cost guardrails (e.g. "this run will use ~£0.30 of OpenAI tokens, proceed?")

---

## Assumptions

- Guides live in `java/spring-boot/job-search-agent/`. Code is built in `workspace/job-search-agent/`.
- Tables: `job`, `tracked_job`, `pending_action`, `conversation`, `message`.
- A job is identified by `(source, sourceId)`. Cross-source duplicates are matched on normalised title + company + location, and the first source seen wins.
- The scheduled daily run is off by default.
- Each message has a cap on model calls (max iterations).
- The Adzuna key comes from an environment variable and is never committed.

## Deferred / out of scope

- The agent changing preferences itself (sidebar only; preferences are edited by hand)
- Summarising conversation history (sidebar only)
- Cost guardrails (sidebar only)
- Auto-applying or sending to anyone, permanently
- An SPA framework or npm toolchain
- Indeed as a source

## Risks

- ~~**Spring AI and Boot 4.1**~~ Resolved: Spring AI 2.0.3 pairs with Boot 4.1.3, and `ChatModel` returns tool calls without running them.
- **Not yet run against a real model.** All tests use a fake model or WireMock, and the UI was checked against a fake OpenAI-compatible server. The first real Ollama/OpenAI run may surface prompt or model quirks.
- **jobs.ac.uk feeds:** the feeds page was down (cyber-security incident) when built, so the RSS source is tested against a made-up RSS 2.0 sample.
- **8B models call tools unreliably.** Argument validation and retries are core content, not polish.
- **Context window on Ollama:** job descriptions are long, so the trimming has to work in practice.
- **Adzuna API:** no public rate-limit numbers (shown in your account). The `distance` unit (km assumed) couldn't be confirmed from the docs; the guide tells readers to check.
- **Behavioural evals are flaky by nature.** They use a 4-of-5 pass rule and are excluded from the normal build.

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

- **`JobSource` interface from guide 2.** `search_jobs` asks every source in Java.
- **Adzuna API is the first source** (free key, UK coverage, salary data, location and radius search). It's built in guide 2 the way you'd build a real REST client, in this order:
  1. Try the API by hand with `curl`, and save real responses.
  2. Define the app's own `JobQuery`, `JobPosting` and `JobSource`, so Adzuna's JSON shape stays inside the adapter.
  3. Add `@ConfigurationProperties` filled from environment variables, so a missing key switches the source off. Add connect and read timeouts.
  4. Write WireMock tests from the saved responses, plus the edge cases: no results, a missing or predicted salary, 401, 429 and 500, and a timeout.
  5. Write the implementation.
  6. Run it live with the reader's key.
- **No fixture file and no fake source classes.** Nothing is built only to be removed later.
  - HTTP sources are tested with WireMock.
  - Code that uses a `JobSource` is tested with a Mockito mock created inside the test.
  - Readers without an Adzuna key can still finish every test. Only the live-run steps need the key.
- **jobs.ac.uk RSS is the second source, as a step in guide 3.** A second real source is what makes deduplication and `@Order` matter.
- **Reed.co.uk API is guide 3's "Your turn" source.** It practises the same order for a new source, WireMock first.
- Not Indeed: no public API for new developers, and scraping it is against its terms.

### Tools

| Tool | Policy | Notes |
|---|---|---|
| `search_jobs(keywords, location?, radiusMiles?, salaryMin?)` | AUTO | Queries all sources, deduplicates, applies hard filters in Java |
| `get_job_details(jobId)` | AUTO | Full description, read from the stored job. Adzuna has no get-by-id endpoint, so this tool arrives with the database in guide 3 |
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
2. **WireMock for every HTTP source.** The stub bodies are real responses saved while trying the API by hand, plus written error cases. No key or network needed.
3. **Mockito mocks of `JobSource`** for the tool and search-service tests. They're created inside each test, so there are no fake source classes.
4. **Behavioural evals against real Ollama**, with Adzuna served by WireMock so the jobs are known. 3–4 tests, tagged and excluded from the normal build. They check properties, not exact text, e.g. never shortlists below the salary floor, never calls a non-existent tool, calls `search_jobs` before `shortlist_job`. Each is run 5 times and passes if at least 4 succeed. The same evals are run against OpenAI for comparison.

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
| 2 | **Tools, the agent loop and a first source** | Trying the Adzuna API by hand. `JobQuery`, `JobPosting` and `JobSource`. `AdzunaJobSource` with config from environment variables, timeouts, WireMock tests first, and predicted salaries treated as no salary. `Tool` interface and registry, JSON schemas, the loop, max iterations, validating the bad arguments 8B models produce. Hard filters in Java, `search_jobs`, and a failing source reported to the model as `unavailableSources`. Scripted fake model, evals. "Your turn": a WireMock edge case (Adzuna answers 401 or 429, and `search_jobs` reports it unavailable), and finishing `ToolExecutorTest` | All tests pass with no key. With a key, ask "find me Java jobs in Glasgow" and watch it search Adzuna |
| 3 | **Remembering jobs, and a second source** | Why storage is needed (no get-by-id, ids must stay the same), H2/Flyway, `Job` as an entity, `get_job_details`, tracked jobs and `yourDecision`. jobs.ac.uk RSS source, parsed safely against XXE. Fan-out across sources, deduplication, `@Order`, `@DataJpaTest`. "Your turn": a Reed.co.uk source, and `list_tracked_jobs` | Adzuna and RSS results merged, filtered and stored, with ids that never change |
| 4 | **Human in the loop** | Tool policies, `shortlist_job` and `draft_cover_letter`, console approve/edit/reject, re-validating edits, telling the model about rejections, `NEVER`. Prompt-injection sidebar | The agent stops and asks you |
| 5 | **The approval queue, chat UI and scheduling** | Pending actions, approval executes later, stale approvals, persisted conversations and sliding window, agent events, REST API, SSE, the copy-paste page, a scheduled daily run | The full app in the browser, with proposals waiting each morning |
| 6 | **Refactoring to Spring AI** | `ChatClient`, `@Tool`, turning off automatic tool execution to keep the approval gate, what was deleted vs what was kept, Ollama vs OpenAI evals | Same app, a fraction of the plumbing |

### Rework: a real first source (2026-12)

Guides 2 and 3 were first built around a fixture file. Guide 2 built `FixtureJobs` and `fixtures/jobs.json`, and guide 3 then took them apart: `Job` became an entity, `FixtureJobs` became `FixtureJobSource`, and a `FakeJobSource` was added for tests. That undoing was confusing, and it isn't how a client or agent is built for real. These milestones rebuild both guides to the Job sources decisions above. Build and verify each one in a separate reference copy, not in `workspace/job-search-agent/`, which is the author's own follow-along project.

- **R1. [ ] Rebuild guide 2**, in the Adzuna order set out under Job sources. Tests that use a `JobSource` use a Mockito mock, and guide 3 removes nothing that guide 2 builds.
  - **Verify:** all tests pass with no key. The evals pass at least 4 runs out of 5 against Ollama, with WireMock serving Adzuna. A live run with a key shows real adverts.
  - **Built (2026-12-02), not yet ticked: the live run with a real key is still to do.**
    - **Reference copy:** `workspace/job-search-agent-reference/`, its own git repo. Tags: `guide-01`, `old-guide-02` (the fixture version, kept for comparison) and `guide-02`. The new guide 02 is built from `guide-01`.
    - **Tests:** `./mvnw test` passes 39 tests with no key and no Ollama: 36 from the steps, 1 from Exercise 1 and 2 from Exercise 2. Written test-first, the empty `AdzunaJobSource` shell gave `Failures: 4, Errors: 2` before the implementation made all 8 pass.
    - **Listings:** a script compared every code block with the reference copy. Every block that names a file matches it exactly or is a fragment of it. The only blocks not in the code are illustrations: wire-format JSON, the trimmed response in step 1, and the pom snippet (tabs rather than spaces).
    - **Evals:** run against `qwen2.5:3b`, the only model installed. The author chose not to download `qwen3:8b`, so the figures aren't for the model the guide names. Results: "calls search_jobs" 5/5 and "only calls tools that exist" 5/5. The whole run took 19 minutes on CPU. Every run called `search_jobs` against WireMock, and no source failed, so the evals' WireMock and `@DynamicPropertySource` wiring works.
  - **Changes while building (beyond the decisions above):**
    - **The guide keeps its file name**, `02-tools-and-the-agent-loop.md`, so links don't break. Its title is now "Tools, the Agent Loop and a First Source".
    - **Order of steps:** the Adzuna source comes first (steps 1–5: try it by hand, own types, settings, test first, implement). Then the tools, the executor, the search service and the tool, the loop, the scripted model, the live run and the evals (steps 6–13).
    - **No ids in `search_jobs` summaries yet.** Nothing uses one until `get_job_details` arrives in guide 3, which is also when ids must stay the same. Guide 3 adds `id` and `yourDecision` to `JobSummary`.
    - **`JobSearchService` arrives in guide 2, without storage.** It builds the query, asks every enabled source, catches failures and applies the hard filters. Its `Outcome` holds `JobPosting`s. Guide 3 adds deduplication, storage, `@Transactional` and a `Clock`, and `Outcome` changes to hold `Job`s.
    - **`AdzunaJobSource` has connect and read timeouts** (`adzuna.timeout=10s`), with HTTP/1.1 as in guide 1. `AdzunaProperties` gains a `timeout`. The original guide 3 had neither.
    - **`application-test.yml` switches Adzuna off** and points it at `http://localhost:1`, so a key in the environment can't reach a test.
    - **The step 1 call uses `curl`** (`curl.exe` in PowerShell), with the key in `ADZUNA_APP_ID` and `ADZUNA_APP_KEY`, the same variables step 12 uses. Changed 2026-12-03: it used IntelliJ's HTTP Client (`http/adzuna.http`, plus a git-ignored `http/http-client.private.env.json`). That was dropped at the user's request, because it added steps for little gain and the free IntelliJ edition is enough for the series. The reference repo's `.gitignore` still has the `http-client.private.env.json` line. It's harmless, and removing it would mean re-tagging `guide-02` to `guide-06`.
    - **`TestProfiles` and `HardFiltersTest`** move from the original guide 3 into guide 2.
    - **The evals' Adzuna data**, `adzuna/eval-jobs.json`, has eight adverts. They include the recruitment agency, a role below the floor, a predicted salary and the **GreenGrid prompt injection** that guide 4 relies on.
    - **Fixed from the original guide 2:** step 8 (now 12) said to replace "the three lines" in `ConsoleChat`, but it's four, which the reference rebuild found.
  - **Open:**
    - **Guide length: settled (2026-12-02).** The guide is about 2,770 lines, past the 2,200 in Risks. The author chose to keep it as it is, with nothing cut.
    - **Guide 4 needs a look in R2 or later.** Its prompt-injection concept and console demo say "the fixture jobs include one … asking about Stirling lets you watch the injection attempt". The eval still works, because WireMock serves GreenGrid. The console demo won't work against live Adzuna. Its wording needs changing, for example to show the eval or the scripted test instead.
- **R2. [x] Rebuild guide 3.** It ends at the same code as the original guide 3, minus `FixtureJobSource`, `fixtures/jobs.json`, `FakeJobSource` and the `jobagent.sources.fixture.*` settings.
  - **Verify:** guide 4's starting point is unchanged, and guides 4–6 don't refer to anything removed. When this was planned, only guides 2 and 3 and the README referred to the fixture or the fake source.
  - **Built (2026-12-02). Ticked 2026-12-03, once R4 showed guides 4–6 work on it.**
    - **Guide:** rewritten as "Remembering Jobs, and a Second Source". The file name `03-real-job-sources.md` was kept at first so links wouldn't break. Renamed 2026-12-04 to `03-remembering-jobs-and-a-second-source.md` to match the title, since guide 2 now introduces the first real source. It's about 2,190 lines, down from 2,730, with no fixture left.
    - **Steps:**
      1. the database
      2. the tables
      3. `DedupeKey`
      4. the `Job` entity (new, not converted from anything)
      5. tracked jobs
      6. the search service gains deduplication and storage
      7. ids and `yourDecision` in `search_jobs`, plus the new `get_job_details`
      8. jobs.ac.uk RSS, now a step, in guide 2's order, with XXE explained under Concepts
      9. a live run
    - **Exercises:** Exercise 1 is a Reed.co.uk source and Exercise 2 is `list_tracked_jobs`. Nothing guide 2 built is deleted.
    - **Reference copy:** tag `guide-03` (commit c6fb504) in `workspace/job-search-agent-reference/`. The original guide 3 was rebuilt for comparison as `old-guide-03`, in the worktree `workspace/job-search-agent-reference-old/`, and passes its 46 tests.
    - **Tests:** 55 pass, 50 from the steps and 5 from the exercises (4 Reed, 1 `list_tracked_jobs`). The step 7 midpoint is 46 if guide 2's exercises were done.
    - **Listings:** all 39 checked code blocks match the reference code. The only blocks that don't are illustrations: the XXE document, the H2 query and a one-line hint.
    - **Compared with the original guide 3's final code:**
      - the fixture is gone
      - Adzuna and RSS have timeouts
      - Reed is added as an exercise
      - `search_jobs` has one extra description sentence, about `unavailableSources`
      - `summarise` has a null guard
      - everything guides 4–6 call (constructors, `JobSummary`, `JobDetails`, `TrackedJob`, the repositories, `ClockConfig`) is unchanged
    - **Reed unknowns:** the Reed docs confirm Basic auth with the key as the username, `/api/1.0/search`, the parameter names, and `distanceFromLocation` in miles. They don't show the response JSON. The solution's field names (`jobId`, `employerName`, `jobTitle`, `locationName`, `minimumSalary`, `maximumSalary`, `date` as `dd/MM/yyyy`, `jobDescription`, `jobUrl`) are the commonly seen shape, unverified against a live call. The guide says so and tells the reader to save a real response first.
  - **Found: guides 4–6 still depend on the fixture.** A survey of guides 4–6 against the original guide 3 found:
    - **Guide 5's `AgentFlowTest` and `DailyRunTest`** are `@SpringBootTest`s that call `search_jobs` through the app's real sources under the test profile, then use `jobs.findAll().getFirst()`. They need jobs to come back. With no fixture and Adzuna off in tests, they get none, so they'd fail. **Fix:** serve Adzuna from WireMock in those tests, as guide 2's evals do (`@DynamicPropertySource`, `adzuna/eval-jobs.json`).
    - **Guide 4's GreenGrid demo:** the prompt-injection concept (around lines 113–119) and the console session (around 1293–1325) say "the fixture jobs include … Job 10, GreenGrid". The eval (983–994) still works, because the evals' WireMock data includes GreenGrid. Its comment and the console demo need rewording.
    - **Test counts:** 4 says "guide 03's 46" (1576–1579), and the counts chain through 5 (705, 2740, 2954, 3122) and 6 (521, 823). Guide 3 now ends at 55, so every later count goes up by 9.
    - **Guide 6:** line 424 says "WireMock, from guide 03" and line 505 says "In guide 03 you passed the WireMock URL to your own Adzuna client by hand". Both are now guide 2.
    - **Guide 5's examples** (69, 86, 2761–2764) use fixture job 1, Clydeside Health Tech. They're caveated as examples, and the WireMock eval data has the same job, so this is wording only.
    - These are now milestone **R4**. R2 is ticked once R4 shows guides 4–6 work on the rebuilt guide 3.
- **R3. [x] README.** Update the descriptions of guides 2 and 3, remove `FixtureJobSource` and `fixtures/` from the file tree, and say when the Adzuna key is first needed (guide 2's live run).
  - **Built (2026-12-03).**
    - **Guides table:** guides 2 and 3 have their new titles and contents.
    - **Prerequisites:** the Adzuna key is first needed for guide 2's live run, and tests never need it. Reed's key is optional, for guide 3's exercise.
    - **Package tree:** `FixtureJobSource` is gone, and `reed/`, `JobQuery` and `JobRepository` are listed. The tree matches the reference `guide-06` packages.
    - **Out of scope:** "a sample file" is replaced by jobs.ac.uk and Reed.
    - **Test totals:** the README and the appendix now say 104 (guide 6's 97 plus the appendix's 7). This is arithmetic only: the appendix wasn't rebuilt on the reworked code.
    - **Appendix:** two "guide 03" references (predicted salaries, setting a key) now point to guide 02.
    - **Checks:** no file in the series mentions the fixture any more, apart from PLAN.md's history and guide 2's deliberate "There's no class called `FakeJobSource`".
- **R4. [x] Update guides 4–6 for the rework.** Fix what R2 found still depends on the fixture, so 4–6 work on the rebuilt guide 3 without it.
  - **Guide 5, `AgentFlowTest` and `DailyRunTest`:**
    - Serve Adzuna from WireMock, as guide 2's `AgentEvalTest` does: a static `WireMockExtension`, `@DynamicPropertySource` setting `adzuna.base-url`, `adzuna.app-id` and `adzuna.app-key`, and a stub returning `adzuna/eval-jobs.json`.
    - Check what the tests assume about the first stored job (`jobs.findAll().getFirst()`, salaries, `lastSeenAt`), and adjust the data or the assertions so the outcome is the same as before.
    - Explain in the guide why the test serves Adzuna this way, pointing back to guide 2's evals.
  - **Guide 4, GreenGrid:**
    - **Prompt-injection concept (around lines 113–119):** say GreenGrid is in the evals' saved Adzuna data, from guide 2, not "the fixture jobs, job 10". Check the injection is still within the 200-character snippet.
    - **Eval (983–994):** fix the comment, and make sure the prompt still gets GreenGrid back from the WireMock stub.
    - **Console session (1293–1325):** a live search won't return GreenGrid, so either show the scripted test and the eval instead, or say plainly that the live demo depends on what Adzuna returns.
  - **Test counts:**
    - Recount every total that chains from guide 3: in guide 4 around 1576–1579, in guide 5 around 705, 2740, 2954 and 3122, and in guide 6 around 521 and 823.
    - Guide 3 now ends at 55, not 46, if the reader did both guides' exercises.
    - Say which exercises each count assumes.
  - **Guide 6, wording:** line 424 ("WireMock, from guide 03") and line 505 ("In guide 03 you passed the WireMock URL to your own Adzuna client by hand") now refer to guide 2. Check any quoted `search_jobs` description against guide 3's new text, which has one extra sentence about `unavailableSources`.
  - **Guide 5, example output (69, 86, 2761–2764):** the Clydeside "job 1" examples. Make sure they're presented as one possible run, and match the jobs the reader could see.
  - **Verify:**
    - Rebuild guides 4, 5 and 6 in the reference copy on top of `guide-03` (tags `guide-04` to `guide-06`). At each tag, all tests pass with no Adzuna key and no Ollama, and the totals match the guides.
    - A script checks the listings in 4–6 against the reference code.
    - Grep 4–6 for "fixture", "FixtureJob" and "FakeJobSource". Only deliberate mentions may remain, if any.
  - **Then:** tick R2 and R4.
  - **Built (2026-12-03).**
    - **Reference copy:** branch `rework-04-06` in `workspace/job-search-agent-reference/`, from `guide-03`. Tags `guide-04` (f21cbec), `guide-05` (63556a9) and `guide-06` (1be9f37). Every tag passes `mvnw clean test` with no Adzuna key and no Ollama.
    - **Totals:**
      - guide 4: 75
      - guide 5: 79 after Parts A and B, 90 after step 18, 91 from the steps, 93 with the exercises
      - guide 6: 94 at step 4, 97 with the exercises
    - Guide 6 step 7's diff stat (22 files, +365/−394) is unchanged.
    - **Guide 5:** `AgentFlowTest` and `DailyRunTest` serve Adzuna from WireMock with `eval-jobs.json`, as guide 2's evals do. Their assertions are unchanged, and the first stored job is still Clydeside Health Tech.
      - The guide explains the setup. Both classes now get their own application context.
      - The "[Update from the app]" and `compactForHistory` examples are real output from a run of the flow test.
      - Step 19's browser example elides the job names, because live Adzuna decides them.
    - **Guide 5, step 3 (a slip that predates the rework):** it now also updates `SearchJobsToolAdzunaTest`'s constructor call ("if you kept it"), which otherwise stops compiling.
    - **Guide 4:**
      - GreenGrid is now described as part of the evals' saved data, and the eval comment says so too.
      - The console demo is now a Glasgow search with its GreenGrid-specific output elided. It says the injection is only seen in step 8's test and eval.
    - **Guide 6:** the WireMock references now point to guide 2.
    - **Appendix:** the `@Order` checklist now lists Reed `@Order(3)` instead of the fixture.
    - **Checks:**
      - The listings in 4–6 match the reference code. The only blocks that don't are deliberate fragments and illustrations.
      - Guides 4–6 and the appendix no longer mention "fixture" or "FakeJobSource". The README still does, which is R3.
    - **Not done:** the elided examples in guides 4 and 5 use "..." rather than real live output, because no live model and Adzuna run was done.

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
- An Adzuna key is needed only for the live-run steps, from guide 2 onwards. Every test runs without one.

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
- **jobs.ac.uk feeds:** the feeds page was down (cyber-security incident) when built, so the RSS source is tested against a made-up RSS 2.0 sample. Now that RSS is a core step in guide 3 rather than an exercise, the guide must say so plainly.
- **Guide 2 grows.** It gains the Adzuna client and loses the fixture step and the `get_job_details` exercise. If it passes about 2,200 lines, raise it before cutting a step.
- **Adzuna sign-up adds friction in guide 2.** The guide makes clear that every test runs without a key, and only the live run needs one.
- **8B models call tools unreliably.** Argument validation and retries are core content, not polish.
- **Context window on Ollama:** job descriptions are long, so the trimming has to work in practice.
- **Adzuna API:** no public rate-limit numbers (shown in your account). The `distance` unit is kilometres, confirmed in the interactive docs (developer.adzuna.com/activedocs, checked 2026-12-03). The docs also confirm `salary_is_predicted` is the string "0" or "1", and that `description` is cut at 500 characters.
- **Behavioural evals are flaky by nature.** They use a 4-of-5 pass rule and are excluded from the normal build.

# Job Search Agent: Build an AI Agent in Java, With a Human in the Loop

Build an AI agent that looks for jobs for you. It searches real job adverts, judges them against your profile, explains why each one might suit you, and **asks you before it does anything that matters**.

You'll build the agent loop yourself first, against plain HTTP, so you can see exactly what an "agent" is. Then you'll refactor it to **Spring AI** and see what the framework does for you, and what you must not let it do.

> Written for **Spring Boot 4.1.3**, **Spring AI 2.0.3** and **Java 25**. The model runs locally with **Ollama** by default. **OpenAI** is one configuration switch away.

---

## What you'll build

A small web app with a chat page. You ask for jobs; the agent searches, reads adverts, and proposes the good ones. Every proposal waits for you to approve, edit or reject it.

```
  you ──► chat page ──► REST API ──► agent loop ──► model (Ollama or OpenAI)
              ▲                          │
              │ live steps (SSE)         ▼
              │                     ToolExecutor ── policy? ──┬─ AUTO ────► run now
              │                                               ├─ CONFIRM ─► approval queue ──► you decide
              └──────────── "waiting for you" ◄───────────────┘─ NEVER ───► refused
```

### The tools the agent can use

| Tool | Policy | What it does |
|---|---|---|
| `search_jobs` | AUTO | Searches every job source, removes duplicates, and enforces your hard filters (salary floor, excluded terms) in Java before the model sees anything |
| `get_job_details` | AUTO | Reads one whole advert |
| `list_tracked_jobs` | AUTO | Lists the jobs you have shortlisted or rejected |
| `shortlist_job` | **CONFIRM** | Proposes a job for your shortlist, with a match score and "why this job" |
| `draft_cover_letter` | **CONFIRM** | Proposes a cover letter. You edit it before it's saved. It is never sent |
| `send_application` | **NEVER** | Exists only so the rule is written in code: hidden from the model, and refused even if the model invents the call |

The agent **never sends or applies for anything**. At most it saves a draft for you.

### The API you'll end up with

| Method | Path | Does |
|---|---|---|
| `POST` | `/api/conversations` | Start a conversation |
| `GET` | `/api/conversations` | List conversations |
| `GET` | `/api/conversations/{id}/messages` | The conversation so far |
| `POST` | `/api/conversations/{id}/messages` | Send a message. Returns `202` at once; the agent works in the background |
| `GET` | `/api/events` | Server-Sent Events: the agent's steps and replies, live |
| `GET` | `/api/pending-actions` | Proposals waiting for you (`?status=PENDING`) |
| `POST` | `/api/pending-actions/{id}/approve` | Approve, optionally with edited arguments. Approving is what runs the tool |
| `POST` | `/api/pending-actions/{id}/reject` | Reject, with a reason the agent will see |
| `GET` | `/api/tracked-jobs` | Your shortlist and rejections |

---

## The guides

Do them in order. Each one ends at a working checkpoint with every test passing, so you can stop between any two.

| # | Guide | Agent concepts | Java / Spring |
|---|---|---|---|
| 01 | [Talking to an LLM](01-talking-to-an-llm.md) | Chat models, messages and roles, tokens, context windows, temperature, local vs hosted models | `RestClient`, a sealed `Message` type, `@ConfigurationProperties` from your own YAML file, WireMock |
| 02 | [Tools, the agent loop and a first source](02-tools-and-the-agent-loop.md) | Tool calling, JSON Schema, the agent loop, hard filters in code, coping with a small model's bad calls, behavioural evals | An Adzuna API client built test-first against WireMock, then run live; a `Tool<A>` interface found by Spring, Bean Validation on model output, Mockito, a scripted fake model, JUnit tags |
| 03 | [Remembering jobs, and a second source](03-remembering-jobs-and-a-second-source.md) | Deterministic work belongs in code, not in the model | JPA + Flyway, deduplication, `@Order`, `@DataJpaTest`, RSS parsing (and XXE), a Reed.co.uk source as an exercise |
| 04 | [Human in the loop](04-human-in-the-loop.md) | AUTO / CONFIRM / NEVER, fail-safe defaults, approve / edit / reject, prompt injection | A policy-aware executor, a console approval gate, `sealed` decisions |
| 05 | [The approval queue, chat UI and scheduling](05-approval-queue-chat-ui-and-scheduling.md) | Asynchronous approval, stale approvals, conversation memory and sliding windows | Application events, Server-Sent Events, virtual threads, `ProblemDetail`, `@Scheduled`, `@TestBean` |
| 06 | [Refactoring to Spring AI](06-refactoring-to-spring-ai.md) | What a framework should and shouldn't decide for you | Spring AI `ChatModel`, generated schemas with `@ToolParam`, testing the real wiring |
| | [Appendix: Extending the agent](appendix-extending-the-agent.md) | | Worked examples (a new tool, an email digest) and checklists |

Allow roughly an evening per guide. Guide 05 is the longest.

---

## Versions

| Thing | Version | Notes |
|---|---|---|
| Spring Boot | **4.1.3** | The latest 4.1.x on start.spring.io when these guides were written (30 November 2026) |
| Spring AI | **2.0.3** | From guide 06. The version start.spring.io pairs with Boot 4.1.3 |
| Java | **25** (LTS) | Records, sealed interfaces, pattern matching in `switch`, virtual threads |
| Build tool | Maven, via the bundled `mvnw` wrapper | Nothing to install globally |
| Database | H2 (file-based), from guide 03 | Stored in `./data/` inside the project |
| Model | **Ollama** with `qwen3:8b` | Needs about 8 GB of free RAM or VRAM. Or OpenAI, with your own API key |
| Tests | JUnit, AssertJ, WireMock **3.13.2** | WireMock 4 is still in beta |

If start.spring.io offers a newer **4.1.x** patch when you begin, pick it. If it only offers **4.2** or later, most things will still work, but check the Spring Boot and Spring AI release notes when something doesn't match.

> **Jackson 3.** Spring Boot 4 uses Jackson 3, whose classes live in `tools.jackson.*` (for example `tools.jackson.databind.json.JsonMapper`). The annotations, such as `@JsonProperty`, didn't move: they're still `com.fasterxml.jackson.annotation.*`. If IntelliJ offers both, pick `tools.jackson` for classes.

---

## Prerequisites

These guides **don't teach Spring basics**. You should already be comfortable with:

- **Core Java:** classes, interfaces, generics, lambdas, streams, exceptions, records
- **Spring Boot fundamentals:** beans and dependency injection, `application.properties`, starters, running with `mvnw`
- **Spring MVC:** controllers, `@RequestBody`, `@PathVariable`, validation with `@Valid`
- **Spring Data JPA:** entities, repositories, `@Transactional`
- **Testing:** JUnit, AssertJ, `@SpringBootTest`

You **don't** need to know anything about LLMs or AI. Guide 01 starts from zero.

You'll also need:

- **IntelliJ IDEA** (the free edition is enough). Every guide shows the IntelliJ way first and a terminal alternative second.
- **Ollama** ([ollama.com](https://ollama.com)), installed in guide 01, or an **OpenAI API key** if your machine can't run an 8B model.
- A free **Adzuna** API key ([developer.adzuna.com](https://developer.adzuna.com)), first needed for the live run near the end of guide 02. Until then, and in every test, WireMock plays Adzuna, so you can build and test without one. Without a key the app still runs, but searches find nothing.
- Optionally, a free **Reed.co.uk** API key ([reed.co.uk/developers](https://www.reed.co.uk/developers)), for guide 03's exercise.

---

## Where things live

```
tutorials/
├── java/spring-boot/job-search-agent/    ← these guides (committed)
│   ├── README.md
│   ├── 01-…md … 06-…md
│   └── appendix-extending-the-agent.md
└── workspace/                             ← your code (git-ignored)
    └── job-search-agent/                  ← you generate this in guide 01
```

| | |
|---|---|
| Your project folder | `workspace/job-search-agent/` |
| Base package | `com.example.jobagent` (paths like `tool/SearchJobsTool.java` mean `src/main/java/com/example/jobagent/tool/SearchJobsTool.java`) |
| Your profile | `profile.yml` and `profile.md` in the project folder, **git-ignored** |
| Chat page | `http://localhost:8080`, from guide 05 |
| H2 console | `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:file:./data/jobagent`, user `sa`, no password), from guide 03 |
| Tests | `./mvnw test` (104 by the end of the appendix, if you do every exercise; none of them needs a real model or a job-site key) |
| Evals | `./mvnw test -Dgroups=eval -DexcludedGroups=none` (needs Ollama or OpenAI running) |

The finished package layout:

```
com.example.jobagent
├── llm/           ChatModelClient, Message, ToolCall, ToolSpec, SpringAiChatModelClient
├── profile/       CandidateProfile (profile.yml), ProfileService (profile.md)
├── agent/         AgentLoop, SystemPrompt, ChatService
├── tool/          Tool, ToolPolicy, ToolRegistry, ToolExecutor, and one class per tool
├── approval/      ApprovalGate, Decision, PendingAction, PendingActionService, QueueApprovalGate
├── job/           Job, JobRepository, JobPosting, JobQuery, Salary, JobSearchService, DedupeKey, HardFilters
├── source/        JobSource, adzuna/, rss/, reed/ (guide 03's exercise)
├── tracking/      TrackedJob, TrackingStatus
├── conversation/  Conversation, StoredMessage, ConversationService
├── event/         AgentEvent
├── web/           REST controllers, SseHub, ApiExceptionHandler
├── console/       the terminal chat and approval gate
├── schedule/      DailyRun
└── notify/        Notifier, DailyDigest (appendix)
```

Your projects go in `workspace/job-search-agent/`. The `workspace/` folder is git-ignored, so you can experiment freely without committing anything. No finished solution project is provided. The solutions to each exercise are in collapsible blocks in the guides themselves.

---

## How each guide works

Every guide has the same shape:

1. **What you'll learn:** the goal.
2. **Concepts:** the *why*, before any code. This includes a **How it works in real agent systems** section on how production agents handle the same problem.
3. **Steps:** numbered, with focused snippets. Each step that adds behaviour also adds the **tests** that prove it.
4. **Your turn:** exercises to build yourself, with solutions hidden in collapsible blocks:

   <details>
   <summary>Solution</summary>

   Like this. Try first, then peek.

   </details>

5. **Checkpoint:** "these tests pass", plus the expected file tree.
6. **Common errors:** the messages you're likely to hit, and what they really mean.
7. **Recap:** what you now know, an **Interview angle** (questions you might be asked about agents, with model answers), and further reading.

Boxes like this are **sidebars**. They're useful background, but you can skip them on a first read:

> **Sidebar:** …

Boxes marked **In other frameworks** compare what you're building with how other agent libraries do it:

> **In other frameworks:** …

---

## Conventions

- **Tests never call a real model.** They use a scripted fake model and WireMock, so they're fast, free and give the same result every time. A checkpoint means "the tests pass".
- **Behavioural evals are separate.** A handful of tests do call a real model, to check how it *behaves* ("does it search before answering?"). Models are probabilistic, so each eval runs five times and passes if four succeed. They're excluded from the normal build.
- **The model proposes; Java decides.** Anything that can be checked by code (salary floors, duplicates, whether a job exists, whether a tool is allowed) is checked by code, never left to the model.
- **The model never sees your contact details.** It only sees `profile.md`, which you write yourself, without your name, email, phone number or address.
- **IntelliJ first, terminal second.** Terminal commands are written as `./mvnw …`. In PowerShell type `.\mvnw …`.
- **Plain Java:** no Lombok, constructor injection, modern Java features (records, sealed interfaces, switch expressions, pattern matching) where they genuinely help.
- **Simplifications are labelled.** This is a single-user app that runs on your own machine. Where a real product would do more, the guide says what and why.

## Deliberately out of scope

- **Applying for jobs or contacting anyone.** Permanently. The agent drafts; you send.
- **Logins and multiple users.** The app has no authentication, so run it on your own machine only, never on a public server.
- **Scraping job sites.** Sites like Indeed don't offer a public API for new developers, and scraping them is against their terms. The guides use Adzuna's API, a jobs.ac.uk RSS feed and, as an exercise, Reed's API instead.
- **The agent changing your preferences.** You edit `profile.yml` and `profile.md` yourself. Guide 04 explains why an agent shouldn't quietly rewrite its own goals.
- **A front-end framework.** The chat page is one HTML file, one script and one stylesheet, given to you ready-made in guide 05.

The [appendix](appendix-extending-the-agent.md) shows how to add your own tools, job sources and notifications.

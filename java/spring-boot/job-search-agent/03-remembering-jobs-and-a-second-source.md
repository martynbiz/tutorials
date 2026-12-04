# 03: Remembering Jobs, and a Second Source

> Written for **Spring Boot 4.1.3**, **Spring AI 2.0.3** (guide 06 onwards) and **Java 25**. See the [series README](README.md) for version notes.

## What you'll learn

- Why the agent needs a **database** once its jobs come from a real API, and why the ids the model sees must stay the same from one search to the next
- How **Flyway** owns the schema, how a **JPA entity** maps onto it, and how to test both with **`@DataJpaTest`**
- How to **deduplicate** the same advert from two sources, and why an unknown company must never merge two jobs
- How to choose which source **wins a duplicate** with `@Order`
- How to give the model **ids it can use later**, and a tool to read a whole advert with one
- How to read an **RSS feed** safely, without opening the door to **XXE** attacks
- How to add a third source on your own, following guide 02's order for someone else's API

By the end, `search_jobs` searches Adzuna and a jobs.ac.uk feed, merges the duplicates, filters them by your profile in Java, and stores them in H2 with ids that never change. `get_job_details` reads any of them back by id.

---

## Concepts

### Why the agent now needs storage

In guide 02, `search_jobs` returned summaries with no ids. Nothing needed one: no tool took a job id. That changes now, in two ways:

- **The model wants to read a whole advert.** You saw it in guide 02: ask about one job and a small model may invent a tool to read it. To give it a real one, the tool needs a way to find "that job" again. Adzuna has a search endpoint, but no "get one job by id" endpoint. When the model asks about a job three turns after the search, the only place that job still exists is wherever *you* put it when the search returned it. (For an Adzuna job, "the whole advert" is whatever Adzuna sent: a description cut at 500 characters, and a link to the full advert.)
- **The model needs ids that stay put.** The model remembers ids from earlier in the conversation: "tell me more about 7", "shortlist 7" (guide 04). If 7 meant one job this morning and a different job after the next search, the model would read or shortlist the wrong advert and have no way to notice. Adzuna's own ids are long strings, and a second source brings a different id format, which could even reuse a number Adzuna uses.

The fix is a `job` table. Each advert gets **one row the first time any source returns it**, and the row's `id` is what the model sees. A later search that finds the same advert finds the same row (by its source and the source's own id) and refreshes it, so the id never changes. Because the table is in an H2 file, ids survive a restart too.

This is also where guide 04 needs to be going: a shortlist is a row pointing at a job, so the job must be a row too.

### A second source

Guide 02 put Adzuna behind the `JobSource` interface, and `JobSearchService` asks every `JobSource` bean. That's what pays off now. This guide adds a second source, a **jobs.ac.uk RSS feed** of university and research jobs, with **one new class**. Neither the search service nor `search_jobs` has to change for it, and **the model doesn't notice**: it still calls one tool.

You could instead give the model one tool per source (`search_adzuna`, `search_jobs_ac_uk`) and let it merge the results. Don't. Calling every source, merging duplicates and dropping jobs below your salary floor are all **deterministic**: there is exactly one right answer, and Java gets it right every time in microseconds. A model doing the same work in its reasoning is slower, costs tokens, and an 8B model will sometimes skip a source, merge two different jobs, or keep one it was told to drop. A good rule for agent design:

> **If code can do it correctly, code does it.** The model's job is the part that needs judgement: which of these jobs suits this person, and why.

### Deduplication

The same advert often appears on several job sites, and Adzuna itself collects adverts from many places. Two sources will describe it slightly differently:

| Source | Title | Company | Location |
|---|---|---|---|
| Adzuna | Senior Java Developer | Clydeside Health Tech Ltd | Glasgow |
| Another site | Senior Java  Developer! | CLYDESIDE HEALTH TECH LIMITED | glasgow |

There's no shared id, so you build a **dedupe key** from the text: title, company and location, each lower-cased, with accents, punctuation, extra spaces and company suffixes (`ltd`, `limited`, `plc`…) removed. Both rows above become:

```
senior java developer|clydeside health tech|glasgow
```

Two postings with the same key are treated as the same job.

**The dangerous case is a missing company.** An RSS feed might give you a title and a link and nothing else. If the company and location were both `Unknown`, every "Lecturer in Computing" in the country would get the same key, and the agent would quietly throw away all but one of them. So a posting with an unknown company gets a key that can't match anything else: its source and its own id.

That trade-off is deliberate. A missed duplicate costs you a second look at the same advert. A wrong merge **hides a real job from you**, and you'd never know it existed. When in doubt, don't merge.

### Which source wins a duplicate

When two sources return the same job, the first one asked wins: its row is the one stored, with its link and its description. Spring sorts an injected `List` by each bean's **`@Order`** (lower numbers first), so the order is a one-line decision per source:

| Source | `@Order` | Why |
|---|---|---|
| Adzuna | `1` | Real adverts with structured company, location and salary |
| jobs.ac.uk RSS | `2` | Real adverts, but less structured |

You gave `AdzunaJobSource` its `@Order(1)` in guide 02. It mattered nothing then, with one source. It matters now.

### Telling the model what you've already decided

In guide 04 you'll start shortlisting and rejecting jobs. Once you've rejected a job, the agent shouldn't propose it again. The plan has a tool for that, `list_tracked_jobs`, and you'll build it in **Your turn**. But it relies on the model remembering to call it *before* proposing anything, every time. A large model usually will. An 8B model often won't.

So each job in the `search_jobs` result also carries a **`yourDecision`** field: `null` for a job you haven't decided about, or `SHORTLISTED`/`REJECTED`. The information arrives in the same result the model is already reading, so it can't be skipped. This is a general pattern: **put the facts the model needs next to the data it's looking at**, rather than hoping it fetches them.

### Reading XML from strangers

An RSS feed is an XML file: a `<channel>` holding one `<item>` per job, each with a `<title>`, `<link>`, `<description>` and `<pubDate>`. It comes from someone else's server, so treat it like any untrusted input.

XML has a feature most people never use: a document can start with a **DOCTYPE** that declares **entities**, and an *external* entity tells the parser to fetch a file or URL and paste its contents in:

```xml
<!DOCTYPE rss [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>
<rss><channel><item><title>&xxe;</title></item></channel></rss>
```

A parser that obeys this reads `/etc/passwd` from *your* machine and puts it in the job title. From there it would go into the database, into the model's context, and possibly to a hosted model provider. This is an **XML External Entity (XXE)** attack. Entities can also expand into each other until the parser runs out of memory (the "billion laughs" attack). Java's built-in `DocumentBuilderFactory` isn't protected against all of this by default; you must ask for it. RSS never needs a DOCTYPE, so the simplest safe rule is to **refuse any document that has one**.

### How it works in real agent systems

Production agents handle the same problems in the same way:

- **One tool, many back ends.** A support bot that answers from a help centre, past tickets and a product database usually offers the model a single "search" tool. Behind it, ordinary code queries each store, merges and ranks the results, and removes anything the user isn't allowed to see, before the model reads a word. A coding agent's "search the code" tool is a program like `grep` underneath, not the model reading files one by one.
- **Stable handles.** Agents refer to things by ids that the system controls: a file path, a ticket number, a row id. The model copies the handle into later tool calls, and the system resolves it. If the handle could change between calls, every later action would be at risk of hitting the wrong thing.
- **Fetched content is untrusted.** Anything an agent downloads (a web page, a feed, an email) is parsed defensively and treated as data. You'll see the parsing half of that with RSS in this guide, and the prompt-injection half in guide 04.

> **In other frameworks:** LangChain and LangChain4j have "retrievers", components that fetch documents for a model, and ways to combine several retrievers into one. The idea matches `JobSearchService`: merging happens in code, behind one entry point. What a framework can't decide for you is your dedupe key, or that a guess must not pass a hard filter.

---

## Steps

### 1. Add a database

Add these dependencies inside `<dependencies>` in `pom.xml`. In IntelliJ, edit the file and click the **Load Maven Changes** button that appears (the small Maven icon at the top right of the editor).

```xml
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-h2console</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-flyway</artifactId>
		</dependency>
		<dependency>
			<groupId>com.h2database</groupId>
			<artifactId>h2</artifactId>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-flyway-test</artifactId>
			<scope>test</scope>
		</dependency>
```

These are what start.spring.io adds for **Spring Data JPA**, **Flyway Migration** and **H2 Database**. In Spring Boot 4 each module has its own test starter, and the H2 web console is its own module (`spring-boot-h2console`).

Add the database settings to the end of `src/main/resources/application.properties`:

```properties
# Database: H2 file in ./data/. Flyway owns the schema; Hibernate only checks it.
spring.datasource.url=jdbc:h2:file:./data/jobagent
spring.datasource.username=sa
spring.h2.console.enabled=true
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.open-in-view=false
```

- **`jdbc:h2:file:./data/jobagent`** keeps the database in `./data/jobagent.mv.db`, so stored jobs (and their ids) survive a restart. `data/` is already in the project's `.gitignore`.
- **`username=sa`**: Spring Boot only defaults the username for an *in-memory* H2 database. Without it, the file database is created with a blank username and the H2 console, which suggests `sa`, can't log in.
- **`ddl-auto=validate`**: Flyway creates the tables from SQL files you write. Hibernate only checks at start-up that your entities match them, and refuses to start if they don't.
- **`open-in-view=false`**: the database session closes when a transaction ends. Code that forgot to load something inside a transaction fails loudly, instead of quietly running extra queries later.

Tests must never touch your real `./data` file. Add an in-memory database to the end of `src/test/resources/application-test.yml`, which tests that start the whole application already use:

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:jobagent-test;DB_CLOSE_DELAY=-1
```

`DB_CLOSE_DELAY=-1` keeps the in-memory database alive for as long as the JVM runs, not only while a connection is open.

Finally, the search service will record when it first and last saw each job. Code that calls `Instant.now()` directly can't be tested with a fixed time, so give the app one `Clock` bean that tests can replace. Create `ClockConfig.java` in the base package:

```java
package com.example.jobagent;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.time.Clock;

/** One clock for the whole app, so tests can replace it with a fixed one. */
@Configuration
public class ClockConfig {

    @Bean
    Clock clock() {
        return Clock.systemDefaultZone();
    }
}
```

### 2. The tables

Create `src/main/resources/db/migration/V1__jobs.sql`:

```sql
-- Every job advert the agent has seen, from any source
CREATE TABLE job (
    id            BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    source        VARCHAR(30)   NOT NULL,
    source_id     VARCHAR(100)  NOT NULL,
    dedupe_key    VARCHAR(1000) NOT NULL,  -- title, company and location together
    title         VARCHAR(300)  NOT NULL,
    company       VARCHAR(300)  NOT NULL,
    location      VARCHAR(300)  NOT NULL,
    salary_min    INTEGER,
    salary_max    INTEGER,
    description   VARCHAR(20000) NOT NULL,
    url           VARCHAR(1000) NOT NULL,
    posted_on     DATE,
    first_seen_at TIMESTAMP WITH TIME ZONE NOT NULL,
    last_seen_at  TIMESTAMP WITH TIME ZONE NOT NULL,
    CONSTRAINT uk_job_source UNIQUE (source, source_id)
);

CREATE INDEX ix_job_dedupe_key ON job (dedupe_key);

-- Jobs you have made a decision about
CREATE TABLE tracked_job (
    id           BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    job_id       BIGINT        NOT NULL,
    status       VARCHAR(20)   NOT NULL,
    match_score  INTEGER,
    reason       VARCHAR(2000),
    cover_letter VARCHAR(10000),
    updated_at   TIMESTAMP WITH TIME ZONE NOT NULL,
    CONSTRAINT uk_tracked_job_job UNIQUE (job_id),
    CONSTRAINT fk_tracked_job_job FOREIGN KEY (job_id) REFERENCES job (id)
);
```

- **`job`** holds every advert the agent has seen, from any source. **`id`** is the number the model uses. **`UNIQUE (source, source_id)`** says a source's own id can only appear once, which is what makes ids stable: the second time Adzuna returns advert `4912000001`, it's found, not inserted again.
- **`dedupe_key`** has an index, because every search looks jobs up by it.
- **`description`** is `VARCHAR(20000)`, much larger than the rest. Adzuna only sends a snippet, but other sources may send the whole advert.
- **`tracked_job`** holds the jobs you've made a decision about. Nothing writes to it yet: guide 04's `shortlist_job` tool will. It's created now because `search_jobs` reads it for `yourDecision`. **`UNIQUE (job_id)`** means one decision per job.

Flyway runs this on the next start-up and records it in its own `flyway_schema_history` table. **Never edit a migration that has already run**: Flyway checks each file against a checksum and refuses to start if one changed. Later guides add `V2`, `V3` and so on.

### 3. A dedupe key

Guide 02's `JobPosting` is an advert as a source returns it. Two postings from different sources can be the same job. Create `job/DedupeKey.java`:

```java
package com.example.jobagent.job;

import java.text.Normalizer;
import java.util.Locale;
import java.util.regex.Pattern;

/**
 * Two sources often list the same job with slightly different text. The dedupe key is the
 * title, company and location with the noise removed, so those adverts end up with the same key.
 */
public final class DedupeKey {

    private static final Pattern ACCENTS = Pattern.compile("\\p{M}");
    private static final Pattern PUNCTUATION = Pattern.compile("[^a-z0-9 ]");
    private static final Pattern COMPANY_SUFFIX = Pattern.compile("\\b(ltd|limited|plc|llp|inc|uk)\\b");
    private static final Pattern SPACES = Pattern.compile("\\s+");

    private DedupeKey() {
    }

    public static String of(JobPosting posting) {
        // Without a company, two different "Lecturer in Computing" jobs would look the same.
        // Better to miss a duplicate than to merge two real jobs.
        if (JobPosting.UNKNOWN.equals(posting.company())) {
            return posting.source() + "|" + posting.sourceId();
        }
        return normalise(posting.title()) + "|"
                + COMPANY_SUFFIX.matcher(normalise(posting.company())).replaceAll("").strip() + "|"
                + normalise(posting.location());
    }

    static String normalise(String text) {
        String s = Normalizer.normalize(text, Normalizer.Form.NFD);
        s = ACCENTS.matcher(s).replaceAll("").toLowerCase(Locale.ROOT);
        s = PUNCTUATION.matcher(s).replaceAll(" ");
        return SPACES.matcher(s).replaceAll(" ").strip();
    }
}
```

`normalise` works in four passes:

1. **`Normalizer.normalize(text, NFD)`** splits an accented letter into the letter plus a separate accent mark (`é` becomes `e` followed by a combining accent). **`\p{M}`** matches those marks, so removing them leaves plain `e`.
2. **Lower-case with `Locale.ROOT`**, so the result doesn't depend on the computer's language settings. (In a Turkish locale, `"I".toLowerCase()` is a dotless `ı`.)
3. **Punctuation becomes a space**, so `"Java/Spring"` becomes `"java spring"` rather than `"javaspring"`.
4. **Runs of spaces become one space**, and the ends are trimmed.

The company also loses its legal suffix (`\b` means a word boundary, so `uk` is removed from `"acme uk"` but not from `"ukulele co"`). The parts are joined with `|`, which `normalise` can never produce, so `"a b|c"` and `"a|b c"` can't collide. `JobPosting.UNKNOWN`, from guide 02, is what lets the unknown-company rule work: every source uses the same spelling of "the source didn't say".

The test, `src/test/java/com/example/jobagent/job/DedupeKeyTest.java`:

```java
package com.example.jobagent.job;

import org.junit.jupiter.api.Test;

import static org.assertj.core.api.Assertions.assertThat;

class DedupeKeyTest {

    static JobPosting posting(String source, String id, String title, String company, String location) {
        return new JobPosting(source, id, title, company, location, null, "", "", null);
    }

    @Test
    void theSameJobFromTwoSourcesGetsTheSameKey() {
        var adzuna = posting("adzuna", "1", "Senior Java Developer", "Clydeside Health Tech Ltd", "Glasgow");
        var other = posting("jobs.ac.uk", "x", "Senior Java  Developer!", "CLYDESIDE HEALTH TECH LIMITED", "glasgow");

        assertThat(DedupeKey.of(adzuna)).isEqualTo(DedupeKey.of(other))
                .isEqualTo("senior java developer|clydeside health tech|glasgow");
    }

    @Test
    void accentsAreIgnored() {
        assertThat(DedupeKey.normalise("Développeur Java")).isEqualTo("developpeur java");
    }

    @Test
    void anUnknownCompanyNeverMatchesAnotherJob() {
        var one = posting("jobs.ac.uk", "a", "Lecturer in Computing", JobPosting.UNKNOWN, JobPosting.UNKNOWN);
        var two = posting("jobs.ac.uk", "b", "Lecturer in Computing", JobPosting.UNKNOWN, JobPosting.UNKNOWN);

        assertThat(DedupeKey.of(one)).isNotEqualTo(DedupeKey.of(two));
    }
}
```

- **`theSameJobFromTwoSourcesGetsTheSameKey`** proves that case, spacing, punctuation and `Ltd`/`LIMITED` don't matter, and pins the exact key so you can see what one looks like.
- **`accentsAreIgnored`** tests `normalise` directly. It's package-private, so a test in the same package can call it.
- **`anUnknownCompanyNeverMatchesAnotherJob`** is the safety rule from the Concepts section. If anyone "simplifies" `DedupeKey.of`, this is the test that stops them.

Run `DedupeKeyTest` (click the green arrow next to the class name): three green ticks.

### 4. The `Job` entity

A `JobPosting` is what a source returns. A **`Job`** is a row in the `job` table, with the id the model uses:

| Type | What it is | Has our id? |
|---|---|---|
| `JobPosting` (record, guide 02) | An advert as a source returns it, before it is stored | No: only the source's own `sourceId` |
| `Job` (entity, new) | A row in the `job` table | Yes: the id the model uses |
| `Salary` (record, guide 02) | A yearly salary range, used by both | |

Create `job/Job.java`:

```java
package com.example.jobagent.job;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

import java.time.Instant;
import java.time.LocalDate;

/** A job advert the agent has seen. Its id is what the model uses to refer to it. */
@Entity
@Table(name = "job")
public class Job {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String source;
    private String sourceId;
    private String dedupeKey;
    private String title;
    private String company;
    private String location;
    private Integer salaryMin;
    private Integer salaryMax;
    @Column(length = 20000)
    private String description;
    private String url;
    private LocalDate postedOn;
    private Instant firstSeenAt;
    private Instant lastSeenAt;

    protected Job() {
    }

    public Job(JobPosting posting, Instant now) {
        this.source = posting.source();
        this.sourceId = posting.sourceId();
        this.dedupeKey = DedupeKey.of(posting);
        this.firstSeenAt = now;
        refresh(posting, now);
    }

    /** The same advert seen again: take the latest details. */
    public void refresh(JobPosting posting, Instant now) {
        this.title = posting.title();
        this.company = posting.company();
        this.location = posting.location();
        this.salaryMin = posting.salary().min();
        this.salaryMax = posting.salary().max();
        this.description = posting.description();
        this.url = posting.url();
        this.postedOn = posting.postedOn();
        this.lastSeenAt = now;
    }

    public Salary salary() {
        return new Salary(salaryMin, salaryMax);
    }

    public Long getId() { return id; }
    public String getSource() { return source; }
    public String getSourceId() { return sourceId; }
    public String getDedupeKey() { return dedupeKey; }
    public String getTitle() { return title; }
    public String getCompany() { return company; }
    public String getLocation() { return location; }
    public String getDescription() { return description; }
    public String getUrl() { return url; }
    public LocalDate getPostedOn() { return postedOn; }
    public Instant getFirstSeenAt() { return firstSeenAt; }
    public Instant getLastSeenAt() { return lastSeenAt; }
}
```

- **The constructor is the only way to create one**, from a posting and a time. The source, its id and the dedupe key are set once and never change. `protected Job()` exists only because JPA needs a no-argument constructor.
- **`refresh`** copies the latest details from the same advert seen again, and moves `lastSeenAt`. Adverts change: a salary gets added, a closing date moves.
- **There are no setters.** Only `refresh` changes a job, and only the search service calls it.
- **Columns are plain fields; `salary()` returns a `Salary`.** The table has two nullable integers, but code outside the entity uses the type that knows what they mean.
- **No `@Column(name = …)` on most fields.** Spring Boot's naming strategy turns `sourceId` into `source_id` for you. `@Column(length = 20000)` on `description` documents the size; `validate` doesn't compare lengths.

`job/JobRepository.java`:

```java
package com.example.jobagent.job;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface JobRepository extends JpaRepository<Job, Long> {

    Optional<Job> findBySourceAndSourceId(String source, String sourceId);

    Optional<Job> findFirstByDedupeKey(String dedupeKey);
}
```

Spring Data writes both queries from the method names. `findFirstByDedupeKey` uses `First` because the key isn't declared unique in the schema. A method returning `Optional` throws if it finds two rows, and `First` makes sure the lookup never fails that way.

### 5. Tracked jobs

`search_jobs` needs to read your decisions, so the tracking entity comes next. Create the package `com.example.jobagent.tracking`.

`tracking/TrackingStatus.java`:

```java
package com.example.jobagent.tracking;

public enum TrackingStatus {
    /** You approved the agent's proposal to shortlist it. */
    SHORTLISTED,
    /** You turned down the agent's proposal. The agent shouldn't suggest it again. */
    REJECTED
}
```

`tracking/TrackedJob.java`:

```java
package com.example.jobagent.tracking;

import com.example.jobagent.job.Job;
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.OneToOne;
import jakarta.persistence.Table;

import java.time.Instant;

/** A job you have made a decision about. */
@Entity
@Table(name = "tracked_job")
public class TrackedJob {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @OneToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "job_id")
    private Job job;

    @Enumerated(EnumType.STRING)
    private TrackingStatus status;

    private Integer matchScore;
    private String reason;
    @Column(length = 10000)
    private String coverLetter;
    private Instant updatedAt;

    protected TrackedJob() {
    }

    public TrackedJob(Job job, TrackingStatus status, Integer matchScore, String reason, Instant now) {
        this.job = job;
        this.status = status;
        this.matchScore = matchScore;
        this.reason = reason;
        this.updatedAt = now;
    }

    public void attachCoverLetter(String text, Instant now) {
        this.coverLetter = text;
        this.updatedAt = now;
    }

    public Long getId() { return id; }
    public Job getJob() { return job; }
    public TrackingStatus getStatus() { return status; }
    public Integer getMatchScore() { return matchScore; }
    public String getReason() { return reason; }
    public String getCoverLetter() { return coverLetter; }
    public Instant getUpdatedAt() { return updatedAt; }
}
```

- **`@OneToOne(fetch = FetchType.LAZY, optional = false)`** links to the job. `LAZY` means loading a decision doesn't load its job until something asks for it; `optional = false` matches the `NOT NULL` column.
- **`@Enumerated(EnumType.STRING)`** stores `"REJECTED"`, not `1`, so adding a status later can't change the meaning of existing rows.
- **`attachCoverLetter`** is for guide 04's `draft_cover_letter`. Guide 04 also creates these rows; for now the tests do.

`tracking/TrackedJobRepository.java`, with the two methods this guide's steps need:

```java
package com.example.jobagent.tracking;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;
import java.util.Optional;

public interface TrackedJobRepository extends JpaRepository<TrackedJob, Long> {

    Optional<TrackedJob> findByJobId(Long jobId);

    List<TrackedJob> findByJobIdIn(List<Long> jobIds);
}
```

`findByJobIdIn` finds the decisions for a whole page of search results in **one** query (`WHERE job_id IN (…)`), rather than one query per job. `findByJobId` is for guide 04. Spring Data reads `JobId` as "the `id` of the `job` property", so neither method needs any SQL. You'll add two more methods in **Your turn**.

### 6. The search service remembers

Guide 02's `JobSearchService` asked every source, caught failures and applied the hard filters. It now also **merges duplicates** and **stores** what's left. Replace `job/JobSearchService.java`:

```java
package com.example.jobagent.job;

import com.example.jobagent.profile.CandidateProfile;
import com.example.jobagent.profile.ProfileService;
import com.example.jobagent.source.JobSource;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.Clock;
import java.time.Instant;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

/**
 * Searches every enabled source, removes duplicates, applies your hard filters and stores
 * what's left. All deterministic, so none of it is left to the model.
 */
@Service
public class JobSearchService {

    private static final Logger log = LoggerFactory.getLogger(JobSearchService.class);

    private final List<JobSource> sources;
    private final JobRepository jobs;
    private final ProfileService profileService;
    private final Clock clock;

    public JobSearchService(List<JobSource> sources, JobRepository jobs, ProfileService profileService, Clock clock) {
        this.sources = sources;
        this.jobs = jobs;
        this.profileService = profileService;
        this.clock = clock;
    }

    /** What a search found, and which sources couldn't be reached. */
    public record Outcome(List<Job> jobs, List<String> failedSources) {}

    @Transactional
    public Outcome search(List<String> keywords, String location, Integer requestedSalaryMin) {
        CandidateProfile profile = profileService.hardFilters();
        // The model can ask for a higher minimum than yours, never a lower one
        int salaryFloor = Math.max(profile.salaryMin(), requestedSalaryMin == null ? 0 : requestedSalaryMin);
        var query = new JobQuery(keywords,
                location == null || location.isBlank() ? profile.location() : location,
                profile.radiusMiles(),
                salaryFloor);

        // Sources are asked in @Order; the first to list a job wins its duplicates
        Map<String, JobPosting> unique = new LinkedHashMap<>();
        List<String> failed = new ArrayList<>();
        for (JobSource source : sources) {
            if (!source.enabled()) {
                continue;
            }
            try {
                for (JobPosting posting : source.search(query)) {
                    unique.putIfAbsent(DedupeKey.of(posting), posting);
                }
            } catch (RuntimeException e) {
                // One source being down shouldn't stop the search
                log.warn("Job source {} failed: {}", source.name(), e.getMessage());
                failed.add(source.name());
            }
        }

        Instant now = clock.instant();
        List<Job> stored = unique.values().stream()
                .filter(posting -> HardFilters.passes(posting, profile, salaryFloor))
                .map(posting -> store(posting, now))
                .toList();
        return new Outcome(stored, failed);
    }

    /** Insert a new job, or refresh the one we already have (same source id, or the same job from another source). */
    private Job store(JobPosting posting, Instant now) {
        Job job = jobs.findBySourceAndSourceId(posting.source(), posting.sourceId())
                .or(() -> jobs.findFirstByDedupeKey(DedupeKey.of(posting)))
                .orElse(null);
        if (job == null) {
            return jobs.save(new Job(posting, now));
        }
        if (job.getSource().equals(posting.source())) {
            job.refresh(posting, now);
        }
        return job;
    }
}
```

What changed from guide 02:

1. **Two more dependencies**: the `JobRepository` and the `Clock`.
2. **Deduplicate as results arrive.** A `LinkedHashMap` keyed by the dedupe key keeps the first posting for each key (`putIfAbsent` does nothing if the key is already there) and remembers the order they arrived in. `List<JobSource> sources` arrives sorted by `@Order`, so "first" means "highest priority".
3. **Filter, then store.** Hard filters still run on the postings, so a job that breaks your rules never gets a row or an id. What passes is stored.
4. **`Outcome` holds `Job`s now, not `JobPosting`s**, because a stored job has the id the model needs.
5. **`@Transactional`** puts the whole search in one transaction.

`store` handles the three cases a posting can be in:

| Case | Found by | What happens |
|---|---|---|
| A brand new job | Neither lookup | Insert a row. It gets a new id. |
| The same advert, same source, seen again | `findBySourceAndSourceId` | `refresh` it. Same id, latest details. |
| A job already stored from **another** source | `findFirstByDedupeKey` | Return the stored row unchanged. Same id; the source that won first keeps its details. |

The third case matters across searches. On Monday Adzuna finds a job and it becomes id 7. On Tuesday Adzuna is down and only jobs.ac.uk finds it. Without the dedupe lookup it would become id 8, and the model (and in guide 05, your shortlist) would see two copies.

> **Sidebar: why not search the sources in parallel?** The sources are independent, so you could call them at the same time, and with slow APIs that would speed up the search. It's left sequential here because it's simpler to read, test and debug, and with two sources the difference is small. If you add more, look at running each `source.search` in a virtual thread and joining the results. Keep the merge in `@Order` order afterwards, or "who wins a duplicate" stops being predictable.

**Test it against a real database.** The service now stores jobs, so its tests need the tables. Replace `src/test/java/com/example/jobagent/job/JobSearchServiceTest.java`:

```java
package com.example.jobagent.job;

import com.example.jobagent.source.JobSource;
import com.example.jobagent.testing.TestProfiles;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;

import java.time.Clock;
import java.time.Instant;
import java.time.ZoneOffset;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@DataJpaTest
class JobSearchServiceTest {

    static final Instant MONDAY = Instant.parse("2026-11-30T07:00:00Z");
    static final Instant TUESDAY = Instant.parse("2026-12-01T07:00:00Z");

    @Autowired
    JobRepository jobs;

    static JobSource source(String name, JobPosting... postings) {
        JobSource source = mock(JobSource.class);
        when(source.name()).thenReturn(name);
        when(source.enabled()).thenReturn(true);
        when(source.search(any())).thenReturn(List.of(postings));
        return source;
    }

    static JobPosting job(String source, String sourceId, String company, Integer salaryMin, Integer salaryMax) {
        return new JobPosting(source, sourceId, "Java Developer", company, "Glasgow",
                new Salary(salaryMin, salaryMax), "Java Developer at " + company, "https://example.com/" + sourceId, null);
    }

    JobSearchService service(Instant now, JobSource... sources) {
        return new JobSearchService(List.of(sources), jobs,
                TestProfiles.service(TestProfiles.glasgow(45000, true, List.of("recruitment"))),
                Clock.fixed(now, ZoneOffset.UTC));
    }

    @Test
    void buildsTheQueryFromTheProfileAndTheModelsRequest() {
        JobSource source = source("a");

        service(MONDAY, source).search(List.of("java"), null, 50000);
        service(MONDAY, source).search(List.of("java"), "Edinburgh", 10000);

        verify(source).search(new JobQuery(List.of("java"), "Glasgow", 25, 50000));
        verify(source).search(new JobQuery(List.of("java"), "Edinburgh", 25, 45000));
    }

    @Test
    void theSameJobFromTwoSourcesIsStoredOnceAndTheFirstSourceWins() {
        JobSource adzuna = source("adzuna", job("adzuna", "1", "Acme Ltd", 50000, 60000));
        JobSource rss = source("rss", job("rss", "x", "ACME LIMITED", 50000, 60000));

        var outcome = service(MONDAY, adzuna, rss).search(List.of("java"), null, null);

        assertThat(outcome.jobs()).singleElement().extracting(Job::getSource).isEqualTo("adzuna");
        assertThat(jobs.count()).isEqualTo(1);
    }

    @Test
    void hardFiltersRemoveJobsBeforeTheyAreStored() {
        JobSource source = source("a",
                job("a", "1", "Acme", 50000, 60000),
                job("a", "2", "Cheap Co", 30000, 40000),
                job("a", "3", "Big Recruitment", 70000, 80000));

        var outcome = service(MONDAY, source).search(List.of("java"), null, null);

        assertThat(outcome.jobs()).extracting(Job::getCompany).containsExactly("Acme");
        assertThat(jobs.count()).isEqualTo(1);
    }

    @Test
    void oneSourceFailingDoesNotStopTheSearch() {
        JobSource broken = source("adzuna");
        when(broken.search(any())).thenThrow(new IllegalStateException("401 Unauthorized"));
        JobSource working = source("rss", job("rss", "1", "Acme", 50000, 60000));

        var outcome = service(MONDAY, broken, working).search(List.of("java"), null, null);

        assertThat(outcome.jobs()).hasSize(1);
        assertThat(outcome.failedSources()).containsExactly("adzuna");
    }

    @Test
    void disabledSourcesAreNotAsked() {
        JobSource disabled = source("adzuna");
        when(disabled.enabled()).thenReturn(false);

        service(MONDAY, disabled).search(List.of("java"), null, null);

        verify(disabled, never()).search(any());
    }

    @Test
    void searchingAgainKeepsTheSameIdAndRefreshesTheJob() {
        JobSource source = source("a", job("a", "1", "Acme", 50000, 60000));
        long firstId = service(MONDAY, source).search(List.of("java"), null, null).jobs().getFirst().getId();

        Job again = service(TUESDAY, source).search(List.of("java"), null, null).jobs().getFirst();

        assertThat(again.getId()).isEqualTo(firstId);
        assertThat(again.getFirstSeenAt()).isEqualTo(MONDAY);
        assertThat(again.getLastSeenAt()).isEqualTo(TUESDAY);
        assertThat(jobs.count()).isEqualTo(1);
    }

    @Test
    void aDuplicateFoundOnALaterSearchReusesTheStoredJob() {
        JobSource adzuna = source("adzuna", job("adzuna", "1", "Acme Ltd", 50000, 60000));
        long id = service(MONDAY, adzuna).search(List.of("java"), null, null).jobs().getFirst().getId();
        JobSource rss = source("rss", job("rss", "x", "Acme", 50000, 60000));

        Job found = service(TUESDAY, rss).search(List.of("java"), null, null).jobs().getFirst();

        assertThat(found.getId()).isEqualTo(id);
        assertThat(found.getSource()).isEqualTo("adzuna");
        assertThat(jobs.count()).isEqualTo(1);
    }
}
```

**`@DataJpaTest`** starts only the JPA part of the application: the entities, the repositories and an in-memory database, with Flyway's migrations applied. Each test runs in a transaction that's rolled back at the end, so tests can't see each other's rows. The service itself is built by hand, so each test chooses its own sources, profile and clock. (In Spring Boot 4, `@DataJpaTest` lives in `org.springframework.boot.data.jpa.test.autoconfigure`.)

The sources are Mockito mocks, built by `source(...)` as in guide 02. The postings' `source` matches the mock's name, because the service uses it to find a job again. The first four tests are guide 02's, with storage added. The new ones:

- **`theSameJobFromTwoSourcesIsStoredOnceAndTheFirstSourceWins`**: "Acme Ltd" and "ACME LIMITED" are one job, stored once, from the source asked first.
- **`searchingAgainKeepsTheSameIdAndRefreshesTheJob`**: the second search on Tuesday returns the same id, with `firstSeenAt` still Monday. This is the "stable ids" promise. The fixed `Clock` is what lets the test check exact times.
- **`aDuplicateFoundOnALaterSearchReusesTheStoredJob`**: Tuesday's RSS copy of Monday's Adzuna job gets Monday's id, and stays an Adzuna job.

`hardFiltersRemoveJobsBeforeTheyAreStored` now also checks the table: the dropped jobs never got a row.

### 7. Ids for the model, and `get_job_details`

`search_jobs` now returns stored jobs, each with its id, and your decisions. Replace the fields, constructor and records at the top of `tool/SearchJobsTool.java`:

```java
    public record Arguments(@NotBlank String keywords, String location, @Min(0) Integer salaryMin) {}

    /** {@code yourDecision} is null for a job the user hasn't decided about yet. */
    public record JobSummary(long id, String title, String company, String location,
                             String salary, LocalDate postedOn, String snippet, TrackingStatus yourDecision) {}

    public record Result(int matched, List<JobSummary> jobs, List<String> unavailableSources) {}

    private final JobSearchService searchService;
    private final TrackedJobRepository trackedJobs;

    public SearchJobsTool(JobSearchService searchService, TrackedJobRepository trackedJobs) {
        this.searchService = searchService;
        this.trackedJobs = trackedJobs;
    }
```

Tell the model about the ids, `yourDecision` and the new tool:

```java
    @Override
    public String description() {
        return """
                Search job adverts. Returns short summaries with an id for each job. \
                Jobs that break the user's salary minimum or excluded terms are already removed. \
                yourDecision shows jobs the user has already shortlisted or rejected: don't propose those again. \
                unavailableSources lists job sites that couldn't be searched, so the results may be incomplete. \
                Use get_job_details with an id to read a whole advert.""";
    }
```

The parameters schema is unchanged. Replace `execute` and `summarise`:

```java
    @Override
    public Result execute(Arguments args) {
        List<String> keywords = Arrays.stream(args.keywords().split(","))
                .map(String::strip).filter(k -> !k.isEmpty()).toList();

        JobSearchService.Outcome outcome = searchService.search(keywords, args.location(), args.salaryMin());

        List<Job> shown = outcome.jobs().stream().limit(MAX_RESULTS).toList();
        Map<Long, TrackingStatus> decisions = trackedJobs
                .findByJobIdIn(shown.stream().map(Job::getId).toList()).stream()
                .collect(Collectors.toMap(t -> t.getJob().getId(), TrackedJob::getStatus));

        return new Result(outcome.jobs().size(),
                shown.stream().map(job -> summarise(job, decisions.get(job.getId()))).toList(),
                outcome.failedSources());
    }

    static JobSummary summarise(Job job, TrackingStatus decision) {
        String description = job.getDescription() == null ? "" : job.getDescription();
        String snippet = description.length() <= SNIPPET_LENGTH
                ? description
                : description.substring(0, SNIPPET_LENGTH) + "…";
        return new JobSummary(job.getId(), job.getTitle(), job.getCompany(), job.getLocation(),
                job.salary().text(), job.getPostedOn(), snippet, decision);
    }
```

Update the imports: replace `JobPosting` with `Job`, and add `TrackedJob`, `TrackedJobRepository`, `TrackingStatus`, `java.util.Map` and `java.util.stream.Collectors`.

- **Each summary has the job's `id`** from the table, the handle the model will use from now on.
- **Decisions are looked up only for the jobs shown**, in one query, and turned into a map from job id to status. `decisions.get(…)` is `null` for a job with no decision, which is exactly what `yourDecision` should be.
- `t.getJob().getId()` doesn't need to load the job: Hibernate's lazy proxy already knows its own id.

Now the tool the model has been asking for. Create `tool/GetJobDetailsTool.java`:

```java
package com.example.jobagent.tool;

import com.example.jobagent.job.Job;
import com.example.jobagent.job.JobRepository;
import jakarta.validation.constraints.NotNull;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDate;

@Component
public class GetJobDetailsTool implements Tool<GetJobDetailsTool.Arguments> {

    public record Arguments(@NotNull Long jobId) {}

    public record JobDetails(long id, String title, String company, String location, String salary,
                             LocalDate postedOn, String description, String url, String source) {}

    private final JobRepository jobs;

    public GetJobDetailsTool(JobRepository jobs) {
        this.jobs = jobs;
    }

    @Override
    public String name() {
        return "get_job_details";
    }

    @Override
    public String description() {
        return "Read the whole advert for one job, using an id from search_jobs.";
    }

    @Override
    public String parametersSchema() {
        return """
                {
                  "type": "object",
                  "properties": {
                    "jobId": { "type": "integer", "description": "The id from search_jobs" }
                  },
                  "required": ["jobId"]
                }
                """;
    }

    @Override
    public Class<Arguments> argumentsType() {
        return Arguments.class;
    }

    @Override
    @Transactional(readOnly = true)
    public JobDetails execute(Arguments args) {
        Job job = jobs.findById(args.jobId())
                .orElseThrow(() -> new IllegalArgumentException(
                        "No job with id " + args.jobId() + ". Use an id from search_jobs."));
        return new JobDetails(job.getId(), job.getTitle(), job.getCompany(), job.getLocation(),
                job.salary().text(), job.getPostedOn(), job.getDescription(), job.getUrl(), job.getSource());
    }
}
```

- **`Long jobId` with `@NotNull`**, for the reason in guide 02's sidebar: a missing id becomes "jobId must not be null", which a small model can act on.
- **An unknown id throws** with a message that tells the model how to recover. `ToolExecutor` turns it into `{"error": "get_job_details failed: No job with id 99. Use an id from search_jobs."}`. Small models sometimes guess ids.
- **Never hand an entity straight to the model.** The tool's result is turned into JSON, and `Job` has fields the model has no use for (`dedupeKey`, `firstSeenAt`) that would cost tokens on every call. `JobDetails` is the shape you choose to show, with the salary already written as text.
- **`@Transactional(readOnly = true)`** keeps a database session open while the job is read.
- **It doesn't apply the hard filters.** The model only gets ids from `search_jobs`, which already filtered them. A model could still guess an id it never saw, which is one reason guide 04 doesn't let the model act on a job without asking you.

Because it's a `@Component` implementing `Tool`, the registry finds it, and nothing else changes. That's guide 02's extension point working. At start-up the log now says `Registered 2 tools: get_job_details, search_jobs`. Spring finds the beans in class-name order, so `get_job_details` comes first.

Finally, `SearchJobsToolTest`. The tool now needs the database too. Replace `src/test/java/com/example/jobagent/tool/SearchJobsToolTest.java`:

```java
package com.example.jobagent.tool;

import com.example.jobagent.job.Job;
import com.example.jobagent.job.JobPosting;
import com.example.jobagent.job.JobQuery;
import com.example.jobagent.job.JobRepository;
import com.example.jobagent.job.JobSearchService;
import com.example.jobagent.job.Salary;
import com.example.jobagent.source.JobSource;
import com.example.jobagent.testing.TestProfiles;
import com.example.jobagent.tracking.TrackedJob;
import com.example.jobagent.tracking.TrackedJobRepository;
import com.example.jobagent.tracking.TrackingStatus;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;

import java.time.Clock;
import java.time.Instant;
import java.util.List;
import java.util.stream.IntStream;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@DataJpaTest
class SearchJobsToolTest {

    @Autowired
    JobRepository jobs;
    @Autowired
    TrackedJobRepository trackedJobs;

    JobSource source = mock(JobSource.class);

    SearchJobsTool tool() {
        when(source.name()).thenReturn("adzuna");
        when(source.enabled()).thenReturn(true);
        var profile = TestProfiles.service(TestProfiles.glasgow(45000, true, List.of("recruitment")));
        var service = new JobSearchService(List.of(source), jobs, profile, Clock.systemUTC());
        return new SearchJobsTool(service, trackedJobs);
    }

    static JobPosting job(int n) {
        return new JobPosting("adzuna", "id-" + n, "Java Developer " + n, "Company " + n, "Glasgow",
                new Salary(50000, 60000), "Advert " + n, "https://example.com/" + n, null);
    }

    @Test
    void splitsCommaSeparatedKeywords() {
        var tool = tool();
        when(source.search(any())).thenReturn(List.of());

        tool.execute(new SearchJobsTool.Arguments("kotlin, spring boot ,", null, null));

        verify(source).search(new JobQuery(List.of("kotlin", "spring boot"), "Glasgow", 25, 45000));
    }

    @Test
    void showsAtMostTenStoredJobsEachWithAnId() {
        var tool = tool();
        when(source.search(any())).thenReturn(IntStream.rangeClosed(1, 12).mapToObj(SearchJobsToolTest::job).toList());

        var result = tool.execute(new SearchJobsTool.Arguments("java", null, null));

        assertThat(result.matched()).isEqualTo(12);
        assertThat(result.jobs()).hasSize(SearchJobsTool.MAX_RESULTS);
        assertThat(jobs.count()).isEqualTo(12);
        var first = result.jobs().getFirst();
        assertThat(jobs.findById(first.id())).get().extracting(j -> j.getTitle()).isEqualTo(first.title());
        assertThat(result.unavailableSources()).isEmpty();
    }

    @Test
    void tellsTheModelWhichSourcesCouldNotBeSearched() {
        var tool = tool();
        when(source.search(any())).thenThrow(new IllegalStateException("401 Unauthorized"));

        var result = tool.execute(new SearchJobsTool.Arguments("java", null, null));

        assertThat(result.matched()).isZero();
        assertThat(result.unavailableSources()).containsExactly("adzuna");
    }

    @Test
    void showsJobsTheUserHasAlreadyDecidedAbout() {
        var tool = tool();
        when(source.search(any())).thenReturn(List.of(job(1), job(2)));
        var first = tool.execute(new SearchJobsTool.Arguments("java", null, null)).jobs().getFirst();
        trackedJobs.save(new TrackedJob(jobs.findById(first.id()).orElseThrow(),
                TrackingStatus.REJECTED, null, "Too far", Instant.now()));

        var again = tool.execute(new SearchJobsTool.Arguments("java", null, null));

        assertThat(again.jobs()).filteredOn(job -> job.id() == first.id())
                .singleElement().extracting(SearchJobsTool.JobSummary::yourDecision)
                .isEqualTo(TrackingStatus.REJECTED);
        assertThat(again.jobs()).filteredOn(job -> job.id() != first.id())
                .singleElement().extracting(SearchJobsTool.JobSummary::yourDecision)
                .isNull();
    }

    @Test
    void longDescriptionsAreCutToASnippet() {
        var job = jobs.save(new Job(new JobPosting("adzuna", "1", "Java Developer", "Acme", "Glasgow",
                new Salary(50000, 60000), "x".repeat(500), "https://example.com", null), Instant.now()));

        var summary = SearchJobsTool.summarise(job, null);

        assertThat(summary.snippet()).hasSize(SearchJobsTool.SNIPPET_LENGTH + 1).endsWith("…");
        assertThat(summary.salary()).isEqualTo("£50,000 to £60,000");
    }
}
```

The keyword, failure and snippet tests are guide 02's, adapted. What's new:

- **`showsAtMostTenStoredJobsEachWithAnId`**: all twelve jobs are stored, ten are shown, and a summary's `id` finds the same job in the table.
- **`showsJobsTheUserHasAlreadyDecidedAbout`**: after you reject a job, the next search marks it `REJECTED` and leaves the other one `null`. The job's id is the same in both searches, which is why the test can find it again.
- **`longDescriptionsAreCutToASnippet`** saves its job first: a `Job` only gets its id when it's stored.

**If you kept guide 02's Exercise 1 test**, `SearchJobsToolAdzunaTest`, it no longer compiles, because the service and the tool take more arguments. Make it a `@DataJpaTest` too. Add the annotation and two fields:

```java
@DataJpaTest
class SearchJobsToolAdzunaTest {

    @RegisterExtension
    static WireMockExtension adzuna = WireMockExtension.newInstance()
            .options(wireMockConfig().dynamicPort())
            .build();

    @Autowired
    JobRepository jobs;
    @Autowired
    TrackedJobRepository trackedJobs;
```

and build the service and tool with them:

```java
        var service = new JobSearchService(List.of(source), jobs, profile, Clock.systemUTC());
        var tool = new SearchJobsTool(service, trackedJobs);
```

(the new imports are `JobRepository`, `TrackedJobRepository`, `Autowired`, `DataJpaTest` and `java.time.Clock`).

Run all the tests: right-click `src/test/java` → **Run 'All Tests'**, or:

```bash
./mvnw test
```

(In PowerShell, type `.\mvnw test`.) If you did guide 02's exercises, you should have 46: guide 02's 39, plus 3 more in `JobSearchServiceTest` (now 7), 1 more in `SearchJobsToolTest` (now 5) and 3 in `DedupeKeyTest`. The log includes a warning from Flyway that your H2 version is newer than it has been tested with. It's harmless.

### 8. A second source: jobs.ac.uk

[jobs.ac.uk](https://www.jobs.ac.uk) lists university and research jobs, and has offered **RSS feeds** of its searches. You choose the search on their site and get a feed URL; the source fetches that URL. Build it in guide 02's order: look at the real thing, settings, saved data and tests, then code.

**Look at a feed by hand.** Find a feed on jobs.ac.uk, open it in your browser, and check which fields each `<item>` has and what's in them. Also check jobs.ac.uk's terms for using its feeds.

> **Be aware:** when this guide was written, jobs.ac.uk's feeds page was down (the site reported a cyber-security incident), so no real feed could be checked. The sample feed below is **made up**, in standard RSS 2.0 shape. Compare it with a real feed before you rely on the source.

**Settings.** The feed URL is the only setting. Add it to `application.properties`:

```properties
# jobs.ac.uk RSS: paste a feed URL from jobs.ac.uk to switch it on
jobsacuk.feed-url=
```

Blank means "off", like a blank Adzuna key.

**Saved data.** Save this sample feed as `src/test/resources/wiremock/__files/rss/jobs-ac-uk-sample.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- A made-up feed in standard RSS 2.0 shape. Check a real jobs.ac.uk feed before relying on its details. -->
<rss version="2.0">
  <channel>
    <title>jobs.ac.uk - Computer Science</title>
    <link>https://www.jobs.ac.uk</link>
    <description>Latest jobs</description>
    <item>
      <title>Research Software Engineer</title>
      <link>https://www.jobs.ac.uk/job/ABC123/research-software-engineer</link>
      <description>University of the West Coast - Glasgow. Salary: £41,885 to £49,798 per annum. Java and Python research software.</description>
      <pubDate>Fri, 27 Nov 2026 10:00:00 GMT</pubDate>
    </item>
    <item>
      <title>Lecturer in Computing</title>
      <link>https://www.jobs.ac.uk/job/ABC124/lecturer-in-computing</link>
      <description>Teaching software engineering including Java. Salary: Competitive.</description>
      <pubDate>Sat, 28 Nov 2026 09:30:00 GMT</pubDate>
    </item>
    <item>
      <title>Teaching Assistant (Biology)</title>
      <link>https://www.jobs.ac.uk/job/ABC125/teaching-assistant</link>
      <description>£14.50 per hour. Laboratory teaching.</description>
      <pubDate>Sun, 29 Nov 2026 08:00:00 GMT</pubDate>
    </item>
  </channel>
</rss>
```

Notice what an RSS item *doesn't* have: no id, no company field, no location field, no salary field. The employer, the place and the pay are inside the description text, if they're there at all. That decides most of the mapping:

- **The link is both the `sourceId` and the `url`.** RSS has no id you can trust, but each link is unique.
- **The company and location are `JobPosting.UNKNOWN`**, so, by `DedupeKey`'s rule, a jobs.ac.uk job never merges with another job.
- **The salary has to be read out of the text.** `"£41,885 to £49,798 per annum"` and `"£45,000 - £50,000"` are ranges; `"Up to £60,000"` is a single amount, used as both ends; `"Salary: Competitive."` has none; and `"£14.50 per hour"` isn't a yearly salary at all. Anything under £10,000 is treated as unstated, because it must be an hourly or daily rate.
- **`<pubDate>`** is an RFC 1123 date like `Fri, 27 Nov 2026 10:00:00 GMT`.
- **Only items that mention a keyword are kept.** The feed is already a search you chose, so the keywords are the only part of the query it uses.

**The tests.** Create `src/test/java/com/example/jobagent/source/rss/JobsAcUkRssSourceTest.java`:

```java
package com.example.jobagent.source.rss;

import com.example.jobagent.job.JobPosting;
import com.example.jobagent.job.JobQuery;
import com.example.jobagent.job.Salary;
import com.github.tomakehurst.wiremock.junit5.WireMockExtension;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.RegisterExtension;
import org.springframework.web.client.RestClient;

import java.time.LocalDate;
import java.util.List;

import static com.github.tomakehurst.wiremock.client.WireMock.*;
import static com.github.tomakehurst.wiremock.core.WireMockConfiguration.wireMockConfig;
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

class JobsAcUkRssSourceTest {

    @RegisterExtension
    static WireMockExtension feed = WireMockExtension.newInstance()
            .options(wireMockConfig().dynamicPort().usingFilesUnderClasspath("wiremock"))
            .build();

    JobsAcUkRssSource source() {
        feed.stubFor(get("/feed").willReturn(aResponse()
                .withHeader("Content-Type", "application/rss+xml")
                .withBodyFile("rss/jobs-ac-uk-sample.xml")));
        return new JobsAcUkRssSource(RestClient.builder(), feed.baseUrl() + "/feed");
    }

    @Test
    void readsItemsThatMentionAKeyword() {
        List<JobPosting> jobs = source().search(new JobQuery(List.of("java"), "Glasgow", 25, 0));

        assertThat(jobs).extracting(JobPosting::title)
                .containsExactly("Research Software Engineer", "Lecturer in Computing");
        JobPosting first = jobs.getFirst();
        assertThat(first.sourceId()).isEqualTo("https://www.jobs.ac.uk/job/ABC123/research-software-engineer");
        assertThat(first.salary()).isEqualTo(new Salary(41885, 49798));
        assertThat(first.postedOn()).isEqualTo(LocalDate.of(2026, 11, 27));
    }

    @Test
    void salariesThatArentYearlyAmountsAreUnstated() {
        assertThat(SalaryText.parse("Salary: Competitive.")).isEqualTo(Salary.UNSTATED);
        assertThat(SalaryText.parse("£14.50 per hour")).isEqualTo(Salary.UNSTATED);
        assertThat(SalaryText.parse("Up to £60,000")).isEqualTo(new Salary(60000, 60000));
        assertThat(SalaryText.parse("£45,000 - £50,000")).isEqualTo(new Salary(45000, 50000));
    }

    @Test
    void refusesFeedsWithADoctype() {
        // A DOCTYPE is how an XXE attack smuggles in other files; RSS never needs one
        String evil = """
                <?xml version="1.0"?>
                <!DOCTYPE rss [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>
                <rss><channel><item><title>&xxe;</title></item></channel></rss>""";

        assertThatThrownBy(() -> source().parse(evil.getBytes()))
                .hasMessageStartingWith("Could not read the RSS feed");
    }

    @Test
    void isOnlyEnabledWithAFeedUrl() {
        assertThat(new JobsAcUkRssSource(RestClient.builder(), "").enabled()).isFalse();
    }
}
```

- **`readsItemsThatMentionAKeyword`**: a search for `java` returns the first two items (the biology job doesn't mention Java), with the link as `sourceId`, the salary read from the text, and the date.
- **`salariesThatArentYearlyAmountsAreUnstated`** tests the salary rules one by one.
- **`refusesFeedsWithADoctype`** feeds the parser the XXE document from the Concepts section. Notice that it doesn't need to check the password file wasn't read: the parser stops at the DOCTYPE, before any entity is defined.
- **The test is in the same package as the source**, which is what lets it call the package-private `parse` and `SalaryText` directly.

The test won't compile until the next two classes exist. That's expected.

**The salary parser.** `source/rss/SalaryText.java`:

```java
package com.example.jobagent.source.rss;

import com.example.jobagent.job.Salary;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

/** Pulls a yearly salary out of free text like "£41,885 to £49,798 per annum". */
final class SalaryText {

    private static final Pattern RANGE = Pattern.compile(
            "£\\s?([\\d,]+)(?:\\.\\d{2})?\\s*(?:-|–|to)\\s*£\\s?([\\d,]+)");
    private static final Pattern SINGLE = Pattern.compile("£\\s?([\\d,]+)(?:\\.\\d{2})?");
    /** Below this it's an hourly or daily rate, not a yearly salary. */
    private static final int SMALLEST_YEARLY = 10_000;

    private SalaryText() {
    }

    static Salary parse(String text) {
        if (text == null) {
            return Salary.UNSTATED;
        }
        Matcher range = RANGE.matcher(text);
        if (range.find()) {
            return yearly(amount(range.group(1)), amount(range.group(2)));
        }
        Matcher single = SINGLE.matcher(text);
        if (single.find()) {
            int amount = amount(single.group(1));
            return yearly(amount, amount);
        }
        return Salary.UNSTATED;
    }

    private static Salary yearly(int min, int max) {
        return min < SMALLEST_YEARLY ? Salary.UNSTATED : new Salary(min, max);
    }

    private static int amount(String digits) {
        return Integer.parseInt(digits.replace(",", ""));
    }
}
```

- **Two regular expressions**: a range is tried first, then a single amount. `£\s?([\d,]+)` captures `41,885`, and the commas are stripped before `Integer.parseInt`.
- **`(?:\.\d{2})?`** lets an amount have pence, so `£14.50` is read as 14, and then dropped as too small to be yearly.
- **`(?:-|–|to)`** accepts a hyphen, an en dash or "to" between the two ends.
- **`find()`** looks for the pattern anywhere in the text, so the salary can be in the middle of a sentence.
- **The class is package-private**: only the RSS source needs it.

**The source.** `source/rss/JobsAcUkRssSource.java`:

```java
package com.example.jobagent.source.rss;

import com.example.jobagent.job.JobPosting;
import com.example.jobagent.job.JobQuery;
import com.example.jobagent.source.JobSource;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.core.annotation.Order;
import org.springframework.http.client.JdkClientHttpRequestFactory;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.NodeList;
import org.xml.sax.SAXException;

import javax.xml.XMLConstants;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.time.Duration;
import java.time.LocalDate;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;

/**
 * Jobs from a jobs.ac.uk RSS feed. The feed is already a search (you choose it on their site),
 * so the query is only used to narrow it down by keyword.
 */
@Component
@Order(2)
public class JobsAcUkRssSource implements JobSource {

    private static final Duration TIMEOUT = Duration.ofSeconds(10);

    private final RestClient restClient;
    private final String feedUrl;

    public JobsAcUkRssSource(RestClient.Builder builder, @Value("${jobsacuk.feed-url:}") String feedUrl) {
        // The same HTTP/1.1 and timeouts as the Adzuna source
        var requestFactory = new JdkClientHttpRequestFactory(HttpClient.newBuilder()
                .version(HttpClient.Version.HTTP_1_1)
                .connectTimeout(TIMEOUT)
                .build());
        requestFactory.setReadTimeout(TIMEOUT);
        this.restClient = builder.requestFactory(requestFactory).build();
        this.feedUrl = feedUrl;
    }

    @Override
    public String name() {
        return "jobs.ac.uk";
    }

    @Override
    public boolean enabled() {
        return feedUrl != null && !feedUrl.isBlank();
    }

    @Override
    public List<JobPosting> search(JobQuery query) {
        byte[] xml = restClient.get().uri(URI.create(feedUrl)).retrieve().body(byte[].class);
        if (xml == null) {
            return List.of();
        }
        return parse(xml).stream()
                .filter(job -> query.keywords().stream().anyMatch(k -> mentions(job, k)))
                .toList();
    }

    List<JobPosting> parse(byte[] xml) {
        NodeList items = readXml(xml).getElementsByTagName("item");
        List<JobPosting> jobs = new ArrayList<>();
        for (int i = 0; i < items.getLength(); i++) {
            Element item = (Element) items.item(i);
            String link = text(item, "link");
            String description = text(item, "description");
            jobs.add(new JobPosting(
                    name(),
                    link,                  // RSS has no id we can trust, but the link is unique
                    text(item, "title"),
                    JobPosting.UNKNOWN,    // the employer and place are inside the description, not fields
                    JobPosting.UNKNOWN,
                    SalaryText.parse(description),
                    description,
                    link,
                    date(text(item, "pubDate"))));
        }
        return jobs;
    }

    private static Document readXml(byte[] xml) {
        try {
            var factory = DocumentBuilderFactory.newInstance();
            // Never let a feed make the parser fetch other files or URLs (XXE)
            factory.setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true);
            factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
            return factory.newDocumentBuilder().parse(new ByteArrayInputStream(xml));
        } catch (ParserConfigurationException | SAXException | IOException e) {
            throw new IllegalStateException("Could not read the RSS feed: " + e.getMessage(), e);
        }
    }

    private static String text(Element item, String tag) {
        NodeList nodes = item.getElementsByTagName(tag);
        return nodes.getLength() == 0 ? "" : nodes.item(0).getTextContent().strip();
    }

    private static LocalDate date(String rfc1123) {
        try {
            return ZonedDateTime.parse(rfc1123, DateTimeFormatter.RFC_1123_DATE_TIME).toLocalDate();
        } catch (DateTimeParseException e) {
            return null;
        }
    }

    private static boolean mentions(JobPosting job, String keyword) {
        String k = keyword.toLowerCase(Locale.ROOT);
        return job.title().toLowerCase(Locale.ROOT).contains(k)
                || job.description().toLowerCase(Locale.ROOT).contains(k);
    }
}
```

- **`@Order(2)`**: asked after Adzuna, so Adzuna wins any duplicate.
- **The feed is fetched as bytes**, so the XML parser can read the encoding from the file itself, and with the same timeouts as Adzuna.
- **`URI.create(feedUrl)`** passes the URL exactly as configured. Given a `String`, `RestClient` would treat it as a URI template, in which `{` and `}` have a special meaning.
- **The two `setFeature` lines are the XXE defence.** `FEATURE_SECURE_PROCESSING` turns on the JDK's limits, and `disallow-doctype-decl` makes `parse` throw a `SAXException` as soon as it sees `<!DOCTYPE`. Every way parsing can fail becomes one `IllegalStateException` with a clear message, which `JobSearchService` catches like any source failure.
- **`getElementsByTagName("item")`** finds every item, wherever it is in the document. `text` returns `""` for a missing tag, so a sparse item doesn't cause a `NullPointerException`.
- **A bad date becomes `null`** rather than failing the whole feed: one odd item shouldn't lose you the rest.

Run `JobsAcUkRssSourceTest`: four green ticks. The output also has a line like `[Fatal Error] :2:10: DOCTYPE is disallowed …`. That's the JDK's XML parser printing the error it's about to throw. The test expects it, and passes.

`JobSearchService` didn't change, and neither did `search_jobs`. The new `@Component` joins the `List<JobSource>` on the next start, in `@Order` position 2. That's the point of the interface you wrote in guide 02.

### 9. Run it

Set the Adzuna environment variables in your run configuration, as in guide 02. To try jobs.ac.uk too, paste a real feed URL into `jobsacuk.feed-url` (or pass `--jobsacuk.feed-url=…` as a program argument).

Make sure Ollama is running, start the console, and ask something like "find me Java jobs in Glasgow". Watch the log. You should see Flyway create the tables on the first run:

```
Migrating schema "PUBLIC" to version "1 - jobs"
Successfully applied 1 migration to schema "PUBLIC", now at version v1
```

The reply will be something like this (your jobs, wording and ids will differ: these are real adverts, and nobody has captured a real run for this guide):

```
> find me Java jobs in Glasgow
I found 14 jobs. The closest matches to what you're after:
1. Senior Java Developer at ... (£55,000 to £65,000), id 3 ...
```

Ask "tell me more about 3". The model calls `get_job_details` with id 3, and the job comes back from the database. Search again and the same adverts keep the same ids. Adzuna's `description` is only a snippet, cut at 500 characters, so `get_job_details` returns that snippet (about 300 characters more than `search_jobs` showed) plus the `url` of the full advert. That's a real limit of this source, worth knowing when you judge the agent's "why this job" reasons.

**Look at the database.** Quit the console, then run the app *without* the console arguments, so the web server starts. Open `http://localhost:8080/h2-console`, set the JDBC URL to `jdbc:h2:file:./data/jobagent`, user `sa`, no password, and run:

```sql
SELECT id, source, title, company, salary_min, salary_max FROM job ORDER BY id;
```

Each advert has one row, whichever source found it first. (Only one copy of the app can have the H2 file open at a time, so stop the web app before starting the console again.)

---

## Your turn

### Exercise 1: a Reed.co.uk source

[Reed.co.uk](https://www.reed.co.uk) is one of the UK's largest job boards, and has a **Jobseeker API**. Add it as a third source, in guide 02's order: try it by hand, settings, saved response and tests, then code.

Here's what its documentation ([reed.co.uk/developers/jobseeker](https://www.reed.co.uk/developers/jobseeker)) says, when this guide was written:

- **The key:** register on that page for an API key.
- **Authentication:** send the key as the **username** of HTTP Basic authentication, with an **empty password**.
- **Search:** `GET https://www.reed.co.uk/api/1.0/search`, with query parameters including `keywords`, `locationName`, `distanceFromLocation` (**in miles**, unlike Adzuna), `minimumSalary` and `resultsToTake` (at most 100).

The documentation doesn't show the response JSON: only a list of what's in it (job id, employer name, job title, description, location name, minimum and maximum salary). So **step 1 is essential here**. Make a real search call, and save the response.

Build `source/reed/ReedJobSource.java`, a `JobSource` that:

- is called `"reed"`, is asked third (`@Order(3)`), and is enabled only when `reed.api-key` isn't blank;
- reads its settings (`reed.base-url`, `reed.api-key`, `reed.timeout`) through a `ReedProperties` record, with the key from an environment variable, `REED_API_KEY`, as Adzuna's is;
- sends the query's keywords, location, radius (as miles) and salary floor, and asks for 20 results;
- maps each result to a `JobPosting`, with `UNKNOWN` for a missing employer or location;
- treats a salary under £10,000 as unstated, as the RSS source does, because job boards also carry daily and hourly rates.

Then write `ReedJobSourceTest` with WireMock: one test that checks the request (including the Basic auth header), one for the mapping, one for a day rate, and one for `enabled()`. Remember to switch Reed off in `application-test.yml`, as you did for Adzuna.

<details>
<summary>Hint: Basic auth with RestClient</summary>

Set it once on the builder, so every request carries it:

```java
.defaultHeaders(headers -> headers.setBasicAuth(apiKey, ""))
```

In WireMock, `.withBasicAuth(new BasicCredentials("my-key", ""))` on a `getRequestedFor(...)` checks the header was sent.

</details>

<details>
<summary>Solution</summary>

The saved response below is what Reed's search returned in the shape commonly seen when this guide was written, **with made-up values**. It couldn't be checked against a live call while the guide was written. Compare the field names with your own saved response, and change `ReedResponse` if they differ.

`src/test/resources/wiremock/__files/reed/search-java-glasgow.json`:

```json
{
  "results": [
    {
      "jobId": 54000001,
      "employerId": 610001,
      "employerName": "Clydeside Health Tech",
      "employerProfileId": null,
      "employerProfileName": null,
      "jobTitle": "Senior Java Developer",
      "locationName": "Glasgow",
      "minimumSalary": 55000.00,
      "maximumSalary": 65000.00,
      "currency": "GBP",
      "expirationDate": "08/01/2027",
      "date": "27/11/2026",
      "jobDescription": " We're looking for a senior Java developer to join our Glasgow team working on Spring Boot services... ",
      "applications": 12,
      "jobUrl": "https://www.reed.co.uk/jobs/senior-java-developer/54000001"
    },
    {
      "jobId": 54000002,
      "employerId": 610002,
      "employerName": "Glasgow Contracts Ltd",
      "jobTitle": "Java Developer (Contract)",
      "locationName": "Glasgow",
      "minimumSalary": 450.00,
      "maximumSalary": 500.00,
      "currency": "GBP",
      "date": "28/11/2026",
      "jobDescription": " Six-month contract, outside IR35, £450 to £500 per day... ",
      "applications": 3,
      "jobUrl": "https://www.reed.co.uk/jobs/java-developer-contract/54000002"
    },
    {
      "jobId": 54000003,
      "employerId": 610003,
      "employerName": "Merchant City Software",
      "jobTitle": "Java Engineer",
      "locationName": "Glasgow",
      "minimumSalary": null,
      "maximumSalary": null,
      "date": "29/11/2026",
      "jobDescription": " Competitive salary. Java and Kotlin services... ",
      "applications": 0,
      "jobUrl": "https://www.reed.co.uk/jobs/java-engineer/54000003"
    }
  ],
  "ambiguousLocations": [],
  "totalResults": 3
}
```

Settings, at the end of `application.properties`:

```properties
# Reed.co.uk: off unless REED_API_KEY is set
reed.base-url=https://www.reed.co.uk/api/1.0
reed.api-key=${REED_API_KEY:}
reed.timeout=10s
```

and in `application-test.yml`, below the `adzuna` section:

```yaml
reed:
  base-url: http://localhost:1
  api-key: ""
```

`source/reed/ReedProperties.java`:

```java
package com.example.jobagent.source.reed;

import org.springframework.boot.context.properties.ConfigurationProperties;

import java.time.Duration;

/** Get an API key from https://www.reed.co.uk/developers/jobseeker. Leave it blank to switch Reed off. */
@ConfigurationProperties("reed")
public record ReedProperties(String baseUrl, String apiKey, Duration timeout) {

    public boolean configured() {
        return apiKey != null && !apiKey.isBlank();
    }
}
```

`source/reed/ReedResponse.java`:

```java
package com.example.jobagent.source.reed;

import java.math.BigDecimal;
import java.util.List;

/** The parts of Reed's search response we use. Check the names against your own saved response. */
record ReedResponse(List<Result> results) {

    record Result(
            Long jobId,
            String employerName,
            String jobTitle,
            String locationName,
            BigDecimal minimumSalary,
            BigDecimal maximumSalary,
            String date,
            String jobDescription,
            String jobUrl) {
    }
}
```

Reed's names are already camelCase, so no `@JsonProperty` is needed.

`source/reed/ReedJobSource.java`:

```java
package com.example.jobagent.source.reed;

import com.example.jobagent.job.JobPosting;
import com.example.jobagent.job.JobQuery;
import com.example.jobagent.job.Salary;
import com.example.jobagent.source.JobSource;
import org.springframework.core.annotation.Order;
import org.springframework.http.MediaType;
import org.springframework.http.client.JdkClientHttpRequestFactory;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

import java.math.BigDecimal;
import java.net.http.HttpClient;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.List;

/** UK job adverts from the Reed.co.uk Jobseeker API. See https://www.reed.co.uk/developers/jobseeker */
@Component
@Order(3)
public class ReedJobSource implements JobSource {

    static final int RESULTS_TO_TAKE = 20;
    /** Below this it's an hourly or daily rate, not a yearly salary. */
    private static final int SMALLEST_YEARLY = 10_000;
    private static final DateTimeFormatter REED_DATE = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    private final RestClient restClient;
    private final ReedProperties properties;

    public ReedJobSource(RestClient.Builder builder, ReedProperties properties) {
        this.properties = properties;
        var requestFactory = new JdkClientHttpRequestFactory(HttpClient.newBuilder()
                .version(HttpClient.Version.HTTP_1_1)
                .connectTimeout(properties.timeout())
                .build());
        requestFactory.setReadTimeout(properties.timeout());
        this.restClient = builder
                .baseUrl(properties.baseUrl())
                .requestFactory(requestFactory)
                // Reed wants the key as the Basic auth username, with an empty password
                .defaultHeaders(headers -> headers.setBasicAuth(properties.apiKey() == null ? "" : properties.apiKey(), ""))
                .build();
    }

    @Override
    public String name() {
        return "reed";
    }

    @Override
    public boolean enabled() {
        return properties.configured();
    }

    @Override
    public List<JobPosting> search(JobQuery query) {
        ReedResponse response = restClient.get()
                .uri(uri -> uri.path("/search")
                        .queryParam("keywords", String.join(" ", query.keywords()))
                        .queryParam("locationName", query.location())
                        .queryParam("distanceFromLocation", query.radiusMiles())   // Reed takes miles
                        .queryParam("minimumSalary", query.salaryFloor())
                        .queryParam("resultsToTake", RESULTS_TO_TAKE)
                        .build())
                .accept(MediaType.APPLICATION_JSON)
                .retrieve()
                .body(ReedResponse.class);

        if (response == null || response.results() == null) {
            return List.of();
        }
        return response.results().stream().map(this::toPosting).toList();
    }

    private JobPosting toPosting(ReedResponse.Result r) {
        return new JobPosting(
                name(),
                String.valueOf(r.jobId()),
                r.jobTitle(),
                r.employerName() == null ? JobPosting.UNKNOWN : r.employerName(),
                r.locationName() == null ? JobPosting.UNKNOWN : r.locationName(),
                salary(r),
                r.jobDescription(),
                r.jobUrl(),
                date(r.date()));
    }

    /** Reed gives the advert's own figures, which can be hourly or daily. Only a yearly amount counts. */
    private static Salary salary(ReedResponse.Result r) {
        Integer min = pounds(r.minimumSalary());
        Integer max = pounds(r.maximumSalary());
        Integer top = max != null ? max : min;
        if (top == null || top < SMALLEST_YEARLY) {
            return Salary.UNSTATED;
        }
        return new Salary(min, max);
    }

    private static Integer pounds(BigDecimal amount) {
        return amount == null ? null : amount.intValue();
    }

    private static LocalDate date(String text) {
        try {
            return text == null ? null : LocalDate.parse(text, REED_DATE);
        } catch (DateTimeParseException e) {
            return null;
        }
    }
}
```

It's `AdzunaJobSource`'s shape, which is the point: once you've built one adapter, the next is mostly the parts that are different. Here those are the Basic auth header, miles instead of kilometres, a numeric `jobId` turned into a `String`, a `dd/MM/yyyy` date, and the day-rate rule. The key is never logged or put in the URL; Basic auth sends it in a header.

`src/test/java/com/example/jobagent/source/reed/ReedJobSourceTest.java`:

```java
package com.example.jobagent.source.reed;

import com.example.jobagent.job.JobPosting;
import com.example.jobagent.job.JobQuery;
import com.example.jobagent.job.Salary;
import com.github.tomakehurst.wiremock.client.BasicCredentials;
import com.github.tomakehurst.wiremock.junit5.WireMockExtension;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.RegisterExtension;
import org.springframework.web.client.RestClient;

import java.time.Duration;
import java.time.LocalDate;
import java.util.List;

import static com.github.tomakehurst.wiremock.client.WireMock.*;
import static com.github.tomakehurst.wiremock.core.WireMockConfiguration.wireMockConfig;
import static org.assertj.core.api.Assertions.assertThat;

class ReedJobSourceTest {

    @RegisterExtension
    static WireMockExtension reed = WireMockExtension.newInstance()
            .options(wireMockConfig().dynamicPort().usingFilesUnderClasspath("wiremock"))
            .build();

    static final JobQuery QUERY = new JobQuery(List.of("java", "spring"), "Glasgow", 25, 45000);

    ReedJobSource source(String apiKey) {
        return new ReedJobSource(RestClient.builder(), new ReedProperties(reed.baseUrl(), apiKey, Duration.ofSeconds(2)));
    }

    List<JobPosting> search() {
        reed.stubFor(get(urlPathEqualTo("/search"))
                .willReturn(aResponse().withHeader("Content-Type", "application/json")
                        .withBodyFile("reed/search-java-glasgow.json")));
        return source("my-key").search(QUERY);
    }

    @Test
    void sendsTheKeyAndTheQueryAsReedExpectsThem() {
        search();

        reed.verify(getRequestedFor(urlPathEqualTo("/search"))
                .withBasicAuth(new BasicCredentials("my-key", ""))
                .withQueryParam("keywords", equalTo("java spring"))
                .withQueryParam("locationName", equalTo("Glasgow"))
                .withQueryParam("distanceFromLocation", equalTo("25"))   // miles, unlike Adzuna
                .withQueryParam("minimumSalary", equalTo("45000")));
    }

    @Test
    void turnsResultsIntoPostings() {
        assertThat(search().getFirst()).isEqualTo(new JobPosting(
                "reed", "54000001", "Senior Java Developer", "Clydeside Health Tech", "Glasgow",
                new Salary(55000, 65000),
                " We're looking for a senior Java developer to join our Glasgow team working on Spring Boot services... ",
                "https://www.reed.co.uk/jobs/senior-java-developer/54000001",
                LocalDate.of(2026, 11, 27)));
    }

    @Test
    void aDayRateOrNoSalaryIsUnstated() {
        List<JobPosting> postings = search();

        assertThat(postings.get(1).salary()).isEqualTo(Salary.UNSTATED);
        assertThat(postings.get(2).salary()).isEqualTo(Salary.UNSTATED);
    }

    @Test
    void isOnlyEnabledWithAKey() {
        assertThat(source("my-key").enabled()).isTrue();
        assertThat(source("").enabled()).isFalse();
        assertThat(source(null).enabled()).isFalse();
    }
}
```

Set `REED_API_KEY` where you run the app, and Reed joins the search as the third source. `JobSearchService` and `search_jobs` don't change.

Notice that `Clydeside Health Tech`'s Senior Java Developer, in Glasgow, has the same dedupe key here as on Adzuna. If both sources return it, it's stored once, as Adzuna's.

You can keep the Reed source or remove it. Guide 04 doesn't depend on it.

</details>

### Exercise 2: the `list_tracked_jobs` tool

`yourDecision` covers jobs that turn up in a search. The model also needs a way to answer "what have I shortlisted so far?", and to check past decisions before proposing anything. Write `tool/ListTrackedJobsTool.java`, a `Tool` that:

- is called `list_tracked_jobs`;
- takes one optional argument, `status`, which is `SHORTLISTED` or `REJECTED` (use a JSON Schema `enum`); without it, it lists everything;
- lists newest first (by `updatedAt`);
- returns, for each job, its id, title and company, the status, the match score, the reason, and **whether** there's a cover letter (not the letter itself: that would fill the model's context with text it doesn't need here).

You'll need two more methods on `TrackedJobRepository`. Each result needs its job's title and company, and `job` is a lazy association, so make sure the jobs are loaded in the same query, rather than one extra query per row.

Write a `@DataJpaTest` with one test that saves three tracked jobs with different `updatedAt` times, then checks the order with no filter, and the result with `REJECTED`.

Nothing creates tracked jobs yet, so in the console this tool returns an empty list until guide 04.

<details>
<summary>Hint</summary>

Spring Data can derive both queries from their names: `findAllByOrderByUpdatedAtDesc()` and `findByStatusOrderByUpdatedAtDesc(TrackingStatus status)`. Annotate each with `@EntityGraph(attributePaths = "job")` to fetch the job in the same query.

</details>

<details>
<summary>Solution</summary>

Add to `TrackedJobRepository` (above the two existing methods) and import `org.springframework.data.jpa.repository.EntityGraph`:

```java
    @EntityGraph(attributePaths = "job")
    List<TrackedJob> findAllByOrderByUpdatedAtDesc();

    @EntityGraph(attributePaths = "job")
    List<TrackedJob> findByStatusOrderByUpdatedAtDesc(TrackingStatus status);
```

**`@EntityGraph`** tells Spring Data to fetch `job` with a join in the same query. Without it, reading `getJob().getTitle()` for each of 20 tracked jobs would run 21 queries (the "N+1 problem").

`tool/ListTrackedJobsTool.java`:

```java
package com.example.jobagent.tool;

import com.example.jobagent.tracking.TrackedJob;
import com.example.jobagent.tracking.TrackedJobRepository;
import com.example.jobagent.tracking.TrackingStatus;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Component
public class ListTrackedJobsTool implements Tool<ListTrackedJobsTool.Arguments> {

    public record Arguments(TrackingStatus status) {}

    public record TrackedJobView(long jobId, String title, String company, TrackingStatus status,
                                 Integer matchScore, String reason, boolean hasCoverLetter) {}

    private final TrackedJobRepository trackedJobs;

    public ListTrackedJobsTool(TrackedJobRepository trackedJobs) {
        this.trackedJobs = trackedJobs;
    }

    @Override
    public String name() {
        return "list_tracked_jobs";
    }

    @Override
    public String description() {
        return "List the jobs the user has already shortlisted or rejected, newest first.";
    }

    @Override
    public String parametersSchema() {
        return """
                {
                  "type": "object",
                  "properties": {
                    "status": {
                      "type": "string",
                      "enum": ["SHORTLISTED", "REJECTED"],
                      "description": "Only list jobs with this status. Leave out to list all."
                    }
                  }
                }
                """;
    }

    @Override
    public Class<Arguments> argumentsType() {
        return Arguments.class;
    }

    @Override
    @Transactional(readOnly = true)
    public List<TrackedJobView> execute(Arguments args) {
        List<TrackedJob> tracked = args.status() == null
                ? trackedJobs.findAllByOrderByUpdatedAtDesc()
                : trackedJobs.findByStatusOrderByUpdatedAtDesc(args.status());
        return tracked.stream()
                .map(t -> new TrackedJobView(t.getJob().getId(), t.getJob().getTitle(), t.getJob().getCompany(),
                        t.getStatus(), t.getMatchScore(), t.getReason(), t.getCoverLetter() != null))
                .toList();
    }
}
```

- **The `enum` in the schema** tells the model the only two values it may send. If it sends something else anyway, Jackson can't turn it into a `TrackingStatus`, and guide 02's `ToolExecutor` sends the model an "invalid arguments" error to correct.
- **`status` isn't `required`**, and the record component is a nullable `TrackingStatus`, so leaving it out means "all".
- **`@Transactional(readOnly = true)`** keeps a session open while the views are built. With `open-in-view=false`, touching a lazy association outside a transaction throws `LazyInitializationException`; the entity graph means it isn't needed here, but the annotation keeps the method safe if someone removes it.
- **`TrackedJobView`**, not the entity, is what the model gets, for the same reasons as `JobDetails`.

`src/test/java/com/example/jobagent/tool/ListTrackedJobsToolTest.java`:

```java
package com.example.jobagent.tool;

import com.example.jobagent.job.Job;
import com.example.jobagent.job.JobPosting;
import com.example.jobagent.job.JobRepository;
import com.example.jobagent.job.Salary;
import com.example.jobagent.tracking.TrackedJob;
import com.example.jobagent.tracking.TrackedJobRepository;
import com.example.jobagent.tracking.TrackingStatus;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;

import java.time.Instant;

import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest
class ListTrackedJobsToolTest {

    @Autowired
    JobRepository jobs;
    @Autowired
    TrackedJobRepository trackedJobs;

    Job job(String id, String title) {
        return jobs.save(new Job(new JobPosting("test", id, title, "Acme", "Glasgow",
                new Salary(50000, 60000), "", "https://example.com", null), Instant.now()));
    }

    @Test
    void listsNewestFirstAndCanFilterByStatus() {
        trackedJobs.save(new TrackedJob(job("1", "Old shortlist"), TrackingStatus.SHORTLISTED, 80, "Good fit",
                Instant.parse("2026-11-01T00:00:00Z")));
        trackedJobs.save(new TrackedJob(job("2", "Rejected"), TrackingStatus.REJECTED, null, "Too far",
                Instant.parse("2026-11-02T00:00:00Z")));
        trackedJobs.save(new TrackedJob(job("3", "New shortlist"), TrackingStatus.SHORTLISTED, 90, "Great",
                Instant.parse("2026-11-03T00:00:00Z")));
        var tool = new ListTrackedJobsTool(trackedJobs);

        assertThat(tool.execute(new ListTrackedJobsTool.Arguments(null)))
                .extracting(ListTrackedJobsTool.TrackedJobView::title)
                .containsExactly("New shortlist", "Rejected", "Old shortlist");
        assertThat(tool.execute(new ListTrackedJobsTool.Arguments(TrackingStatus.REJECTED)))
                .singleElement().satisfies(view -> {
                    assertThat(view.reason()).isEqualTo("Too far");
                    assertThat(view.hasCoverLetter()).isFalse();
                });
    }
}
```

The three jobs have different `updatedAt` times, and the unfiltered call must return them newest first. The filtered call checks that only the rejected job comes back, and that its fields are copied over, including `hasCoverLetter` being `false`.

Restart the app and the log shows `Registered 3 tools: get_job_details, list_tracked_jobs, search_jobs`.

</details>

---

## Checkpoint

```bash
./mvnw test
```

```
[INFO] Tests run: 55, Failures: 0, Errors: 0, Skipped: 0
```

That's 50 from the steps, plus 5 from the exercises: 4 in `ReedJobSourceTest` and 1 in `ListTrackedJobsToolTest`. The steps' 50 are guide 02's 39 (with its exercises), plus 3 in `DedupeKeyTest`, 3 more in `JobSearchServiceTest` (now 7), 1 more in `SearchJobsToolTest` (now 5) and 4 in `JobsAcUkRssSourceTest`. The evals from guide 02 are still excluded from `./mvnw test`.

With an Adzuna key set, `search_jobs` returns real UK adverts, merged with any other source you switch on, filtered by your profile in Java, and stored in `./data/jobagent.mv.db`, with ids that stay the same across searches and restarts. `get_job_details` reads any of them back.

New files since guide 02:

```
src/main/java/com/example/jobagent/
├── ClockConfig.java
├── job/
│   ├── DedupeKey.java
│   ├── Job.java
│   └── JobRepository.java
├── source/
│   ├── reed/
│   │   ├── ReedJobSource.java
│   │   ├── ReedProperties.java
│   │   └── ReedResponse.java
│   └── rss/
│       ├── JobsAcUkRssSource.java
│       └── SalaryText.java
├── tool/
│   ├── GetJobDetailsTool.java
│   └── ListTrackedJobsTool.java
└── tracking/
    ├── TrackedJob.java
    ├── TrackedJobRepository.java
    └── TrackingStatus.java
src/main/resources/db/migration/
└── V1__jobs.sql
src/test/java/com/example/jobagent/
├── job/DedupeKeyTest.java
├── source/
│   ├── reed/ReedJobSourceTest.java
│   └── rss/JobsAcUkRssSourceTest.java
└── tool/
    └── ListTrackedJobsToolTest.java
src/test/resources/wiremock/__files/
├── reed/search-java-glasgow.json
└── rss/jobs-ac-uk-sample.xml
```

Modified: `pom.xml` (JPA, Flyway, H2 and their test starters), `application.properties` (database, jobs.ac.uk and Reed), `application-test.yml` (in-memory database, Reed off), `job/JobSearchService.java` (deduplicates and stores), `tool/SearchJobsTool.java` (ids and `yourDecision`), `job/JobSearchServiceTest.java` and `tool/SearchJobsToolTest.java` (now `@DataJpaTest`), and `tool/SearchJobsToolAdzunaTest.java` if you kept it.

Nothing was deleted. Everything guide 02 built is still here, doing the same job.

---

## Common errors

**`Not found in blob store`** (from WireMock, with a `404` in the test)
WireMock couldn't find the body file. Body files must be in a folder called `__files` (two underscores) under the root you gave `usingFilesUnderClasspath`: here, `src/test/resources/wiremock/__files/rss/jobs-ac-uk-sample.xml`. The path in `withBodyFile` starts *after* `__files`.

**`Schema validation: missing table [job]`**
Flyway didn't find the migration. Check it's at `src/main/resources/db/migration/V1__jobs.sql`, with **two** underscores after `V1`, and that `spring-boot-starter-flyway` is in the `pom.xml` (and you reloaded Maven).

**`Schema validation: wrong column type encountered in column [...]`**
An entity field's Java type doesn't match the SQL column type. Fix whichever is wrong. If the migration has already run against `./data`, don't edit it: delete the `data/` folder (fine in development) or add a `V2` migration.

**`Validate failed: Migrations have failed validation ... checksum mismatch for migration version 1`**
You edited `V1__jobs.sql` after it ran. Undo the edit, or, in development only, delete `data/` so Flyway starts again.

**A warning from Flyway that the H2 version is newer than it has verified**
Harmless. Flyway supports more versions than it has formally tested. Everything works.

**`Cannot resolve symbol 'DataJpaTest'`**
In Spring Boot 4 it's `org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest`, and it needs `spring-boot-starter-data-jpa-test`. Older answers online use `org.springframework.boot.test.autoconfigure.orm.jpa`.

**`constructor JobSearchService in class JobSearchService cannot be applied to given types`**
A test still builds the service the guide 02 way, with two arguments. It now takes four: the sources, the `JobRepository`, the profile and a `Clock`. Guide 02's `SearchJobsToolAdzunaTest`, if you kept it, is the usual one (step 7).

**`NullPointerException ... because the return value of "Job.getId()" is null`**
A test summarised or looked up a `Job` that was never saved. The id is assigned when the row is inserted: `jobs.save(...)` first.

**`Database may be already in use: ".../data/jobagent.mv.db"`**
Another copy of the app has the H2 file open: the console and the web app at once, or IntelliJ and a terminal. Only run one at a time.

**`[Fatal Error] :2:10: DOCTYPE is disallowed ...`** in the test output
That's `refusesFeedsWithADoctype` working: the JDK's parser prints the error just before it throws it. The test passes.

**`Could not read the RSS feed: DOCTYPE is disallowed ...`** in the app's log
A real feed had a DOCTYPE, and the parser refused it, as it should. If a real feed has a harmless DOCTYPE, don't remove the protection: report it, or look for another feed format from the same site.

**`Job source reed failed: 401 Unauthorized`**
The key went in the wrong place. Reed wants it as the Basic auth **username**, with an empty password, not as a query parameter or a bearer token. Check `defaultHeaders` in `ReedJobSource`, and that `REED_API_KEY` is set where you run the app.

---

## Recap

- With a real API, the agent needs **storage**: `get_job_details` reads what `search_jobs` stored, because the API has no "get one job" endpoint.
- **The ids the model sees must be stable.** One row per advert, found again by `(source, sourceId)` or by its dedupe key, so an id always means the same job.
- **Flyway owns the schema** (`V1__jobs.sql`), Hibernate only **validates** it, and **`@DataJpaTest`** tests repositories and services against a real in-memory database with Flyway's schema.
- **Deterministic work belongs in code**: calling every source, merging duplicates and applying hard filters. The model gets one `search_jobs` tool and does the judging.
- **A second source is one class.** Guide 02's `JobSource` interface and Spring's `List<JobSource>` injection mean neither the service nor the tool changed. **`@Order`** decides who wins a duplicate.
- **Dedupe keys** normalise title, company and location. **An unknown company never matches**: missing a duplicate is better than merging two real jobs.
- **`yourDecision`** puts your past decisions in the search result itself, which a small model can't forget to fetch.
- **Parse fetched XML defensively**: refuse DOCTYPEs to block XXE.
- **Every new source follows the same order**: look at the real thing, settings, saved data and tests, then code. The third one, Reed, is mostly the parts that are different.

### Interview angle

<details>
<summary>"Your agent can search several job sites. Why not give the model one tool per site and let it combine the results?"</summary>

Because combining results is deterministic work with one right answer: call every source, merge duplicates by a well-defined key, drop anything that breaks the hard rules. Code does that correctly every time, for free. A model does it slowly, costs tokens, and may skip a source or merge the wrong jobs, especially a small model. It also keeps the tool list short, which matters for small models. The model should only do what needs judgement: ranking and explaining.

</details>

<details>
<summary>"How do you deduplicate records from different sources with no shared id?"</summary>

Build a key from the fields that identify the thing (here title, company and location), normalised: lower-cased with a fixed locale, accents and punctuation removed, whitespace collapsed, and noise like company suffixes dropped. Decide which source wins a duplicate (here by a priority order). Then think about the failure modes: a false merge hides a real record, which is usually worse than a missed duplicate, so when a key field is missing, don't merge at all. Also check across time, not just within one batch: look up the stored key, so a duplicate found tomorrow reuses today's record.

</details>

<details>
<summary>"Why give an LLM agent stable ids rather than the source system's own ids?"</summary>

Because the model carries ids from one turn to the next, and acts on them later: "tell me more about 7", "shortlist 7". The ids have to mean the same thing every time, and come in one format the model can't confuse. Different sources have different id formats, which can collide, and a source that has no "get by id" endpoint can't resolve its own id later anyway. Storing what you've seen and handing the model your own row ids gives you one stable, resolvable handle per record, and somewhere to keep the state that later actions depend on.

</details>

<details>
<summary>"What is an XXE attack and how do you prevent it in Java?"</summary>

XML External Entity injection. A DOCTYPE can declare an external entity pointing at a file or URL, and a parser that resolves it pastes that content into the document, which can leak local files or make the server call internal URLs. Entity expansion can also exhaust memory. In Java, configure the parser explicitly: for `DocumentBuilderFactory`, set `disallow-doctype-decl` to `true` (the strongest option, when you never need a DOCTYPE) and enable `FEATURE_SECURE_PROCESSING`. The OWASP XXE Prevention Cheat Sheet lists the settings for each Java parser.

</details>

### Further reading

- [Spring Data JPA: query methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html): how `findFirstByDedupeKey` and `findByJobIdIn` are turned into SQL
- [Flyway: migrations](https://documentation.red-gate.com/fd/migrations-184127470.html): naming, versioning and checksums
- [Spring Framework: `@Autowired` collections and ordering](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired.html)
- [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html)
- [Reed.co.uk Jobseeker API](https://www.reed.co.uk/developers/jobseeker)

**Next:** [04: Human in the loop](04-human-in-the-loop.md). The agent gets tools that *change* things, a shortlist and a cover letter, and stops to ask you before using them.

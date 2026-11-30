# SOLID principles: implementation plan

How the SOLID series gets built: a working reference project, built guide by guide, and the README and six guides written from it.

There's no `SPEC.md` for this series. The decisions were settled in a grilling session and are recorded in [Decisions](#decisions) below, so this plan is self-contained.

## Context

The repository has series on Java language features (`java/basics/threads/`, `java/basics/lambdas/`) but nothing on design. SOLID is the usual next step for a reader who can write working Java but whose classes keep growing. Most SOLID tutorials teach it with shapes and birds, and stop at "always add an interface". This series teaches it on one realistic order checkout, where each violation comes from a reasonable change request. It ends with a guide on when SOLID goes too far.

## Decisions

### Location and shape

- **The series is a folder: `java/design/solid/`**, holding `README.md`, the six guides and this plan. There's no `java/design/README.md`, which matches `java/basics/` and `java/spring-boot/`.
- **Six guides, in acronym order:**

  | Guide | File | Principle | The change request that causes the violation |
  |---|---|---|---|
  | 01 | `01-single-responsibility.md` | SRP | Finance want VAT shown on totals, and marketing want the email reworded. Both changes land in the same 150-line `OrderService` |
  | 02 | `02-open-closed.md` | OCP | Marketing add a `WINTER10` code and a "3 for 2" offer. The discount `switch` grows again |
  | 03 | `03-liskov-substitution.md` | LSP | Support gift cards and refunds for cancelled orders. `GiftCardPayment extends CardPayment`, and its `refund` throws |
  | 04 | `04-interface-segregation.md` | ISP | Add store credit, a card-expiry reminder and pre-authorisation. All of them get piled onto `PaymentMethod` |
  | 05 | `05-dependency-inversion.md` | DIP | "Test checkout without writing files or sending email", and "we're moving to a database next quarter". The `new FileOrderRepository()` inside `OrderService` blocks both |
  | 06 | `06-when-solid-goes-too-far.md` | Over-applying SOLID | "Apply SOLID harder". Then undoing it, then `sealed` types as the counterpoint to OCP |

### Reader and template

- **The reader** is comfortable with everyday Java: classes, interfaces, inheritance, abstract classes, polymorphism, collections, exceptions, enums, records and lambda syntax. They've never been taught design principles. Interfaces and inheritance are tools the series builds with, not topics it teaches.
- **Records** hold data. **Lambdas** appear where they come naturally (a `Discount` as a lambda in guide 02), but nothing depends on them.
- **Guide template:** the same as threads and lambdas. What you'll learn → Prerequisites for this guide → Concepts → Steps → Your turn → Checkpoint → Common errors → Recap, with Interview angle and Further reading. Sidebars are marked `> **Sidebar:** …`.
- **README shape:** the same as lambdas. What you'll build → Versions → What you need to know already → Before you start → Where things live → The guides → How each guide works → Conventions → Deliberately out of scope.

### Code and tooling

- **Maven, Java 25, JUnit 6 (Jupiter) and Mockito.** A minimal `pom.xml` and a one-line `.mvn/jvm.config` are given in full in the README's "Before you start". Both are supplied, not taught.
- **One package, `shop`**, under `src/main/java` and `src/test/java`.
- **Run commands:** `mvn test`, and `mvn -q compile exec:java` (the exec plugin is configured in the pom with `shop.Main`).
- **The code is cumulative.** Each guide carries on from the previous guide's code. Each guide after 01 has a "Starting code" `<details>` block holding every `src/main` and `src/test` file as it stood at the end of the guide before, so a reader can jump in anywhere.
- **Guide 01 gives the starting monolith in full**, also in a `<details>` block.

### Testing

- **Guide 01 opens with a characterisation test**, `CheckoutCharacterisationTest`, written *before* any refactoring. It runs a checkout, captures `System.out` and reads the `orders.txt` that the service wrote. It must stay green in every later guide.
- **Guides 01–04 can't unit-test `OrderService` cleanly**, because it creates its own collaborators. That's deliberate: the clumsiness of the characterisation test (redirecting `System.out`, reading and deleting a real file) is guide 05's motivation.
- **Guide 05:** one hand-written fake (`InMemoryOrderRepository`, about 10 lines), then Mockito for the notifier (`mock`, `when`, `verify`, `ArgumentCaptor`). A sidebar covers fakes versus mocks: use a fake for a stateful collaborator, and a mock to check an interaction.
- **Other guides add a small unit test** wherever a new class is pure (for example, each `Discount` in guide 02).

### Exercises and checkpoints

- **Your turn: two exercises per guide**, with solutions in `<details>`.
  1. **Spot it:** a short snippet unrelated to the checkout. The reader names the violated principle and says why. This is where the textbook examples appear (`Square`/`Rectangle`, birds).
  2. **Apply it:** a new change request on the checkout, done the way the guide taught. The tests and the `Main` transcript prove it works.
- **Guide 06's Spot it is reversed:** the reader spots *over*-engineering.
- **Checkpoint:** `mvn test` is green, and `mvn -q compile exec:java` prints exactly the transcript shown in the guide. **The transcript stays the same through every refactor.** It changes only where a guide's change request adds a feature, and the guide points those lines out.

### Guide 06 content

1. **A worked over-engineering** of the end-of-guide-05 checkout:
   - `ITotalCalculator` with one implementation
   - `DiscountFactoryProvider`
   - one-method interfaces everywhere
   - a five-hop call chain to add up line totals

   The reader counts the files and hops, and asks what each one buys.
2. **Undoing it with heuristics:**
   - wait for the second variation before abstracting (the rule of three, YAGNI)
   - an interface with one implementation and no test seam is a smell
   - an abstraction should be owned by the code that uses it
3. **Sealed types against OCP.** `PaymentMethod` becomes a `sealed interface` that permits `CardPayment`, `GiftCardPayment` and `StoreCreditPayment`. A new operation (`processingFee`) is written as an exhaustive pattern-matching `switch` in one place. Adding a fourth payment type then makes the compiler list every `switch` to update. The guide gives the trade-off in one table: polymorphism makes new *types* cheap, and a `switch` over a sealed type makes new *operations* cheap (the expression problem). Discounts stay open, because marketing add them weekly. Payment types are a closed set that the business controls.

## Stack

| Choice | Value | Source |
|---|---|---|
| Language | Java 25. The JDK installed here is OpenJDK 25.0.5.1 | Decisions, and checked on this machine |
| Build | Maven 3.9+. Installed here: 3.9.12. The project also has a `.mvn/jvm.config` (see milestone 0) | Decisions, and checked on this machine |
| Tests | JUnit 6.0.3 (Jupiter) and Mockito 5.23.0, with Mockito loaded as a Surefire `-javaagent` | Decisions; JUnit 6 settled in milestone 0 |
| Workflow | The characterisation test is written first. Later steps are refactor-then-run, with tests kept green | Decisions |
| Docker, deployment | Not applicable | |

## Where things live

- **Guides, README and plan:** this folder, `java/design/solid/`. Only these are committed.
- **Reference project:** `workspace/java-design/solid-reference/`.
  - It's a local git repo, tagged `guide-00` (the starting monolith) and `guide-01` to `guide-06`. Each tag is the code *as it stands at the end of that guide*.
  - `workspace/` is git-ignored.
  - It isn't in `workspace/java-design/solid/`, because that's the path the guides give readers.
- **Build notes:** `workspace/java-design/solid-build-notes.md`. Milestone 0's results go here: versions, the final pom, exact error and warning texts.

## The example (settled here)

### Data types (all records, in `shop`)

- `Money(long pence)`, with `plus`, `minus`, `times(int)`, `percent(int)` and `toString()` giving `£12.50`. Integer pence keeps every output exact, and a `Conventions` line says why it isn't `double`.
- `LineItem(String sku, String name, int quantity, Money unitPrice)`, with `total()`.
- `Order(String id, String customerEmail, List<LineItem> items)`.

### The sample order (used by `Main` and the characterisation test)

```java
new Order("ORD-1001", "sam@example.com", List.of(
    new LineItem("MUG-01", "Coffee mug", 2, new Money(850)),
    new LineItem("TEA-12", "Earl Grey, 250g", 3, new Money(475)),
    new LineItem("CAD-03", "Tea caddy", 1, new Money(1299))))
```

- The subtotal is £44.24.
- With discount code `SAVE10` it's £39.82 (10% off, rounded down to the penny; milestone 0 confirms the rounding rule reads naturally).
- "3 for 2" (guide 02) applies per product: for every three of the same SKU, one is free. On this order that's one tea, at £4.75. It's chosen so the number is easy to check by hand. (Pooling all items instead would give £13.25 off, which is harder to check by hand, so per-SKU is the rule.)

### The monolith at `guide-00`

`OrderService.checkout(Order order, String discountCode, String paymentType, String cardNumber)` does everything inline:

- loops the items into a subtotal
- applies the discount with `if`/`else if` on the code (`SAVE10`, `FIVEOFF`)
- charges the card with a `switch (paymentType)` that has one case, `"CARD"` (it prints `Charged £39.82 to card ending 4242`)
- appends a line to `orders.txt` with `Files.writeString(..., APPEND, CREATE)`
- prints a three-line "email"

It's 70 lines: short enough to read in a guide, but five responsibilities in one method already reads as wrong.

### Classes by the end of each guide

| Tag | New or changed |
|---|---|
| `guide-01` | `PriceCalculator` (with `vatIncluded`), `DiscountPolicy` (still an `if`/`else` chain), `ReceiptPrinter`, `CardPaymentProcessor`, `FileOrderRepository`, `EmailNotifier`. `OrderService` coordinates them, but still `new`s each one and keeps its payment `switch`. VAT line and new email wording added |
| `guide-02` | `Discount` interface; `PercentageDiscount`, `FixedAmountDiscount`, `ThreeForTwo`; `DiscountPolicy` becomes a `Map<String, Discount>` lookup filled in by `Discounts.standard()`. `WINTER10` is added as one map entry. One discount written as a lambda. Unit tests per discount |
| `guide-03` | `PaymentMethod` interface (`charge`, `refund`) with a contract in its Javadoc; `CardPayment`, `GiftCardPayment` (balance-based; refunding credits the card back); `PaymentResult` record (`approved`/`declined`, reason). `OrderService.cancel(orderId)` |
| `guide-04` | `PaymentMethod` slimmed back to `charge`/`refund`; `Authorisable` (`authorise`, `capture`), `StoredCard` (`expiry`, `lastFour`); `StoreCreditPayment`; `CardExpiryReminder` depends only on `StoredCard` |
| `guide-05` | `OrderRepository` and `Notifier` interfaces; constructor injection into `OrderService`; `Main` as the composition root; `InMemoryOrderRepository` (test-only fake); `OrderServiceTest` with Mockito |
| `guide-06` | No net change except `PaymentMethod` becoming `sealed` and the new `PaymentFees.processingFee` switch. The over-engineered version exists only on a branch, `overengineered`, for the guide's before/after |

## Milestones

### 0. [x] Settle the toolchain and the facts the guides rely on

**As built:**
- **JUnit 6.0.3**, not 5. It's the current release, with the same Jupiter API.
- **Two warnings had to be silenced.** Guava inside Ubuntu's Maven calls `sun.misc.Unsafe` on JDK 25, fixed by `.mvn/jvm.config` (`--sun-misc-unsafe-memory-access=allow`). Mockito self-attaches its agent, fixed by the dependency plugin's `properties` goal and a Surefire `argLine` of `-javaagent:${org.mockito:mockito-core:jar} -Xshare:off`. With both fixes, `mvn -q` output is clean.
- **The missing-case `switch` error doesn't name the missing type** ("the switch expression does not cover all possible input values"). Guide 06 is worded to match.
- **The monolith is 70 lines**, not 120–150.
- **The gift-card stack trace** is recorded in milestone 3, because it depends on that guide's real code.
- All results are in `solid-build-notes.md`. The reference repo is tagged `guide-00`.

**Checks**, recorded in `solid-build-notes.md`:

- **The minimal `pom.xml` works on JDK 25:** compiler `release` 25, JUnit Jupiter, Mockito, Surefire, and the exec plugin with `mainClass` `shop.Main`.
- **Mockito's agent warning on JDK 25.** Mockito's inline mock maker self-attaches, and recent JDKs warn about it. Record the exact warning. If it appears, add the documented Surefire `argLine` `-javaagent` fix to the pom so readers never see it, and note it in the pom's one comment.
- **The JUnit version** (see open question 1).
- **The money arithmetic:** the subtotal, `SAVE10`, `FIVEOFF`, `WINTER10`, 3-for-2 and VAT figures all come out as the plan says. Fix the sample order here if any number is awkward.
- **Exact messages for Common errors:**
  - `UnsupportedOperationException` from a gift card's `refund` (guide 03)
  - a class missing an interface method after a split (guide 04)
  - Mockito's "Wanted but not invoked" and "Argument(s) are different!" output (guide 05)
  - a `switch` missing a case of a sealed interface (guide 06)
  - assigning a non-permitted class to a `sealed` interface (guide 06)
- **`System.setOut` capture in a JUnit test** behaves under Surefire's default settings, with no interleaving.

**Verify:** the reference repo exists with a `guide-00` tag. `mvn test` (with no tests yet) and `mvn -q compile exec:java` both run, and the monolith's transcript is recorded.

### 1. [x] Guide 01: Single responsibility, and the README skeleton

**As built:**
- **A sixth class, `ReceiptPrinter`.** All the printing of order lines and totals needed a home, and finance own what a receipt shows. Steps grew from 7 to 10: PriceCalculator, DiscountPolicy and ReceiptPrinter each get a step, in that order, because the receipt can only be printed in one go once all the figures are worked out first.
- **The VAT change touches `PriceCalculator`, `ReceiptPrinter` and one line of `OrderService`**, not exactly one class. The guide uses this honestly: finance's change stays in finance's classes plus the coordinator, and never touches marketing's. `ReceiptPrinter.print` ends up with six parameters, named as a "Simplification to notice".
- **The monolith's "Unknown discount code" line was dropped** (amended into `guide-00`), because it had no clean home after the split.
- **Exercise 2 is a CSV file with a header row**, `orders.csv`. The solution changes `FileOrderRepository` and the test's file assertion only.
- **Every in-between state** (after steps 5, 6, 7 and 8) was built and run against the test.
- **The README is mostly written already**, not just a skeleton. Only Quick reference and Deliberately out of scope are left for milestone 7.

**Depends on:** milestone 0.

**Guide steps:**
1. Set up the project: the pom, the package and the starting monolith (from a `<details>` block). Run it and read the transcript.
2. The change requests: VAT for finance, and new email wording for marketing. Ask: how many reasons does `OrderService` have to change? List them (pricing, discounts, payment, storage, notification).
3. **Before touching anything**, write `CheckoutCharacterisationTest`: redirect `System.out`, run the checkout, assert the transcript and the `orders.txt` line, then delete the file in `@AfterEach`.
4. Extract `PriceCalculator`. Run the tests.
5. Extract `DiscountPolicy`, then `CardPaymentProcessor`. Run the tests after each.
6. Extract `FileOrderRepository` and `EmailNotifier`. Run the tests.
7. `OrderService` is now a short coordinator. Make the two change requests, and see each one touch exactly one class. Update the characterisation test's expected transcript for the VAT line, which is the only intended change.

**Concepts:**
- "one reason to change", framed as one *actor* (finance, marketing, operations), not "does one thing"
- cohesion in one paragraph
- the characterisation test as a refactoring safety net

**Your turn:**
1. Spot it: a `ReportPrinter` that queries data, formats HTML and emails the result.
2. Apply it: operations want orders stored as CSV with a header row. Only `FileOrderRepository` changes.

**Common errors:**
- splitting by *technical step* rather than by reason to change (a `Validator`, a `Looper`)
- refactoring and changing behaviour in the same step
- forgetting to delete `orders.txt` between test runs (the test passes once, then fails)

**Interview angle:**
- what SRP means
- a class with too many responsibilities and how you'd split it
- the characterisation test as a way to change legacy code safely

**README skeleton:** What you'll build, Versions, Before you start (with the full pom), and Where things live. The rest is finished in milestone 7.

**Verify:** at tag `guide-01`, `mvn test` is green, and the transcript matches the guide character for character. Each solution has been run.

### 2. [ ] Guide 02: Open/closed

**Depends on:** milestone 1.

**Guide steps:**
1. The change requests: `WINTER10`, then "3 for 2". Add both to `DiscountPolicy`'s `if`/`else` the obvious way. It works, but notice that every new offer means editing, and retesting, the same method.
2. Introduce the `Discount` interface. Move each branch into its own class.
3. Replace the chain with a `Map<String, Discount>` from `Discounts.standard()`. An unknown code means no discount, as before.
4. Add a unit test per discount (the first pure-class tests in the series).
5. Add `WINTER10` again, this time as one new map entry, written as a lambda.

**Sidebar:** this is the Strategy pattern, named once.

**Concepts:**
- open for extension, closed for modification
- where the "closed" part really lives (the code that *uses* discounts)
- that something must still change (the registration), and that's fine

**Your turn:**
1. Spot it: an `AreaCalculator` with `if (shape instanceof Circle)` chains.
2. Apply it: "Free delivery over £50", added as a new `Discount` with its own test.

**Common errors:**
- an interface with a `type()` method that callers `switch` on again
- putting registration logic inside each discount
- a lambda discount that needs a name in logs (use a class)

**Interview angle:**
- OCP explained
- OCP and the Strategy pattern
- "but you still edited `Discounts.standard()`": the honest answer

**Verify:** as in milestone 1. The 3-for-2 figure is checked by hand in the guide.

### 3. [ ] Guide 03: Liskov substitution

**Depends on:** milestone 2.

**Guide steps:**
1. Turn `CardPaymentProcessor` into a `PaymentMethod` interface (`charge`, `refund`) and `CardPayment`. Add `OrderService.cancel(orderId)`, which refunds.
2. The change request: gift cards. The quick route is `GiftCardPayment extends CardPayment`, overriding `charge` to spend a balance and `refund` to throw `UnsupportedOperationException("Gift cards can't be refunded")`.
3. Cancel a gift-card order. It crashes. `cancel` was correct for every `PaymentMethod`, and the subtype broke it.
4. Name the contract: write the Javadoc for `PaymentMethod`. `charge` either succeeds or returns a decline, and never throws for a business reason. `refund` returns money to the customer by the same route.
5. Fix: `GiftCardPayment` implements `PaymentMethod` directly (not `extends CardPayment`). `charge` returns `PaymentResult.declined("Insufficient balance")` instead of throwing, and `refund` credits the gift card.
6. A test that runs the same `cancel` scenario for every `PaymentMethod` (a parameterised test, kept to `@MethodSource`, with one line of explanation).

**Concepts:**
- substitutability as "the caller can't tell"
- the three rules in plain English: don't demand more (preconditions), don't promise less (postconditions), don't throw new surprises
- that `extends` for code reuse is the usual cause

**Your turn:**
1. Spot it: `Square extends Rectangle`, with `setWidth` changing the height.
2. Apply it: `VoucherPayment` (single use). Decide what honouring the contract means for a second `charge`. The solution returns a decline.

**Common errors:**
- `instanceof GiftCardPayment` checks in `OrderService` to "fix" it
- an empty `refund` that silently does nothing
- treating "it compiles" as "it's substitutable"

**Interview angle:**
- Square/Rectangle
- LSP explained without the formal definition
- how LSP relates to "favour composition over inheritance"

**Verify:** as before. The crash in step 3 is shown with its real stack trace head, from milestone 0.

### 4. [ ] Guide 04: Interface segregation

**Depends on:** milestone 3.

**Guide steps:**
1. The change requests arrive together: pre-authorisation for large orders (`authorise`, `capture`), a monthly card-expiry reminder (`expiry`, `lastFour`), and store credit. A colleague has added all four methods to `PaymentMethod`.
2. Implement `StoreCreditPayment` against the fat interface: it must return `null` or throw for `expiry` and `lastFour`, and fake `authorise`. Then write `CardExpiryReminder`, which takes a `List<PaymentMethod>` and must skip the ones that "don't really" have an expiry.
3. Look from the *client* side. `OrderService` uses two methods, `CardExpiryReminder` uses two different ones, and the pre-auth flow uses two more.
4. Split: `PaymentMethod` (`charge`, `refund`), `Authorisable`, `StoredCard`. `CardPayment` implements all three, and `StoreCreditPayment` implements only `PaymentMethod`.
5. `CardExpiryReminder` now takes `List<StoredCard>`, so the skip logic disappears. Run the tests.

**Concepts:**
- interfaces belong to their clients
- role interfaces
- how ISP and LSP relate: a fat interface *forces* LSP violations

**Your turn:**
1. Spot it: a `Worker` interface with `work()` and `eat()`, implemented by `Robot`.
2. Apply it: a loyalty-points balance shown on receipts, as a new role interface implemented by `GiftCardPayment` and `StoreCreditPayment` only.

**Common errors:**
- splitting into one-method interfaces by reflex (a pointer to guide 06)
- `default` methods that throw, used to dodge implementing
- a caller that casts back to the fat type

**Interview angle:**
- ISP explained
- ISP versus SRP
- examples from the JDK (`Readable`, `AutoCloseable` and `Iterable` as role interfaces)

**Verify:** as before. The `null` from step 2 visibly breaks the reminder output in a way that's shown in the guide.

### 5. [ ] Guide 05: Dependency inversion

**Depends on:** milestone 4.

**Guide steps:**
1. The change requests: test `OrderService` alone, and prepare for a database. Try to write `OrderServiceTest` and hit `new FileOrderRepository()`. Reread the characterisation test's file and `System.out` workarounds.
2. Draw the dependency arrows (an ASCII diagram): high-level policy depends on low-level detail.
3. Introduce `OrderRepository` and `Notifier`, defined from `OrderService`'s point of view: `save(Order)`, `findById`, and `orderPlaced(Order, Money)`. Not `writeLine`.
4. Constructor injection. `OrderService` takes its collaborators, and `Main` becomes the composition root that `new`s everything.
5. The hand-written fake: `InMemoryOrderRepository` in `src/test`. Test that `checkout` saves the order.
6. Mockito: `mock(Notifier.class)`, then `verify(notifier).orderPlaced(...)`, then `ArgumentCaptor` to check the total. Make the test fail once on purpose, and read Mockito's message.
7. The characterisation test still passes, untouched. It's now an end-to-end test of the composition root.

**Sidebars:**
- fakes versus mocks
- "isn't this just `@Autowired`?": one paragraph saying Spring automates step 4's wiring, and the principle is the same

**Concepts:**
- DIP versus dependency injection (the principle versus the technique)
- who owns the interface
- the composition root

**Your turn:**
1. Spot it: a `WeatherReport` that creates its own `HttpClient` and calls a URL.
2. Apply it: an `SmsNotifier`. `Main` sends both email and SMS through a `CompositeNotifier`, and there's a Mockito test that both are called.

**Common errors:**
- an interface that mirrors the implementation (`FileOrderRepository` becomes `IFileOrderRepository`)
- a service locator or `static` getter in place of injection
- mocking the class under test
- mocking value types (records)

**Interview angle:**
- DIP versus DI versus IoC
- why the interface lives with the caller
- mock versus fake versus stub

**Further reading:** hexagonal architecture (ports and adapters), and Spring's DI.

**Verify:** as before. Both deliberately failing Mockito tests show the messages recorded in milestone 0.

### 6. [ ] Guide 06: When SOLID goes too far

**Depends on:** milestone 5.

**Guide steps:**
1. The "apply SOLID harder" refactor, shown as a before/after from the `overengineered` branch rather than typed out in full. Count the files, the interfaces with one implementation, and the hops from `checkout` to the line total.
2. The heuristics (see Decisions). Undo it, keeping only the abstractions that have a second implementation or a test that needs them.
3. Concepts for sealed types: `sealed interface ... permits ...`, `final` and `record` implementations, and a pattern-matching `switch` with record patterns. This is the one place the series teaches new syntax.
4. Make `PaymentMethod` sealed. Write `PaymentFees.processingFee(PaymentMethod)` as an exhaustive `switch` with no `default`.
5. Add a fourth payment type. The compiler lists every `switch` that has to change. Compare this with adding a new *discount*, where polymorphism wins.
6. The trade-off table: open set versus closed set, and new types versus new operations.

**Your turn:**
1. Spot it (reversed): a snippet with `IUserNameFormatter`, `UserNameFormatterImpl` and `UserNameFormatterFactory`, for a method that concatenates two strings. The reader says what to delete.
2. Apply it: a `receiptLabel(PaymentMethod)` written as a sealed `switch`, then a second one as a polymorphic method. The reader argues which fits.

**Common errors:**
- a `default` branch in a `switch` over a sealed type, which silences the compiler's help
- sealing a type that other teams need to extend
- treating SOLID as a checklist to score code against

**Interview angle:**
- "when wouldn't you apply SOLID?"
- the expression problem in one sentence
- YAGNI versus OCP

**Verify:**
- The `overengineered` branch compiles and its tests pass, so the "before" is honest.
- At tag `guide-06`, the tests pass and the transcript matches.
- The missing-case compiler error matches milestone 0.
- If the guide goes past about 1,300 lines, raise it before trimming (see open question 2).

### 7. [ ] README completed and consistency review

**Depends on:** milestones 1–6.

**`README.md` completed with:**
- all six guides linked, with one-line descriptions
- **Quick reference:** one table of the five principles, each with a one-line definition, the smell that signals it, and the checkout class that shows it
- **Conventions:** money in pence, one package, and transcripts that are exact
- **Deliberately out of scope:** the non-goals below

**Verify:** a review pass by an agent with fresh eyes, checking that:
- every link resolves
- each guide's "Starting code" block matches the previous tag exactly, checked by script against `solid-reference`
- every code snippet that names a file matches the reference project at that guide's tag
- every transcript and test output matches a real run at that tag
- no exercise uses something not yet taught
- nothing from the non-goals list is used beyond a mention

Then you follow guide 01 once from an empty `workspace/java-design/solid/` before committing.

## Open questions carried forward

1. **JUnit 5 or JUnit 6. Resolved: JUnit 6.** Chosen in milestone 0. Switching back changes one version number in the pom.
2. **Guide 06 is the biggest risk for length.** It covers over-engineering, undoing it, and new syntax. If it gets too long, the likely split is 06 (over-engineering and undoing it) and 07 (sealed types against OCP).
3. **LSP and ISP can feel forced.** Milestones 3 and 4 should get an early read of their step 1–3 drafts before the rest is written.

## Out of scope

From the grilling's non-goals; these aren't to be picked up mid-build:

| Topic | Instead |
| --- | --- |
| Design patterns as a topic | Named in passing (OCP gives you Strategy) |
| DI containers (Spring, Guice) | Constructor injection by hand. One paragraph in guide 05 |
| Maven beyond the given `pom.xml` | The pom is supplied, not taught |
| Mockito beyond `mock`, `when`, `verify` and `ArgumentCaptor` | Further reading |
| Testing as a topic (TDD, coverage, test design) | Tests are a safety net and a DIP payoff, not the subject |
| GRASP, Law of Demeter, coupling and cohesion metrics | Further reading at most. YAGNI only in guide 06 |
| Clean or hexagonal architecture | Further reading from guide 05 |
| IDE refactoring tools | Edits are made by hand |
| A real database or email | A file-based repository and a console notifier |
| Package design and modules | One package, `shop` |
| Sealed types and pattern matching beyond guide 06's needs | A short Concepts section in guide 06 only |

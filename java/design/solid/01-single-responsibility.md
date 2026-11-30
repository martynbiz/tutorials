# 01: Single responsibility

> Written for **Java 25** and **Maven 3.9**. See the [series README](README.md) for setup.

## What you'll learn

- What the **single responsibility principle** (SRP) says, and why "a class should do one thing" is the wrong way to read it
- How to find a class's **reasons to change** by asking **who** asks for changes
- How to write a **characterisation test** that pins down what code does today, before you change it
- How to split a long method into classes **one step at a time**, running the test after each step
- How the split pays off when two teams ask for changes on the same day

By the end you'll have a checkout split into six small classes and a coordinator, a test that proves it still behaves exactly as it did, and two change requests that each land in their own place.

---

## Prerequisites for this guide

This is the first guide in the series. It assumes you're comfortable with everyday Java:

- **Classes, objects and methods:** fields, constructors, `new`.
- **Records:** a one-line `record` declaration and its accessor methods.
- **Lists and loops:** `List`, the enhanced `for` loop.
- **Exceptions**, including unchecked ones like `IllegalArgumentException`.

You don't need to have used JUnit. This guide shows you every part of the one test it writes.

You'll also need **JDK 25** and **Maven 3.9** or later. The [series README](README.md#before-you-start) shows how to install them. Check with `mvn -v`.

---

## Concepts

### One method, many jobs

Most code starts small and correct. Someone writes a `checkout` method that adds up an order, takes payment and sends an email. It works, so the next feature goes in the same method, and so does the one after that. Nothing is ever wrong enough to stop and restructure. A year later, the method is the one everyone is nervous about touching.

The trouble isn't the length. It's that the method mixes up work that changes for **different reasons**. A change to the email wording means editing, reviewing and retesting the same method that takes payments. Two developers working on unrelated features both edit the same lines and get a merge conflict. A typo in the email code can break checkout.

### The principle

The **single responsibility principle** is usually stated as:

> A class should have one, and only one, reason to change.

That's often shortened to "a class should do one thing". That reading leads people to split code into tiny pieces by **technical step**: one class to validate, one to loop, one to format. It misses the point.

The useful question is **who** asks for a change. Robert C. Martin, who named the principle, later restated it as: a module should be responsible to one, and only one, **actor**. An actor is a person or group who might want the code to behave differently:

- **Finance** decide how totals and tax are worked out and shown.
- **Marketing** decide what discount codes exist and what the email says.
- **Payments** decide how cards are charged.
- **Operations** decide how and where orders are stored.

If one class serves several actors, a change for one of them risks breaking something for another. If each class serves one actor, their changes land in different files and can't interfere.

### Cohesion

The opposite of mixed responsibilities is **cohesion**: everything in a class belongs together, because it changes together. A cohesive class is easy to name. If the best name you can find is `OrderManager` or `CheckoutHelper`, or the name needs "and" in it, it's probably serving several actors.

### Change behaviour or change structure, never both at once

**Refactoring** means changing the structure of code without changing what it does. It's safe only if you can tell, after every small step, that the behaviour really hasn't changed.

You'll do that with a **characterisation test**. It doesn't check that the code is *right*. It records what the code *does* today, exactly, so that any change you didn't mean to make shows up as a failing test. You write it **before** you touch anything, run it after every step, and only change what it expects when you mean to change the behaviour.

---

## Steps

### 1. Create the project

Check your setup first ([series README](README.md#before-you-start)): `mvn -v` should report Maven 3.9 or later and Java 25.

From the `tutorials` folder, create the project folder and its source folders, then go into it.

PowerShell:

```powershell
mkdir workspace\java-design\solid\.mvn
mkdir workspace\java-design\solid\src\main\java\shop
mkdir workspace\java-design\solid\src\test\java\shop
cd workspace\java-design\solid
```

Git Bash, macOS or Linux:

```bash
mkdir -p workspace/java-design/solid/{.mvn,src/main/java/shop,src/test/java/shop}
cd workspace/java-design/solid
```

Every command in this series runs from that folder.

Copy the two settings files from the [series README](README.md#4-the-two-project-settings-files) into place:

- `pom.xml` in the project folder
- `jvm.config` in the `.mvn` folder

Maven expects code in `src/main/java` and tests in `src/test/java`. Every class in this series is in the package `shop`, so each file starts with `package shop;` and lives in a `shop` folder.

### 2. Add the starting code

The checkout needs three small records for its data. Create them in `src/main/java/shop/`.

`Money.java`:

```java
package shop;

public record Money(long pence) {

    public static final Money ZERO = new Money(0);

    public Money plus(Money other) {
        return new Money(pence + other.pence);
    }

    public Money minus(Money other) {
        return new Money(pence - other.pence);
    }

    public Money times(int quantity) {
        return new Money(pence * quantity);
    }

    public Money percent(int percent) {
        return new Money(pence * percent / 100);
    }

    @Override
    public String toString() {
        return String.format("£%d.%02d", pence / 100, pence % 100);
    }
}
```

Money is held as whole pence, so `new Money(850)` is £8.50. The [Conventions](README.md#conventions) say why. `percent` divides whole numbers, so it rounds **down** to the penny.

`LineItem.java`, one line of an order:

```java
package shop;

public record LineItem(String sku, String name, int quantity, Money unitPrice) {

    public Money total() {
        return unitPrice.times(quantity);
    }
}
```

`Order.java`:

```java
package shop;

import java.util.List;

public record Order(String id, String customerEmail, List<LineItem> items) {
}
```

Now the class this guide is about. `OrderService.java` is long, so it's folded away. Open it, copy it in, then read it through once.

<details>
<summary><code>OrderService.java</code> (the starting checkout)</summary>

```java
package shop;

import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

public class OrderService {

    public void checkout(Order order, String discountCode, String paymentType, String cardNumber) {
        if (order.items().isEmpty()) {
            throw new IllegalArgumentException("Order " + order.id() + " has no items");
        }

        // Work out the subtotal and print the order lines
        System.out.println("Order " + order.id() + " for " + order.customerEmail());
        Money subtotal = Money.ZERO;
        for (LineItem item : order.items()) {
            Money lineTotal = item.unitPrice().times(item.quantity());
            System.out.printf("  %d x %-18s %8s%n", item.quantity(), item.name(), lineTotal);
            subtotal = subtotal.plus(lineTotal);
        }
        System.out.println("Subtotal: " + subtotal);

        // Apply the discount code, if there is one
        Money discount = Money.ZERO;
        if (discountCode != null) {
            if (discountCode.equals("SAVE10")) {
                discount = subtotal.percent(10);
            } else if (discountCode.equals("FIVEOFF")) {
                discount = new Money(500);
            }
            if (!discount.equals(Money.ZERO)) {
                System.out.println("Discount (" + discountCode + "): -" + discount);
            }
        }
        Money total = subtotal.minus(discount);
        System.out.println("Total: " + total);

        // Take the payment
        switch (paymentType) {
            case "CARD" -> {
                if (cardNumber == null || !cardNumber.matches("\\d{16}")) {
                    throw new IllegalArgumentException("Card number must be 16 digits");
                }
                String lastFour = cardNumber.substring(12);
                System.out.println("Charged " + total + " to card ending " + lastFour);
            }
            default -> throw new IllegalArgumentException("Unsupported payment type: " + paymentType);
        }

        // Save the order
        String line = order.id() + "," + order.customerEmail() + "," + total.pence() + System.lineSeparator();
        try {
            Files.writeString(Path.of("orders.txt"), line,
                    StandardOpenOption.CREATE, StandardOpenOption.APPEND);
        } catch (IOException e) {
            throw new UncheckedIOException("Could not save order " + order.id(), e);
        }
        System.out.println("Saved order " + order.id());

        // Send the confirmation email
        System.out.println("To: " + order.customerEmail());
        System.out.println("Subject: Your order " + order.id());
        System.out.println("Thanks for your order! We've charged " + total + ".");
    }
}
```

</details>

There's no real card payment or email here. Charging a card prints a line, and so does "sending" the email, so you can see each part happen. Saving is real: it adds a line to `orders.txt`.

Last, `Main.java`, which checks out one sample order:

```java
package shop;

import java.util.List;

public class Main {
    public static void main(String[] args) {
        Order order = new Order("ORD-1001", "sam@example.com", List.of(
                new LineItem("MUG-01", "Coffee mug", 2, new Money(850)),
                new LineItem("TEA-12", "Earl Grey, 250g", 3, new Money(475)),
                new LineItem("CAD-03", "Tea caddy", 1, new Money(1299))));

        new OrderService().checkout(order, "SAVE10", "CARD", "4111111111114242");
    }
}
```

`4111111111114242` is a made-up card number in the format test systems use.

Run it:

```bash
mvn -q compile exec:java
```

The first run downloads the plugins and libraries in the pom, so it can take a minute. `-q` hides the download messages. You should see:

```
Order ORD-1001 for sam@example.com
  2 x Coffee mug           £17.00
  3 x Earl Grey, 250g      £14.25
  1 x Tea caddy            £12.99
Subtotal: £44.24
Discount (SAVE10): -£4.42
Total: £39.82
Charged £39.82 to card ending 4242
Saved order ORD-1001
To: sam@example.com
Subject: Your order ORD-1001
Thanks for your order! We've charged £39.82.
```

The project folder now has an `orders.txt` holding `ORD-1001,sam@example.com,3982`. Run the program again and a second, identical line is added.

### 3. Count the reasons to change

Two requests arrive on the same morning:

- **Finance:** "Receipts must show how much VAT is included in the total."
- **Marketing:** "Make the email subject say the order is **confirmed**, and tell the customer when to expect delivery."

Both are small. Both mean editing `OrderService.checkout`. Before you do, read the method again and ask, for each part, **who** would ask you to change it:

| Part of `checkout` | Who asks for changes |
| --- | --- |
| Adding up the order | Finance (tax, rounding, prices) |
| Printing the order lines and totals | Finance (what a receipt must show) |
| Choosing and applying the discount | Marketing (new offers, ending old ones) |
| Charging the card | Payments (card rules, a new card provider) |
| Writing to `orders.txt` | Operations (file format, moving to a database) |
| The email | Marketing (wording, branding) |

That's at least four actors in one method. Every change for any of them means editing the method all the others depend on.

You could make both changes right now, in the method as it is. Instead, you'll first split the method so that each actor's code lives in its own class, and **then** make the changes. But splitting code is exactly how bugs get in, so before you move a single line, you need a way to know you haven't changed anything.

### 4. Pin down today's behaviour with a test

Create `src/test/java/shop/CheckoutCharacterisationTest.java`:

```java
package shop;

import static java.nio.charset.StandardCharsets.UTF_8;
import static org.junit.jupiter.api.Assertions.assertEquals;

import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.PrintStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

class CheckoutCharacterisationTest {

    private static final Path ORDERS_FILE = Path.of("orders.txt");

    private final PrintStream originalOut = System.out;
    private final ByteArrayOutputStream output = new ByteArrayOutputStream();

    @BeforeEach
    void captureOutput() throws IOException {
        Files.deleteIfExists(ORDERS_FILE);
        System.setOut(new PrintStream(output, true, UTF_8));
    }

    @AfterEach
    void restoreOutput() throws IOException {
        System.setOut(originalOut);
        Files.deleteIfExists(ORDERS_FILE);
    }

    @Test
    void checkoutPrintsTheReceiptAndSavesTheOrder() throws IOException {
        Order order = new Order("ORD-1001", "sam@example.com", List.of(
                new LineItem("MUG-01", "Coffee mug", 2, new Money(850)),
                new LineItem("TEA-12", "Earl Grey, 250g", 3, new Money(475)),
                new LineItem("CAD-03", "Tea caddy", 1, new Money(1299))));

        new OrderService().checkout(order, "SAVE10", "CARD", "4111111111114242");

        String expected = """
                Order ORD-1001 for sam@example.com
                  2 x Coffee mug           £17.00
                  3 x Earl Grey, 250g      £14.25
                  1 x Tea caddy            £12.99
                Subtotal: £44.24
                Discount (SAVE10): -£4.42
                Total: £39.82
                Charged £39.82 to card ending 4242
                Saved order ORD-1001
                To: sam@example.com
                Subject: Your order ORD-1001
                Thanks for your order! We've charged £39.82.
                """;
        assertEquals(expected, output.toString(UTF_8).replace(System.lineSeparator(), "\n"));
        assertEquals("ORD-1001,sam@example.com,3982" + System.lineSeparator(),
                Files.readString(ORDERS_FILE));
    }
}
```

Here's what each part does:

- **`@Test`** marks a method JUnit should run as a test. The class and the method don't need to be `public`.
- **`@BeforeEach`** runs before every test, and **`@AfterEach`** after every test, even one that fails.
- **Capturing the output.** `checkout` prints with `System.out.println`. `System.setOut` swaps `System.out` for a `PrintStream` that writes into `output`, a byte array in memory, so the test can read back everything that was printed. `@AfterEach` puts the real `System.out` back.
- **`orders.txt` is deleted before and after.** `checkout` *adds* a line to the file, so a file left over from an earlier run would hold two lines and fail the test.
- **`assertEquals(expected, actual)`** fails the test if the two aren't equal. The expected value comes first.
- **The `"""` text block** is the whole expected output, copied from step 2. Java removes the indentation shared by every line, so the lines start where `Order` starts, and the order lines keep their two extra spaces.
- **`.replace(System.lineSeparator(), "\n")`.** On Windows, `println` ends lines with `\r\n`, but a text block always uses `\n`. This makes the comparison work on every system.

This test is clumsy: it hijacks `System.out` and reads a real file. Good tests don't usually need to do that. It's the best you can do with a method that prints and writes files directly, and guide 05 comes back to it. For now, what matters is that it pins down **everything** `checkout` does that you can see.

Run the tests:

```bash
mvn -q test
```

With `-q`, a passing run prints **nothing**. To see the summary, leave off the `-q`:

```bash
mvn test
```

Near the end you should see:

```
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

**Check the test can fail.** A test that can't fail proves nothing. In `OrderService`, change `"Subtotal: "` to `"Sub-total: "` and run `mvn -q test` again. You'll see a failure that shows the expected and actual output side by side. Change it back, and check the test passes again.

From here to the end of step 8, the rule is: **after every step, run `mvn -q test`, and it must pass.** If it doesn't, the step changed behaviour. Undo it and try again.

### 5. Extract the price calculation

Start with the part finance own: adding up the order. Create `src/main/java/shop/PriceCalculator.java`:

```java
package shop;

public class PriceCalculator {

    public Money subtotal(Order order) {
        Money subtotal = Money.ZERO;
        for (LineItem item : order.items()) {
            subtotal = subtotal.plus(item.total());
        }
        return subtotal;
    }
}
```

In `OrderService`, add a field at the top of the class:

```java
public class OrderService {

    private final PriceCalculator prices = new PriceCalculator();
```

Then replace the first block in `checkout`, from `// Work out the subtotal` down to the `Subtotal:` line, with:

```java
        // Print the order lines and the subtotal
        System.out.println("Order " + order.id() + " for " + order.customerEmail());
        for (LineItem item : order.items()) {
            System.out.printf("  %d x %-18s %8s%n", item.quantity(), item.name(), item.total());
        }
        Money subtotal = prices.subtotal(order);
        System.out.println("Subtotal: " + subtotal);
```

The loop still prints the lines, but it no longer does the adding up. That's now `PriceCalculator`'s job, and both use `LineItem.total()` instead of repeating `unitPrice().times(quantity())`.

Run `mvn -q test`. It passes.

### 6. Extract the discount

Marketing own the discount codes. Create `DiscountPolicy.java`:

```java
package shop;

public class DiscountPolicy {

    public Money discountFor(String code, Money subtotal) {
        if (code == null) {
            return Money.ZERO;
        }
        if (code.equals("SAVE10")) {
            return subtotal.percent(10);
        } else if (code.equals("FIVEOFF")) {
            return new Money(500);
        }
        return Money.ZERO;
    }
}
```

An unknown code, or no code at all, gives no discount, as before.

In `OrderService`, add a second field:

```java
    private final DiscountPolicy discounts = new DiscountPolicy();
```

Then replace the discount block, from `// Apply the discount code` down to the closing brace before `Money total`, with:

```java
        // Apply the discount code, if there is one
        Money discount = discounts.discountFor(discountCode, subtotal);
        if (!discount.equals(Money.ZERO)) {
            System.out.println("Discount (" + discountCode + "): -" + discount);
        }
```

The old code only printed the discount line when there was a code. A non-zero discount can only come from a code, so checking the discount alone prints the same lines.

Run `mvn -q test`. It passes.

### 7. Extract the receipt

The printing is still spread through `checkout`, mixed in with the sums. Now that the sums live in other classes, you can work them all out first and print the receipt in one go. Create `ReceiptPrinter.java`:

```java
package shop;

public class ReceiptPrinter {

    public void print(Order order, String discountCode, Money subtotal, Money discount, Money total) {
        System.out.println("Order " + order.id() + " for " + order.customerEmail());
        for (LineItem item : order.items()) {
            System.out.printf("  %d x %-18s %8s%n", item.quantity(), item.name(), item.total());
        }
        System.out.println("Subtotal: " + subtotal);
        if (!discount.equals(Money.ZERO)) {
            System.out.println("Discount (" + discountCode + "): -" + discount);
        }
        System.out.println("Total: " + total);
    }
}
```

In `OrderService`, add a third field:

```java
    private final ReceiptPrinter receipt = new ReceiptPrinter();
```

Then replace everything in `checkout` from `// Print the order lines` down to the `Total:` line with:

```java
        Money subtotal = prices.subtotal(order);
        Money discount = discounts.discountFor(discountCode, subtotal);
        Money total = subtotal.minus(discount);
        receipt.print(order, discountCode, subtotal, discount, total);

```

The program now works out every figure, then prints. The output is identical, because nothing is printed between the sums.

Run `mvn -q test`. It passes.

### 8. Extract payment, storage and email

The last three parts each belong to a different actor. Create three classes.

`CardPaymentProcessor.java`, for payments:

```java
package shop;

public class CardPaymentProcessor {

    public void charge(String cardNumber, Money amount) {
        if (cardNumber == null || !cardNumber.matches("\\d{16}")) {
            throw new IllegalArgumentException("Card number must be 16 digits");
        }
        String lastFour = cardNumber.substring(12);
        System.out.println("Charged " + amount + " to card ending " + lastFour);
    }
}
```

`FileOrderRepository.java`, for operations. A **repository** is the usual name for a class whose job is to store and fetch things:

```java
package shop;

import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

public class FileOrderRepository {

    private static final Path FILE = Path.of("orders.txt");

    public void save(Order order, Money total) {
        String line = order.id() + "," + order.customerEmail() + "," + total.pence() + System.lineSeparator();
        try {
            Files.writeString(FILE, line, StandardOpenOption.CREATE, StandardOpenOption.APPEND);
        } catch (IOException e) {
            throw new UncheckedIOException("Could not save order " + order.id(), e);
        }
        System.out.println("Saved order " + order.id());
    }
}
```

`EmailNotifier.java`, for marketing:

```java
package shop;

public class EmailNotifier {

    public void sendConfirmation(Order order, Money total) {
        System.out.println("To: " + order.customerEmail());
        System.out.println("Subject: Your order " + order.id());
        System.out.println("Thanks for your order! We've charged " + total + ".");
    }
}
```

`OrderService` is now short enough to show in full. Replace the whole file with:

```java
package shop;

public class OrderService {

    private final PriceCalculator prices = new PriceCalculator();
    private final DiscountPolicy discounts = new DiscountPolicy();
    private final ReceiptPrinter receipt = new ReceiptPrinter();
    private final CardPaymentProcessor cards = new CardPaymentProcessor();
    private final FileOrderRepository orders = new FileOrderRepository();
    private final EmailNotifier emails = new EmailNotifier();

    public void checkout(Order order, String discountCode, String paymentType, String cardNumber) {
        if (order.items().isEmpty()) {
            throw new IllegalArgumentException("Order " + order.id() + " has no items");
        }

        Money subtotal = prices.subtotal(order);
        Money discount = discounts.discountFor(discountCode, subtotal);
        Money total = subtotal.minus(discount);
        receipt.print(order, discountCode, subtotal, discount, total);

        switch (paymentType) {
            case "CARD" -> cards.charge(cardNumber, total);
            default -> throw new IllegalArgumentException("Unsupported payment type: " + paymentType);
        }

        orders.save(order, total);
        emails.sendConfirmation(order, total);
    }
}
```

The imports for `Files` and `Path` have gone, because `OrderService` no longer touches files.

Run `mvn -q test`. It passes. Run `mvn -q compile exec:java` too: the output is exactly what it was in step 2.

Read `checkout` now. It doesn't add anything up, print anything, charge anything or write anything. It **coordinates**: it asks each class for its part, in order. Each of the six classes it uses has one actor who might ask for it to change.

> **Sidebar:** `OrderService` still creates each of its helpers with `new`, and it still has a `switch` on the payment type. Both are deliberate. They're the problems that guides 03 and 05 solve, and they're easier to see once the rest of the noise has gone.

### 9. Make the two changes

Now take the two requests from step 3.

**Marketing's change.** In `EmailNotifier`, replace the body of `sendConfirmation` with:

```java
        System.out.println("To: " + order.customerEmail());
        System.out.println("Subject: Your order " + order.id() + " is confirmed");
        System.out.println("Thanks for your order! We've charged " + total + ".");
        System.out.println("It'll be with you in 3-5 working days.");
```

That's one file. Nothing else in the checkout can have been affected.

**Finance's change.** Prices in the UK include VAT at 20%, so the VAT in a total is one sixth of it. Add a method to `PriceCalculator`, below `subtotal`:

```java
    // Prices include VAT at 20%, so the VAT is a sixth of the total
    public Money vatIncluded(Money total) {
        return new Money(Math.round(total.pence() / 6.0));
    }
```

`Math.round` rounds to the nearest penny: £39.82 ÷ 6 is 663.67p, so £6.64.

In `ReceiptPrinter`, add a `vat` parameter, and print it after the total:

```java
    public void print(Order order, String discountCode, Money subtotal, Money discount, Money total, Money vat) {
```

```java
        System.out.println("Total: " + total);
        System.out.println("VAT included: " + vat);
```

And in `OrderService`, work out the VAT and pass it on:

```java
        Money total = subtotal.minus(discount);
        Money vat = prices.vatIncluded(total);
        receipt.print(order, discountCode, subtotal, discount, total, vat);
```

Finance's change touched finance's two classes, plus one line in the coordinator that connects them. It didn't touch the email, the payment or the file.

### 10. Watch the test catch it, and update it

Run `mvn -q test`. This time it **fails**:

```
org.opentest4j.AssertionFailedError:
expected: <Order ORD-1001 for sam@example.com
  2 x Coffee mug           £17.00
  3 x Earl Grey, 250g      £14.25
  1 x Tea caddy            £12.99
Subtotal: £44.24
Discount (SAVE10): -£4.42
Total: £39.82
Charged £39.82 to card ending 4242
Saved order ORD-1001
To: sam@example.com
Subject: Your order ORD-1001
Thanks for your order! We've charged £39.82.
> but was: <Order ORD-1001 for sam@example.com
  2 x Coffee mug           £17.00
  3 x Earl Grey, 250g      £14.25
  1 x Tea caddy            £12.99
Subtotal: £44.24
Discount (SAVE10): -£4.42
Total: £39.82
VAT included: £6.64
Charged £39.82 to card ending 4242
Saved order ORD-1001
To: sam@example.com
Subject: Your order ORD-1001 is confirmed
Thanks for your order! We've charged £39.82.
It'll be with you in 3-5 working days.
>
```

That's the test doing its job. You changed behaviour, and it noticed. Compare the two outputs. Exactly three lines differ, and they're the three you meant to change. Nothing else moved.

Because this change **is** intended, update the test to expect it. In `CheckoutCharacterisationTest`, add the VAT line after the total:

```java
                Total: £39.82
                VAT included: £6.64
```

and replace the last two lines of the expected email with:

```java
                Subject: Your order ORD-1001 is confirmed
                Thanks for your order! We've charged £39.82.
                It'll be with you in 3-5 working days.
```

Run `mvn -q test`. It passes.

That's the rhythm for the rest of the series: **refactor with the test unchanged**, so any failure is a mistake, and **change behaviour on purpose**, so you read the failure, check it's what you meant, and update the test to match.

---

## Your turn

### Exercise 1: spot it

Read this class. Which actors does it serve? How would you split it?

```java
public class ReportPrinter {

    public void sendMonthlyReport(String managerEmail) {
        List<Sale> sales = new ArrayList<>();
        try (Connection db = DriverManager.getConnection(DB_URL)) {
            ResultSet rows = db.createStatement().executeQuery("SELECT * FROM sales");
            while (rows.next()) {
                sales.add(new Sale(rows.getString("product"), rows.getLong("pence")));
            }
        } catch (SQLException e) {
            throw new RuntimeException(e);
        }

        StringBuilder html = new StringBuilder("<h1>Monthly sales</h1><table>");
        for (Sale sale : sales) {
            html.append("<tr><td>").append(sale.product()).append("</td><td>")
                .append(sale.pence() / 100.0).append("</td></tr>");
        }
        html.append("</table>");

        Mailer.send(managerEmail, "Monthly sales report", html.toString());
    }
}
```

<details>
<summary>Solution</summary>

It serves at least three actors, and the name hides two of them. A class called `ReportPrinter` doesn't sound like it talks to a database or sends email.

| Part | Actor | A change they might ask for |
| --- | --- | --- |
| The SQL query | Whoever runs the database | A new table name, or a move to a different database |
| The HTML | Whoever reads the report (managers, finance) | A new column, a total row, a different layout |
| The email | Whoever runs company email | Sending to a mailing list, or posting to a chat channel instead |

A split that follows those actors:

- **`SalesRepository`**, with `List<Sale> findAll()`. All the SQL lives here.
- **`SalesReportFormatter`**, with `String toHtml(List<Sale> sales)`. It has no database and no email, just data in and text out, which also makes it the easiest part to test.
- **`ReportSender`**, with `send(String to, String html)`.
- A short **`MonthlyReport`** coordinator that calls the three in order, as `OrderService` does now.

There's a bug in the HTML part too: `sale.pence() / 100.0` uses a `double`, so a sale of 10p prints as `0.1`. Once the formatter is its own class, you can fix and test that without a database or an email server.

A split by technical step instead, such as `SqlRunner`, `StringBuilderHelper` and `Sender`, would give the same number of classes but the wrong boundaries. A new report column would still mean finding the right place across several of them.

</details>

### Exercise 2: apply it

Operations want to open the order file in a spreadsheet. They ask for:

- the file to be called `orders.csv`
- a header row, `id,email,total`, written once, when the file is first created
- the total in pounds, such as `39.82`, rather than pence

Make the change. Which classes did you have to edit? Then update the test so it checks the new file. The receipt output in the test shouldn't change.

<details>
<summary>Solution</summary>

Only `FileOrderRepository` changes in `src/main`:

```java
package shop;

import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

public class FileOrderRepository {

    private static final Path FILE = Path.of("orders.csv");
    private static final String HEADER = "id,email,total";

    public void save(Order order, Money total) {
        String pounds = String.format("%d.%02d", total.pence() / 100, total.pence() % 100);
        String line = order.id() + "," + order.customerEmail() + "," + pounds + System.lineSeparator();
        try {
            if (Files.notExists(FILE)) {
                Files.writeString(FILE, HEADER + System.lineSeparator());
            }
            Files.writeString(FILE, line, StandardOpenOption.APPEND);
        } catch (IOException e) {
            throw new UncheckedIOException("Could not save order " + order.id(), e);
        }
        System.out.println("Saved order " + order.id());
    }
}
```

`Files.notExists` checks for the file first, so the header is only written once. After that, `APPEND` adds each order below it. `CREATE` isn't needed any more, because the header line has always created the file by then.

In the test, change the file name:

```java
    private static final Path ORDERS_FILE = Path.of("orders.csv");
```

and replace the last assertion with:

```java
        assertEquals(List.of("id,email,total", "ORD-1001,sam@example.com,39.82"),
                Files.readAllLines(ORDERS_FILE));
```

`readAllLines` returns the file as a list of lines without their line endings, so this check works on every operating system.

The pricing, the discounts, the receipt, the payment and the email weren't touched, and the receipt part of the test still passes unchanged. That's operations' change landing in operations' class.

Run `mvn -q compile exec:java` twice and open `orders.csv`. It has the header once, then two order lines. You can delete the old `orders.txt`.

Guide 02 starts from the code **without** this change, so undo it, or keep a copy and use the Starting code at the top of guide 02.

</details>

---

## Checkpoint

Run `mvn -q test` from `workspace/java-design/solid/`. It prints nothing, which means it passed.

Run `mvn -q compile exec:java`. You should see exactly this:

```
Order ORD-1001 for sam@example.com
  2 x Coffee mug           £17.00
  3 x Earl Grey, 250g      £14.25
  1 x Tea caddy            £12.99
Subtotal: £44.24
Discount (SAVE10): -£4.42
Total: £39.82
VAT included: £6.64
Charged £39.82 to card ending 4242
Saved order ORD-1001
To: sam@example.com
Subject: Your order ORD-1001 is confirmed
Thanks for your order! We've charged £39.82.
It'll be with you in 3-5 working days.
```

Your project should look like this:

```
workspace/java-design/solid/
├── pom.xml
├── .mvn/jvm.config
└── src/
    ├── main/java/shop/
    │   ├── CardPaymentProcessor.java
    │   ├── DiscountPolicy.java
    │   ├── EmailNotifier.java
    │   ├── FileOrderRepository.java
    │   ├── LineItem.java
    │   ├── Main.java
    │   ├── Money.java
    │   ├── Order.java
    │   ├── OrderService.java
    │   ├── PriceCalculator.java
    │   └── ReceiptPrinter.java
    └── test/java/shop/
        └── CheckoutCharacterisationTest.java
```

`OrderService.java`:

```java
package shop;

public class OrderService {

    private final PriceCalculator prices = new PriceCalculator();
    private final DiscountPolicy discounts = new DiscountPolicy();
    private final ReceiptPrinter receipt = new ReceiptPrinter();
    private final CardPaymentProcessor cards = new CardPaymentProcessor();
    private final FileOrderRepository orders = new FileOrderRepository();
    private final EmailNotifier emails = new EmailNotifier();

    public void checkout(Order order, String discountCode, String paymentType, String cardNumber) {
        if (order.items().isEmpty()) {
            throw new IllegalArgumentException("Order " + order.id() + " has no items");
        }

        Money subtotal = prices.subtotal(order);
        Money discount = discounts.discountFor(discountCode, subtotal);
        Money total = subtotal.minus(discount);
        Money vat = prices.vatIncluded(total);
        receipt.print(order, discountCode, subtotal, discount, total, vat);

        switch (paymentType) {
            case "CARD" -> cards.charge(cardNumber, total);
            default -> throw new IllegalArgumentException("Unsupported payment type: " + paymentType);
        }

        orders.save(order, total);
        emails.sendConfirmation(order, total);
    }
}
```

`PriceCalculator.java`:

```java
package shop;

public class PriceCalculator {

    public Money subtotal(Order order) {
        Money subtotal = Money.ZERO;
        for (LineItem item : order.items()) {
            subtotal = subtotal.plus(item.total());
        }
        return subtotal;
    }

    // Prices include VAT at 20%, so the VAT is a sixth of the total
    public Money vatIncluded(Money total) {
        return new Money(Math.round(total.pence() / 6.0));
    }
}
```

`ReceiptPrinter.java`:

```java
package shop;

public class ReceiptPrinter {

    public void print(Order order, String discountCode, Money subtotal, Money discount, Money total, Money vat) {
        System.out.println("Order " + order.id() + " for " + order.customerEmail());
        for (LineItem item : order.items()) {
            System.out.printf("  %d x %-18s %8s%n", item.quantity(), item.name(), item.total());
        }
        System.out.println("Subtotal: " + subtotal);
        if (!discount.equals(Money.ZERO)) {
            System.out.println("Discount (" + discountCode + "): -" + discount);
        }
        System.out.println("Total: " + total);
        System.out.println("VAT included: " + vat);
    }
}
```

`EmailNotifier.java`:

```java
package shop;

public class EmailNotifier {

    public void sendConfirmation(Order order, Money total) {
        System.out.println("To: " + order.customerEmail());
        System.out.println("Subject: Your order " + order.id() + " is confirmed");
        System.out.println("Thanks for your order! We've charged " + total + ".");
        System.out.println("It'll be with you in 3-5 working days.");
    }
}
```

`DiscountPolicy`, `CardPaymentProcessor` and `FileOrderRepository` are as you wrote them in steps 6 and 8. `Money`, `LineItem`, `Order` and `Main` haven't changed since step 2. The test is as in step 4, with the step 10 changes.

---

## Common errors

**The test passes once, then fails with two order lines**

```
org.opentest4j.AssertionFailedError:
expected: <ORD-1001,sam@example.com,3982
> but was: <ORD-1001,sam@example.com,3982
ORD-1001,sam@example.com,3982
>
```

`orders.txt` was left over from an earlier run, probably from `mvn exec:java`, and `checkout` added a second line to it. The test's `@BeforeEach` must delete the file before each test, with `Files.deleteIfExists(ORDERS_FILE)`, as in step 4.

**The test fails, but the expected and actual output look identical**

The difference is in something you can't see: usually trailing spaces, or line endings. Check that the test has `.replace(System.lineSeparator(), "\n")`, from step 4. In a text block, Java also removes spaces at the end of each line, so expected output can't end a line with a space.

**`£` shows as `Â£` in the terminal, but the test passes**

Your terminal isn't showing UTF-8 text. It doesn't affect the code or the test. See the README's [Conventions](README.md#conventions).

**Splitting by technical step instead of by reason to change**

It's tempting to split `checkout` into `Validator`, `Calculator`, `Printer` and `Writer`, one class for each verb. Ask who would change each class. If one change request still means editing several of them, or one of them serves several actors, the boundaries are in the wrong places. `ReceiptPrinter` is a class because finance own what a receipt shows, not because printing is a step.

**Refactoring and changing behaviour in the same step**

If you add the VAT line *while* moving the receipt code into `ReceiptPrinter`, the test fails, and you can't tell which of the two changes broke it. Move the code first with the test passing, then change behaviour as a separate step.

**`file does not contain class shop.Money`**

```
[ERROR] .../src/main/java/shop/CardPaymentProcessor.java:[5,43] cannot access shop.Money
  bad source file: .../src/main/java/shop/Money.java
    file does not contain class shop.Money
    Please remove or make sure it appears in the correct subdirectory of the sourcepath.
```

`Money.java` is missing its `package shop;` line, so it declares a class `Money` in no package, while every other file is looking for `shop.Money`. Every file must start with `package shop;` and be inside the `src/main/java/shop/` folder (or `src/test/java/shop/` for tests). The error is reported against the file that *uses* the class, so look at the "bad source file" line to find the one to fix.

---

## Recap

- The **single responsibility principle**: a class should have one reason to change. Read "reason" as an **actor**, a person or group who might ask for the change, not as "one thing it does".
- A class that serves several actors puts them at risk from each other's changes. Split it so that each actor's code lives in its own class, and their changes land in different files.
- A **cohesive** class is one whose parts change together. If the only name that fits is vague (`Manager`, `Helper`) or needs an "and", it probably isn't cohesive.
- A **characterisation test** records what code does today, so you can tell when you've changed it. Write it before refactoring, and check it can fail.
- **Refactor and change behaviour in separate steps.** Run the test after every refactoring step. When you change behaviour on purpose, read the failure, check it's only what you meant, then update the test.
- After the split, `OrderService` **coordinates**: it calls each class in turn and does no work of its own.

### Interview angle

<details>
<summary>"What is the single responsibility principle?"</summary>

A class should have one reason to change. The common mistake is to read that as "a class should do one thing", which leads to splitting code into tiny pieces by technical step. The better reading, which Robert C. Martin gave later, is that a class should be responsible to one **actor**, a group of people who might ask for it to change. If finance and marketing can both ask for changes to the same class, one team's change can break the other's feature. So you split along the lines of who asks for changes. I'd give an example like a checkout that calculates totals, sends emails and saves orders: three different actors, so three different classes, plus a small coordinator.

</details>

<details>
<summary>"How would you refactor a large class you've been asked to change?"</summary>

First, get it under test, before changing anything. If there are no tests and the class is hard to test, I'd write a characterisation test: run the code with a known input and assert on everything it does that I can observe, such as return values, output and files written, exactly as it is today, even if some of it looks wrong. Then I'd refactor in small steps, extracting one responsibility at a time, running the test after each. Only once the structure is better would I make the behaviour change I was asked for, as its own step. Mixing the two makes failures impossible to diagnose.

</details>

<details>
<summary>"Isn't splitting everything into small classes just more files to navigate?"</summary>

It can be, if the split is by technical step rather than by reason to change. Then one change request still touches several classes, and you've added navigation for nothing. A good split means a typical change request lands in **one** place, so you have *fewer* files to look at per change, even if there are more in total. SRP is a judgement about who changes what, not a rule about class size. A 200-line class that only one team ever changes can be perfectly fine.

</details>

### Further reading

- [The Single Responsibility Principle](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html), by Robert C. Martin: his short post on "reasons to change" meaning people, not tasks
- *Working Effectively with Legacy Code*, by Michael Feathers: where the term "characterisation test" comes from, and the standard book on getting untested code under test
- *Refactoring* (2nd edition), by Martin Fowler: a catalogue of small, safe refactoring steps. "Extract Class" and "Extract Function" are the two this guide used
- [JUnit User Guide](https://docs.junit.org/current/user-guide/): `@Test`, `@BeforeEach`, `@AfterEach` and the assertions

**Simplification to notice:** `ReceiptPrinter.print` now takes six parameters, and every new figure on the receipt will add another. That usually means a type is missing, such as a `Receipt` record holding the figures. The series leaves it as it is, to keep each guide's changes about one principle, but it's a fair thing to fix in your own code.

**Next:** [02: Open/closed](02-open-closed.md). Marketing add two more discount codes, and `DiscountPolicy`'s `if`/`else` chain starts to grow. You'll restructure it so that new discounts are added without editing the code that uses them.

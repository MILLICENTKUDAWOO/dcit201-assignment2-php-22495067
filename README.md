# DCIT 201 Assignment 2 — Object-Oriented Programming Principles in PHP

## a) Student Information
- **Full Name:** Millicent Kudawoo
- **Student ID:** 22495067

## b) Repository Link
- **Public GitHub Repository:** https://github.com/MILLICENTKUDAWOO/dcit201-assignment2-php-22495067

## c) How to Run Each Question
Requires **PHP 8.1 or newer** (for `readonly` properties, constructor property promotion, `match`, and backed `enum`). From the repository root:

```bash
php q1-encapsulation/index.php
php q2-inheritance/index.php
php q3-polymorphism/index.php
php q4-abstraction/index.php
```

Or run inside each folder:
```bash
cd q1-encapsulation && php index.php
cd q2-inheritance && php index.php
cd q3-polymorphism && php index.php
cd q4-abstraction && php index.php
```

## d) Expected Program Outputs
> **Note:** Verify by running each `index.php` locally with PHP 8.1+ and update if any wording differs on your PHP version.

### Question 1 (`q1-encapsulation/index.php`)
```text
=== Q1: Student Academic Record ===
Student: Millicent Kudawoo (22495067)

1. Adding valid scores:
  DCIT 201 (84.5): true
  DCIT 203 (76.0): true
  DCIT 205 (68.0): true
  MATH 121 (42.0): true

2. Rejecting invalid scores and course codes:
  Score > 100 (DCIT 207, 105): false
  Duplicate course (DCIT 201, 90): false
  Bad format (dcit201, 70): false

3. Summary & Grades:
  Course count: 4
  Average: 67.63
  DCIT 201 -> Score: 84.5, Grade: A
  DCIT 203 -> Score: 76, Grade: B+
  DCIT 205 -> Score: 68, Grade: C+
  MATH 121 -> Score: 42, Grade: F
  DCIT 999 -> Grade: N/A

4. Encapsulation error tests:
  Empty name rejected: Name cannot be empty.
  Direct $scores access blocked: Cannot access private property StudentRecord::$scores
  Modifying $studentId blocked: Cannot modify readonly property StudentRecord::$studentId
  Invalid ID rejected: Student ID must be exactly 8 digits.
```

### Question 2 (`q2-inheritance/index.php`)
```text
=== Q2: Campus Shop Products ===
Summaries:
  Peak Milk 400g (FD-002) - GHS 28.50 | Expires: 2026-10-15
  Jasmine Rice 5kg (FD-001) - GHS 120.00 | Expires: 2027-06-30
  Electric Kettle (EL-101) - GHS 180.00 | Warranty: 12 months
  Galaxy A17 (SP-201) - GHS 2500.00 | Warranty: 24 months | Storage: 128GB

Expiry checks (today: 2026-12-28):
  Peak Milk expired? Yes
  Jasmine Rice expired? No

Applying 10% discount to SmartPhone:
  Galaxy A17 (SP-201) - GHS 2250.00 | Warranty: 24 months | Storage: 128GB

Inheritance checks for SmartPhone:
  instanceof ElectronicItem: true
  instanceof Product: true
  Parent class of SmartPhone: ElectronicItem
  Parent class of ElectronicItem: Product
```

### Question 3 (`q3-polymorphism/index.php`)
```text
=== Q3: Checkout Payment Methods ===
  Amount: GHS 200.00 | Method: MTN Mobile Money (0241234567) | Fee: GHS 2.00 | Total: GHS 202.00
  Amount: GHS 200.00 | Method: Card (**** 8472) | Fee: GHS 5.00 | Total: GHS 205.00
  Amount: GHS 200.00 | Method: Cash | Fee: GHS 0.00 | Total: GHS 200.00
  Amount: GHS 200.00 | Method: Bank Transfer (GCB Bank) | Fee: GHS 3.50 | Total: GHS 203.50

Total of all fees: GHS 10.50

Invalid mobile money number test:
  Caught expected exception: Mobile money phone number must be 10 digits starting with 0.
```

### Question 4 (`q4-abstraction/index.php`)
```text
=== Q4: Report Exporters ===

--- CSV Export ---
StudentID,Name,LabScore
22495067,Millicent Kudawoo,92
22495102,Kwame Boateng,85
22495218,Ama Mensah,78
Total records: 3 | Generated on 2026-12-28
Saved CSV to: output/scores.csv

--- Markdown Export ---
# DCIT 201 Lab Scores

| StudentID | Name | LabScore |
| --- | --- | --- |
| 22495067 | Millicent Kudawoo | 92 |
| 22495102 | Kwame Boateng | 85 |
| 22495218 | Ama Mensah | 78 |
Total records: 3 | Generated on 2026-12-28
Saved Markdown to: output/scores.md

--- Abstract class instantiation test ---
Caught expected error: Cannot instantiate abstract class ReportExporter
```

## e) Answers to "In your README" Questions

### Question 1: Encapsulation (`StudentRecord`)
**Difference between `private` and `readonly`:**
- `private` controls **visibility** (who can access the property). Only methods inside the declaring class can read or modify a `private` property.
- `readonly` controls **mutability** (whether the property can be changed after initialization). A `readonly` property can be assigned only once (inside the constructor) and cannot be reassigned anywhere afterward—not even inside the class itself.

**Why `$studentId` is `public readonly` while `$scores` is `private`:**
- `$studentId` is safe for external code to read directly because it is public, and marking it `readonly` guarantees it can never be overwritten once the `StudentRecord` is created (after passing the 8-digit validation).
- `$scores` must be `private` because it is a mutable array that holds grades subject to strict rules (valid course code format, score between 0 and 100, and no duplicate courses). If `$scores` were public, external code could insert invalid scores, overwrite existing grades, or delete records directly without going through `addScore()`.

### Question 2: Inheritance (`Product` Hierarchy)
**Why `SmartPhone` can use `$this->name` but not `$this->sku`:**
- `$name` is declared `protected` in `Product`, which makes it accessible inside `Product` and any subclass (including `ElectronicItem` and `SmartPhone`).
- `$sku` is declared `private` in `Product`, which restricts direct access strictly to `Product` itself. Subclasses must use the inherited `getSku()` method instead.

**Error when trying to override `getSku()` in `FoodItem`:**
> *(Run `php q2-inheritance/index.php` after temporarily adding `public function getSku(): string` to `FoodItem.php` to paste the exact error from your PHP installation.)*

Expected PHP fatal error:
```text
Fatal error: Cannot override final method Product::getSku() in FoodItem.php on line XX
```

**Explanation:**
`getSku()` is marked `final` in `Product`. In PHP, a `final` method cannot be overridden by any subclass. This ensures the SKU returned for every product always comes directly from `Product::$sku` and cannot be altered by subclasses like `FoodItem`.  ### Question 3: Polymorphism (`PaymentMethod` & `checkout()`) **How `checkout()` gives a different result for each object without changing its code:** `checkout()` accepts any object implementing the `PaymentMethod` interface. It does not inspect the concrete class with `if`, `switch`, or `instanceof`. Instead, it calls `$method->getName()` and `$method->getFee($amount)`. At run time, PHP dispatches those calls to the actual object's implementation (`MobileMoney`, `CardPayment`, `CashPayment`, or `BankTransfer`), so each payment type calculates its own fee and formats its own name automatically.

**Supporting a new payment type (e.g., `GiftVoucher`):**
- **What to add:** Create a new class `GiftVoucher implements PaymentMethod` implementing `getName(): string` and `getFee(float $amount): float`, then instantiate and pass it in `index.php`.
- **What NOT to change:** You do **not** need to modify `PaymentMethod`, `checkout()`, or any of the existing payment classes (`MobileMoney`, `CardPayment`, `CashPayment`, `BankTransfer`).

### Question 4: Abstraction (`ReportExporter`, `Exportable`, `Timestampable`)
**Why `export()` is `final` while `formatHeader()` and `formatRow()` are `abstract`:**
This follows the **Template Method** pattern:
- `export()` is `final` so the overall export sequence (header → rows → footer) is locked and consistent across every exporter. Subclasses cannot break or skip steps in the algorithm.
- `formatHeader()` and `formatRow()` are `abstract` because each output format (CSV vs. Markdown) formats columns and rows differently, forcing every concrete subclass to supply its own formatting logic.

**Roles of the interface, abstract class, and trait:**
- **Interface (`Exportable`):** Defines the public contract (`export(array $rows): string` and `getFileExtension(): string`) that any exporter must fulfill so functions like `saveReport(Exportable $e, ...)` can work with any exporter without knowing its class.
- **Abstract class (`ReportExporter`):** Provides the shared state (`$title`, `$date`), shared algorithm (`final export()`), and default footer (`formatFooter()`), while delegating format-specific details (`formatHeader()`, `formatRow()`) to subclasses.
- **Trait (`Timestampable`):** Provides reusable horizontal behavior (`stamp(string $date)`) that can be mixed into `ReportExporter` (or any other unrelated class) without needing inheritance.

## f) AI Tool Usage Statement
I used Gemini (Google's AI assistant) to help draft and structure the PHP classes for Questions 1–4, verify validation and formatting edge cases, generate the sample `output/scores.csv` and `output/scores.md` files, and prepare the explanations in this `README.md`. I will review, run locally with PHP, and understand every line for the lab demo.

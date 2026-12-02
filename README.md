# Packaging Company Management System

## Project Overview
The **Packaging Company Management System** is a software application designed to streamline core business operations for a modern packaging manufacturer and distributor. The system manages staff and client authentication, client/supplier onboarding, packaging inventory (such as corrugated cartons, HDPE bottles, and kraft paper bags), custom-printed bulk orders, quality control inspections, and fleet dispatch tracking.

---

## Phase One: Variable Naming & Data Type Standards

To ensure code readability, consistency, and data integrity across all modules, this project enforces strict variable naming conventions and type selection rules.

### Naming Conventions
- **Clear & Descriptive:** Variable names must clearly state what data they hold.
- **camelCase Format:** The first word starts in lowercase, and every subsequent word begins with an uppercase letter (e.g., `businessPhoneNumber`, `totalOrderCost`).
- **No Spaces or Ambiguous Abbreviations:** Avoid cryptic shorthand (e.g., use `stockQuantity` instead of `stkQty`).
- **Purpose-Driven Data Types:** Data types are chosen based on how the value is processed—not merely whether it contains digits.

---

## Variable Documentation by Module



## Quick Data Type Reference

| Data Type | When to Use |
| :--- | :--- |
| `String` | Text, names, alphanumeric IDs, SKUs, phone numbers, tax PINs, emails, and passwords. |
| `int` | Whole numbers used for counts, stock levels, or quantities. |
| `double` | Measurements, percentages, and monetary figures requiring decimal precision. |
| `boolean` | Binary flags with only two states (`true` or `false`). |
| `Date` / `LocalDate` | Calendar dates requiring validation or lead-time calculations. |

---

## Important Implementation Notes
1. **Digits Do Not Always Mean Numeric Types:** Identifiers like `businessPhoneNumber`, `kraPin`, `staffBadgeNumber`, and `orderNumber` contain digits but are stored as `String` to preserve formatting and leading zeros.
2. **Security:** Never store plain-text passwords in a live database; always apply strong cryptographic hashing (e.g., bcrypt or Argon2).
3. **Financial Precision:** While `double` is used for introductory modeling, production billing modules should use exact decimal types (such as Java's `BigDecimal` or SQL `DECIMAL`) to avoid floating-point rounding errors.
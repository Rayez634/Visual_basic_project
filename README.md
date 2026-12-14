# REMEDIAL PACKAGE AND SUPPLY SYSTEM.

## Project Overview
The Remedial Packaging and Supply System is a simple order and stock system for a packaging manufacturer and distributor in Kenya. it manages bulk orders for corrugated cartons, HDPE bottles, and kraft paper bags. For each order it checks stock availability,calculates the price with volume discounts and 16% VAT , records the payment method, and alerts management when stock falls to the reorder level.

## Problem 
Orders are accepted without checking stock, prices and discounts are applied inconsistently, and restocking happens only after materials run out. This delays deliveries and loses customers.

## Aim 
Provison of a clear , rule-based process that handles packaging orders and material supply accurately from order entry to restock alert.

## Core functions(in scope)
1. User login(staff, with a simple role check:clerk or manager).
2. order entry with input validation
3. Stock check and order approval or rejection
4. Pricing: discount tiers and VAT
5. Payment recording(M-pesa,cash bank transfer)
6. Low-stock alert and restocking

## Out of scope Functions
 1. Real payment integration
 2. GPS fleet tracking, accounting and printing.
---

## Phase One: Variable Naming & Data Type Standards

To ensure code readability, consistency, and data integrity across all modules, this project enforces strict variable naming conventions and type selection rules.

Companion file to control_structures.txt.
Format:  NAME | TYPE | PURPOSE | SAMPLE VALUE | USED BY
Types used: TEXT, INTEGER, DECIMAL, BOOLEAN
"USED BY" lists the control structures (CS1 to CS15) that read.

### Naming Conventions
- **Clear & Descriptive:** Variable names must clearly state what data they hold.
- **camelCase Format:** The first word starts in lowercase, and every subsequent word begins with an uppercase letter (e.g., `businessPhoneNumber`, `totalOrderCost`).
- **No Spaces or Ambiguous Abbreviations:** Avoid cryptic shorthand (e.g., use `stockQuantity` instead of `stkQty`).
- **Purpose-Driven Data Types:** Data types are chosen based on how the value is processed—not merely whether it contains digits.

## Quick Data Type Reference

1. Constant Values - Fixed by business rules, never change while running , examples VAT_RATE, Unit Prices 
2. Input values - Typed or chosen by the user , examples include Username, CustomerName, paymentMethod .
3. Stored values - Held by the system between orders , examples include stockCarton , OrderNumber, stockBottles
4. Calculated Values - worked out from other variables , never typed examples include subtotal,  discountAmount , totalCost.

## Justification by section
1. Constants: keeping VAT, tiers, and prices in one place means a rate change is edited once rather than hunted through the logic. This is the main reason for declaring constants.
2. System control: without keepRunning, the system handles one order and stops. menuChoice drives the choices. inputIsValid is needed for the validation loops.
3. Login: supports the manager/clerk split. A clerk takes orders, but only a manager restocks. loginAttempts stops endless guessing.
4. Order entry: these are the minimum facts needed to identify who ordered what. customerCounty is justified only because delivery depends on location. Remove it if you drop delivery fees.
5. Stock: one stock variable per product, because each product has its own quantity. stockLevel is a working copy, so one set of rules serves all three products.
6. Pricing: the calculation is split into steps so each is visible, and so the discount is shown before VAT. Kenyan VAT applies to the post-discount price. Splitting the steps also lets you explain the logic to an examiner.
7. Payment: mpesaReference links the system to a real transaction. paymentConfirmed stops an unpaid order being released.
Optional sections: each is a separate small decision (pass/fail, status) and not essential to the core.

## CHANGES FROM VERSION 1
- REMOVED : amountPaid, balanceDue, paymentStatus (partial
            payment is out of scope), deliveryFee, deliveryCounty
            (no delivery pricing), availableQuantity (stockLevel
            is shown instead)
- RENAMED : mpesaReference -> paymentReference (also used for
            bank transfers)
- ADDED   : storedPassword, storedRole (login check),
            lineTotal (FOR loop)
- NEW COLUMN: USED BY, so no variable is declared without a use

TOTAL: 12 constants + 42 variables = 54 declarations


## Phase Two: Control Structures

### Purpose
control_structures.txt declares the decision-making and repetition logic
of the Remedial Packaging and Supply System. It uses declarations only
(no program code) and works with variables.txt: every structure uses
only variables declared in that file.

### What changed in this update
- Aligned all 15 control structures with variables_v2.txt (54 declarations:
  12 constants, 42 variables).
- Added the login-check variables (storedPassword, storedRole) used by CS1.
- Renamed mpesaReference to paymentReference. CS10 now uses one reference
  variable for both M-Pesa and bank transfer payments.
- Added lineTotal, used by the FOR loop in CS9 to total each product line
  into orderTotal.
- Removed partial-payment variables (amountPaid, balanceDue, paymentStatus).
  CS10 and CS11 now rely on one flag, paymentConfirmed.
- Removed delivery-fee and availableQuantity variables. On a rejected order,
  CS6 shows stockLevel instead.
- The "assumptions" section at the top of the file is resolved: the
  variables it listed as new are now declared in variables_v2.txt.

### Structure overview
| Part | Structures | Types used |
|------|------------|------------|
| A. Access and menu | CS1 to CS3 | WHILE, IF/ELSE, SWITCH |
| B. Order entry | CS4 to CS6 | WHILE, SWITCH, IF/ELSE |
| C. Pricing | CS7, CS8 | IF/ELSE IF/ELSE, SEQUENCE |
| D. Multi-item orders | CS9 | FOR |
| E. Payment and stock | CS10 to CS12 | SWITCH, WHILE, IF/ELSE |
| F. Restocking | CS13 | WHILE, SWITCH, IF |
| G. Optional modules | CS14, CS15 | IF/ELSE, SWITCH |

### Key design decisions
1. Stock is reduced only after payment is confirmed (CS11, CS12), so
   unpaid orders never remove stock.
2. Discounts are applied before VAT (CS7, CS8), and VAT is charged
   on the discounted amount.
3. Only a user with the "manager" role can restock (CS3, CS13).
4. Login locks after MAX_LOGIN_ATTEMPTS failed attempts (CS1).
5. Quantity and restock inputs are validated in loops (CS4, CS13)
   so that a zero or negative amount is never accepted.

### Scope and limitations
- Payment confirmation is simulated; there is no real M-Pesa or bank
  integration.
- Partial payments, delivery pricing, and fleet tracking are out of scope.
- Two clerks could promise the same stock before either payment is
  confirmed. This is a known limitation of decision 1.
- CS14 (quality check) and CS15 (dispatch status) are optional. If
  removed, also delete Sections 7 and 8 of variables_v2.txt,
  MAX_DEFECT_RATE, and the batchPassed note in CS13.

### Related files
- variables.txt: all constants and variables, with a "Used by" column
  linking each to the structures above.
# Inventory System - Requirement (First Release)

## Summary
A web application for one store. Staff record items and sales, and the
system always shows the correct stock. It replaces manual stock registers.

## Users
| Role        | Can do                                           |
| ----------- | ------------------------------------------------ |
| Admin       | Everything, including creating users             |
| Storekeeper | Create and edit items, adjust stock, view stock  |
| Salesperson | Enter sales, view items and stock                |

## Features in scope

### F1 User creation
- Admin creates a user with full name, email, role and first password.
- Email is unique, ignoring upper and lower case.
- Admin can deactivate a user. A deactivated user cannot log in.
- Users are never deleted, because old sales refer to them.
- Every page except login needs a logged-in user.

### F2 Item entry
- An item has SKU, name, unit, selling price, opening quantity and
  reorder level.
- SKU is unique and cannot change after the item is saved.
- Price and quantities cannot be negative.
- An item can be deactivated. It then cannot be sold.

### F3 Sales entry
- A sale has a date, a number, the salesperson and one or more lines.
- A line has an item, a quantity above zero and a unit price.
- The unit price is copied from the item when the sale is saved. Later
  price changes do not change old sales.
- A sale is refused in full if any line is more than the available stock.
- A saved sale is not edited. Admin can void it with a reason, and the
  stock comes back.

### F4 Stock calculation
- Stock on hand = opening quantity + adjustments in - adjustments out
  - quantity sold + quantity returned by voided sales.
- Every change is stored as a stock movement with item, quantity, type,
  user, time and reference.
- Stock can never be below zero, even when two people sell at once.
- The stock page shows on-hand quantity and marks items at or below
  their reorder level.

## Acceptance checks
| # | Given                          | When                   | Then                      |
| - | ------------------------------ | ---------------------- | ------------------------- |
| 1 | Item A opens with 100          | 30 are sold            | Stock is 70               |
| 2 | Item A has 70                  | 80 are sold            | Sale refused, stock is 70 |
| 3 | Item A has 70                  | The sale of 30 is void | Stock is 100              |
| 4 | Item A has 100                 | Two users sell 60 each | One succeeds, stock is 40 |
| 5 | Item A has 40, reorder is 50   | Stock page is opened   | Item A is marked low      |
| 6 | A Salesperson is logged in     | They open user creation| Access is refused         |

## Out of scope
Purchase orders, suppliers, customer accounts, payments, tax and VAT,
several warehouses, barcodes, mobile app, accounting integration.

## Open questions
- Can a quantity have decimals, for example 2.5 kg?
- Does a sale need a discount in the first release?
- Who may adjust stock: Storekeeper only, or Admin approval too?
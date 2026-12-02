# ER Diagram Workshop – Submission Template

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structure including entities, relationships, attributes, and constraints.

---


# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**  
A popular restaurant wants to manage reservations, orders, and billing.

**Requirements:**  
- Customers can reserve tables or walk in.  
- Each reservation includes date, time, and number of guests.  
- Customers place food orders linked to reservations.  
- Each order contains multiple dishes; dishes belong to categories (starter, main, dessert).  
- Bills generated per reservation, including food and service charges.  
- Waiters assigned to serve reservations.

### ER Diagram:  
<img width="1901" height="1019" alt="image" src="https://github.com/user-attachments/assets/6e16fcbf-1af6-4c85-aae8-ad1c74af0d80" />


## Entities & Attributes

### 1. Customer
- `CustomerID`
- `Name`
- `ContactDetails`
- `TableNumber`

### 2. Table
- `TableID`
- `Location`
- `Status`

### 3. Waiter
- `WaiterID`
- `Name`
- `ContactDetails`

### 4. Order
- `OrderID` *(note: an additional `.OrderID` node appears near the bottom of `Order` in the diagram)*
- `DateTime`
- `Status`
- `TotalAmount`

### 5. Bill
- `BillID`
- `OrderID`
- `TotalAmount`
- `PaymentStatus`

### 6. Supervisor
- `SupervisorID`
- `Name`
- `ContactDetails`

### 7. Chef
- `ChefID`
- `Name`
- `ContactDetails`

### 8. OrderItem
- `OrderItemID`
- `OrderID`
- `FoodItemID`
- `Quantity`
- `Status`

### 9. FoodItem
- `FoodItemID`
- `Name`
- `Description`
- `Category`
- `Price`

---

## Relationships
- **Customer — Has — Table:** Customers are associated with tables (`TableNumber` is also stored on `Customer`).
- **Table — Serves — Waiter:** Waiters serve tables.
- **Table — Belongs to — Order:** Orders are associated with a table.
- **Waiter — Creates — Order:** Waiters take/create customer orders.
- **Order — Contains — OrderItem:** An order consists of one or more ordered items.
- **OrderItem — Refers to — FoodItem:** Each ordered item references a menu item.
- **Chef — Prepares — OrderItem:** Chefs prepare ordered items.
- **Order — Generates — Bill:** A bill is generated for an order.
- **Order — Manages — Supervisor:** Supervisors oversee/manage orders.

---

## Assumptions
1. **Primary & Foreign Keys:** `ID` fields (such as `CustomerID`, `TableID`, `WaiterID`, `OrderID`, `BillID`, `SupervisorID`, `ChefID`, `OrderItemID`, and `FoodItemID`) act as primary identifiers in their respective entities, while `OrderID` and `FoodItemID` in `OrderItem` and `OrderID` in `Bill` also serve as foreign keys in a relational implementation.
2. **Order & Line-Item Structure:** `OrderItem` acts as an associative/line-item entity linking `Order` and `FoodItem`, tracking item-level `Quantity` and preparation `Status` separately from the overall `Order.Status`.
3. **Derived / Denormalized Totals:** `Order.TotalAmount` and `Bill.TotalAmount` represent the total order/bill amount (either calculated from `OrderItem.Quantity * FoodItem.Price` or stored as a snapshot at ordering/billing time).
4. **Table & Customer Tracking:** `Customer` includes a `TableNumber` attribute alongside the `Has` relationship with `Table` and `Belongs to` relationship between `Table` and `Order`, assuming a customer may be linked to a table during a visit while orders tie back to the table.
5. **Staff Responsibilities:** `Waiter` handles table service and order creation, `Chef` handles food preparation at the `OrderItem` level, and `Supervisor` handles supervisory oversight of orders.
6. **Billing & Payments:** Each `Order` can generate a `Bill` with a `PaymentStatus` (e.g., pending, paid, refunded) tracked on the bill rather than a separate payment entity.
7. **Diagram Cleanup Note:** Cardinalities (1:1, 1:N, M:N) are not explicitly labeled on the connectors in the diagram, and there is a duplicate/stray `.OrderID` oval attached to `Order` that should be consolidated into `OrderID` when translating to a schema.


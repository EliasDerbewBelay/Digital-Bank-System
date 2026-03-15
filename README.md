###  Database Design Process

**Project:** Enterprise Bank Management System (Core Ledger)
**Objective:** Design a normalized, secure, and highly available relational database schema.

**Design Methodology:**

1. **Requirements Gathering & Domain Modeling:** Define the core business operations (e.g., customer onboarding, account creation, transaction processing, and branch management).
2. **Conceptual Design (Entity Identification):** Map out the high-level entities (Customers, Accounts, Transactions, Branches) without worrying about database-specific syntax.
3. **Logical Design (Normalization):** Structure the entities into 3rd Normal Form (3NF) to eliminate data redundancy and ensure data integrity. Define primary and foreign keys.
4. **Physical Design (Data Types & Constraints):** Assign specific SQL data types, constraints (CHECK, UNIQUE), and indexing strategies for performance optimization.
5. **Security & Audit Implementation:** Integrate role-based access control (RBAC) entities and immutable audit logs for regulatory compliance.

---

### 🏛️ Entities & Attributes

To keep the system modular and scalable, we will divide the database into distinct operational domains.

#### 1. Infrastructure & Access Domain

* **`Branch`**
* `Branch_ID` (Primary Key, UUID/INT)
* `Branch_Code` (String, e.g., 'ABM-001')
* `Branch_Name` (String, e.g., 'Abma Branch')
* `Address` (String)
* `Phone_Number` (String)


* **`Employee`**
* `Employee_ID` (Primary Key)
* `Branch_ID` (Foreign Key)
* `First_Name` (String)
* `Last_Name` (String)
* `Role` (String - e.g., 'Manager', 'Teller')
* `Email` (String)
* `Password_Hash` (String)



#### 2. Customer Domain

* **`Customer`**
* `Customer_ID` (Primary Key)
* `First_Name` (String)
* `Last_Name` (String)
* `Date_Of_Birth` (Date)
* `National_ID` (String)
* `Email` (String)
* `Phone_Number` (String)
* `Address` (String)
* `KYC_Status` (String - 'Pending', 'Verified', 'Rejected')



#### 3. Core Banking Domain

* **`Account`**
* `Account_ID` (Primary Key)
* `Customer_ID` (Foreign Key)
* `Branch_ID` (Foreign Key)
* `Account_Number` (String)
* `Account_Type` (String - 'Checking', 'Savings')
* `Balance` (Decimal/Numeric - e.g., 15,2)
* `Currency` (String - 'ETB', 'USD')
* `Status` (String - 'Active', 'Dormant', 'Frozen')
* `Created_At` (Timestamp)


* **`Transaction`**
* `Transaction_ID` (Primary Key)
* `Account_ID` (Foreign Key)
* `Transaction_Type` (String - 'Deposit', 'Withdrawal', 'Transfer')
* `Amount` (Decimal/Numeric)
* `Transaction_Date` (Timestamp)
* `Reference_Number` (String)
* `Description` (String)



#### 4. Lending Domain (Optional but Recommended)

* **`Loan`**
* `Loan_ID` (Primary Key)
* `Customer_ID` (Foreign Key)
* `Principal_Amount` (Decimal)
* `Interest_Rate` (Decimal)
* `Term_Months` (Integer)
* `Start_Date` (Date)
* `Status` (String - 'Active', 'Paid', 'Defaulted')



---

### 🔗 Relationships

The relational model is held together by strict cardinalities to ensure data makes logical sense.

1. **Branch to Employee (1:N):** One Branch can have multiple Employees, but an Employee belongs to exactly one primary Branch.
2. **Branch to Account (1:N):** Accounts are domiciled at a specific Branch. One Branch holds many Accounts.
3. **Customer to Account (1:N):** A single Customer can hold multiple Accounts (e.g., a checking and a savings account), but an Account belongs to one primary Customer.
4. **Account to Transaction (1:N):** One Account will have many Transactions over its lifetime. A Transaction record is intrinsically linked to an Account.
5. **Customer to Loan (1:N):** A Customer can take out multiple Loans, but a specific Loan is tied to one Customer.

---

### 🛡️ System Constraints

Constraints are the database's defense mechanism against bad data, application bugs, and unauthorized actions.

* **Primary Key (PK) Constraints:** Every entity must have a unique identifier (e.g., `Account_ID`, `Transaction_ID`) that cannot be NULL.
* **Foreign Key (FK) Constraints:** * Enforce referential integrity. For example, a `Transaction` cannot be inserted if the `Account_ID` does not exist in the `Account` table.
* **Rule:** `ON DELETE RESTRICT` for financial tables. You can never delete a Customer if they have tied Accounts, and you can never delete an Account if it has a Transaction history.


* **Unique Constraints:**
* `Account_Number` in the `Account` table must be strictly unique across the entire database.
* `National_ID` and `Email` in the `Customer` table must be unique.
* `Branch_Code` in the `Branch` table must be unique.


* **Check Constraints:**
* `Balance >= 0`: Unless an account has a specific overdraft facility, the balance cannot drop below zero.
* `Amount > 0`: A transaction amount must always be a positive number (deposits add to the balance, withdrawals subtract, but the logged *amount* itself is strictly positive).
* `Term_Months > 0`: Loan durations must be valid.


* **Default Constraints:**
* `Created_At` defaults to `CURRENT_TIMESTAMP`.
* `Status` in the Account table defaults to `'Active'`.
* `Balance` defaults to `0.00`.

---
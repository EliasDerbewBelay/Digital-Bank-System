# Bank Management System Database Proposal

## 📌 Project Overview
This project presents a comprehensive logical database design for a modern, feature-rich **Bank Management System**[cite: 24]. The architecture is engineered to support core banking operations alongside advanced digital banking features[cite: 25]. The database schema is fully normalized to **Boyce-Codd Normal Form (BCNF)** to ensure zero data redundancy and eliminate anomalies while maintaining high performance and scalability.

### Key Features Supported
* **Organizational Hierarchy:** Multi-branch mapping with distinct departments and self-referential employee reporting lines.
* **Customer Management:** Support for Individual, Corporate, and Joint accounts alongside KYC compliance tracking.
* **Financial Operations:** Multi-currency accounts and transaction processing.
* **Loan Lifecycle:** End-to-end management from application to approval, including collateral tracking and EMI repayment schedules.
* **Digital Access:** Internet and mobile banking portals with Role-Based Access Control (RBAC) and Two-Factor Authentication (2FA) support.
* **Card & Asset Network:** ATM network monitoring and complete debit/credit card lifecycle tracking[cite: 38, 40, 44, 45].
* **Security & Compliance:** Full audit trails logging actions by user ID, entity affected, IP addresses, and timestamps.

---

## 🛠 Database Architecture

### 1. Entities & Attributes
The schema translates complex banking rules into precise relational tables:

| Entity | Primary Key | Key Attributes | Notes |
| :--- | :--- | :--- | :--- |
| **Branch** | `BranchID` | BranchCode (UK), BranchName, IsHeadOffice | Supports head office & regional setups |
| **Department** | `DepartmentID` | DepartmentName, BranchID (FK) [cite: 44] | Organizational hierarchy  |
| **Employee** | `EmployeeID` | FirstName, Salary, DepartmentID (FK), ManagerID (FK) [cite: 44] | Self-referential hierarchy |
| **Customer** | `CustomerID` | CustomerType, KYCStatus, Risk Profile, NationalID (UK) | Supports KYC compliance |
| **Account** | `AccountID` | Account Number (UK), AccountType, Currency, Balance | Multi-currency support |
| **Transaction** | `TransactionID` | TransactionType, Amount, AccountID (FK), To AccountID  | Full audit-ready history |
| **Loan** | `LoanID` | LoanNumber (UK), LoanType, Interest Rate, CustomerID (FK)  | Complete loan lifecycle |
| **Card** | `CardID` | CardNumber (UK), CardType, DailyLimit, AccountID (FK) | Full card lifecycle |
| **Online User** | `UserID` | Username (UK), PasswordHash, Salt, Role | Internet/Mobile banking security |

### 2. Relationships & Cardinality
The ER diagram maps out the following cardinalities:
* **1 : 1** ➡️ `Customer` has `OnlineUser` | `Employee` has `OnlineUser`
* **1 : M** ➡️ `Branch` contains `Department` | `Account` has `Transaction` |`Loan` has `RepaymentSchedule` 
* **M : M** ➡️ `Customer` owns `Account` (Resolved via the `CustomerAccount` junction table)

---

## ⚖️ Normalization Analysis
To provide a strong foundation for secure and efficient banking operations, the schema handles data with rigid normalization checks

* **1NF:** All attributes are strictly atomic, and every table contains a designated primary key.
* **2NF:** No partial dependencies exist. Composite PKs in operational junction tables are fully dependent.
* **3NF:** Zero transitive dependencies (e.g., specific branch details are never stored inside an account).
* **BCNF:** Every determinant functions as a candidate key, satisfying the highest standards of data integrity.

---

## 👥 Authors
* **Elias Derbew** 



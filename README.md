# Bank Management System Database Proposal

## 📌 Project Overview
[cite_start]This project presents a comprehensive logical database design for a modern, feature-rich **Bank Management System**[cite: 24]. [cite_start]The architecture is engineered to support core banking operations alongside advanced digital banking features[cite: 25]. [cite_start]The database schema is fully normalized to **Boyce-Codd Normal Form (BCNF)** to ensure zero data redundancy and eliminate anomalies while maintaining high performance and scalability[cite: 26, 27, 28, 30].

### Key Features Supported
* [cite_start]**Organizational Hierarchy:** Multi-branch mapping with distinct departments and self-referential employee reporting lines[cite: 34, 44].
* [cite_start]**Customer Management:** Support for Individual, Corporate, and Joint accounts alongside KYC compliance tracking[cite: 35, 44].
* [cite_start]**Financial Operations:** Multi-currency accounts and transaction processing[cite: 36, 44, 45].
* [cite_start]**Loan Lifecycle:** End-to-end management from application to approval, including collateral tracking and EMI repayment schedules[cite: 37, 44, 45, 115].
* [cite_start]**Digital Access:** Internet and mobile banking portals with Role-Based Access Control (RBAC) and Two-Factor Authentication (2FA) support[cite: 39, 44, 45].
* [cite_start]**Card & Asset Network:** ATM network monitoring and complete debit/credit card lifecycle tracking[cite: 38, 40, 44, 45].
* [cite_start]**Security & Compliance:** Full audit trails logging actions by user ID, entity affected, IP addresses, and timestamps[cite: 42, 45].

---

## 🛠 Database Architecture

### 1. Entities & Attributes
[cite_start]The schema translates complex banking rules into precise relational tables[cite: 44, 45]:

| Entity | Primary Key | Key Attributes | Notes |
| :--- | :--- | :--- | :--- |
| **Branch** | `BranchID` | [cite_start]BranchCode (UK), BranchName, IsHeadOffice [cite: 44] | [cite_start]Supports head office & regional setups [cite: 44] |
| **Department** | `DepartmentID` | [cite_start]DepartmentName, BranchID (FK) [cite: 44] | [cite_start]Organizational hierarchy [cite: 44] |
| **Employee** | `EmployeeID` | [cite_start]FirstName, Salary, DepartmentID (FK), ManagerID (FK) [cite: 44] | [cite_start]Self-referential hierarchy [cite: 44] |
| **Customer** | `CustomerID` | [cite_start]CustomerType, KYCStatus, Risk Profile, NationalID (UK) [cite: 44] | [cite_start]Supports KYC compliance [cite: 44] |
| **Account** | `AccountID` | [cite_start]Account Number (UK), AccountType, Currency, Balance [cite: 44] | [cite_start]Multi-currency support [cite: 44] |
| **Transaction** | `TransactionID` | [cite_start]TransactionType, Amount, AccountID (FK), To AccountID [cite: 45] | [cite_start]Full audit-ready history [cite: 45] |
| **Loan** | `LoanID` | [cite_start]LoanNumber (UK), LoanType, Interest Rate, CustomerID (FK) [cite: 45] | [cite_start]Complete loan lifecycle [cite: 45] |
| **Card** | `CardID` | [cite_start]CardNumber (UK), CardType, DailyLimit, AccountID (FK) [cite: 45] | [cite_start]Full card lifecycle [cite: 45] |
| **Online User** | `UserID` | [cite_start]Username (UK), PasswordHash, Salt, Role [cite: 45] | [cite_start]Internet/Mobile banking security [cite: 45] |

### 2. Relationships & Cardinality
[cite_start]The ER diagram maps out the following cardinalities[cite: 64, 66]:
* **1 : 1** ➡️ `Customer` has `OnlineUser` | [cite_start]`Employee` has `OnlineUser` [cite: 65]
* **1 : M** ➡️ `Branch` contains `Department` | `Account` has `Transaction` | [cite_start]`Loan` has `RepaymentSchedule` [cite: 65]
* [cite_start]**M : M** ➡️ `Customer` owns `Account` (Resolved via the `CustomerAccount` junction table) [cite: 45, 65]

---

## ⚖️ Normalization Analysis
[cite_start]To provide a strong foundation for secure and efficient banking operations, the schema handles data with rigid normalization checks[cite: 116]:

* [cite_start]**1NF:** All attributes are strictly atomic, and every table contains a designated primary key[cite: 104].
* **2NF:** No partial dependencies exist. [cite_start]Composite PKs in operational junction tables are fully dependent[cite: 105].
* [cite_start]**3NF:** Zero transitive dependencies (e.g., specific branch details are never stored inside an account)[cite: 106].
* [cite_start]**BCNF:** Every determinant functions as a candidate key, satisfying the highest standards of data integrity[cite: 107].

---

## 👥 Authors
* [cite_start]**Elias Derbew** [cite: 8]



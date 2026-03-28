# Advanced Bank Management System - Database Design

**Final Year Project**  
**Database Management System (DBMS)**  
**Prepared by:** [Your Name]  
**Date:** March 28, 2026  

---

## 📋 Project Overview

This project presents a **complete, enterprise-level relational database design** for a modern **Bank Management System**. The system supports core banking operations as well as advanced digital banking features such as internet/mobile banking, multi-currency accounts, ATM network, card management, full loan lifecycle with collateral, repayment scheduling, beneficiaries, and complete audit logging.

The database is **fully normalized to Boyce-Codd Normal Form (BCNF)**, ensuring maximum data integrity, zero redundancy, and high performance.

---

## ✨ Key Features

- Multi-branch hierarchy with departments and employee management
- Support for Individual, Corporate, and Joint customers
- Multi-currency accounts and transactions
- Complete Loan lifecycle (application → collateral → repayment schedule)
- Debit & Credit card management
- Internet & Mobile banking with 2FA and audit trails
- ATM network monitoring
- Beneficiary management for transfers
- KYC compliance and risk profiling
- Full security & compliance logging

---

## 🗂️ Entities and Attributes

| Entity                | Primary Key          | Important Attributes |
|-----------------------|----------------------|----------------------|
| Branch                | BranchID            | BranchCode (UK), BranchName, Address, City, Country, Phone, Email, OpeningDate, IsHeadOffice |
| Department            | DepartmentID        | DepartmentName, BranchID (FK), ManagerEmployeeID (FK) |
| Employee              | EmployeeID          | FirstName, LastName, Position, Salary, HireDate, DepartmentID (FK), BranchID (FK), ManagerID (FK) |
| Customer              | CustomerID          | CustomerType, FirstName/CompanyName, NationalID (UK), KYCStatus, RiskProfile |
| Account               | AccountID           | AccountNumber (UK), AccountType, Currency, Balance, OpenDate, Status, BranchID (FK) |
| CustomerAccount       | (CustomerID + AccountID) | OwnershipPercentage, IsPrimaryOwner, RelationshipType |
| Transaction           | TransactionID       | TransactionType, Amount, Currency, TransactionDate, AccountID (FK), ReferenceNumber (UK) |
| Loan                  | LoanID              | LoanNumber (UK), LoanType, Amount, InterestRate, StartDate, Status, CustomerID (FK) |
| Collateral            | CollateralID        | CollateralType, Description, EstimatedValue, ValuationDate, LoanID (FK) |
| RepaymentSchedule     | RepaymentID         | LoanID (FK), DueDate, AmountDue, AmountPaid, Status |
| Card                  | CardID              | CardNumber (UK), CardType, ExpiryDate, Status, DailyLimit, AccountID (FK) |
| Beneficiary           | BeneficiaryID       | BeneficiaryName, AccountNumberOrIBAN, CustomerID (FK) |
| OnlineUser            | UserID              | Username (UK), PasswordHash, Role, LinkedCustomerID (FK), TwoFactorEnabled |
| ATM                   | ATMID               | ATMCode (UK), Location, BranchID (FK), Status, CashBalance |
| AuditLog              | LogID               | ActionType, PerformedByUserID (FK), Timestamp, IPAddress |

---

## 🔗 Relationships & Cardinality

| Relationship                    | Cardinality | Description |
|-------------------------------|-------------|-----------|
| Branch → Department           | 1 : M       | One branch has many departments |
| Department → Employee         | 1 : M       | Department staffing |
| Employee → Employee           | 1 : M       | Self-referential management hierarchy |
| Branch → ATM                  | 1 : M       | ATM network |
| Customer ↔ OnlineUser         | 1 : 1       | Digital banking access |
| Customer ↔ Account            | M : M       | Joint & corporate accounts (via junction table) |
| Account → Transaction         | 1 : M       | Transaction history |
| Account → Card                | 1 : M       | Debit/Credit cards |
| Customer → Loan               | 1 : M       | Multiple loans per customer |
| Loan → Collateral             | 1 : M       | Loan security |
| Loan → RepaymentSchedule      | 1 : M       | EMI tracking |

---

## 📊 ER Diagram

Copy the code below and paste it into **[mermaid.live](https://mermaid.live)** to view the full ER Diagram.

```mermaid
erDiagram
    BRANCH ||--o{ DEPARTMENT : "contains"
    DEPARTMENT ||--o{ EMPLOYEE : "has"
    EMPLOYEE ||--o{ EMPLOYEE : "manages"
    BRANCH ||--o{ ATM : "has"
    CUSTOMER ||--|| ONLINEUSER : "has"
    EMPLOYEE ||--|| ONLINEUSER : "has"
    CUSTOMER }o--o{ ACCOUNT : "owns"
    ACCOUNT ||--o{ TRANSACTION : "has"
    ACCOUNT ||--o{ CARD : "issues"
    CUSTOMER ||--o{ BENEFICIARY : "maintains"
    CUSTOMER ||--o{ LOAN : "takes"
    LOAN ||--o{ COLLATERAL : "secured_by"
    LOAN ||--o{ REPAYMENTSCHEDULE : "has"
    CUSTOMER ||--o{ CARD : "applies_for"
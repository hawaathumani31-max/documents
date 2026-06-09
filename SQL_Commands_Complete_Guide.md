# SQL Commands Complete Guide
## DDL, DQL, DML, DCL, TCL Commands with Real-World Exercises

---

## Table of Contents
1. [Introduction](#introduction)
2. [DDL - Data Definition Language](#ddl)
3. [DML - Data Manipulation Language](#dml)
4. [DQL - Data Query Language](#dql)
5. [DCL - Data Control Language](#dcl)
6. [TCL - Transaction Control Language](#tcl)
7. [Real-World Exercises](#exercises)
8. [Hands-On Projects](#projects)
9. [Visual Diagrams](#diagrams)

---

## Introduction {#introduction}

SQL (Structured Query Language) commands are organized into five main categories based on their functionality:

```
┌─────────────────────────────────────────────┐
│           SQL COMMAND HIERARCHY              │
├─────────────────────────────────────────────┤
│                                              │
│  DDL ─── Define Database Structure          │
│  DML ─── Manipulate Data (CRUD)             │
│  DQL ─── Query Data (SELECT)                │
│  DCL ─── Control Access & Permissions       │
│  TCL ─── Manage Transactions                │
│                                              │
└─────────────────────────────────────────────┘
```

---

## DDL - Data Definition Language {#ddl}

### Definition
DDL commands define, create, and modify database structures like tables, indexes, schemas, and databases.

### Commands Overview

| Command | Purpose | Rollback? |
|---------|---------|-----------|
| CREATE | Create new database objects | Yes (in transaction) |
| ALTER | Modify existing structures | Yes (in transaction) |
| DROP | Delete database objects | Yes (in transaction) |
| TRUNCATE | Delete all data from table | No (Auto-commit) |
| RENAME | Rename tables/columns | Yes (in transaction) |

### Practical Examples

#### 1. CREATE TABLE

```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY AUTO_INCREMENT,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    Salary DECIMAL(10, 2),
    Department VARCHAR(50),
    HireDate DATE,
    IsActive BOOLEAN DEFAULT TRUE,
    CreatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Real-World Scenario:** A company needs to store employee information in a structured format.

#### 2. ALTER TABLE - ADD COLUMN

```sql
ALTER TABLE Employees
ADD COLUMN PhoneNumber VARCHAR(15);

ALTER TABLE Employees
ADD COLUMN ManagerID INT,
ADD FOREIGN KEY (ManagerID) REFERENCES Employees(EmpID);
```

**Real-World Scenario:** HR department realizes they need to track phone numbers and manager relationships.

#### 3. ALTER TABLE - MODIFY COLUMN

```sql
ALTER TABLE Employees
MODIFY COLUMN Salary DECIMAL(12, 2);

ALTER TABLE Employees
CHANGE COLUMN HireDate JoiningDate DATE;
```

**Real-World Scenario:** Salary structure changes to accommodate larger values; rename columns for clarity.

#### 4. CREATE INDEX

```sql
CREATE INDEX idx_email ON Employees(Email);
CREATE UNIQUE INDEX idx_empid ON Employees(EmpID);
CREATE INDEX idx_dept_salary ON Employees(Department, Salary);
```

**Real-World Scenario:** Speed up searches by email or department-salary combinations.

#### 5. DROP TABLE

```sql
DROP TABLE Employees;
```

**Real-World Scenario:** Remove outdated tables after data migration.

#### 6. TRUNCATE TABLE

```sql
TRUNCATE TABLE Employees;
```

**Real-World Scenario:** Clear all employee data but keep the table structure for a new batch of data.

#### 7. CREATE VIEW

```sql
CREATE VIEW EmployeeSummary AS
SELECT EmpID, FirstName, LastName, Department, Salary
FROM Employees
WHERE IsActive = TRUE;
```

**Real-World Scenario:** Create a simplified view for managers to see only relevant employee data.

---

## DML - Data Manipulation Language {#dml}

### Definition
DML commands manage the actual data in database tables. They handle Create, Read, Update, and Delete (CRUD) operations.

### Commands Overview

| Command | Purpose | Example Use |
|---------|---------|-------------|
| INSERT | Add new records | Add new employee |
| UPDATE | Modify existing records | Update salary |
| DELETE | Remove records | Remove inactive employees |
| MERGE | Combine INSERT/UPDATE | Synchronize data |

### Practical Examples

#### 1. INSERT - Single Record

```sql
INSERT INTO Employees (FirstName, LastName, Email, Salary, Department, HireDate)
VALUES ('John', 'Doe', 'john.doe@company.com', 75000.00, 'IT', '2024-01-15');
```

#### 2. INSERT - Multiple Records

```sql
INSERT INTO Employees (FirstName, LastName, Email, Salary, Department, HireDate)
VALUES 
    ('Jane', 'Smith', 'jane.smith@company.com', 80000.00, 'HR', '2024-02-01'),
    ('Bob', 'Johnson', 'bob.johnson@company.com', 65000.00, 'Sales', '2024-01-20'),
    ('Alice', 'Williams', 'alice.williams@company.com', 95000.00, 'IT', '2024-03-10');
```

**Real-World Scenario:** Onboarding multiple new employees at once.

#### 3. INSERT - From SELECT Statement

```sql
INSERT INTO EmployeeBackup (EmpID, FirstName, LastName, Email, Salary)
SELECT EmpID, FirstName, LastName, Email, Salary
FROM Employees
WHERE Department = 'IT';
```

**Real-World Scenario:** Archive all IT department employees for backup purposes.

#### 4. UPDATE - Single Column

```sql
UPDATE Employees
SET Salary = 85000.00
WHERE EmpID = 1;
```

#### 5. UPDATE - Multiple Columns

```sql
UPDATE Employees
SET Salary = 90000.00, Department = 'Management', IsActive = FALSE
WHERE EmpID = 5;
```

#### 6. UPDATE - Conditional with Formula

```sql
UPDATE Employees
SET Salary = Salary * 1.10
WHERE Department = 'Sales' AND Salary < 70000;
```

**Real-World Scenario:** Give a 10% raise to all sales employees earning less than $70,000.

#### 7. DELETE - Single Record

```sql
DELETE FROM Employees
WHERE EmpID = 10;
```

#### 8. DELETE - Multiple Records (Conditional)

```sql
DELETE FROM Employees
WHERE IsActive = FALSE AND YEAR(CURDATE()) - YEAR(HireDate) > 5;
```

**Real-World Scenario:** Remove inactive employees who have been with the company for more than 5 years.

#### 9. MERGE Statement (SQL Server/Oracle)

```sql
MERGE INTO Employees AS Target
USING EmployeeImport AS Source
ON Target.EmpID = Source.EmpID
WHEN MATCHED THEN
    UPDATE SET Target.Salary = Source.Salary, Target.Department = Source.Department
WHEN NOT MATCHED THEN
    INSERT (EmpID, FirstName, LastName, Email, Salary, Department)
    VALUES (Source.EmpID, Source.FirstName, Source.LastName, Source.Email, Source.Salary, Source.Department);
```

**Real-World Scenario:** Synchronize employee data from an import file with the existing database.

---

## DQL - Data Query Language {#dql}

### Definition
DQL commands retrieve data from the database without modifying it. SELECT is the primary DQL command.

### Commands Overview

| Component | Purpose |
|-----------|---------|
| SELECT | Choose columns to display |
| FROM | Specify source table(s) |
| WHERE | Filter rows based on conditions |
| GROUP BY | Group results by column(s) |
| HAVING | Filter groups (like WHERE for groups) |
| ORDER BY | Sort results |
| JOIN | Combine data from multiple tables |
| LIMIT/OFFSET | Paginate results |

### Practical Examples

#### 1. Basic SELECT

```sql
SELECT FirstName, LastName, Salary, Department
FROM Employees;
```

#### 2. SELECT with WHERE Clause

```sql
SELECT * FROM Employees
WHERE Salary > 70000 AND Department = 'IT';
```

#### 3. SELECT with LIKE Pattern Matching

```sql
SELECT EmpID, FirstName, Email
FROM Employees
WHERE Email LIKE '%@company.com' AND FirstName LIKE 'J%';
```

**Real-World Scenario:** Find all employees with company email addresses whose names start with 'J'.

#### 4. SELECT with ORDER BY

```sql
SELECT FirstName, LastName, Salary
FROM Employees
WHERE IsActive = TRUE
ORDER BY Salary DESC, FirstName ASC;
```

**Real-World Scenario:** Display active employees sorted by salary (highest first), then by name.

#### 5. SELECT with GROUP BY and AGGREGATE Functions

```sql
SELECT 
    Department,
    COUNT(*) AS EmployeeCount,
    AVG(Salary) AS AvgSalary,
    MIN(Salary) AS MinSalary,
    MAX(Salary) AS MaxSalary,
    SUM(Salary) AS TotalSalary
FROM Employees
WHERE IsActive = TRUE
GROUP BY Department
ORDER BY AvgSalary DESC;
```

**Real-World Scenario:** Get salary statistics for each department to analyze payroll distribution.

#### 6. SELECT with HAVING Clause

```sql
SELECT 
    Department,
    COUNT(*) AS EmployeeCount,
    AVG(Salary) AS AvgSalary
FROM Employees
GROUP BY Department
HAVING COUNT(*) > 5 AND AVG(Salary) > 75000
ORDER BY AvgSalary DESC;
```

**Real-World Scenario:** Find departments with more than 5 employees and average salary above $75,000.

#### 7. SELECT with INNER JOIN

```sql
SELECT 
    e.EmpID,
    e.FirstName,
    e.LastName,
    d.DeptName,
    d.DeptLocation
FROM Employees e
INNER JOIN Departments d ON e.Department = d.DeptID
WHERE e.IsActive = TRUE;
```

**Real-World Scenario:** Get employee details along with their department information.

#### 8. SELECT with LEFT JOIN

```sql
SELECT 
    e.FirstName,
    e.LastName,
    COUNT(p.ProjectID) AS ProjectCount
FROM Employees e
LEFT JOIN Projects p ON e.EmpID = p.AssignedEmpID
GROUP BY e.EmpID, e.FirstName, e.LastName
ORDER BY ProjectCount DESC;
```

**Real-World Scenario:** List all employees with the count of projects they're assigned to (including those with no projects).

#### 9. SELECT with DISTINCT

```sql
SELECT DISTINCT Department
FROM Employees
WHERE IsActive = TRUE
ORDER BY Department;
```

**Real-World Scenario:** Get a list of unique departments that have active employees.

#### 10. SELECT with LIMIT and OFFSET

```sql
SELECT FirstName, LastName, Salary
FROM Employees
ORDER BY Salary DESC
LIMIT 10 OFFSET 0;  -- Top 10 highest paid employees

SELECT FirstName, LastName, Salary
FROM Employees
ORDER BY Salary DESC
LIMIT 10 OFFSET 10;  -- Next 10 highest paid employees (Page 2)
```

**Real-World Scenario:** Implement pagination to display top-paid employees.

#### 11. SELECT with Subqueries

```sql
SELECT 
    FirstName, 
    LastName, 
    Salary
FROM Employees
WHERE Salary > (SELECT AVG(Salary) FROM Employees)
ORDER BY Salary DESC;
```

**Real-World Scenario:** Find employees who earn more than the average salary.

#### 12. SELECT with CASE Statement

```sql
SELECT 
    EmpID,
    FirstName,
    LastName,
    Salary,
    CASE 
        WHEN Salary < 60000 THEN 'Junior'
        WHEN Salary BETWEEN 60000 AND 80000 THEN 'Mid-Level'
        WHEN Salary BETWEEN 80001 AND 100000 THEN 'Senior'
        ELSE 'Executive'
    END AS SalaryLevel
FROM Employees
ORDER BY Salary DESC;
```

**Real-World Scenario:** Categorize employees into salary bands for HR analysis.

---

## DCL - Data Control Language {#dcl}

### Definition
DCL commands control user access and permissions to database objects.

### Commands Overview

| Command | Purpose |
|---------|---------|
| GRANT | Give permissions to users/roles |
| REVOKE | Remove permissions from users/roles |
| DENY | Explicitly deny permissions (SQL Server) |

### Permission Types

- SELECT - Read data
- INSERT - Add new records
- UPDATE - Modify records
- DELETE - Remove records
- EXECUTE - Run stored procedures
- ALTER - Modify tables
- CREATE - Create objects
- DROP - Delete objects

### Practical Examples

#### 1. GRANT - Basic Permissions

```sql
-- Give a user SELECT permission on Employees table
GRANT SELECT ON Employees TO 'user1'@'localhost';

-- Give multiple permissions
GRANT SELECT, INSERT, UPDATE ON Employees TO 'user1'@'localhost';
```

#### 2. GRANT - All Permissions on Table

```sql
GRANT ALL PRIVILEGES ON Employees TO 'admin_user'@'localhost';
```

#### 3. GRANT - Database Level Permissions

```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON CompanyDB.* TO 'manager'@'localhost';
```

#### 4. GRANT - CREATE and ALTER Permissions

```sql
GRANT CREATE, ALTER ON CompanyDB.* TO 'dba'@'localhost';
```

**Real-World Scenario:** Database administrator gets permissions to create and modify database structures.

#### 5. GRANT - WITH GRANT OPTION (Allow others to grant permissions)

```sql
GRANT SELECT ON Employees TO 'user2'@'localhost' WITH GRANT OPTION;
```

**Real-World Scenario:** Allow a team lead to grant SELECT access to their team members.

#### 6. REVOKE - Remove Permissions

```sql
REVOKE SELECT, INSERT ON Employees FROM 'user1'@'localhost';
```

#### 7. REVOKE - All Permissions

```sql
REVOKE ALL PRIVILEGES ON Employees FROM 'user1'@'localhost';
```

#### 8. Role-Based Access Control (RBAC)

```sql
-- Create roles
CREATE ROLE hr_role;
CREATE ROLE it_role;
CREATE ROLE manager_role;

-- Grant permissions to roles
GRANT SELECT, INSERT, UPDATE ON Employees TO hr_role;
GRANT SELECT, INSERT, UPDATE, DELETE ON Systems TO it_role;
GRANT SELECT ON Reports TO manager_role;

-- Assign users to roles
GRANT hr_role TO 'hr_user'@'localhost';
GRANT it_role TO 'it_user'@'localhost';
GRANT manager_role TO 'manager_user'@'localhost';
```

**Real-World Scenario:** Implement role-based security where each department has specific permissions.

---

## TCL - Transaction Control Language {#tcl}

### Definition
TCL commands manage transactions to ensure data consistency and integrity.

### Commands Overview

| Command | Purpose |
|---------|---------|
| COMMIT | Save all changes permanently |
| ROLLBACK | Undo all changes since last COMMIT |
| SAVEPOINT | Create checkpoint within transaction |
| SET TRANSACTION | Configure transaction properties |

### Transaction Properties (ACID)

```
A - Atomicity    → All or nothing
C - Consistency  → Data validity maintained
I - Isolation    → Concurrent independence
D - Durability   → Permanent after commit
```

### Practical Examples

#### 1. COMMIT - Basic Transaction

```sql
BEGIN TRANSACTION;

INSERT INTO Employees (FirstName, LastName, Email, Salary, Department)
VALUES ('Michael', 'Brown', 'michael.brown@company.com', 72000.00, 'Finance');

UPDATE Employees SET Salary = Salary * 1.05 WHERE Department = 'IT';

COMMIT;  -- All changes are now permanent
```

**Real-World Scenario:** Ensure both employee addition and salary update happen together, or neither happens.

#### 2. ROLLBACK - Undo Changes

```sql
BEGIN TRANSACTION;

DELETE FROM Employees WHERE EmpID = 7;

-- Realize the deletion was a mistake
ROLLBACK;  -- Employee record is restored
```

**Real-World Scenario:** Accidentally delete data and realize the mistake before committing.

#### 3. SAVEPOINT - Partial Rollback

```sql
BEGIN TRANSACTION;

INSERT INTO Employees (FirstName, LastName, Email, Salary, Department)
VALUES ('Lisa', 'Davis', 'lisa.davis@company.com', 88000.00, 'Marketing');

SAVEPOINT sp1;

UPDATE Employees SET Salary = 95000 WHERE EmpID = 3;

-- Realize salary update was wrong
ROLLBACK TO SAVEPOINT sp1;  -- Only the salary update is undone

UPDATE Employees SET Salary = 89000 WHERE EmpID = 3;  -- Correct salary

COMMIT;  -- New employee is added, salary is corrected
```

**Real-World Scenario:** Create checkpoints within a complex transaction and rollback only problematic steps.

#### 4. ROLLBACK with Nested Transactions

```sql
BEGIN TRANSACTION;

UPDATE Employees SET Salary = Salary * 1.10 WHERE Department = 'IT';
SAVEPOINT BeforeSalesUpdate;

UPDATE Employees SET Salary = Salary * 1.05 WHERE Department = 'Sales';
SAVEPOINT BeforeDeleteOldRecords;

DELETE FROM Employees WHERE IsActive = FALSE AND YEAR(CURDATE()) - YEAR(HireDate) > 10;

-- Something goes wrong with the deletion
ROLLBACK TO SAVEPOINT BeforeDeleteOldRecords;  -- Undo deletion, keep other updates

COMMIT;  -- Only IT and Sales salary increases are saved
```

**Real-World Scenario:** Complex multi-step payroll updates with safety checkpoints.

#### 5. SET TRANSACTION - Read Only

```sql
SET TRANSACTION READ ONLY;

SELECT COUNT(*) FROM Employees;
SELECT * FROM Employees WHERE Salary > 100000;

COMMIT;
```

**Real-World Scenario:** Generate reports without accidentally modifying data.

#### 6. SET TRANSACTION - Isolation Level

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

BEGIN TRANSACTION;
-- All operations here are completely isolated from other transactions
COMMIT;
```

**Real-World Scenario:** Prevent dirty reads, non-repeatable reads, and phantom reads in concurrent environments.

#### 7. Auto-Commit Toggle

```sql
-- Disable auto-commit for batch operations
SET autocommit = 0;

INSERT INTO Employees ...;
INSERT INTO Departments ...;
UPDATE Employees ...;

-- Review changes
SELECT * FROM Employees;
SELECT * FROM Departments;

COMMIT;  -- Save all changes at once

-- Or ROLLBACK; to undo everything
```

---

## Real-World Exercises {#exercises}

### Exercise Set 1: Banking System

**Scenario:** Create a banking system database with accounts, transactions, and customers.

#### Task 1.1: Database Design (DDL)

```sql
-- Create Customers table
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY AUTO_INCREMENT,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    PhoneNumber VARCHAR(15),
    Address VARCHAR(200),
    City VARCHAR(50),
    Country VARCHAR(50),
    JoinDate DATE DEFAULT CURDATE(),
    IsActive BOOLEAN DEFAULT TRUE
);

-- Create Accounts table
CREATE TABLE Accounts (
    AccountID INT PRIMARY KEY AUTO_INCREMENT,
    CustomerID INT NOT NULL,
    AccountType ENUM('Savings', 'Checking', 'Money Market'),
    Balance DECIMAL(15, 2) DEFAULT 0,
    Currency VARCHAR(3) DEFAULT 'USD',
    CreatedDate DATE DEFAULT CURDATE(),
    IsActive BOOLEAN DEFAULT TRUE,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID),
    INDEX idx_customer_id (CustomerID),
    INDEX idx_balance (Balance)
);

-- Create Transactions table
CREATE TABLE Transactions (
    TransactionID INT PRIMARY KEY AUTO_INCREMENT,
    AccountID INT NOT NULL,
    TransactionType ENUM('Deposit', 'Withdrawal', 'Transfer'),
    Amount DECIMAL(15, 2) NOT NULL,
    TransactionDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    Description VARCHAR(200),
    RelatedAccountID INT,
    FOREIGN KEY (AccountID) REFERENCES Accounts(AccountID),
    INDEX idx_account_date (AccountID, TransactionDate)
);

-- Create Interest Rates table
CREATE TABLE InterestRates (
    RateID INT PRIMARY KEY AUTO_INCREMENT,
    AccountType VARCHAR(50),
    InterestRate DECIMAL(5, 3),
    EffectiveDate DATE,
    ExpiryDate DATE
);
```

#### Task 1.2: Data Population (DML)

```sql
-- Insert Customers
INSERT INTO Customers (FirstName, LastName, Email, PhoneNumber, City, Country)
VALUES 
    ('Sarah', 'Johnson', 'sarah.johnson@email.com', '555-0101', 'New York', 'USA'),
    ('Michael', 'Chen', 'michael.chen@email.com', '555-0102', 'San Francisco', 'USA'),
    ('Emma', 'Williams', 'emma.williams@email.com', '555-0103', 'Boston', 'USA'),
    ('James', 'Brown', 'james.brown@email.com', '555-0104', 'Chicago', 'USA');

-- Insert Accounts
INSERT INTO Accounts (CustomerID, AccountType, Balance)
VALUES 
    (1, 'Savings', 15000.00),
    (1, 'Checking', 5500.00),
    (2, 'Money Market', 50000.00),
    (3, 'Savings', 8200.00),
    (4, 'Checking', 3600.00);

-- Insert Transactions
INSERT INTO Transactions (AccountID, TransactionType, Amount, Description)
VALUES 
    (1, 'Deposit', 5000.00, 'Monthly Salary'),
    (1, 'Withdrawal', 500.00, 'ATM Withdrawal'),
    (2, 'Transfer', 2000.00, 'Transfer to Savings'),
    (3, 'Deposit', 10000.00, 'Investment Deposit'),
    (4, 'Withdrawal', 100.00, 'Bill Payment');
```

#### Task 1.3: Complex Queries (DQL)

```sql
-- Query 1: Customer Account Summary
SELECT 
    c.FirstName,
    c.LastName,
    c.Email,
    a.AccountType,
    a.Balance,
    COUNT(t.TransactionID) AS TransactionCount
FROM Customers c
INNER JOIN Accounts a ON c.CustomerID = a.CustomerID
LEFT JOIN Transactions t ON a.AccountID = t.AccountID
WHERE c.IsActive = TRUE AND a.IsActive = TRUE
GROUP BY c.CustomerID, a.AccountID
ORDER BY c.FirstName, a.AccountType;

-- Query 2: Total Balance by Customer
SELECT 
    c.CustomerID,
    c.FirstName,
    c.LastName,
    SUM(a.Balance) AS TotalBalance,
    COUNT(a.AccountID) AS AccountCount
FROM Customers c
INNER JOIN Accounts a ON c.CustomerID = a.CustomerID
WHERE c.IsActive = TRUE
GROUP BY c.CustomerID
HAVING SUM(a.Balance) > 5000
ORDER BY TotalBalance DESC;

-- Query 3: Transaction History with Account Details
SELECT 
    c.FirstName,
    c.LastName,
    a.AccountType,
    t.TransactionType,
    t.Amount,
    t.TransactionDate,
    t.Description,
    a.Balance
FROM Customers c
INNER JOIN Accounts a ON c.CustomerID = a.CustomerID
INNER JOIN Transactions t ON a.AccountID = t.AccountID
WHERE MONTH(t.TransactionDate) = MONTH(CURDATE())
ORDER BY t.TransactionDate DESC;

-- Query 4: Top Accounts by Balance
SELECT 
    c.FirstName,
    c.LastName,
    a.AccountType,
    a.Balance,
    RANK() OVER (ORDER BY a.Balance DESC) AS BalanceRank
FROM Customers c
INNER JOIN Accounts a ON c.CustomerID = a.CustomerID
LIMIT 10;
```

#### Task 1.4: Transaction Management (TCL)

```sql
-- Scenario: Transfer $1000 from Sarah's Checking to her Savings account

BEGIN TRANSACTION;

-- Check current balances
SELECT AccountID, AccountType, Balance 
FROM Accounts 
WHERE CustomerID = 1;

SAVEPOINT CheckBalances;

-- Deduct from Checking Account
UPDATE Accounts 
SET Balance = Balance - 1000.00 
WHERE AccountID = 2;

-- Add to Savings Account
UPDATE Accounts 
SET Balance = Balance + 1000.00 
WHERE AccountID = 1;

SAVEPOINT AfterTransfer;

-- Record transactions
INSERT INTO Transactions (AccountID, TransactionType, Amount, Description, RelatedAccountID)
VALUES 
    (2, 'Withdrawal', 1000.00, 'Transfer to Savings', 1),
    (1, 'Deposit', 1000.00, 'Transfer from Checking', 2);

SAVEPOINT AfterRecording;

-- Verify final balances
SELECT AccountID, AccountType, Balance 
FROM Accounts 
WHERE CustomerID = 1;

-- If everything looks good:
COMMIT;

-- If there's an issue, you could:
-- ROLLBACK TO SAVEPOINT AfterTransfer;
-- ROLLBACK;
```

#### Task 1.5: Access Control (DCL)

```sql
-- Create roles for different users
CREATE ROLE customer_service_role;
CREATE ROLE account_manager_role;
CREATE ROLE report_viewer_role;

-- Grant Customer Service team read-only access
GRANT SELECT ON Customers TO customer_service_role;
GRANT SELECT ON Accounts TO customer_service_role;
GRANT SELECT ON Transactions TO customer_service_role;

-- Grant Account Manager update permissions
GRANT SELECT, INSERT, UPDATE ON Accounts TO account_manager_role;
GRANT SELECT, INSERT ON Transactions TO account_manager_role;
GRANT SELECT ON Customers TO account_manager_role;

-- Grant Report Viewer read-only access to all tables
GRANT SELECT ON Customers, Accounts, Transactions, InterestRates TO report_viewer_role;

-- Assign users to roles
GRANT customer_service_role TO 'csr1'@'localhost';
GRANT account_manager_role TO 'manager1'@'localhost';
GRANT report_viewer_role TO 'analyst1'@'localhost';
```

---

### Exercise Set 2: E-Commerce Platform

**Scenario:** Build an e-commerce database for products, orders, customers, and reviews.

#### Task 2.1: Database Design (DDL)

```sql
-- Create Products table
CREATE TABLE Products (
    ProductID INT PRIMARY KEY AUTO_INCREMENT,
    ProductName VARCHAR(200) NOT NULL,
    Category VARCHAR(100),
    Price DECIMAL(10, 2) NOT NULL,
    StockQuantity INT DEFAULT 0,
    Description TEXT,
    CreatedDate DATE,
    IsActive BOOLEAN DEFAULT TRUE,
    INDEX idx_category (Category),
    INDEX idx_price (Price)
);

-- Create Customers table
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY AUTO_INCREMENT,
    FirstName VARCHAR(100) NOT NULL,
    LastName VARCHAR(100) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    PhoneNumber VARCHAR(15),
    Address VARCHAR(255),
    City VARCHAR(100),
    Country VARCHAR(100),
    PostalCode VARCHAR(20),
    RegistrationDate DATE DEFAULT CURDATE(),
    IsActive BOOLEAN DEFAULT TRUE
);

-- Create Orders table
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY AUTO_INCREMENT,
    CustomerID INT NOT NULL,
    OrderDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    TotalAmount DECIMAL(12, 2),
    Status ENUM('Pending', 'Processing', 'Shipped', 'Delivered', 'Cancelled'),
    ShippingAddress VARCHAR(255),
    ShippingCity VARCHAR(100),
    TrackingNumber VARCHAR(50),
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID),
    INDEX idx_customer_date (CustomerID, OrderDate)
);

-- Create OrderItems table
CREATE TABLE OrderItems (
    OrderItemID INT PRIMARY KEY AUTO_INCREMENT,
    OrderID INT NOT NULL,
    ProductID INT NOT NULL,
    Quantity INT,
    UnitPrice DECIMAL(10, 2),
    TotalPrice DECIMAL(12, 2),
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID),
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID),
    INDEX idx_order_id (OrderID)
);

-- Create Reviews table
CREATE TABLE Reviews (
    ReviewID INT PRIMARY KEY AUTO_INCREMENT,
    ProductID INT NOT NULL,
    CustomerID INT NOT NULL,
    Rating INT CHECK (Rating BETWEEN 1 AND 5),
    ReviewText TEXT,
    ReviewDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    Helpful INT DEFAULT 0,
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID),
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID),
    UNIQUE KEY unique_review (ProductID, CustomerID)
);

-- Create Cart table
CREATE TABLE Cart (
    CartID INT PRIMARY KEY AUTO_INCREMENT,
    CustomerID INT NOT NULL,
    ProductID INT NOT NULL,
    Quantity INT,
    AddedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID),
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID),
    UNIQUE KEY unique_cart (CustomerID, ProductID)
);
```

#### Task 2.2: Data Manipulation (DML)

```sql
-- Insert Products
INSERT INTO Products (ProductName, Category, Price, StockQuantity, Description, CreatedDate)
VALUES 
    ('Laptop Pro 15', 'Electronics', 1299.99, 50, 'High-performance laptop', '2024-01-01'),
    ('Wireless Mouse', 'Electronics', 29.99, 200, 'Bluetooth wireless mouse', '2024-01-05'),
    ('USB-C Cable', 'Accessories', 19.99, 500, '6ft USB-C charging cable', '2024-01-10'),
    ('Monitor 27"', 'Electronics', 399.99, 30, '4K Ultra HD Monitor', '2024-01-15'),
    ('Mechanical Keyboard', 'Electronics', 149.99, 75, 'RGB Mechanical Keyboard', '2024-02-01');

-- Insert Customers
INSERT INTO Customers (FirstName, LastName, Email, PhoneNumber, City, Country)
VALUES 
    ('Alice', 'Anderson', 'alice.anderson@email.com', '555-1001', 'New York', 'USA'),
    ('Bob', 'Bradley', 'bob.bradley@email.com', '555-1002', 'Los Angeles', 'USA'),
    ('Carol', 'Charles', 'carol.charles@email.com', '555-1003', 'Chicago', 'USA');

-- Insert Orders
INSERT INTO Orders (CustomerID, TotalAmount, Status, ShippingCity)
VALUES 
    (1, 1349.97, 'Delivered', 'New York'),
    (1, 449.98, 'Shipped', 'New York'),
    (2, 1299.99, 'Processing', 'Los Angeles'),
    (3, 199.98, 'Pending', 'Chicago');

-- Insert Order Items
INSERT INTO OrderItems (OrderID, ProductID, Quantity, UnitPrice, TotalPrice)
VALUES 
    (1, 1, 1, 1299.99, 1299.99),
    (1, 2, 1, 29.99, 29.99),
    (2, 4, 1, 399.99, 399.99),
    (2, 3, 1, 19.99, 19.99),
    (3, 1, 1, 1299.99, 1299.99),
    (4, 5, 1, 149.99, 149.99),
    (4, 2, 1, 29.99, 29.99);

-- Insert Reviews
INSERT INTO Reviews (ProductID, CustomerID, Rating, ReviewText)
VALUES 
    (1, 1, 5, 'Excellent laptop! Very fast and reliable.'),
    (1, 2, 4, 'Good performance, battery life could be better.'),
    (2, 1, 5, 'Perfect mouse for productivity.'),
    (4, 3, 5, 'Beautiful 4K display, highly recommended!');

-- Add items to cart
INSERT INTO Cart (CustomerID, ProductID, Quantity)
VALUES 
    (1, 5, 1),
    (2, 3, 2),
    (3, 1, 1);
```

#### Task 2.3: Complex Queries (DQL)

```sql
-- Query 1: Sales by Product Category
SELECT 
    p.Category,
    COUNT(DISTINCT oi.OrderID) AS OrderCount,
    SUM(oi.Quantity) AS UnitsSOld,
    SUM(oi.TotalPrice) AS TotalRevenue,
    AVG(p.Price) AS AvgProductPrice
FROM Products p
INNER JOIN OrderItems oi ON p.ProductID = oi.ProductID
INNER JOIN Orders o ON oi.OrderID = o.OrderID
WHERE o.Status IN ('Delivered', 'Shipped')
GROUP BY p.Category
ORDER BY TotalRevenue DESC;

-- Query 2: Customer Purchase Summary
SELECT 
    c.CustomerID,
    c.FirstName,
    c.LastName,
    COUNT(DISTINCT o.OrderID) AS OrderCount,
    SUM(o.TotalAmount) AS TotalSpent,
    AVG(o.TotalAmount) AS AvgOrderValue,
    MAX(o.OrderDate) AS LastOrderDate
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID AND o.Status != 'Cancelled'
GROUP BY c.CustomerID
ORDER BY TotalSpent DESC;

-- Query 3: Top Rated Products
SELECT 
    p.ProductID,
    p.ProductName,
    p.Category,
    p.Price,
    COUNT(r.ReviewID) AS ReviewCount,
    AVG(r.Rating) AS AvgRating,
    SUM(r.Helpful) AS HelpfulCount
FROM Products p
LEFT JOIN Reviews r ON p.ProductID = r.ProductID
WHERE p.IsActive = TRUE
GROUP BY p.ProductID
HAVING AVG(r.Rating) >= 4.0 OR ReviewCount = 0
ORDER BY AvgRating DESC, ReviewCount DESC;

-- Query 4: Inventory Status
SELECT 
    ProductName,
    Category,
    Price,
    StockQuantity,
    CASE 
        WHEN StockQuantity = 0 THEN 'Out of Stock'
        WHEN StockQuantity < 20 THEN 'Low Stock'
        WHEN StockQuantity < 50 THEN 'Medium Stock'
        ELSE 'High Stock'
    END AS StockStatus,
    CASE 
        WHEN StockQuantity = 0 THEN 'URGENT'
        WHEN StockQuantity < 20 THEN 'HIGH'
        WHEN StockQuantity < 50 THEN 'MEDIUM'
        ELSE 'LOW'
    END AS RestockPriority
FROM Products
WHERE IsActive = TRUE
ORDER BY StockQuantity ASC;

-- Query 5: Customer Order Frequency
SELECT 
    c.CustomerID,
    c.FirstName,
    c.LastName,
    COUNT(o.OrderID) AS TotalOrders,
    SUM(o.TotalAmount) AS TotalRevenue,
    CASE 
        WHEN COUNT(o.OrderID) >= 5 THEN 'VIP Customer'
        WHEN COUNT(o.OrderID) >= 3 THEN 'Loyal Customer'
        WHEN COUNT(o.OrderID) >= 1 THEN 'Regular Customer'
        ELSE 'Potential Customer'
    END AS CustomerSegment
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
GROUP BY c.CustomerID
ORDER BY TotalOrders DESC;
```

#### Task 2.4: Update and Delete Operations (DML)

```sql
-- Update inventory after order processing
UPDATE Products
SET StockQuantity = StockQuantity - 1
WHERE ProductID = 1 AND StockQuantity > 0;

-- Update order status
UPDATE Orders
SET Status = 'Shipped', TrackingNumber = 'TRACK123456'
WHERE OrderID = 2;

-- Apply discount to products in a category
UPDATE Products
SET Price = Price * 0.9
WHERE Category = 'Electronics' AND Price > 100;

-- Clear abandoned carts (older than 30 days)
DELETE FROM Cart
WHERE AddedDate < DATE_SUB(NOW(), INTERVAL 30 DAY);

-- Cancel orders for inactive customers
UPDATE Orders
SET Status = 'Cancelled'
WHERE CustomerID IN (SELECT CustomerID FROM Customers WHERE IsActive = FALSE)
AND Status = 'Pending';
```

---

## Hands-On Projects {#projects}

### Project 1: Library Management System

**Objective:** Create a complete library management system with books, members, loans, and fines.

**Requirements:**
1. Design tables for books, members, loans, and fines
2. Populate sample data
3. Query for overdue books
4. Calculate fines
5. Generate member reports

**Implementation Guide:**

```sql
-- Phase 1: DDL - Create Tables

CREATE TABLE Books (
    BookID INT PRIMARY KEY AUTO_INCREMENT,
    Title VARCHAR(255) NOT NULL,
    Author VARCHAR(150),
    ISBN VARCHAR(20) UNIQUE,
    Genre VARCHAR(50),
    PublicationYear INT,
    TotalCopies INT DEFAULT 1,
    AvailableCopies INT DEFAULT 1,
    CreatedDate DATE DEFAULT CURDATE()
);

CREATE TABLE Members (
    MemberID INT PRIMARY KEY AUTO_INCREMENT,
    FirstName VARCHAR(100) NOT NULL,
    LastName VARCHAR(100) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    PhoneNumber VARCHAR(15),
    MembershipDate DATE DEFAULT CURDATE(),
    MembershipEndDate DATE,
    IsActive BOOLEAN DEFAULT TRUE
);

CREATE TABLE Loans (
    LoanID INT PRIMARY KEY AUTO_INCREMENT,
    BookID INT NOT NULL,
    MemberID INT NOT NULL,
    LoanDate DATE DEFAULT CURDATE(),
    DueDate DATE,
    ReturnDate DATE,
    IsReturned BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (BookID) REFERENCES Books(BookID),
    FOREIGN KEY (MemberID) REFERENCES Members(MemberID),
    INDEX idx_member_return (MemberID, IsReturned)
);

CREATE TABLE Fines (
    FineID INT PRIMARY KEY AUTO_INCREMENT,
    LoanID INT NOT NULL,
    MemberID INT NOT NULL,
    FineAmount DECIMAL(8, 2),
    Reason VARCHAR(200),
    CreatedDate DATE DEFAULT CURDATE(),
    IsPaid BOOLEAN DEFAULT FALSE,
    PaidDate DATE,
    FOREIGN KEY (LoanID) REFERENCES Loans(LoanID),
    FOREIGN KEY (MemberID) REFERENCES Members(MemberID)
);

-- Phase 2: DML - Insert Data

INSERT INTO Books (Title, Author, ISBN, Genre, PublicationYear, TotalCopies, AvailableCopies)
VALUES 
    ('The Great Gatsby', 'F. Scott Fitzgerald', '978-0-7432-7356-5', 'Fiction', 1925, 3, 1),
    ('1984', 'George Orwell', '978-0-4511-9949-5', 'Dystopian', 1949, 2, 0),
    ('To Kill a Mockingbird', 'Harper Lee', '978-0-0614-0329-7', 'Fiction', 1960, 2, 2),
    ('The Catcher in the Rye', 'J.D. Salinger', '978-0-3161-7609-5', 'Fiction', 1951, 1, 1);

INSERT INTO Members (FirstName, LastName, Email, PhoneNumber, MembershipEndDate)
VALUES 
    ('John', 'Doe', 'john.doe@email.com', '555-1234', '2025-12-31'),
    ('Jane', 'Smith', 'jane.smith@email.com', '555-5678', '2025-12-31'),
    ('Robert', 'Johnson', 'robert.johnson@email.com', '555-9012', '2025-12-31');

INSERT INTO Loans (BookID, MemberID, LoanDate, DueDate, IsReturned)
VALUES 
    (1, 1, '2024-05-01', '2024-05-15', FALSE),
    (2, 2, '2024-04-15', '2024-04-29', FALSE),
    (3, 1, '2024-04-10', '2024-04-24', FALSE);

-- Phase 3: DQL - Query Overdue Books

SELECT 
    m.MemberID,
    m.FirstName,
    m.LastName,
    m.Email,
    b.Title,
    b.Author,
    l.LoanDate,
    l.DueDate,
    DATEDIFF(CURDATE(), l.DueDate) AS DaysOverdue
FROM Loans l
INNER JOIN Members m ON l.MemberID = m.MemberID
INNER JOIN Books b ON l.BookID = b.BookID
WHERE l.IsReturned = FALSE AND l.DueDate < CURDATE()
ORDER BY DaysOverdue DESC;

-- Phase 4: DML - Calculate and Insert Fines

INSERT INTO Fines (LoanID, MemberID, FineAmount, Reason)
SELECT 
    l.LoanID,
    l.MemberID,
    DATEDIFF(CURDATE(), l.DueDate) * 0.25 AS FineAmount,
    CONCAT('Overdue by ', DATEDIFF(CURDATE(), l.DueDate), ' days')
FROM Loans l
WHERE l.IsReturned = FALSE 
AND l.DueDate < CURDATE()
AND NOT EXISTS (
    SELECT 1 FROM Fines f WHERE f.LoanID = l.LoanID
);

-- Phase 5: TCL - Process Book Return with Transaction

BEGIN TRANSACTION;

-- Update loan
UPDATE Loans
SET IsReturned = TRUE, ReturnDate = CURDATE()
WHERE LoanID = 1;

-- Update book availability
UPDATE Books
SET AvailableCopies = AvailableCopies + 1
WHERE BookID = (SELECT BookID FROM Loans WHERE LoanID = 1);

-- Check for fines
SELECT FineAmount FROM Fines
WHERE LoanID = 1 AND IsPaid = FALSE;

COMMIT;
```

---

### Project 2: Hospital Management System

**Objective:** Build a hospital database for patients, doctors, appointments, and medical records.

**Key Tables:**
- Patients
- Doctors
- Departments
- Appointments
- Medical Records
- Prescriptions

**Sample Queries:**
- Find patients with a specific medical condition
- List doctor schedules
- Generate appointment reports
- Track prescription history

---

## Visual Diagrams {#diagrams}

### Database Relationship Diagram (E-R Model)

```
┌─────────────────────────────────────────────────────────────────────┐
│                    BANKING SYSTEM DATABASE                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌──────────────────┐         ┌──────────────────┐                 │
│  │   CUSTOMERS      │         │    ACCOUNTS      │                 │
│  ├──────────────────┤         ├──────────────────┤                 │
│  │ • CustomerID(PK) │────────▶│ • AccountID(PK)  │                 │
│  │ • FirstName      │    1:M  │ • CustomerID(FK) │                 │
│  │ • LastName       │         │ • AccountType    │                 │
│  │ • Email          │         │ • Balance        │                 │
│  │ • PhoneNumber    │         │ • CreatedDate    │                 │
│  │ • IsActive       │         │ • IsActive       │                 │
│  └──────────────────┘         └──────────────────┘                 │
│                                        │                             │
│                                        │                             │
│                                        ▼ 1:M                         │
│                              ┌──────────────────────┐               │
│                              │   TRANSACTIONS       │               │
│                              ├──────────────────────┤               │
│                              │ • TransactionID(PK)  │               │
│                              │ • AccountID(FK)      │               │
│                              │ • TransactionType    │               │
│                              │ • Amount             │               │
│                              │ • TransactionDate    │               │
│                              │ • RelatedAccountID   │               │
│                              └──────────────────────┘               │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

### SQL Command Execution Flow

```
┌─────────────────────────────────────────────────────────────────┐
│              SQL COMMAND PROCESSING PIPELINE                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  1. PARSING          →  Check SQL syntax validity               │
│       ↓                                                           │
│  2. VALIDATION       →  Verify tables, columns, permissions    │
│       ↓                                                           │
│  3. OPTIMIZATION     →  Create efficient execution plan         │
│       ↓                                                           │
│  4. COMPILATION      →  Convert to machine-readable code        │
│       ↓                                                           │
│  5. EXECUTION        →  Run on database engine                  │
│       ↓                                                           │
│  6. RESULT SET       →  Return rows/affected records            │
│       ↓                                                           │
│  7. CACHING          →  Store query plan for reuse              │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### Transaction State Diagram

```
                    ┌───────────────┐
                    │   STARTED     │
                    └───────┬───────┘
                            │
                    ┌───────▼───────┐
                    │  IN PROGRESS  │
                    └───────┬───────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
    ┌────────┐        ┌────────┐         ┌────────┐
    │ COMMIT │        │ROLLBACK│         │SAVEPOINT
    └────────┘        └────────┘         └────────┘
        │                   │                   │
        │                   │                   │
        ▼                   ▼                   ▼
    ┌──────────┐     ┌──────���───┐      ┌──────────┐
    │ COMMITTED│     │ ABORTED  │      │CHECKPOINT│
    └──────────┘     └──────────┘      └──────────┘

Legend:
COMMIT   → Changes saved permanently
ROLLBACK → Changes discarded, data restored
SAVEPOINT→ Intermediate checkpoint for partial rollback
```

### SQL Commands Classification

```
┌────────────────────────────────────────────────────────────────────┐
│                     SQL COMMANDS (DML, DDL, etc.)                   │
├────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │     DDL      │  │     DML      │  │     DQL      │              │
│  ├──────────────┤  ├──────────────┤  ├──────────────┤              │
│  │ • CREATE     │  │ • INSERT     │  │ • SELECT     │              │
│  │ • ALTER      │  │ • UPDATE     │  │ • WHERE      │              │
│  │ • DROP       │  │ • DELETE     │  │ • JOIN       │              │
│  │ • TRUNCATE   │  │ • MERGE      │  │ • GROUP BY   │              │
│  │ • RENAME     │  │              │  │ • ORDER BY   │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐                                │
│  │     DCL      │  │     TCL      │                                │
│  ├──────────────┤  ├──────────────┤                                │
│  │ • GRANT      │  │ • COMMIT     │                                │
│  │ • REVOKE     │  │ • ROLLBACK   │                                │
│  │ • DENY       │  │ • SAVEPOINT  │                                │
│  └──────────────┘  └──────────────┘                                │
│                                                                      │
└────────────────────────────────────────────────────────────────────┘
```

---

## Summary and Key Takeaways

### DDL - Data Definition Language
- **Purpose:** Define and modify database structures
- **Key Commands:** CREATE, ALTER, DROP, TRUNCATE
- **Use Case:** Database schema design and maintenance
- **Auto-Commit:** Generally auto-commits (except in transactions)

### DML - Data Manipulation Language
- **Purpose:** Modify and manage data
- **Key Commands:** INSERT, UPDATE, DELETE, MERGE
- **Use Case:** Daily data operations and CRUD tasks
- **Transaction Support:** Fully supports transactions

### DQL - Data Query Language
- **Purpose:** Retrieve and analyze data
- **Key Commands:** SELECT with various clauses
- **Use Case:** Reporting, analysis, and data retrieval
- **Transaction Support:** Read-only, no data modification

### DCL - Data Control Language
- **Purpose:** Manage user permissions and access
- **Key Commands:** GRANT, REVOKE
- **Use Case:** Security and access control
- **Granularity:** Can control at database, table, or column level

### TCL - Transaction Control Language
- **Purpose:** Manage transaction integrity and consistency
- **Key Commands:** COMMIT, ROLLBACK, SAVEPOINT
- **Use Case:** Ensure ACID properties in multi-step operations
- **Importance:** Critical for data consistency

---

## Best Practices

1. **Always use transactions** for multiple related operations
2. **Set appropriate isolation levels** for concurrent access
3. **Use indexes** on frequently searched columns
4. **Implement role-based access control (RBAC)**
5. **Regular backups** before major operations
6. **Use parameterized queries** to prevent SQL injection
7. **Test queries** in development before production
8. **Monitor long-running transactions**
9. **Use savepoints** for complex multi-step processes
10. **Document your database schema** thoroughly

---

## Reference Quick Guide

| Task | Command | Example |
|------|---------|---------|
| Create table | CREATE TABLE | `CREATE TABLE Users (ID INT PRIMARY KEY);` |
| Add column | ALTER TABLE ... ADD | `ALTER TABLE Users ADD Email VARCHAR(100);` |
| Delete table | DROP TABLE | `DROP TABLE Users;` |
| Insert data | INSERT INTO | `INSERT INTO Users VALUES (1, 'John');` |
| Update data | UPDATE | `UPDATE Users SET Email='j@mail.com' WHERE ID=1;` |
| Delete data | DELETE FROM | `DELETE FROM Users WHERE ID=1;` |
| Query data | SELECT | `SELECT * FROM Users WHERE ID=1;` |
| Grant permission | GRANT | `GRANT SELECT ON Users TO user1;` |
| Revoke permission | REVOKE | `REVOKE SELECT ON Users FROM user1;` |
| Save changes | COMMIT | `COMMIT;` |
| Undo changes | ROLLBACK | `ROLLBACK;` |
| Create checkpoint | SAVEPOINT | `SAVEPOINT sp1;` |

---

**Document Version:** 1.0
**Last Updated:** 2024
**Author:** SQL Training Program

-- SQL-Task6 --

-- Task 6: Subqueries & Nested Queries --

--  Create Customers Table --
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    CustomerName NVARCHAR(100) NOT NULL,
    Country NVARCHAR(50)
);

--  Create Orders Table --
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    OrderDate DATE,
    CustomerID INT,
    Amount DECIMAL(10,2),
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

-- Insert Sample Data --
INSERT INTO Customers (CustomerID, CustomerName, Country) VALUES
(1, 'Alice', 'USA'),
(2, 'Bob', 'Canada'),
(3, 'Charlie', 'UK'),
(4, 'David', 'Australia');

INSERT INTO Orders (OrderID, OrderDate, CustomerID, Amount) VALUES
(101, '2025-08-01', 1, 250.00),
(102, '2025-08-03', 1, 450.00),
(103, '2025-08-05', 2, 300.00),
(104, '2025-08-07', 5, 500.00); -- CustomerID 5 doesn't exist in Customers

-- Example 1: Scalar Subquery in SELECT

SELECT 
    CustomerID,
    CustomerName,
    (SELECT SUM(Amount) 
     FROM Orders 
     WHERE Orders.CustomerID = Customers.CustomerID) AS TotalSpent
FROM Customers;

-- Example 2: Subquery in WHERE with IN

SELECT CustomerID, CustomerName
FROM Customers
WHERE CustomerID IN (
    SELECT DISTINCT CustomerID
    FROM Orders
    WHERE CustomerID IS NOT NULL
);

-- Example 3: Correlated Subquery in WHERE

SELECT CustomerID, CustomerName
FROM Customers
WHERE (
    SELECT SUM(Amount)
    FROM Orders
    WHERE Orders.CustomerID = Customers.CustomerID
) > (
    SELECT AVG(Amount)
    FROM Orders
);

-- Example 4: Subquery in FROM (Derived Table)

SELECT c.CustomerName, summary.TotalSpent
FROM Customers c
JOIN (
    SELECT CustomerID, SUM(Amount) AS TotalSpent
    FROM Orders
    GROUP BY CustomerID
) AS summary
ON c.CustomerID = summary.CustomerID;

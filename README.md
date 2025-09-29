# SQL-Joins-Inner-Left-Right-Full-
# in this sql database i have created 2 tables customer and orders and performed all joins on it .

create database Hotel;
use Hotel;

create table Customer(
CustomerID int primary key,
CustomerName varchar(255) not null,
Email varchar(255) );

insert into Customer (CustomerID, CustomerName, Email) values
(1, 'Alice Smith', 'alice.smith@example.com'),
(2, 'Bob Johnson', 'bob.johnson@example.com'),
(3, 'Charlie Brown', 'charlie.brown@example.com');

create table Orders (
    OrderID int primary key,
    CustomerID int,
    OrderDate date,
    TotalAmount decimal(10, 2)
);

insert into Orders (OrderID, CustomerID, OrderDate, TotalAmount) values
(101, 1, '2025-09-01', 150.75),
(102, 1, '2025-09-05', 200.00),
(103, 2, '2025-09-02', 75.50),
(104, 3, '2025-09-03', 300.25),
(105, 2, '2025-09-08', 120.00),
(106, 4,  '2025-09-09',405.55);

select Customer.CustomerName , Customer.Email, Orders.OrderDate, Orders.TotalAmount from Customer inner join Orders on 
Customer.CustomerID = Orders.CustomerID;

select C.CustomerName,C.Email, O.TotalAmount  from Customer as C left join Orders as O on C.CustomerID= O.CustomerID;

select * from Customer as C right join Orders as O on  C.CustomerID= O.CustomerID;

select C.CustomerName, C.Email,O.OrderID,O.OrderDate,O.TotalAmount from Customer as C left join Orders  as O on C.CustomerID= O.CustomerID union 
select C.CustomerName, C.Email,O.OrderID,O.OrderDate,O.TotalAmount from Customer as C right join Orders  as O on  C.CustomerID= O.CustomerID where C.CustomerID is null;







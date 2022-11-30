CREATE DATABASE proj4bi;<br>
USE proj4bi;<br><br>

CREATE TABLE Employees (<br>
   Id INT UNIQUE NOT NULL,<br>
   Name VARCHAR(20) NOT NULL,<br>
   Lastname VARCHAR(120) NOT NULL,<br>
   Occupation VARCHAR(80) NOT NULL,<br>
   EntryTime INT NOT NULL,<br>
   DepartureTime INT NOT NULL<br>
);<br><br>

CREATE TABLE Stores (<br>
Id INT UNIQUE NOT NULL,<br>
Name VARCHAR(20) NOT NULL,<br>
Description VARCHAR(20) NOT NULL<br>
);<br><br>

CREATE TABLE Products (<br>
Id INT UNIQUE NOT NULL,<br>
Name VARCHAR(20) NOT NULL,<br>
Price FLOAT NOT NULL,<br>
Description VARCHAR(20) NOT NULL,<br>
Quantity INT NOT NULL,<br>
StoreId INT NOT NULL<br>
);<br><br>

ALTER TABLE Products<br>
ADD FOREIGN KEY (StoreId)<br>
REFERENCES Stores(Id);<br>

INSERT INTO Stores (Id, Name, Description)<br>
VALUES (1, 'Loja 1', 'Descricao loja loja');<br>
INSERT INTO Products (Id, Name, Price, Description, Quantity, StoreId)<br>
VALUES (1, 'Produto 1', 22, 'Descricao produto', 10, 1);<br><br>

CREATE TABLE CleaningTimes (<br>
Id INT UNIQUE NOT NULL,<br>
StartTime TIME NOT NULL,<br>
EndTime TIME NOT NULL,<br>
Employee VARCHAR(30) NOT NULL<br>
);<br><br>

CREATE TABLE MovieTheaters (<br>
Id INT UNIQUE NOT NULL,<br>
Number INT UNIQUE NOT NULL,<br>
NumberSeats INT NOT NULL,<br>
Hall VARCHAR(20) NOT NULL<br>
);
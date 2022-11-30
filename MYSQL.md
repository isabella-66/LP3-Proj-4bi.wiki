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
Description VARCHAR(200) NOT NULL<br>
);<br><br>

CREATE TABLE Products (<br>
Id INT UNIQUE NOT NULL,<br>
Name VARCHAR(20) NOT NULL,<br>
Price FLOAT NOT NULL,<br>
Description VARCHAR(200) NOT NULL,<br>
Quantity INT NOT NULL,<br>
StoreId INT NOT NULL<br>
);<br><br>

ALTER TABLE Products<br>
ADD FOREIGN KEY (StoreId)<br>
REFERENCES Stores(Id);<br>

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
);<br><br>

CREATE TABLE Films (<br>
Id INT UNIQUE NOT NULL,<br>
Title VARCHAR(40) NOT NULL,<br>
Director VARCHAR(100) NOT NULL,<br>
Description VARCHAR(500) NOT NULL,<br>
Ticket INT NOT NULL,<br>
DaySession INT NOT NULL,<br>
MonthSession VARCHAR(20) NOT NULL,<br>
HourSession INT NOT NULL,<br>
MovieTheater INT NOT NULL<br>
);
CREATE DATABASE proj4bi;<br>
USE proj4bi;<br><br>

CREATE TABLE Employees (<br>
   Id INT UNIQUE NOT NULL,<br>
   Name VARCHAR(20) NOT NULL,<br>
   Lastname VARCHAR(120) NOT NULL,<br>
   Occupation VARCHAR(80) NOT NULL,<br>
   EntryTime INT NOT NULL,<br>
   DepartureTime INT NOT NULL<br>
);<br>
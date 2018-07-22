# SQL Constraints
***
> * Ustala reguły dla danych w tabeli
> * Można go zakładać na kolumnę lub na całą tabelę

### Typy
> * **NOT NULL** - nie może być null
> * **UNIQUE** - każda wartość inna
> * **PRIMARY KEY** - kombinacja NOT NULL i UNIQUE
> * **FOREIGN KEY** - identyfikator wiersza/rekordu w innej tabeli
> * **CHECK** - sprawdza, czy wszystkie dane w kolumnie spełniają warunek (condition)
> * **DEFAULT** - ustawia domyślną wartość dla kolumny, jak przekazywany jest null
> * **INDEX** - Używany do przyśpieszania wpisywania i odczytywania danych z tabeli
> Indexy zakłądaj tylko na kolumny, które są często przeszukiwane, bo zapisywanie danych do tabeli z indexami trwa dłużej niż do tabeli bez, bo muszą zostać też przebudowane indexy
***

### AUTOINCREMENT
> Możemy ustawić, żeby jakaś wartość rosła z każdym kolejnym rekordem o określoną liczbę. Np, Id o 5 a nie jak domyślnie o 1

### TYPY DAT
> **MySQL**
> * **DATE** - format YYYY-MM-DD
> * **DATETIME** - format: YYYY-MM-DD HH:MI:SS
> * **TIMESTAMP** - format: YYYY-MM-DD HH:MI:SS
> * **YEAR** - format YYYY or YY

> **SQL Server**
> * DATE - format YYYY-MM-DD
> * DATETIME - format: YYYY-MM-DD HH:MI:SS
> * SMALLDATETIME - format: YYYY-MM-DD HH:MI:SS
> * TIMESTAMP - format: a unique number

# Postaci normalne
***
> **PIERWSZA POSTAĆ**
> * - tabela opisuje jeden obiekt
> * -
> * -
> * -
_**SQL** - Structured Query Language_
> Język używany do komunikowania się z bazą danych

_**T-SQL** - Transact-SQL_
> * Jest to język sql dostosowany do pracy z bazami transakcyjnymi MSSQL
> * Ma inną implementację UPDATE i DELETE od SQL

# Operacje na zbiorach

### UNION
> * Suma zbiorów bez powtórzeń (mamy ABC i CDE, to wynik jest ABCDE)
> * Nie zawierać duplikaty

> **Robimy tak:**

> * SELECT opis, data, email
> * UNION
> * SELECT text as opis, getdate(), kontakt as email

> Jako zwrotka będą połączone zbiory z możliwymi powtórzeniami

### UNION ALL
> * Suma zbiorów z powtórzeniami (mamy ABC i CDE, to wynik jest ABCCDE)
> * Może zawierać duplikaty

> **Robimy tak:**

> * SELECT opis, data, email
> * UNION
> * SELECT text as opis, getdate(), kontakt as email

> Jako zwrotka będą połączone zbiory bez możliwych powtórzeń


### EXCEPT
> * Odejmowanie zbiorów (mamy ABC i CDE, to wynik jest AB)
> * Ze zbioru pierwszego (czyli po lewej stronie od operatora EXCEPT), odejmowane są wszystkie elementy wspólne ze zbiorem drugim (tabeli wynikowej, kwerendy po prawej stronie)
> * Jak w pierwszym zbiorze jest 3 duplikaty a w drugim 2, to w wynikowym nie będzie nic. No a jak w pierwszym jest 5 a w drugim 2, to też nie będzie nic
> * Wywala **WSZYSTKIE** dulpikaty

> **Robimy tak:**

> * SELECT opis, data, email
> * EXCEPT
> * SELECT text as opis, getdate(), kontakt as email

### EXCEPT ALL
> **!!! SQL Server nie posiada metody EXCEPT ALL !!! ale da się ją dopisać**
> * Działa on tak, że jak mamy dwa zbiory i w pierwszym jest 3 duplikaty a w drugim 2, to zostawi tylko jedem element. No a jak w pierwszym jest 5 a w drugim 2, to zostawi 3 elementy

> Możemy go napisać przy pomocy **ROW_NUMBER**



### INTERSECT
> Części wspólna dwóch zbiorów z usunięciem duplikatów
> ABCCCCDDDD i CCDDEEEFFGHI = CD

### INTERSECT ALL
> **!!! SQL Server nie posiada metody INTERSECT ALL !!! ale da się ją dopisać**
> * Robi część wspólną bez usuwania duplikatów

> Możemy go napisać przy pomocy **ROW_NUMBER**

## Kolejność wywoływania działań?
>Taka jak w matematyce

> * **1.** Nawiasy
> * **2.** Mnożenie (INTERESCT)
> * **3.** Pozostałe, czyli (UNION/EXCEPT) w kolejności lini, czyli od góry, do dołu


# Słówka kluczowe
### HAVING
> * Został dodany do sqla, gdyż WHERE nie może być używany z funkcjami agregującymi
> * W 90% przypadków sprawdza się używanie HEAVING po GROUP BY, a WHERE przed

### DISTINCT
> Wybiera wartości bez powtórzeń

### IS
> * Sprawdza, czy coś jest danego typu
> * Najczęściej stosowane do **IS NULL**

### AS
> Nadaje alias na nazwę np. kolumny

# Funkcje

### COUNT()
> Zwraca liczbę wierszy pełniającą zadane kryteria

### AVG()
> Zwraca średnią wartość kolumn numerycznych

### SUM()
> Zwraca sumę kolumn numerycznych

### COALESCE(someValue, alternateValue)/IFNULL(someValue, alternateValue)
> Zwraca wartość alternateValue jeżeli someValue jest NULL

### ISNULL(someValue, alternateValue)
> Zwraca wartość alternateValue jak someValue jest NULL

### COALESCE()
> Zwraca sumę kolumn numerycznych

### NVL()
> Zwraca sumę kolumn numerycznych

# Joiny

### INNER JOIN?
> * Jak nie określimy typu joina, to brany jest z domysłu
> * Bierze tylko te rekordy, które występują w obydwu tabelach

### LEFT JOIN?
> * bierze wszystkie rekordy z tabeli po lewo i do nich wyświetla te z prawej
> * jak nie znajdzie rekordów w prawej tabeli odpowiednich dla tych z lewe, to wyświetli **NULL**

### RIGHT JOIN?
> * tak jak LEFT JOIN, tylko w drugą stronę
> * bierze wszystkie rekordy z tabeli po prawo i do nich wyświetla te z lewej
> * jak nie znajdzie rekordów w lewej tabeli odpowiednich dla tych z prawej, to wyświetli **NULL**

### FULL JOIN?
> * łączy w sobie efekt zastosowania **LEFT JONI** i **RIGHT JOIN**.
> * najpierw łączy te same, a potem wybiera z lewej, te które nie mają pary z prawej i dopisuje nulle. Potem bierze te z prawej, które nie mają pary z lewej i dopisuje nulle
> * ogólnie bierze wszystkie rekordy, tyle, że jak lewo/prawo brakuje dopasowania, to wrzuca nulle

### CROSS JOIN?
> * każdy rekord z każdym
> * jak w lewe tabeli jest 5 a w prawej 10, to otrzymamy 50
> * domyślny, kiedy nie ma WHERE i robimy po prostu select * from user, order

### SELF JOIN
> * pojęcie czysto reoretyczne
> * oznacza stosowanie joinów w obrębie tej samej tabeli
> * jest to łączenie klolumn w obrębie jednej tabeli
> * możemy robić where w przypadku tej samej tabeli robiąc dwa różne FROM. Np. do znalezienie użytkowników z tym samym miastem

**OUTER** -> LEFT OUTER JOIN, RIGHT OUTER JOIN, FULL OUTER JOIN
> * jest słówkiem opcjonalnym i czy z outer, czy bez join oznacza to samo


# Operatory
### Logiczne
> * **ALL** - jak wszystkie spałniają warunek
> * WHERE column_name operator ALL (SELECT column_name FROM table_name WHERE condition);

> * **AND** - i

> * **ANY/SOME** - jak którykolwiek spełnia warunek
> * WHERE column_name operator ANY (SELECT column_name FROM table_name WHERE condition);

> * **EXISTS** - jak subquery zwróci jeden lub więcej rekordów 
> * (WHERE EXISTS (SELECT ProductName FROM Products WHERE SupplierId = Suppliers.supplierId AND Price < 20);)

> * **OR** - lub
> * **LIKE** - jeżeli maczuje wzorzec
> * **IN** - przynależność elementu do zbioru (WHERE `id` IN (1,2,3,4,5))

> * **BETWEEN** - przynależność elementu do danego przedziału (numbers, text, or dates)
> * between działa <= x >=. wybiera również wartości początkowe i końcowe zakresu
> * (WHERE `id` BETWEEN 1 AND 5)

> * **NOT** - zaprzeczenie. Można łączyć ze wszystkimi powyższymi

### PRZESZUKIWANIE CIĄGU ZNAKÓW
> * symbol “%” – dowolna liczba znaków
> * symbol “_” – zstępuje jeden dowolny znak
> * zakres [a-z] dowlony znak od a do z
> * zakres [abc] a lub b lub c
> * zakres [^a-g]  nie jest znakiem z zakresu a-g
> * zakres [^abc] nie jest ani a ani b ani c

> * wyrażenie LIKE '_[ab]_[^cde]%[g-z]' oznacza, że na początku dowolny znak, potem a lub b, potem znowu dowolny potem inny niż c,d,e potem dowolny ciąg i kończący znak z zakresu g-z


### POZOSTAŁE
> * + , – , * , / – dodawanie, odejmowanie, mnożenie, dzielenie
> * || - łączenie dwu wartości tekstowych
> * '> , >= , = , < , <= , (<> lub !=) - róźne , ^= 

# DELETE vs TRUNCATE vs DROP
> * **truncate** - nie tworzy danych, które pozwoliłyby na rollback per wiersz, a chyba jedynie per tabela, albo wcale, chyba, że rollback będziemy tworzyli w tym samym zapytaniu w obrębie tej samej transakcji. Jest dużo szybsze. Nie może mieć WHERE. Wywala wszystkie rekordy
> * **delete** - usuwa wiersz po wierszu i loguje usuwanie wiersz po wierszu. Jest bezpieczniejsze, przywracalne i wolniejsz. Może usuwać wiersz po wierszu. Można używac w nim klausuli WHERE
> * **DROP** - wywala tabelę. Nie tworzy logów, nie da się zrobić roll back na dropie

# CASCADE
> wywala dane powiązane automatycznie ze wszystkich tabel

# INSTRUKCJA SWITCH W SQL:
> **CASE**
 
> * --SELECT imie, nazwisko, wiek,
> * --CASE
> * -----WHEN wiek < 30 THEN 'Młodszy developer'
> * -----WHEN wiek > 30 THEN 'Starszy developer'
> * -----ELSE 'Pracownik ma 30 lat'
> * --END
> * --FROM pracownicy;

# Funkcje wbudowane
> * -----
> * -----
> * -----
> * -----

# Komentarze
> * --to jest komentarz
> * /* to jest komentarz */

# Typy danych
> * https://www.w3schools.com/sql/sql_datatypes.asp

# Cenne Uwagi
> * **NIGDY** nie porównuj w SQL nulla przy pomocy znaku **=** od tego jest **is**. Dzieje się tak, bo NULL w SQL reprezentuje wartość nieznaną. Jak nie znasz wartości, to do czego byś nie porównał wynikiem będzie **=**.
> * Tak samo jak porównujesz wartości, w których może wystąpić **NULL**. Zawsze zabezpiecz się na wypadek jego wystąpienia przy pomocy **AND IS NOT NULL** lub coś podobnego

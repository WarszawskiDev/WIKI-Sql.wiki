_**T-SQL** - Transact-SQL_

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

### SELF JOIN
> * ciekawosta
> * jest to łączenie klolumn w obrębie jednej tabeli
> * Stosujemy je zawsze jak robimy prostego selecta z tabeli, tyle, że nie zapisujemy tego jawnie

**OUTER** -> LEFT OUTER JOIN, RIGHT OUTER JOIN, FULL OUTER JOIN
> * jest słówkiem opcjonalnym i czy z outer, czy bez join oznacza to samo
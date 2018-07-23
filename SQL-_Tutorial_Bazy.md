# SQL Constraints
***
> * Ustala reguły dla danych w tabeli
> * Można go zakładać na kolumnę lub na całą tabelę

### Typy Constraints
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
> **Skutki stosowania postaci normalnych
> * mniejsza liczba danych
> * łatwiejsza edycja obiektów (łatwiejsz zarządzanie bazą)
> * czasami spowalnia szybkość wywoływania zapytań, ale czasami też przyśpiesza (im więcej joinów, tym wolniej)
> * bardziej efektywne składowanie tabel na dysku
> * lepsze zarządzanie transakcjami (szybsze updatey, mniej blokad)

> **PIERWSZA POSTAĆ NORMALNA**
> * każde pole przechowuje jedną informację
> * wartości atrybutów są elementarne (atomowe, niepodzielne) – każda kolumna jest wartością skalarną (atomową), a nie macierzą lub listą czy też czymkolwiek, co posiada własną strukturę
> * nie zawiera kolekcji (powtarzających się grup informacji)
> * kolejność wierszy może być dowolna (znaczenie danych nie zależy od kolejności wierszy)
> * jest zdefiniowany klucz relacji (klucz główny - unikalny)
> * Wszystkie atrybuty niekluczowe są w zależności funkcyjnej od klucza

> **DRUGA POSTAĆ NORAMALNA**
> * baza jest w pierwszej postaci normalnej i
> * każda tabela powinna przechowywać dane dotyczące tylko konkretnej klasy obiektów (dane o kliencie i zamówieniu w różnych kolumnach)
> * kolumny opisujące inne obiekty, powinny trafić do właściwych encji (tabel) w których te obiekty będziemy przechowywać.

> **TRZECIA POSTAĆ NORAMALNA**
> * kolumna informacyjna nie należąca do klucza nie zależy też od innej kolumny informacyjnej
> * czyli jak masz np tabelę gdzie jest id zamówienia, cena przedmiotu, ilość przedmiotów i łączna wartość, to łączną wartość można wywalić, bo zależy od dwóch innych kolumn informacyjnych
> * czasami łamiemy tą zasadę, jak mamy np. skomplikowane/trudne wyliczenia zajmujące dużo czasu

> **TRZECIA I PÓŁ POSTAĆ NORMALNA**
> * Dane w 
> *

> **CZWARTA POSTAĆ NORAMLNA**
> * raczej już czysta teoria
> * 

> **PIĄTA POSTAĆ NORAMLNA**
> * czysta teoria

# Indexy
> **Czym jest index?** Indeks jest specjalną strukturą danych wprowadzoną w celu zwiększenia prędkości wykonywania operacji na tabeli. Indeks w bazie danych jest odpowiednikiem spisu treści w książce

> **Podział ze względu na liczbę wskazań**
> * **Indeks gęsty** (dense) – zawiera wpis dla każdej wartości klucza wyszukiwania, czyli dla każdego rekordu
> * **Indeks rzadki** (sparse) – posiada wpis jedynie dla niektórych wartości wyszukiwania (np. bloków)

> **Rodzaje indexów**

> * **PRIMARY KEY**
> * Domyślnie jest to CLUSTERED index na tabeli. W momencie tworzenia tabeli klucza UNIQUE INDEX jest jedynym CLUSTERED indexem, bo po nim są sortowane dane w bazie
> * Możemy zdjąć CLUSTERED z primary ręcznie i zrobić CLUSTERED na innej kolumnie. Wtedy nie będzie ona sortowana po primary, a po tym nowym clustered
> * Primary jest identyfikatorem każdego wiersza w tabeli. Nie może być pusty ani powtarzalny
> * Służy do wiązania dwóch tabel

> * **CLUSTERED**
> * Tabela jest domyślnie posortowana na podstawie tego indexu
> * Indeks zgrupowany przetrzymuje fizycznie w swojej strukturze (drzewiastej) posortowane po kolumnie/kolumnach, rekordy w danej tabeli
> * Możemy to porównać do książki telefonicznej (posortowana po nazwisku a następnie po imieniu odbiorcy)
> * każda tabela może posiadać maksymalnie jeden indeks zgrupowany, bo nie istnieje możliwość posortowania tabeli w dwóch różnych formach (fizycznie nie możliwe)

> * **NONCLUSTERED**
> * nie przetrzymuje fizyczne danych tabeli, a jedynie wskaźniki do nich
> * nie jest integralną częścią tabeli
> * dane w tabeli nie muszą być posortowane, ponieważ posortowany jest sam indeks, a wskaźniki i tak wskażą odpowiednie wiersze
> * można go porównać do spisu treści w książce. Rozdziały na spisie są posortowane, ale wskazują numer strony w książce, a nie samą treść stron/rozdziałów

### Views and materialiedViews
> * **Widok** - jest to wirtualna tabela zawierająca dane taki podzbiór danych z tabeli/wielu tabel
> * **Materialised View** - jest to rozszerzenie widoku o trzymanie go jako tabelę. Dzięki czemu nie musi być przebudowywany w pełni za każdym razem/zapytaniem. Buduje się trochę na podstawie danych z logów, dlatego działa szybciej. Można ustawić mu interwał co jaki ma się przebudowywać. Fajny do raportów np. dziennych.

### Trigger
> * SQL server posiada takie triggery, że jak w jednej tabeli coś się zmieni, to wywoływany jest trigger i wykonuje on akcję na innej tabeli

###  User defined functions
> * Jak mamy jakieś działania, które powtarzamy, to możemy sobie napisać swoją własną funkcję i jej najzwyczajniej w świecie używać

### Sub-Query
> Jest to wtedy, gdy w jedynm query mamy inne query. Przykładem jest gdy robimy selecta, potem robomy where Id ID (i tutaj w nawiasach jest kolejny select, którego nazywamy sub-query)

### funkcja kontra procedura składowana
> * **Funkcja**
> * musi mieć conajmniej jeden parametr
> * musi zwracać wartość
> * nie może niczego zmieniać. Nie może dodawać, usuwać ani midyfikować danych w tabelach

> * **Procedura**
> * nie musi mieć parametrów
> * nie musi zwracać wartość
> * może zmieniać tabele. Może dodawać, usuwać, midyfikować dane w tabelach

###  Types of User defined functions
> * **Scalar Functions** - zwracają unit, np inta, varchara
> * **Inline Table valued functions** - zwracają tabelę jako result
> * **Multi statement valued functions** - zwracają tabelę jako result

### czym jest CLAUSE
> * Where
> * Having

### Collation
> * są to te wszystkie kody ASCII ich pochodne typu UTF-8 itp. itd.

### Typy collation sensitive
> * Case Sensitivity – A and a and B and b.
> * Accent Sensitivity - ą, ę, umlut itp. itd.
> * Kana Sensitivity – Japanese Kana characters
> * Width Sensitivity – Single byte character and double byte character

# Transakcyjność SQL

### Czym jest transakcja?
> * umozliwia współbieżny dostęp do zawartości bazy danych, dostarczając niezbędnych mechanizmów synchronizacji
> * integruje kilka operacji w jedną niepodzielną całość
> * albo się wykona wszystko, a jak nie wykona się wszystko, to całość zostanie wycofana

### Własne transakcje
 możemy sami pisać transakcje. Możemy przy nich pomagać sobie blokiem Try---catch i to co robimy wrzucać w TRY, a w CATCH wrzucić rollback na wypadek niepowodzenia

### Blokady
> * Dla zapobiegania konfliktom używa się wewnętrznie blokowania dostępu do elementów danych używanych przez transakcję

### Rodzaje blokad
> * cała baza danych
> * pojedyncza relacja
> * blok wierszy
> * pojedynczy wiersz

### Rodzaje transakcji
> * Bezpośrednie (direct)
> * Konwersacyjne — kilkakrotna wymiana informacji klient/serwer
> * Wiązane (chained) – wymagają przechowywania kontekstu
> * Zagnieżdżone
> * Długotrwałe
> * Kolejkowane – wykonywane z opóźnieniem, np. w celu grupowania

### Poziomy izolacji transakcji
> Jak ustawiać: **SET TRANSACTION ISOLATION LEVEL
    [READ COMMITTED | SERIALIZABLE];**

> Poziom izolacji opisuje tylko, jak dana transakcja chce widzieć bazę danych (nie dotyczy więc bezpośrednio innych transakcji)

**Poziomy**
> * **serializable (szeregowalne)** - wyniki współbieżnie realizowanych zapytań muszą być identyczne z wynikami tych samych zapytań realizowanych szeregowo (pełna izolacja)
> * **read committed** – transakcja może odczytywać tylko wiersze zapisane
> * **read uncommitted** – jedna transakcja może odczytywać wiersze, na których działają inne transakcje (najniższy poziom izolacji)
> * **repeatable read** – transakcja nie może czytać ani zapisywać na wierszach odczytywanych lub zapisywanych w innej transakcji

> * **MSSQL** ma chyba tylko serializable i read committed
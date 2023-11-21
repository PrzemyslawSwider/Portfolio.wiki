Stworzenie przykładowej tabeli przechowującej dane o pracownikach (imię, nazwisko, data urodzenia, kwota wynagrodzenia oraz początek i koniec zatrudnienia), widok zmaterializowany prezentujący aktualnie zatrudnionych pracowników oraz widok – raport pokazujący liczbę pracowników zatrudnionych w kolejnych latach.


Środowisko:
- Windows 11 Home x64
- Microsoft SQL Server Management Studio 19

----------------------------------------------------------------------------------
-- Tworzenie tabeli Pracownicy
----------------------------------------------------------------------------------

<code>CREATE TABLE Pracownicy
(
prac_id NCHAR(3) NOT NULL PRIMARY KEY,
prac_imie NCHAR(20) NOT NULL,
prac_nazwisko NCHAR(50) NOT NULL,
prac_data_urodzenia DATE NOT NULL,
prac_wynagrodzenie_brutto NCHAR(10) NOT NULL,
prac_zatrudnienie DATE NOT NULL,
prac_zwolnienie DATE NULL,

);</code>

----------------------------------------------------------------------------------
-- Wypełnienie tabeli Pracownicy
----------------------------------------------------------------------------------

<code>INSERT INTO Pracownicy(prac_id, prac_imie, prac_nazwisko, prac_data_urodzenia, prac_wynagrodzenie_brutto, prac_zatrudnienie, prac_zwolnienie)
VALUES('JK', 'Jan', 'Kowalski', '1992-04-15', '5000 zł', '2018-09-10', '2019-09-01');
INSERT INTO Pracownicy(prac_id, prac_imie, prac_nazwisko, prac_data_urodzenia, prac_wynagrodzenie_brutto, prac_zatrudnienie, prac_zwolnienie)
VALUES('AC', 'Agnieszka', 'Cuber', '1994-06-17', '4500 zł', '2018-01-16', NULL);
INSERT INTO Pracownicy(prac_id, prac_imie, prac_nazwisko, prac_data_urodzenia, prac_wynagrodzenie_brutto, prac_zatrudnienie, prac_zwolnienie)
VALUES('AN', 'Adam', 'Nowak', '1996-08-19', '4700 zł', '2018-01-02', '2020-06-12');
INSERT INTO Pracownicy(prac_id, prac_imie, prac_nazwisko, prac_data_urodzenia, prac_wynagrodzenie_brutto, prac_zatrudnienie, prac_zwolnienie)
VALUES('SZ', 'Sylwia', 'Zych', '1998-10-21', '4000 zł', '2022-03-23', NULL);
INSERT INTO Pracownicy(prac_id, prac_imie, prac_nazwisko, prac_data_urodzenia, prac_wynagrodzenie_brutto, prac_zatrudnienie, prac_zwolnienie)
VALUES('BD', 'Beata', 'Dudek', '1993-05-16', '5800 zł', '2020-04-12', NULL);
INSERT INTO Pracownicy(prac_id, prac_imie, prac_nazwisko, prac_data_urodzenia, prac_wynagrodzenie_brutto, prac_zatrudnienie, prac_zwolnienie)
VALUES('RK', 'Robert', 'Korab', '1988-01-11', '7000 zł', '2019-08-01', NULL);
INSERT INTO Pracownicy(prac_id, prac_imie, prac_nazwisko, prac_data_urodzenia, prac_wynagrodzenie_brutto, prac_zatrudnienie, prac_zwolnienie)
VALUES('VR', 'Valentino', 'Rossi', '1983-07-06', '8000 zł', '2019-01-30', '2021-04-18');
INSERT INTO Pracownicy(prac_id, prac_imie, prac_nazwisko, prac_data_urodzenia, prac_wynagrodzenie_brutto, prac_zatrudnienie, prac_zwolnienie)
VALUES('PS', 'Przemysław', 'Saleta', '1981-11-21', '10000zł', '2021-11-14', '2023-11-16');
INSERT INTO Pracownicy(prac_id, prac_imie, prac_nazwisko, prac_data_urodzenia, prac_wynagrodzenie_brutto, prac_zatrudnienie, prac_zwolnienie)
VALUES('SK', 'Sebastian', 'Kaleta', '1970-02-15', '1500 zł', '2023-01-01', NULL);
INSERT INTO Pracownicy(prac_id, prac_imie, prac_nazwisko, prac_data_urodzenia, prac_wynagrodzenie_brutto, prac_zatrudnienie, prac_zwolnienie)
VALUES('SC', 'Samuel', 'Colt', '1968-07-19', '1814 USD', '2023-03-04', NULL);</code>

----------------------------------------------------------------------------------
-- Tworzenie widoku aktualnych pracowników
----------------------------------------------------------------------------------

<code>CREATE VIEW Aktualni_pracownicy
AS
SELECT prac_imie,prac_nazwisko,prac_wynagrodzenie_brutto
FROM Pracownicy
WHERE prac_zwolnienie IS NULL ;</code>

----------------------------------------------------------------------------------
-- Raport pokazujący liczbę pracowników zatrudnionych w kolejnych latach
----------------------------------------------------------------------------------

<code>CREATE VIEW Liczba_zatrudnionych_w_danym_roku
AS
SELECT (DATEPART(yy, prac_zatrudnienie)) as Rok_zatrudnienia, COUNT(*) as liczba_zatrudnionych
FROM Pracownicy
Group BY prac_zatrudnienie </code>

<code>SELECT rok_zatrudnienia, COUNT(*) as Zatrudnieni
FROM Liczba_zatrudnionych_w_danym_roku
GROUP BY rok_zatrudnienia ;</code>
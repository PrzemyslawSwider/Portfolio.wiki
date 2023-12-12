## Środowisko:
* Windows 11 Home x64
* Microsoft SQL Server Management Studio 19



# 📌Tworzenie tabel i definiowanie kluczy głównych:

<code>
CREATE TABLE [dbo].[Adresy](
	[kl_adres_id] [varchar](10) NOT NULL,
	[kl_miasto] [varchar](50) NULL,
	[kl_woj] [varchar](20) NULL,
	[kl_kod] [varchar](10) NULL,
	[kl_kraj] [varchar](50) NULL,
	[kl_ulica] [varchar](20) NULL,
 CONSTRAINT [PK_Adresy] PRIMARY KEY CLUSTERED 
</code>
<code>
CREATE TABLE [dbo].[ElementyZamowienia](
	[zam_numer] [int] NOT NULL,
	[zam_element] [int] NOT NULL,
	[prod_id] [varchar](10) NOT NULL,
	[ilosc] [int] NOT NULL,
	[cena_elem] [decimal](8, 2) NOT NULL,
 CONSTRAINT [PK_ElementyZamowienia] PRIMARY KEY CLUSTERED 
</code>
<code>
CREATE TABLE [dbo].[Klienci](
	[kl_id] [varchar](10) NOT NULL,
	[kl_nazwa] [varchar](50) NOT NULL,
	[kl_adres_id] [varchar](10) NULL,
	[kl_kontakt] [varchar](50) NULL,
	[kl_email] [varchar](255) NULL,
 CONSTRAINT [PK_Klienci] PRIMARY KEY CLUSTERED 
</code>
<code>
CREATE TABLE [dbo].[Produkty](
	[prod_id] [varchar](10) NOT NULL,
	[wyt_id] [varchar](10) NOT NULL,
	[prod_nazwa] [varchar](255) NOT NULL,
	[prod_cena] [decimal](8, 2) NOT NULL,
	[prod_opis] [nvarchar](1000) NULL,
 CONSTRAINT [PK_Produkty] PRIMARY KEY CLUSTERED 
</code>
<code>
CREATE TABLE [dbo].[TypPlatnosci](
	[typ_platnosci_id] [varchar](10) NOT NULL,
	[typ_platnosci] [varchar](50) NOT NULL,
 CONSTRAINT [PK_TypPlatnosci] PRIMARY KEY CLUSTERED 
</code>
<code>
CREATE TABLE [dbo].[Wytworcy](
	[wyt_id] [varchar](10) NOT NULL,
	[kategoria_wyt_id] [varchar](10) NOT NULL,
	[wyt_nazwa] [varchar](50) NOT NULL,
	[wyt_adres] [varchar](50) NULL,
	[wyt_miasto] [varchar](50) NULL,
	[wyt_woj] [varchar](5) NULL,
	[wyt_kod] [varchar](10) NULL,
	[wyt_kraj] [varchar](50) NULL,
 CONSTRAINT [PK_Wytworcy] PRIMARY KEY CLUSTERED 
</code>
<code>
CREATE TABLE [dbo].[WytworcyKategorie](
	[kategoria_wyt_id] [varchar](10) NOT NULL,
	[kategoria_nazwa] [varchar](50) NOT NULL,
 CONSTRAINT [PK_WytworcyKategorie] PRIMARY KEY CLUSTERED 
</code>
<code>
CREATE TABLE [dbo].[Zamowienia](
	[zam_numer] [int] NOT NULL,
	[zam_data] [datetime] NOT NULL,
	[kl_id] [varchar](10) NOT NULL,
	[typ_platnosci_id] [varchar](10) NOT NULL,
 CONSTRAINT [PK_Zamowienia] PRIMARY KEY CLUSTERED 
</code>
<code>
![Diagram](https://live.staticflickr.com/65535/53390780834_eb5af3269a_o.jpg)

* Tabela Klienci zawiera zbiór klientów ( w tym przypadku sklepów detalicznych) z oddzielną powiązaną tabelą na dane teleadresowe.
* Tabela Produkty określa stan magazynowy poszczególnych produktów.
* Tabela Wytworcy to zbiór danych o dostawcach towarów z wyszczególnioną osobno tabelą do klasyfikacji kategorii produktów jaką dostarcza - te kategorie to materiały , narzędzia oraz modele .
* Tabela Zamowienia przechowuje zamówienia klienta ( ale nie konkretne elementy) Powiązana tabela TypPlatnosci  określa rodzaj płatności.
* Tabela ElementyZamowienia przechowuje listy elementów wchodzących w skład poszczególnych zamówień.


# 📌Wypełnienie tabel:
<code>
INSERT [dbo].[Adresy] ([kl_adres_id], [kl_miasto], [kl_woj], [kl_kod], [kl_kraj], [kl_ulica]) VALUES (N' Monterów', N'Warszawa', N'MAZ', N' 00-281', N'Polska', N' Monterów 12')
INSERT [dbo].[Adresy] ([kl_adres_id], [kl_miasto], [kl_woj], [kl_kod], [kl_kraj], [kl_ulica]) VALUES (N'Jednorożca', N'Gdańsk', N'POM', N'81-299', N'Polska', N'Jednorożca 1')
INSERT [dbo].[Adresy] ([kl_adres_id], [kl_miasto], [kl_woj], [kl_kod], [kl_kraj], [kl_ulica]) VALUES (N'Kilińskieg', N'Gdańsk', N'POM', N'80-452', N'Polska', N'Jana Kilińskiego 4')
INSERT [dbo].[Adresy] ([kl_adres_id], [kl_miasto], [kl_woj], [kl_kod], [kl_kraj], [kl_ulica]) VALUES (N'Narcyzowa', N'Gdynia', N'POM', N'81-653', N'Polska', N'Narcyzowa 1/20')
INSERT [dbo].[Adresy] ([kl_adres_id], [kl_miasto], [kl_woj], [kl_kod], [kl_kraj], [kl_ulica]) VALUES (N'Szefki', N'Gdynia', N'POM', N' 81-584', N'Polska', N'Szefki 2d/b8')
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20005, 1, N'AB01', 10, CAST(73.99 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20005, 2, N'BO10', 15, CAST(99.00 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20006, 1, N'AB01', 12, CAST(73.99 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20006, 2, N'MS02', 10, CAST(64.00 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20006, 3, N'BO10', 10, CAST(99.00 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20007, 1, N'BO10', 9, CAST(99.00 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20007, 2, N'SKHT01', 8, CAST(95.99 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20007, 3, N'CJN01', 100, CAST(9.99 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20007, 4, N'BLS01', 100, CAST(4.00 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20007, 5, N'NITC01', 5, CAST(25.00 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20008, 1, N'NITC01', 15, CAST(25.00 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20008, 2, N'BO10', 5, CAST(99.00 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20008, 3, N'SKHT01', 10, CAST(95.99 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20008, 4, N'CJN01', 60, CAST(9.99 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20008, 5, N'BLS01', 100, CAST(4.00 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20009, 1, N'SKHT01', 20, CAST(95.99 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20009, 2, N'CJN01', 50, CAST(9.99 AS Decimal(8, 2)))
INSERT [dbo].[ElementyZamowienia] ([zam_numer], [zam_element], [prod_id], [ilosc], [cena_elem]) VALUES (20009, 3, N'BLS01', 250, CAST(4.00 AS Decimal(8, 2)))
INSERT [dbo].[Klienci] ([kl_id], [kl_nazwa], [kl_adres_id], [kl_kontakt], [kl_email]) VALUES (N'1001', N'Modelmania', N'Kilińskieg', N'MAGDALENA KOWALCZYK', N'mkowalczyk@modelmania.pl')
INSERT [dbo].[Klienci] ([kl_id], [kl_nazwa], [kl_adres_id], [kl_kontakt], [kl_email]) VALUES (N'1002', N'Modelarski.eu', N'Jednorożca', N'MICHAŁ KWITA', N'sprzedaz@modelarski.eu')
INSERT [dbo].[Klienci] ([kl_id], [kl_nazwa], [kl_adres_id], [kl_kontakt], [kl_email]) VALUES (N'1003', N'Futurex', N'Szefki', N'JANUSZ NOWICKI', N'jnowicki@futurex.pl')
INSERT [dbo].[Klienci] ([kl_id], [kl_nazwa], [kl_adres_id], [kl_kontakt], [kl_email]) VALUES (N'1004', N'SK Model', N' Monterów', N'BARNABA TKACKI', N'barnabasklep@skmodel.pl')
INSERT [dbo].[Klienci] ([kl_id], [kl_nazwa], [kl_adres_id], [kl_kontakt], [kl_email]) VALUES (N'1005', N'Battle-models', N'Narcyzowa', N'MARIAN SKONIECZNY', N'mskonieczny@onet.pl')
INSERT [dbo].[Produkty] ([prod_id], [wyt_id], [prod_nazwa], [prod_cena], [prod_opis]) VALUES (N'AB01', N'ZVD01', N'7017 Airbus ', CAST(73.99 AS Decimal(8, 2)), N'Model samolotu pasażerskiego')
INSERT [dbo].[Produkty] ([prod_id], [wyt_id], [prod_nazwa], [prod_cena], [prod_opis]) VALUES (N'BLS01', N'CHE01', N'Kołek balsowy', CAST(4.00 AS Decimal(8, 2)), N'Średnica 12 mm')
INSERT [dbo].[Produkty] ([prod_id], [wyt_id], [prod_nazwa], [prod_cena], [prod_opis]) VALUES (N'BO10', N'ZVD01', N'7010 Boeing 747', CAST(99.00 AS Decimal(8, 2)), N'Model airlinera')
INSERT [dbo].[Produkty] ([prod_id], [wyt_id], [prod_nazwa], [prod_cena], [prod_opis]) VALUES (N'CJN01', N'CHE01', N'Klej cyjanoakrylowy gęsty', CAST(9.99 AS Decimal(8, 2)), N'Magic glue 20g')
INSERT [dbo].[Produkty] ([prod_id], [wyt_id], [prod_nazwa], [prod_cena], [prod_opis]) VALUES (N'EXC01', N'HBZ01', N'Excel-Pęseta', CAST(21.00 AS Decimal(8, 2)), N'Pęseta o długości 117 mm')
INSERT [dbo].[Produkty] ([prod_id], [wyt_id], [prod_nazwa], [prod_cena], [prod_opis]) VALUES (N'MS02', N'ZVD01', N'4802 German WWII', CAST(64.00 AS Decimal(8, 2)), N'Model myśliwca z czasów II WŚ')
INSERT [dbo].[Produkty] ([prod_id], [wyt_id], [prod_nazwa], [prod_cena], [prod_opis]) VALUES (N'NITC01', N'CHE01', N'Nitrocellon', CAST(25.00 AS Decimal(8, 2)), N'500g , lakier do impregnacji modeli')
INSERT [dbo].[Produkty] ([prod_id], [wyt_id], [prod_nazwa], [prod_cena], [prod_opis]) VALUES (N'NKRK02', N'HBZ01', N'Nóż krążkowy', CAST(43.00 AS Decimal(8, 2)), N'Średnica ostrza 44,5mm')
INSERT [dbo].[Produkty] ([prod_id], [wyt_id], [prod_nazwa], [prod_cena], [prod_opis]) VALUES (N'SKHT01', N'RVL01', N'04664 Sukhoi T-50', CAST(95.99 AS Decimal(8, 2)), N'Model Myśliwca')
INSERT [dbo].[TypPlatnosci] ([typ_platnosci_id], [typ_platnosci]) VALUES (N'ODB', N'Przy odbiorze')
INSERT [dbo].[TypPlatnosci] ([typ_platnosci_id], [typ_platnosci]) VALUES (N'PRZ', N'Przelew')
INSERT [dbo].[Wytworcy] ([wyt_id], [kategoria_wyt_id], [wyt_nazwa], [wyt_adres], [wyt_miasto], [wyt_woj], [wyt_kod], [wyt_kraj]) VALUES (N'ABR01', N'MOD', N'Aber', N'Platynowa 15', N'Marki', N'MAZ', N'00-444', N'Polska')
INSERT [dbo].[Wytworcy] ([wyt_id], [kategoria_wyt_id], [wyt_nazwa], [wyt_adres], [wyt_miasto], [wyt_woj], [wyt_kod], [wyt_kraj]) VALUES (N'ACA01', N'MOD', N'Academy', N'Akacjowa 2b/8', N'Słupsk', N'POM', N'78-421', N'Polska')
INSERT [dbo].[Wytworcy] ([wyt_id], [kategoria_wyt_id], [wyt_nazwa], [wyt_adres], [wyt_miasto], [wyt_woj], [wyt_kod], [wyt_kraj]) VALUES (N'CHE01', N'MAT', N'Chematic', N'Bohaterów AK 89', N'Rzeszów', N'PDK', N'12-311', N'Polska')
INSERT [dbo].[Wytworcy] ([wyt_id], [kategoria_wyt_id], [wyt_nazwa], [wyt_adres], [wyt_miasto], [wyt_woj], [wyt_kod], [wyt_kraj]) VALUES (N'HBZ01', N'NRZ', N'Hobby Zone', N'Koralowa 9c', N'Kraków', N'MŁP', N'34-111', N'Polska')
INSERT [dbo].[Wytworcy] ([wyt_id], [kategoria_wyt_id], [wyt_nazwa], [wyt_adres], [wyt_miasto], [wyt_woj], [wyt_kod], [wyt_kraj]) VALUES (N'RVL01', N'MOD', N'Revell', N'Zawodowa 9', N'Warszawa', N'MAZ', N'00-222', N'Polska')
INSERT [dbo].[Wytworcy] ([wyt_id], [kategoria_wyt_id], [wyt_nazwa], [wyt_adres], [wyt_miasto], [wyt_woj], [wyt_kod], [wyt_kraj]) VALUES (N'ZVD01', N'MOD', N'Zvezda', N'Swarożyca 33', N'Białystok', N'PDL', N'55-322', N'Polska')
INSERT [dbo].[WytworcyKategorie] ([kategoria_wyt_id], [kategoria_nazwa]) VALUES (N'MAT', N'Materiały')
INSERT [dbo].[WytworcyKategorie] ([kategoria_wyt_id], [kategoria_nazwa]) VALUES (N'MOD', N'Modele')
INSERT [dbo].[WytworcyKategorie] ([kategoria_wyt_id], [kategoria_nazwa]) VALUES (N'NRZ', N'Narzędzia')
INSERT [dbo].[Zamowienia] ([zam_numer], [zam_data], [kl_id], [typ_platnosci_id]) VALUES (20005, CAST(N'2019-01-03 00:00:00.000' AS DateTime), N'1001', N'ODB')
INSERT [dbo].[Zamowienia] ([zam_numer], [zam_data], [kl_id], [typ_platnosci_id]) VALUES (20006, CAST(N'2019-02-01 00:00:00.000' AS DateTime), N'1003', N'PRZ')
INSERT [dbo].[Zamowienia] ([zam_numer], [zam_data], [kl_id], [typ_platnosci_id]) VALUES (20007, CAST(N'2018-09-30 00:00:00.000' AS DateTime), N'1004', N'ODB')
INSERT [dbo].[Zamowienia] ([zam_numer], [zam_data], [kl_id], [typ_platnosci_id]) VALUES (20008, CAST(N'2018-11-06 00:00:00.000' AS DateTime), N'1005', N'PRZ')
INSERT [dbo].[Zamowienia] ([zam_numer], [zam_data], [kl_id], [typ_platnosci_id]) VALUES (20009, CAST(N'2018-11-29 00:00:00.000' AS DateTime), N'1001', N'ODB')
</code>

# 📌Definiowanie kluczy obcych:
<code>
ALTER TABLE [dbo].[ElementyZamowienia]  WITH CHECK ADD  CONSTRAINT [FK_ElementyZamowienia_Produkty] FOREIGN KEY([prod_id])
REFERENCES [dbo].[Produkty] ([prod_id])
ALTER TABLE [dbo].[ElementyZamowienia] CHECK CONSTRAINT [FK_ElementyZamowienia_Produkty]
ALTER TABLE [dbo].[ElementyZamowienia]  WITH CHECK ADD  CONSTRAINT [FK_ElementyZamowienia_Zamowienia] FOREIGN KEY([zam_numer])
REFERENCES [dbo].[Zamowienia] ([zam_numer])
ALTER TABLE [dbo].[ElementyZamowienia] CHECK CONSTRAINT [FK_ElementyZamowienia_Zamowienia]
ALTER TABLE [dbo].[Klienci]  WITH CHECK ADD  CONSTRAINT [FK_Klienci_Adresy] FOREIGN KEY([kl_adres_id])
REFERENCES [dbo].[Adresy] ([kl_adres_id])
ALTER TABLE [dbo].[Klienci] CHECK CONSTRAINT [FK_Klienci_Adresy]
ALTER TABLE [dbo].[Produkty]  WITH CHECK ADD  CONSTRAINT [FK_Produkty_Wytworcy] FOREIGN KEY([wyt_id])
REFERENCES [dbo].[Wytworcy] ([wyt_id])
ALTER TABLE [dbo].[Produkty] CHECK CONSTRAINT [FK_Produkty_Wytworcy]
ALTER TABLE [dbo].[Wytworcy]  WITH CHECK ADD  CONSTRAINT [FK_Wytworcy_WytworcyKategorie] FOREIGN KEY([kategoria_wyt_id])
REFERENCES [dbo].[WytworcyKategorie] ([kategoria_wyt_id])
ALTER TABLE [dbo].[Wytworcy] CHECK CONSTRAINT [FK_Wytworcy_WytworcyKategorie]
ALTER TABLE [dbo].[Zamowienia]  WITH CHECK ADD  CONSTRAINT [FK_Zamowienia_Klienci] FOREIGN KEY([kl_id])
REFERENCES [dbo].[Klienci] ([kl_id])
ALTER TABLE [dbo].[Zamowienia] CHECK CONSTRAINT [FK_Zamowienia_Klienci]
ALTER TABLE [dbo].[Zamowienia]  WITH CHECK ADD  CONSTRAINT [FK_Zamowienia_TypPlatnosci] FOREIGN KEY([typ_platnosci_id])
REFERENCES [dbo].[TypPlatnosci] ([typ_platnosci_id])
ALTER TABLE [dbo].[Zamowienia] CHECK CONSTRAINT [FK_Zamowienia_TypPlatnosci]
</code>

# 📌Przykładowe operacje:
* W przypadku nagłego braku produktu u wytwórcy uzyskanie kontaktu do poszczególnych klientów, którzy dany produkt zamówili :
![Zapytanie zagnieżdżone](https://live.staticflickr.com/65535/53390909585_3c4170bb27_o.jpg)


* Sprawdzenie ilości produktów w zamówieniu do jego skompletowania:
![Select](https://live.staticflickr.com/65535/53390659998_3e1e27ae87_o.jpg)


* Zapytanie zliczające liczbę zamówień złożonych przez każdego z klientów (zapytanie z wykorzystaniem aliasów):
![Alias](https://live.staticflickr.com/65535/53392847216_382096f32d_o.jpg)


* Widok do zliczenia łącznej wartości zamówienia:
![Widok](https://live.staticflickr.com/65535/53390472476_1144c23664_o.jpg)

* Trigger zamieniający litery na wielkie przy aktualizacji osoby kontaktowej:

<code>
CREATE TRIGGER Klient_kontakt
ON Klienci
FOR UPDATE
AS
UPDATE Klienci
SET kl_kontakt = UPPER (kl_kontakt)
</code>

![Trigger](https://live.staticflickr.com/65535/53390780809_c43fa1dbd6_o.jpg)
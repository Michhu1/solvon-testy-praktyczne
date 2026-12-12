# PP-01 — Strażnik płatności przed przelewem

**Dla kogo:** biuro rachunkowe albo dział księgowości małej firmy, która co dzień płaci kilkanaście–kilkadziesiąt
faktur. Księgowa robi przelewy w banku ręcznie albo paczką z pliku.

**Po co:** przepisy (art. 117ba Ordynacji podatkowej, art. 15d ustawy o CIT / 22p o PIT) każą płacić na rachunek
z **białej listy VAT**, gdy faktura przekracza 15 000 zł — inaczej firma traci koszt i odpowiada solidarnie za
VAT. Do tego oszustwa „na podmieniony rachunek” (fałszywa faktura, mail od „dostawcy” o zmianie konta). Ręczne
sprawdzanie każdej faktury w wyszukiwarce MF to kilka minut na fakturę i łatwo o pomyłkę.

**Co robi workflow** (`straznik-platnosci.workflow.json`):
1. W dni robocze o 8:00 (albo webhookiem „uruchom teraz” z dniem) bierze faktury do zapłaty z tabeli danych.
2. Sprawdza sumę kontrolną NIP — zły NIP nie idzie do MF (całe zapytanie zbiorcze by padło) → `BŁĘDNY NIP`.
3. **Jedno zapytanie zbiorcze** do białej listy (do 30 NIP-ów; limit MF: 100 zapytań dziennie) → status VAT
   i rachunki z listy jawnej.
4. Rachunek spoza listy jawnej sprawdza jeszcze metodą `check` (łapie rachunki wirtualne, osobny limit 5000).
5. Kontrahentów z UE sprawdza w VIES.
6. Wynik każdej faktury (upsert po numerze) do tabeli: `OK` / `RACHUNEK SPOZA LISTY` / `VAT NIEAKTYWNY` /
   `BŁĘDNY NIP` / `DO PONOWIENIA` (źródło nie odpowiada — sprawdź później, nie płać w ciemno).
7. Faktura > 15 000 zł z wynikiem „do wstrzymania” → mail do księgowej. **Drugie uruchomienie nie wysyła drugiego
   maila** (tabela zapamiętanych ostrzeżeń).

**Dane** (`dane/faktury.json`): 7 zmyślonych faktur. Cztery mają NIP-y dużych spółek z publicznego wykazu podatników VAT i VIES (potrzebne, żeby sprawdzenie zwróciło prawdziwy status); te spółki nie wystawiały tych faktur i nic w próbie ich nie dotyczy. Przypadki „do wstrzymania” są celowo wstawione: fałszywa faktura podszywająca się pod dostawcę (z fikcyjnym rachunkiem spoza wykazu), literówka w numerze rachunku (fikcyjnym), dwóch fikcyjnych kontrahentów ze złą sumą kontrolną NIP. Wszystkie numery rachunków w tej publicznej wersji są fikcyjne (nieistniejący kod banku 9999) — prawdziwych numerów kont, także firmowych z wykazu VAT, nie publikujemy. Dlatego przy sprawdzaniu na żywo także faktury „poprawnych” dostawców dostaną status `RACHUNEK SPOZA LISTY`; statusy z prawdziwymi rachunkami (dwie faktury `OK`) daje nocny automat, który używa prywatnej wersji danych i nagranych odpowiedzi źródeł.

**Co sprawdza automat:** statusy z nagrań, 3 maile (raz), drugie uruchomienie bez zmian, awaria białej listy (503)
→ `DO PONOWIENIA` dla polskich faktur, VIES 429 → `DO PONOWIENIA` dla jednej faktury z UE, brak błędów
wykonań, brak danych osób; Solvon = n8n. Na żywo: niezmienniki (7 wyników, każdy ze znanym statusem).

**Wnioski do oceny (E-M6):** brak węzła „biała lista / VIES” (każdy buduje to od zera, a to obowiązek prawny —
mocny kandydat do grupy 1, „Strażnik płatności”); limit 100 zapytań dziennie wymusza paczki i pamięć wyników;
brak Send Email (mail przez HTTP).

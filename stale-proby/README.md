# Stałe próby automatu (PP-01…)

Te workflowy automat uruchamia **co noc** na Solvonie i na n8n 2.45.4 i porównuje wyniki: liczby, statusy, treść maili
i odpowiedzi. Źródła danych są prawdziwe i publiczne; w nocnych przebiegach automat używa nagranych odpowiedzi (żeby
wynik był powtarzalny), a raz na jakiś czas sprawdza też źródła na żywo. Ostatni przebieg w rundzie po M6
(3.12.2026): **20 z 20 zielonych, Solvon = n8n**.

| Próba | Dla kogo, co robi | Źródła |
|---|---|---|
| [PP-01 Strażnik płatności](PP-01-straznik-platnosci/README.md) | biuro rachunkowe przed przelewami: biała lista VAT + VIES, wstrzymanie przelewu na rachunek spoza listy, mail tylko raz | biała lista MF, VIES |
| [PP-02 Zgłoszenie serwisowe](PP-02-zgloszenie-serwisowe/README.md) | serwis chłodniczy: gwarancja, priorytet, termin w dniach roboczych bez świąt, numer z pod-workflowu, eskalacja do szefa | kalendarz świąt |
| [PP-03 Kajaki a pogoda i rzeka](PP-03-kajaki-pogoda-rzeka/README.md) | wypożyczalnia kajaków: ostrzeżenia i stany wód → odwołanie / krótsza trasa / zwrot zaliczki (reguły w Pythonie) | IMGW |
| [PP-04 Piekarnia i ceny prądu](PP-04-piekarnia-ceny-pradu/README.md) | piekarnia: najtańsze 3 godziny pieczenia z cen prądu, plan mailem, w niedzielę podsumowanie tygodnia | PSE (RCE) |

**Ocena po rundzie M6:** próby dobrze sprawdzają wynik, ale nie przebieg — nie liczą prób ponawiania ani czasu,
dlatego nie wychwyciły braku ponawiania w Solvonie i nic nie mówią o wydajności. Następne próby: „Czy KSeF to
przyjmie?”, wolumen 10 tys. punktów (czas Solvon vs n8n), ponawianie w istniejącej próbie.

Pliki workflowów są w formacie n8n (licencja MIT). Zawierają miejsca do podstawienia (`{{dataTableId:…}}`,
`{{zrodlo:…}}`, `{{workflowId:…}}`), które w automacie wypełnia program uruchamiający. Zrzuty płócien:
[galeria rundy po M6](../rundy/2026-12-po-M6/galeria.md#6-stałe-próby-automatu-pp-01pp-04).

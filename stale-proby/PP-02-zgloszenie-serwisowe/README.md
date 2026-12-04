# PP-02 — Zgłoszenie serwisowe z eskalacją

**Dla kogo:** serwis chłodniczy (kilku serwisantów, szef, biuro), który obsługuje sklepy, bary i piekarnie.
Zgłoszenia przychodzą z formularza na stronie albo z systemu klienta (sieć sklepów) — tutaj webhookiem.

**Po co:** pilna awaria (witryna nie chłodzi, towar się psuje) musi trafić do kogoś **od razu**, a gdy nikt jej nie
weźmie — do szefa. Do tego obietnica terminu (SLA) w dniach roboczych, bez weekendów i świąt, i jasna informacja
dla klienta: gwarancja czy płatna naprawa. Ręcznie to telefon, kartka i zgadywanie, kto przyjął zgłoszenie.

**Co robi** (`zgloszenie.workflow.json` + pod-workflow `numer.workflow.json` + workflow błędów `bledy.workflow.json`):
1. Webhook przyjmuje zgłoszenie; brak pól → odpowiedź 400 z listą braków.
2. Gwarancja: mniej niż 24 miesiące od zakupu. Priorytet: awaria albo „nie chłodzi / nie mrozi / wyciek” = P1
   (1 dzień roboczy), usterka = P2 (3 dni), pytanie = P3 (5 dni).
3. Termin SLA z kalendarza świąt (Nager.Date) — dni robocze bez sobót, niedziel i świąt.
4. Numer `SRV-RRRR-NNNNN` z pod-workflowu: zapis do tabeli danych, numer z identyfikatora wiersza (sekwencja bazy —
   **20 zgłoszeń naraz dostaje 20 różnych numerów**, także w trybie kolejki).
5. Odpowiedź 201 dla klienta i mail z potwierdzeniem.
6. P1: mail do serwisantów z linkiem „Przyjmuję” (adres wznowienia węzła Wait). Kliknięcie → status `przyjęte`.
   Bez kliknięcia w 120 min (w próbie: 1 min — krok `updateWorkflow`) → mail eskalacyjny do szefa, status
   `eskalacja`.
7. Gdy kalendarz świąt nie odpowiada — wykonanie kończy się błędem, a **workflow błędów** mailuje administratora
   („oddzwoń do klienta”).

**Dane:** fikcyjni klienci (nazwy z dopiskiem „fikcyjny”, adresy w domenie `.test`), prawdziwy kalendarz świąt
(nagranie: `testy-praktyczne/zrodla/swieta/`).

**Co sprawdza automat:** odpowiedzi (400, 201, priorytety, gwarancja, terminy), kliknięcie linku z maila, eskalacja
po czasie, 22 różne numery, mail do administratora po błędzie, liczby wykonań wszystkich trzech workflowów;
Solvon (zwykły i kolejka) = n8n.

**Wnioski do oceny (E-M6):** brak Send Email (M11); eskalacja wymaga sztuczki z Wait + IF na `headers` — przydałby
się węzeł „zatwierdzenie z terminem” z czytelnym wyjściem „przyjęte / minął czas”; numeracja dokumentów to częsta
potrzeba (faktury, zgłoszenia) — gotowy licznik bez wyścigów byłby ułatwieniem ponad n8n.

# Eksperyment z radaru trendów — „Czy KSeF to przyjmie?” (runda po M6, 3.12.2026)

**Dla kogo:** jednoosobowa albo mała firma usługowa, która dotąd wystawiała faktury w Excelu, Wordzie albo na kasie
fiskalnej. Budżet na płatne API: zero. Poziom techniczny: niski.

## Skąd pomysł

- **[pewne]** Od **1.01.2027** Krajowy System e-Faktur (KSeF) obowiązuje także najmniejszych podatników, a kasy
  fiskalne przestają wystawiać faktury (komunikat Ministerstwa Finansów).
- **[pewne]** Kary za błędy w KSeF według obecnych przepisów działają od 1.01.2027; projekt nowelizacji odracza je do
  końca 2027 r. (część źródeł pisze o 2028) — stan prac trzeba sprawdzić przed końcem roku.
- **[przypuszczenie]** Nawet bez kar faktura odrzucona przez KSeF to brak faktury i opóźniona zapłata. Najtańsza pomoc
  dla mikrofirmy: sprawdzić plik **przed** wysłaniem i powiedzieć po ludzku, co poprawić.

## Co zbudowaliśmy

Workflow `workflowy/radar-ksef-sprawdzacz-faktury.workflow.json` (7 klocków + notatka): webhook (XML faktury FA(3))
→ wyciągnięcie pól w kodzie (Solvon nie ma jeszcze klocka XML) → reguły: NIP-y (suma kontrolna), data wystawienia nie
w przyszłości, numer, dozwolone stawki VAT, wartość wiersza = ilość × cena, sumy netto i VAT, kwota należności, numer
rachunku (suma kontrolna IBAN) → gdy NIP-y poprawne, **biała lista VAT Ministerstwa Finansów** (tylko status VAT, bez
nazw i osób) → odpowiedź po polsku: **co jest źle i jak to naprawić**. Bez AI, bez kluczy, za darmo (biała lista:
limit 100 zapytań dziennie — jedno na fakturę).

Faktury testowe: `workflowy/faktury-testowe/` — treść zmyślona. NIP-y sprzedawcy i nabywcy należą do dużych firm
z publicznego wykazu podatników VAT (potrzebne, żeby sprawdzenie w wykazie zwróciło „Czynny”); te firmy nie wystawiały
tych faktur, a błędy w fakturach 2 i 3 są celowo wstawione przez nas.

| Faktura | Wynik Solvon | Wynik n8n |
|---|---|---|
| 1 — poprawna | OK (obie strony „Czynny” w wykazie) | identyczny |
| 2 — złe kwoty | 4 błędy: wartość wiersza ≠ ilość × cena, stawka „23%” nie istnieje w FA(3), VAT 229 zamiast 230, zła kwota należności | identyczny |
| 3 — złe dane | 4 błędy: zły NIP sprzedawcy, brak numeru, data w przyszłości, zły numer rachunku | identyczny |

Odpowiedzi Solvona i n8n są **identyczne co do znaku** (porównanie automatyczne).

## Czego Solvonowi zabrakło

| Brak | Rodzaj |
|---|---|
| Klocek XML (n8n ma: XML ↔ JSON); bez niego XML czyta się wyrażeniami regularnymi w kodzie — dla laika nie do zrobienia | 1:1 z n8n — do zrobienia |
| Walidacja względem oficjalnego schematu XSD (n8n też nie ma) | pomysł ponad n8n |
| Okno „wklej plik i sprawdź” bez webhooka | pomysł ponad n8n |

## Wnioski

- **„Czy KSeF to przyjmie?”** jako gotowy, darmowy wzór — rozwiązuje świeży, przymusowy problem mikrofirm i biur
  rachunkowych od 1.01.2027, w dniu rejestracji, bez AI. Później część pełnego modułu KSeF (wysyłka, odbiór UPO).
- **Błędy po polsku z instrukcją naprawy** działają dużo lepiej niż sam kod błędu — ten sam styl powinny mieć komunikaty
  samego Solvona (por. surowe `getaddrinfo ENOTFOUND` w [opisie Firmy B](firma-b.md)).

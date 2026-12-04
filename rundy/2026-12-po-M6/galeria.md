# Galeria — runda po M6 (3.12.2026)

Każdy workflow zbudowaliśmy **dwa razy**: w Solvonie i w n8n 2.45.4, z tego samego pliku. Zrzuty zrobiliśmy z anonimowych
wersji workflowów na jednorazowych instancjach z kontem testowym. Zrzuty n8n są przycięte (bez lewego paska z logo).

**Jak czytać:** `plotno-*` — workflow w edytorze; `wykonanie-*` — prawdziwe uruchomienie (zielone znaczniki i liczby
na strzałkach to ile elementów przeszło między klockami); `mail-wynik` — co dostał człowiek na końcu (testowa skrzynka).

---

## 1. Firma A — radar przetargów publicznych (Francja, BOAMP)

Profile 5 spółek regionalnych w tabeli → nowe przetargi z 14 dni → dopasowanie po regionie i rodzaju robót → tylko nowe
→ jeden mail na spółkę. **Wynik w obu programach:** 250 ogłoszeń, 118 dopasowań, 5 maili (56 / 26 / 16 / 13 / 7).
Opis: [firma-a.md](firma-a.md).

| Solvon | n8n |
|---|---|
| ![Płótno Solvon](zrzuty/firma-a-radar-przetargow/plotno-solvon.png) | ![Płótno n8n](zrzuty/firma-a-radar-przetargow/plotno-n8n.png) |
| ![Wykonanie Solvon](zrzuty/firma-a-radar-przetargow/wykonanie-solvon.png) | ![Wykonanie n8n](zrzuty/firma-a-radar-przetargow/wykonanie-n8n.png) |

Mail do jednej ze spółek:

![Mail](zrzuty/firma-a-radar-przetargow/mail-wynik.png)

## 2. Firma A — kontrola podwykonawców w rejestrze firm, z akceptacją człowieka

Co tydzień (albo po dopisaniu w formularzu) każdy podwykonawca w rejestrze Sirene, po 5 naraz z pauzą → zmiana na gorsze
→ mail z linkami **TAK / NIE** → czekanie do 3 dni → blokada. **Wynik w obu programach:** 8 pozycji, 4 problemy
(inna branża, firma zamknięta, numer z literówką, numer spoza rejestru), kliknięcie „TAK” → 4 zablokowane. Pozycje to
przykłady (firmy elektryczne, urzędy, fałszywe numery) — nie twierdzimy, że ktokolwiek z nich jest czyimś podwykonawcą.

| Solvon | n8n |
|---|---|
| ![Płótno Solvon](zrzuty/firma-a-kontrola-podwykonawcow/plotno-solvon.png) | ![Płótno n8n](zrzuty/firma-a-kontrola-podwykonawcow/plotno-n8n.png) |
| ![Wykonanie Solvon](zrzuty/firma-a-kontrola-podwykonawcow/wykonanie-solvon.png) | ![Wykonanie n8n](zrzuty/firma-a-kontrola-podwykonawcow/wykonanie-n8n.png) |
| ![Workflow błędów Solvon](zrzuty/firma-a-kontrola-podwykonawcow/workflow-bledow-solvon.png) | ![Workflow błędów n8n](zrzuty/firma-a-kontrola-podwykonawcow/workflow-bledow-n8n.png) |

![Mail](zrzuty/firma-a-kontrola-podwykonawcow/mail-wynik.png)

## 3. Firma B — przetargi na prąd i kto je wygrywa (UE, TED)

Dwa równoległe zapytania do TED (nowe przetargi na prąd w Polsce i wyniki) → tylko nowe → ranking zwycięzców → jeden mail.
**Wynik w obu programach:** 17 nowych przetargów, 32 wyniki, 28 pozycji w rankingu. Nazwy zwycięzców w mailu to
publiczne dane z wyników przetargów; ta sama firma bywa zapisana na kilka sposobów, dlatego ranking jest zniekształcony.
Opis: [firma-b.md](firma-b.md).

| Solvon | n8n |
|---|---|
| ![Płótno Solvon](zrzuty/firma-b-przetargi-energii/plotno-solvon.png) | ![Płótno n8n](zrzuty/firma-b-przetargi-energii/plotno-n8n.png) |
| ![Wykonanie Solvon](zrzuty/firma-b-przetargi-energii/wykonanie-solvon.png) | ![Wykonanie n8n](zrzuty/firma-b-przetargi-energii/wykonanie-n8n.png) |

![Mail](zrzuty/firma-b-przetargi-energii/mail-wynik.png)

## 4. Firma B — kontrola rozliczeń 15-minutowych (duży wolumen)

96 cen RCE z PSE × odczyty liczników (atrapa: 5 profili z wstawionymi awariami) → koszty, liczniki, które stoją, skoki,
kandydaci na cenę dynamiczną → zapis problemów, mail, odpowiedź. Zrzuty: 1 000 punktów, dzień 2.12.2026 — 5 liczników
stoi, 2 skoki, w obu programach tak samo. **Próba wolumenu** (60 tys. punktów: Solvon ❌ limit 16 MB, n8n ✅ 10 s) —
tabela w [firma-b.md](firma-b.md).

| Solvon | n8n |
|---|---|
| ![Płótno Solvon](zrzuty/firma-b-kontrola-rozliczen/plotno-solvon.png) | ![Płótno n8n](zrzuty/firma-b-kontrola-rozliczen/plotno-n8n.png) |
| ![Wykonanie Solvon](zrzuty/firma-b-kontrola-rozliczen/wykonanie-solvon.png) | ![Wykonanie n8n](zrzuty/firma-b-kontrola-rozliczen/wykonanie-n8n.png) |

![Mail](zrzuty/firma-b-kontrola-rozliczen/mail-wynik.png)

## 5. Radar trendów — sprawdzacz e-faktury KSeF przed wysłaniem

XML faktury FA(3) → reguły (NIP, daty, stawki, sumy, rachunek) → biała lista VAT → odpowiedź po polsku: co źle i jak
naprawić. Zrzuty: faktura z błędnymi kwotami (4 błędy). Odpowiedzi obu programów identyczne. Opis: [radar-ksef.md](radar-ksef.md).

| Solvon | n8n |
|---|---|
| ![Płótno Solvon](zrzuty/radar-ksef-sprawdzacz-faktury/plotno-solvon.png) | ![Płótno n8n](zrzuty/radar-ksef-sprawdzacz-faktury/plotno-n8n.png) |
| ![Wykonanie Solvon](zrzuty/radar-ksef-sprawdzacz-faktury/wykonanie-solvon.png) | ![Wykonanie n8n](zrzuty/radar-ksef-sprawdzacz-faktury/wykonanie-n8n.png) |

## 6. Stałe próby automatu (PP-01…PP-04)

Opisy: [stale-proby](../../stale-proby/README.md).

| Próba | Solvon | n8n |
|---|---|---|
| PP-01 Strażnik płatności | ![](zrzuty/pp-01-straznik-platnosci/plotno-solvon.png) | ![](zrzuty/pp-01-straznik-platnosci/plotno-n8n.png) |
| PP-02 Zgłoszenie serwisowe | ![](zrzuty/pp-02-zgloszenie-serwisowe/plotno-solvon.png) | ![](zrzuty/pp-02-zgloszenie-serwisowe/plotno-n8n.png) |
| PP-02 — pod-workflow numeru | ![](zrzuty/pp-02-zgloszenie-serwisowe/pod-workflow-numer-solvon.png) | ![](zrzuty/pp-02-zgloszenie-serwisowe/pod-workflow-numer-n8n.png) |
| PP-02 — workflow błędów | ![](zrzuty/pp-02-zgloszenie-serwisowe/workflow-bledow-solvon.png) | ![](zrzuty/pp-02-zgloszenie-serwisowe/workflow-bledow-n8n.png) |
| PP-03 Kajaki a pogoda i rzeka | ![](zrzuty/pp-03-kajaki-pogoda-rzeka/plotno-solvon.png) | ![](zrzuty/pp-03-kajaki-pogoda-rzeka/plotno-n8n.png) |
| PP-04 Piekarnia i ceny prądu | ![](zrzuty/pp-04-piekarnia-ceny-pradu/plotno-solvon.png) | ![](zrzuty/pp-04-piekarnia-ceny-pradu/plotno-n8n.png) |

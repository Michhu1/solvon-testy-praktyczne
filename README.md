# Solvon — testy praktyczne na prawdziwych firmach

Publiczne testy [Solvona](https://github.com/Michhu1/fabryka-agentow) (platforma do automatyzacji i agentów AI, etap 1: odpowiednik n8n) na prawdziwych firmach z Europy: research z publicznych źródeł, workflowy w skali firmy, uruchomienie w Solvonie i w n8n obok siebie.
Pokazujemy sukcesy i braki — każdy test ma zrzuty, pliki do importu i uczciwy werdykt.
Od 14.12.2026 testy co noc robi agent AI (OpenBot).

Przetestowane firmy: **7** · workflowy: **22** · działa 1:1 jak w n8n: **43%** · stałe próby: **4** · ostatni test: **2026-12-14**

**[Noce OpenBota](openbot/INDEX.md)** · **[Wszystkie eksperymenty](eksperymenty/INDEX.md)** · **[Metodologia](METODOLOGIA.md)** · **[Stałe próby](stale-proby/README.md)**

<a href="openbot/2026-12-14-decker-verfahrenstechnik-gmbh/zrzuty/wf-03-prezes.png"><img src="openbot/2026-12-14-decker-verfahrenstechnik-gmbh/zrzuty/wf-03-prezes.png" width="760" alt="Raport CFO — trójstronne uzgadnianie faktur E-Rechnung i przelewów SEPA Decker Verfahrenstechnik GmbH"></a>

*Raport CFO dla Decker Verfahrenstechnik GmbH (Niemcy): 60 faktur E-Rechnung uzgodnionych w 100% z zamówieniami ERP, przelewami SEPA, kursami ECB i analizą AI niejasnych tytułów — gotowa kolejka decyzji z eskalacjami 24h.* → [cały test: Decker Verfahrenstechnik GmbH](openbot/2026-12-14-decker-verfahrenstechnik-gmbh/README.md)

## Noce OpenBota

| Data | Firma | Kraj · branża | Workflowy | Zgodność z n8n | Widok prezesa |
|---|---|---|---|---|---|
| 2026-12-14 | [Decker Verfahrenstechnik GmbH](openbot/2026-12-14-decker-verfahrenstechnik-gmbh/README.md) | Niemcy · usługi inżynieryjne (uzdatnianie wody) | ✅ 5 · ❌ 0 | — (n8n wymagał zalogowania) | <a href="openbot/2026-12-14-decker-verfahrenstechnik-gmbh/zrzuty/wf-03-prezes.png"><img src="openbot/2026-12-14-decker-verfahrenstechnik-gmbh/zrzuty/wf-03-prezes.png" width="200" alt="Raport CFO — Decker Verfahrenstechnik GmbH"></a> |
| 2026-12-13 (druga próba) | [PCC Intermodal S.A.](openbot/2026-12-13-pcc-intermodal-sa/README.md) | Polska · transport intermodalny | ✅ 2 · ❌ 3 | — (przed włączeniem kroku 4b) | <a href="openbot/2026-12-13-pcc-intermodal-sa/zrzuty/wf-04-prezes.png"><img src="openbot/2026-12-13-pcc-intermodal-sa/zrzuty/wf-04-prezes.png" width="200" alt="Raport terminalowy PCC Intermodal S.A."></a> |
| 2026-12-13 | [VIGO Photonics S.A.](openbot/2026-12-13-vigo-photonics-sa/README.md) | Polska · produkcja (fotonika / elektronika) | ✅ 5 · ❌ 0 | — (przed włączeniem kroku 4b) | <a href="openbot/2026-12-13-vigo-photonics-sa/zrzuty/wf-03-prezes.png"><img src="openbot/2026-12-13-vigo-photonics-sa/zrzuty/wf-03-prezes.png" width="200" alt="Raport CFO — VIGO Photonics S.A."></a> |

[Wszystkie noce OpenBota →](openbot/INDEX.md)

## Zacznij tutaj

### [VIGO Photonics S.A. — kontrola dostawców, uzgadnianie płatności, nadzór MES i screening dual-use](openbot/2026-12-13-vigo-photonics-sa/README.md)

Polska · produkcja (fotonika / elektronika) · średnia (ok. 200 osób, 93 mln PLN przychodu) · noc OpenBota · 13 grudnia 2026 · ✅ 5

Eksporter fotoniki łączy kursy NBP, weryfikację dostawców PL/UE, trójstronne uzgadnianie 60 faktur, nadzór cleanroomu MES i screening *dual-use* 6A002 w 157 połączonych węzłach.

<a href="openbot/2026-12-13-vigo-photonics-sa/zrzuty/wf-03-prezes.png"><img src="openbot/2026-12-13-vigo-photonics-sa/zrzuty/wf-03-prezes.png" width="420" alt="Raport CFO — trójstronne uzgadnianie faktur VIGO Photonics S.A."></a>

### [Cegelec SAS — radar przetargów i kontrola podwykonawców dla rodziny spółek](eksperymenty/2026-12-03-cegelec/README.md)

Francja · instalacje elektryczne (budownictwo) · spółka-córka dużej grupy (VINCI Energies), ok. 20 mln € przychodu · runda ręczna · 3 grudnia 2026 · ✅ 3

Grupa spółek regionalnych ręcznie przegląda przetargi publiczne i sprawdza podwykonawców w rejestrze.

<a href="eksperymenty/2026-12-03-cegelec/zrzuty/wf-01-prezes.png"><img src="eksperymenty/2026-12-03-cegelec/zrzuty/wf-01-prezes.png" width="420" alt="Mail, który dostają handlowcy jednej spółki: nowe przetargi z BOAMP z terminem i linkiem"></a>

### [Decker Verfahrenstechnik GmbH — E-Rechnung/SEPA, VIES, stacja regeneracji VE i AI triage WHG](openbot/2026-12-14-decker-verfahrenstechnik-gmbh/README.md)

Niemcy · usługi inżynieryjne (uzdatnianie wody i ścieków) · mała (16–18 osób, ok. 1,8 mln EUR sumy bilansowej) · noc OpenBota · 14 grudnia 2026 · ✅ 5

Niemiecka spółka inżynieryjna automatyzuje kursy ECB, kontrolę EU VIES, trójstronne uzgadnianie 60 faktur E-Rechnung/SEPA, nadzór 80 partii regeneracji VE-Patronen (WHG/AwSV) i AI triage 45 zgłoszeń w 211 połączonych węzłach.

<a href="openbot/2026-12-14-decker-verfahrenstechnik-gmbh/zrzuty/wf-03-prezes.png"><img src="openbot/2026-12-14-decker-verfahrenstechnik-gmbh/zrzuty/wf-03-prezes.png" width="420" alt="Raport CFO — Decker Verfahrenstechnik GmbH"></a>

## Wcześniejsze testy (automat do 13.12.2026)

| Data | Firma | Problem | Workflowy | Widok prezesa |
|---|---|---|---|---|
| 2026-12-03 | [Cegelec SAS](eksperymenty/2026-12-03-cegelec/README.md) | Grupa spółek regionalnych ręcznie przegląda przetargi publiczne i sprawdza podwykonawców w rejestrze. | ✅ 3 | <a href="eksperymenty/2026-12-03-cegelec/zrzuty/wf-01-prezes.png"><img src="eksperymenty/2026-12-03-cegelec/zrzuty/wf-01-prezes.png" width="200" alt="Mail, który dostają handlowcy jednej spółki: nowe przetargi z BOAMP z terminem i linkiem"></a> |
| 2026-12-03 | [Mikrofirma usługowa (z radaru trendów)](eksperymenty/2026-12-03-radar-ksef/README.md) | Od 1.01.2027 KSeF obowiązuje także najmniejsze firmy; faktura odrzucona przez KSeF to brak faktury i opóźniona zapłata. | ⚠️ 1 | <a href="eksperymenty/2026-12-03-radar-ksef/zrzuty/wf-01-prezes.png"><img src="eksperymenty/2026-12-03-radar-ksef/zrzuty/wf-01-prezes.png" width="200" alt="Odpowiedź sprawdzacza dla faktury z błędami: lista po polsku, co poprawić"></a> |
| 2026-12-03 | [Respect Energy S.A.](eksperymenty/2026-12-03-respect-energy/README.md) | Sprzedawca energii z OZE ręcznie śledzi przetargi na prąd i szuka problemów w milionach odczytów liczników co 15 minut. | ❌ 2 | <a href="eksperymenty/2026-12-03-respect-energy/zrzuty/wf-01-prezes.png"><img src="eksperymenty/2026-12-03-respect-energy/zrzuty/wf-01-prezes.png" width="200" alt="Mail do działu przetargów: nowe przetargi na prąd i ranking zwycięzców z 14 dni"></a> |

Legenda: ✅ działa 1:1 jak w n8n · ⚠️ działa z obejściem · ❌ błąd albo brak w Solvonie · ⏭️ automat nie zbudował (to błąd automatu testów, nie Solvona).

## Top braki względem n8n

- **mail-wyslij-i-czekaj** (3×) — Mail „wyślij i czekaj na TAK/NIE” (w n8n w klocku Send Email; u nas linki składa się ręcznie). — przyjdzie z klockiem e-mail
- **switch-wspolny-wezel-z-fallback** (1×) — Podłączenie 2 wyjść tego samego węzła Switch (reguła + Fallback) do jednego węzła Set gubi elementy z gałęzi Fallback (obejście: osobne węzły + Merge). — zgłoszone 14.12.2026
- **duze-dane-limit-16mb** (1×) — Limit 16 MB danych na jedno uruchomienie bez podpowiedzi, jak go obejść; przy 10 tys. punktów 2,5× wolniej niż n8n. — komunikat z podpowiedzią dodany 4.12.2026; limit i wydajność bez zmian
- **klocek-xml** (1×) — Klocek XML (n8n ma XML ↔ JSON); bez niego XML czyta się wyrażeniami regularnymi w kodzie — dla laika nie do zrobienia. — w planie, 1:1 z n8n
- **klocki-baz-danych** (1×) — Klocki baz danych (Postgres, MySQL, MSSQL, Snowflake) do odczytu wyników z hurtowni. — w planie integracji, 1:1 z n8n
- **usun-duplikaty-miedzy-uruchomieniami** (1×) — Klocek „Usuń duplikaty — pomiń widziane w poprzednich uruchomieniach” jeszcze nie działa (obeszliśmy go tabelą). — w planie, 1:1 z n8n

---

Teksty i zrzuty: CC BY 4.0 ([LICENSE](LICENSE)) · workflowy: MIT ([LICENSE-MIT](LICENSE-MIT)) · ukrywamy tylko dane wrażliwe osób (PESEL, dokumenty, konta, prywatne kontakty, klucze).

Autor: [LinkedIn](https://www.linkedin.com/in/micha%C5%82-szymanek-397973440/)

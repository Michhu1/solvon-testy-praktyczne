# Solvon — testy praktyczne na prawdziwych firmach

Publiczne testy [Solvona](https://github.com/Michhu1/fabryka-agentow) (platforma do automatyzacji i agentów AI, etap 1: odpowiednik n8n) na prawdziwych firmach z Europy: research z publicznych źródeł, workflowy w skali firmy, uruchomienie w Solvonie i w n8n obok siebie.
Pokazujemy sukcesy i braki — każdy test ma zrzuty, pliki do importu i uczciwy werdykt.

Przetestowane firmy: **2** · workflowy: **6** · działa 1:1 jak w n8n: **50%** · stałe próby: **4** · ostatni test: **2026-12-03**

**[Wszystkie eksperymenty](eksperymenty/INDEX.md)** · **[Metodologia](METODOLOGIA.md)** · **[Stałe próby](stale-proby/README.md)**

<a href="eksperymenty/2026-12-03-cegelec/zrzuty/wf-01-prezes.png"><img src="eksperymenty/2026-12-03-cegelec/zrzuty/wf-01-prezes.png" width="760" alt="Mail, który dostają handlowcy jednej spółki: nowe przetargi z BOAMP z terminem i linkiem"></a>

*Mail, który dostają handlowcy jednej spółki: nowe przetargi z BOAMP z terminem i linkiem — handlowiec widzi od razu, które ogłoszenia są pilne, i nie przegląda codziennie całego BOAMP.* → [cały test: Cegelec SAS](eksperymenty/2026-12-03-cegelec/README.md)

## Zacznij tutaj

### [Cegelec SAS — radar przetargów i kontrola podwykonawców dla rodziny spółek](eksperymenty/2026-12-03-cegelec/README.md)

Francja · instalacje elektryczne (budownictwo) · spółka-córka dużej grupy (VINCI Energies), ok. 20 mln € przychodu · runda ręczna · 3 grudnia 2026 · ✅ 3

Grupa spółek regionalnych ręcznie przegląda przetargi publiczne i sprawdza podwykonawców w rejestrze.

<a href="eksperymenty/2026-12-03-cegelec/zrzuty/wf-01-prezes.png"><img src="eksperymenty/2026-12-03-cegelec/zrzuty/wf-01-prezes.png" width="420" alt="Mail, który dostają handlowcy jednej spółki: nowe przetargi z BOAMP z terminem i linkiem"></a>

### [Respect Energy S.A. — przetargi na prąd i kontrola rozliczeń 15-minutowych](eksperymenty/2026-12-03-respect-energy/README.md)

Polska · energetyka: sprzedaż prądu z OZE dla firm · średnia (165 osób w spółce, ok. 380 w grupie), duży wolumen danych · runda ręczna · 3 grudnia 2026 · ❌ 2

Sprzedawca energii z OZE ręcznie śledzi przetargi na prąd i szuka problemów w milionach odczytów liczników co 15 minut.

<a href="eksperymenty/2026-12-03-respect-energy/zrzuty/wf-01-prezes.png"><img src="eksperymenty/2026-12-03-respect-energy/zrzuty/wf-01-prezes.png" width="420" alt="Mail do działu przetargów: nowe przetargi na prąd i ranking zwycięzców z 14 dni"></a>

### [Mikrofirma usługowa (z radaru trendów) — „Czy KSeF to przyjmie?” — sprawdzacz e-faktury przed wysłaniem](eksperymenty/2026-12-03-radar-ksef/README.md)

Polska · usługi; faktury dotąd w Excelu, Wordzie albo z kasy fiskalnej · jednoosobowa albo mała, budżet na płatne API: zero · radar trendów · 3 grudnia 2026 · ⚠️ 1

Od 1.01.2027 KSeF obowiązuje także najmniejsze firmy; faktura odrzucona przez KSeF to brak faktury i opóźniona zapłata.

<a href="eksperymenty/2026-12-03-radar-ksef/zrzuty/wf-01-prezes.png"><img src="eksperymenty/2026-12-03-radar-ksef/zrzuty/wf-01-prezes.png" width="420" alt="Odpowiedź sprawdzacza dla faktury z błędami: lista po polsku, co poprawić"></a>

## Ostatnie eksperymenty

| Data | Firma | Problem | Workflowy | Widok prezesa |
|---|---|---|---|---|
| 2026-12-03 | [Cegelec SAS](eksperymenty/2026-12-03-cegelec/README.md) | Grupa spółek regionalnych ręcznie przegląda przetargi publiczne i sprawdza podwykonawców w rejestrze. | ✅ 3 | <a href="eksperymenty/2026-12-03-cegelec/zrzuty/wf-01-prezes.png"><img src="eksperymenty/2026-12-03-cegelec/zrzuty/wf-01-prezes.png" width="200" alt="Mail, który dostają handlowcy jednej spółki: nowe przetargi z BOAMP z terminem i linkiem"></a> |
| 2026-12-03 | [Mikrofirma usługowa (z radaru trendów)](eksperymenty/2026-12-03-radar-ksef/README.md) | Od 1.01.2027 KSeF obowiązuje także najmniejsze firmy; faktura odrzucona przez KSeF to brak faktury i opóźniona zapłata. | ⚠️ 1 | <a href="eksperymenty/2026-12-03-radar-ksef/zrzuty/wf-01-prezes.png"><img src="eksperymenty/2026-12-03-radar-ksef/zrzuty/wf-01-prezes.png" width="200" alt="Odpowiedź sprawdzacza dla faktury z błędami: lista po polsku, co poprawić"></a> |
| 2026-12-03 | [Respect Energy S.A.](eksperymenty/2026-12-03-respect-energy/README.md) | Sprzedawca energii z OZE ręcznie śledzi przetargi na prąd i szuka problemów w milionach odczytów liczników co 15 minut. | ❌ 2 | <a href="eksperymenty/2026-12-03-respect-energy/zrzuty/wf-01-prezes.png"><img src="eksperymenty/2026-12-03-respect-energy/zrzuty/wf-01-prezes.png" width="200" alt="Mail do działu przetargów: nowe przetargi na prąd i ranking zwycięzców z 14 dni"></a> |

Legenda: ✅ działa 1:1 jak w n8n · ⚠️ działa z obejściem · ❌ błąd albo brak w Solvonie · ⏭️ automat nie zbudował (to błąd automatu testów, nie Solvona).

## Top braki względem n8n

- **duze-dane-limit-16mb** (1×) — Limit 16 MB danych na jedno uruchomienie bez podpowiedzi, jak go obejść; przy 10 tys. punktów 2,5× wolniej niż n8n. — komunikat z podpowiedzią dodany 4.12.2026; limit i wydajność bez zmian
- **klocek-xml** (1×) — Klocek XML (n8n ma XML ↔ JSON); bez niego XML czyta się wyrażeniami regularnymi w kodzie — dla laika nie do zrobienia. — w planie, 1:1 z n8n
- **klocki-baz-danych** (1×) — Klocki baz danych (Postgres, MySQL, MSSQL, Snowflake) do odczytu wyników z hurtowni. — w planie integracji, 1:1 z n8n
- **mail-wyslij-i-czekaj** (1×) — Mail „wyślij i czekaj na TAK/NIE” (w n8n w klocku Send Email; u nas linki składa się ręcznie). — przyjdzie z klockiem e-mail
- **usun-duplikaty-miedzy-uruchomieniami** (1×) — Klocek „Usuń duplikaty — pomiń widziane w poprzednich uruchomieniach” jeszcze nie działa (obeszliśmy go tabelą). — w planie, 1:1 z n8n

---

Teksty i zrzuty: CC BY 4.0 ([LICENSE](LICENSE)) · workflowy: MIT ([LICENSE-MIT](LICENSE-MIT)) · ukrywamy tylko dane wrażliwe osób (PESEL, dokumenty, konta, prywatne kontakty, klucze).

Autor: [LinkedIn](https://www.linkedin.com/in/micha%C5%82-szymanek-397973440/)

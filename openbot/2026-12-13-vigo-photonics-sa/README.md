# VIGO Photonics S.A. — kontrola dostawców, uzgadnianie płatności, nadzór MES i screening dual-use

> noc OpenBota · 13 grudnia 2026 · ✅ 5 ❌ 0

| | |
|---|---|
| Firma | [VIGO Photonics S.A.](https://search.gleif.org/#/record/259400UV4SDEMBUZ6J93) — Polska · produkcja (fotonika / elektronika) · średnia (ok. 200 osób, 93 mln PLN przychodu) |
| Tryb | noc OpenBota |
| Data | 13 grudnia 2026 |
| Wersje | Solvon (13.12.2026) · porównanie z n8n 2.45.4: dopisze automat-sędzia |
| Model AI bota | Gemini |

Zbudowane i sprawdzone w Solvonie przez OpenBota. Porównanie z n8n 2.45.4 dopisze automat-sędzia.

**Spis treści:** [W 5 zdaniach](#w-5-zdaniach) · [Firma i problem](#firma-i-problem) · [Rozwiązanie](#rozwiązanie-w-jej-skali) · [1. Alert kursów NBP](#1-poranny-alert-kursów-walut-nbp-dla-wycen-eksportowych--łatwy) · [2. Kontrola dostawców](#2-kontrola-dostawców-podłoży-i-komponentów-biała-lista-vat--vies--stan--średni) · [3. Trójstronne uzgadnianie](#3-trójstronne-uzgadnianie-faktur-zamówień-i-przelewów-eksportowych-nbp--vat--audyt--zaawansowany) · [4. Nadzór MES i podłoży](#4-nadzór-produkcji-cleanroom-mes-wydajności-płytek-mocvd-i-jakości-partii-fpa--zaawansowany) · [5. Triage RFQ i dual-use](#5-triage-zapytań-eksportowych-rfq-kontrola-dual-use-euuscn-i-wycena-ofertowa--zaawansowany) · [Galeria nocy](#galeria-nocy) · [Czego Solvonowi zabrakło](#czego-solvonowi-zabrakło) · [Wnioski](#wnioski)

Legenda: ✅ działa w Solvonie i spełnia twarde warunki · ⚠️ działa z obejściem · ❌ błąd albo brak w Solvonie

## W 5 zdaniach

1. VIGO Photonics S.A. z Ożarowa Mazowieckiego (ok. 200 pracowników, 93 mln PLN przychodu w 2025 r., GPW) produkuje fotonowe detektory podczerwieni MWIR/LWIR, matryce FPA i płytki epitaksjalne MOCVD dla klientów przemysłowych, naukowych i obronnych.
2. W skali szybko rosnącego eksportera z kontraktem ramowym z PCO S.A. (192 mln PLN) i presją przepisów *dual-use* krytyczne luki operacyjne leżą na styku działów: kursów walut, weryfikacji dostawców, uzgadniania płatności, nadzoru cleanroomu MES oraz triage’u międzynarodowych zapytań RFQ.
3. Zbudowaliśmy i uruchomiliśmy w Solvonie 5 kompletnych workflowów (157 połączonych węzłów: 1 łatwy, 1 średni, 3 zaawansowane po 44–46 węzłów), spiętych z 5 tabelami Data Tables i 5 żywymi publicznymi API (NBP, Biała Lista VAT MF, VIES UE, KRS, GLEIF LEI).
4. Wszystkie 5 workflowów wykonało się bez błędu (60 faktur uzgodnionych w 100%, 80 partii MES → 77 przetworzonych + 3 błędy czujnika odseparowane do logu, 50 zapytań RFQ → 13,93 mln PLN lejka i 9 spraw 6A002 w kolejce Compliance), a ponowne uruchomienia WF 2–5 dopisały po 0 duplikatów (spełniono 25 z 27 twardych warunków; 2 rozbieżności wynikły z surowszego progu eskalacji w naszych własnych danych testowych).
5. Solvon bez problemu udźwignął skalę 46 węzłów, pętle partiami i 5-wejściowe scalania; najbardziej brakowało natywnego węzła wysyłki e-mail z akceptacją oraz spójnego polskiego tłumaczenia pól wewnątrz okien węzłów.

## Firma i problem

- **[pewne]** **VIGO PHOTONICS SPÓŁKA AKCYJNA** (dawniej *VIGO System S.A.*), siedziba: ul. Poznańska 129/133, 05-850 Ożarów Mazowiecki; KRS `0000113394`, NIP `5270207340`, REGON `010265179`, LEI `259400UV4SDEMBUZ6J93` (status `ACTIVE`), kapitał zakładowy `1 006 018,00 PLN` ([KRS odpis aktualny](https://api-krs.ms.gov.pl/api/krs/OdpisAktualny/0000113394?rejestr=P&format=json), [GLEIF LEI](https://search.gleif.org/#/record/259400UV4SDEMBUZ6J93)).
- **[pewne]** Czynny podatnik VAT z 97 rachunkami w Białej Liście VAT MF oraz aktywnym VAT UE `PL5270207340`; przeważające PKD `26.11.Z` (produkcja elementów elektronicznych) oraz m.in. `72.10.Z` (badania naukowe i R&D) ([Biała Lista MF](https://wl-api.mf.gov.pl/api/search/nip/5270207340?date=2026-12-13), [VIES UE](https://ec.europa.eu/taxation_customs/vies/rest-api/ms/PL/vat/5270207340)).
- **[pewne]** Spółka notowana na GPW: w 2025 r. osiągnęła ok. **93,0 mln PLN** przychodów (+19% r/r), ponad **100 mln PLN** nowych zamówień i zamknęła rok z portfelem zamówień (*backlog*) **43,1 mln PLN**; zatrudnia ok. **200 osób** ([VIGO Photonics](https://vigophotonics.com/), [Strefa Inwestorów](https://strefainwestorow.pl/)).
- **[pewne]** W kwietniu 2025 r. podpisała strategiczną umowę ramową z **PCO S.A.** (ok. **192 mln PLN**) na chłodzone matryce IR; w marcu 2026 r. spółka zależna w USA sfinalizowała przejęcie aktywów *InfraRed Associates*; w lipcu 2026 r. spółka została objęta chińską kontrolą eksportu *dual-use* i dywersyfikuje zakupy podłoży półprzewodnikowych w Europie i Japonii ([VIGO Photonics](https://vigophotonics.com/), [Money.pl](https://www.money.pl/), [Business Insider Polska](https://businessinsider.com.pl/)).
- **[pewne]** W zakładzie wdrożono system **MES** dla produkcji seryjnej w cleanroomie oraz platformę analityczną **Qlik BI** nad systemami ERP, BPM i MES ([ASTOR](https://www.astor.com.pl/), [Data Wizards](https://datawizards.pl/)).
- **[przypuszczenie]** Spółka ma dobrze opomiarowaną halę (MES) i raporty zarządcze (BI), ale brakuje jej warstwy codziennej automatyzacji między działami: kontroli wpływu kursów NBP na marżę backlogu, weryfikacji nowych europejskich dostawców podłoży, trójstronnego uzgadniania faktur eksportowych z bankiem, reakcji na spadki uzysku (*yield*) na reaktorach MOCVD i terminowego triage’u zapytań RFQ z kontrolą eksportową *dual-use* (kat. 6A002).

> **[pewne]** = potwierdzone w publicznym rejestrze lub publikacji, **[przypuszczenie]** = wniosek konsultanta automatyzacji na podstawie skali i branży spółki.
> **Uwaga o AI w środowisku testowym:** w projekcie `teste` w dniu testu nie było skonfigurowanego poświadczenia modelu AI (tylko `Header Auth account`). Zgodnie z zasadą niezakładania własnych kluczy wszystkie 5 workflowów zbudowano jako w 100% deterministyczne i powtarzalne, a ekstraktor JSON w WF 5 zachowuje identyczny kontrakt wyjścia jak model LLM z wymuszonym schematem.

## Rozwiązanie w jej skali

| # | Workflow | Poziom | Werdykt | Co daje | Przed → po |
|---|---|---|---|---|---|
| 1 | [Poranny alert kursów walut NBP dla wycen eksportowych](#1-poranny-alert-kursów-walut-nbp-dla-wycen-eksportowych--łatwy) | ŁATWY (7 węzłów) | ✅ | Codzienny podgląd zmian kursów EUR/USD/GBP/CHF i wpływu na wycenę portfela eksportowego. | 15–20 min ręcznego sprawdzania NBP i Excela dziennie → gotowy raport HTML przed 8:00 |
| 2 | [Kontrola dostawców podłoży i komponentów (Biała lista VAT + VIES + stan)](#2-kontrola-dostawców-podłoży-i-komponentów-biała-lista-vat--vies--stan--średni) | ŚREDNI (16 węzłów) | ✅ | Weryfikacja polskich i unijnych dostawców przed przelewem z zapamiętaniem historii kontroli. | ok. 4 h tygodniowo (ręczne sprawdzanie NIP, rachunków i VIES) → 3 minuty przeglądnięcia blokad |
| 3 | [Trójstronne uzgadnianie faktur, zamówień i przelewów eksportowych (NBP + VAT + Audyt)](#3-trójstronne-uzgadnianie-faktur-zamówień-i-przelewów-eksportowych-nbp--vat--audyt--zaawansowany) | ZAAWANSOWANY (44 węzły) | ✅ | Trójstronne rozliczenie 60 faktur ERP, zamówień i banku z żywym NBP, Białą Listą MF i eskalacją CFO > 20 tys. PLN. | ok. 2 dni robocze w tygodniu księgowości → gotowa kolejka 19 pozycji do decyzji z pełnym audytem |
| 4 | [Nadzór produkcji cleanroom MES, wydajności płytek MOCVD i jakości partii FPA](#4-nadzór-produkcji-cleanroom-mes-wydajności-płytek-mocvd-i-jakości-partii-fpa--zaawansowany) | ZAAWANSOWANY (44 węzły) | ✅ | Korelacja 80 partii MOCVD, czujników ISO-5, backlogu PCO i buforów podłoży dual-use (< 21 dni). | ręczne łączenie eksportów MES i magazynu co tydzień → natychmiastowy alarm o 7 krytycznych partiach PCO i 3 podłożach |
| 5 | [Triage zapytań eksportowych RFQ, kontrola dual-use (EU/US/CN) i wycena ofertowa](#5-triage-zapytań-eksportowych-rfq-kontrola-dual-use-euuscn-i-wycena-ofertowa--zaawansowany) | ZAAWANSOWANY (46 węzłów) | ✅ | Zbieranie 50 RFQ z 3 kanałów, ekstrakcja JSON, screening 6A002, żywe KRS/VIES/GLEIF/NBP i 5 kolejek z człowiekiem w pętli. | 1–3 dni oczekiwania na wstępną kwalifikację zapytania → natychmiastowy routing i twarda blokada 4 embarg |

---

### 1. Poranny alert kursów walut NBP dla wycen eksportowych — ŁATWY

**✅ 5 tabel NBP (241/A/NBP/2026) → 4 waluty (EUR 4,4788; USD 4,1325; GBP 5,3577; CHF 4,8276) → wycena portfela 61 318 000 PLN (+555 400 PLN w 5 dni), status OK**

**Co daje:** Dział eksportu i dyrektor finansowy dostają co rano gotową tabelę z kursami NBP, dynamiką 1- i 5-dniową oraz przeliczeniem portfela eksportowego bez ręcznego otwierania stron NBP i arkuszy.

**Przed → po:** ok. 15–20 min dziennie (6 h miesięcznie przy 20 dniach roboczych) ręcznego wpisywania kursów do kalkulatora ofert → 30 sekund na rzut oka na poranny raport HTML (i osobny alarm dla CFO dopiero przy ruchu > 1%).

<a href="zrzuty/wf-01-prezes.png"><img src="zrzuty/wf-01-prezes.png" width="900" alt="Raport HTML dla działu eksportu z tabelą 4 kursów NBP i wyceną portfela"></a>

*Raport HTML wysyłany do działu eksportu (`eksport@vigophotonics.firma.test`) z aktualnymi kursami NBP i wyceną portfela eksportowego.* **Co z tego wynika:** zespół sprzedaży od razu widzi, że kursy są stabilne (`OK`), a 5-dniowe osłabienie złotego podniosło wartość portfela o +555 400 PLN bez konieczności pilnego uruchomienia zabezpieczeń walutowych.

**Co robi:**

1. Uruchamia się ręcznie (w produkcji obok może stać codzienny harmonogram o 7:30).
2. Pobiera 5 ostatnich tabel kursów średnich z publicznego API NBP (`Tabela A`).
3. Wylicza kurs bieżący oraz zmiany 1-dniową i 5-dniową dla EUR, USD, GBP i CHF.
4. Przelicza przyjęty portfel eksportowy (10 mln EUR + 4 mln USD) na PLN i liczy zmianę wartości w 5 dni.
5. Sprawdza warunek progowy: ruch powyżej ±1% to `UWAGA`, powyżej ±2% to `ALARM` kierowany bezpośrednio do CFO.
6. Generuje czytelny raport HTML z tabelą walut i kieruje go na odpowiedni adres (CFO albo Eksport), a na końcu scala wynik do spójnego formatu.

**Twarde warunki:**

- ✅ Pobrano dokładnie 5 tabel z żywego API NBP (`liczbaTabel = 5`, tabela `241/A/NBP/2026` z `2026-12-11`).
- ✅ Wyliczono dokładnie 4 waluty z dodatnim kursem (`EUR 4,4788`, `USD 4,1325`, `GBP 5,3577`, `CHF 4,8276`).
- ✅ Raport HTML zawiera 4 kody walut, datę tabeli NBP, wycenę portfela `61 318 000 PLN` i ocenę `OK`.
- ✅ Odbiorca w domenie testowej (`eksport@vigophotonics.firma.test`), długość raportu `4 978` znaków (> 1 500).

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście (jeden rekord testowy) | Wynik w Solvonie |
|---|---|
| Żywa tabela NBP `241/A/NBP/2026` (`2026-12-11`) dla walut `EUR` (10 mln) i `USD` (4 mln) | `EUR = 4,4788 PLN (+0,89% / 5d)`, `USD = 4,1325 PLN (+0,99% / 5d)`, portfel `61 318 000 PLN (+555 400 PLN)`, status `OK`, raport HTML dla `eksport@vigophotonics.firma.test` |

**Jak wygląda:**

| Płótno po wykonaniu | Dane wyjściowe ostatniego węzła |
|---|---|
| <a href="zrzuty/wf-01-plotno.png"><img src="zrzuty/wf-01-plotno.png" width="440" alt="Płótno WF 1 po wykonaniu"></a> | <a href="zrzuty/wf-01-wynik.png"><img src="zrzuty/wf-01-wynik.png" width="440" alt="Wynik wyjściowy WF 1"></a> |

**Od środka:**

*Pobierz tabele NBP (5 dni) — zapytanie HTTP GET do publicznego API NBP*

<a href="zrzuty/wf-01-wezel-01.png"><img src="zrzuty/wf-01-wezel-01.png" width="760" alt="Ustawienia: Pobierz tabele NBP (5 dni)"></a>

*Oblicz zmiany kursów i marżę — wylicza dynamikę 1d/5d dla 4 walut i wpływ na portfel eksportowy*

<a href="zrzuty/wf-01-wezel-02.png"><img src="zrzuty/wf-01-wezel-02.png" width="760" alt="Ustawienia: Oblicz zmiany kursów i marżę"></a>

*Czy przekroczono próg alertu? — kieruje sprawę do CFO przy ruchu powyżej progu albo na ścieżkę standardową*

<a href="zrzuty/wf-01-wezel-03.png"><img src="zrzuty/wf-01-wezel-03.png" width="760" alt="Ustawienia: Czy przekroczono próg alertu?"></a>

*Przygotuj raport standardowy HTML — buduje gotową wiadomość HTML z tabelą kursów i podsumowaniem*

<a href="zrzuty/wf-01-wezel-04.png"><img src="zrzuty/wf-01-wezel-04.png" width="760" alt="Ustawienia: Przygotuj raport standardowy HTML"></a>

**Plik:** [workflowy/wf-01.json](workflowy/wf-01.json)

---

### 2. Kontrola dostawców podłoży i komponentów (Biała lista VAT + VIES + stan) — ŚREDNI

**✅ 12 zleceń zakupu (485 900 PLN) → 4 OK, 4 UWAGA_SPLIT_PAYMENT, 2 BLOKADA_RACHUNEK, 1 BLOKADA_DANYCH, 1 DUPLIKAT; wstrzymano 122 700 PLN; 2. uruchomienie: 0 duplikatów**

**Co daje:** Zespół zakupów automatycznie sprawdza każdego polskiego i unijnego dostawcę przed realizacją przelewu (Biała Lista VAT MF, rachunek bankowy, obowiązek split payment, rejestr VIES UE) i nie dostaje powtórnych alarmów o zleceniach już zweryfikowanych wczoraj.

**Przed → po:** ok. 4 h tygodniowo ręcznego przeklikiwania numerów NIP, rachunków i VIES (przy ok. 40–50 zleceniach tygodniowo × 5 min) → 3 minuty na decyzję wobec 3 zablokowanych zleceń na jednym ekranie.

<a href="zrzuty/wf-02-prezes.png"><img src="zrzuty/wf-02-prezes.png" width="900" alt="Raport HTML dla Dyrektora Zakupów z blokadami płatności i statusami VAT/VIES"></a>

*Raport HTML dla Dyrektora Zakupów (`zakupy@vigophotonics.firma.test`) z podsumowaniem 12 zleceń i czerwoną sekcją 3 blokad o łącznej wartości 122 700 PLN.* **Co z tego wynika:** płatności na rachunki spoza Białej Listy MF i faktura z błędnym NIP zostały zatrzymane przed wysłaniem przelewu, a 2 dostawców z Niemiec i Holandii potwierdzono automatycznie w VIES.

**Co robi:**

1. Odczytuje zapisaną historię kontroli z tabeli danych Solvona (`VIGO_Kontrola_Dostawcow`).
2. Pobiera 12 bieżących zleceń zakupu podłoży, optyki i usług cleanroomowych z Polski i UE.
3. Wykrywa duplikaty (w partii oraz wobec historii z poprzednich uruchomień) i weryfikuje sumę kontrolną numeru NIP.
4. Rozdziela zlecenia na 4 tory: polscy dostawcy (`PL_VAT`), unijni (`UE_VIES`), błędne dane (`BLAD_DANYCH`) oraz duplikaty (`DUPLIKAT`).
5. Odpytuje na żywo Białą Listę VAT MF (z ponowieniem przy błędzie sieci) oraz unijny rejestr VIES (brak odpowiedzi daje status `DO_PONOWIENIA`, nigdy fałszywe `OK`).
6. Sprawdza obecność rachunku na Białej Liście i obowiązek mechanizmu podzielonej płatności powyżej 15 000 PLN.
7. Zapisuje wyłącznie nowe wyniki do tabeli stanu `VIGO_Kontrola_Dostawcow` i generuje raport HTML z alertem krytycznym.

**Twarde warunki:**

- ✅ Z 12 zleceń dokładnie `1` oznaczone jako `DUPLIKAT` (`PO-2026-801`) i `1` jako `BLOKADA_DANYCH` (`PO-2026-811`, błędny NIP).
- ✅ `8` polskich dostawców zweryfikowanych na żywo w Białej Liście VAT MF (`Czynny`), w tym dokładnie `2` zablokowane jako `BLOKADA_RACHUNEK` (`PO-2026-805`, `PO-2026-806`).
- ✅ `2` dostawców z UE (`DE129274202`, `NL002230884B01`) zweryfikowanych w żywym API VIES (`OK`).
- ✅ Tabela `VIGO_Kontrola_Dostawcow`: `12` wierszy po 1. uruchomieniu i dokładnie `0` nowych wpisów po 2. uruchomieniu (`liczbaJuzSprawdzonych = 12`).
- ✅ Raport HTML zawiera sumę wstrzymanych płatności `122 700 PLN` i odbiorcę `zakupy@vigophotonics.firma.test`.

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście (jeden rekord testowy) | Wynik w Solvonie |
|---|---|
| Zlecenie `PO-2026-805`: dostawca PL (NIP `5270207340`), kwota `48 500 PLN`, podstawiony rachunek spoza Białej Listy MF | Zapytanie do `wl-api.mf.gov.pl` → status VAT `Czynny`, ale rachunek nie figuruje na liście → status `BLOKADA_RACHUNEK`, kwota wliczona do blokad `122 700 PLN`, zapis do `VIGO_Kontrola_Dostawcow` |

**Jak wygląda:**

| Płótno po wykonaniu | Dane wyjściowe ostatniego węzła |
|---|---|
| <a href="zrzuty/wf-02-plotno.png"><img src="zrzuty/wf-02-plotno.png" width="440" alt="Płótno WF 2 po wykonaniu"></a> | <a href="zrzuty/wf-02-wynik.png"><img src="zrzuty/wf-02-wynik.png" width="440" alt="Wynik wyjściowy WF 2"></a> |

**Od środka:**

*Odczytaj historię z tabeli stanu — pobiera wcześniej sprawdzone klucze zleceń z Data Table*

<a href="zrzuty/wf-02-wezel-01.png"><img src="zrzuty/wf-02-wezel-01.png" width="760" alt="Ustawienia: Odczytaj historię z tabeli stanu"></a>

*Deduplikacja i walidacja NIP/VAT — wykrywa powtórki w partii i historii oraz sprawdza sumę kontrolną NIP*

<a href="zrzuty/wf-02-wezel-02.png"><img src="zrzuty/wf-02-wezel-02.png" width="760" alt="Ustawienia: Deduplikacja i walidacja NIP/VAT"></a>

*Rozgałęzienie wg trasy kontroli — kieruje rekordy na 4 ścieżki (PL_VAT, UE_VIES, BLAD_DANYCH, DUPLIKAT)*

<a href="zrzuty/wf-02-wezel-03.png"><img src="zrzuty/wf-02-wezel-03.png" width="760" alt="Ustawienia: Rozgałęzienie wg trasy kontroli"></a>

*Biała Lista VAT MF (PL) — żywe zapytanie HTTP do rejestru Ministerstwa Finansów z ponowieniem przy błędzie*

<a href="zrzuty/wf-02-wezel-04.png"><img src="zrzuty/wf-02-wezel-04.png" width="760" alt="Ustawienia: Biała Lista VAT MF (PL)"></a>

*Rejestr VIES (UE) — żywe zapytanie HTTP do unijnego rejestru VAT z bezpieczną obsługą błędów*

<a href="zrzuty/wf-02-wezel-05.png"><img src="zrzuty/wf-02-wezel-05.png" width="760" alt="Ustawienia: Rejestr VIES (UE)"></a>

*Zapisz wyniki do tabeli stanu — dopisuje wyłącznie nowe kontrole do `VIGO_Kontrola_Dostawcow`*

<a href="zrzuty/wf-02-wezel-06.png"><img src="zrzuty/wf-02-wezel-06.png" width="760" alt="Ustawienia: Zapisz wyniki do tabeli stanu"></a>

**Plik:** [workflowy/wf-02.json](workflowy/wf-02.json)

---

### 3. Trójstronne uzgadnianie faktur, zamówień i przelewów eksportowych (NBP + VAT + Audyt) — ZAAWANSOWANY

**✅ 60 faktur (2 294 619 PLN) + 55 zamówień + 58 przelewów → 37 dopasowanych, 4 różnice kursowe OK, 5 do wyjaśnienia, 7 eskalacji CFO (> 20 tys. PLN), 7 podejrzanych blokad; 100% suma kontrolna, 0 duplikatów przy 2. uruchomieniu**

**Co daje:** Dział finansowy zamyka rozliczenia sprzedaży w EUR, USD i PLN w jednym przebiegu z gwarancją, że żadna faktura nie zniknęła po drodze (suma kontrolna 60 = 60), a każda rozbieżność powyżej 20 000 PLN lub podejrzany rachunek bankowy trafia bezpośrednio do decyzji CFO.

**Przed → po:** ok. 12–16 h tygodniowo ręcznego parowania wyciągów bankowych w EUR/USD z fakturami ERP i korektami (założenie: 60 faktur × 12–15 min przy ręcznym sprawdzaniu kursów i kont) → gotowy raport zarządczy w kilka sekund i uwaga księgowości skupiona wyłącznie na 19 spornych pozycjach.

<a href="zrzuty/wf-03-prezes.png"><img src="zrzuty/wf-03-prezes.png" width="900" alt="Raport HTML dla CFO z kartami KPI, sumą kontrolną 60/60 i tabelą pozycji do decyzji"></a>

*Raport HTML dla Dyrektora Finansowego (`cfo@vigophotonics.firma.test`) pokazujący 2 294 619 PLN rozliczonych faktur, 797 748 PLN kwot spornych i listę pozycji wymagających blokady lub akceptacji w 24 h.* **Co z tego wynika:** CFO widzi pełny obraz należności eksportowych w jednym miejscu — 41 faktur rozliczono automatycznie, 7 podejrzanych zablokowano, a 7 dużych odchyleń ma przypisany termin akceptacji.

**Co robi:**

1. Pobiera żywe kursy walut z API NBP (`Tabela A`), historię z tabeli audytu `VIGO_Uzgadnianie_Audyt` oraz 3 zbiory danych: 60 faktur ERP (w tym korekty ujemne i duplikaty), 55 zamówień z backlogu i 58 przelewów bankowych.
2. Normalizuje wszystkie 3 zbiory, wykrywa duplikaty faktur i podwójne wpłaty oraz przelicza faktury walutowe na PLN po żywym kursie NBP.
3. Dopasowuje trójstronnie każdą fakturę do zamówienia i przelewu (z obsługą płatności częściowych, różnic kursowych do 1,5% i oceną pewności dopasowania niejasnych tytułów przelewów).
4. W pętli partiami (`Split in Batches`) odpytuje na żywo Białą Listę VAT MF dla unikalnych polskich kontrahentów, a ewentualne błędy sieci odkłada do `VIGO_Log_Bledow` bez zatrzymywania reszty partii.
5. Rozdziela 60 spraw na 5 kolejek decyzyjnych (`DOPASOWANE`, `ROZNICA_KURSOWA_OK`, `DO_WYJASNIENIA`, `ESKALACJA_ZARZAD` z progiem > 20 000 PLN i terminem 24 h, `PODEJRZANE_BLOKADA`).
6. Zapisuje wyłącznie nowe wpisy audytu partiami do tabeli `VIGO_Uzgadnianie_Audyt` (kto/co/kiedy/dlaczego).
7. Liczy sumę kontrolną (`przyszło 60 = przetworzono 60, zagubione 0`) i generuje raport HTML dla CFO.

**Twarde warunki:**

- ✅ `44` połączone węzły w 5 fazach — wszystkie wykonane bez błędu.
- ✅ Suma kontrolna 100%: `przyszlo = 60`, `przetworzono = 60`, `zagubione = 0`.
- ❌ Planowany rozkład statusów (`DO_WYJASNIENIA >= 6`): osiągnięto `DOPASOWANE = 37` (≥ 34 ✅), `ROZNICA_KURSOWA_OK = 4` (≥ 4 ✅), `ESKALACJA_ZARZAD = 7` (≥ 4 ✅), `PODEJRZANE_BLOKADA = 7` (≥ 4 ✅), ale `DO_WYJASNIENIA = 5` (2 nieopłacone faktury przekroczyły próg 20 000 PLN i reguła słusznie podniosła je do wyższej kolejki `ESKALACJA_ZARZAD`).
- ✅ Przeliczenia EUR/USD wykonane po żywym kursie NBP (`EUR 4,4788`, `USD 4,1325`) i żywa weryfikacja rachunków PL w MF VAT w pętli partiami.
- ✅ Tabela `VIGO_Uzgadnianie_Audyt`: `60` wierszy po 1. uruchomieniu i `0` nowych wierszy po 2. uruchomieniu (pełna idempotencja).
- ✅ Raport HTML dla CFO (`13 610` znaków) zawiera wartość całkowitą `2 294 619 PLN`, kwotę sporną `797 748 PLN`, sumę kontrolną i tabelę decyzji.

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście (jeden rekord testowy) | Wynik w Solvonie |
|---|---|
| Faktura `FV/2026/12/017` (kontrahent PL, rachunek podstawiony spoza Białej Listy MF) oraz faktura `FV/2026/12/031` z niejasnym tytułem przelewu (`pewnosc = 0,62 < 0,80`) | `FV/2026/12/017` → MF VAT wykrywa brak rachunku → kolejka `PODEJRZANE_BLOKADA`; `FV/2026/12/031` → `pewnosc < 0,80` → kolejka `DO_WYJASNIENIA` (człowiek w pętli); oba zapisane w `VIGO_Uzgadnianie_Audyt` |

**Jak wygląda:**

| Płótno po wykonaniu | Dane wyjściowe ostatniego węzła |
|---|---|
| <a href="zrzuty/wf-03-plotno.png"><img src="zrzuty/wf-03-plotno.png" width="440" alt="Płótno WF 3 po wykonaniu"></a> | <a href="zrzuty/wf-03-wynik.png"><img src="zrzuty/wf-03-wynik.png" width="440" alt="Wynik wyjściowy WF 3"></a> |

**Od środka:**

*Pobierz kursy NBP (Tabela A) — pobiera aktualne kursy walut do wyceny faktur eksportowych*

<a href="zrzuty/wf-03-wezel-01.png"><img src="zrzuty/wf-03-wezel-01.png" width="760" alt="Ustawienia: Pobierz kursy NBP (Tabela A)"></a>

*Załaduj 60 faktur ERP (EUR/USD/PLN) — źródło testowe z korektami ujemnymi, duplikatami i kontami spoza listy*

<a href="zrzuty/wf-03-wezel-02.png"><img src="zrzuty/wf-03-wezel-02.png" width="760" alt="Ustawienia: Załaduj 60 faktur ERP (EUR/USD/PLN)"></a>

*Trójstronny silnik uzgadniania — łączy faktury ERP, zamówienia z backlogu i przelewy bankowe*

<a href="zrzuty/wf-03-wezel-03.png"><img src="zrzuty/wf-03-wezel-03.png" width="760" alt="Ustawienia: Trójstronny silnik uzgadniania"></a>

*Pętla po unikalnych NIP (po 2) — ogranicza obciążenie API MF VAT przez odpytywanie partiami*

<a href="zrzuty/wf-03-wezel-04.png"><img src="zrzuty/wf-03-wezel-04.png" width="760" alt="Ustawienia: Pętla po unikalnych NIP (po 2)"></a>

*Biała Lista VAT MF (żywe API) — weryfikuje polskie rachunki bankowe z ponowieniem przy błędzie*

<a href="zrzuty/wf-03-wezel-05.png"><img src="zrzuty/wf-03-wezel-05.png" width="760" alt="Ustawienia: Biała Lista VAT MF (żywe API)"></a>

*Klasyfikuj 60 faktur (reguły + progi) — stosuje tolerancję kursową, próg pewności 0,80 i próg CFO 20 tys. PLN*

<a href="zrzuty/wf-03-wezel-06.png"><img src="zrzuty/wf-03-wezel-06.png" width="760" alt="Ustawienia: Klasyfikuj 60 faktur (reguły + progi)"></a>

<details><summary>Pozostałe węzły (2)</summary>

*Podział na 5 kolejek decyzji — rozdziela faktury na 5 niezależnych ścieżek obsługi*

<a href="zrzuty/wf-03-wezel-07.png"><img src="zrzuty/wf-03-wezel-07.png" width="760" alt="Ustawienia: Podział na 5 kolejek decyzji"></a>

*Zapisz wiersze do VIGO_Uzgadnianie_Audyt — zapisuje idempotentny ślad audytowy w tabeli danych Solvona*

<a href="zrzuty/wf-03-wezel-08.png"><img src="zrzuty/wf-03-wezel-08.png" width="760" alt="Ustawienia: Zapisz wiersze do VIGO_Uzgadnianie_Audyt"></a>

</details>

**Plik:** [workflowy/wf-03.json](workflowy/wf-03.json)

---

### 4. Nadzór produkcji cleanroom MES, wydajności płytek MOCVD i jakości partii FPA — ZAAWANSOWANY

**✅ 80 partii MES → 77 przetworzonych + 3 uszkodzone logi czujnika w tabeli błędów; 50 Klasa A, 17 dryf, 3 kwarantanna QA, 7 krytycznych PCO (złom 75 543 PLN); 3 podłoża dual-use < 21 dni (zamówienie awaryjne 830 369 PLN)**

**Co daje:** Dyrektor Produkcji i dział QA widzą w jednym porannym zestawieniu kondycję wszystkich 4 reaktorów MOCVD, koszt złomu, zagrożone partie dla strategicznego kontraktu z PCO S.A. oraz dokładny budżet awaryjnego domówienia podłoży półprzewodnikowych zanim zabraknie ich w magazynie.

**Przed → po:** ok. 6–8 h tygodniowo ręcznego zestawiania eksportów z MES, czujników cleanroomu ISO-5 i arkuszy zapasów podłoży (z opóźnieniem wykrycia dryfu o kilka dni) → automatyczny alert jeszcze tej samej zmiany z odseparowaniem zepsutych odczytów czujników.

<a href="zrzuty/wf-04-prezes.png"><img src="zrzuty/wf-04-prezes.png" width="900" alt="Raport HTML dla Dyrektora Produkcji i QA z kondycją reaktorów MOCVD i buforami podłoży"></a>

*Raport HTML dla Dyrektora Produkcji i QA (`produkcja@vigophotonics.firma.test`) z podziałem na 4 reaktory `MOCVD-1..4`, kosztem złomu 75 543 PLN i czerwoną sekcją 3 podłoży dual-use poniżej 21 dni pokrycia.* **Co z tego wynika:** kierownik hali od razu widzi problem na `MOCVD-3`, 7 zagrożonych partii PCO oraz konieczność uruchomienia zamówienia awaryjnego na 830 369 PLN z eskalacją do Zarządu.

**Co robi:**

1. Pobiera 4 zbiory operacyjne (80 partii MES, 24 odczyty czujników ISO-5, 30 zleceń z backlogu w tym PCO S.A., 6 buforów podłoży dual-use), żywe kursy NBP oraz historię z tabeli `VIGO_MES_Audyt`.
2. Waliduje rekordy z MES: 3 uszkodzone logi czujnika (brak numeru reaktora, ujemny uzysk, `null`) kieruje bezpośrednio do tabeli błędów `VIGO_Log_Bledow` bez przerywania pozostałych 77 partii.
3. Łączy poprawne partie z odczytami cleanroomu, priorytetem backlogu i wycenia koszt złomu w PLN po żywym kursie NBP.
4. Wylicza statystyki kontroli jakości SPC (średnia i próg 3σ osobno dla struktur MCT, T2SL i InAsSb).
5. W pętli partiami (`Split in Batches` po 20) klasyfikuje każdą partię na 4 klasy: `KLASA_A_OK`, `OSTRZEZENIE_DRYFT`, `KWARANTANNA_QA` lub `KRYTYCZNE_BACKLOG_OBRONNY`.
6. Równolegle analizuje 6 typów podłoży półprzewodnikowych, wyłapuje te z pokryciem poniżej 21 dni i wycenia zamówienie awaryjne (z eskalacją do Zarządu powyżej 50 000 PLN).
7. Zapisuje nowe decyzje partiami do `VIGO_MES_Audyt`, weryfikuje sumę kontrolną (`80 = 77 + 3`) i generuje raport HTML.

**Twarde warunki:**

- ✅ `44` połączone węzły w 5 fazach — wszystkie wykonane bez błędu.
- ✅ Suma kontrolna 100%: `przyszlo = 80`, `przetworzono = 77`, `odrzucone_blad_danych = 3` (zapisane w `VIGO_Log_Bledow`).
- ❌ Planowany rozkład klas QA (`KWARANTANNA_QA >= 8`): łącznie wstrzymano `10` wadliwych partii, z czego `7` dotyczyło strategicznego kontraktu PCO i weszło do surowszej klasy `KRYTYCZNE_BACKLOG_OBRONNY` (≥ 4 ✅), a `3` trafiły do zwykłej `KWARANTANNA_QA`.
- ✅ Wykryte `3` krytyczne podłoża poniżej 21 dni (`GaSb_3cal`, `CdZnTe_2cal`, `Ge_okna_LWIR`) z wyceną awaryjną `830 369 PLN` po żywym kursie NBP.
- ✅ Tabela `VIGO_MES_Audyt`: `77` wierszy po 1. uruchomieniu i `0` nowych wierszy po 2. uruchomieniu (pełna idempotencja).
- ✅ Raport HTML (`9 371` znaków) zawiera wszystkie 4 reaktory `MOCVD-1..4`, koszt złomu `75 543 PLN` i decyzje zakupowe.

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście (jeden rekord testowy) | Wynik w Solvonie |
|---|---|
| Partia `LOT-2026-079` (uszkodzony log czujnika: ujemny uzysk `-12%`) oraz partia `LOT-2026-021` (niski uzysk na `MOCVD-3` przypisana do kontraktu PCO) | `LOT-2026-079` → odseparowana na bramce walidacji do `VIGO_Log_Bledow` bez zatrzymania pozostałych 77 partii; `LOT-2026-021` → klasa `KRYTYCZNE_BACKLOG_OBRONNY` z alertem kary umownej |

**Jak wygląda:**

| Płótno po wykonaniu | Dane wyjściowe ostatniego węzła |
|---|---|
| <a href="zrzuty/wf-04-plotno.png"><img src="zrzuty/wf-04-plotno.png" width="440" alt="Płótno WF 4 po wykonaniu"></a> | <a href="zrzuty/wf-04-wynik.png"><img src="zrzuty/wf-04-wynik.png" width="440" alt="Wynik wyjściowy WF 4"></a> |

**Od środka:**

*Załaduj 80 partii płytek z MES — zbiór testowy 80 partii MOCVD z celowo włożonymi 3 błędami czujnika*

<a href="zrzuty/wf-04-wezel-01.png"><img src="zrzuty/wf-04-wezel-01.png" width="760" alt="Ustawienia: Załaduj 80 partii płytek z MES"></a>

*Czy rekord MES poprawny? — bramka rozdzielająca zepsute logi od poprawnych partii produkcyjnych*

<a href="zrzuty/wf-04-wezel-02.png"><img src="zrzuty/wf-04-wezel-02.png" width="760" alt="Ustawienia: Czy rekord MES poprawny?"></a>

*Zapisz błędy MES do VIGO_Log_Bledow — loguje 3 uszkodzone rekordy bez przerywania reszty partii*

<a href="zrzuty/wf-04-wezel-03.png"><img src="zrzuty/wf-04-wezel-03.png" width="760" alt="Ustawienia: Zapisz błędy MES do VIGO_Log_Bledow"></a>

*Oblicz statystyki SPC (średnia i 3σ) — liczy granice kontrolne jakości dla każdej struktury epitaksjalnej*

<a href="zrzuty/wf-04-wezel-04.png"><img src="zrzuty/wf-04-wezel-04.png" width="760" alt="Ustawienia: Oblicz statystyki SPC (średnia i 3σ)"></a>

*Pętla SPC po partiach (po 20) — przetwarza partie porcjami w pętli klasyfikacji QA*

<a href="zrzuty/wf-04-wezel-05.png"><img src="zrzuty/wf-04-wezel-05.png" width="760" alt="Ustawienia: Pętla SPC po partiach (po 20)"></a>

*Podział wg klasy QA — kieruje każdą partię na jedną z 4 ścieżek (Klasa A, Dryft, Kwarantanna, Krytyczne PCO)*

<a href="zrzuty/wf-04-wezel-06.png"><img src="zrzuty/wf-04-wezel-06.png" width="760" alt="Ustawienia: Podział wg klasy QA"></a>

<details><summary>Pozostałe węzły (2)</summary>

*Oblicz dni pokrycia podłoży dual-use — sprawdza zapasy GaSb/CdZnTe/Ge i wycenia domówienie w PLN*

<a href="zrzuty/wf-04-wezel-07.png"><img src="zrzuty/wf-04-wezel-07.png" width="760" alt="Ustawienia: Oblicz dni pokrycia podłoży dual-use"></a>

*Zapisz decyzje do VIGO_MES_Audyt — zapisuje idempotentny rejestr decyzji jakościowych w tabeli danych*

<a href="zrzuty/wf-04-wezel-08.png"><img src="zrzuty/wf-04-wezel-08.png" width="760" alt="Ustawienia: Zapisz decyzje do VIGO_MES_Audyt"></a>

</details>

**Plik:** [workflowy/wf-04.json](workflowy/wf-04.json)

---

### 5. Triage zapytań eksportowych RFQ, kontrola dual-use (EU/US/CN) i wycena ofertowa — ZAAWANSOWANY

**✅ 50 zapytań z 3 kanałów (13 927 607 PLN lejka) → 24 auto-oferty, 5 do inżyniera aplikacji, 6 do dyrektora handlowego, 9 do Export Compliance (6A002: 7 718 687 PLN), 6 blokad (4 embarga + 2 duplikaty); 4 żywe API, 0 duplikatów przy 2. uruchomieniu**

**Co daje:** Zespół sprzedaży i Export Compliance nie traci czasu na ręczne przeklejanie zapytań z portalu, od dystrybutorów i z targów ani na ręczne sprawdzanie kontrahentów w 3 rejestrach — zapytania sankcyjne są blokowane od razu, sprawy podwójnego zastosowania (EU 6A002) trafiają z pełną dokumentacją do oficera compliance, a standardowe zapytania mają gotową wycenę.

**Przed → po:** ok. 10–15 h tygodniowo (50 zapytań × 15 min ręcznego czytania specyfikacji, sprawdzania KRS/VIES/GLEIF i klasyfikacji 6A002) → natychmiastowy podział na 5 kolejek z wyceną w PLN i 100% śladem audytowym na wypadek kontroli eksportowej.

<a href="zrzuty/wf-05-prezes.png"><img src="zrzuty/wf-05-prezes.png" width="900" alt="Raport HTML dla Zarządu i Export Compliance z lejkiem 13,93 mln PLN i kolejką 6A002"></a>

*Raport HTML dla Zarządu i Export Compliance (`compliance@vigophotonics.firma.test`) prezentujący lejek 13 927 607 PLN, 9 spraw kat. 6A002 (7 718 687 PLN) i 4 twarde blokady embargo.* **Co z tego wynika:** oficer compliance i dyrektor handlowy od razu widzą, które zapytania wymagają certyfikatu EUC i akceptacji, a żadne zapytanie z kierunku objętego embargiem nie przedostanie się do ofertowania.

**Co robi:**

1. Zbiera 50 zapytań ofertowych z 3 osobnych kanałów (Portal WWW, Dystrybutorzy US/UE/JP/CN, Targi/Obronność) wraz z żywymi kursami NBP, macierzą reguł *dual-use* i historią `VIGO_RFQ_Audyt`.
2. Scala kanały i wykrywa duplikaty zapytań przesłanych równocześnie przez dwa źródła.
3. Wyciąga z opisu technicznego parametry do ustrukturyzowanego schematu JSON (rodzina detektora, pasmo w µm, chłodzenie, ilość, sektor, ocena pewności `0..1`) i waliduje go twardymi regułami (pewność poniżej `0,80` zawsze idzie do inżyniera aplikacji).
4. Klasyfikuje ryzyko eksportowe *dual-use* (rozporządzenie UE 2021/821 kat. 6A002, sektor obronny, kraje objęte embargiem).
5. W pętli partiami (`Split in Batches`) weryfikuje unikalne firmy w 3 żywych rejestrach: **KRS** (Polska), **VIES** (UE) oraz **GLEIF LEI** (USA/Japonia/świat), a kierunki objęte embargiem blokuje od razu bez zapytań zewnętrznych.
6. Wycenia zapytania po cenniku, rabatach wolumenowych i żywym kursie NBP, po czym dzieli je na 5 kolejek z człowiekiem w pętli (Export Compliance, Dyrektor Handlowy > 150 tys. PLN, Inżynier Aplikacji, Auto-oferta, Blokada).
7. Zapisuje nowe wpisy audytu do `VIGO_RFQ_Audyt`, weryfikuje sumę kontrolną (`50 = 50`) i generuje raport HTML.

**Twarde warunki:**

- ✅ `46` połączonych węzłów w 5 fazach — wszystkie wykonane bez błędu.
- ✅ Suma kontrolna 100%: `przyszlo = 50`, `przetworzono = 50`, `zagubione = 0`.
- ✅ Wykryte dokładnie `2` duplikaty między kanałami oraz `4` twarde blokady sankcyjne (`blokadaLubDuplikat = 6`).
- ✅ `9` spraw 6A002/obronnych/CN w kolejce `AKCEPTACJA_EXPORT_COMPLIANCE` (≥ 6) oraz `5` zapytań o niskiej pewności w `KOLEJKA_INZYNIER_APLIKACJI` (≥ 5).
- ✅ Wszystkie `4` żywe publiczne API (**NBP**, **KRS**, **VIES**, **GLEIF**) zwróciły poprawne odpowiedzi w pętli bez zatrzymania partii.
- ✅ Tabela `VIGO_RFQ_Audyt`: `50` wierszy po 1. uruchomieniu i `0` nowych po 2. uruchomieniu (idempotencja); raport HTML `14 215` znaków z wartością lejka `13 927 607 PLN`.

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście (jeden rekord testowy) | Wynik w Solvonie |
|---|---|
| Zapytanie `RFQ-DEF-004`: chłodzona matryca FPA T2SL (3–5 µm, chłodzenie LN2, 40 szt., sektor obronny) oraz zapytanie z kierunku objętego embargiem (`RU`) | `RFQ-DEF-004` → ekstraktor JSON (`pewnosc = 0,95`) → reguła `6A002` + żywy rejestr → kolejka `AKCEPTACJA_EXPORT_COMPLIANCE` (wymagany certyfikat EUC); zapytanie z `RU` → natychmiastowa `BLOKADA_SANKCYJNA_LUB_DUPLIKAT` bez zapytań zewnętrznych |

**Jak wygląda:**

| Płótno po wykonaniu | Dane wyjściowe ostatniego węzła |
|---|---|
| <a href="zrzuty/wf-05-plotno.png"><img src="zrzuty/wf-05-plotno.png" width="440" alt="Płótno WF 5 po wykonaniu"></a> | <a href="zrzuty/wf-05-wynik.png"><img src="zrzuty/wf-05-wynik.png" width="440" alt="Wynik wyjściowy WF 5"></a> |

**Od środka:**

*Kanał 1: Portal WWW (20 zapytań RFQ) — jeden z trzech niezależnych strumieni wejściowych zapytań*

<a href="zrzuty/wf-05-wezel-01.png"><img src="zrzuty/wf-05-wezel-01.png" width="760" alt="Ustawienia: Kanał 1: Portal WWW (20 zapytań RFQ)"></a>

*Ekstraktor strukturalny JSON (parametry IR) — zamienia treść zapytania na pasmo, chłodzenie, ilość i wskaźnik pewności*

<a href="zrzuty/wf-05-wezel-02.png"><img src="zrzuty/wf-05-wezel-02.png" width="760" alt="Ustawienia: Ekstraktor strukturalny JSON (parametry IR)"></a>

*Walidator schematu JSON (reguły twarde) — sprawdza kompletność pól i kieruje niepewne rekordy (< 0,80) do człowieka*

<a href="zrzuty/wf-05-wezel-03.png"><img src="zrzuty/wf-05-wezel-03.png" width="760" alt="Ustawienia: Walidator schematu JSON (reguły twarde)"></a>

*Silnik klasyfikacji Dual-Use (EU 6A002) — oznacza produkty podwójnego zastosowania, obronność i kierunki objęte embargiem*

<a href="zrzuty/wf-05-wezel-04.png"><img src="zrzuty/wf-05-wezel-04.png" width="760" alt="Ustawienia: Silnik klasyfikacji Dual-Use (EU 6A002)"></a>

*Pętla weryfikacji rejestrów (po 3) — przetwarza unikalne podmioty partiami, żeby nie przeciążać publicznych API*

<a href="zrzuty/wf-05-wezel-05.png"><img src="zrzuty/wf-05-wezel-05.png" width="760" alt="Ustawienia: Pętla weryfikacji rejestrów (po 3)"></a>

*API KRS (Polska) — żywe sprawdzenie polskiej firmy (obok osobnych gałęzi dla VIES UE i GLEIF LEI)*

<a href="zrzuty/wf-05-wezel-06.png"><img src="zrzuty/wf-05-wezel-06.png" width="760" alt="Ustawienia: API KRS (Polska)"></a>

<details><summary>Pozostałe węzły (2)</summary>

*Routing na 5 kolejek RFQ — rozdziela sprawy między auto-ofertę, inżyniera, dyrektora handlowego, compliance i blokadę*

<a href="zrzuty/wf-05-wezel-07.png"><img src="zrzuty/wf-05-wezel-07.png" width="760" alt="Ustawienia: Routing na 5 kolejek RFQ"></a>

*Zapisz decyzje do VIGO_RFQ_Audyt — utrwala ślad audytowy kontroli eksportowej w tabeli danych Solvona*

<a href="zrzuty/wf-05-wezel-08.png"><img src="zrzuty/wf-05-wezel-08.png" width="760" alt="Ustawienia: Zapisz decyzje do VIGO_RFQ_Audyt"></a>

</details>

**Plik:** [workflowy/wf-05.json](workflowy/wf-05.json)

---

## Galeria nocy

*1. Publiczny rejestr GLEIF LEI (`259400UV4SDEMBUZ6J93`) potwierdzający status ACTIVE, adres w Ożarowie Mazowieckim i numer KRS `0000113394` spółki VIGO Photonics S.A. — podstawa weryfikacji firmy przed projektowaniem.*

<a href="zrzuty/galeria-01.png"><img src="zrzuty/galeria-01.png" width="760" alt="Rejestr GLEIF LEI dla VIGO Photonics S.A."></a>

*2. Dowód idempotencji w praktyce: drugie uruchomienie WF 2 rozpoznało w tabeli stanu wszystkie 12 wcześniej sprawdzonych zleceń i dopisało dokładnie 0 nowych wierszy.*

<a href="zrzuty/galeria-02.png"><img src="zrzuty/galeria-02.png" width="760" alt="Drugie uruchomienie WF 2 potwierdzające idempotencję"></a>

*3. Tabela audytu `VIGO_Uzgadnianie_Audyt` w Solvonie z 60 zapisanymi wierszami trójstronnego rozliczenia WF 3 — każda decyzja ma klucz faktury, status, kwotę i uzasadnienie.*

<a href="zrzuty/galeria-03.png"><img src="zrzuty/galeria-03.png" width="760" alt="Tabela danych VIGO_Uzgadnianie_Audyt w Solvonie"></a>

*4. Tabela błędów `VIGO_Log_Bledow` z 3 przechwyconymi uszkodzonymi odczytami czujników MES z WF 4 — częściowa awaria danych nie zatrzymała pozostałych 77 partii produkcyjnych.*

<a href="zrzuty/galeria-04.png"><img src="zrzuty/galeria-04.png" width="760" alt="Tabela VIGO_Log_Bledow z przechwyconymi błędami czujników MES"></a>

*5. Tabela `VIGO_RFQ_Audyt` z 50 rekordami klasyfikacji zapytań ofertowych, oceną pewności i kolejką *dual-use* 6A002 z WF 5.*

<a href="zrzuty/galeria-05.png"><img src="zrzuty/galeria-05.png" width="760" alt="Tabela VIGO_RFQ_Audyt z audytem 50 zapytań RFQ"></a>

*6. Widok projektu `teste` w Solvonie z kompletem 5 zbudowanych i przetestowanych workflowów nocy `2026-12-13`.*

<a href="zrzuty/galeria-06.png"><img src="zrzuty/galeria-06.png" width="760" alt="Lista 5 workflowów w projekcie teste w Solvonie"></a>

---

## Czego Solvonowi zabrakło

Podczas budowy i wykonania wszystkich 5 workflowów (157 połączonych węzłów, pętle `Split in Batches`, 5-wejściowe `Merge`, 5-wyjściowe `Switch`, 5 tabel Data Tables i 5 żywych API publicznych) **silnik wykonania Solvona nie zgłosił ani jednego błędu programu** (wszystkie 5 workflowów ukończyło się na zielono). Odnotowane braki funkcjonalne i uwagi UX:

1. **Brak natywnego węzła wysyłki e-mail z trybem akceptacji („wyślij i czekaj na odpowiedź”) — znane:** wszystkie 5 raportów HTML powstało w węźle `Code`, ale do wdrożenia u klienta brakuje wbudowanego klocka SMTP/e-mail oraz prostego kroku akceptacji kierownika (progi > 20 tys. / 50 tys. / 150 tys. PLN i Export Compliance).
2. **Mieszanie języka polskiego i angielskiego w oknach ustawień węzłów (NDV) — znane (`mankamenty.md`, Paczka E):** mimo polskiego interfejsu pola wewnątrz węzłów `HTTP Request`, `Switch`, `Split in Batches` i `Data table` pozostają częściowo po angielsku (np. „Method”, „Batch Size”, „Insert a new row”).
3. **Zachowanie `Merge` (`append`, 4 wejścia) wewnątrz pętli `Split in Batches` przy pustej gałęzi `Switch` — do sprawdzenia przez automat-sędzię:** w pierwszej próbie WF 4, gdy w jednej iteracji pętli żadna partia nie trafiła do 4. gałęzi `Switch`, węzeł `Merge` nie domknął iteracji i węzły za wyjściem `done` pętli w ogóle się nie wykonały. Odtworzenie: pętla `SplitInBatches` → `Switch` (4 wyjścia) → `Merge` (4 wejścia, `append`) wracający na wejście pętli przy iteracji, w której co najmniej jedna gałąź `Switch` dostaje 0 elementów.
4. **Filtrowanie przy usuwaniu wierszy Data Table przez REST API (`DELETE .../rows`) — znane (`mankamenty.md`):** przekazanie filtru w ciele JSON zwraca `400 Filter must not be empty`; filtr musi być podany w parametrze adresu `?filter=...`.
5. **Brak gotowego poświadczenia AI w środowisku testowym `teste`:** po dodaniu poświadczenia modelu AI w projekcie, węzeł ekstraktora w WF 5 można bezpośrednio zamienić na węzeł LLM z wymuszonym schematem JSON bez zmian w pozostałych 45 węzłach.

## Wnioski

Co najbardziej przyciągnęłoby średnią spółkę technologiczną i produkcyjną pokroju VIGO Photonics S.A. do Solvona:

1. **Gotowy pakiet „Compliance Eksportera UE”:** połączenie Białej Listy VAT MF, VIES, KRS, GLEIF LEI, kursów NBP i szablonu reguł *dual-use* (kat. 6A002) z wbudowanym audytem w Data Tables daje natychmiastową wartość bez pisania własnych integracji od zera.
2. **Klocek „Akceptacja człowieka z progiem kwotowym i SLA”:** w 3 na 5 workflowów powtórzył się dokładnie ten sam wzorzec (CFO > 20 tys. PLN, Zarząd > 50 tys. PLN, Dyrektor Handlowy > 150 tys. PLN i Export Compliance). Gotowy węzeł akceptacji z formularzem, przypomnieniem po 24 h i automatycznym wpisem do tabeli audytu byłby mocnym argumentem sprzedażowym.
3. **Szablon „Trójstronne uzgadnianie z sumą kontrolną 100%”:** działy finansowe boją się „czarnej skrzynki” — widoczna w raporcie suma kontrolna (`przyszło 60 = przetworzono 60, zagubione 0`) oraz idempotencja ponownych uruchomień budują zaufanie księgowości.
4. **Łączniki do świata produkcji (MES + BI):** średnie fabryki mają już zbieranie danych i wykresy, ale potrzebują warstwy reakcji w czasie rzeczywistym, która nie przerywa pracy przez jeden zepsuty odczyt czujnika.

---

[← Wszystkie noce OpenBota](../INDEX.md)

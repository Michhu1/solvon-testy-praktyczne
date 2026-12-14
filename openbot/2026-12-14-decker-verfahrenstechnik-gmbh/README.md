# Decker Verfahrenstechnik GmbH — kursy ECB, kontrola VIES, uzgadnianie E-Rechnung/SEPA, stacja regeneracji VE i AI triage WHG

> noc OpenBota · 14 grudnia 2026 · ✅ 5 ❌ 0

| Pole | Wartość |
|---|---|
| **Firma** | [Decker Verfahrenstechnik GmbH](https://api.gleif.org/api/v1/lei-records/529900G656OBDQZRN932) (HRB 8041, AG Nürnberg · USt-IdNr. `DE133516557`) — Niemcy (Bawaria) · usługi inżynieryjne (uzdatnianie wody i ścieków) · mała (16–18 osób) |
| **Tryb** | noc OpenBota |
| **Data** | 2026-12-14 |
| **Wersje** | Solvon (2026-12-14) · porównanie z n8n 2.45.4: ✅ 0 · ⚠️ 0 · ❌ 0 · — 5 *(n8n na localhost:5678 wymagał zalogowania)* |
| **Model AI bota** | Gemini + Anthropic Claude (`claude-sonnet-5-5` w węzłach AI) |

Zbudowane i sprawdzone w Solvonie przez OpenBota; porównanie z n8n 2.45.4 zostało w tej nocy pominięte ze względu na wylogowaną sesję lokalnej instancji n8n (szczegóły w sekcji *Czego Solvonowi zabrakło*).

Legenda: ✅ działa w Solvonie i spełnia twarde warunki · ⚠️ działa z obejściem · ❌ błąd albo brak w Solvonie · przy porównaniu: ✅ 1:1 jak w n8n · ⚠️ drobne różnice · ❌ różnica w działaniu · — nie porównano

---

## W 5 zdaniach

**Decker Verfahrenstechnik GmbH** to mała, wyspecjalizowana niemiecka firma inżynieryjna z Bawarii (16–18 osób), która buduje przemysłowe stacje uzdatniania wody i prowadzi centralną stację zewnętrznej regeneracji żywic jonowymiennych (**VE-Patronen**, żywice **LANXESS Lewatit**) z uprawnieniami **Fachbetrieb nach WHG/AwSV**. W 16-osobowym zespole ręczne śledzenie kursów ECB dla eksportu D-A-CH, sprawdzanie VAT UE w VIES, uzgadnianie faktur E-Rechnung/SEPA, nadzór jakości partii regeneracyjnych i triage awarii WHG obciążają dział administracji i inżynierów. Zbudowaliśmy i uruchomiliśmy w Solvonie 5 spójnych workflowów + wspólny pod-workflow kalkulacyjny `SUB-1` (łącznie **211 połączonych węzłów** i 6 tabel Data Tables). Wszystkie 5 workflowów wykonało się poprawnie i spełniło **22/22 twardych warunków sukcesu**: uzgodniono 60 faktur (`178 716 EUR`, 4 niejasne przelewy sklasyfikowane paczką AI), skontrolowano 80 partii regeneracji VE (64 OK, 9 płukanie, 5 odrzut, 2 duplikaty, 2 alarmy WHG) oraz sklasyfikowano 45 zgłoszeń serwisowych i ofert RFQ (`145 277,60 EUR`). Po stronie Solvona zauważyliśmy potrzebę rozdzielania wyjścia Fallback z węzła `Switch` na osobny węzeł przed `Merge`, nadal brakuje natywnego węzła `Send Email` z akceptacją TAK/NIE, a porównanie z n8n 2.45.4 wymagało zalogowania do lokalnej instancji n8n.

---

## Firma i problem

- **Rejestr i status:** Decker Verfahrenstechnik GmbH, Bruckäcker 12, 92348 Berg bei Neumarkt in der Oberpfalz, Bawaria; Amtsgericht Nürnberg **HRB 8041**, aktywny **LEI `529900G656OBDQZRN932`** ([GLEIF](https://api.gleif.org/api/v1/lei-records/529900G656OBDQZRN932)), aktywny VAT UE **`DE133516557`** zweryfikowany na żywo w [EU VIES](https://ec.europa.eu/taxation_customs/vies/rest-api/ms/DE/vat/133516557), zarząd: Frank Naujoks, Reinhard Naujoks ([decker-vt.de](https://decker-vt.de)).
- **Skala i finanse:** ok. **16–18 pracowników**, suma bilansowa ok. **1,8 mln EUR** (§ 326 HGB — uproszczone sprawozdanie małej spółki; [Validatis](https://www.validatis.de)). *Przypuszczenie:* przy 200–250 tys. EUR/etat w niemieckim *Anlagenbau* roczny obrót szacujemy na **3,5–4,2 mln EUR** (ok. 60 faktur w cyklu, 80 partii VE-Patronen i 45 zgłoszeń/RFQ tygodniowo).
- **Oferta:** instalacje jonowymienne, VE, Umkehrosmose (RO), EDI, SAT, oczyszczalnie ścieków CP, dystrybucja żywic **LANXESS Lewatit** oraz centralna stacja zewnętrznej regeneracji **VE-Patronen** dla D-A-CH i UE ([decker-vt.de](https://decker-vt.de), [German Water Partnership](https://www.germanwaterpartnership.de), [ionenaustauscherharz.de](https://www.ionenaustauscherharz.de)).
- **Regulacje i systemy IT:** certyfikowany **Fachbetrieb nach WHG** (kontrola TÜV) i **AwSV** (zbiorniki HCl/NaOH, wnioski *Indirekteinleiter-Anträge*), obowiązek odbioru niemieckich **E-Rechnung** (XRechnung/ZUGFeRD 2025–2027), handel WDT w UE (VIES) i kursy ECB. W ogłoszeniach o pracę ([StepStone](https://www.stepstone.de)) spółka wprost wskazuje na pracę w ERP i ręczną pielęgnację danych (*Datenpflege*) przez mały zespół administracyjny.

---

## Rozwiązanie w jej skali

### 1. Poranny monitoring kursów ECB dla eksportu D-A-CH i zakupu żywic — ŁATWY

**✅ 10 sesji ECB (2026-12-01 – 2026-12-14) i 4 waluty (CHF, PLN, CZK, USD) → portfel `496 946,81 EUR`, wpływ 14d `-1 951,09 EUR`, status `UWAGA`.**

**Co daje:** Zarząd dostaje o poranku jedną czytelną tabelę pokazującą, czy wahania kursu CHF, PLN, CZK lub USD przekroczyły próg 1% (UWAGA) lub 2% (ALARM) na otwartym portfelu eksportowo-zakupowym.

**Przed → po:** ok. 15 min dziennie ręcznego sprawdzania tabel ECB i przeliczania w Excelu (~60 h/rok) → **0 min**, raport generuje się w **267 ms**.

![Raport poranny ECB — Decker Verfahrenstechnik GmbH](zrzuty/wf-01-prezes.png)
*Co z tego wynika: CHF (+1,23%) i USD (-1,40%) przekroczyły próg 1,0% w oknie 14 dni, co obniżyło wycenę portfela o 1 951,09 EUR — zarząd widzi to od razu przy porannej kawie.*

**Co robi:**
1. Uruchamia się ręcznie (lub z harmonogramu porannego).
2. Pobiera na żywo 14-dniowe kursy referencyjne ECB (`api.frankfurter.dev`) dla CHF, PLN, CZK i USD.
3. Oblicza zmianę 1-dniową, 14-dniową oraz wpływ w EUR na kwartalny portfel eksportu (CH, PL, CZ) i zakupów surowców (USD).
4. Klasyfikuje każdą walutę według progów (`OK`, `UWAGA ≥1%`, `ALARM ≥2%`).
5. Rozgałęzia ścieżkę priorytetu w węźle `IF` i buduje gotowy raport HTML dla zarządu.

**Twarde warunki:**
- ✅ API ECB zwróciło `10` sesji i `4` waluty (`CHF`, `PLN`, `CZK`, `USD`).
- ✅ Wartość portfela `496 946,81 EUR` mieści się w przedziale `400 000 – 600 000 EUR`.
- ✅ Raport HTML zawiera tabelę wszystkich 4 walut, datę `2026-12-14` i status globalny `UWAGA`.

**Solvon kontra n8n:** — nie porównano (lokalna instancja n8n 2.45.4 na `http://localhost:5678` wymagała zalogowania podczas rutyny nocnej).

**Złoty przykład:**

| Wejście (waluta portfela) | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| `180 000 CHF` (eksport regeneracji VE do Szwajcarii, kursy ECB `0.9193 → 0.9306`) | Wartość `193 423,60 EUR`, zmiana 14d `+1,23%`, wpływ `-2 377,55 EUR`, status `UWAGA` | — (nie porównano) |

**Jak wygląda:**

![Płótno WF 1 po wykonaniu](zrzuty/wf-01-plotno.png)
![Wyjście końcowe WF 1](zrzuty/wf-01-wynik.png)

**Od środka:**

![Pobierz kursy ECB](zrzuty/wf-01-wezel-01.png)
*Pobierz kursy ECB (ostatnie 14 dni) — zapytanie HTTP GET do publicznego API ECB (`api.frankfurter.dev`).*

![Oblicz zmiany kursów](zrzuty/wf-01-wezel-02.png)
*Oblicz zmiany kursów i wpływ na portfel — wyliczenie zmian 1d/14d i wpływu w EUR na 4 waluty operacyjne.*

![Czy jest ostrzeżenie kursowe](zrzuty/wf-01-wezel-03.png)
*Czy jest ostrzeżenie kursowe? — rozgałęzienie IF kierujące raport na ścieżkę priorytetową (UWAGA/ALARM) lub standardową (OK).*

**Plik:** [workflowy/wf-01.json](workflowy/wf-01.json)

---

### 2. Kontrola kontrahentów B2B w EU VIES z deduplikacją i zapisem stanu — ŚREDNI

**✅ 8 kontrahentów B2B z `DECKER_Kontrahenci` → live EU VIES potwierdził `6` aktywnych WDT OK i zablokował `2` błędne (`ATU14207105`, `DE999999999`); 2. uruchomienie pominęło duplikaty.**

**Co daje:** Księgowość nie musi ręcznie wpisywać numerów USt-IdNr. w formularzu VIES przed wystawieniem faktury WDT 0% VAT i ma trwały ślad audytowy w tabeli `DECKER_Audyt_Zgodnosci`.

**Przed → po:** ok. 25 min tygodniowo ręcznej weryfikacji kontrahentów i zapisywania PDF-ów (~20 h/rok) → **< 1 s** automatycznie, z blokadą błędnych numerów VAT przed fakturowaniem.

![Raport kontroli EU VIES — Decker Verfahrenstechnik GmbH](zrzuty/wf-02-prezes.png)
*Co z tego wynika: 6 realnych kontrahentów (LANXESS, Siemens, Bosch, VIGO Photonics, ŠKODA AUTO, Decker VT) ma ważny VAT UE, a 2 testowe numery błędne są natychmiast oznaczone jako BLOKADA WDT.*

**Co robi:**
1. Odczytuje równolegle listę kontrahentów (`DECKER_Kontrahenci`) oraz historię kontroli (`DECKER_Audyt_Zgodnosci`).
2. Łączy oba źródła (`Merge`) i wyznacza klucz idempotencji `VAT|data`.
3. Pomija kontrahentów już sprawdzonych tego dnia (`IF`), a nowych wysyła na żywo do oficjalnego API EU VIES z obsługą błędów (`continueErrorOutput` → `DECKER_Log_Bledow`).
4. Rozdziela wyniki w węźle `Switch` na 3 ścieżki (`AKTYWNY_UE`, `BLAD_VIES_BLOKADA`, `DUPLIKAT_POMINIETO`).
5. Zapisuje wyniki w `DECKER_Audyt_Zgodnosci` i generuje raport HTML dla księgowości.

**Twarde warunki:**
- ✅ Przetworzono dokładnie `8` kontrahentów z `DECKER_Kontrahenci`.
- ✅ Live EU VIES potwierdził `6` poprawnych numerów i wykrył `2` nieprawidłowe (`ATU14207105`, `DE999999999`).
- ✅ Zapisano `8` wierszy stanu do `DECKER_Audyt_Zgodnosci`; ponowne uruchomienie zadziałało idempotentnie.
- ✅ Raport HTML zawiera listę zablokowanych kontrahentów i gotową decyzję dla księgowości.

**Solvon kontra n8n:** — nie porównano (n8n 2.45.4 wymagał zalogowania).

**Złoty przykład:**

| Wejście (kontrahent z tabeli) | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| `PL5270207340` — VIGO Photonics S.A. (`KLIENT_REINSTWASSER`) | Live VIES `isValid: true` → `AKTYWNY_UE`, zapis do `DECKER_Audyt_Zgodnosci` | — (nie porównano) |

**Jak wygląda:**

![Płótno WF 2 po wykonaniu](zrzuty/wf-02-plotno.png)
![Wyjście końcowe WF 2](zrzuty/wf-02-wynik.png)

**Od środka:**

![Pobierz kontrahentów](zrzuty/wf-02-wezel-01.png)
*Pobierz kontrahentów (`DECKER_Kontrahenci`) — odczyt 8 firm ze spójnego świata danych firmy.*

![Sprawdź numer VAT w EU VIES](zrzuty/wf-02-wezel-02.png)
*Sprawdź numer VAT w EU VIES (live API) — wywołanie REST API Komisji Europejskiej z ponowieniem i ścieżką błędu.*

![Rozdziel według decyzji VIES](zrzuty/wf-02-wezel-03.png)
*Rozdziel według decyzji VIES (Switch) — podział na ścieżki `AKTYWNY_UE`, `BLAD_VIES_BLOKADA` i `DUPLIKAT_POMINIETO`.*

**Plik:** [workflowy/wf-02.json](workflowy/wf-02.json)

---

### 3. Trójstronne uzgadnianie faktur E-Rechnung, zamówień ERP i przelewów SEPA — MOCNO ZAAWANSOWANY (59 węzłów, AI)

**✅ 60 faktur (`178 716 EUR`) + 58 zamówień ERP + 62 przelewy SEPA → `42` dopasowane (`70%`), `14` do wyjaśnienia, `4` zablokowane (2 nieaktywny VAT w VIES, 2 brak zamówienia PO); wykryto `3` duplikaty SEPA, `4` niejasne tytuły przeanalizowane przez AI, `2` eskalacje 24h GF.**

**Co daje:** Asystentka zarządu i CFO nie muszą ręcznie sklejać wyciągów SEPA, faktur E-Rechnung i zamówień ERP — otrzymują gotową, zbilansowaną 60=60 kolejkę decyzji z konkretnym poleceniem działania dla każdej pozycji (blokady VAT/PO, niedopłaty, duplikaty, odchylenia cenowe, eskalacje `>5 000 EUR`).

**Przed → po:** ok. 6–8 h tygodniowo ręcznego uzgadniania płatności i niejasnych tytułów (~350 h/rok, ok. 14 000 EUR kosztu pracy) → **22 sekundy** automatycznie, człowiek decyduje wyłącznie o wyjątkach.

![Raport CFO — trójstronne uzgadnianie faktur E-Rechnung i SEPA](zrzuty/wf-03-prezes.png)
*Co z tego wynika: luka kasowa 11 767,70 EUR i 18 pozycji wymagających akcji (w tym 2 eskalacje 24h dla kwot >5 000 EUR) są rozpisane co do eurocenta wraz ze źródłem decyzji (reguły vs AI) i jasnym poleceniem dla księgowości.*

**Co robi:**
1. Posiada 3 wyzwalacze (Start ręczny, Harmonogram codzienny 06:30, Formularz akceptacji CFO `>5 000 EUR`).
2. Pobiera na żywo kursy ECB, bazę kontrahentów i historię audytu (`DECKER_Uzgadnianie_Audyt`).
3. Łączy 3 źródła danych (60 faktur E-Rechnung, 58 zamówień ERP, 62 przelewy SEPA), wykrywa 3 podwójne przelewy SEPA i loguje je w `DECKER_Log_Bledow`.
4. Wydziela 4 niejasne tytuły przelewów do **1 wywołania paczkowego Anthropic Claude (`claude-sonnet-5-5`)** z wymuszonym schematem JSON (`outputParserStructured`), a następnie weryfikuje wyniki regułami (`pewnosc >= 0,80`; niższe idą do człowieka).
5. Rozdziela 60 faktur na `DOPASOWANA`, `DO_WYJASNIENIA` i `ZABLOKOWANA`, a pozycje `>5 000 EUR` oznacza flagą `ESKALACJA_24H_GF`.
6. Zapisuje ślad audytowy partiami (`SplitInBatches` po 20 szt.) z idempotencją, sprawdza sumę kontrolną `60 = 42 + 14 + 4` i generuje raport HTML CFO.

**Twarde warunki:**
- ✅ Suma kontrolna: dokładnie `60` faktur wejściowych = `42` dopasowane + `14` do wyjaśnienia + `4` zablokowane (`suma_kontrolna_ok: true`).
- ✅ Wykryto dokładnie `3` podwójne przelewy SEPA i zapisano je w `DECKER_Log_Bledow`.
- ✅ Paczka `4` niejasnych tytułów sklasyfikowana w 1 wywołaniu AI (`claude-sonnet-5-5`) z walidacją JSON i progiem `0,80`.
- ✅ Pozycje `>5 000 EUR` (`2` szt.: `ER-2026-4050`, `ER-2026-4060`) oznaczone jako `WYMAGA_AKCEPTACJI_24H`.
- ✅ Zapisano ślad audytowy w `DECKER_Uzgadnianie_Audyt` i wygenerowano raport HTML CFO.

**Solvon kontra n8n:** — nie porównano (n8n 2.45.4 wymagał zalogowania).

**Złoty przykład:**

| Wejście (przelew z niejasnym tytułem) | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| `SEPA-9043`, `3 641 EUR`, tytuł: *„Zahlung Decker Wasseraufbereitung ref 4043 VE”* | AI (`claude-sonnet-5-5`) dopasowało `ER-2026-4043` z pewnością `>= 0,88` → zatwierdzone regułami jako `DOPASOWANA` | — (nie porównano) |

**Jak wygląda:**

![Płótno WF 3 po wykonaniu](zrzuty/wf-03-plotno.png)
![Wyjście końcowe WF 3](zrzuty/wf-03-wynik.png)

**Od środka:**

![Silnik trójstronnego uzgadniania](zrzuty/wf-03-wezel-01.png)
*Silnik trójstronnego uzgadniania (FV ↔ PO ↔ SEPA) — łączenie 3 zbiorów, kontrola odchyleń >3% i przeterminowań.*

![Łańcuch AI Dopasowanie przelewów](zrzuty/wf-03-wezel-02.png)
*Łańcuch AI: Dopasowanie niejasnych przelewów — jedno paczkowe wywołanie Anthropic Claude ze schematem JSON.*

![Weryfikuj sumę kontrolną 60 faktur](zrzuty/wf-03-wezel-03.png)
*Weryfikuj sumę kontrolną 60 faktur — twardy bilans `60 = 42 + 14 + 4` i wyliczenie luki kasowej.*

**Plik:** [workflowy/wf-03.json](workflowy/wf-03.json)

---

### 4. Nadzór stacji regeneracji VE-Patronen, żywic Lewatit i zgodności WHG/AwSV — MOCNO ZAAWANSOWANY (60 węzłów + SUB-1)

**✅ 80 partii regeneracyjnych VE-Patronen → `64` OK, `9` płukanie, `5` odrzut (`4 258,36 EUR` strat), `2` duplikaty odrzucone; FPY `82,1%`, `2` alarmy zbiorników WHG/AwSV, łączna wycena `SUB-1`: `40 316,97 EUR`.**

**Co daje:** Kierownik stacji regeneracji widzi po każdej zmianie jakość przewodności żywic (`µS/cm`), natychmiastowe alarmy zbiorników HCl/NaOH (WHG/AwSV), przeterminowane butle kaucjonowane u klientów oraz dokładny koszt odrzutów wyliczony przez wspólny kalkulator `SUB-1`.

**Przed → po:** ok. 4–5 h tygodniowo ręcznego wpisywania pomiarów z kart laboratoryjnych i kontroli zbiorników (~220 h/rok) → **1,9 sekundy** automatycznie, z natychmiastową eskalacją SLA 4h przy alarmie AwSV.

![Raport kierownika stacji regeneracji VE-Patronen](zrzuty/wf-04-prezes.png)
*Co z tego wynika: aktywne 2 alarmy WHG/AwSV (`AWSV-T03` niski poziom HCl 14%, `AWSV-T09` czujnik wanny wychwytowej) oraz FPY 82,1% (<85%) wymagają przeglądu kolumn i reakcji mistrza zmiany w 4h.*

**Co robi:**
1. Odczytuje historię audytu oraz 3 źródła stacji: 80 partii VE-Patronen, 12 zbiorników chemikaliów WHG/AwSV i 15 kaucjonowanych butli u klientów.
2. Odrzuca 2 duplikaty numerów partii na wejściu i loguje je w `DECKER_Log_Bledow`.
3. Ocenia przewodność każdej z 78 unikalnych partii (`≤0,1 µS/cm` Reinstwasser, `≤1,0 µS/cm` VE-Standard, `>1,5 µS/cm` ODRZUT) i sprawdza bilans HCl/NaOH.
4. Wykrywa 2 alarmy WHG/AwSV na zbiornikach oraz 4 przeterminowane butle kaucjonowane (>60 dni u klienta).
5. Wywołuje pod-workflow `SUB-1` (`executeWorkflow`) do wyliczenia kosztów regeneracji i strat odrzutów.
6. Zapisuje 78 rekordów partiami (`SplitInBatches` po 20 szt.) do `DECKER_Regeneracja_Audyt` z idempotencją, weryfikuje bilans `80=78+2` i generuje raport HTML kierownika.

**Twarde warunki:**
- ✅ Suma kontrolna: dokładnie `80` partii wejściowych = `78` unikalnych + `2` duplikaty odrzucone (`suma_kontrolna_ok: true`, `bilans_ok: ZGODNY`).
- ✅ Klasyfikacja QC: `64` OK, `9` UWAGA (płukanie), `5` ODRZUT (ponowna regeneracja).
- ✅ Wykryto dokładnie `2` alarmy WHG/AwSV (`AWSV-T03`, `AWSV-T09`) i `4` przeterminowane butle (>60 dni).
- ✅ Pod-workflow `SUB-1` wyliczył łączny koszt `40 316,97 EUR` (w tym `4 258,36 EUR` strat odrzutów).
- ✅ Zapisano `78` wierszy w `DECKER_Regeneracja_Audyt` (2. bieg: 0 duplikatów) i wygenerowano raport HTML.

**Solvon kontra n8n:** — nie porównano (n8n 2.45.4 wymagał zalogowania).

**Złoty przykład:**

| Wejście (partia VE-Patrone) | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| `REG-2026-1075`, `VE-150L-GfK`, `Lewatit NM 60`, `Reinstwasser`, przewodność `2,75 µS/cm` | `ODRZUT` (ponowna regeneracja), eskalacja `SLA_4H_MISTRZ`, wycena z `SUB-1`: `1 357,45 EUR` | — (nie porównano) |

**Jak wygląda:**

![Płótno WF 4 po wykonaniu](zrzuty/wf-04-plotno.png)
![Wyjście końcowe WF 4](zrzuty/wf-04-wynik.png)

**Od środka:**

![Oceń jakość przewodności](zrzuty/wf-04-wezel-01.png)
*Oceń jakość przewodności żywicy (µS/cm) — klasyfikacja 78 partii na OK, UWAGA i ODRZUT według normy wody.*

![Wywołaj SUB-1 Kalkulator regeneracji](zrzuty/wf-04-wezel-02.png)
*Wywołaj SUB-1: Kalkulator kosztu regeneracji — wywołanie pod-workflowa `executeWorkflow` zwracające 78 wycen netto.*

![Weryfikuj sumę kontrolną 80 partii](zrzuty/wf-04-wezel-03.png)
*Weryfikuj sumę kontrolną 80 partii wejściowych — potwierdzenie bilansu `80 = 64 + 9 + 5 + 2 duplikaty` i alarmów WHG.*

**Pliki:** [workflowy/wf-04.json](workflowy/wf-04.json) · pod-workflow [workflowy/sub-1.json](workflowy/sub-1.json)

---

### 5. AI Triage zgłoszeń serwisowych WHG/AwSV, zapytań RFQ i przeglądów TÜV — MOCNO ZAAWANSOWANY (63 węzły + AI + SUB-1)

**✅ 45 zgłoszeń → `5` krytycznych WHG (SLA 4h), `8` ofert RFQ (`145 277,60 EUR` z `SUB-1`), `10` niejednoznacznych przeanalizowanych przez AI (`3` do dyspozytora), `13` w kolejce akceptacji GF.**

**Co daje:** Mały zespół serwisu i inżynierów sprzedaży nie traci czasu na ręczne czytanie maili — krytyczne wycieki chemikaliów (WHG/AwSV) natychmiast dostają technika z uprawnieniami i SLA 4h, a zapytania ofertowe otrzymują wstępną wycenę z `SUB-1`.

**Przed → po:** ok. 5–6 h tygodniowo ręcznej segregacji zgłoszeń i wstępnych wycen (~260 h/rok) → **29 sekund** automatycznie, z zachowaniem pełnej kontroli człowieka przy niskiej pewności AI (`<0,80`) i ofertach `>10 000 EUR`.

![Raport AI Triage serwisu WHG i ofert RFQ](zrzuty/wf-05-prezes.png)
*Co z tego wynika: krytyczny wyciek NaOH (`SRV-2026-542`, pewność AI 0,99) trafił natychmiast do Mistrza WHG z SLA 4h, 8 ofert RFQ o wartości 145 277,60 EUR czeka na akceptację zarządu, a 2 przeglądy TÜV wypadają w ciągu 14 dni.*

**Co robi:**
1. Łączy 3 źródła: 45 zgłoszeń klientów, harmonogram 5 techników (z uprawnieniami WHG/elektryk/RO) oraz terminarz przeglądów TÜV/AwSV.
2. Klasyfikuje 35 jednoznacznych zgłoszeń regułami, a 10 niejednoznacznych wysyła jedną paczką do **Anthropic Claude (`claude-sonnet-5-5`)** z wymuszonym schematem JSON.
3. Waliduje pewność AI regułami (`<0,80` → `AI_KOLEJKA_DYSPOZYTORA`, 3 szt.) i rozdziela 45 zgłoszeń na 5 kategorii w węźle `Switch`.
4. Wywołuje pod-workflow `SUB-1` do wyliczenia wstępnej wyceny w EUR dla wszystkich 45 pozycji.
5. Przypisuje technika z właściwymi uprawnieniami i kieruje awarie `KRYTYCZNY_WHG` oraz oferty `>10 000 EUR` (13 pozycji) do kolejki akceptacji Geschäftsführera.
6. Zapisuje audyt partiami (`SplitInBatches` po 15 szt.) do `DECKER_Serwis_WHG_Audyt`, weryfikuje sumę kontrolną `45=45` i generuje raport HTML z alertami TÜV.

**Twarde warunki:**
- ✅ Suma kontrolna: dokładnie `45` zgłoszeń sklasyfikowanych bez strat (`suma_kontrolna_ok: true`, `status_kompletnosci: OK`).
- ✅ Paczka `10` niejednoznacznych zgłoszeń sklasyfikowana przez Anthropic AI (`claude-sonnet-5-5`) w 1 wywołaniu z poprawnym JSON (`3` skierowane do dyspozytora).
- ✅ Pod-workflow `SUB-1` wyliczył wstępne wyceny (`145 277,60 EUR` RFQ / `196 567,02 EUR` łącznie).
- ✅ Wszystkie `5` awarii WHG i `8` ofert `>10 000 EUR` (`13` pozycji) skierowane do kolejki akceptacji GF.
- ✅ Zapisano audyt w `DECKER_Serwis_WHG_Audyt` i wygenerowano raport HTML.

**Solvon kontra n8n:** — nie porównano (n8n 2.45.4 wymagał zalogowania).

**Złoty przykład:**

| Wejście (niejednoznaczne zgłoszenie klienta) | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| `SRV-2026-542` (VIGO Photonics S.A.): *„Wyciek pod pompą dozującą ług NaOH — pilne, zabezpieczyliśmy wannę!”* | AI (`claude-sonnet-5-5`): `AWARIA_WHG`, `KRYTYCZNY_WHG`, pewność `0,99` → technik `T. Weber (Mistrz WHG)`, wycena `SUB-1`: `2 162,16 EUR`, eskalacja GF SLA 4h | — (nie porównano) |

**Jak wygląda:**

![Płótno WF 5 po wykonaniu](zrzuty/wf-05-plotno.png)
![Wyjście końcowe WF 5](zrzuty/wf-05-wynik.png)

**Od środka:**

![Łańcuch AI Triage 10 zgłoszeń](zrzuty/wf-05-wezel-01.png)
*Łańcuch AI: Triage 10 zgłoszeń WHG / Serwis / RFQ — jedno paczkowe wywołanie Anthropic Claude z wymuszonym schematem JSON.*

![Wywołaj SUB-1 Wstępna wycena RFQ](zrzuty/wf-05-wezel-02.png)
*Wywołaj SUB-1: Wstępna wycena RFQ i interwencji — pod-workflow `executeWorkflow` wyceniający 45 zgłoszeń w jednym przebiegu.*

![Weryfikuj sumę kontrolną 45 zgłoszeń](zrzuty/wf-05-wezel-03.png)
*Weryfikuj sumę kontrolną 45 zgłoszeń — weryfikacja `45=45`, `10 AI`, wartości ofert RFQ i nadchodzących przeglądów TÜV.*

**Pliki:** [workflowy/wf-05.json](workflowy/wf-05.json) · pod-workflow [workflowy/sub-1.json](workflowy/sub-1.json)

---

## Galeria nocy

![Tabela DECKER_Kontrahenci](zrzuty/galeria-01.png)
*Galeria 1 — tabela `DECKER_Kontrahenci` w Solvonie: spójna baza 8 kontrahentów (6 prawdziwych firm zweryfikowanych w EU VIES + 2 przypadki testowe błędnych numerów VAT).*

![Tabela DECKER_Uzgadnianie_Audyt](zrzuty/galeria-02.png)
*Galeria 2 — tabela `DECKER_Uzgadnianie_Audyt` zasilona partiami (`SplitInBatches`) przez WF 3: pełny ślad audytowy kto/co/kiedy/dlaczego dla faktur E-Rechnung.*

![Tabela DECKER_Regeneracja_Audyt](zrzuty/galeria-03.png)
*Galeria 3 — tabela `DECKER_Regeneracja_Audyt` z 78 unikalnymi partiami regeneracji VE-Patronen: widoczne odrzuty (>2,4 µS/cm), wyceny z `SUB-1` i flaga `ALARM_WHG`.*

![Pod-workflow SUB-1 w Solvonie](zrzuty/galeria-04.png)
*Galeria 4 — współdzielony pod-workflow `SUB-1` (8 węzłów): wspólny kalkulator regeneracji VE-Patronen, narzutu WHG/AwSV i marży ofertowej wywoływany przez WF 4 i WF 5.*

![Ekran logowania n8n 2.45.4](zrzuty/galeria-05.png)
*Galeria 5 — lokalna instancja wzorcowego n8n 2.45.4 (`http://localhost:5678/signin`): wylogowana sesja w środowisku rutyny nocnej sprawiła, że porównanie 1:1 (krok 4b) oznaczono uczciwie jako „— nie porównano”.*

---

## Czego Solvonowi zabrakło

1. **Podłączenie 2 wyjść tego samego węzła `Switch` (reguła + Fallback) do jednego węzła `Set` (WF 5):** gdy wyjście 3 (`PRZEGLAD_TUV_WHG`) i wyjście 4 (`Fallback`) były połączone bezpośrednio do tego samego węzła `Set`, elementy z wyjścia `Fallback` (12 szt.) nie dotarły dalej. *Obejście:* osobny węzeł `Set` dla każdej gałęzi + `Merge (append)`.
2. **Mail „wyślij i czekaj na TAK/NIE” (znane z mankamentów):** brak natywnego węzła `Send Email` z linkami akceptacji w locie wymusił budowę osobnego `Form Trigger` i raportu HTML z kolejką decyzji.
3. **Limit 2 równoczesnych wykonań (`HTTP 429`):** przy odpalaniu ciężkich workflowów równolegle backend odrzuca 3. uruchomienie komunikatem `You can run at most 2 executions at the same time` zamiast kolejkować je w tle.
4. **Środowisko (nie błąd Solvona) — brak zalogowanej sesji w n8n 2.45.4:** lokalna instancja `http://localhost:5678` przekierowywała na `/signin`, więc porównanie węzeł po węźle z n8n nie mogło zostać wykonane w tej nocy.

---

## Wnioski

Dla małych, wyspecjalizowanych firm inżynieryjnych z Niemiec i Europy Środkowej (15–50 osób, jak Decker Verfahrenstechnik GmbH) największą wartością Solvona są **wbudowane Data Tables** (zastępujące rozproszone arkusze Excela w małym zespole), **pod-workflowy (`executeWorkflow`)** pozwalające trzymać cenniki i logikę WHG w jednym miejscu oraz **paczkowe wywołania AI ze schematem JSON** pilnujące kosztów i reguł bezpieczeństwa. Gotowe szablony dla **E-Rechnung (XRechnung/ZUGFeRD) + EU VIES** oraz **terminarza przeglądów WHG/TÜV/UDT** byłyby dla takich firm bardzo przekonującym argumentem za wdrożeniem.

## Poprawka WF 3: od decyzji do zamknięcia sprawy

**Sprawdzone w Solvonie: 18 spraw → 15 zamkniętych po testowym dowodzie, 2 oczekujące na potwierdzenie, 1 odrzucona.** To wynik scenariuszy testowych, nie odzyskane pieniądze prawdziwych kontrahentów.

WF 3 przekazuje przygotowane sprawy do wspólnej tabeli. Dodatkowy WF 3B odczytuje decyzje, zapisuje zatwierdzony szkic w symulowanej skrzynce i czynności w symulowanym ERP, sprawdza kolejne potwierdzenia oraz zamyka sprawę po spełnieniu warunku. Skrzynka i ERP są reprezentowane w trwałym dzienniku Data Tables. Nie ma tu integracji z prawdziwym bankiem, pocztą ani ERP.

- ✅ Pełny WF 3 wykonał się i zapisał 18 spraw; ponowny zapis zachował 18 rekordów.
- ✅ Formularz testowy przyjął zgodę dla ER-2026-4046; sprawa przeszła z DO_AKCEPTACJI do CZEKA_NA_POTWIERDZENIE.
- ✅ Osobne potwierdzenie TEST-ODPOWIEDZ-4046 zamknęło tę sprawę w kolejnym wykonaniu.
- ✅ Kolejne uruchomienie nie dodało wpisów: dziennik pozostał przy 20 wersjach dotyczących 18 spraw.
- ✅ Lokalne kontrole: brak zgody, próg 5000 EUR, obcy zatwierdzający, częściowa wpłata, pełna wpłata, zła waluta i ponowienie.
- ⚠️ Rola kierownik-test jest polem formularza testowego, a nie uwierzytelnieniem produkcyjnym.
- ⚠️ Harmonogram co 15 minut jest przygotowany, ale workflow pozostawiono nieopublikowany; sprawdzono ręczne wykonania. Eskalacja po 24 h została sprawdzona lokalnie.
- — **Solvon kontra n8n:** nie porównano tej poprawki. n8n zwrócił 401, a Sejf nie ma loginu dla localhost:5678.
- ⚠️ Częściowe wykonanie WF 3 do nowej gałęzi zgłosiło niewykonany odczyt historii; pełne wykonanie zakończyło się sukcesem. To ograniczenie testu częściowego, bez potwierdzenia różnicy względem n8n.

![Widok spraw po wykonaniu](zrzuty/wf-03b-prezes.png)

Widok z HTML wygenerowanego przez WF 3B: wykonane czynności i identyfikatory dowodów. Co z tego wynika: księgowość widzi już zakończone sprawy, a nie samą listę blokad.

![Płótno WF 3B po wykonaniu](zrzuty/wf-03b-plotno.png)

![Wyjście węzła raportu](zrzuty/wf-03b-wynik.png)

![Formularz testowej decyzji](zrzuty/wf-03b-wezel-01.png)

Formularz decyzji testowej kierownika — zapisuje zgodę lub odrzucenie.

![Reguły wykonania](zrzuty/wf-03b-wezel-02.png)

Wykonaj testowe dyspozycje i zamknij po dowodzie — kontroluje zgodę, kwotę i pasujący dowód.

![Zapis stanu](zrzuty/wf-03b-wezel-03.png)

Zapisz trwały stan i dziennik czynności — zachowuje historię przejść i wykonanych czynności.

**Plik:** [workflowy/wf-03b.json](workflowy/wf-03b.json). Wymaga czterech tabel DECKER_WF3_*_v2 z eksportu; identyfikatory tabel trzeba przypisać do własnego środowiska. Bez wypełnionych tabel workflow nie ma danych do obsłużenia.

[← Wszystkie noce OpenBota](../INDEX.md)

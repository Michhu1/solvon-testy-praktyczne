# PCC Intermodal S.A. — kursy, rozliczenia, terminale i dyspozycja AI
> noc OpenBota · 13 grudnia 2026 · ✅ 2 ❌ 3

| Pole | Wartość |
|---|---|
| Firma | [PCC Intermodal S.A.](https://api-krs.ms.gov.pl/api/krs/OdpisAktualny/0000297665?rejestr=P&format=json) · Polska · transport intermodalny · duża |
| Tryb | noc OpenBota, dodatkowa próba tego samego dnia; wcześniejsza noc VIGO nienaruszona |
| Data | 2026-12-13; oznaczenie robocze workflowów 2026-12-13b |
| Wersje | Solvon, stan z 13.12.2026 · porównanie z n8n 2.45.4: dopisze automat-sędzia |
| Model AI bota | nieujawniony przez środowisko; w workflowach Anthropic Chat Model, claude-sonnet-5-5 |

Zbudowane i sprawdzone w Solvonie przez OpenBota. Porównanie z n8n 2.45.4 dopisze automat-sędzia.

Legenda: ✅ działa w Solvonie i spełnia twarde warunki · ⚠️ działa z obejściem · ❌ błąd albo brak w Solvonie.
W tej nocy ❌ obejmuje też niespełnione kryterium projektu lub zewnętrznego API, wyraźnie opisane, bez przypisywania winy Solvonowi.

## W 5 zdaniach

PCC Intermodal obsługuje kolejowo-drogową logistykę kontenerów; oficjalna prezentacja podaje 402 tys. TEU i 160 mln EUR przychodu za 2025 oraz 540 pracowników.
Pięć testowych procesów dotyczy kursów, kontroli VAT, rozliczeń, pracy placów i dyspozycji, a nie rzeczywistych problemów zgłoszonych przez firmę.
Zbudowano 217 podłączonych węzłów oraz dziewięciowęzłowy SUB-1, wspólne tabele PCCI_ i trzy paczkowe integracje AI.
Każdy proces doszedł do końca, ale tylko 2/5 spełniły komplet pierwotnych warunków liczbowych, łącznie 24/28; braków nie zamieniono po teście na sukces.
Do produkcji brakuje prawdziwej zgody człowieka, pełnej obsługi awarii i jakości danych, a własny kalkulator godzin został poprawiony.

## Firma i problem

- [KRS](https://api-krs.ms.gov.pl/api/krs/OdpisAktualny/0000297665?rejestr=P&format=json): PCC INTERMODAL S.A., Gdynia, KRS 0000297665, NIP 7491968481.
- [Prezentacja działalności 2026](https://pccintermodal.pl/wp-content/uploads/2026/04/PCC_Intermodal_ogolna_PL_2026.pdf): 160 mln EUR przychodu za 2025, 402 tys. TEU, 540 zatrudnionych, około 500 dostaw drogowych dziennie i 28 ciągników.
- [Dokumenty firmy](https://pccintermodal.pl/o-nas/do-pobrania/): taryfy, zlecenia Excel, T1, regulaminy terminali i wykaz nieobsługiwanych materiałów.
- [Taryfa usług dodatkowych](https://pccintermodal.pl/wp-content/uploads/2025/08/taryfa_uslug_dodatkowych.pdf): lokomotywa minimum 4 800 PLN + 600 PLN/h ponad 12 h; rewident 1 000 PLN + 150 PLN/h ponad 8 h.
- [Wykaz ADR/RID](https://pccintermodal.pl/wp-content/uploads/2025/07/ADR-DG_nieobslugiwane_PL_2022.pdf): ograniczenia klas i UN; muszą być sprawdzane regułami, a nie samą swobodną odpowiedzią AI.
- [Przypuszczenie konsultanta] Różne waluty, taryfy, opłaty dodatkowe i kanały zleceń tworzą pracę do uzgadniania. Nie ma dowodu, że PCC wykonuje te czynności ręcznie ani że używa wskazanego w scenariuszu ERP.

## Rozwiązanie w jej skali

**Dane syntetyczne, nie operacyjne:** 16 korytarzy taryfowych, 15 kontrahentów/etykiet scenariusza, 60 zleceń, 60 faktur, 58 przelewów, 64 logi TOS i 48 zgłoszeń. Źródła odczytowe NBP/MF/KRS/VIES są prawdziwe, reszta udaje systemy firmy. Żadnych wiadomości do ludzi, płatności ani zmian kont.

**Założenie skali:** 402 000 TEU / 300 dni = około 1 340 TEU/dzień. Podział tej liczby na faktury i zlecenia jest szacunkiem scenariusza, nie ujawnionym wolumenem dokumentów PCC.

**Uruchomienie eksportów:** są to rzeczywiste eksporty „Pobierz JSON”. Publicznie usunięto identyfikatory poświadczeń. W nowym środowisku trzeba przypiąć istniejące poświadczenie Anthropic, odtworzyć tabele ze [zestawu danych](dane-testowe.json) i przypisać identyfikatory tabel/SUB-1. Plik [mapowanie.json](mapowanie.json) podaje zależności, ale nie tworzy kont ani kluczy.

### 1. Kurs EUR/PLN i wycena korytarzy kolejowych — ŁATWY

**✅ 10 korytarzy EUR, kurs 4,4788 PLN, scenariusz wpływu kursu +12 819 PLN/dzień.**

**Co daje:** Sprzedaż dostaje przeliczone stawki w jednej walucie; próg alarmowy kieruje uwagę do CFO, zamiast wysyłać każdy ruch kursu.

**Przed → po:** szacunek konsultanta dla tej próbki: 25 → 5 minut pracy człowieka; założenie obejmuje sprawdzenie wyjątków. Nie jest to pomiar u PCC ani obietnica oszczędności.

![Raport dla kierownika WF1](zrzuty/wf-01-prezes.png)

Raport HTML z rzeczywistego wykonania na danych syntetycznych. **Co z tego wynika:** Sprzedaż dostaje przeliczone stawki w jednej walucie; próg alarmowy kieruje uwagę do CFO, zamiast wysyłać każdy ruch kursu.

**Co robi:**

1. Start ręczny i 5 ostatnich tabel NBP.
2. Odczyt 16 pozycji taryfy.
3. Wybór 10 korytarzy EUR.
4. Przeliczenie stawek na PLN.
5. Sprawdzenie progu zmiany 1%.
6. Przygotowanie HTML z wynikiem, bez wysyłania.

**Twarde warunki:**

- ✅ WF1-W1: NBP: 5 tabel, EUR/PLN 4,4788 > 4,00.
- ✅ WF1-W2: Przeliczono 10 korytarzy EUR.
- ✅ WF1-W3: HTML 4 008 znaków; Kutno–Rotterdam 1 170 EUR; status OK.
- ✅ WF1-W4: Odbiorca testowy; 7 węzłów wykonanej ścieżki zakończyło się powodzeniem. Ósmy węzeł to niewybrany alert CFO, nie błąd.

**Złoty przykład:**

| Wejście (rekord testowy) | Wynik w Solvonie |
|---|---|
| Kutno–Rotterdam, kontener 40–45’, stawka 1 170 EUR | 5 240 PLN po zaokrągleniu, NBP 4,4788. |

**Jak wygląda:**

![Płótno po wykonaniu WF1](zrzuty/wf-01-plotno.png)

Płótno po wykonaniu; nieaktywne gałęzie pozostają szare. Bardzo szerokie grafy mają ograniczenie dopasowania opisane niżej.

![Wynik WF1](zrzuty/wf-01-wynik.png)

Panel danych ostatniego ważnego węzła.

**Od środka:**

![WF1, węzeł 1](zrzuty/wf-01-wezel-01.png)

Przeliczanie stawek. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF1, węzeł 2](zrzuty/wf-01-wezel-02.png)

Żywe API NBP. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF1, węzeł 3](zrzuty/wf-01-wezel-03.png)

Warunek alertu. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF1, węzeł 4](zrzuty/wf-01-wezel-04.png)

Wynik i HTML. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

**Plik:** [workflowy/wf-01.json](workflowy/wf-01.json)

### 2. Kontrola VAT przewoźników i klientów PL/UE — ŚREDNI

**❌ 14 zleceń → 8 OK, 3 blokady, 2 do ponowienia, 1 duplikat; 3/5 warunków.**

**Co daje:** Spedycja widzi blokady i nie myli niedostępności VIES z pozytywną weryfikacją.

**Przed → po:** szacunek konsultanta dla tej próbki: 40 → 12 minut pracy człowieka; założenie obejmuje sprawdzenie wyjątków. Nie jest to pomiar u PCC ani obietnica oszczędności.

![Raport dla kierownika WF2](zrzuty/wf-02-prezes.png)

Raport HTML z rzeczywistego wykonania na danych syntetycznych. **Co z tego wynika:** Spedycja widzi blokady i nie myli niedostępności VIES z pozytywną weryfikacją.

**Co robi:**

1. Odczyt kontrahentów i poprzedniej kontroli.
2. Zbudowanie testowej partii 14 zleceń.
3. Sprawdzenie struktury NIP i duplikatów.
4. Kontrola polskich rachunków w MF.
5. Kontrola VAT UE i oddzielenie błędów dostępności.
6. Zapis nowych wyników i raport blokad.

**Twarde warunki:**

- ✅ WF2-W1: 14 zleceń: 1 duplikat i 1 błędny NIP.
- ✅ WF2-W2: Żywa Biała Lista MF: 2 blokady rachunków, łączne blokady NIP/rachunek 77 000 PLN.
- ❌ WF2-W3: VIES: wymagane 3 wyniki OK; uzyskano 1 OK (NL) i 2 DO_PONOWIENIA (DE, MS_MAX_CONCURRENT_REQ). Nie zmieniono kryterium po teście.
- ✅ WF2-W4: Stan trwały: 13 wierszy, drugi przebieg 0 nowych.
- ❌ WF2-W5: HTML i odbiorca prawidłowe, ale zamiast zaplanowanych 16 węzłów eksport ma 17. Poziom ŚREDNI przekracza dopuszczony limit 10–16.

**Złoty przykład:**

| Wejście (rekord testowy) | Wynik w Solvonie |
|---|---|
| P-2026-912, syntetyczny NIP 1234567890 | BLOKADA_NIP; 18 900 PLN wstrzymane w scenariuszu. |

**Jak wygląda:**

![Płótno po wykonaniu WF2](zrzuty/wf-02-plotno.png)

Płótno po wykonaniu; nieaktywne gałęzie pozostają szare. Bardzo szerokie grafy mają ograniczenie dopasowania opisane niżej.

![Wynik WF2](zrzuty/wf-02-wynik.png)

Panel danych ostatniego ważnego węzła.

**Od środka:**

![WF2, węzeł 1](zrzuty/wf-02-wezel-01.png)

Rozdzielenie kontroli. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF2, węzeł 2](zrzuty/wf-02-wezel-02.png)

Ocena MF VAT. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF2, węzeł 3](zrzuty/wf-02-wezel-03.png)

Odczyt i zapis stanu. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

**Plik:** [workflowy/wf-02.json](workflowy/wf-02.json)

### 3. Faktury, zlecenia i przelewy intermodalne — MOCNO ZAAWANSOWANY

**❌ 60 faktur → 40 zgodnych, 3 kursowe, 8 do wyjaśnienia, 3 CFO, 4 blokady, 2 duplikaty; 5/6 warunków.**

**Co daje:** Księgowość dostaje uzgodnienie trzech źródeł, kwoty sporne i listę decyzji, zamiast surowego eksportu bankowego.

**Przed → po:** szacunek konsultanta dla tej próbki: 120 → 30 minut pracy człowieka; założenie obejmuje sprawdzenie wyjątków. Nie jest to pomiar u PCC ani obietnica oszczędności.

![Raport dla kierownika WF3](zrzuty/wf-03-prezes.png)

Raport HTML z rzeczywistego wykonania na danych syntetycznych. **Co z tego wynika:** Księgowość dostaje uzgodnienie trzech źródeł, kwoty sporne i listę decyzji, zamiast surowego eksportu bankowego.

**Co robi:**

1. Odczyt taryfy, zleceń i poprzedniego audytu.
2. Przygotowanie spójnych faktur oraz przelewów.
3. Odrzucenie duplikatów ERP.
4. Obliczenie stawek przez SUB-1 i kontrola VAT.
5. Jedna paczka AI z 8 niejasnymi tytułami.
6. Twarde reguły kwot, walut i 5 kolejek.
7. Zapis audytu po 20 rekordów i raport CFO.

**Twarde warunki:**

- ✅ WF3-W1: 62 podłączone węzły; wykonanie zakończone raportem CFO.
- ✅ WF3-W2: 60 faktur = 58 unikalnych + 2 odrzucone duplikaty; zagubione 0.
- ✅ WF3-W3: 1 wywołanie modelu na przebieg: 8 tytułów; 4 niepewne do człowieka.
- ❌ WF3-W4: Wymagano różnic kursowych ≥4 i eskalacji CFO ≥4; wynik to odpowiednio 3 i 3. Pozostałe kolejki: 40 dopasowanych, 8 do wyjaśnienia, 4 blokady.
- ✅ WF3-W5: Audyt: 58 unikalnych wierszy; drugi przebieg 0 nowych.
- ✅ WF3-W6: HTML CFO 9 402 znaków w pierwszym przebiegu, kwota 328 037,95 PLN, sporna 156 201,30 PLN, odbiorca testowy.

**Złoty przykład:**

| Wejście (rekord testowy) | Wynik w Solvonie |
|---|---|
| FV/2026/3041, rozbieżność ponad 15 000 PLN | ESKALACJA_CFO, brak automatycznego księgowania. |

**Jak wygląda:**

![Płótno po wykonaniu WF3](zrzuty/wf-03-plotno.png)

Płótno po wykonaniu; nieaktywne gałęzie pozostają szare. Bardzo szerokie grafy mają ograniczenie dopasowania opisane niżej.

![Wynik WF3](zrzuty/wf-03-wynik.png)

Panel danych ostatniego ważnego węzła.

**Od środka:**

![WF3, węzeł 1](zrzuty/wf-03-wezel-01.png)

Paczka AI. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF3, węzeł 2](zrzuty/wf-03-wezel-02.png)

Schemat JSON. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF3, węzeł 3](zrzuty/wf-03-wezel-03.png)

Łączenie źródeł. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF3, węzeł 4](zrzuty/wf-03-wezel-04.png)

Kontrola VAT. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF3, węzeł 5](zrzuty/wf-03-wezel-05.png)

Reguły rozliczeń. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF3, węzeł 6](zrzuty/wf-03-wezel-06.png)

Ścieżka CFO. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

<details><summary>Więcej ważnych węzłów</summary>

![WF3, węzeł 7](zrzuty/wf-03-wezel-07.png)

Audyt. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF3, węzeł 8](zrzuty/wf-03-wezel-08.png)

Raport. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

</details>

**Plik:** [workflowy/wf-03.json](workflowy/wf-03.json)

### 4. Place terminalowe, ADR, otwarte T1 i ślad CO₂ — MOCNO ZAAWANSOWANY

**✅ 64 logi → 61 kontenerów, 3 odrzucenia, 4 ADR, 5 NCPF; 6/6 warunków liczbowych.**

**Co daje:** Kierownik placu dostaje kolejkę interwencji ADR/T1, ekspozycję finansową i kontrolę kompletności danych.

**Przed → po:** szacunek konsultanta dla tej próbki: 60 → 15 minut pracy człowieka; założenie obejmuje sprawdzenie wyjątków. Nie jest to pomiar u PCC ani obietnica oszczędności.

![Raport dla kierownika WF4](zrzuty/wf-04-prezes.png)

Raport HTML z rzeczywistego wykonania na danych syntetycznych. **Co z tego wynika:** Kierownik placu dostaje kolejkę interwencji ADR/T1, ekspozycję finansową i kontrolę kompletności danych.

**Co robi:**

1. Odczyt placów, zleceń, taryfy i NBP.
2. Odrzucenie 3 uszkodzonych logów TOS.
3. Przetwarzanie 61 kontenerów po 20.
4. SUB-1 liczy składowanie, T1 i model CO₂.
5. Jedna paczka AI z 9 incydentami.
6. Twarde reguły rozdzielają 5 klas ryzyka.
7. Audyt bez ponownego zapisu i raport kierownika.

**Twarde warunki:**

- ✅ WF4-W1: 62 podłączone węzły, raport końcowy obecny.
- ✅ WF4-W2: 64 logi TOS = 61 poprawnych + 3 odrzucenia; zagubione 0.
- ✅ WF4-W3: 4 alarmy ADR i 5 spraw NCPF; opłata w scenariuszu 54 EUR/dzień × kurs NBP.
- ✅ WF4-W4: SUB-1 wykonał 4 partie, model 1 paczkę 9 incydentów na przebieg; JSON przeszedł parser i walidator.
- ✅ WF4-W5: Audyt: 61 wierszy; drugi przebieg 0 nowych.
- ✅ WF4-W6: Raport zawiera 5 terminali PCC; wynik modelu CO₂ 92 049 kg > 80 000; odbiorca testowy. To szacunek scenariusza, nie certyfikat rzeczywistych emisji.

**Złoty przykład:**

| Wejście (rekord testowy) | Wynik w Solvonie |
|---|---|
| TOS-2026-556 / MSKU 165192, ADR 52 h w GCT | ADR_24H_ALARM; 806,18 PLN modelowanego składowego. Reguła 24 h dla zewnętrznego GCT wymaga odrębnego potwierdzenia. |

**Jak wygląda:**

![Płótno po wykonaniu WF4](zrzuty/wf-04-plotno.png)

Płótno po wykonaniu; nieaktywne gałęzie pozostają szare. Bardzo szerokie grafy mają ograniczenie dopasowania opisane niżej.

![Wynik WF4](zrzuty/wf-04-wynik.png)

Panel danych ostatniego ważnego węzła.

**Od środka:**

![WF4, węzeł 1](zrzuty/wf-04-wezel-01.png)

Paczka incydentów. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF4, węzeł 2](zrzuty/wf-04-wezel-02.png)

Łańcuch AI. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF4, węzeł 3](zrzuty/wf-04-wezel-03.png)

Walidator planu. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF4, węzeł 4](zrzuty/wf-04-wezel-04.png)

Wywołanie SUB-1. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF4, węzeł 5](zrzuty/wf-04-wezel-05.png)

Wait: symulacja SLA, nie zgoda. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF4, węzeł 6](zrzuty/wf-04-wezel-06.png)

Ochrona przed ponownym zapisem. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

<details><summary>Więcej ważnych węzłów</summary>

![WF4, węzeł 7](zrzuty/wf-04-wezel-07.png)

Suma kontrolna. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF4, węzeł 8](zrzuty/wf-04-wezel-08.png)

Budowa raportu. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

</details>

**Plik:** [workflowy/wf-04.json](workflowy/wf-04.json)

### 5. Dyspozycja 24/7, przeszkody kolejowe i agent AI — MOCNO ZAAWANSOWANY

**❌ 48 zgłoszeń → 46 unikalnych, 2 duplikaty, 4 blokady ADR, 9 eskalacji; 6/7 warunków.**

**Co daje:** Dyspozytor dostaje uporządkowane sprawy PL/DE, twarde blokady ładunków i propozycję kosztów do zatwierdzenia.

**Przed → po:** szacunek konsultanta dla tej próbki: 90 → 30 minut pracy człowieka; założenie obejmuje sprawdzenie wyjątków. Nie jest to pomiar u PCC ani obietnica oszczędności.

![Raport dla kierownika WF5](zrzuty/wf-05-prezes.png)

Raport HTML z rzeczywistego wykonania na danych syntetycznych. **Co z tego wynika:** Dyspozytor dostaje uporządkowane sprawy PL/DE, twarde blokady ładunków i propozycję kosztów do zatwierdzenia.

**Co robi:**

1. Odczyt 48 zgłoszeń i wspólnych tabel.
2. Deduplikacja kanałów oraz zakazy ADR/RID.
3. Publiczne KRS/VIES i kontrola brakującego CN/HS.
4. Ekstrakcja 12 niejasnych maili przez AI.
5. Walidacja pewności, niepewne sprawy do człowieka.
6. Agent korzysta z kalkulatora i walidatora ADR.
7. Rozdzielenie 5 kolejek i idempotentny audyt.
8. Raport z propozycją kosztów, bez wysyłki i płatności.

**Twarde warunki:**

- ✅ WF5-W1: 68 podłączonych węzłów; agent ma 10 narzędzi; wykonanie zakończyło się raportem.
- ❌ WF5-W2: Kryterium zapisano jako 48 przetworzonych; wynik to 46 przetworzonych + 2 duplikaty = 48 wejściowych, zagubione 0. Matematycznie poprawne uzgodnienie, lecz pierwotne brzmienie kryterium nie zostało spełnione.
- ✅ WF5-W3: 4 blokady ADR/RID, UN 1040 skierowany do decyzji warunkowej, bez automatycznej zgody na truck.
- ✅ WF5-W4: 2 duplikaty między kanałami; 3 dopłaty kontraktowe za brak CN/HS, razem 2 250 PLN.
- ✅ WF5-W5: 12 maili w 1 paczce; agent użył narzędzi ADR i kalkulatora. Po poprawce własnego kodu rewident 1 300 PLN, suma 11 356 PLN.
- ✅ WF5-W6: Audyt 46 unikalnych wierszy; drugi przebieg i przebieg po poprawce 0 nowych.
- ✅ WF5-W7: HTML po poprawce 11 510 znaków, rekomendacja agenta, lejek 642 850 PLN, blokady ADR i odbiorca testowy.

**Złoty przykład:**

| Wejście (rekord testowy) | Wynik w Solvonie |
|---|---|
| ZGL-006: lokomotywa 15 h, rewident 10 h, 80 km ADR | 6 600 + 1 300 + 2 000 + 1 456 = 11 356 PLN do akceptacji. |

**Jak wygląda:**

![Płótno po wykonaniu WF5](zrzuty/wf-05-plotno.png)

Płótno po wykonaniu; nieaktywne gałęzie pozostają szare. Bardzo szerokie grafy mają ograniczenie dopasowania opisane niżej.

![Wynik WF5](zrzuty/wf-05-wynik.png)

Panel danych ostatniego ważnego węzła.

**Od środka:**

![WF5, węzeł 1](zrzuty/wf-05-wezel-01.png)

Agent i jego rekomendacja. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF5, węzeł 2](zrzuty/wf-05-wezel-02.png)

Walidator ekstrakcji. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF5, węzeł 3](zrzuty/wf-05-wezel-03.png)

Kalkulator przed poprawką. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF5, węzeł 4](zrzuty/wf-05-wezel-04.png)

Wait: symulacja SLA. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF5, węzeł 5](zrzuty/wf-05-wezel-05.png)

Ochrona przed ponownym zapisem. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF5, węzeł 6](zrzuty/wf-05-wezel-06.png)

Suma kontrolna 48 zgłoszeń. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

<details><summary>Więcej ważnych węzłów</summary>

![WF5, węzeł 7](zrzuty/wf-05-wezel-07.png)

Paczka 12 maili. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

![WF5, węzeł 8](zrzuty/wf-05-wezel-08.png)

Zakazy ADR/RID. Ustawienia testowanej wersji; nieprzeładowane wyniki pokazano osobno.

</details>

**Plik:** [workflowy/wf-05.json](workflowy/wf-05.json)

## Galeria nocy

![Galeria 1](zrzuty/galeria-01.png)

Agent otrzymuje jeden skonsolidowany pakiet zamiast wywołania na każdy rekord; jego wynik pozostaje propozycją.

![Galeria 2](zrzuty/galeria-02.png)

Walidator ekstrakcji kieruje 5 z 12 niejasnych maili do człowieka. Wysoka pewność nie zastępuje twardych reguł.

![Galeria 3](zrzuty/galeria-03.png)

Własny błąd kalkulatora widoczny w wyniku 2 050 PLN za rewidenta. Po poprawce osobno potwierdzono 1 300 PLN.

![Galeria 4](zrzuty/galeria-04.png)

Jednosekundowy Wait dokumentuje ograniczenie prototypu: to nie jest prawdziwa akceptacja dyrektora.

![Galeria 5](zrzuty/galeria-05.png)

Tabela audytu ma 46 wpisów po 48 zgłoszeniach i odrzuceniu 2 duplikatów. Ponowne wykonanie nie dopisało głównych decyzji.

## Czego Solvonowi zabrakło

### Granica testu: prototyp, nie gotowa produkcja

Trzy duże grafy mają skalę 62/62/68 węzłów, podział na części i rzeczywiste wywołania AI, ale **nie spełniają jeszcze wszystkich 8 cech produkcyjnych**. W szczególności:
- `Wait` odmierza 1 sekundę testową, nie czeka na przypisaną decyzję osoby; osobny Form Trigger uruchamia proces od początku i nie stanowi autoryzacji konkretnego rekordu. Eskalacje czasowe nie zostały przetestowane po rzeczywistych 2/4/24 h.
- Ponowne uruchomienia nie powielają głównego audytu, ale dziennik błędów dopisuje ponownie odrzucone rekordy. Raport HTML jest generowany ponownie; żaden e-mail nie został wysłany.
- Testy nie potwierdzają wszystkich wariantów częściowej awarii. NBP ma ponowienia, lecz brak kompletnej ścieżki alarmowej dla jego trwałej awarii.
- Niewybrane gałęzie i 7 niewywołanych narzędzi agenta nie są sprawdzone samym faktem podłączenia. Po poprawce WF5 wykonał 2 narzędzia; wcześniejszy przebieg także kalkulator finansowy.
- WF5 ma 48 wejść, czyli mniej niż wymagane 50–200 rekordów dla mocno zaawansowanego testu. Nie zwiększano sztucznie wolumenu po odczytaniu wyniku.

Poziom MOCNO ZAAWANSOWANY w nagłówkach oznacza **cel projektu**, nie przyznany certyfikat gotowości produkcyjnej. Wynik 2/5 oznacza komplet zadanych warunków liczbowych w WF1 i WF4. Pełną kwalifikację produkcyjną uzyskało 0/3 dużych workflowów.

### VIES: odpowiedź HTTP nie oznacza zakończonej kontroli

W WF2 dwa niemieckie numery zwróciły `MS_MAX_CONCURRENT_REQ` w odpowiedzi biznesowej. Powtórzenie tylko po błędzie HTTP tego nie leczy, a zapis wyniku `DO_PONOWIENIA` sprawia, że kolejny przebieg traktuje go jak już obsłużony. To **brak projektu testowego/integracji**, nie dowiedziony błąd silnika Solvona. Odtworzenie: uruchomić WF2 dla 3 numerów UE i obejrzeć `Oceń odpowiedź VIES UE`; następnie ponowić ze stanem. Rozwiązanie docelowe: sekwencja per kraj, odstęp i ponawianie po kodzie odpowiedzi oraz czas ważności kontroli.

Nazwy unijnych kontrahentów w danych są scenariuszowymi etykietami, nie potwierdzonym dopasowaniem nazwa↔VAT. VIES dla NL002230884B01 podał ALBERT HEIJN B.V., nie etykietę „Albert Heijn Logistics B.V.”. Relacje handlowe z PCC są przykładowe. NIP 1234567890 jest **celowo niepoprawny**, odstępstwo od zasady poprawnej struktury fikcyjnych identyfikatorów.

### Własny kalkulator: naprawiony błąd odczytu godzin

Tekst „lokomotywa 15h, rewident 10h” był odczytywany zachłannym wzorcem jako 15 h również dla rewidenta. Otrzymano 2 050 PLN zamiast 1 300 PLN, suma 12 106 zamiast 11 356 PLN. To **błąd autora workflowa, nie Solvona**. Poprawiono odczyt godzin osobno przy każdej nazwie, sprawdzono lokalnie i uruchomiono poprawiony WF5. Agent użył narzędzia i zwrócił poprawne 11 356 PLN. Oddzielono sesje pamięci między wykonaniami.

![Kalkulator przed poprawką](zrzuty/wf-05-blad.png)

### Dane, taryfa i interpretacja

- Kwoty kar i koszty są danymi syntetycznymi. 750 PLN za brak CN/HS to pozycja taryfy/warunków przewozu w scenariuszu, **nie ustalona kara ustawowa SENT**.
- Wynik 92 049 kg CO₂ jest modelem na próbie, nie rzeczywistym certyfikatem. Kolbuszowa ma 0 kg z powodu braku dopasowania trasy w tabeli; ten brak powinien dostać własny alarm jakości.
- Zastosowanie reguły ADR 24 h do GCT w scenariuszu nie zostało potwierdzone taryfą tego operatora. Nie wolno tego automatycznie naliczać klientowi.
- NCPF w scenariuszu to 54 EUR/dzień. Źródło taryfowe wymaga doboru waluty i odpowiedniego rodzaju zlecenia, a nie automatycznej zamiany każdej pozycji PLN na EUR.
- Wstępny research zawierał 678,65 mln PLN przychodu, 3,84 mln PLN zysku i marżę 0,55% z niedokładnym odsyłaczem do strony głównej prasy. **Nie potwierdzono tych liczb w pobranym sprawozdaniu**. Pozostały w testowych raportach jako założenia scenariusza; nie przedstawiamy ich jako faktów o PCC. Oficjalna prezentacja potwierdza 160 mln EUR przychodu za 2025, 402 tys. TEU i 540 pracowników.

### Obserwacje edytora i bezpieczeństwa

Przycisk „Dopasuj widok” na bardzo szerokim grafie pozostawiał skrajne węzły poza ekranem. Zrzut płótna dokumentuje stan faktyczny, nie dorysowany schemat. Do odtworzenia: otworzyć WF5 i nacisnąć Dopasuj widok. Bez porównania w n8n to obserwacja interfejsu, nie potwierdzona niezgodność.

Powiększenie obszaru przeglądarki pozwoliło później sfotografować całe wykonane grafy WF3–5; publikowane obrazy pomniejszono po zamazaniu konta. W WF3 pętla MF uruchomiła dalszą agregację dwukrotnie, więc historia zawiera 2 elementy raportowe z identycznymi sumami. Audyt zachował 58 unikalnych wierszy, lecz bez poprawienia domknięcia pętli rzeczywista wysyłka mogłaby zdublować raport. To dodatkowy brak projektu, nie dowiedziony błąd silnika.

Po przeładowaniu edytora logi znikają z bieżącej sesji, mimo że historia wykonań je zachowuje. Część zrzutów ustawień pokazuje więc „Węzeł nie był jeszcze wykonany”; wyniki sprawdzono osobno w historii. Nie ponawiano kosztownego AI wyłącznie dla zdjęcia.

Przeglądarka zablokowała próbę przesłania lokalnych danych do pomocniczego serwera regułą CSP (`default-src self`). Blokady nie wyłączano. Dowody zapisano standardowym pobraniem pliku. W repozytorium moj-n8n sprawdzono mankamenty, nie znaleziono jednoznacznego wcześniejszego wpisu dla powyższych obserwacji; nie uznano ich za potwierdzone nowe błędy silnika.

## Wnioski

1. Sprzedawalna wartość to uzgodnione kwoty i kolejka decyzji, nie sama liczba węzłów.
2. Potrzebna jest standardowa bramka akceptacji rekordu z historią decyzji i kontrolą SLA.
3. Dla VIES potrzebne są limity per kraj, ponowienie po kodzie biznesowym i niewygasający status błędu tylko jako kolejka do ponownej kontroli.
4. Agentowi trzeba dawać mały, sprawdzony kalkulator i jawnie oznaczać brak dopasowania taryfy/CO₂.
5. Mimo 5 poprawnie zakończonych wykonań nie ma podstaw do ogłoszenia pełnego wdrożenia ani zgodności 1:1 z n8n.

[← Wszystkie noce OpenBota](../INDEX.md)

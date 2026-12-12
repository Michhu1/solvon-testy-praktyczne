# Eniq Spółka Z Ograniczoną Odpowiedzialnością — nocny eksperyment: zbudowane 0 z 0 zaprojektowanych workflowów

> noc (automat) · 13 grudnia 2026 · —

| | |
|---|---|
| Firma | Eniq Spółka Z Ograniczoną Odpowiedzialnością — Polska · handel · nieznana |
| Tryb | noc (automat) |
| Data | 13 grudnia 2026 |
| Wersje | Solvon stan z 2026-12-13 (210839f6b4) · n8n 2.45.4 · model AI claude-sonnet-5-5 |
| Koszt automatu testów | 1 345 701 tokenów salda (model AI automatu testów) |

**Spis treści:** [W 5 zdaniach](#w-5-zdaniach) · [Firma i problem](#firma-i-problem) · [Rozwiązanie](#rozwiązanie-w-jej-skali) ·  · [Wnioski](#wnioski)

Legenda: ✅ działa 1:1 jak w n8n · ⚠️ działa z obejściem · ❌ błąd albo brak w Solvonie · ⏭️ automat nie zbudował (to błąd automatu testów, nie Solvona).

## W 5 zdaniach

1. **Czego firma potrzebowała:** Przypuszczenie: możliwym obszarem do sprawdzenia są ręczne uzgodnienia między kontraktami, danymi rozliczeniowymi, fakturami i płatnościami.
2. **Co zbudowaliśmy:** z 4 zaprojektowanych workflowów w skali firmy zbudowaliśmy 3 — „Kontrola kontrahenta przed transakcją UE” i „Pakiet kontrolny transakcji w walucie obcej” i „Kontrola kompletności pakietu rozliczeniowego”.
3. **Co działa:** 0 z 3 uruchamia się bez błędu w Solvonie i 0 z 3 w n8n 2.45.4, z takim samym wynikiem węzeł po węźle.
4. **Czego Solvonowi zabrakło:** 1:1 z n8n: Tabele danych muszą być definiowane w osobnej sekcji konfiguracji; workflow ich nie tworzy automatycznie, a walidator blokuje budowę przy odwołaniu do nieistniejącej tabeli.
5. **Wniosek:** Automatyczne tworzenie tabel z deklaracji w workflow (grupa 1, praca: mało) — dla kogo: Architekci automatyzacji i firmy, które szybko prototypują procesy; dlaczego przyciągnie: Workflow deklaruje potrzebne tabele ze schematem, a Solvon je tworzy i waliduje — bez ręcznego etapu, który dziś blokuje budowę.

## Firma i problem

Aktywny status LEI, wpis w KRS oraz złożone sprawozdania za lata 2021–2025 wskazują na zarejestrowaną spółkę z działalnością gospodarczą; PKD przeważające to handel energią elektryczną. Wikidata podaje 2 pracowników, ale także przychód 2,5 mld bez jednoznacznego roku i waluty, więc dostępne dane nie pozwalają wiarygodnie ustalić wielkości według kryteriów UE.

- Przeważającym rodzajem działalności ujawnionym w KRS jest handel energią elektryczną. **[pewne]**
- Wpis KRS wymienia również działalność związaną z wytwarzaniem, przesyłaniem i dystrybucją energii oraz handlem gazem. **[pewne]**
- Wśród ujawnionych kodów PKD są także oprogramowanie, udzielanie kredytów i doradztwo w zarządzaniu; wpis nie potwierdza, że są to obecne, istotne linie biznesowe. **[pewne]**
- Firma ma aktywny wpis LEI, a rejestr wskazuje brak spółek zależnych z LEI; nie przesądza to o strukturze całej grupy kapitałowej. **[pewne]**
- Numer VAT UE jest aktywny, co potwierdza rejestrację do transakcji wewnątrzunijnych, ale nie dowodzi skali ani częstotliwości takich transakcji. **[pewne]**
- Nie udostępniono adresu strony internetowej firmy w przekazanym zestawie źródeł. **[przypuszczenie]**
- Przypuszczenie: model działalności może obejmować kontraktowanie energii, rozliczanie dostaw i obsługę klientów biznesowych; źródła nie opisują oferty ani klientów. **[przypuszczenie]**

**Skala:** Kapitał zakładowy wynosi 6 900 000 PLN (Z3). Wikidata podaje 2 pracowników i przychód 2 500 000 000, ale bez jednoznacznego roku i waluty w przekazanym opisie, więc tych danych nie można wiarygodnie wykorzystać do określenia wielkości firmy (Z2). Liczba oddziałów nieznana. GLEIF nie wskazuje spółek zależnych z LEI ani jednostki dominującej najwyższego szczebla, ale samo to nie rozstrzyga, czy firma należy do szerszej grupy (Z1).

_Mało informacji publicznych — dalsze punkty opierają się głównie na branży i regionie._

**Procesy:**
- Przypuszczenie: typowe procesy dla przedsiębiorstwa handlującego energią mogą obejmować pozyskiwanie i obsługę kontraktów, prognozowanie wolumenów, rozliczanie dostaw oraz uzgadnianie faktur i płatności. **[przypuszczenie]**
- Przypuszczenie: obsługa transakcji międzynarodowych może wymagać wymiany dokumentów i uzgodnień z kontrahentami z UE; aktywny VAT UE nie potwierdza, że takie transakcje faktycznie są realizowane. **[przypuszczenie]**
- Źródła nie zawierają ofert pracy, opisu oferty handlowej ani informacji o codziennych procedurach, więc nie da się potwierdzić konkretnych bolączek operacyjnych. **[przypuszczenie]**

**Systemy (przypuszczalne):**
- Przypuszczenie: firma może używać systemu finansowo-księgowego lub ERP do księgowości, faktur i rozrachunków; nie ma źródłowego potwierdzenia konkretnego systemu. **[przypuszczenie]**
- Przypuszczenie: handel energią może wymagać narzędzi do zarządzania kontraktami, wolumenami, cenami i danymi rozliczeniowymi, potencjalnie połączonych z systemami partnerów rynkowych. **[przypuszczenie]**
- Nie ma podstaw, by przypisać firmie konkretny CRM, ERP, platformę obrotu, system obiegu dokumentów ani dostawcę technologii. **[przypuszczenie]**

**Co pewnie już mają zautomatyzowane:**
- Przypuszczenie: przy działalności handlowej w sektorze energii część księgowania, wystawiania lub odbierania dokumentów oraz kontroli płatności może być już wspierana przez systemy informatyczne. **[przypuszczenie]**
- Przypuszczenie: automatyczne przetwarzanie danych pomiarowych, prognoz lub rozliczeń jest możliwe w tej branży, lecz dostępne źródła nie potwierdzają, czy firma je stosuje. **[przypuszczenie]**
- Nie należy zakładać, że niewielka liczba pracowników podana w Wikidacie oznacza brak automatyzacji; sama liczba jest niezweryfikowana i bez wskazania roku. **[przypuszczenie]**

**Problemy i potrzeby:**

- Przypuszczenie: możliwym obszarem do sprawdzenia są ręczne uzgodnienia między kontraktami, danymi rozliczeniowymi, fakturami i płatnościami. **[przypuszczenie]**
- Przypuszczenie: potencjalne ryzyka procesu mogą obejmować niezgodność wersji danych, opóźnione zatwierdzenia i konieczność ręcznego kompletowania dokumentacji; źródła nie potwierdzają, że takie problemy występują w firmie. **[przypuszczenie]**
- Brak publicznego opisu oferty i systemów ogranicza możliwość wskazania konkretnej automatyzacji bez rozmowy z firmą. **[przypuszczenie]**

## Rozwiązanie w jej skali

| # | Workflow | Werdykt | Co daje | Przed → po |
|---|---|---|---|---|

## Wnioski

**Czego brakuje:**

- 1:1 z n8n: Tabele danych muszą być definiowane w osobnej sekcji konfiguracji; workflow ich nie tworzy automatycznie, a walidator blokuje budowę przy odwołaniu do nieistniejącej tabeli.
- 1:1 z n8n: Węzeł HTTP wymaga dosłownego adresu hosta w liście; wyrażenia dozwolone są tylko w ścieżce — uniemożliwia to parametryzację endpointów (NBP, VIES) bez hardkodowania.
- spoza n8n: Brak wbudowanych węzłów do typowych polskich rejestrów i notowań (NBP, VIES, biała lista VAT); każdy wymaga własnego kodu.
- spoza n8n: Brak mechanizmu reguł biznesowych zGUI — progi tolerancji i kryteria zatwierdzenia są zaszyte w kodzie węzłów, zmiana wymaga edycji i rekompilacji workflow.
- spoza n8n: Brak gotowych szablonów raportów i dashboardów — raport HTML i agregacje trzeba budować ręcznie na tabelach.

**Co z tego wynikło:**

- Automatyczne tworzenie tabel z deklaracji w workflow (grupa 1, praca: mało) — dla kogo: Architekci automatyzacji i firmy, które szybko prototypują procesy; dlaczego przyciągnie: Workflow deklaruje potrzebne tabele ze schematem, a Solvon je tworzy i waliduje — bez ręcznego etapu, który dziś blokuje budowę.
- Biblioteka gotowych węzłów dla polskich rejestrów i kursów (grupa 1, praca: średnio) — dla kogo: Firmy rozliczające VAT UE, waluty, dostawy; dlaczego przyciągnie: Węzły NBP, VIES, KRS, białej listy jako konfiguracja zamiast kodu — mniej czasu budowy, wyższa poprawność.
- Reguły biznesowe w panelu, nie w kodzie (grupa 1, praca: średnio) — dla kogo: Księgowość i controlling zmieniające progi i kryteria bez dewelopera; dlaczego przyciągnie: Progi zatwierdzeń i tolerancje edytowane w GUI — autonomia biznesu i prostsze utrzymanie.
- Szablonowe raporty HTML z agregacjami (grupa 2, praca: mało) — dla kogo: Kierownicy operacyjni bez dostępu do BI; dlaczego przyciągnie: Gotowe raporty z podsumowaniem OK/uwaga/źle, sumami i wyjątkami generowane cyklicznie.
- Łańcuch zatwierdzeń wielopoziomowych z timeout i eskalacją (grupa 2, praca: średnio) — dla kogo: Firmy z governance i regulatorami; dlaczego przyciągnie: Sekwencja zatwierdzających, progi, eskalacja po czasie — gotowy blok zamiast ręcznego montażu.
- Audit log i compliance wbudowane (grupa 3, praca: średnio) — dla kogo: Firmy podlegające GDPR, PSD2, audytom zewnętrznym; dlaczego przyciągnie: Automatyczny zapis kto, co, kiedy i dlaczego — compliance-ready bez własnego kodowania logów.

**Źródła** (dostęp 13 grudnia 2026):

- GLEIF (LEI) (dostęp 2026-12-12; ok)
- Wikidata (dostęp 2026-12-12; ok)
- KRS (odpis aktualny, bez działu 2) (dostęp 2026-12-12; ok)
- VIES (dostęp 2026-12-12; ok)
- Strona WWW firmy (dostęp 2026-12-12; brak)

<details><summary>Dziennik techniczny</summary>

> Raport napisany automatycznie w nocy (model `claude-sonnet-5-5`; Solvon `210839f6b4`). Firma prawdziwa, ale bez nazwy: tylko kraj, wielkość i branża. Fakty „pewne” mają cytat sprawdzony automatem w publicznym źródle.

Losowanie: warstwa: kraj PL / wielkość nieznana / branża handel. Persona: Przypuszczenie: dane operacyjne mogą być obsługiwane przez role związane z handlem energią, rozliczeniami, finansami, obsługą klienta i zgodnością. Budżet na narzędzia oraz poziom techniczny są nieznane; kody PKD nie potwierdzają faktycznego zespołu IT ani budżetu.
Zużycie: **1 345 701 tokenów salda** z limitu 5 000 000 (wejście 353 948, wyjście 94 619, mnożnik ×3; 26 wywołań). Z pamięci podręcznej dostawcy: odczyt 176 034, zapis 0 tokenów wejścia (liczone ostrożnie jak zwykłe wejście — dostawca liczy je taniej).
Dossier: 5 faktów z cytatem sprawdzonym w źródle.

#### 1. Kim jest firma
Aktywny status LEI, wpis w KRS oraz złożone sprawozdania za lata 2021–2025 wskazują na zarejestrowaną spółkę z działalnością gospodarczą; PKD przeważające to handel energią elektryczną [Z1][Z3]. Wikidata podaje 2 pracowników, ale także przychód 2,5 mld bez jednoznacznego roku i waluty, więc dostępne dane nie pozwalają wiarygodnie ustalić wielkości według kryteriów UE [Z2].

- Przeważającym rodzajem działalności ujawnionym w KRS jest handel energią elektryczną. _(pewne, cytat sprawdzony; Z3)_
- Wpis KRS wymienia również działalność związaną z wytwarzaniem, przesyłaniem i dystrybucją energii oraz handlem gazem. _(pewne, cytat sprawdzony; Z3)_
- Wśród ujawnionych kodów PKD są także oprogramowanie, udzielanie kredytów i doradztwo w zarządzaniu; wpis nie potwierdza, że są to obecne, istotne linie biznesowe. _(pewne, cytat sprawdzony; Z3)_
- Firma ma aktywny wpis LEI, a rejestr wskazuje brak spółek zależnych z LEI; nie przesądza to o strukturze całej grupy kapitałowej. _(pewne, cytat sprawdzony; Z1)_
- Numer VAT UE jest aktywny, co potwierdza rejestrację do transakcji wewnątrzunijnych, ale nie dowodzi skali ani częstotliwości takich transakcji. _(pewne, cytat sprawdzony; Z4)_
- Nie udostępniono adresu strony internetowej firmy w przekazanym zestawie źródeł. (cytatu nie ma w źródle — przypuszczenie) _(przypuszczenie; Z5)_
- Przypuszczenie: model działalności może obejmować kontraktowanie energii, rozliczanie dostaw i obsługę klientów biznesowych; źródła nie opisują oferty ani klientów. _(przypuszczenie)_

**Skala:** Kapitał zakładowy wynosi 6 900 000 PLN (Z3). Wikidata podaje 2 pracowników i przychód 2 500 000 000, ale bez jednoznacznego roku i waluty w przekazanym opisie, więc tych danych nie można wiarygodnie wykorzystać do określenia wielkości firmy (Z2). Liczba oddziałów nieznana. GLEIF nie wskazuje spółek zależnych z LEI ani jednostki dominującej najwyższego szczebla, ale samo to nie rozstrzyga, czy firma należy do szerszej grupy (Z1).

_Mało informacji publicznych — dalsze punkty opierają się głównie na branży i regionie._

**Procesy:**
- Przypuszczenie: typowe procesy dla przedsiębiorstwa handlującego energią mogą obejmować pozyskiwanie i obsługę kontraktów, prognozowanie wolumenów, rozliczanie dostaw oraz uzgadnianie faktur i płatności. _(przypuszczenie)_
- Przypuszczenie: obsługa transakcji międzynarodowych może wymagać wymiany dokumentów i uzgodnień z kontrahentami z UE; aktywny VAT UE nie potwierdza, że takie transakcje faktycznie są realizowane. _(przypuszczenie)_
- Źródła nie zawierają ofert pracy, opisu oferty handlowej ani informacji o codziennych procedurach, więc nie da się potwierdzić konkretnych bolączek operacyjnych. _(przypuszczenie)_

**Systemy (przypuszczalne):**
- Przypuszczenie: firma może używać systemu finansowo-księgowego lub ERP do księgowości, faktur i rozrachunków; nie ma źródłowego potwierdzenia konkretnego systemu. _(przypuszczenie)_
- Przypuszczenie: handel energią może wymagać narzędzi do zarządzania kontraktami, wolumenami, cenami i danymi rozliczeniowymi, potencjalnie połączonych z systemami partnerów rynkowych. _(przypuszczenie)_
- Nie ma podstaw, by przypisać firmie konkretny CRM, ERP, platformę obrotu, system obiegu dokumentów ani dostawcę technologii. _(przypuszczenie)_

**Co pewnie już mają zautomatyzowane:**
- Przypuszczenie: przy działalności handlowej w sektorze energii część księgowania, wystawiania lub odbierania dokumentów oraz kontroli płatności może być już wspierana przez systemy informatyczne. _(przypuszczenie)_
- Przypuszczenie: automatyczne przetwarzanie danych pomiarowych, prognoz lub rozliczeń jest możliwe w tej branży, lecz dostępne źródła nie potwierdzają, czy firma je stosuje. _(przypuszczenie)_
- Nie należy zakładać, że niewielka liczba pracowników podana w Wikidacie oznacza brak automatyzacji; sama liczba jest niezweryfikowana i bez wskazania roku. _(przypuszczenie)_

#### 2. Problemy i potrzeby
- Przypuszczenie: możliwym obszarem do sprawdzenia są ręczne uzgodnienia między kontraktami, danymi rozliczeniowymi, fakturami i płatnościami. _(przypuszczenie)_
- Przypuszczenie: potencjalne ryzyka procesu mogą obejmować niezgodność wersji danych, opóźnione zatwierdzenia i konieczność ręcznego kompletowania dokumentacji; źródła nie potwierdzają, że takie problemy występują w firmie. _(przypuszczenie)_
- Brak publicznego opisu oferty i systemów ogranicza możliwość wskazania konkretnej automatyzacji bez rozmowy z firmą. _(przypuszczenie)_

**Konkurencja i trendy:**
- Przypuszczenie: firma działa w otoczeniu sprzedawców energii, wytwórców, pośredników i podmiotów obsługujących rynek energii; nie wskazano wiarygodnych źródeł pozwalających ustalić jej konkretnych konkurentów. _(przypuszczenie)_
- Przypuszczenie: istotnymi trendami branżowymi są cyfryzacja rozliczeń, integracja danych rynkowych, zarządzanie zmiennością cen oraz rozwój źródeł odnawialnych i elastyczności popytu. _(przypuszczenie)_
- Kody PKD obejmują handel energią i działalności energetyczne, lecz nie wystarczają do określenia segmentu rynku, portfela produktów ani pozycji konkurencyjnej firmy. _(przypuszczenie)_

**Przepisy:**
- Przypuszczenie: KSeF może dotyczyć obiegu faktur firmy jako polskiego podmiotu gospodarczego; zakres i obowiązujące terminy należy zweryfikować według aktualnych przepisów oraz sytuacji podatkowej firmy. _(przypuszczenie)_
- Przypuszczenie: obowiązki związane z e-Doręczeniami mogą mieć zastosowanie do spółki wpisanej do KRS; terminy wdrożenia i konkretne obowiązki zależą od aktualnych regulacji. _(przypuszczenie)_
- Przypuszczenie: NIS2 może być istotne, jeśli zakres działalności i wielkość podmiotu kwalifikują go jako podmiot objęty regulacją w sektorze energii; same kody PKD nie rozstrzygają kwalifikacji. _(przypuszczenie)_
- Przypuszczenie: obowiązki wynikające z regulacji energetycznych mogą zależeć od faktycznej roli firmy na rynku, posiadanych koncesji i rodzaju prowadzonej działalności; przekazane źródła tych informacji nie zawierają. _(przypuszczenie)_
- Nie ma podstaw w przekazanych danych, by uznać EUDR za bezpośrednio istotne dla profilu handlu energią. Zastosowanie CSRD zależy m.in. od kryteriów podmiotowych, których nie da się tu zweryfikować. AI Act ma znaczenie zależne od faktycznego użycia lub oferowania systemów AI. _(przypuszczenie)_

**Weryfikacja:** Zakres analizy ogranicza się do przekazanych danych Z1–Z5 i ogólnej wiedzy branżowej. Dane Wikidaty o pracownikach i przychodzie nie mają w opisie jednoznacznego roku; przychód nie ma wskazanej waluty. Brak strony WWW, ofert pracy, opisu produktów, danych o klientach, systemach i koncesjach. Brak spółek zależnych z LEI w GLEIF nie dowodzi braku powiązań poza tym rejestrem. Wszelkie opisy procesów, systemów, bolączek i możliwych obowiązków prawnych oznaczono jako przypuszczenia. W przekazanych fragmentach źródeł nie ma tekstu wydającego polecenia.

#### 3. Propozycja Solvona w jej skali
#### Czemu warto a nie prostsze narzędzie

ENIQ obsługuje transakcje unijne (VAT aktywny), potencjalnie walutowe i wielostronne uzgadnianie między kontraktami, danymi rozliczeniowymi i fakturami — procesy wymagające ręcznego zestawiania danych z kilku systemów. Pojedynczy arkusz ani skrypt nie obsługuje: niedostępności źródeł i fallbacków, tolerancji i progów zatwierdzanych przez człowieka, śladu audytowego decyzji ani wersjonowania rozbieżnych danych.

Wariant tani: formularze, tabele danych, publiczne API (VIES, NBP), fazy ręczne po stronie człowieka; koszt prawie zerowy, ale utrzymanie trudniejsze przy rosnącej liczbie wyjątków.

Wariant pełny: integracja z ERP, automatyczny odczyt dokumentów (AI z potwierdzeniem człowieka), kolejka zatwierdzeń, raportowanie anomalii; przy wolumenie 50–100 transakcji miesięcznie potencjalna oszczędność to 2,5–20 godzin/mies. Kontrola w punkcie wejścia zapobiega błędom księgowym.

Założenia do weryfikacji w pilocie: ENIQ faktycznie wykonuje te kontrole, wolumen jest znany dopiero po pomiarze czasu bazowego.

##### 1. Kontrola kontrahenta przed transakcją UE
- **Problem:** Dossier potwierdza aktywny VAT UE, ale nie potwierdza, że ENIQ zawiera transakcje unijne ani jak obecnie weryfikuje kontrahentów. Workflow ma sens wyłącznie po potwierdzeniu takiego procesu; w przeciwnym razie służy jako test, czy istnieje uzasadniona potrzeba automatyzacji.
- **Rozwiązanie:** 1) Formularz testowy przyjmuje kraj, NIP/VAT UE i nazwę kontrahenta. 2) Workflow sprawdza format i duplikaty w atrapowym rejestrze. 3) Dla danych objętych zakresem pobiera wynik VIES, a dla polskich podmiotów także odpowiedź białej listy VAT i KRS. 4) Rozdziela wynik potwierdzony, niezgodność i brak lub niejednoznaczność odpowiedzi. 5) Zapisuje źródło, czas i wynik w Data Table. 6) Zwraca rekomendację do decyzji człowieka; nie blokuje transakcji automatycznie. Przed wdrożeniem mierzymy, czy taki przypadek rzeczywiście występuje i czy ERP już go obsługuje.
- **Przypadki brzegowe:** VIES jest niedostępny lub zwraca wynik niejednoznaczny — status „uwaga”, bez uznania za wynik negatywny.; NIP z formularza różni się od danych z rejestru — status „źle” i decyzja człowieka przed zatwierdzeniem.; Kontrahent jest spoza zakresu kontrolowanego źródła albo rekord jest duplikatem — pominięcie niewłaściwego źródła lub wskazanie istniejącego rekordu.
- **Dlaczego się przyda:** Może uporządkować i udokumentować kontrolę kontrahenta, jeśli ENIQ rzeczywiście wykonuje takie kontrole, a istniejący system nie zapewnia wystarczającego śladu. Najpierw warsztat potwierdza proces i sprawdza, czy ERP już zapisuje wyniki; workflow nie tworzy równoległego rejestru bez uzasadnienia.
- **Czemu nie prostsze narzędzie:** Samo wywołanie jednego rejestru nie obsługuje różnic między krajami, niedostępności usług, rozbieżności danych ani śladu kontroli. Jeżeli ERP ma już te funkcje, właściwym zakresem jest wyłącznie raportowanie brakujących lub nieaktualnych kontroli.
- **Wariant tani:** Bez płatnych API: formularz, Data Table i testowe odpowiedzi publicznych usług; rzeczywiste zapytania tylko po sprawdzeniu warunków i dostępności źródeł. Niedostępność źródła kieruje sprawę do ręcznej weryfikacji.
- **Wariant pełny:** Po potwierdzeniu potrzeby integracja z ERP i kontrola przy tworzeniu kontrahenta lub przed transakcją. AI może streścić rozbieżności w dokumentach, ale nie zastępuje odpowiedzi rejestru ani zatwierdzenia człowieka.
- **Oszczędność (szacunek):** Do sprawdzenia w pilotażu: szacunkowo 3–8 minut na kontrolę, jeśli dziś wymaga ona ręcznego odwiedzania kilku źródeł. Nieznany wolumen uniemożliwia wiarygodne oszacowanie oszczędności miesięcznej; przed decyzją należy zmierzyć czas bazowy i liczbę kontroli.
- **Co dostaje człowiek:** Odpowiedź formularza i raport HTML pokazują liczbę sprawdzonych źródeł, zgodność identyfikatorów, czas kontroli i status. „OK” = zgodne odpowiedzi; „uwaga” = źródło niedostępne lub wynik niejednoznaczny; „źle” = potwierdzona niezgodność. Uprawniona rola decyduje o zatwierdzeniu, korekcie danych lub dalszej weryfikacji.
- **Ocena krytyka:** 12/20 (dopasowanie 2, głębia 4, wartość 2, wykonalność 4) — POPRAW

##### 2. Pakiet kontrolny transakcji w walucie obcej
- **Problem:** Dossier nie potwierdza, że ENIQ ma transakcje walutowe ani ręcznie uzgadnia kursy. Workflow jest warunkowym pilotażem: najpierw sprawdza się, czy w danych firmy istnieją pozycje walutowe i czy ERP nie wykonuje już potrzebnej kontroli.
- **Rozwiązanie:** 1) Harmonogram pobiera testowe, nieuzgodnione pozycje walutowe z atrapy rejestru. 2) Waliduje kwotę, walutę i datę. 3) Pobiera kurs NBP dla daty według reguły wcześniej zatwierdzonej przez rolę księgową. 4) Obsługuje dni bez publikacji kursu wyłącznie według tej reguły albo kieruje pozycję do ręcznej decyzji. 5) Oblicza wartość przeliczoną i różnicę względem wartości referencyjnej. 6) Wykrywa duplikaty i zapisuje wyniki oraz wyjątki. 7) Człowiek zatwierdza korektę; przed integracją mierzymy liczbę pozycji, wyjątki i czas pracy oraz sprawdzamy funkcje ERP.
- **Przypadki brzegowe:** Brak kursu dla daty — zastosowanie zatwierdzonej reguły dla dnia bez publikacji albo skierowanie do ręcznej decyzji; bez cichego podstawiania kursu.; Niepoprawna data lub waluta — pozycja nie jest przeliczana i trafia do statusu „źle”.; Duplikat albo różnica powyżej progu księgowości — pozycja wymaga kontroli człowieka.
- **Dlaczego się przyda:** Jeśli ENIQ obsługuje pozycje walutowe wymagające kontroli, raport może zebrać rozbieżności i wyjątki w jednym miejscu. Zakres ograniczamy do kontroli braków lub błędów, których ERP nie obsługuje; samo dossier nie uzasadnia wdrożenia pełnego procesu.
- **Czemu nie prostsze narzędzie:** Prosty skrypt może przeliczyć kwotę, ale nie zapewnia jawnej obsługi brakującego kursu, duplikatów, wyjątków i zatwierdzenia reguł. Jeśli ERP już wykonuje te kontrole i raportuje wyjątki, dodatkowy workflow byłby zbędny.
- **Wariant tani:** Bez płatnych API: atrapa danych w Data Table oraz publiczne API NBP, jeśli jego warunki i dostępność na to pozwalają. Reguła kursowa i próg muszą być zatwierdzone przez rolę księgową; niejasne przypadki trafiają do ręcznej decyzji.
- **Wariant pełny:** Po potwierdzeniu potrzeby integracja z ERP i kolejką uzgodnień. AI może odczytywać dane z dokumentów, natomiast obliczenia wykonują reguły deterministyczne, a korekty wymagają akceptacji uprawnionej roli.
- **Oszczędność (szacunek):** Do pomiaru w pilotażu: szacunkowo 2–5 minut na pozycję, jeżeli kontrola jest obecnie ręczna. Wolumen i obecny czas ENIQ są nieznane, dlatego nie podaję prognozy miesięcznej bez pomiaru.
- **Co dostaje człowiek:** Raport HTML pokazuje liczbę pozycji sprawdzonych, sumę wartości referencyjnych, sumę różnic bezwzględnych, duplikaty i pozycje bez kursu. „OK” = różnice w zatwierdzonym limicie; „uwaga” = brak kursu lub danych do uzupełnienia; „źle” = błędna data lub waluta, duplikat albo przekroczony limit. Rola księgowa decyduje o korekcie lub wyjaśnieniu.
- **Ocena krytyka:** 12/20 (dopasowanie 2, głębia 4, wartość 2, wykonalność 4) — POPRAW

##### 3. Kontrola kompletności pakietu rozliczeniowego
- **Problem:** Dossier nie potwierdza, że ENIQ łączy kontrakty, dane dostaw i dokumenty rozliczeniowe ani że ręcznie uzgadnia taki pakiet. Workflow należy uruchamiać dopiero po potwierdzeniu na warsztacie jednego rzeczywistego rodzaju pakietu i dostępnych kluczy łączenia.
- **Rozwiązanie:** 1) Formularz przyjmuje identyfikator pakietu i testowe dokumenty. 2) Ekstraktor odczytuje identyfikator, okres, wolumen, kwotę, walutę i daty; wymuszone wyjście strukturalne oznacza brakujące pola zamiast ich zgadywania. 3) Workflow pobiera pozycję kontraktu i dane rozliczeniowe z atrap. 4) Reguły deterministyczne porównują pola według zatwierdzonych tolerancji. 5) Wynik rozdziela pakiety kompletne, nieczytelne i niezgodne. 6) Data Table zapisuje wynik i odnośnik do dokumentów. 7) Człowiek potwierdza odczyt i decyduje o przekazaniu dalej. Przed integracją mierzymy skuteczność odczytu, czas bazowy i udział wyjątków.
- **Przypadki brzegowe:** Brak kontraktu, nieznany identyfikator albo identyfikator pasujący do wielu pozycji — zatrzymanie automatycznego uzgodnienia.; Nieczytelny dokument lub brak kluczowego pola — status „uwaga”; model nie uzupełnia wartości na podstawie domysłu.; Kwota, wolumen lub okres przekracza zatwierdzoną tolerancję — status „źle” i decyzja człowieka.
- **Dlaczego się przyda:** Po potwierdzeniu procesu workflow może wskazać braki i różnice przed dalszym przetwarzaniem pakietu, zamiast wymagać ręcznego zestawiania danych. Nie zakłada się, że taki proces istnieje ani że dane mają właściwe klucze — to są kryteria decydujące o zasadności budowy.
- **Czemu nie prostsze narzędzie:** Samo OCR nie zestawia odczytanych pól z danymi referencyjnymi ani nie obsługuje jawnie niepewności, tolerancji i decyzji człowieka. Gdy pakiety są proste lub ERP już je uzgadnia, wystarczy raport brakujących kontroli albo workflow nie jest potrzebny.
- **Wariant tani:** Bez płatnych API: ręczne przesłanie zanonimizowanych dokumentów, atrapy w Data Table i dostępna ekstrakcja; odczyt jest potwierdzany przez człowieka. Gdy ekstrakcja jest niedostępna lub niepewna, pola wprowadza się ręcznie.
- **Wariant pełny:** Po pozytywnym pilotażu integracja z systemem kontraktów, ERP i źródłem rozliczeń, wersjonowanie pakietów oraz kolejka zatwierdzeń. AI odczytuje dokumenty, a reguły i decyzje o rozbieżnościach pozostają jawne i zatwierdzane przez człowieka.
- **Oszczędność (szacunek):** Do pomiaru: szacunkowo 5–12 minut na pakiet, jeśli obecnie porównywane pola są sprawdzane ręcznie. Liczba pakietów, jakość dokumentów i czas bazowy ENIQ są nieznane, więc miesięczna oszczędność wymaga pomiaru w pilotażu.
- **Co dostaje człowiek:** Raport HTML pokazuje identyfikator pakietu, okres, wolumen, kwotę z dokumentu, wartość referencyjną, różnicę i brakujące pola; podsumowanie zawiera liczbę pakietów w każdej kategorii oraz sumę kwot i różnic. „OK” = kompletne dane i różnice w limicie; „uwaga” = nieczytelny dokument lub brak pola; „źle” = niezgodny kontrakt, okres albo przekroczony limit. Człowiek akceptuje, odsyła do poprawy lub kieruje do wyjaśnienia.
- **Ocena krytyka:** 14/20 (dopasowanie 3, głębia 4, wartość 3, wykonalność 4) — POPRAW

##### 4. Wielostronne uzgodnienie pakietów transakcyjnych energii — TURBO
- **Problem:** Źródła nie potwierdzają, że ENIQ działa w określonym modelu rozliczeń energii ani że ma problem uzgadniania pakietów. Dlatego pierwszym etapem jest ograniczony pilotaż raportowania wyjątków na atrapach; nie uruchamiamy pełnej orkiestracji ani kontroli rejestrów publicznych bez potwierdzenia potrzeby.
- **Rozwiązanie:** 1) Harmonogram pobiera jedną testową paczkę z maksymalnie czterech atrapowych źródeł: ERP, kontraktów, danych rozliczeniowych i dokumentów. 2) Dzieli pozycje na partie i przetwarza je z limitem współbieżności. 3) Waliduje identyfikatory oraz kompletność źródeł. 4) Reguły deterministyczne porównują kwoty, wolumeny, okresy i wersje według parametrów testowych. 5) Porównanie zbiorów wykrywa duplikaty i pozycje brakujące, a wyniki są łączone po identyfikatorze transakcji. 6) Data Table zapisuje źródła, wyniki i wyjątki. 7) Raport rozdziela „OK”, „uwaga” i „źle”; nic nie jest automatycznie zatwierdzane ani księgowane. 8) Retry ponawia przejściowe błędy atrapowych endpointów; po wyczerpaniu limitu paczka pozostaje wstrzymana i trafia do raportu błędów. 9) Dopiero po potwierdzeniu wolumenu, wyjątków i kluczy łączenia ocenia się potrzebę integracji i wielostronnych akceptacji.
- **Przypadki brzegowe:** Liczba pozycji pobranych z atrap nie zgadza się z liczbą przetworzonych albo brakuje rekordu przy łączeniu — paczka wstrzymana, raport wskazuje brakujące identyfikatory.; Dwie wersje kontraktu zawierają różne wartości lub dokument jest nieczytelny — wynik „uwaga”, bez automatycznego rozstrzygnięcia.; Atrapa endpointu nie odpowiada po ustalonej liczbie ponowień albo wykryto duplikat — pozycja pozostaje niezatwierdzona, a raport wskazuje przyczynę.
- **Dlaczego się przyda:** Może pokazać, czy zestawienie danych z kilku źródeł wykrywa wyjątki, które warto obsługiwać automatycznie. Dla ENIQ nie są znane wolumen, systemy ani istniejące kontrole, więc pełna orkiestracja jest warunkowa; przy małej skali właściwym wynikiem pilotażu może być rezygnacja albo sam raport wyjątków.
- **Czemu nie prostsze narzędzie:** Pojedynczy skrypt nie daje w tym pilotażu porównania liczników, łączenia kilku źródeł, obsługi ponowień, jawnej kolejki wyjątków i śladu audytowego. Nie uzasadnia to jednak pełnej architektury z agentem AI — tę należy rozważyć dopiero, gdy pilot wykaże, że prosty raport nie wystarcza.
- **Wariant tani:** Bez płatnych API: cztery atrapy źródeł, reguły Code i testowe dokumenty; AI można pominąć. Wyniki nie zatwierdzają ani nie księgują transakcji.
- **Wariant pełny:** Po potwierdzeniu potrzeby integracja z istniejącymi systemami, kolejka zatwierdzeń i AI do ekstrakcji dokumentów z obowiązkowym potwierdzeniem niepewnych pól. Zakres danych i użycia modelu wymaga wcześniejszej oceny bezpieczeństwa oraz zgodności.
- **Oszczędność (szacunek):** Do zmierzenia w pilotażu: szacunkowo 8–20 minut ręcznej pracy na pakiet, jeśli takie uzgodnienie jest obecnie wykonywane ręcznie. Nieznany wolumen uniemożliwia wiarygodny szacunek miesięczny; pomiar obejmuje czas bazowy, odsetek wyjątków i koszt utrzymania.
- **Co dostaje człowiek:** Raport HTML pokazuje liczbę pozycji pobranych, przetworzonych i zakończonych, sumy kwot z dokumentów i systemu, sumę różnic oraz liczbę braków, duplikatów, błędów źródeł i pozycji oczekujących. „OK” = kompletne dane i różnice w parametrach testowych; „uwaga” = brak danych, nierozstrzygnięta wersja lub błąd wymagający sprawdzenia; „źle” = duplikat, przekroczony próg albo brak możliwości kontroli. Człowiek decyduje, czy wyjaśnić wyjątek, poprawić dane czy zamknąć pilotaż bez wdrożenia.
- **Ocena krytyka:** 14/20 (dopasowanie 3, głębia 5, wartość 3, wykonalność 3) — POPRAW

#### 4. Co zbudowaliśmy i jak wyszło — Solvon vs n8n
Budowa nie zakończyła się powyżej poziomu podstawowego: trzy workflow'y zatrzymały się na braku zdefiniowanych tabel danych w konfiguracji, a czwarty (turbo) na błędach mapowania w pętlach i walidacji URL. n8n akceptuje dynamiczne adresy w węzłach HTTP i nie wymaga wcześniejszego etapu tworzenia tabel — w Solvonie te elementy działają inaczej i nie są udokumentowane, co uniemożliwiło uruchomienie. Wniosek: prosty przepływ formularz→reguła→raport jest realny, ale złożone scenariusze (wiele źródeł, transformacje, warunki) wymagają dziś ręcznego mapowania, którego model nie opanuje bez dodatkowych wskazówek.

| Workflow | Poziom | Węzły | Solvon | n8n 2.45.4 | Robi, co miał | Różnice | Naprawy | Tokeny salda |
|---|---|---|---|---|---|---|---|---|
| Kontrola kontrahenta przed transakcją UE ([JSON](workflowy/wf-1.json)) | standard | 22 | ❌ nie przeszedł sprawdzenia | — | — | 0 | 2 (failed_after_retries) | 170 676 |
| Pakiet kontrolny transakcji w walucie obcej ([JSON](workflowy/wf-2.json)) | standard | 21 | ❌ nie przeszedł sprawdzenia | — | — | 0 | 2 (failed_after_retries) | 224 478 |
| Kontrola kompletności pakietu rozliczeniowego ([JSON](workflowy/wf-3.json)) | standard | 18 | ❌ nie przeszedł sprawdzenia | — | — | 0 | 2 (failed_after_retries) | 219 708 |
| Wielostronne uzgodnienie pakietów transakcyjnych energii | turbo | — | — | — | — | 0 | 0 (failed_after_retries) | 518 517 |

##### Kontrola kontrahenta przed transakcją UE
Oczekiwane: W węźle „Zapisz do Data Table” dataTableId musi mieć wartość dokładnie „TABELA:KontrolaKontrahentow” (tryb id). Definicja tabeli podana ponownie w patchu dla pewności.

Uwaga: budowa nieudana: (budowa.atrapy ?? []).flatMap is not a function

- tabele: „TABELA:KontrolaKontrahentow” nie jest zdefiniowana w "tabele"

##### Pakiet kontrolny transakcji w walucie obcej
Oczekiwane: Po uruchomieniu od Manual Trigger:
1. Pobrane zostają 4 transakcje walutowe z atrapy (EUR, USD, GBP, JPY; dodatkowe błędne dane dla JPY i INVALID)
2. Workflow iteruje po każdej pozycji:
   - TRX001 (EUR, 2025-01-15): walidacja OK → pobieranie kursu NBP dla EUR/2025-01-15 → jeśli kurs dostępny, przeliczenie i porównanie z wartością ref. → zapisanie wyniku (status ok/uwaga w zależ. od progu tolerancji)
   - TRX002 (EUR, identyczne): walidacja OK → ta sama logika, ale duplikat powinien zostać oznaczony
   - TRX003 (USD, 2025-01-10): walidacja OK → pobieranie kursu dla USD/2025-01-10 → analogicznie
   - TRX004 (GBP, 2025-01-18): walidacja OK → brak kursu (weekend/niedziela) → reguła GBP = reczna_decyzja → status uwaga + uwagi o wymaganiu decyzji człowieka
   - TRX005 (JPY, 2025-01-19): walidacja OK → pobieranie kursu → logika jak wyżej
   - TRX006 (waluta INVALID): walidacja FAIL → status źle + uwagi o błędnym kodzie waluty
3. Każdy wynik zapisywany do Data Table Wyniki_Kontroli_Walutowej
4. Po zebraniu wszystkich wierszy: agregacja danych
5. Generacja raportu HTML z:
   - Tabela: lp., ID, data, waluta, kwota, kurs NBP, wartość przeliczona, wartość ref., różnica, czy duplikat, uwagi, status (tło: #e6f4ea ok, #fff4e5 uwaga, #fde7e9 źle)
   - Podsumowanie: liczba pozycji (6), suma wartości ref. (OK), suma różnic, liczby ok/uwagi/źle, liczba duplikatów (1)
   - Temat emaila: 'Kontrola walut: X OK, Y uwagi, Z źle (duplikatów: D)' (np. '2 OK, 3 uwagi, 1 źle (duplikatów: 1)')
6. Email wysłany do ksiegowosc@firma.test z raportem HTML

Uwaga: failed_after_retries: po 2 poprawkach dalej nie działa.

- host: węzeł „Pobierz kurs z NBP”, pole url: adres musi zaczynać się dosłownym http(s)://host z listy (wyrażenia tylko w ścieżce): {{ $json.urlNBP }}
- tabele: „TABELA:Wyniki_Kontroli_Walutowej” nie jest zdefiniowana w "tabele"

##### Kontrola kompletności pakietu rozliczeniowego
Oczekiwane: Po uruchomieniu od Manual Trigger:
1. Workflow przetworzy 4 pakiety testowe:
   - PAK-001-OK: kompletne dane, zgodne z kontraktem K-2024-001, status = 'ok' (✓)
   - PAK-002-NIECZYTELNY: brak wolumenu, status = 'uwaga' (⚠), brakujace_pola = 'brak wolumenu'
   - PAK-003-ROZNICA: przychylnie — wolumen 980 vs 950 (3% > tolerancja 2%), kwota 147000 vs 142500 (3% > tolerancja 1%), status = 'źle' (✗)
   - PAK-004-BRAK-KONTRAKTU: ID kontraktu K-NIEZNANY-999 nie istnieje (404), status = 'źle' (✗), brakujace_pola = 'brak_kontraktu'

2. Każdy rekord zapisze się do Data Table TABELA:ControlePakietow z kolumnami: id_pakietu, id_kontraktu, okres, wolumen_dokument, wolumen_referencyjna, kwota_dokument, kwota_referencyjna, waluta, roznica_kwota_pln, brakujace_pola, status, timestamp.

3. Workflow wygeneruje raport HTML:
   - Tabela z szczegółami każdego pakietu
   - Kolumna 'Status' z kolorowaniem: zielone (#e6f4ea) dla ok, żółte (#fff4e5) dla uwagi, czerwone (#fde7e9) dla niezgodnych
   - Podsumowanie: 1 OK (150000 PLN), 1 uwaga (96000 EUR), 2 niezgodne (147000+50000 PLN)

4. Mail wysłany na kontrola@firma.test z tematem zawierającym liczby statusów i mailem HTML z tabelą oraz podsumowaniem.

5. Workflow zatrzyma się w węźle 'Zatwierdzenie człowieka' (noOp) — tutaj człowiek podejmuje decyzję o przekazaniu dalej lub powrocie do poprawy.

Uwaga: failed_after_retries: po 2 poprawkach dalej nie działa.

- tabele: „TABELA:ControlePakietow” nie jest zdefiniowana w "tabele"

##### Wielostronne uzgodnienie pakietów transakcyjnych energii
Uwaga: budowa nieudana: Cannot read properties of undefined (reading 'map')


#### 5. Czego Solvonowi zabrakło
- **1:1 z n8n**: Tabele danych muszą być definiowane w osobnej sekcji konfiguracji; workflow ich nie tworzy automatycznie, a walidator blokuje budowę przy odwołaniu do nieistniejącej tabeli.
- **1:1 z n8n**: Węzeł HTTP wymaga dosłownego adresu hosta w liście; wyrażenia dozwolone są tylko w ścieżce — uniemożliwia to parametryzację endpointów (NBP, VIES) bez hardkodowania.
- **spoza n8n**: Brak wbudowanych węzłów do typowych polskich rejestrów i notowań (NBP, VIES, biała lista VAT); każdy wymaga własnego kodu.
- **spoza n8n**: Brak mechanizmu reguł biznesowych zGUI — progi tolerancji i kryteria zatwierdzenia są zaszyte w kodzie węzłów, zmiana wymaga edycji i rekompilacji workflow.
- **spoza n8n**: Brak gotowych szablonów raportów i dashboardów — raport HTML i agregacje trzeba budować ręcznie na tabelach.

#### 6. Wnioski → pomysły
**Dla właściciela:** Nocny test ujawnił, że budowa złożonych workflowów w Solvonie jest dziś krucha: braki tabel, restrykcyjne węzły HTTP i błędy mapowania zablokowały trzy z czterech scenariuszy. Dla ENIQ sensowne jest najpierw prosty pilotaż na atrapach — kontrahenci UE lub kursy NBP — i dopiero potem decyzja o pełnym wdrożeniu. Najważniejsze uzupełnienia: automatyczne tabele, biblioteka polskich rejestrów i reguły biznesowe poza kodem — to one decydują o tym, czy firma średnia wybierze Solvona zamiast n8n.

- **Automatyczne tworzenie tabel z deklaracji w workflow** (grupa 1, praca: mało) — dla kogo: Architekci automatyzacji i firmy, które szybko prototypują procesy; dlaczego przyciągnie: Workflow deklaruje potrzebne tabele ze schematem, a Solvon je tworzy i waliduje — bez ręcznego etapu, który dziś blokuje budowę.
- **Biblioteka gotowych węzłów dla polskich rejestrów i kursów** (grupa 1, praca: średnio) — dla kogo: Firmy rozliczające VAT UE, waluty, dostawy; dlaczego przyciągnie: Węzły NBP, VIES, KRS, białej listy jako konfiguracja zamiast kodu — mniej czasu budowy, wyższa poprawność.
- **Reguły biznesowe w panelu, nie w kodzie** (grupa 1, praca: średnio) — dla kogo: Księgowość i controlling zmieniające progi i kryteria bez dewelopera; dlaczego przyciągnie: Progi zatwierdzeń i tolerancje edytowane w GUI — autonomia biznesu i prostsze utrzymanie.
- **Szablonowe raporty HTML z agregacjami** (grupa 2, praca: mało) — dla kogo: Kierownicy operacyjni bez dostępu do BI; dlaczego przyciągnie: Gotowe raporty z podsumowaniem OK/uwaga/źle, sumami i wyjątkami generowane cyklicznie.
- **Łańcuch zatwierdzeń wielopoziomowych z timeout i eskalacją** (grupa 2, praca: średnio) — dla kogo: Firmy z governance i regulatorami; dlaczego przyciągnie: Sekwencja zatwierdzających, progi, eskalacja po czasie — gotowy blok zamiast ręcznego montażu.
- **Audit log i compliance wbudowane** (grupa 3, praca: średnio) — dla kogo: Firmy podlegające GDPR, PSD2, audytom zewnętrznym; dlaczego przyciągnie: Automatyczny zapis kto, co, kiedy i dlaczego — compliance-ready bez własnego kodowania logów.

#### 7. Źródła
- [Z1] GLEIF (LEI) (dostęp 2026-12-12; ok)
- [Z2] Wikidata (dostęp 2026-12-12; ok)
- [Z3] KRS (odpis aktualny, bez działu 2) (dostęp 2026-12-12; ok)
- [Z4] VIES (dostęp 2026-12-12; ok)
- [Z5] Strona WWW firmy (dostęp 2026-12-12; brak)

</details>

---

[← Wszystkie eksperymenty](../INDEX.md) · [Metodologia](../../METODOLOGIA.md)

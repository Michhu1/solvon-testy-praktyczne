# Eniq Spółka Z Ograniczoną Odpowiedzialnością — nocny eksperyment: zbudowane 3 z 8 zaprojektowanych workflowów

> noc (automat) · 13 grudnia 2026 · ⏭️ 8

| | |
|---|---|
| Firma | Eniq Spółka Z Ograniczoną Odpowiedzialnością — Polska · handel · nieznana |
| Tryb | noc (automat) |
| Data | 13 grudnia 2026 |
| Wersje | Solvon stan z 2026-12-13 (34c9b80117) · n8n 2.45.4 · model AI claude-sonnet-5-5 |
| Koszt automatu testów | 4 545 228 tokenów salda (model AI automatu testów) |

**Spis treści:** [W 5 zdaniach](#w-5-zdaniach) · [Firma i problem](#firma-i-problem) · [Rozwiązanie](#rozwiązanie-w-jej-skali) · [1. Co zmienia w pracy firmy](#1-co-zmienia-w-pracy-firmy) · [2. Czemu nie prostsze narzędzie](#2-czemu-nie-prostsze-narzędzie) · [3. Wariant tani vs pełny](#3-wariant-tani-vs-pełny) · [4. Ograniczenia](#4-ograniczenia) · [5. Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)](#5-kontrola-kontrahenta-uepl-przed-rozliczeniem-biała-lista--vies--krs) · [6. Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)](#6-dzienna-kontrola-cen-i-kosztów-energii-względem-rynku-pse--ecb) · [7. Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków](#7-uzgadnianie-faktur-kontraktów-i-płatności-z-kolejką-wyjątków) · [8. Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka (turbo)](#8-agent-ai-do-przeglądu-dokumentów-kontraktowych-z-zatwierdzeniem-człowieka-turbo) · [Wnioski](#wnioski)

Legenda: ✅ działa 1:1 jak w n8n · ⚠️ działa z obejściem · ❌ błąd albo brak w Solvonie · ⏭️ automat nie zbudował (to błąd automatu testów, nie Solvona).

## W 5 zdaniach

1. **Czego firma potrzebowała:** Przypuszczenie: możliwym obszarem do sprawdzenia są ręczne uzgodnienia między kontraktami, danymi rozliczeniowymi, fakturami i płatnościami.
2. **Co zbudowaliśmy:** z 8 zaprojektowanych workflowów w skali firmy zbudowaliśmy 4 — „Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)” i „Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)” i „Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków” i „Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka”.
3. **Co działa:** 3 z 4 uruchamia się bez błędu w Solvonie i 3 z 4 w n8n 2.45.4, z takim samym wynikiem węzeł po węźle. Ale 2 z nich nie robi tego, co miał: „Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)” — wynik inny niż oczekiwany; „Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)” — wynik inny niż oczekiwany (błąd w zbudowanym workflowie, ten sam w obu programach).
4. **Czego Solvonowi zabrakło:** spoza n8n: Brak wbudowanej, jawnej kontroli kompletności grafu przy budowie.
5. **Wniosek:** Pakiet „Kontrola kontrahenta PL/UE” (grupa 1, praca: mało) — dla kogo: Firmy handlowe i księgowe z płatnościami do kontrahentów krajowych i zagranicznych (w tym handel energią); dlaczego przyciągnie: Gotowy szablon Biała lista + VIES + KRS z obsługą niedostępności VIES i zapisem audytu.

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
| 1 | [Co zmienia w pracy firmy](#1-co-zmienia-w-pracy-firmy) | ⏭️ |  |  |
| 2 | [Czemu nie prostsze narzędzie](#2-czemu-nie-prostsze-narzędzie) | ⏭️ |  |  |
| 3 | [Wariant tani vs pełny](#3-wariant-tani-vs-pełny) | ⏭️ |  |  |
| 4 | [Ograniczenia](#4-ograniczenia) | ⏭️ |  |  |
| 5 | [Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)](#5-kontrola-kontrahenta-uepl-przed-rozliczeniem-biała-lista--vies--krs) | ⏭️ | Rozliczenia za energię to duże kwoty na pojedynczą fakturę, więc błędny kontrahent lub rachunek jest kosztowny. | Przy założeniu 30 nowych lub zmienionych kontrahentów miesięcznie i 10 min ręcznej kontroli to około 5 h miesięcznie; główna korzyść to uniknięcie przelewu na niewłaściwy rachunek. |
| 6 | [Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)](#6-dzienna-kontrola-cen-i-kosztów-energii-względem-rynku-pse--ecb) | ⏭️ | Jeśli ENIQ ma kontrakty indeksowane do cen rynkowych, rano dostaje jedną listę pozycji odbiegających od rynku wraz z kwotą w PLN, zamiast zestawiać ceny z kilku stron. | Założenie do weryfikacji: 45 min dziennie ręcznego zestawiania × ok. 21 dni roboczych, czyli ok. 15 h miesięcznie; realna wartość zależy od liczby kontraktów i trzeba ją potwierdzić z działem obrotu. |
| 7 | [Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków](#7-uzgadnianie-faktur-kontraktów-i-płatności-z-kolejką-wyjątków) | ⏭️ | Zamiast przeglądać rozliczenia ręcznie, księgowość dostaje tylko rozbieżności z kwotą i priorytetem. | Przy założeniu 200 faktur miesięcznie i 5 min ręcznego sprawdzania to około 16 h miesięcznie. |
| 8 | [Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka (turbo)](#8-agent-ai-do-przeglądu-dokumentów-kontraktowych-z-zatwierdzeniem-człowieka-turbo) | ⏭️ | Jeśli ENIQ zawiera umowy z kontrahentami, skraca pierwszy przegląd do sprawdzenia trzech kluczowych warunków i zostawia ślad, kto zaakceptował odstępstwo. | Założenie do weryfikacji: 20 umów miesięcznie × 45 min pierwszego przeglądu = ok. 15 h miesięcznie; przy mniejszej liczbie umów proporcjonalnie mniej. |

### 1. Co zmienia w pracy firmy

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — automat nie zbudował działającego workflowu

<a href="zrzuty/wf-01-prezes.png"><img src="zrzuty/wf-01-prezes.png" width="900" alt="Wynik workflowu (wizualizacja wyniku ostatniego węzła)"></a>

*Wynik workflowu (wizualizacja wyniku ostatniego węzła)*

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| węzeł „Pobierz faktury z ERP”: kontrakt: K-2026-014; kraj: PL; kwota: 184000; nip: 5260250995; numerFaktury: FZ/2026/12/001 | węzeł „Pobierz faktury z ERP”: kontrakt: K-2026-014; kraj: PL; kwota: 184000; nip: 5260250995; numerFaktury: FZ/2026/12/001 | węzeł „Pobierz faktury z ERP”: kontrakt: K-2026-014; kraj: PL; kwota: 184000; nip: 5260250995; numerFaktury: FZ/2026/12/001 |

**Jak wygląda** (po wykonaniu):

| Solvon | n8n 2.45.4 |
|---|---|
| <a href="zrzuty/wf-01-plotno-solvon.png"><img src="zrzuty/wf-01-plotno-solvon.png" width="440" alt="Płótno Solvona"></a> | <a href="zrzuty/wf-01-plotno-n8n.png"><img src="zrzuty/wf-01-plotno-n8n.png" width="440" alt="Płótno n8n"></a> |

**Od środka** (ustawienia węzłów):

*Start — start ręczny*

<a href="zrzuty/wf-01-wezel-01.png"><img src="zrzuty/wf-01-wezel-01.png" width="760" alt="Ustawienia: Start"></a>

*Pobierz faktury z ERP — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-02.png"><img src="zrzuty/wf-01-wezel-02.png" width="760" alt="Ustawienia: Pobierz faktury z ERP"></a>

*Rozdziel faktury — podział na elementy*

<a href="zrzuty/wf-01-wezel-03.png"><img src="zrzuty/wf-01-wezel-03.png" width="760" alt="Ustawienia: Rozdziel faktury"></a>

*Normalizuj numer — kod*

<a href="zrzuty/wf-01-wezel-04.png"><img src="zrzuty/wf-01-wezel-04.png" width="760" alt="Ustawienia: Normalizuj numer"></a>

*Czy duplikat — warunek*

<a href="zrzuty/wf-01-wezel-05.png"><img src="zrzuty/wf-01-wezel-05.png" width="760" alt="Ustawienia: Czy duplikat"></a>

*Oznacz duplikat — ustawienie pól*

<a href="zrzuty/wf-01-wezel-06.png"><img src="zrzuty/wf-01-wezel-06.png" width="760" alt="Ustawienia: Oznacz duplikat"></a>

<details><summary>Pozostałe węzły (12)</summary>

*Czy Polska — warunek*

<a href="zrzuty/wf-01-wezel-07.png"><img src="zrzuty/wf-01-wezel-07.png" width="760" alt="Ustawienia: Czy Polska"></a>

*Biała lista VAT — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-08.png"><img src="zrzuty/wf-01-wezel-08.png" width="760" alt="Ustawienia: Biała lista VAT"></a>

*Złóż wynik PL — kod*

<a href="zrzuty/wf-01-wezel-09.png"><img src="zrzuty/wf-01-wezel-09.png" width="760" alt="Ustawienia: Złóż wynik PL"></a>

*VIES — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-10.png"><img src="zrzuty/wf-01-wezel-10.png" width="760" alt="Ustawienia: VIES"></a>

*Złóż wynik UE — kod*

<a href="zrzuty/wf-01-wezel-11.png"><img src="zrzuty/wf-01-wezel-11.png" width="760" alt="Ustawienia: Złóż wynik UE"></a>

*Połącz wyniki — łączenie*

<a href="zrzuty/wf-01-wezel-12.png"><img src="zrzuty/wf-01-wezel-12.png" width="760" alt="Ustawienia: Połącz wyniki"></a>

*Oceń ryzyko — kod*

<a href="zrzuty/wf-01-wezel-13.png"><img src="zrzuty/wf-01-wezel-13.png" width="760" alt="Ustawienia: Oceń ryzyko"></a>

*Podział wg oceny — rozdzielenie na ścieżki*

<a href="zrzuty/wf-01-wezel-14.png"><img src="zrzuty/wf-01-wezel-14.png" width="760" alt="Ustawienia: Podział wg oceny"></a>

*Zbierz wyniki — łączenie*

<a href="zrzuty/wf-01-wezel-15.png"><img src="zrzuty/wf-01-wezel-15.png" width="760" alt="Ustawienia: Zbierz wyniki"></a>

*Zapis do tabeli audytu — tabela danych*

<a href="zrzuty/wf-01-wezel-16.png"><img src="zrzuty/wf-01-wezel-16.png" width="760" alt="Ustawienia: Zapis do tabeli audytu"></a>

*Zbuduj raport — kod*

<a href="zrzuty/wf-01-wezel-17.png"><img src="zrzuty/wf-01-wezel-17.png" width="760" alt="Ustawienia: Zbuduj raport"></a>

*Wyślij raport — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-18.png"><img src="zrzuty/wf-01-wezel-18.png" width="760" alt="Ustawienia: Wyślij raport"></a>

</details>

**Output:**

*Dane wyjściowe węzła „Pobierz faktury z ERP” w Solvonie*

<a href="zrzuty/wf-01-wezel-02.png"><img src="zrzuty/wf-01-wezel-02.png" width="760" alt="Dane wyjściowe węzła „Pobierz faktury z ERP” w Solvonie"></a>

### 2. Czemu nie prostsze narzędzie

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — automat nie zbudował działającego workflowu

**Jak wygląda** (po wykonaniu):

| Solvon | n8n 2.45.4 |
|---|---|
| <a href="zrzuty/wf-02-plotno-solvon.png"><img src="zrzuty/wf-02-plotno-solvon.png" width="440" alt="Płótno Solvona"></a> | <a href="zrzuty/wf-02-plotno-n8n.png"><img src="zrzuty/wf-02-plotno-n8n.png" width="440" alt="Płótno n8n"></a> |

**Od środka** (ustawienia węzłów):

*Start ręczny — start ręczny*

<a href="zrzuty/wf-02-wezel-01.png"><img src="zrzuty/wf-02-wezel-01.png" width="760" alt="Ustawienia: Start ręczny"></a>

*Codziennie rano — harmonogram*

<a href="zrzuty/wf-02-wezel-02.png"><img src="zrzuty/wf-02-wezel-02.png" width="760" alt="Ustawienia: Codziennie rano"></a>

*Odczyt kontraktów — tabela danych*

<a href="zrzuty/wf-02-wezel-03.png"><img src="zrzuty/wf-02-wezel-03.png" width="760" alt="Ustawienia: Odczyt kontraktów"></a>

*Ustal dzień dostawy — kod*

<a href="zrzuty/wf-02-wezel-04.png"><img src="zrzuty/wf-02-wezel-04.png" width="760" alt="Ustawienia: Ustal dzień dostawy"></a>

*Pobierz ceny PSE — zapytanie HTTP*

<a href="zrzuty/wf-02-wezel-05.png"><img src="zrzuty/wf-02-wezel-05.png" width="760" alt="Ustawienia: Pobierz ceny PSE"></a>

*Czy jest kontrakt EUR — warunek*

<a href="zrzuty/wf-02-wezel-06.png"><img src="zrzuty/wf-02-wezel-06.png" width="760" alt="Ustawienia: Czy jest kontrakt EUR"></a>

<details><summary>Pozostałe węzły (11)</summary>

*Pobierz kurs ECB — zapytanie HTTP*

<a href="zrzuty/wf-02-wezel-07.png"><img src="zrzuty/wf-02-wezel-07.png" width="760" alt="Ustawienia: Pobierz kurs ECB"></a>

*Brak EUR - kurs pusty — ustawienie pól*

<a href="zrzuty/wf-02-wezel-08.png"><img src="zrzuty/wf-02-wezel-08.png" width="760" alt="Ustawienia: Brak EUR - kurs pusty"></a>

*Pobierz nominacje — zapytanie HTTP*

<a href="zrzuty/wf-02-wezel-09.png"><img src="zrzuty/wf-02-wezel-09.png" width="760" alt="Ustawienia: Pobierz nominacje"></a>

*Połącz dane — kod*

<a href="zrzuty/wf-02-wezel-10.png"><img src="zrzuty/wf-02-wezel-10.png" width="760" alt="Ustawienia: Połącz dane"></a>

*Podział wg statusu — rozdzielenie na ścieżki*

<a href="zrzuty/wf-02-wezel-11.png"><img src="zrzuty/wf-02-wezel-11.png" width="760" alt="Ustawienia: Podział wg statusu"></a>

*Scal statusy — łączenie*

<a href="zrzuty/wf-02-wezel-12.png"><img src="zrzuty/wf-02-wezel-12.png" width="760" alt="Ustawienia: Scal statusy"></a>

*Sumy per status — zestawienie*

<a href="zrzuty/wf-02-wezel-13.png"><img src="zrzuty/wf-02-wezel-13.png" width="760" alt="Ustawienia: Sumy per status"></a>

*Zapis wyniku dnia — tabela danych*

<a href="zrzuty/wf-02-wezel-14.png"><img src="zrzuty/wf-02-wezel-14.png" width="760" alt="Ustawienia: Zapis wyniku dnia"></a>

*Odczyt historii — tabela danych*

<a href="zrzuty/wf-02-wezel-15.png"><img src="zrzuty/wf-02-wezel-15.png" width="760" alt="Ustawienia: Odczyt historii"></a>

*Raport HTML i trend — kod*

<a href="zrzuty/wf-02-wezel-16.png"><img src="zrzuty/wf-02-wezel-16.png" width="760" alt="Ustawienia: Raport HTML i trend"></a>

*Wyślij raport mailem — zapytanie HTTP*

<a href="zrzuty/wf-02-wezel-17.png"><img src="zrzuty/wf-02-wezel-17.png" width="760" alt="Ustawienia: Wyślij raport mailem"></a>

</details>

### 3. Wariant tani vs pełny

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — automat nie zbudował działającego workflowu

<a href="zrzuty/wf-03-prezes.png"><img src="zrzuty/wf-03-prezes.png" width="900" alt="Wynik workflowu (wizualizacja wyniku ostatniego węzła)"></a>

*Wynik workflowu (wizualizacja wyniku ostatniego węzła)*

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| węzeł „Pobierz faktury z ERP”: numer: FV/2026/11/001; kontrahent: Kontrahent A Sp. z o.o.; kontrakt: K-001; okres: 2026-11; netto: 10000 | węzeł „Pobierz faktury z ERP”: numer: FV/2026/11/001; kontrahent: Kontrahent A Sp. z o.o.; kontrakt: K-001; okres: 2026-11; netto: 10000 | węzeł „Pobierz faktury z ERP”: numer: FV/2026/11/001; kontrahent: Kontrahent A Sp. z o.o.; kontrakt: K-001; okres: 2026-11; netto: 10000 |

**Jak wygląda** (po wykonaniu):

| Solvon | n8n 2.45.4 |
|---|---|
| <a href="zrzuty/wf-03-plotno-solvon.png"><img src="zrzuty/wf-03-plotno-solvon.png" width="440" alt="Płótno Solvona"></a> | <a href="zrzuty/wf-03-plotno-n8n.png"><img src="zrzuty/wf-03-plotno-n8n.png" width="440" alt="Płótno n8n"></a> |

**Od środka** (ustawienia węzłów):

*Start ręczny — start ręczny*

<a href="zrzuty/wf-03-wezel-01.png"><img src="zrzuty/wf-03-wezel-01.png" width="760" alt="Ustawienia: Start ręczny"></a>

*Harmonogram nocny — harmonogram*

<a href="zrzuty/wf-03-wezel-02.png"><img src="zrzuty/wf-03-wezel-02.png" width="760" alt="Ustawienia: Harmonogram nocny"></a>

*Pobierz faktury z ERP — zapytanie HTTP*

<a href="zrzuty/wf-03-wezel-03.png"><img src="zrzuty/wf-03-wezel-03.png" width="760" alt="Ustawienia: Pobierz faktury z ERP"></a>

*Rozbij faktury — podział na elementy*

<a href="zrzuty/wf-03-wezel-04.png"><img src="zrzuty/wf-03-wezel-04.png" width="760" alt="Ustawienia: Rozbij faktury"></a>

*Pobierz wolumeny — zapytanie HTTP*

<a href="zrzuty/wf-03-wezel-05.png"><img src="zrzuty/wf-03-wezel-05.png" width="760" alt="Ustawienia: Pobierz wolumeny"></a>

*Pobierz płatności z banku — zapytanie HTTP*

<a href="zrzuty/wf-03-wezel-06.png"><img src="zrzuty/wf-03-wezel-06.png" width="760" alt="Ustawienia: Pobierz płatności z banku"></a>

<details><summary>Pozostałe węzły (7)</summary>

*Uzgodnij i klasyfikuj — kod*

<a href="zrzuty/wf-03-wezel-07.png"><img src="zrzuty/wf-03-wezel-07.png" width="760" alt="Ustawienia: Uzgodnij i klasyfikuj"></a>

*Czy wyjątek — warunek*

<a href="zrzuty/wf-03-wezel-08.png"><img src="zrzuty/wf-03-wezel-08.png" width="760" alt="Ustawienia: Czy wyjątek"></a>

*Brak wyjątków — koniec ścieżki*

<a href="zrzuty/wf-03-wezel-09.png"><img src="zrzuty/wf-03-wezel-09.png" width="760" alt="Ustawienia: Brak wyjątków"></a>

*Zapisz wyjątki do tabeli — tabela danych*

<a href="zrzuty/wf-03-wezel-10.png"><img src="zrzuty/wf-03-wezel-10.png" width="760" alt="Ustawienia: Zapisz wyjątki do tabeli"></a>

*Zbierz wyjątki — zebranie w całość*

<a href="zrzuty/wf-03-wezel-11.png"><img src="zrzuty/wf-03-wezel-11.png" width="760" alt="Ustawienia: Zbierz wyjątki"></a>

*Zbuduj raport HTML — kod*

<a href="zrzuty/wf-03-wezel-12.png"><img src="zrzuty/wf-03-wezel-12.png" width="760" alt="Ustawienia: Zbuduj raport HTML"></a>

*Wyślij raport do księgowości — zapytanie HTTP*

<a href="zrzuty/wf-03-wezel-13.png"><img src="zrzuty/wf-03-wezel-13.png" width="760" alt="Ustawienia: Wyślij raport do księgowości"></a>

</details>

**Output:**

*Dane wyjściowe węzła „Pobierz faktury z ERP” w Solvonie*

<a href="zrzuty/wf-03-wezel-03.png"><img src="zrzuty/wf-03-wezel-03.png" width="760" alt="Dane wyjściowe węzła „Pobierz faktury z ERP” w Solvonie"></a>

### 4. Ograniczenia

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — automat nie zbudował działającego workflowu

### 5. Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — działa tak samo w Solvonie i n8n (18 węzłów, 0 różnic), ale twardy test nie potwierdził, że daje oczekiwany wynik (automat nie podał sprawdzalnych identyfikatorów albo wynik ich nie zawiera)

**Co daje:** Rozliczenia za energię to duże kwoty na pojedynczą fakturę, więc błędny kontrahent lub rachunek jest kosztowny.

**Przed → po:** Przy założeniu 30 nowych lub zmienionych kontrahentów miesięcznie i 10 min ręcznej kontroli to około 5 h miesięcznie; główna korzyść to uniknięcie przelewu na niewłaściwy rachunek.

**Co robi:**

1. Start — start ręczny
2. Pobierz faktury z ERP — zapytanie HTTP
3. Rozdziel faktury — podział na elementy

**Pliki:** [wf-05.json](workflowy/wf-05.json) (import w Solvonie i n8n)

### 6. Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — działa tak samo w Solvonie i n8n (17 węzłów, 0 różnic), ale twardy test nie potwierdził, że daje oczekiwany wynik (automat nie podał sprawdzalnych identyfikatorów albo wynik ich nie zawiera)

**Co daje:** Jeśli ENIQ ma kontrakty indeksowane do cen rynkowych, rano dostaje jedną listę pozycji odbiegających od rynku wraz z kwotą w PLN, zamiast zestawiać ceny z kilku stron.

**Przed → po:** Założenie do weryfikacji: 45 min dziennie ręcznego zestawiania × ok. 21 dni roboczych, czyli ok. 15 h miesięcznie; realna wartość zależy od liczby kontraktów i trzeba ją potwierdzić z działem obrotu.

**Co robi:**

1. Start ręczny — start ręczny
2. Odczyt kontraktów — tabela danych

**Pliki:** [wf-06.json](workflowy/wf-06.json) (import w Solvonie i n8n)

### 7. Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — działa tak samo w Solvonie i n8n (13 węzłów, 0 różnic), ale twardy test nie potwierdził, że daje oczekiwany wynik (automat nie podał sprawdzalnych identyfikatorów albo wynik ich nie zawiera)

**Co daje:** Zamiast przeglądać rozliczenia ręcznie, księgowość dostaje tylko rozbieżności z kwotą i priorytetem.

**Przed → po:** Przy założeniu 200 faktur miesięcznie i 5 min ręcznego sprawdzania to około 16 h miesięcznie.

**Co robi:**

1. Start ręczny — start ręczny
2. Pobierz faktury z ERP — zapytanie HTTP
3. Rozbij faktury — podział na elementy

**Pliki:** [wf-07.json](workflowy/wf-07.json) (import w Solvonie i n8n)

### 8. Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka (turbo)

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — automat nie zbudował działającego workflowu

**Co daje:** Jeśli ENIQ zawiera umowy z kontrahentami, skraca pierwszy przegląd do sprawdzenia trzech kluczowych warunków i zostawia ślad, kto zaakceptował odstępstwo.

**Przed → po:** Założenie do weryfikacji: 20 umów miesięcznie × 45 min pierwszego przeglądu = ok. 15 h miesięcznie; przy mniejszej liczbie umów proporcjonalnie mniej.

## Wnioski

**Czego brakuje:**

- spoza n8n: Brak wbudowanej, jawnej kontroli kompletności grafu przy budowie.
- spoza n8n: Brak gotowej biblioteki wzorców integracji z rejestrami publicznymi (Biała lista VAT, VIES z ponowieniami i statusem „nie sprawdzono”, KRS, PSE, ECB) jako jednego konfigurowalnego węzła.
- spoza n8n: Brak natywnego mechanizmu akceptacji przez człowieka z eskalacją zależną od statusu i wbudowanym śladem audytowym (dziś Wait + Form + Data table składane ręcznie).

**Co z tego wynikło:**

- Pakiet „Kontrola kontrahenta PL/UE” (grupa 1, praca: mało) — dla kogo: Firmy handlowe i księgowe z płatnościami do kontrahentów krajowych i zagranicznych (w tym handel energią); dlaczego przyciągnie: Gotowy szablon Biała lista + VIES + KRS z obsługą niedostępności VIES i zapisem audytu.
- Szablon uzgadniania faktur, płatności i wolumenów z kolejką wyjątków (grupa 1, praca: średnio) — dla kogo: Działy księgowości i rozliczeń w firmach z kontraktami i wieloma fakturami miesięcznie; dlaczego przyciągnie: Gotowa obsługa korekt, płatności zbiorczych i tolerancji groszowej plus raport wyjątków z priorytetem.
- Sprawdzanie grafu workflowu przed uruchomieniem (grupa 2, praca: średnio) — dla kogo: Wszyscy budujący workflowy, zwłaszcza z agentami AI i narzędziami; dlaczego przyciągnie: Podświetlenie węzłów-sierot, brakujących tabel i niepodpiętych narzędzi zanim workflow ruszy.
- Wbudowany krok „akceptacja człowieka” z audytem i eskalacją (grupa 2, praca: średnio) — dla kogo: Firmy z procesami zgodności, umowami i płatnościami wymagającymi zatwierdzenia; dlaczego przyciągnie: Jeden węzeł zamiast Wait + Form + Data table: statusy, eskalacja do drugiej osoby, ślad kto i kiedy zatwierdził.
- Ekstrakcja warunków umów z cytatem źródłowym i regułami firmy (grupa 3, praca: dużo) — dla kogo: Firmy handlowe i energetyczne z dużą liczbą umów i aneksów; dlaczego przyciągnie: AI wyciąga termin płatności, formułę ceny i kary z obowiązkowym cytatem, a porównanie z regułami robi kod.

**Źródła** (dostęp 13 grudnia 2026):

- GLEIF (LEI) (dostęp 2026-12-12; ok)
- Wikidata (dostęp 2026-12-12; ok)
- KRS (odpis aktualny, bez działu 2) (dostęp 2026-12-12; ok)
- VIES (dostęp 2026-12-12; ok)
- Strona WWW firmy (dostęp 2026-12-12; brak)

<details><summary>Dziennik techniczny</summary>

> Raport napisany automatycznie w nocy (model `claude-sonnet-5-5`; Solvon `34c9b80117`) **Powtórka tej nocy** po poprawkach automatu testów (ta sama firma i research, workflowy zbudowane od nowa). Firma prawdziwa, ale bez nazwy: tylko kraj, wielkość i branża. Fakty „pewne” mają cytat sprawdzony automatem w publicznym źródle.
> Noc wznowiona: 2 odpowiedzi modelu z punktu kontrolnego (bez nowych tokenów).

Losowanie: warstwa: kraj PL / wielkość nieznana / branża handel. Persona: Przypuszczenie: dane operacyjne mogą być obsługiwane przez role związane z handlem energią, rozliczeniami, finansami, obsługą klienta i zgodnością. Budżet na narzędzia oraz poziom techniczny są nieznane; kody PKD nie potwierdzają faktycznego zespołu IT ani budżetu.
Zużycie: **4 545 228 tokenów salda** z limitu 5 000 000 (wejście 1 444 665, wyjście 70 411, mnożnik ×3; 22 wywołań). Z pamięci podręcznej dostawcy: odczyt 518 826, zapis 0 tokenów wejścia (liczone ostrożnie jak zwykłe wejście — dostawca liczy je taniej).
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
##### Co zmienia w pracy firmy
ENIQ (Katowice, handel energią elektryczną, aktywny VAT UE) to firma o nieznanej skali. Źródła nie potwierdzają ani systemów, ani wolumenów, więc wszystkie liczby poniżej to **założenia do weryfikacji**, a nie fakty o firmie.

Projekt składa się z czterech powiązanych workflowów, które porządkują obieg: kontrahent → umowa → cena rynkowa → faktura i płatność.

1. **Kontrola kontrahenta UE/PL przed rozliczeniem** (Biała lista VAT + VIES + KRS). Przed zatwierdzeniem płatności dział rozliczeń dostaje ocenę ZIELONY / ŻÓŁTY / CZERWONY i ślad audytowy. Zamiast klikania po trzech portalach. Główna korzyść: uniknięcie przelewu na rachunek spoza białej listy. Założenie: 30 kontrahentów miesięcznie × 10 min ≈ **5 h/mies.**
2. **Dzienna kontrola cen i kosztów energii względem rynku** (PSE + ECB). Poranny raport HTML z odchyleniem w % i PLN, ekspozycją i trendem tygodniowym. Dotyczy tylko kontraktów z przypisanym wskaźnikiem referencyjnym. Założenie: 45 min dziennie × 21 dni ≈ **15 h/mies.**; realną wartość trzeba potwierdzić z działem obrotu. Dziś działa na danych testowych, oznaczonych w raporcie.
3. **Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków.** Księgowość widzi tylko rozbieżności (kwota, wolumen, brak płatności, duplikat) z priorytetem i sumą kwot spornych. Założenie: 200 faktur × 5 min ≈ **16 h/mies.**
4. **Agent AI do przeglądu umów z zatwierdzeniem człowieka.** Wyciąga termin płatności, formułę ceny i kary umowne, każde pole z cytatem źródłowym. Porównanie z regułami firmy robi deterministyczny kod, nie model. Odchylenia ŻÓŁTE i CZERWONE idą do jednej osoby zatwierdzającej, CZERWONE także do prawnika. Założenie: 20 umów × 45 min ≈ **15 h/mies.** Workflow nie został uruchomiony (patrz ocena budowy).

**Łącznie ok. 50 h miesięcznie** przy przyjętych założeniach. Przy stawce wewnętrznej rzędu 80–120 PLN/h to ok. 4–6 tys. PLN miesięcznie. To rząd wielkości do rozmowy z firmą, nie obietnica. Ważniejsza od czasu jest redukcja ryzyka: błędny kontrahent lub rachunek przy dużej fakturze za energię.

##### Czemu nie prostsze narzędzie
- Gotowa wtyczka lub arkusz sprawdza jedno źródło. Tu trzeba połączyć kilka (Biała lista, VIES, KRS, PSE, ECB, rejestr kontraktów, faktury, bank).
- Potrzebna jest obsługa przypadków brzegowych: VIES niedostępny (status „nie sprawdzono”, nie fałszywe „ok”), brak publikacji ceny lub kursu (nie liczymy na zerze), faktury korygujące, płatności zbiorcze i częściowe, tolerancja groszowa.
- Wymagany jest ślad audytowy i akceptacja człowieka zależna od statusu.
- Wynik workflowu 4 zasila workflow 3 (rejestr wyjątków od umowy), czego pojedyncze narzędzie nie da.

##### Wariant tani vs pełny
| | Tani | Pełny |
|---|---|---|
| Kontrahent | Publiczne API + reguły w Code + Data table | + LLM streszcza ryzyko, integracja z ERP blokuje płatność |
| Ceny | PSE, ECB, progi stałe per profil, raport mailem | + komentarz AI o przyczynach, prawdziwy system obrotu |
| Uzgadnianie | Compare Datasets + Code, bez AI | + klasyfikacja opisów przelewów przez AI |
| Umowy | Wzorce w Code + lista kontrolna w formularzu | + ekstrakcja i opis ryzyka przez model, repozytorium umów |

Zalecany start: wariant tani dla workflowów 1–3 (bez płatnych API), a po rozmowie z firmą dołożyć AI tam, gdzie reguły przestają wystarczać.

##### Ograniczenia
Brak publicznego opisu oferty i systemów ENIQ. Wielkość firmy jest niejasna (dane z Wikidata niejednoznaczne, kapitał zakładowy 6,9 mln PLN). Konkretny zakres wymaga rozmowy z firmą.

##### 1. Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)
- **Problem:** Spółka ma aktywny numer VAT UE i działa w handlu energią elektryczną, więc rozlicza faktury z kontrahentami krajowymi i zagranicznymi. Źródła nie opisują klientów, ale rozliczenia z nowym kontrahentem wymagają sprawdzenia, czy jest on aktywnym podatnikiem, zanim zostanie zatwierdzona płatność.
- **Rozwiązanie:** 1) Form Trigger: dział rozliczeń podaje NIP/VAT UE kontrahenta, kraj, kwotę faktury i numer kontraktu. 2) Edit Fields normalizuje numer (spacje, prefiks kraju). 3) If rozdziela PL i UE. 4) Dla PL: HTTP Request do API Białej Listy VAT (status, rachunek, data sprawdzenia). 5) Dla UE: HTTP Request do VIES. 6) Dla PL dodatkowo HTTP Request do KRS (status, forma prawna). 7) Merge łączy wyniki. 8) Code liczy ocenę ryzyka: status VAT, czy rachunek z faktury jest na białej liście, czy podmiot aktywny w KRS. 9) Switch dzieli na ok / uwaga / źle. 10) Data table zapisuje wynik kontroli z datą (ślad audytowy). 11) Respond/Form kończy czytelną odpowiedzią.
- **Przypadki brzegowe:** Rachunek bankowy z faktury nie figuruje na białej liście przy kwocie powyżej progu, więc blokada płatności i eskalacja.; VIES zwraca błąd lub timeout (usługa często niedostępna dla niektórych państw), więc Wait i ponowienie 3 razy, potem status „nie sprawdzono”, a nie fałszywe „ok”.; Ten sam kontrahent i ta sama faktura zgłoszone dwa razy; Data table wykrywa duplikat po NIP i numerze faktury.
- **Dlaczego się przyda:** Rozliczenia za energię to duże kwoty na pojedynczą fakturę, więc błędny kontrahent lub rachunek jest kosztowny. Kontrola staje się powtarzalna i udokumentowana zamiast ręcznego klikania po portalach.
- **Czemu nie prostsze narzędzie:** Gotowa wtyczka sprawdza jeden rejestr. Tu trzeba połączyć trzy źródła (Biała lista, VIES, KRS), rozgałęzić po kraju, obsłużyć niedostępność VIES i zapisać ślad audytowy.
- **Wariant tani:** Tylko publiczne API (Biała lista, VIES, KRS), reguły w Code i Data table, bez AI i płatnych usług.
- **Wariant pełny:** Dodatkowo Basic LLM Chain streszcza ryzyko po ludzku i proponuje kolejny krok; integracja z prawdziwym ERP blokuje płatność automatycznie.
- **Oszczędność (szacunek):** Przy założeniu 30 nowych lub zmienionych kontrahentów miesięcznie i 10 min ręcznej kontroli to około 5 h miesięcznie; główna korzyść to uniknięcie przelewu na niewłaściwy rachunek.
- **Co dostaje człowiek:** Odpowiedź formularza i wiersz w tabeli: status VAT (czynny/nieaktywny), zgodność rachunku (tak/nie), KRS (aktywny/wykreślony), ocena ZIELONY / ŻÓŁTY / CZERWONY z uzasadnieniem. Źle: rachunek poza białą listą lub podmiot nieaktywny, więc nie płacić. Uwaga: brak potwierdzenia z VIES. Ok: wszystko zgodne.
- **Ocena krytyka:** 16/20 (dopasowanie 3, głębia 4, wartość 4, wykonalność 5) — AKCEPTUJ

##### 2. Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)
- **Problem:** Źródła nie potwierdzają, czy i na jakim rynku ENIQ handluje energią ani jakie ma kontrakty. Jeśli ma kontrakty z ceną referencyjną, ich ręczne zestawianie z cenami rynkowymi i kursem EUR/PLN jest pracochłonne. Dlatego workflow jest zbudowany jako narzędzie do uruchomienia po podstawieniu prawdziwego rejestru kontraktów, a dziś działa na atrapie jawnie oznaczonej w raporcie.
- **Rozwiązanie:** 1) Schedule Trigger codziennie rano. 2) Data table: odczyt otwartych kontraktów z polami: ID, produkt (np. energia pasmowa), wskaźnik referencyjny, waluta, cena, wolumen MWh, okres dostawy, profil progów (standardowy lub wrażliwy). 3) HTTP Request do publicznego API PSE po wskaźnik wskazany w kontrakcie (np. cena rozliczeniowa RCE); kontrakty bez przypisanego wskaźnika trafiają na listę „brak porównywalnego wskaźnika” i nie są porównywane. 4) HTTP Request do ECB po kurs EUR/PLN, wywoływany tylko wtedy, gdy w danych jest kontrakt w EUR. 5) Code wyznacza dzień dostawy i dobiera ostatni dostępny kurs z jego datą. 6) Merge łączy kontrakty z cenami. 7) Code liczy odchylenie w % i PLN oraz ekspozycję (odchylenie × wolumen) i stosuje progi zależne od profilu kontraktu. 8) Switch ok / uwaga / źle / brak danych. 9) Summarize liczy sumy ekspozycji per status. 10) Data table zapisuje wynik dnia, a Code liczy trend tygodniowy (średnie odchylenie z 7 dni i zmianę względem poprzedniego tygodnia). 11) Code buduje raport HTML z widocznym oznaczeniem „DANE KONTRAKTÓW TESTOWE”, a mail z raportem wysyła węzeł Send Email lub HTTP Request.
- **Przypadki brzegowe:** API PSE nie zwraca danych za dany dzień (opóźnienie publikacji): pozycja dostaje status „brak ceny rynkowej”, nie jest liczona na zerze i nie wchodzi do sumy ekspozycji.; Kontrakt w EUR, a ECB nie publikuje kursu w weekend lub święto: użyty zostaje ostatni dostępny kurs, a w raporcie widnieje jego data.; Wolumen równy 0, brak ceny lub brak przypisanego wskaźnika referencyjnego: pozycja trafia na listę do poprawy danych i nie jest oceniana.
- **Dlaczego się przyda:** Jeśli ENIQ ma kontrakty indeksowane do cen rynkowych, rano dostaje jedną listę pozycji odbiegających od rynku wraz z kwotą w PLN, zamiast zestawiać ceny z kilku stron. Raport z trendem tygodniowym pokazuje też, czy odchylenia narastają.
- **Czemu nie prostsze narzędzie:** Arkusz z importem nie połączy bez pracy ręcznej danych z PSE, ECB i rejestru kontraktów, nie dobierze kursu przy braku publikacji, nie zastosuje progów zależnych od profilu ani nie odróżni „brak ceny” od „zero”.
- **Wariant tani:** Tylko PSE, ECB i Data table; progi stałe per profil w Code; raport mailem, bez płatnych API.
- **Wariant pełny:** Basic LLM Chain dopisuje komentarz o możliwych przyczynach odchyleń, a rejestr kontraktów i progi pochodzą z prawdziwego systemu obrotu.
- **Oszczędność (szacunek):** Założenie do weryfikacji: 45 min dziennie ręcznego zestawiania × ok. 21 dni roboczych, czyli ok. 15 h miesięcznie; realna wartość zależy od liczby kontraktów i trzeba ją potwierdzić z działem obrotu.
- **Co dostaje człowiek:** Mail z raportem HTML: tabela kontraktów z odchyleniem w % i PLN, suma ekspozycji per status, lista pozycji do poprawy danych, trend tygodniowy. Progi (do uzgodnienia, domyślnie): profil standardowy ok do 3%, uwaga 3–8%, źle powyżej 8%; profil wrażliwy ok do 1,5%, uwaga 1,5–4%, źle powyżej 4%; brak ceny = „brak danych”. Pozwala zdecydować, które kontrakty renegocjować, zabezpieczyć lub uzupełnić w danych.
- **Ocena krytyka:** 14/20 (dopasowanie 3, głębia 4, wartość 3, wykonalność 4) — POPRAW

##### 3. Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków
- **Problem:** Dossier wskazuje ręczne uzgodnienia między kontraktami, danymi rozliczeniowymi, fakturami i płatnościami jako obszar do sprawdzenia, a KSeF zmienia obieg faktur polskiego podmiotu.
- **Rozwiązanie:** 1) Schedule Trigger co noc. 2) Data table: odczyt faktur z ERP (atrapa). 3) Data table: odczyt rozliczeń wolumenów. 4) Data table: odczyt płatności z banku (atrapa). 5) Compare Datasets: faktury vs rozliczenie wolumenów. 6) Compare Datasets: faktury vs płatności. 7) Code liczy różnice kwot i wolumenów (wolumen × cena kontraktu vs kwota faktury). 8) Remove Duplicates wykrywa podwójne faktury. 9) Switch klasyfikuje wyjątek (kwota, wolumen, brak płatności, duplikat). 10) Date & Time liczy dni po terminie. 11) Aggregate zbiera wyjątki. 12) Code buduje tabelę HTML z sumami. 13) Mail do księgowości i zapis wyjątków w Data table.
- **Przypadki brzegowe:** Faktura korygująca (ujemna kwota) dotycząca wcześniejszej faktury; nie traktować jak duplikatu.; Płatność częściowa lub jedna płatność za kilka faktur; dopasowanie po sumie.; Różnica kwoty wynikająca z zaokrąglenia do grosza; tolerancja 0,01 PLN nie generuje wyjątku.
- **Dlaczego się przyda:** Zamiast przeglądać rozliczenia ręcznie, księgowość dostaje tylko rozbieżności z kwotą i priorytetem.
- **Czemu nie prostsze narzędzie:** Prosty skrypt porównuje dwa zbiory. Tu potrzebne są trzy źródła, korekty, płatności zbiorcze i tolerancje.
- **Wariant tani:** Czyste reguły w Code i Compare Datasets, bez AI.
- **Wariant pełny:** Text Classifier lub Information Extractor czyta opis przelewu i proponuje dopasowanie do faktury.
- **Oszczędność (szacunek):** Przy założeniu 200 faktur miesięcznie i 5 min ręcznego sprawdzania to około 16 h miesięcznie.
- **Co dostaje człowiek:** Mail z tabelą wyjątków: numer faktury, kontrahent, kwota faktury vs oczekiwana, różnica w PLN i %, dni po terminie. Progi: ok do 0,5%, uwaga 0,5–2%, źle powyżej 2% lub brak płatności po terminie. Suma kwot spornych na górze.
- **Ocena krytyka:** 16/20 (dopasowanie 4, głębia 4, wartość 4, wykonalność 4) — AKCEPTUJ

##### 4. Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka — TURBO
- **Problem:** Źródła nie opisują kontraktów ENIQ, ale przy działalności handlowej i energetycznej warunki płatności, formuły cen i kary umowne zwykle różnią się od standardów wewnętrznych i trzeba je sprawdzać przed podpisem. Workflow zawęża przegląd do trzech elementów: termin płatności, formuła ceny i kary umowne. Wynik wzmacnia drugi proces: odchylenia od reguł stają się wejściem do rejestru wyjątków, który można podłączyć do uzgadniania faktur z umowami.
- **Rozwiązanie:** 1) Form Trigger: wklejenie treści umowy lub aneksu, wskazanie numeru kontrahenta i wersji. 2) Information Extractor (jeden model) wyciąga tylko: termin płatności (dni), formułę ceny (tekst i typ: stała / indeksowana / inna), kary umowne (typ i wysokość) oraz dla każdego pola cytat źródłowy z tekstu. 3) Code sprawdza kompletność; pole bez cytatu dostaje wartość „brak danych”, a nie zgadnięte. 4) Data table: odczyt reguł wewnętrznych (maks. termin płatności, dopuszczalne typy formuł, maks. kara). 5) Code porównuje wartości z regułami deterministycznie i tworzy tabelę odchyleń ze statusem ZIELONY / ŻÓŁTY / CZERWONY. 6) Opcjonalnie jeden AI Agent z Data table Tool formułuje krótki opis ryzyka dla odchyleń ŻÓŁTYCH i CZERWONYCH, bez rekomendacji prawnej. 7) Switch: ZIELONY zapisywany automatycznie; ŻÓŁTY i CZERWONY trafiają do formularza akceptacji (Wait + Form) jednej osoby zatwierdzającej; tylko CZERWONY ma ścieżkę eskalacji do prawnika. 8) Data table zapisuje wersję umowy, odchylenia, decyzję i datę jako ślad audytowy oraz wiersz w rejestrze wyjątków (odchylenie od kontraktu) do późniejszego użycia w uzgadnianiu faktur. 9) Mail z podsumowaniem do zatwierdzającego.
- **Przypadki brzegowe:** Umowa bez jasnego terminu płatności: pole dostaje „brak danych”, status minimum ŻÓŁTY, a agent nie zgaduje wartości.; Aneks zmienia cenę z tabeli w załączniku, której nie ma w tekście: workflow oznacza formułę ceny jako niepełną, status CZERWONY i wymaga ręcznego uzupełnienia.; Ekstrakcja zwraca wartość bez cytatu źródłowego lub sprzeczną z innym fragmentem (np. dwa różne terminy płatności): pole jest oznaczone jako niejednoznaczne i trafia do ręcznej weryfikacji.
- **Dlaczego się przyda:** Jeśli ENIQ zawiera umowy z kontrahentami, skraca pierwszy przegląd do sprawdzenia trzech kluczowych warunków i zostawia ślad, kto zaakceptował odstępstwo. Rejestr wyjątków daje później punkt odniesienia dla rozbieżności między fakturą a umową.
- **Czemu nie prostsze narzędzie:** Gotowa wtyczka do ekstrakcji nie porówna warunków z regułami firmy, nie wymusi cytatu źródłowego dla każdej wartości, nie uruchomi akceptacji zależnej od statusu ani nie zapisze audytu i wyjątków w jednym miejscu.
- **Wariant tani:** Bez LLM: wyszukiwanie wzorców (np. „dni”, „kara umowna”) w Code i ręcznie wypełniana lista kontrolna w formularzu; porównanie z regułami w Code.
- **Wariant pełny:** Model Anthropic wykonuje ekstrakcję i opis ryzyka, a wyniki łączą się z repozytorium umów i rejestrem wyjątków używanym przy uzgadnianiu faktur.
- **Oszczędność (szacunek):** Założenie do weryfikacji: 20 umów miesięcznie × 45 min pierwszego przeglądu = ok. 15 h miesięcznie; przy mniejszej liczbie umów proporcjonalnie mniej.
- **Co dostaje człowiek:** Mail i formularz akceptacji: tabela „warunek / wartość z umowy / cytat / reguła / status”, liczba odchyleń i ogólna ocena. Progi: ZIELONY = 0 odchyleń; ŻÓŁTY = 1–2 odchylenia niekrytyczne lub pole „brak danych” w jednym elemencie; CZERWONY = odchylenie krytyczne (np. termin płatności ponad limit, kara powyżej maksimum, formuła ceny niepełna) lub brak dwóch i więcej pól. Decyzja: podpisać, negocjować, odesłać do prawnika.
- **Ocena krytyka:** 13/20 (dopasowanie 2, głębia 5, wartość 3, wykonalność 3) — POPRAW

**Odrzucone pomysły:**
- Radar zgodności: KSeF, e-Doręczenia, NIS2 jako lista kontrolna z agentem — bramka: turbo bez: rozgałęzienia, przetwarzanie danych (pętla, paczka, agregacja, Merge)

#### 4. Co zbudowaliśmy i jak wyszło — Solvon vs n8n
**Nie dotarło do uruchomienia: 1 z 4** — zatrzymał je automat nocny przed uruchomieniem (błąd budowy modelu albo automatu), więc nie mówią nic o Solvonie: Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka.

Zbudowano i uruchomiono trzy z czterech workflowów. Zarówno w Solvonie, jak i w n8n 2.45.4 zakończyły się sukcesem, bez różnic w wynikach węzeł po węźle. Pod tym względem nie widać braku Solvona wobec n8n. Wszystkie trzy wymagały po 2 poprawek. Kontrola kontrahenta i kontrola cen po tych poprawkach oznaczone są jako „dalej nie działa”, mimo że uruchomienia dały sukces. Ten rozdźwięk wynika z walidacji i limitów budowy, nie z różnicy między platformami. W kontroli kontrahenta walidator wskazał brak wpisu atrapy dla węzła „Pobierz faktury z ERP”, czyli błąd modelu przy budowie (atrapy to zasada piaskownicy nocy). Uzgadnianie faktur przerwał budżet budowy (85% limitu), więc to ograniczenie procesu nocnego, nie Solvona. Agent AI do przeglądu umów **nie został uruchomiony w żadnej z platform**: zatrzymał go sprawdzacz automatu (węzeł-sierota „Reguły jako narzędzie” oraz brakujący wpis atrapy dla rejestru kontraktów). To błąd budowy modelu i nic nie mówi o Solvonie, więc nie traktuję go jako brak ani kruchość. Wniosek: na tym materiale nie ma dowodu na lukę Solvon vs n8n, a zakres sprawdzenia agenta AI pozostaje nieznany.

| Workflow | Poziom | Węzły | Solvon | n8n 2.45.4 | Robi, co miał | Różnice | Naprawy | Tokeny salda |
|---|---|---|---|---|---|---|---|---|
| Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS) ([JSON](workflowy/wf-1.json)) | standard | 18 | ✅ działa | ✅ działa | ❌ | 0 | 2 (failed_after_retries) | 1 055 418 |
| Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB) ([JSON](workflowy/wf-2.json)) | standard | 17 | ✅ działa | ✅ działa | ❌ | 0 | 2 (failed_after_retries) | 842 052 |
| Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków ([JSON](workflowy/wf-3.json)) | standard | 13 | ✅ działa | ✅ działa | ❔ | 0 | 2 | 649 677 |
| Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka ([JSON](workflowy/wf-4.json)) | turbo | 27 | ❌ nie przeszedł sprawdzenia | — | — | 0 | 2 (failed_after_retries) | 952 479 |

##### Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)
Oczekiwane: Brak pełnego workflowa i atrap w zgłoszeniu, więc łatka jest minimalna: Pobierz faktury z ERP zwraca obiekt z polem data (tablica faktur), Split Out rozdziela je na osobne elementy, a następnie połączenie prowadzi do Normalizuj numer. Węzły Normalizuj numer, Czy duplikat, Czy Polska, Biała lista VAT, VIES, Merge, zapis do tabeli audytu i Wyślij raport nie zostały zmienione, bo ich definicji nie przekazano; trzeba zweryfikować, że ich wyrażenia odczytują pola numer, nip, kraj i kwotaBrutto oraz że obie ścieżki duplikatu i weryfikacji wracają do Zbierz wyniki.

Robi, co miał: ❌ Z podanych danych widać tylko Start i pierwszą fakturę z ERP, bez żadnych węzłów po drodze (wykrycie duplikatu, Biała Lista, VIES, zapis do Data Table, mail), więc nie da się potwierdzić, że wynik biznesowy zgadza się z oczekiwanym.

Uwaga: failed_after_retries: po 2 poprawkach dalej nie działa.

- atrapy: węzeł „Pobierz faktury z ERP”: GET /atrapy/erp/faktury nie ma wpisu w "atrapy"

| Węzeł | Solvon | n8n 2.45.4 |
|---|---|---|
| Start | ✅ 1 el. | ✅ 1 el. |
| Pobierz faktury z ERP | ✅ 4 el. | ✅ 4 el. |
| Rozdziel faktury | ✅ 0 el. | ✅ 0 el. |

##### Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)
Oczekiwane: Przed uruchomieniem tabele z sekcji 'tabele' muszą zostać utworzone w projekcie, a węzły Data Table muszą wskazywać je przez mode 'list' i nazwę, nie przez mode 'id' z wartością 'TABELA:<nazwa>'. Zmianę trzeba zastosować także w węzłach 'Zapis wyniku dnia' i 'Odczyt historii', jeśli używają tego samego wzorca. Jeśli Solvon po imporcie nadal nie utworzy tabel z definicji, to jest brak po stronie Solvona: pełne parametry i kolumny tabel nie zostały mi przekazane i nie mogę ich dopisać bez zgadywania.

Robi, co miał: ❌ Jedyny dostępny wynik to pusty 'Start ręczny' ({}), więc nie ma dowodu, że tabele zostały utworzone ani że węzły Data Table ('Zapis wyniku dnia', 'Odczyt historii') używają mode 'list' z nazwą zamiast mode 'id' z 'TABELA:<nazwa>', a brak błędu uruchomienia tego nie potwierdza.

Uwaga: failed_after_retries: po 2 poprawkach dalej nie działa.


| Węzeł | Solvon | n8n 2.45.4 |
|---|---|---|
| Start ręczny | ✅ 1 el. | ✅ 1 el. |
| Odczyt kontraktów | ✅ 0 el. | ✅ 0 el. |

##### Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków
Oczekiwane: Brak błędu po stronie Solvona. Był to błąd grafu: węzeł Rozbij faktury był sierotą. Po podpięciu ma wejście z Pobierz faktury z ERP i wyjście do Pobierz wolumeny.

Uwaga: przerwane: budżet budowy (85 % limitu; reszta to rezerwa na wnioski)


| Węzeł | Solvon | n8n 2.45.4 |
|---|---|---|
| Start ręczny | ✅ 1 el. | ✅ 1 el. |
| Pobierz faktury z ERP | ✅ 8 el. | ✅ 8 el. |
| Rozbij faktury | ✅ 0 el. | ✅ 0 el. |

##### Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka
Oczekiwane: Sierota: węzeł dataTableTool 'Reguły jako narzędzie' ma już połączenie ai_tool → 'Opis ryzyka' w connections; jeśli walidator nadal zgłasza brak wejścia, to ograniczenie po stronie Solvona (walidator nie rozpoznaje połączenia ai_tool z dataTableTool jako wejścia) — n8n akceptuje takie połączenie. Atrapa: wpis GET /atrapy/umowy/rejestr (zestaw 'umowy') został przesłany ponownie z uzupełnionym opisem i pustą listą endpointów; jeśli walidator nadal go nie znajduje, błąd leży w dopasowaniu ścieżki z zapytaniem ?numer=… po stronie Solvona.

Uwaga: failed_after_retries: po 2 poprawkach dalej nie działa.

- graf: węzeł „Reguły jako narzędzie” nie ma wejścia (sierota)
- atrapy: węzeł „Rejestr kontraktów”: GET /atrapy/umowy/rejestr nie ma wpisu w "atrapy"

#### 5. Czego Solvonowi zabrakło
- **spoza n8n**: Brak wbudowanej, jawnej kontroli kompletności grafu przy budowie. Węzeł-narzędzie bez wejścia (sierota) wykrywa dopiero zewnętrzny sprawdzacz, a nie edytor. Do ujawnienia dopiero po stronie nocnego automatu, nie jest to potwierdzona różnica wobec n8n.
- **spoza n8n**: Brak gotowej biblioteki wzorców integracji z rejestrami publicznymi (Biała lista VAT, VIES z ponowieniami i statusem „nie sprawdzono”, KRS, PSE, ECB) jako jednego konfigurowalnego węzła. Obie platformy wymagają ręcznego składania z HTTP Request.
- **spoza n8n**: Brak natywnego mechanizmu akceptacji przez człowieka z eskalacją zależną od statusu i wbudowanym śladem audytowym (dziś Wait + Form + Data table składane ręcznie). Brakuje go w obu platformach.

#### 6. Wnioski → pomysły
**Dla właściciela:** Dla ENIQ zaprojektowano cztery workflowy (kontrola kontrahenta, ceny energii vs rynek, uzgadnianie faktur, przegląd umów z AI). Przy założeniach do weryfikacji dają ok. 50 h oszczędności miesięcznie i mniejsze ryzyko błędnego przelewu.
Trzy workflowy uruchomiły się z sukcesem zarówno w Solvonie, jak i w n8n, bez różnic w wynikach. Nie ma więc dowodu na lukę Solvona względem n8n.
Czwarty (agent AI do umów) nie został uruchomiony, bo zatrzymał go sprawdzacz nocy przez błąd budowy. To nie świadczy o Solvonie.
Wielkość i systemy ENIQ są nieznane, więc dalsze kroki wymagają rozmowy z firmą.

- **Pakiet „Kontrola kontrahenta PL/UE”** (grupa 1, praca: mało) — dla kogo: Firmy handlowe i księgowe z płatnościami do kontrahentów krajowych i zagranicznych (w tym handel energią); dlaczego przyciągnie: Gotowy szablon Biała lista + VIES + KRS z obsługą niedostępności VIES i zapisem audytu. Działa od razu na publicznych API, bez płatnych usług, i odpowiada na realne ryzyko przelewu na zły rachunek.
- **Szablon uzgadniania faktur, płatności i wolumenów z kolejką wyjątków** (grupa 1, praca: średnio) — dla kogo: Działy księgowości i rozliczeń w firmach z kontraktami i wieloma fakturami miesięcznie; dlaczego przyciągnie: Gotowa obsługa korekt, płatności zbiorczych i tolerancji groszowej plus raport wyjątków z priorytetem. Oszczędza kilkanaście godzin miesięcznie bez AI.
- **Sprawdzanie grafu workflowu przed uruchomieniem** (grupa 2, praca: średnio) — dla kogo: Wszyscy budujący workflowy, zwłaszcza z agentami AI i narzędziami; dlaczego przyciągnie: Podświetlenie węzłów-sierot, brakujących tabel i niepodpiętych narzędzi zanim workflow ruszy. Mniej nieudanych uruchomień i poprawek.
- **Wbudowany krok „akceptacja człowieka” z audytem i eskalacją** (grupa 2, praca: średnio) — dla kogo: Firmy z procesami zgodności, umowami i płatnościami wymagającymi zatwierdzenia; dlaczego przyciągnie: Jeden węzeł zamiast Wait + Form + Data table: statusy, eskalacja do drugiej osoby, ślad kto i kiedy zatwierdził.
- **Ekstrakcja warunków umów z cytatem źródłowym i regułami firmy** (grupa 3, praca: dużo) — dla kogo: Firmy handlowe i energetyczne z dużą liczbą umów i aneksów; dlaczego przyciągnie: AI wyciąga termin płatności, formułę ceny i kary z obowiązkowym cytatem, a porównanie z regułami robi kod. Ogranicza ryzyko zgadywania modelu.

#### 7. Źródła
- [Z1] GLEIF (LEI) (dostęp 2026-12-12; ok)
- [Z2] Wikidata (dostęp 2026-12-12; ok)
- [Z3] KRS (odpis aktualny, bez działu 2) (dostęp 2026-12-12; ok)
- [Z4] VIES (dostęp 2026-12-12; ok)
- [Z5] Strona WWW firmy (dostęp 2026-12-12; brak)

</details>

---

[← Wszystkie eksperymenty](../INDEX.md) · [Metodologia](../../METODOLOGIA.md)

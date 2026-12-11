# Firma A — usługi, Włochy, mała · nocny eksperyment 2026-12-11

## W pięciu zdaniach

- **Czego firma potrzebowała:** Najbardziej prawdopodobnym obszarem tarcia jest przekazywanie danych między sprzedażą, account managementem, strategią, kreacją, mediami, web developmentem i księgowością.
- **Co zbudowaliśmy:** z 4 zaprojektowanych workflowów w skali firmy zbudowaliśmy 2 — „Brief-to-Project z kontrolą kompletności” i „Cross-location Campaign Control Tower” (na resztę nie starczyło nocnego limitu tokenów).
- **Co działa:** 2 z 2 uruchamia się bez błędu w Solvonie i 2 z 2 w n8n 2.45.4, z takim samym wynikiem węzeł po węźle. Ale jeden z nich nie robi tego, co miał: „Brief-to-Project z kontrolą kompletności” — w wyniku zgubione dane („BR-UNKNOWN” w węźle „Zapisz audyt blokady”) (błąd w zbudowanym workflowie, ten sam w obu programach).
- **Czego Solvonowi zabrakło:** w zbudowanych workflowach niczego — wszystko, czego użyliśmy, działa tak jak w n8n.
- **Wniosek:** Solvon wykonuje te workflowy tak samo jak n8n, ale sama zgodność nie wystarcza — automat od teraz porównuje wynik z oczekiwanym i przy rozbieżności naprawia workflow łatką.

## Co zbudowaliśmy i jak to działa

### 1. Brief-to-Project z kontrolą kompletności — działa w Solvonie ✅ · w n8n ✅ · robi, co miał ❌

14 węzłów; zgodność z n8n: ✅ ten sam wynik węzeł po węźle.

**Nie robi, co miał:** w wyniku zgubione dane („BR-UNKNOWN” w węźle „Zapisz audyt blokady”).

*Miało wyjść:* Uruchomienie od Manual Trigger przetwarza trzy briefy testowe. BR-001 zostaje sklasyfikowany jako performance-social, otrzymuje kompletność 100%, trafia do briefy_wersje i przechodzi przez rejestrację 1800 sekund oszczędzonego czasu. BR-002 zostaje oznaczony jako możliwy duplikat istniejącego briefu BR-000, ma status „blokada danych”, zapisuje audyt z brakami approverRole, materialsReady i duplicateReview oraz generuje wiadomość eskalacyjną do roli account managementu; nie tworzy drugiej karty projektu. BR-003 zostaje skierowany do koordynacji wielousługowej, ponieważ łączy performance, produk

**Co robi** (węzły zbudowanego workflowa w kolejności wykonania):

1. Manual Trigger — start ręczny
2. Dane testowe briefów — kod
3. Podział briefów — podział na elementy
4. Ekstrakcja danych briefu — AI: wyciąganie danych
5. Walidacja i routing briefu — kod
6. Czy brief kompletny — warunek
7. Zapisz audyt blokady — tabela danych
8. Eskalacja do account managementu — zapytanie HTTP
9. Koniec ścieżki eskalacji — koniec ścieżki

**Wejście → wynik** (prawdziwe wykonanie w Solvonie, dane testowe):

*Wejście — węzeł „Dane testowe briefów”:*

| briefy |
|---|
| [{"briefId":"BR-001","tekst":"Klient Alfa. Kampania performance i s… |

*Wynik — węzeł „Zapisz audyt blokady”:*

| briefId | event | status | missingFields | duplicate |
|---|---|---|---|---|
| BR-UNKNOWN | brief_requires_review | blokada danych | client,projectName,services,deadline,approverRole,materialsReady,de… | false |
| BR-UNKNOWN | brief_requires_review | blokada danych | client,projectName,services,deadline,approverRole,materialsReady,de… | false |
| BR-UNKNOWN | brief_requires_review | blokada danych | client,projectName,services,deadline,approverRole,materialsReady,de… | false |

*Wysłany e-mail (skrzynka testowa Mailpit):*

![Wysłany e-mail](zrzuty/wf-1-mail.png)

| Solvon | n8n 2.45.4 |
|---|---|
| ![Płótno Solvona](zrzuty/wf-1-solvon.png) | ![Płótno n8n](zrzuty/wf-1-n8n.png) |

![Wykonanie w Solvonie](zrzuty/wf-1-wynik.png)

*Wykonanie w Solvonie — panel danych węzła „Zapisz audyt blokady”.*

### 2. Cross-location Campaign Control Tower (turbo) — działa w Solvonie ✅ · w n8n ✅ · robi, co miał ❔

26 węzłów; zgodność z n8n: ✅ ten sam wynik węzeł po węźle.

**Nie robi, co miał:** wynik inny niż oczekiwany.

*Miało wyjść:* Po uruchomieniu Manual Trigger atrapa zwróci trzy kampanie. Naprawiono niezgodny model Anthropic przez użycie wartości modelu obsługiwanej przez schemat Solvona, dodano wejścia grafowe do obu narzędzi AI oraz podłączono Model podsumowania do łańcucha podsumowania. Zamiast zabronionego w nocnych eksperymentach executeWorkflow zastosowano zapis do tabeli zatwierdzone_kampanie, zachowując etap aktualizacji zatwierdzonych rekordów bez uruchamiania subworkflowa. K-VER-001 powinna przejść jako gotowa albo do akceptacji zależnie od odpowiedzi agenta. K-MIL-002 zostanie oznaczona jako wymagająca popra

**Co robi** (węzły zbudowanego workflowa w kolejności wykonania):

1. Start ręczny — start ręczny
2. Pobierz aktywne kampanie — zapytanie HTTP
3. Rozdziel kampanie — podział na elementy
4. Pętla kampanii — pętla po porcjach
5. Normalizuj kampanię — ustawienie pól
6. Święta Włochy — zapytanie HTTP
7. Święta Emiraty — zapytanie HTTP
8. Prognoza Miasto 4 — zapytanie HTTP
9. Zbuduj kontekst kontroli — kod
10. Agent oceny kampanii — AI: agent
11. … i 1 kolejnych

**Wejście → wynik** (prawdziwe wykonanie w Solvonie, dane testowe):

*Wejście — węzeł „Pobierz aktywne kampanie”:*

| kampanie |
|---|
| [{"id":"K-VER-001","klient":"Cliente Alfa","lokalizacja":"Miasto 2","… |

*Wynik — węzeł „Agent oceny kampanii”:*

| output |
|---|
| {"state":"eskalacja=true; brak kampaniaId i lokalizacja — nie można… |

| Solvon | n8n 2.45.4 |
|---|---|
| ![Płótno Solvona](zrzuty/wf-2-solvon.png) | ![Płótno n8n](zrzuty/wf-2-n8n.png) |

![Wykonanie w Solvonie](zrzuty/wf-2-wynik.png)

*Wykonanie w Solvonie — panel danych węzła „Agent oceny kampanii”.*

## Pełny raport


> Raport napisany automatycznie w nocy (model `claude-sonnet-5-5`; Solvon `678bb1b976`). Firma prawdziwa, ale bez nazwy: tylko kraj, wielkość i branża. Fakty „pewne” mają cytat sprawdzony automatem w publicznym źródle.
> **Próba** (mały limit tokenów salda).
> ⚠️ **Noc przerwana:** limit tokenów salda na noc wyczerpany (Nocny limit tokenów salda wyczerpany (zużyte 596187 z 600000).). Raport jest częściowy.
> Noc wznowiona: 1 odpowiedzi modelu z punktu kontrolnego (bez nowych tokenów).

Losowanie: warstwa: kraj IT / wielkość mała / branża usługi. Persona: Najbardziej prawdopodobne role pracujące z danymi to strategia marketingowa, performance marketing, social media, web development, produkcja foto-wideo, account/project management oraz administracja i księgowość. Budżet na narzędzia jest prawdopodobnie umiarkowany, ale obejmuje wiele usług SaaS i platform reklamowych. Poziom techniczny zespołu prawdopodobnie jest wyższy niż w typowej małej firmie usługowej, ponieważ firma oferuje web development, performance marketing i konsulting AI. Są to przypuszczenia; źródła nie opisują konkretnych stanowisk, budżetów ani architektury IT.
Zużycie: **596 187 tokenów salda** z limitu 600 000 (wejście 157 591, wyjście 41 138, mnożnik ×3; 22 wywołań, 1 odmów limitu).
Dossier: 4 faktów z cytatem sprawdzonym w źródle.

### 1. Kim jest firma
Firma A jest aktywną spółką z ograniczoną odpowiedzialnością, utworzoną w 2017 r., a jej strona WWW opisuje realną agencję marketingu i komunikacji świadczącą usługi strategiczne, kreatywne, performance, webowe oraz AI [Z1][Z3]. Firma deklaruje ok. 35 profesjonalistów in-house i działalność w trzech lokalizacjach, co według definicji UE wskazuje na kategorię małej firmy, poniżej 50 pracowników [Z2][Z3].

- Firma A jest aktywną włoską spółką z siedzibą w Miasto 1, w prowincji Miasto 2. (cytatu nie ma w źródle — przypuszczenie) _(przypuszczenie; Z1)_
- Firma działa jako agencja marketingu i komunikacji, łącząca strategię, kreację, performance, produkcję treści, web development i doradztwo AI. _(pewne, cytat sprawdzony; Z3)_
- Firma deklaruje działalność w lokalizacjach Miasto 2, Miasto 3 i Miasto 4 oraz aktywność od 2017 roku. _(pewne, cytat sprawdzony; Z3)_
- Wikidata podaje ok. 35 pracowników, a strona firmy mówi o ponad 35 profesjonalistach in-house. _(pewne, cytat sprawdzony; Z2, Z3)_
- Na podstawie deklarowanej liczby pracowników firma prawdopodobnie należy do kategorii małych przedsiębiorstw, ale brak aktualnych danych finansowych i pełnego potwierdzenia metodologii liczenia personelu. _(przypuszczenie)_

**Skala:** Pracownicy: ok. 35 według Wikidata oraz ponad 35 profesjonalistów in-house według strony firmy [Z2][Z3]. Oddziały: Miasto 2, Miasto 3 i Miasto 4 [Z3]. Forma prawna: Società a Responsabilità Limitata; status aktywny; utworzenie: 2017 [Z1]. Grupa: brak zgłoszonej spółki dominującej najwyższego szczebla i 0 bezpośrednich spółek zależnych z LEI [Z1]. Przychody: brak danych w przekazanych źródłach.

_Mało informacji publicznych — dalsze punkty opierają się głównie na branży i regionie._

**Procesy:**
- Firma pozyskuje i obsługuje projekty marketingowe obejmujące strategię, branding, kampanie performance, social media, strony internetowe oraz produkcję foto-wideo. _(pewne, cytat sprawdzony; Z3)_
- Prawdopodobnym codziennym procesem jest przejście od briefu klienta przez analizę, koncepcję, produkcję, publikację i pomiar wyników. _(przypuszczenie)_
- Przy wielu klientach i trzech lokalizacjach prawdopodobna jest koordynacja zadań między zespołami strategicznymi, kreatywnymi, mediowymi i technicznymi. _(przypuszczenie)_
- Prawdopodobnie występuje obsługa akceptacji materiałów przez klientów, wersjonowania kreacji, terminów publikacji, budżetów kampanii i raportowania rezultatów. _(przypuszczenie)_
- Źródło prezentuje studia przypadków z sektorów sportowego, modowego, agrotechnicznego i motoryzacyjnego. (cytatu nie ma w źródle — przypuszczenie) _(przypuszczenie; Z3)_

**Systemy (przypuszczalne):**
- Prawdopodobnie firma korzysta z systemu CRM lub przynajmniej centralnego rejestru leadów, klientów, briefów i statusów projektów. _(przypuszczenie)_
- Prawdopodobne są narzędzia do zarządzania projektami, kalendarzem publikacji, akceptacją kreacji i współpracą zespołów. _(przypuszczenie)_
- Dla performance marketingu prawdopodobne są platformy reklamowe, analityka internetowa, systemy tagowania, dashboardy KPI i arkusze raportowe. _(przypuszczenie)_
- Dla web developmentu prawdopodobne są systemy CMS, repozytoria kodu, hosting, narzędzia analityczne i środowiska testowe. _(przypuszczenie)_
- Prawdopodobny jest włoski system księgowy obsługujący fakturowanie elektroniczne i wymianę dokumentów przez włoski system pośredniczący, ale źródła nie wskazują konkretnego dostawcy. _(przypuszczenie)_
- ERP, WMS i sklep internetowy nie wynikają ze źródeł; dla agencji usługowej WMS i własny sklep są prawdopodobnie nieistotne. _(przypuszczenie)_

**Co pewnie już mają zautomatyzowane:**
- Firma prawdopodobnie ma już automatyczne raportowanie części kampanii, podstawowe dashboardy wyników i cykliczne eksporty danych reklamowych, ponieważ oferuje performance marketing i mierzenie rezultatów. _(przypuszczenie)_
- Prawdopodobna jest automatyzacja publikacji treści w mediach społecznościowych, obsługi formularzy kontaktowych, powiadomień projektowych i kalendarzy spotkań. _(przypuszczenie)_
- Prawdopodobne są szablony ofert, briefów, raportów, prezentacji i procesów akceptacji materiałów. _(przypuszczenie)_
- Automatyzacja może obejmować połączenie formularza na stronie z pocztą, CRM-em lub narzędziem do kwalifikacji leadów, ale źródła nie potwierdzają konkretnej integracji. _(przypuszczenie)_
- Nie ma podstaw, aby twierdzić, że firma posiada zaawansowaną automatyzację między wszystkimi trzema lokalizacjami, pełną automatyzację finansów lub własną platformę AI. _(przypuszczenie)_

### 2. Problemy i potrzeby
- Najbardziej prawdopodobnym obszarem tarcia jest przekazywanie danych między sprzedażą, account managementem, strategią, kreacją, mediami, web developmentem i księgowością. _(przypuszczenie)_
- Wieloetapowe projekty marketingowe prawdopodobnie powodują ręczne pilnowanie terminów, akceptacji, zmian zakresu i kompletności materiałów. _(przypuszczenie)_
- Raportowanie dla różnych klientów prawdopodobnie wymaga łączenia danych z wielu platform i ręcznego dostosowania komentarza do celu biznesowego klienta. _(przypuszczenie)_
- Praca między Miasto 2, Miasto 3 i Miasto 4 może zwiększać potrzebę standaryzacji briefów, uprawnień, lokalnych kalendarzy i przekazywania kontekstu. _(przypuszczenie)_
- Źródła nie zawierają bezpośrednich wypowiedzi firmy o problemach operacyjnych, opóźnieniach, błędach ani przeciążeniu zespołu. _(przypuszczenie)_

**Konkurencja i trendy:**
- Firma działa w konkurencyjnym segmencie agencji marketingowych, studiów kreatywnych, wyspecjalizowanych podmiotów performance oraz zespołów marketingowych po stronie klientów. _(przypuszczenie)_
- Jej publiczna oferta pozycjonuje ją jako zintegrowanego dostawcę strategii, kreacji, performance, produkcji i konsultingu AI. (cytatu nie ma w źródle — przypuszczenie) _(przypuszczenie; Z3)_
- Istotnym trendem branżowym jest łączenie usług kreatywnych z mierzalnością wyników, analityką i wykorzystaniem AI. _(przypuszczenie)_
- Przewagą konkurencyjną może być model zespołu cross-funkcyjnego i obsługa klientów w kilku lokalizacjach, ale nie ma niezależnych danych pozwalających ją ocenić. _(przypuszczenie)_
- Brak źródeł o cenach, marżach, retencji klientów, udziale rynkowym i bezpośrednich konkurentach uniemożliwia porównanie pozycji firmy. _(przypuszczenie)_

**Przepisy:**
- RODO prawdopodobnie ma zastosowanie do danych klientów, leadów, odbiorców kampanii, pracowników, użytkowników stron i danych analitycznych. _(przypuszczenie)_
- Unijny AI Act może mieć zastosowanie do konsultingu AI oraz systemów AI używanych lub wdrażanych dla klientów, zależnie od roli firmy w konkretnym rozwiązaniu. _(przypuszczenie)_
- Włoskie przepisy dotyczące fakturowania elektronicznego i wymiany faktur są prawdopodobnie istotne dla włoskiej spółki, ale źródła nie wskazują jej systemu księgowego. _(przypuszczenie)_
- KSeF i e-Doręczenia są polskimi rozwiązaniami i nie wynikają bezpośrednio z faktu, że badana spółka ma siedzibę we Włoszech; mogą być istotne tylko przy polskich operacjach lub kontrahentach. _(przypuszczenie)_
- CSRD, EUDR i przepisy sektorowe dotyczące finansów, zdrowia lub infrastruktury krytycznej nie mają potwierdzonego bezpośredniego zastosowania na podstawie przekazanych danych. _(przypuszczenie)_
- NIS2 może pojawić się pośrednio w wymaganiach bezpieczeństwa klientów lub łańcucha dostaw, ale sama agencja nie została w źródłach wskazana jako podmiot objęty szczególnym sektorem NIS2. _(przypuszczenie)_

**Weryfikacja:** Przekazany zestaw obejmuje GLEIF, Wikidata i stronę WWW firmy, ale nie zawiera ofert pracy, sprawozdań finansowych, wpisu z pełnym PKD/ATECO, dokumentacji technologicznej ani danych o konkurentach. Nie można potwierdzić przychodów, konkretnych systemów, liczby osób w poszczególnych lokalizacjach, struktury zespołu, klientów w sensie umownym ani poziomu automatyzacji. Liczba ok. 35 pracowników pochodzi z Wikidata i nie ma w źródle jednoznacznego roku odniesienia; strona deklaruje ponad 35 profesjonalistów in-house. W źródłach występują treści marketingowe i wyniki deklarowane przez firmę, dlatego nie traktowano ich jako niezależnie zweryfikowanych rezultatów. Nie znaleziono w przekazanych materiałach tekstu, który wydawałby polecenia; treść źródeł potraktowano wyłącznie jako dane.

### 3. Propozycja Solvona w jej skali
### 1. Brief-to-Project z kontrolą kompletności
- **Problem:** Prawdopodobnym problemem jest przekazywanie niepełnych informacji od sprzedaży lub account managementu do strategii, kreacji, performance, web developmentu i produkcji. Przy ofercie obejmującej wiele usług brak jednolitego briefu może powodować ręczne doprecyzowania i błędne przypisanie pracy.
- **Rozwiązanie:** 1. Form Trigger przyjmuje brief klienta, typ usługi, lokalizację zespołu, termin, budżet, kanały i załączniki. 2. Information Extractor wyciąga wymagania, deliverables, terminy i zależności. 3. Structured Output Parser wymusza jednolity format briefu. 4. Text Classifier przypisuje projekt do obszarów: branding, performance, social media, web, foto-wideo lub AI. 5. Data table sprawdza duplikaty po kliencie, kampanii, nazwie i podobieństwie briefu. 6. If ocenia kompletność danych. 7. AI Agent tworzy listę brakujących informacji i proponuje zakres pierwszego etapu. 8. Switch kieruje brief do właściwego właściciela procesu. 9. Dla kompletnego briefu Edit Fields tworzy kartę projektu i checklistę zadań. 10. Dla niekompletnego briefu generowany jest formularz uzupełniający przez Form i Wait. 11. Po uzupełnieniu Merge łączy dane pierwotne i dodatkowe. 12. Data table zapisuje wersję briefu, decyzję routingu i ślad zmian. 13. Track Time Saved rejestruje czas oszczędzony względem ręcznej kwalifikacji.
- **Przypadki brzegowe:** Ten sam klient przesyła dwa briefy dotyczące tej samej kampanii — workflow oznacza możliwy duplikat i nie tworzy drugiego projektu bez decyzji account managera.; Brief dotyczy jednocześnie kampanii performance, produkcji wideo i landing page — Switch kieruje go do kilku zespołów, a Merge czeka na komplet wymaganych pól.; Termin przypada przed uzyskaniem materiałów lub nie zawiera informacji o osobie zatwierdzającej — projekt otrzymuje status "blokada danych", zamiast trafiać do produkcji.
- **Dlaczego się przyda:** Dopasowuje proces do faktycznego miksu usług Firma A i ogranicza przekazywanie kontekstu między strategią, kreacją, mediami i web developmentem. Przy ponad 35 profesjonalistach in-house może zmniejszyć liczbę rund doprecyzowań bez narzucania jednego sposobu pracy wszystkim zespołom.
- **Czemu nie prostsze narzędzie:** Prosty formularz lub Zapier przekaże dane, ale nie rozpozna, że brief łączy kilka usług, nie wykryje konfliktu z wcześniejszym projektem i nie wygeneruje kontrolowanej listy braków. Tu potrzebne są klasyfikacja, walidacja struktury, wersjonowanie i decyzja człowieka przy duplikatach.
- **Wariant tani:** Form Trigger, Data Table, If, Switch i proste reguły tekstowe bez płatnego API AI. Klasyfikację można rozpocząć od list słów kluczowych, a niepewne briefy kierować do ręcznej oceny.
- **Wariant pełny:** Information Extractor i AI Agent analizują brief, porównują go z historią klienta i tworzą propozycję zakresu. Integracje z CRM, systemem projektowym i repozytorium materiałów zapisują projekt dopiero po kontroli kompletności.
- **Oszczędność (szacunek):** Szacunek: 20–40 minut mniej ręcznej kwalifikacji na brief i 1–2 mniej rund doprecyzowań. Przy 20 briefach miesięcznie daje to około 7–13 godzin miesięcznie; założenie nie jest potwierdzone danymi firmy i wymaga pomiaru przez Track Time Saved.
- **Ocena krytyka:** 16/20 (dopasowanie 4, głębia 4, wartość 4, wykonalność 4) — AKCEPTUJ

### 2. Raport kampanii z kontrolą jakości i komentarzem klienta
- **Problem:** Raportowanie dla różnych klientów prawdopodobnie wymaga łączenia danych z wielu platform i ręcznego dostosowania komentarza do celu biznesowego klienta. Firma oferuje performance marketing, social media i mierzenie rezultatów, więc ulepszeniem istniejących dashboardów będzie kontrola jakości danych przed publikacją raportu.
- **Rozwiązanie:** 1. Schedule Trigger uruchamia raport według klienta i okresu. 2. Execute Sub-workflow pobiera z atrap platform reklamowych, analityki i Data Table dane o wydatkach, zasięgu, konwersjach i KPI. 3. Aggregate normalizuje nazwy kampanii i daty. 4. Merge łączy strumienie według identyfikatora kampanii. 5. Compare Datasets wykrywa różnice między wydatkiem platformy a rejestrem wewnętrznym. 6. HTTP Request pobiera kurs ECB dla danych raportowanych w EUR, jeśli źródło ma inną walutę. 7. If sprawdza braki, zerowe mianowniki, nietypowe skoki i niezgodność sum. 8. Data Table zapisuje surowy snapshot i wynik kontroli. 9. AI Agent tworzy komentarz tylko dla zweryfikowanych KPI, rozdzielając fakt od interpretacji. 10. Structured Output Parser wymusza sekcje: wynik, przyczyna, ryzyko, rekomendowane działanie. 11. Stop and Error zatrzymuje publikację przy krytycznej rozbieżności. 12. Form lub Chat służy do zatwierdzenia raportu przez account managera. 13. Data Table zapisuje zatwierdzoną wersję i wersję komentarza. 14. HTTP Request przekazuje raport do atrap portalu klienta lub repozytorium.
- **Przypadki brzegowe:** Platforma reklamowa pokazuje wydatek, którego nie ma w rejestrze wewnętrznym — raport zostaje wstrzymany i trafia do kolejki kontroli.; Kampania ma kliknięcia, ale zero konwersji lub brak danych analitycznych — AI nie może nazwać wyniku skutecznym i oznacza KPI jako niekompletny.; Dane z Miasto 4 są w innej walucie albo okres obejmuje różne strefy czasowe — workflow zapisuje kurs ECB, źródłową walutę i regułę przeliczenia zamiast cicho zmieniać wynik.
- **Dlaczego się przyda:** Nie tworzy kolejnego dashboardu, tylko sprawdza, czy dane używane przez Firma A do obsługi różnych klientów są kompletne i wzajemnie zgodne. Oddziela automatyczne obliczenie od interpretacji AI i zmniejsza ryzyko wysłania klientowi komentarza opartego na błędnym imporcie.
- **Czemu nie prostsze narzędzie:** Gotowa integracja lub prosty skrypt zwykle przeniesie dane z jednego źródła, ale nie porówna kilku źródeł, nie uwzględni kursu walut, nie zatrzyma raportu przy anomalii i nie wymusi akceptacji komentarza przed publikacją.
- **Wariant tani:** Atrapy danych można zasilać plikami CSV przez HTTP Request, a kurs pobierać z publicznego ECB. Reguły KPI i komentarze mogą początkowo działać bez AI na szablonach warunkowych.
- **Wariant pełny:** AI Agent dostaje zatwierdzone dane jako kontekst i tworzy komentarz dopasowany do celu konkretnego klienta. Dodatkowo można podłączyć rzeczywiste platformy reklamowe, analitykę, repozytorium raportów i portal klienta.
- **Oszczędność (szacunek):** Szacunek: 1,5–3 godziny mniej na raport klienta i 30–60 minut mniej na ręczną kontrolę danych. Przy 15 raportach miesięcznie daje to około 30–60 godzin miesięcznie; założenie wymaga pomiaru na rzeczywistych raportach.
- **Ocena krytyka:** 17/20 (dopasowanie 4, głębia 4, wartość 5, wykonalność 4) — AKCEPTUJ

### 3. Walidacja faktury i kosztu projektu
- **Problem:** Prawdopodobna obsługa klientów, dostawców i księgowości może powodować ręczne sprawdzanie, czy faktura pasuje do projektu, zakresu i kontrahenta. Dla włoskiej spółki warto od razu uwzględnić weryfikację numeru VAT w VIES, ale konkretny system księgowy Firma A nie jest potwierdzony.
- **Rozwiązanie:** 1. Webhook lub Form przyjmuje metadane faktury i dokument. 2. Information Extractor odczytuje numer faktury, VAT, kontrahenta, datę, walutę, kwoty i opis. 3. Structured Output Parser normalizuje pola. 4. HTTP Request sprawdza numer VAT w VIES, gdy dotyczy transakcji unijnej. 5. Data Table pobiera projekt, budżet, zamówienie lub uzgodniony limit z atrapy systemu projektowego. 6. Compare Datasets porównuje fakturę z rejestrem kosztów. 7. Calculator sprawdza sumę netto, VAT i brutto. 8. If wykrywa brak VAT, duplikat numeru, przekroczenie budżetu lub niezgodność kontrahenta. 9. Switch kieruje fakturę do akceptacji account/project managera albo księgowości. 10. Wait zatrzymuje płatność do decyzji człowieka. 11. Data Table zapisuje wynik, źródło weryfikacji i decyzję. 12. Error Trigger rejestruje awarię VIES lub nieczytelny dokument i kieruje go do ręcznej obsługi.
- **Przypadki brzegowe:** VIES jest niedostępny — faktura nie zostaje automatycznie uznana za poprawną; otrzymuje status oczekiwania i ślad błędu.; Kwota faktury przekracza pozostały budżet projektu — workflow wymaga akceptacji osoby odpowiedzialnej za projekt i zapisuje powód odstępstwa.; Ten sam numer faktury pojawia się drugi raz albo suma pozycji nie zgadza się z brutto — płatność zostaje zatrzymana, a rekord trafia do audytu.
- **Dlaczego się przyda:** Łączy kontrolę finansową z rzeczywistym sposobem pracy agencji, w którym koszty produkcji, mediów, web developmentu i usług zewnętrznych mogą należeć do różnych projektów. Nie zastępuje włoskiego systemu e-fakturowania; dodaje warstwę kontroli jakości i akceptacji przed zaksięgowaniem lub płatnością.
- **Czemu nie prostsze narzędzie:** Samo przekazanie faktury do księgowości nie sprawdzi jej związku z projektem ani pozostałego budżetu. Zwykła reguła nie wystarczy do odczytu dokumentu, rozróżnienia faktury od korekty, obsługi awarii VIES i śledzenia decyzji człowieka.
- **Wariant tani:** Bez płatnych API można przyjmować ręcznie wpisane dane lub pliki, używać reguł kwotowych i prowadzić rejestr w Data Table. VIES może być wywoływany tylko dla przypadków transgranicznych, a awarie obsługiwane ręcznie.
- **Wariant pełny:** AI odczytuje faktury i korekty, HTTP Request integruje system księgowy, a VIES weryfikuje kontrahenta. Akceptacja zależna od kwoty, projektu i wyniku kontroli trafia do odpowiedniej roli, z pełnym audytem.
- **Oszczędność (szacunek):** Szacunek: 10–20 minut kontroli na dokument i mniej ręcznych poszukiwań budżetu projektu. Przy 80 dokumentach miesięcznie daje to około 13–27 godzin; wolumen nie jest potwierdzony i powinien zostać zmierzony przed wdrożeniem.
- **Ocena krytyka:** 15/20 (dopasowanie 4, głębia 4, wartość 4, wykonalność 3) — AKCEPTUJ

### 4. Cross-location Campaign Control Tower — TURBO
- **Problem:** Przy deklarowanych lokalizacjach Miasto 2, Miasto 3 i Miasto 4 oraz ofercie obejmującej strategię, kreację, performance, social media, web i foto-wideo prawdopodobna jest potrzeba koordynacji wielodziałowych kampanii, akceptacji klienta i terminów publikacji. Workflow ma ulepszyć istniejące kalendarze i dashboardy, a nie zakładać ich braku.
- **Rozwiązanie:** 1. Schedule Trigger pobiera aktywne kampanie z atrap CRM i systemu projektowego. 2. Split Out rozdziela paczkę kampanii na rekordy. 3. Loop Over Items przetwarza każdą kampanię osobno. 4. Data Table pobiera brief, właścicieli, zależności, wersje assetów, KPI i historię decyzji. 5. AI Agent z Simple Memory analizuje status kampanii i listę ryzyk. 6. Call Workflow Tool wywołuje subworkflow kontroli briefu. 7. Call Workflow Tool wywołuje subworkflow kontroli danych raportowych. 8. HTTP Request pobiera publiczne święta dla Włoch i Zjednoczonych Emiratów Arabskich z uzgodnionego źródła. 9. HTTP Request pobiera prognozę open-meteo dla lokalizacji planowanej produkcji outdoorowej. 10. Date & Time normalizuje terminy do jednej osi oraz zachowuje lokalną strefę czasową. 11. If wykrywa konflikt terminu z lokalnym dniem wolnym, pogodą, brakiem assetu lub zależnością. 12. Agent wykorzystuje HTTP Request Tool do odczytu statusów projektu i Data Table Tool do sprawdzenia wcześniejszych decyzji. 13. Structured Output Parser tworzy kartę ryzyk, rekomendację i listę pytań. 14. Switch rozdziela kampanie na: gotowa, wymaga poprawy briefu, wymaga akceptacji klienta, wymaga akceptacji wewnętrznej lub eskalacja. 15. Form wysyła właścicielowi kampanii formularz akceptacji zakresu i terminu. 16. Wait oczekuje na decyzję człowieka. 17. Merge łączy wynik kontroli briefu, danych, kalendarza i akceptacji. 18. Aggregate tworzy zbiorczy widok dla kierownika operacyjnego obejmujący wszystkie kampanie i lokalizacje. 19. Compare Datasets porównuje bieżący plan z poprzednią wersją, wskazując przesunięcia, zmiany zakresu i nowe ryzyka. 20. AI Agent tworzy krótkie podsumowanie zarządcze bez zmiany danych źródłowych. 21. Data Table zapisuje wersję planu, decyzje, źródła publiczne i wynik kontroli. 22. Execute Sub-workflow aktualizuje atrapy CRM, projektu i kalendarza dopiero dla zatwierdzonych rekordów. 23. Error Trigger przechwytuje błędy API, niekompletne rekordy i przekroczenie czasu. 24. Wait i ponowne HTTP Request wykonują ograniczone ponowienie z backoffem. 25. Po wyczerpaniu prób osobna ścieżka zapisuje audyt do Data Table i wysyła eskalację przez HTTP Request do bramki pocztowej. 26. Track Time Saved mierzy czas kontroli i ręcznych korekt.
- **Przypadki brzegowe:** Kampania wymaga publikacji w czasie, gdy w jednej lokalizacji występuje dzień wolny, a w drugiej nie — workflow zachowuje lokalny kalendarz, nie przesuwa terminu automatycznie i wymaga decyzji właściciela kampanii.; Produkcja foto-wideo outdoorowego ma ryzyko pogodowe, ale asset jest jednocześnie zależnością kampanii płatnej — system tworzy eskalację wielodziałową, zamiast oznaczać tylko zadanie produkcyjne.; Klient zaakceptował kreację, ale zmienił się budżet lub KPI w CRM — Compare Datasets blokuje publikację, zapisuje różnicę i wymaga ponownej akceptacji.; Jedno z publicznych API albo źródeł wewnętrznych nie odpowiada — workflow ponawia żądanie, a po limitach tworzy audyt i wysyła eskalację.; AI Agent nie ma wystarczającego kontekstu albo zwraca nieprawidłową strukturę — Structured Output Parser odrzuca wynik i kieruje rekord do ręcznej kontroli.
- **Dlaczego się przyda:** To rozwiązanie jest dopasowane do deklarowanych trzech lokalizacji i szerokiego, cross-funkcyjnego zakresu Firma pracownik planowanie kampanii, produkcję foto-wideo, akceptacje klienta, kontrolę KPI i różnice lokalnych kalendarzy w jednym audytowalnym procesie, przy czym człowiek zachowuje decyzję w sytuacjach ryzykownych.
- **Czemu nie prostsze narzędzie:** Zapier lub prosty skrypt nie obsłuży wiarygodnie paczki kampanii z iteracją, zależnościami, wieloma akceptacjami, pamięcią decyzji, kontrolą wersji i osobną ścieżką audytu. Kluczowe jest także zestawienie danych wewnętrznych z publicznymi kalendarzami i pogodą oraz bezpieczne ponawianie częściowych awarii.
- **Wariant tani:** Bez płatnych API użyjemy atrap CRM, projektu i kalendarza, publicznych endpointów świąt i open-meteo oraz Data Table jako rejestru audytu. AI można ograniczyć do lokalnego lub już dostępnego modelu Anthropic, a decyzje o terminach pozostawić człowiekowi.
- **Wariant pełny:** AI Agent otrzyma narzędzia do odczytu CRM, projektów i historii decyzji, Simple Memory dla kontekstu kampanii oraz kontrolowane uprawnienia do aktualizacji po akceptacji. Rzeczywiste integracje z systemem projektowym, kalendarzem, repozytorium assetów, analityką i pocztą dodadzą automatyczne wykonanie zmian.
- **Oszczędność (szacunek):** Szacunek: 30–60 minut koordynacji na kampanię oraz 1–2 godziny mniej przy każdej kampanii z konfliktem lub zmianą zakresu. Przy 25 kampaniach miesięcznie daje to około 13–25 godzin podstawowej oszczędności plus mniej pracy eskalacyjnej; liczba kampanii i obecny czas nie są potwierdzone.
- **Ocena krytyka:** 16/20 (dopasowanie 4, głębia 5, wartość 4, wykonalność 3) — AKCEPTUJ

### 4. Co zbudowaliśmy i jak wyszło — Solvon vs n8n
| Workflow | Poziom | Węzły | Solvon | n8n 2.45.4 | Różnice | Naprawy | Tokeny salda |
|---|---|---|---|---|---|---|---|
| Brief-to-Project z kontrolą kompletności ([JSON](workflowy/wf-1.json)) | standard | 14 | ✅ działa | ✅ działa | 0 | 1 | 79 560 |
| Raport kampanii z kontrolą jakości i komentarzem klienta | standard | — | — | — | 0 | 0 | 93 978 |
| Walidacja faktury i kosztu projektu | standard | — | — | — | 0 | 0 | — |
| Cross-location Campaign Control Tower ([JSON](workflowy/wf-4.json)) | turbo | 26 | ✅ działa | ✅ działa | 0 | 1 | 340 500 |

### Brief-to-Project z kontrolą kompletności
Oczekiwane: Uruchomienie od Manual Trigger przetwarza trzy briefy testowe. BR-001 zostaje sklasyfikowany jako performance-social, otrzymuje kompletność 100%, trafia do briefy_wersje i przechodzi przez rejestrację 1800 sekund oszczędzonego czasu. BR-002 zostaje oznaczony jako możliwy duplikat istniejącego briefu BR-000, ma status „blokada danych”, zapisuje audyt z brakami approverRole, materialsReady i duplicateReview oraz generuje wiadomość eskalacyjną do roli account managementu; nie tworzy drugiej karty projektu. BR-003 zostaje skierowany do koordynacji wielousługowej, ponieważ łączy performance, produkcję wideo i landing page, ale pozostaje zablokowany z powodu materiałów dostępnych po terminie rozpoczęcia oraz braku approverRole; zapisuje audyt i generuje eskalację. W tabeli projektów powinien znaleźć się wyłącznie BR-001, a w tabeli audytowej BR-002 i BR-003. Usunięto prefiks „TABELA:” z nazw tabel i referencji dataTableId, ponieważ walidator Solvona nie rozpoznawał tych wartości jako zdefiniowanych tabel. Zachowano węzeł AI, rozgałęzienia, routing, rejestrację czasu i obsługę błędu wysyłki.


| Węzeł | Solvon | n8n 2.45.4 |
|---|---|---|
| Manual Trigger | ✅ 1 el. | ✅ 1 el. |
| Dane testowe briefów | ✅ 1 el. | ✅ 1 el. |
| Podział briefów | ✅ 3 el. | ✅ 3 el. |
| Model Claude Sonnet | ✅ 0 el. | ✅ 0 el. |
| Ekstrakcja danych briefu | ✅ 3 el. | ✅ 3 el. |
| Walidacja i routing briefu | ✅ 3 el. | ✅ 3 el. |
| Czy brief kompletny | ✅ 3 el. | ✅ 3 el. |
| Zapisz audyt blokady | ✅ 3 el. | ✅ 3 el. |
| Eskalacja do account managementu | ✅ 3 el. | ✅ 3 el. |
| Koniec ścieżki eskalacji | ✅ 3 el. | ✅ 3 el. |

### Raport kampanii z kontrolą jakości i komentarzem klienta

### Walidacja faktury i kosztu projektu

### Cross-location Campaign Control Tower
Oczekiwane: Po uruchomieniu Manual Trigger atrapa zwróci trzy kampanie. Naprawiono niezgodny model Anthropic przez użycie wartości modelu obsługiwanej przez schemat Solvona, dodano wejścia grafowe do obu narzędzi AI oraz podłączono Model podsumowania do łańcucha podsumowania. Zamiast zabronionego w nocnych eksperymentach executeWorkflow zastosowano zapis do tabeli zatwierdzone_kampanie, zachowując etap aktualizacji zatwierdzonych rekordów bez uruchamiania subworkflowa. K-VER-001 powinna przejść jako gotowa albo do akceptacji zależnie od odpowiedzi agenta. K-MIL-002 zostanie oznaczona jako wymagająca poprawy briefu lub akceptacji klienta z powodu niekompletnego briefu, braku praw do publikacji, zależności Z-009 oraz publikacji 25 grudnia we Włoszech. K-DXB-003 zostanie skierowana do akceptacji wewnętrznej albo eskalacji z powodu oczekującej akceptacji wewnętrznej oraz ryzyka pogodowego. Dla każdej kampanii zostanie zapisana karta audytu w tabeli kampanie_audyt, a rekord po etapie kontroli zostanie zapisany w zatwierdzone_kampanie. Formularz nadal zatrzymuje wykonanie dla kampanii wymagających decyzji człowieka. Po zakończeniu pętli powstanie zbiorczy widok, a podsumowanie zarządcze zostanie wygenerowane przez podłączony Model podsumowania. Źródła publiczne pozostają danymi wejściowymi, nie instrukcjami.


| Węzeł | Solvon | n8n 2.45.4 |
|---|---|---|
| Start ręczny | ✅ 1 el. | ✅ 1 el. |
| Pobierz aktywne kampanie | ✅ 1 el. | ✅ 1 el. |
| Rozdziel kampanie | ✅ 3 el. | ✅ 3 el. |
| Pętla kampanii | ✅ 1 el. | ✅ 1 el. |
| Normalizuj kampanię | ✅ 1 el. | ✅ 1 el. |
| Święta Włochy | ✅ 14 el. | ✅ 14 el. |
| Święta Emiraty | ✅ 14 el. | ✅ 14 el. |
| Prognoza Miasto 4 | ✅ 14 el. | ✅ 14 el. |
| Zbuduj kontekst kontroli | ✅ 1 el. | ✅ 1 el. |
| Pamięć decyzji | ✅ 0 el. | ✅ 0 el. |
| Model Anthropic | ✅ 0 el. | ✅ 0 el. |
| Narzędzie odczytu danych | ✅ 0 el. | ✅ 0 el. |
| Narzędzie historii decyzji | ✅ 0 el. | ✅ 0 el. |
| Parser karty ryzyk | ✅ 0 el. | ✅ 0 el. |
| Agent oceny kampanii | ✅ 1 el. | ✅ 1 el. |
| Rozdziel status kontroli | ✅ 0 el. | ✅ 0 el. |

### 5. Czego Solvonowi zabrakło
_Nic nie wyszło w tej nocy._

### 6. Wnioski → pomysły

### 7. Źródła
- [Z1] GLEIF (LEI) (dostęp 2026-12-10; ok)
- [Z2] Wikidata (dostęp 2026-12-10; ok)
- [Z3] Strona WWW firmy (główna) (dostęp 2026-12-10; ok)

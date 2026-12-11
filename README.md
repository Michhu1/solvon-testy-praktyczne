# Solvon — testy praktyczne (wyniki publiczne)

**Solvon** to budowana w Polsce platforma do automatyzacji (workflowów) i agentów AI. W pierwszym etapie odtwarza
działanie [n8n](https://n8n.io) — te same klocki, ten sam format plików — a potem ma pójść dalej. To repozytorium
pokazuje, **jak Solvon radzi sobie z prawdziwą pracą** w porównaniu z n8n. Uczciwie: także tam, gdzie wypada gorzej.

## Na czym polegają testy

Po każdym etapie budowy (kamieniu milowym) robimy rundę testów „z życia”:

1. **Losujemy prawdziwą firmę z Europy** (różne kraje, wielkości i branże; Polska najczęściej).
2. Z **publicznych informacji** ustalamy, czym się zajmuje i co mogłoby jej oszczędzić czas.
3. Projektujemy rozwiązanie **na skalę tej firmy** (dużej nie dajemy automatu z czterech klocków).
4. Budujemy je **dwa razy — w Solvonie i w n8n** — na **prawdziwych danych publicznych** (rejestry firm, dzienniki
   zamówień publicznych, ceny energii, wykaz podatników VAT). Dane wewnętrzne firmy (np. lista podwykonawców, odczyty
   liczników) to **atrapy**, opisane przy każdym workflowie.
5. Porównujemy wyniki, czas i komunikaty, robimy zrzuty ekranu i zapisujemy wnioski.

Do tego co noc automat gra **stałe próby** (PP-01…) na obu programach i porównuje wyniki.

**Bez nazw firm.** Wylosowane firmy opisujemy tylko rolą (np. „francuski wykonawca instalacji elektrycznych”).
Nie kontaktowaliśmy się z nimi, nie korzystaliśmy z ich danych niepublicznych, a nic w tych testach nie mówi niczego
złego o żadnej prawdziwej firmie — „problemy” w danych testowych są celowo wstawionymi przykładami. Maile nie wychodziły
na zewnątrz: trafiały do testowej skrzynki. Adresy na zrzutach i w plikach są w domenie `.test` (nie istnieje).

## Nocne eksperymenty

<!-- NOCE:START — tę część generuje scripts/nocne/strona-nocy.mjs z nocne/*/noc.json; nie edytuj ręcznie -->

Co noc automat losuje prawdziwą firmę z Europy, bada ją z publicznych źródeł, projektuje i buduje w Solvonie workflowy w jej skali i porównuje je z n8n. Firmy są bez nazw. Wszystkie noce: [nocne/](nocne/README.md).

### 2026-12-11 — Firma A — usługi, Włochy, mała

Zbudowano 2 z 4 zaprojektowanych workflowów; działa 2/2 w Solvonie i 2/2 w n8n; robi, co miał: 0/2 (❌ 1).

<a href="nocne/2026-12-11/README.md"><img src="nocne/2026-12-11/zrzuty/wf-1-solvon.png" width="560" alt="Płótno Solvona — noc 2026-12-11"></a>

<!-- NOCE:END -->

## Rundy

Najnowsza runda jest na górze. Każda runda ma tu swój nagłówek, wnioski i zrzuty ekranu; szczegóły i pliki do
importu — w katalogu rundy.

<!-- RUNDY:START — tę część generuje scripts/publikuj-testy.mjs z README i galerii każdej rundy; nie edytuj ręcznie -->
- [Runda testów praktycznych po kamieniu M6 (grudzień 2026)](#runda-testów-praktycznych-po-kamieniu-m6-grudzień-2026)

## Runda testów praktycznych po kamieniu M6 (grudzień 2026)

**Stan Solvona:** kamienie M0–M6 — edytor workflowów, wykonania, wyzwalacze (harmonogram, webhook, formularz),
tabele danych, pod-workflowy, czekanie na człowieka, workflow błędów, klocki HTTP i Code (JavaScript i Python),
poświadczenia. Jeszcze **bez AI** (następny kamień) i bez klocka e-mail (maile szły przez HTTP do testowej skrzynki).
**Porównanie:** n8n 2.45.4 uruchomiony lokalnie, ten sam plik workflowu.

### W pięciu zdaniach

1. Zbudowaliśmy **5 workflowów + workflow błędów** dla dwóch wylosowanych firm i jednego pomysłu z radaru trendów —
   każdy w Solvonie **i** w n8n, na prawdziwych danych publicznych (przetargi Francji i UE, rejestr firm Francji,
   ceny prądu PSE, biała lista VAT).
2. **W zwykłych zadaniach Solvon = n8n:** te same liczby, te same maile, ta sama treść odpowiedzi — także pętle z pauzą,
   paginacja, formularz, czekanie na kliknięcie „zablokuj”, workflow błędów.
3. **Przy bardzo dużych danych Solvon przegrywa:** 5,8 mln odczytów liczników (rząd wielkości średniego sprzedawcy
   energii) — Solvon zatrzymuje się na limicie 16 MB danych na uruchomienie, n8n liczy w 10 s; przy 960 tys. odczytów
   Solvon jest ok. 2,5× wolniejszy.
4. **Ponawianie prób:** gdy źródło nie odpowiada, a klocek ma „przy błędzie: kontynuuj (wyjście błędu)”, n8n ponawia 3 razy, Solvon ani
   razu — to błąd zgodności, zapisany do naprawy. Komunikat błędu sieci w Solvonie jest surowy i po angielsku.
5. Brakuje jeszcze klocków: „usuń duplikaty z poprzednich uruchomień”, XML, baz danych, e-mail i AI (część zgodnie
   z planem kolejnych kamieni).

### Eksperymenty

| Eksperyment | Workflowy | Wynik |
|---|---|---|
| [**Firma A** — francuski wykonawca instalacji elektrycznych, spółka-córka dużej grupy, ok. 20 mln €](rundy/2026-12-po-M6/firma-a.md) | radar przetargów (BOAMP) dla rodziny spółek; kontrola podwykonawców w rejestrze Sirene z akceptacją kliknięciem; workflow błędów | ✅ Solvon = n8n |
| [**Firma B** — polski sprzedawca energii z OZE dla firm, średnia firma, duży wolumen](rundy/2026-12-po-M6/firma-b.md) | przetargi na prąd + ranking zwycięzców (TED); kontrola rozliczeń 15‑min (PSE + atrapa liczników) | ✅ zwykły wolumen identycznie; ❌ Solvon przy 60 tys. punktów; ❌ brak ponawiania |
| [**Radar trendów:** „Czy KSeF to przyjmie?”](rundy/2026-12-po-M6/radar-ksef.md) | sprawdzacz e-faktury FA(3) przed wysłaniem, odpowiedź po polsku | ✅ odpowiedzi identyczne |
| [**Stałe próby PP-01…PP-04**](stale-proby/README.md) | strażnik płatności, zgłoszenie serwisowe, kajaki a pogoda, piekarnia a ceny prądu | ✅ nocny przebieg 3.12: 20/20, Solvon = n8n |

**Pełne opisy i pliki do importu:** [katalog rundy](rundy/2026-12-po-M6/README.md) · [workflowy](rundy/2026-12-po-M6/workflowy/README.md)

### Gdzie Solvon wypada gorzej niż n8n (uczciwie)

| Co | Jak bardzo | Co dalej |
|---|---|---|
| Limit 16 MB danych na **jedno uruchomienie** (suma wszystkich kroków) | 60 tys. punktów × 96 odczytów: ❌ (n8n ✅ 10,1 s). Limit jest celowy — chroni darmowy plan przed kosztami — ale komunikat nie mówi, jak go obejść | polski komunikat z podpowiedzią (rozbij pracę na osobne uruchomienia), wyższy limit w planach dla firm |
| Wydajność przy dużej liczbie elementów | 10 tys. punktów: Solvon 5,6 s, n8n 2,2 s | do poprawy |
| „Retry On Fail” razem z „przy błędzie: kontynuuj (wyjście błędu)” | n8n ponawia 3×, Solvon 0× | błąd zgodności — do naprawy |
| Komunikat błędu sieci | Solvon: `getaddrinfo ENOTFOUND …`; n8n: opis po ludzku | błędy po polsku z instrukcją |
| Workflow błędów nieopublikowany | n8n nie pozwala go podpiąć, Solvon przyjmuje bez ostrzeżenia | ostrzeżenie jak w n8n |
| Klocki, których jeszcze nie ma | „usuń duplikaty z poprzednich uruchomień”, XML, bazy danych, e-mail („wyślij i czekaj na odpowiedź”) | kolejne kamienie |

### Co działa tak samo jak w n8n

Paginacja HTTP, pętle w partiach z pauzą, łączenie strumieni (Merge), tabele danych („tylko nowe”, zapis, upsert),
czekanie na kliknięcie z limitem czasu, formularz jako wyzwalacz, workflow błędów, kod w JavaScripcie i Pythonie,
zestawienia (Summarize, Sort, Aggregate), wyjście błędu klocka HTTP. Także te same pułapki: filtr tabeli z dwoma
warunkami domyślnie łączy je przez „dowolny warunek”.

### Radar trendów (3.12.2026, skrót)

- **Technologia:** n8n mocno idzie w agentów AI (agenci jako osobny obiekt, serwer MCP z narzędziami do budowy
  workflowów); zapowiadana wersja 3.0.
- **Przepisy:** KSeF od 1.01.2027 także dla najmniejszych firm; we Francji obowiązkowe e-faktury od 1.09.2026/2027;
  AI Act — obowiązki dla systemów wysokiego ryzyka przesuwane na 2027–2028; energia — rozliczenia co 15 minut, czyli
  4× więcej danych u sprzedawców.

### Zrzuty ekranu — Solvon i n8n obok siebie

### 1. Firma A — radar przetargów publicznych (Francja, BOAMP)

Profile 5 spółek regionalnych w tabeli → nowe przetargi z 14 dni → dopasowanie po regionie i rodzaju robót → tylko nowe
→ jeden mail na spółkę. **Wynik w obu programach:** 250 ogłoszeń, 118 dopasowań, 5 maili (56 / 26 / 16 / 13 / 7).
Opis: [firma-a.md](rundy/2026-12-po-M6/firma-a.md).

| Solvon | n8n |
|---|---|
| ![Płótno Solvon](rundy/2026-12-po-M6/zrzuty/firma-a-radar-przetargow/plotno-solvon.png) | ![Płótno n8n](rundy/2026-12-po-M6/zrzuty/firma-a-radar-przetargow/plotno-n8n.png) |
| ![Wykonanie Solvon](rundy/2026-12-po-M6/zrzuty/firma-a-radar-przetargow/wykonanie-solvon.png) | ![Wykonanie n8n](rundy/2026-12-po-M6/zrzuty/firma-a-radar-przetargow/wykonanie-n8n.png) |

Mail do jednej ze spółek:

![Mail](rundy/2026-12-po-M6/zrzuty/firma-a-radar-przetargow/mail-wynik.png)

### 2. Firma A — kontrola podwykonawców w rejestrze firm, z akceptacją człowieka

Co tydzień (albo po dopisaniu w formularzu) każdy podwykonawca w rejestrze Sirene, po 5 naraz z pauzą → zmiana na gorsze
→ mail z linkami **TAK / NIE** → czekanie do 3 dni → blokada. **Wynik w obu programach:** 8 pozycji, 4 problemy
(inna branża, firma zamknięta, numer z literówką, numer spoza rejestru), kliknięcie „TAK” → 4 zablokowane. Pozycje to
przykłady (firmy elektryczne, urzędy, fałszywe numery) — nie twierdzimy, że ktokolwiek z nich jest czyimś podwykonawcą.

| Solvon | n8n |
|---|---|
| ![Płótno Solvon](rundy/2026-12-po-M6/zrzuty/firma-a-kontrola-podwykonawcow/plotno-solvon.png) | ![Płótno n8n](rundy/2026-12-po-M6/zrzuty/firma-a-kontrola-podwykonawcow/plotno-n8n.png) |
| ![Wykonanie Solvon](rundy/2026-12-po-M6/zrzuty/firma-a-kontrola-podwykonawcow/wykonanie-solvon.png) | ![Wykonanie n8n](rundy/2026-12-po-M6/zrzuty/firma-a-kontrola-podwykonawcow/wykonanie-n8n.png) |
| ![Workflow błędów Solvon](rundy/2026-12-po-M6/zrzuty/firma-a-kontrola-podwykonawcow/workflow-bledow-solvon.png) | ![Workflow błędów n8n](rundy/2026-12-po-M6/zrzuty/firma-a-kontrola-podwykonawcow/workflow-bledow-n8n.png) |

![Mail](rundy/2026-12-po-M6/zrzuty/firma-a-kontrola-podwykonawcow/mail-wynik.png)

### 3. Firma B — przetargi na prąd i kto je wygrywa (UE, TED)

Dwa równoległe zapytania do TED (nowe przetargi na prąd w Polsce i wyniki) → tylko nowe → ranking zwycięzców → jeden mail.
**Wynik w obu programach:** 17 nowych przetargów, 32 wyniki, 28 pozycji w rankingu. Nazwy zwycięzców w mailu to
publiczne dane z wyników przetargów; ta sama firma bywa zapisana na kilka sposobów, dlatego ranking jest zniekształcony.
Opis: [firma-b.md](rundy/2026-12-po-M6/firma-b.md).

| Solvon | n8n |
|---|---|
| ![Płótno Solvon](rundy/2026-12-po-M6/zrzuty/firma-b-przetargi-energii/plotno-solvon.png) | ![Płótno n8n](rundy/2026-12-po-M6/zrzuty/firma-b-przetargi-energii/plotno-n8n.png) |
| ![Wykonanie Solvon](rundy/2026-12-po-M6/zrzuty/firma-b-przetargi-energii/wykonanie-solvon.png) | ![Wykonanie n8n](rundy/2026-12-po-M6/zrzuty/firma-b-przetargi-energii/wykonanie-n8n.png) |

![Mail](rundy/2026-12-po-M6/zrzuty/firma-b-przetargi-energii/mail-wynik.png)

### 4. Firma B — kontrola rozliczeń 15-minutowych (duży wolumen)

96 cen RCE z PSE × odczyty liczników (atrapa: 5 profili z wstawionymi awariami) → koszty, liczniki, które stoją, skoki,
kandydaci na cenę dynamiczną → zapis problemów, mail, odpowiedź. Zrzuty: 1 000 punktów, dzień 2.12.2026 — 5 liczników
stoi, 2 skoki, w obu programach tak samo. **Próba wolumenu** (60 tys. punktów: Solvon ❌ limit 16 MB, n8n ✅ 10 s) —
tabela w [firma-b.md](rundy/2026-12-po-M6/firma-b.md).

| Solvon | n8n |
|---|---|
| ![Płótno Solvon](rundy/2026-12-po-M6/zrzuty/firma-b-kontrola-rozliczen/plotno-solvon.png) | ![Płótno n8n](rundy/2026-12-po-M6/zrzuty/firma-b-kontrola-rozliczen/plotno-n8n.png) |
| ![Wykonanie Solvon](rundy/2026-12-po-M6/zrzuty/firma-b-kontrola-rozliczen/wykonanie-solvon.png) | ![Wykonanie n8n](rundy/2026-12-po-M6/zrzuty/firma-b-kontrola-rozliczen/wykonanie-n8n.png) |

![Mail](rundy/2026-12-po-M6/zrzuty/firma-b-kontrola-rozliczen/mail-wynik.png)

### 5. Radar trendów — sprawdzacz e-faktury KSeF przed wysłaniem

XML faktury FA(3) → reguły (NIP, daty, stawki, sumy, rachunek) → biała lista VAT → odpowiedź po polsku: co źle i jak
naprawić. Zrzuty: faktura z błędnymi kwotami (4 błędy). Odpowiedzi obu programów identyczne. Opis: [radar-ksef.md](rundy/2026-12-po-M6/radar-ksef.md).

| Solvon | n8n |
|---|---|
| ![Płótno Solvon](rundy/2026-12-po-M6/zrzuty/radar-ksef-sprawdzacz-faktury/plotno-solvon.png) | ![Płótno n8n](rundy/2026-12-po-M6/zrzuty/radar-ksef-sprawdzacz-faktury/plotno-n8n.png) |
| ![Wykonanie Solvon](rundy/2026-12-po-M6/zrzuty/radar-ksef-sprawdzacz-faktury/wykonanie-solvon.png) | ![Wykonanie n8n](rundy/2026-12-po-M6/zrzuty/radar-ksef-sprawdzacz-faktury/wykonanie-n8n.png) |

### 6. Stałe próby automatu (PP-01…PP-04)

Opisy: [stale-proby](stale-proby/README.md).

| Próba | Solvon | n8n |
|---|---|---|
| PP-01 Strażnik płatności | ![](rundy/2026-12-po-M6/zrzuty/pp-01-straznik-platnosci/plotno-solvon.png) | ![](rundy/2026-12-po-M6/zrzuty/pp-01-straznik-platnosci/plotno-n8n.png) |
| PP-02 Zgłoszenie serwisowe | ![](rundy/2026-12-po-M6/zrzuty/pp-02-zgloszenie-serwisowe/plotno-solvon.png) | ![](rundy/2026-12-po-M6/zrzuty/pp-02-zgloszenie-serwisowe/plotno-n8n.png) |
| PP-02 — pod-workflow numeru | ![](rundy/2026-12-po-M6/zrzuty/pp-02-zgloszenie-serwisowe/pod-workflow-numer-solvon.png) | ![](rundy/2026-12-po-M6/zrzuty/pp-02-zgloszenie-serwisowe/pod-workflow-numer-n8n.png) |
| PP-02 — workflow błędów | ![](rundy/2026-12-po-M6/zrzuty/pp-02-zgloszenie-serwisowe/workflow-bledow-solvon.png) | ![](rundy/2026-12-po-M6/zrzuty/pp-02-zgloszenie-serwisowe/workflow-bledow-n8n.png) |
| PP-03 Kajaki a pogoda i rzeka | ![](rundy/2026-12-po-M6/zrzuty/pp-03-kajaki-pogoda-rzeka/plotno-solvon.png) | ![](rundy/2026-12-po-M6/zrzuty/pp-03-kajaki-pogoda-rzeka/plotno-n8n.png) |
| PP-04 Piekarnia i ceny prądu | ![](rundy/2026-12-po-M6/zrzuty/pp-04-piekarnia-ceny-pradu/plotno-solvon.png) | ![](rundy/2026-12-po-M6/zrzuty/pp-04-piekarnia-ceny-pradu/plotno-n8n.png) |

<!-- RUNDY:END -->

## Jak czytać

- Wnioski i zrzuty każdej rundy są wyżej, pod jej nagłówkiem. W katalogu `rundy/<runda>/` są pełne opisy
  eksperymentów i katalog `workflowy/` z plikami do zaimportowania.
- Zrzuty: `plotno-*` — jak workflow wygląda w edytorze; `wykonanie-*` — prawdziwe uruchomienie (liczby na strzałkach
  to liczba elementów, które przeszły między klockami); `mail-wynik` — co dostał człowiek na końcu.
- **Pliki workflowów** są w formacie n8n — działają w n8n i w Solvonie („Importuj z pliku”). Przed uruchomieniem trzeba
  podstawić identyfikatory tabel i adres skrzynki testowej (opis w `workflowy/README.md` każdej rundy).

## Licencja

- Teksty i obrazy: **CC BY 4.0** (możesz kopiować i zmieniać, podając źródło) — plik [LICENSE](LICENSE).
- Pliki workflowów (`*.workflow.json`) i dane testowe (`*.json`, `*.xml`): **MIT** — plik [LICENSE-MIT](LICENSE-MIT).

n8n to znak towarowy n8n GmbH; Solvon nie jest z nim powiązany. Zrzuty n8n pochodzą z wersji 2.45.4 uruchomionej
lokalnie, bez logo.

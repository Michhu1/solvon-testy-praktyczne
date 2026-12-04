# Runda testów praktycznych po kamieniu M6 (grudzień 2026)

**Stan Solvona:** kamienie M0–M6 — edytor workflowów, wykonania, wyzwalacze (harmonogram, webhook, formularz),
tabele danych, pod-workflowy, czekanie na człowieka, workflow błędów, klocki HTTP i Code (JavaScript i Python),
poświadczenia. Jeszcze **bez AI** (następny kamień) i bez klocka e-mail (maile szły przez HTTP do testowej skrzynki).
**Porównanie:** n8n 2.45.4 uruchomiony lokalnie, ten sam plik workflowu.

## W pięciu zdaniach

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

## Eksperymenty

| Eksperyment | Workflowy | Wynik |
|---|---|---|
| [**Firma A** — francuski wykonawca instalacji elektrycznych, spółka-córka dużej grupy, ok. 20 mln €](firma-a.md) | radar przetargów (BOAMP) dla rodziny spółek; kontrola podwykonawców w rejestrze Sirene z akceptacją kliknięciem; workflow błędów | ✅ Solvon = n8n |
| [**Firma B** — polski sprzedawca energii z OZE dla firm, średnia firma, duży wolumen](firma-b.md) | przetargi na prąd + ranking zwycięzców (TED); kontrola rozliczeń 15‑min (PSE + atrapa liczników) | ✅ zwykły wolumen identycznie; ❌ Solvon przy 60 tys. punktów; ❌ brak ponawiania |
| [**Radar trendów:** „Czy KSeF to przyjmie?”](radar-ksef.md) | sprawdzacz e-faktury FA(3) przed wysłaniem, odpowiedź po polsku | ✅ odpowiedzi identyczne |
| [**Stałe próby PP-01…PP-04**](../../stale-proby/README.md) | strażnik płatności, zgłoszenie serwisowe, kajaki a pogoda, piekarnia a ceny prądu | ✅ nocny przebieg 3.12: 20/20, Solvon = n8n |

**Obrazki:** [galeria](galeria.md). **Pliki do importu:** [workflowy/](workflowy/README.md).

## Gdzie Solvon wypada gorzej niż n8n (uczciwie)

| Co | Jak bardzo | Co dalej |
|---|---|---|
| Limit 16 MB danych na **jedno uruchomienie** (suma wszystkich kroków) | 60 tys. punktów × 96 odczytów: ❌ (n8n ✅ 10,1 s). Limit jest celowy — chroni darmowy plan przed kosztami — ale komunikat nie mówi, jak go obejść | polski komunikat z podpowiedzią (rozbij pracę na osobne uruchomienia), wyższy limit w planach dla firm |
| Wydajność przy dużej liczbie elementów | 10 tys. punktów: Solvon 5,6 s, n8n 2,2 s | do poprawy |
| „Retry On Fail” razem z „przy błędzie: kontynuuj (wyjście błędu)” | n8n ponawia 3×, Solvon 0× | błąd zgodności — do naprawy |
| Komunikat błędu sieci | Solvon: `getaddrinfo ENOTFOUND …`; n8n: opis po ludzku | błędy po polsku z instrukcją |
| Workflow błędów nieopublikowany | n8n nie pozwala go podpiąć, Solvon przyjmuje bez ostrzeżenia | ostrzeżenie jak w n8n |
| Klocki, których jeszcze nie ma | „usuń duplikaty z poprzednich uruchomień”, XML, bazy danych, e-mail („wyślij i czekaj na odpowiedź”) | kolejne kamienie |

## Co działa tak samo jak w n8n

Paginacja HTTP, pętle w partiach z pauzą, łączenie strumieni (Merge), tabele danych („tylko nowe”, zapis, upsert),
czekanie na kliknięcie z limitem czasu, formularz jako wyzwalacz, workflow błędów, kod w JavaScripcie i Pythonie,
zestawienia (Summarize, Sort, Aggregate), wyjście błędu klocka HTTP. Także te same pułapki: filtr tabeli z dwoma
warunkami domyślnie łączy je przez „dowolny warunek”.

## Radar trendów (3.12.2026, skrót)

- **Technologia:** n8n mocno idzie w agentów AI (agenci jako osobny obiekt, serwer MCP z narzędziami do budowy
  workflowów); zapowiadana wersja 3.0.
- **Przepisy:** KSeF od 1.01.2027 także dla najmniejszych firm; we Francji obowiązkowe e-faktury od 1.09.2026/2027;
  AI Act — obowiązki dla systemów wysokiego ryzyka przesuwane na 2027–2028; energia — rozliczenia co 15 minut, czyli
  4× więcej danych u sprzedawców.

## Jak to zbudowano

Solvon: jednorazowa instancja testowa (własna baza, kolejka, magazyn plików, testowa skrzynka pocztowa), konto testowe
tylko w niej. n8n: jednorazowa kopia 2.45.4 z tym samym plikiem workflowu. Maile: HTTP do testowej skrzynki (Mailpit).
Zrzuty w tym repo zrobiliśmy **od nowa z anonimowych wersji workflowów** (3.12.2026 wieczorem); liczby na zrzutach
zgadzają się z opisanymi wyżej, a pomiary czasu w tabelach pochodzą z pomiarów rundy z 3.12.2026 (czasy widoczne
na zrzutach są z innego, pojedynczego przebiegu i mogą się różnić). Na zrzutach Solvona w rogu widać roboczą nazwę
kodu projektu („moj-n8n”) — to nie nazwa produktu.

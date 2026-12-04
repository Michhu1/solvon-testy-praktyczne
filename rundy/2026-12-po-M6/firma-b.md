# Firma B — polski sprzedawca energii z OZE dla firm (runda po M6, 3.12.2026)

**Kim jest (bez nazwy):** polski sprzedawca prądu ze źródeł odnawialnych dla firm i instytucji. **Średnia firma**, ale z **dużym
wolumenem danych**: dziesiątki tysięcy punktów poboru u klientów (typowe dla średniego sprzedawcy), a od 2026 r.
rozliczenia co 15 minut. Ma własnych specjalistów od danych. Wylosowana z otwartej listy firm
europejskich; wszystko poniżej pochodzi z informacji publicznych.

> **Oznaczenia.** **[pewne]** — przeczytane w źródle publicznym. **[przypuszczenie]** — nasz wniosek.

## 1. Czym żyje i czego potrzebuje

- **[pewne]** Sprzedaje prąd firmom i instytucjom w kilku modelach cenowych (giełdowe, stałe, długoterminowe).
- **[pewne]** Rynek: **okres rozliczeniowy 15 minut** na rynku bilansującym (zmiany od 2026) — sprzedawca odpowiada
  finansowo za różnicę między energią zakontraktowaną a pobraną. **KSeF** od 2026 r.
- **[przypuszczenie]** Dane leżą w wielu systemach (liczniki, ERP, CRM, giełdy), a raporty i łączenie danych są
  częściowo ręczne. Przy dziesiątkach tysięcy punktów rozliczenia i reklamacje to w tej branży naturalne wąskie gardło.
- **[przypuszczenie]** Dział sprzedaży do instytucji przegląda przetargi na zakup energii (TED, BZP — otwarte dane).

## 2. Propozycja na skalę tej firmy

Firma ma własnych inżynierów danych, więc **nie dajemy jej „prostego automatu”**. Solvon ma sens w dwóch miejscach:
1. **dla działów biznesowych bez programistów** (sprzedaż do instytucji, rozliczenia, obsługa klienta) — alerty, listy
   zadań i zatwierdzenia szybciej, niż zespół danych zdąży je zbudować;
2. **jako „warstwa działania” nad hurtownią** — ciężkie liczenie zostaje w hurtowni, a Solvon bierze gotowy wynik
   (np. listę podejrzanych liczników) i robi z nim maile, zadania, akceptacje, ponowienia i ślad, kto co kliknął.

| | Wariant tani (zbudowany teraz, bez AI, bez płatnych API) | Wariant pełny (po kolejnych etapach) |
|---|---|---|
| Przetargi | TED (przetargi UE na prąd w Polsce) + wyniki i ranking zwycięzców | + krajowe BZP; + AI czyta specyfikację (MWh, liczba punktów, kary) → szkic wyceny; + ujednolicanie nazw zwycięzców |
| Rozliczenia | ceny RCE z PSE + odczyty liczników (u nas atrapa) → koszty, liczniki, które stoją, skoki, kandydaci na cenę dynamiczną | + odczyt wyników z hurtowni (klocki baz danych); + zadania dla działu rozliczeń z akceptacją korekty; + agent obsługi klienta |
| Koszt | tylko serwer | + tokeny AI; dla wolumenu wyższy limit danych |

**Czemu nie wystarczy prostsze narzędzie [przypuszczenie]:** płatne serwisy monitoringu przetargów dają alerty, ale nie
wyniki z cenami w tabeli firmy ani ranking konkurentów. Narzędzia do przetwarzania danych policzą wolumen, ale nie mają
formularzy, czekania na decyzję człowieka ani maili „zatwierdź”. Narzędzia płatne „za operację” nie udźwigną milionów
odczytów dziennie.

## 3. Co zbudowaliśmy (Solvon i n8n)

1. **Przetargi na prąd i kto je wygrywa (TED)** (18 klocków): dwa równoległe zapytania do TED (nowe przetargi i wyniki),
   „tylko nowe” (tabela), ranking zwycięzców, połączenie obu zestawień, mail; osobny mail, gdy TED nie odpowiada.
   **Wynik (dane z 14 dni):** 17 nowych przetargów, 32 wyniki, 28 pozycji w rankingu. **Solvon = n8n.**
   Ranking jest zniekształcony, bo ta sama firma bywa w danych zapisana różnie (wielkie i małe litery, „Sp. z o.o.”
   i „Sp.zo.o.”) — prawdziwe dane są „brudne”.
2. **Kontrola rozliczeń 15-minutowych** (10 klocków): webhook z dniem i liczbą punktów + wyzwalacz codzienny; ceny RCE
   z PSE; **atrapa** odczytów liczników (5 profili, wstawione awarie); liczenie w kodzie; zapis tylko problemów; mail;
   odpowiedź. Dla 2.12.2026 ceny RCE od 518 do 2 064 zł/MWh — przy umowie 650 zł/MWh nikomu nie opłacała się cena
   dynamiczna (zimą to realny wynik). **Wynik dla 1 000 punktów:** 5 liczników stoi, 2 skoki — **Solvon = n8n.**

### Próba wolumenu — najważniejszy wynik rundy

| Punkty poboru (odczyty 15-min) | Solvon | n8n 2.45.4 |
|---|---|---|
| 1 000 (96 tys.) | 1,4 s ✅ | 1,3 s ✅ |
| 10 000 (960 tys.) | 5,6 s ✅ | 2,2 s ✅ |
| 60 000 (5,76 mln — rząd wielkości średniego sprzedawcy energii) | ❌ błąd: przekroczony limit 16 MB danych | 10,1 s ✅ |

**Solvon wypada tu gorzej.** Ma celowy bezpiecznik: najwyżej 16 MB danych na **całe jedno uruchomienie** (suma
wszystkich kroków; da się podnieść do 256 MB). Chroni darmowy plan przed kosztami, ale:
- komunikat przyszedł po angielsku i nie mówi, co zrobić (pomogłoby rozbicie pracy na osobne uruchomienia, np.
  pod-workflow na partię, albo liczenie w bazie — pętla w tym samym uruchomieniu nie pomoże, bo dane się sumują);
- przy 10 tys. punktów Solvon był ok. **2,5× wolniejszy** od n8n.

### Próba „źródło nie odpowiada” (TED pod złym adresem)

Oba programy idą wyjściem błędu i wysyłają mail „TED nie odpowiada”. Ale **n8n próbuje 3 razy z przerwą 2 s**, a
**Solvon nie ponawia** — mimo tego samego ustawienia „Retry On Fail”. Dzieje się tak, gdy klocek ma jednocześnie
ustawione „przy błędzie: kontynuuj (wyjście błędu)”. Komunikat: Solvon surowy (`getaddrinfo ENOTFOUND …`), n8n opisowy. To błąd
zgodności z n8n — zapisany do naprawy.

## 4. Czego Solvonowi zabrakło

| Brak | Rodzaj |
|---|---|
| „Retry On Fail” nie działa razem z „przy błędzie: kontynuuj (wyjście błędu)” (n8n ponawia) | błąd zgodności z n8n — do naprawy |
| Surowy, angielski komunikat błędu sieci | czytelne błędy po polsku — do naprawy |
| Limit 16 MB na jedno uruchomienie bez podpowiedzi, jak go obejść; 2,5× wolniej niż n8n przy 10 tys. punktów | wydajność i bezpiecznik — do poprawy |
| Klocki baz danych (Postgres, MySQL, MSSQL, Snowflake) do odczytu wyników z hurtowni | 1:1 z n8n — w planie integracji |
| Ujednolicanie nazw firm z wyników przetargów | pomysł ponad n8n |
| AI do czytania specyfikacji przetargu i do obsługi klienta | w planie (etap agentów AI) |

## 5. Wnioski

- **Radar zamówień publicznych** w wersji „sprzedawca energii”: przetargi + wyniki + ranking cen konkurentów.
- **Ujednolicanie nazw firm** („to ta sama firma”): najpierw po NIP/KRS z rejestrów, bez nich — podobieństwo nazw,
  później z AI. Przydaje się wszędzie, gdzie dane przychodzą z zewnątrz.
- **Tryb dużych danych:** gdy uruchomienie przekracza limit — polski komunikat „rozbij pracę na osobne uruchomienia”
  z przyciskiem, który wstawia pod-workflow na partię; licznik rozmiaru danych; wyższy limit w planach dla firm.
- Dla firmy z własnym zespołem danych Solvon wygrywa jako **narzędzie działów** i warstwa „działania” nad hurtownią —
  nie jako miejsce na miliony wierszy.

## 6. Rodzaje źródeł (dostęp 3.12.2026)

Strona firmy i jej publiczne raporty · rejestry i agregatory danych o spółkach (fragmenty) ·
ogłoszenia o pracę (fragmenty wyników wyszukiwania) · branżowe serwisy o energii · dokumenty regulatora energetyki
(URE) i operatora sieci (PSE) · serwis Ministerstwa Finansów o KSeF · otwarte dane TED (UE). Linków nie podajemy,
bo zdradzałyby firmę.

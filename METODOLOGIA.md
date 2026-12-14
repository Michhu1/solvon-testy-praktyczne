# Metodologia

Jak powstaje każdy test w tym repozytorium i jak czytać jego wynik.

## Co testujemy

[Solvon](https://github.com/Michhu1/fabryka-agentow) to budowana w Polsce platforma do automatyzacji (workflowów) i
agentów AI. W pierwszym etapie odtwarza działanie [n8n](https://n8n.io): te same klocki, ten sam format plików. Dlatego
każdy workflow uruchamiamy **w Solvonie i w n8n** (wersja podana w nagłówku testu) i porównujemy wyniki. n8n jest punktem
odniesienia, nie konkurencją do pokonania.

## Skąd firmy

1. **Losowanie warstwowe** z otwartej puli ok. 20 000 firm europejskich (rejestr LEI — GLEIF, uzupełniony z Wikidata): kraj — Polska 50%, sąsiedzi 20%,
   reszta Europy 30%; wielkość — mikro, mała, średnia, duża po 25%; branże po równo (finanse najwyżej raz na 10 losowań).
   Firmy się nie powtarzają. Wielkość i branżę ustalamy po pierwszym researchu.
2. **Research tylko z publicznych źródeł**: rejestry firm, strona firmy, raporty, ogłoszenia o pracę, otwarte dane
   (zamówienia publiczne, ceny energii, wykaz podatników VAT). Każdy fakt ma oznaczenie **[pewne]** (przeczytane w
   źródle) albo **[przypuszczenie]** (nasz wniosek).
3. **Rozwiązanie na skalę tej firmy**: dużej firmie nie dajemy workflowu z czterech klocków, mikrofirmie nie dajemy
   systemu dla korporacji. Dane wewnętrzne firmy (np. listy kontrahentów, odczyty liczników) to **atrapy**, opisane przy
   każdym workflowie.

Nie kontaktujemy się z firmami i nie używamy ich danych niepublicznych. „Problemy” w danych testowych są celowo
wstawionymi przykładami i nie mówią niczego o prawdziwej firmie. Maile trafiają do testowej skrzynki (Mailpit), nie
wychodzą na zewnątrz.

**Radar trendów** to wyjątek: zamiast wylosowanej firmy bierzemy świeży problem z przepisów albo rynku (np. KSeF dla
mikrofirm) i typową firmę, której dotyczy.

## Tryby

| Tryb | Kto buduje | Co to znaczy |
|---|---|---|
| runda ręczna | człowiek z pomocą AI, po każdym etapie budowy Solvona | starannie zbudowane workflowy, pełny opis |
| noc (automat) | automat na serwerze testowym, co noc, model AI przez API | firma, research, projekt i budowa bez człowieka; pokazuje też, gdzie automat sobie nie radzi |
| radar trendów | jak runda ręczna | problem z przepisów lub rynku zamiast wylosowanej firmy |

## Jak oceniamy

Każdy workflow dostaje jeden werdykt z **mierzalnym powodem** (liczby, różnice, komunikat):

| Znak | Werdykt | Kiedy |
|---|---|---|
| ✅ | działa 1:1 jak w n8n | ten sam wynik węzeł po węźle (albo te same liczby i treść) w Solvonie i n8n |
| ⚠️ | działa z obejściem | wynik ten sam, ale trzeba było obejść brak w Solvonie (np. kod zamiast brakującego klocka) |
| ❌ | błąd albo brak w Solvonie | inny wynik, błąd, wyraźnie gorsza wydajność albo brak klocka bez obejścia |
| ⏭️ | automat nie zbudował | model AI w nocnym automacie nie zbudował działającego workflowu — to **błąd automatu testów, nie Solvona** |

Werdykt opisuje stan **w dniu testu**. Co poprawiliśmy później, piszemy w „Co z tego wynikło” (np. „naprawione
4.12.2026”). Repozytorium z kodem Solvona jest prywatne, więc zamiast linków do zmian podajemy datę i opis.

**Czy robi, co miał:** samo „uruchamia się bez błędu” nie wystarcza. Sprawdzamy, czy wynik ma sens dla człowieka (np.
czy w wyniku nie zgubiły się dane). Workflow, który działa, ale daje zły wynik, nie dostaje ✅.

## Skąd liczby

- **Wyniki workflowów** (liczba dopasowań, maili, błędów) — z prawdziwego wykonania na danych testowych, widoczne na
  zrzutach.
- **„Przed → po”** (oszczędność czasu) — zawsze z podstawą rachunku, np. „50 podwykonawców × 5 min = ok. 4 h tygodniowo”.
  To szacunek, nie pomiar w firmie.
- **Czas i koszt AI jednego uruchomienia** — zmierzone w teście. Osobno podajemy koszt automatu, który test zbudował
  (tokeny modelu w nocnym automacie), bo nie płaci go użytkownik workflowu.
- Ceny planów i obietnice — nie podajemy.

## Co pokazujemy, a co ukrywamy

Pokazujemy nazwy firm, marek i miast, dane z rejestrów firm i wszystko, co publiczne. **Ukrywamy tylko dane wrażliwe
osób**: PESEL i inne numery osobiste, numery dowodów i paszportów, numery kont, prywatne e-maile i telefony, imiona i
nazwiska osób spoza oficjalnych ról w firmie, klucze i hasła. Automat publikacji sprawdza każdy tekst, plik i zrzut;
gdy coś takiego zostanie, publikacja się zatrzymuje.

## Zrzuty

Każdy workflow ma komplet zdjęć z prawdziwego wykonania:

1. **Widok prezesa** (zawsze pierwszy) — to, co dostaje człowiek: mail, raport, tabela, odpowiedź — z prawdziwymi
   liczbami i podpisem „co z tego wynika”.
2. **Jak wygląda** — całe płótno po wykonaniu, Solvon i n8n obok siebie.
3. **Od środka** — okno ustawień każdego węzła.
4. **Od kodu** — każdy węzeł z kodem: zrzut i ten sam kod jako tekst.
5. **Output** — dane wyjściowe kluczowych węzłów.

Raport, któremu czegoś brakuje (zdjęcia, opis, plik), jest w [spisie eksperymentów](eksperymenty/INDEX.md) jako
„niekompletny” i nie trafia na stronę główną.

## Pliki do importu

Każdy workflow jest w `eksperymenty/<test>/workflowy/` w formacie n8n — działa w n8n i w Solvonie („Importuj z pliku”).
Licencja workflowów: MIT ([LICENSE-MIT](LICENSE-MIT)); teksty i zrzuty: CC BY 4.0 ([LICENSE](LICENSE)).

## Od 14.12.2026: noce OpenBota

Od 14 grudnia 2026 pełny cykl nocnych testów praktycznych prowadzi samodzielnie agent AI (OpenBot), a wcześniejszy automat nocny został wyłączony. Każdej nocy agent losuje prawdziwą firmę z Europy bez powtórek (ok. połowa z otwartej puli europejskiej, połowa z budowanej listy polskich firm; w rozkładzie ok. 50% Polska, 20% sąsiedzi i 30% reszta Europy, z rotacją wielkości i branż) i przeprowadza research wyłącznie z publicznych źródeł (KRS, sprawozdania finansowe, Biała Lista VAT, VIES, przetargi, ogłoszenia o pracę, strona firmy i regulacje). Na tej podstawie przygotowuje spójny zestaw danych testowych w tabelach Data Tables i buduje 5 workflowów o rosnącej złożoności: 1 łatwy (5–8 węzłów), 1 średni (10–16 węzłów) oraz 3 mocno zaawansowane (60–100 węzłów, wielofazowe, z walidacją, idempotencją, obsługą błędów i co najmniej dwa z AI lub sub-workflowem). Każdy działający workflow z Solvona jest następnie eksportowany bez zmian do wzorcowego n8n 2.45.4, uruchamiany na identycznych danych i porównywany węzeł po węźle (werdykty: ✅ 1:1, ⚠️ drobne różnice, ❌ różnica w działaniu, — nie porównano). Wyniki trafiają do folderu `openbot/` wraz z kompletem zrzutów ekranu (widok prezesa, płótna Solvona i n8n, wyjścia węzłów, ustawienia i galeria nocy), plikami JSON do importu oraz zaktualizowaną stroną główną repozytorium — po wcześniejszym sprawdzeniu i usunięciu wszelkich danych wrażliwych.

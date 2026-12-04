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

## Rundy

| Runda | Co sprawdzaliśmy | Wynik w skrócie |
|---|---|---|
| [Grudzień 2026, po kamieniu M6](rundy/2026-12-po-M6/README.md) | francuski wykonawca instalacji elektrycznych (przetargi, podwykonawcy), polski sprzedawca energii (przetargi, rozliczenia 15‑min, duży wolumen), sprawdzacz e-faktury KSeF | w zwykłych zadaniach **Solvon = n8n**; przy bardzo dużych danych i ponawianiu prób **Solvon gorzej** |

Stałe próby automatu: [stale-proby/](stale-proby/README.md).

## Jak czytać

- Każda runda ma `README.md` (opis i wnioski), opisy eksperymentów, [galerię zrzutów](rundy/2026-12-po-M6/galeria.md)
  i katalog `workflowy/` z plikami do zaimportowania.
- Zrzuty: `plotno-*` — jak workflow wygląda w edytorze; `wykonanie-*` — prawdziwe uruchomienie (liczby na strzałkach
  to liczba elementów, które przeszły między klockami); `mail-wynik` — co dostał człowiek na końcu.
- **Pliki workflowów** są w formacie n8n — działają w n8n i w Solvonie („Importuj z pliku”). Przed uruchomieniem trzeba
  podstawić identyfikatory tabel i adres skrzynki testowej (opis w `workflowy/README.md` każdej rundy).

## Licencja

- Teksty i obrazy: **CC BY 4.0** (możesz kopiować i zmieniać, podając źródło) — plik [LICENSE](LICENSE).
- Pliki workflowów (`*.workflow.json`) i dane testowe (`*.json`, `*.xml`): **MIT** — plik [LICENSE-MIT](LICENSE-MIT).

n8n to znak towarowy n8n GmbH; Solvon nie jest z nim powiązany. Zrzuty n8n pochodzą z wersji 2.45.4 uruchomionej
lokalnie, bez logo.

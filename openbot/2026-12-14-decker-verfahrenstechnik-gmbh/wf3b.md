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


Dane do odtworzenia testu: [schematy i rekordy czterech tabel](workflowy/wf-03b-dane-testowe.json). Początkowa paczka daje 14 zamkniętych spraw; piętnasta została zamknięta po osobnym teście formularza i późniejszej odpowiedzi.

Ograniczenia wdrożeniowe: wykonania muszą być sekwencyjne. W tej wersji nie sprawdzono równoczesnego przetwarzania ani zmiany kwot sprawy po zatwierdzeniu. Formularz nie ma kontroli uprawnień produkcyjnych. Wiadomość i czynność ERP są wpisami w dzienniku testowym, nie dostarczeniem do zewnętrznego systemu. Tego przykładu nie należy uruchamiać jako gotowej obsługi pieniędzy.

# PP-04 — Piekarnia i ceny prądu (niekonwencjonalna)

**Dla kogo:** mała piekarnia rzemieślnicza z elektrycznym piecem (ok. 36 kW) i umową z ceną dynamiczną
(cena prądu zmienia się co 15 minut, jak RCE z PSE). Właściciel sam planuje pracę, nie ma informatyka.

**Po co:** piec przez 3 godziny zużywa ok. 108 kWh. Ceny w ciągu doby różnią się nawet kilkukrotnie (w nocy
i w słoneczne południe bywają bardzo niskie, rano i wieczorem wysokie). Przesunięcie pieczenia o 2–3 godziny
to kilka złotych dziennie, czyli kilkaset do ponad tysiąca złotych rocznie — bez żadnej inwestycji.

**Co robi workflow** (`plan-pieczenia.workflow.json`):
1. Codziennie o 14:30 (albo przez webhook „uruchom teraz” z dniem) bierze ceny RCE z PSE na jutro (96 kwadransów). W próbie automatu: plan na dziś — nocą ceny na jutro jeszcze nie istnieją.
2. Sprawdza w tabeli, czy na ten dzień już jest plan — jeśli tak, odpowiada „JUZ_ZAPLANOWANE” i nic nie dubluje.
3. Kod (JS) szuka najtańszego ciągłego okna 3 h między 2:00 a 12:00 i liczy oszczędność wobec stałego startu
   o 4:00.
4. Zapisuje plan w tabeli danych i wysyła mail do piekarza (przez API Mailpit — węzeł Send Email wchodzi w M11).
5. W niedzielę (albo `{"tryb": "podsumowanie"}`) — mail z podsumowaniem ostatnich 7 dni.
6. Gdy PSE nie odpowiada (503 albo cisza > 15 s): odpowiedź `ZRODLO_NIEDOSTEPNE` (503), bez błędu wykonania.

**Dane:** ceny RCE z `api.raporty.pse.pl` (publiczne, bez klucza). Tabela startuje z planami 6 poprzednich
dni (`dane/plany.json`, daty względne). Nagranie źródła: `testy-praktyczne/zrodla/pse/`.

**Co sprawdza automat:** plan w godzinach pracy pieca, jeden mail z planem i jeden z podsumowaniem, drugie
uruchomienie nic nie zmienia, awarie PSE obsłużone, brak danych osób w tabeli; Solvon = n8n.

**Wnioski do oceny (E-M6):** brak węzła Send Email (mail przez HTTP); brak gotowego węzła „ceny energii”
(PSE/ENTSO-E) — pomysł na pakiet branżowy dla piekarni, chłodni, pralni.

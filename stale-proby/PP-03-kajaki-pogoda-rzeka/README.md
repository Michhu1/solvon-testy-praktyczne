# PP-03 — Kajaki a pogoda i rzeka (niekonwencjonalna)

**Dla kogo:** wypożyczalnia kajaków i organizator spływów (2–3 osoby, sezon i zimowe spływy „dla morsów”). Kilka
grup dziennie na różnych rzekach w Polsce, zaliczki wpłacone z góry.

**Po co:** wieczorem przed spływem ktoś musi sprawdzić ostrzeżenia IMGW (mróz, burze, wiatr), ostrzeżenia
hydrologiczne (wezbranie, susza) i stan wody na wodowskazie przy trasie — dla każdej trasy osobno — a potem
napisać do grup i rozliczyć zaliczki. To pół godziny klikania na stronie IMGW i łatwo przeoczyć ostrzeżenie dla
jednego powiatu. Błąd kosztuje: wywrotka w mrozie albo przy wysokiej wodzie to realne zagrożenie.

**Co robi** (`splywy.workflow.json`):
1. Codziennie o 18:00 (albo webhookiem z dniem) bierze spływy na jutro z tabeli danych.
2. Pobiera z IMGW (dane publiczne, bez klucza) ostrzeżenia meteo, ostrzeżenia hydrologiczne i bieżące stany wód.
3. Kod JS zbiera dla każdej trasy: ostrzeżenia jej powiatu (TERYT), ostrzeżenia hydro dla jej rzeki, pomiar
   z jej wodowskazu.
4. **Reguły w Pythonie** (węzeł Code): mróz albo ostrzeżenie ≥ 2 stopnia → `ODWOŁANY`; stan ostrzegawczy, susza,
   za płytko (poniżej minimum trasy), brak pomiaru → `KRÓTSZA TRASA`; stan alarmowy → `ODWOŁANY`; inaczej
   `BEZ ZMIAN`. Każdy powód zapisany słowami dla klienta.
5. Decyzje do tabeli, odpowiedź z podsumowaniem, maile do grup (odwołanie ze zwrotem zaliczki, zmiana trasy,
   „do zobaczenia”), zwroty do tabeli.
6. IMGW nie odpowiada → `DO DECYZJI` i mail do biura „zdecyduj ręcznie” (nie odwołujemy w ciemno).

**Dane:** prawdziwe ostrzeżenia i stany wód IMGW z 30.11.2026 (nagrania `testy-praktyczne/zrodla/imgw/`:
silny mróz w małopolskim, susza hydrologiczna na Wdzie). Trasy, grupy i zaliczki fikcyjne (`dane/splywy.json`,
adresy `.test`). Na żywo dane zmieniają się co godzinę — sprawdzamy tylko niezmienniki (każdy spływ ma decyzję,
każda grupa jeden mail).

**Wnioski do oceny (E-M6):** Python w Code nie pozwala na importy (nawet `datetime`) — daty jako tekst; brak
węzła IMGW (pakiet branżowy turystyka/rolnictwo/budowa); 913 stacji w jednej odpowiedzi — przydałby się filtr po
stronie źródła; mail przez HTTP do M11.

# Firma A — francuski wykonawca instalacji elektrycznych (runda po M6, 3.12.2026)

**Kim jest (bez nazwy):** spółka-córka dużej międzynarodowej grupy budowlano-energetycznej, wykonawca instalacji
elektrycznych we Francji, ok. 20 mln € przychodu rocznie, zatrudnienie niepubliczne. Grupa działa przez wiele osobnych
spółek regionalnych o podobnym profilu (elektryka, oświetlenie ulic, sygnalizacja, ochrona przeciwpożarowa).
Wylosowana z otwartej listy firm europejskich; wszystko poniżej pochodzi z informacji publicznych.

> **Oznaczenia.** **[pewne]** — przeczytane w źródle publicznym. **[przypuszczenie]** — nasz wniosek.
> O samej wylosowanej spółce publicznie wiadomo niewiele, więc część wniosków opiera się na branży i grupie.

## 1. Czym żyje i czego potrzebuje

- **[pewne]** Spółki tej grupy regularnie wygrywają **zamówienia publiczne** — w otwartych danych francuskiego dziennika
  zamówień (BOAMP) są ich setki, kilkadziesiąt w samym 2026 r. (oświetlenie ulic, sygnalizacja tramwajowa, sieci
  światłowodowe).
- **[pewne]** W ogłoszeniach o pracę w tym zawodzie wymagane są programy do projektowania instalacji i pakiet biurowy;
  nazwa systemu zarządzania (ERP) nie jest publiczna.
- **[pewne]** Francja wprowadza **obowiązkowe e-faktury**: odbiór dla wszystkich firm od 1.09.2026, wystawianie dla dużych
  i średnich od 1.09.2026, dla małych od 1.09.2027.
- **[przypuszczenie]** Codzienna praca handlowca: przeglądanie przetargów i pilnowanie terminów. Codzienna praca działu
  zgodności: sprawdzanie podwykonawców (czy firma działa, czy ma właściwą branżę i kwalifikacje). We Francji
  zleceniodawca ma ustawowy obowiązek okresowo sprawdzać podwykonawców (do potwierdzenia u prawnika).

## 2. Propozycja na skalę tej firmy

**Skala:** nie „jeden wielki koncern” i nie „jedna mała spółka”, tylko **rodzina spółek regionalnych** — te same
procesy w wielu osobnych spółkach. Rozwiązanie robi się raz, a każda spółka to **wiersz w tabeli** (region + rodzaj
robót + adres), nie kopia workflowu.

| | Wariant tani (zbudowany teraz, bez AI, bez płatnych API) | Wariant pełny (po kolejnych etapach) |
|---|---|---|
| Przetargi | BOAMP, profile spółek w tabeli, tylko nowe, jeden mail na spółkę, „pilne” przy terminie ≤ 10 dni | + AI czyta dokumenty przetargu i ocenia, czy pasuje; + ceny i wyniki konkurentów; + akceptacja „startujemy?” |
| Podwykonawcy | rejestr firm Sirene: czy działa, branża, kwalifikacja RGE; blokada po kliknięciu | + zaświadczenia o składkach; + przypomnienia; + agent z przeglądarką do portali bez API |
| Koszt | tylko serwer | + tokeny AI |

**Szacunek korzyści [przypuszczenie]:** przegląd przetargów to (zakładamy) 30–45 min dziennie na spółkę — przy pięciu
spółkach ok. 50 h miesięcznie; po automacie kilka minut na przeczytanie maila. Kontrola 50 podwykonawców co tydzień to
ok. 4 h ręcznego sprawdzania; po automacie mail tylko o zmianach na gorsze.

**Czemu nie wystarczy prostsze narzędzie:** BOAMP ma darmowe alerty mailowe — dobre dla jednej osoby, ale nie
rozdzielą ogłoszeń między spółki, nie pamiętają, co już wysłano, i nie łączą się z resztą procesu. W narzędziach
płatnych „za krok” pętle, czekanie 3 dni na decyzję i partie z przerwą robią się drogie.

## 3. Co zbudowaliśmy (Solvon i n8n)

1. **Radar przetargów BOAMP** (11 klocków): co rano + ręcznie; profile 5 spółek z tabeli (atrapa); BOAMP z
   **paginacją** (strony po 100); dopasowanie w kodzie; „tylko nowe” (tabela); zapis; zestawienie na spółkę; mail;
   osobny mail, gdy BOAMP nie odpowiada.
   **Wynik:** 250 ogłoszeń → 118 dopasowań → 5 maili; drugie uruchomienie: 0. **Solvon = n8n** (te same liczby i treść).
2. **Kontrola podwykonawców** (22 klocki): 3 wyzwalacze (co tydzień, ręcznie, **formularz** „nowy podwykonawca”);
   pętla po 5 z pauzą 1 s; suma kontrolna numeru SIREN; rejestr Sirene z ponawianiem; ocena; zapis statusów;
   filtr „zmiana na gorsze”; mail z linkami **TAK / NIE**; **czekanie do 3 dni** na kliknięcie; blokada w tabeli.
   **Wynik:** 8 pozycji → 4 problemy → mail → „TAK” → 4 zablokowane. **Solvon = n8n.**
3. **Workflow błędów** (mail do IT, gdy automat się wywróci), podpięty do obu.

Lista „podwykonawców” w publicznej wersji to: cztery firmy elektryczne z rejestru (wynik „OK”), urząd miasta
(„inna branża”), dawny urząd regionu zamknięty przy połączeniu regionów w 2016 r. („zamknięta”) i dwa fałszywe
numery. Nie twierdzimy, że którakolwiek z nich jest czyimś podwykonawcą; statusy pokazują tylko, jak działa sprawdzanie.

**Co wyszło po drodze (w obu programach tak samo):**
- Filtr tabeli z dwoma warunkami domyślnie łączy je przez „dowolny warunek” — przez to pierwszy test „tylko nowe”
  wyrzucał wszystko. Trzeba ustawić „wszystkie warunki”. Pułapka dla początkujących (ten sam domyślny wybór w n8n).
- Adres wznowienia czekania jest podpisany (`?signature=…`), więc własny parametr dokleja się przez `&`.
- n8n nie pozwala podpiąć nieopublikowanego workflowu błędów; Solvon przyjął go bez ostrzeżenia.

## 4. Czego Solvonowi zabrakło

| Brak | Rodzaj |
|---|---|
| Klocek „Usuń duplikaty — pomiń widziane w poprzednich uruchomieniach” jeszcze nie działa (obeszliśmy to tabelą) | do zrobienia 1:1 z n8n |
| Mail „wyślij i czekaj na TAK/NIE” (w n8n jest w klocku Send Email; u nas linki składa się ręcznie) | 1:1, przyjdzie z klockiem e-mail |
| AI do oceny dokumentów przetargu | w planie (etap agentów AI) |
| Jeden workflow dla wielu spółek grupy z osobnymi wynikami i uprawnieniami | pomysł ponad n8n |

## 5. Wnioski

- **Radar zamówień publicznych jako gotowy wzór** — dla każdej firmy, która sprzedaje instytucjom. Działa pierwszego
  dnia na otwartych danych (polskie BZP, unijne TED, francuski BOAMP), bez kluczy.
- **Strażnik kontrahentów w rejestrach** (Sirene, KRS/CEIDG, GLEIF, VIES) — rozszerzenie strażnika płatności.
- **„Mozaika” — jeden workflow, wiele spółek lub oddziałów**: profile jako dane, wyniki i uprawnienia osobno.
- Dla spółki-córki dużej grupy Solvon ma sens jako **narzędzie działu** (handlowcy, zgodność) obok systemów grupy, a nie
  jako zamiennik ERP.

## 6. Rodzaje źródeł (dostęp 3.12.2026)

Rejestr podmiotów prawnych (GLEIF, otwarte API) · państwowy rejestr firm Francji (otwarte API, tylko dane spółek, bez
osób) · agregatory danych finansowych (fragmenty wyników wyszukiwania) · strona grupy i encyklopedia (historia,
marki) · otwarte dane dziennika zamówień publicznych Francji (BOAMP) · ogłoszenia o pracę i opinie pracowników
(fragmenty) · serwis rządowy Francji o e-fakturach. Linków nie podajemy, bo zdradzałyby firmę.

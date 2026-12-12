# Respect Energy S.A. — przetargi na prąd i kontrola rozliczeń 15-minutowych

> runda ręczna · 3 grudnia 2026 · ❌ 2

| | |
|---|---|
| Firma | [Respect Energy S.A.](https://respect.energy) — Polska · energetyka: sprzedaż prądu z OZE dla firm · średnia (165 osób w spółce, ok. 380 w grupie), duży wolumen danych |
| Tryb | runda ręczna |
| Data | 3 grudnia 2026 |
| Wersje | Solvon M6 (3.12.2026) · n8n 2.45.4 |
| Koszt automatu testów | runda ręczna, bez AI — tylko serwer |

**Spis treści:** [W 5 zdaniach](#w-5-zdaniach) · [Firma i problem](#firma-i-problem) · [Rozwiązanie](#rozwiązanie-w-jej-skali) · [1. Przetargi na prąd i kto je wygrywa (TED)](#1-przetargi-na-prąd-i-kto-je-wygrywa-ted) · [2. Kontrola rozliczeń 15-minutowych](#2-kontrola-rozliczeń-15-minutowych) · [Wnioski](#wnioski)

Legenda: ✅ działa 1:1 jak w n8n · ⚠️ działa z obejściem · ❌ błąd albo brak w Solvonie · ⏭️ automat nie zbudował (to błąd automatu testów, nie Solvona).

## W 5 zdaniach

1. Respect Energy S.A. z Warszawy sprzedaje firmom i instytucjom prąd w 100% z odnawialnych źródeł, ma własne farmy i od 2026 r. rozlicza się na rynku co 15 minut.
2. Firma ma własnych inżynierów danych, więc nie dajemy jej prostego automatu, tylko narzędzie dla działów bez programistów i warstwę „działania” nad hurtownią danych.
3. Zbudowaliśmy radar przetargów na prąd z rankingiem zwycięzców (otwarte dane TED) oraz kontrolę rozliczeń 15-minutowych z cenami RCE z PSE i atrapą odczytów liczników.
4. Przy zwykłym wolumenie Solvon daje te same liczby co n8n (17 przetargów, 32 wyniki, 28 pozycji rankingu; 5 stojących liczników i 2 skoki na 1 000 punktów), ale przy 60 tys. punktów zatrzymał się na limicie 16 MB, a przy niedostępnym TED nie ponawiał zapytań.
5. Oba braki poprawiliśmy dzień później (ponawianie jak w n8n, polski komunikat z podpowiedzią przy limicie), a wniosek to tryb dużych danych i ujednolicanie nazw firm jako przyszłe funkcje.

## Firma i problem

- **[pewne]** Respect Energy S.A. (KRS 0000759658, Warszawa) sprzedaje prąd z OZE małym i średnim firmom oraz dużym odbiorcom i instytucjom, w modelach: ceny giełdowe, transze, stała cena, długoterminowe umowy z konkretną farmą (cPPA).
- **[pewne]** Własne farmy: ok. 282 MW (raport ESG 2024); handel gwarancjami pochodzenia ponad 50 TWh w latach 2021–2024; usługi bilansujące i magazyny energii.
- **[pewne]** Spółka: 165 osób w 2024 r., grupa ok. 380; w ogłoszeniach o pracę: Snowflake, Airflow, Power BI, Python.
- **[pewne]** Od 2026 r. okres rozliczeniowy na rynku bilansującym to 15 minut (4× więcej danych niż godzinowo), a sprzedawca odpowiada finansowo za różnicę między energią zakontraktowaną a pobraną. Od 2026 r. obowiązuje też KSeF.
- **[przypuszczenie]** Dane leżą w wielu systemach (liczniki, ERP, CRM, giełdy), a przy dziesiątkach tysięcy punktów poboru rozliczenia i reklamacje są naturalnym wąskim gardłem; dział sprzedaży do instytucji przegląda przetargi na zakup energii.

> **[pewne]** = przeczytane w źródle publicznym, **[przypuszczenie]** = nasz wniosek.

## Rozwiązanie w jej skali

Solvon ma sens w dwóch miejscach: (1) dla działów biznesowych bez programistów (sprzedaż do instytucji, rozliczenia, obsługa klienta) — alerty, listy zadań i zatwierdzenia szybciej, niż zespół danych zdąży je zbudować; (2) jako warstwa działania nad hurtownią — ciężkie liczenie zostaje w hurtowni, a Solvon bierze gotowy wynik i robi z nim maile, zadania, akceptacje i ślad, kto co kliknął. Wariant tani (zbudowany): bez AI i bez płatnych API. Wariant pełny: krajowe BZP, AI czyta specyfikację przetargu i szkicuje wycenę, odczyt wyników z hurtowni klockami baz danych.

| # | Workflow | Werdykt | Co daje | Przed → po |
|---|---|---|---|---|
| 1 | [Przetargi na prąd i kto je wygrywa (TED)](#1-przetargi-na-prąd-i-kto-je-wygrywa-ted) | ❌ | Dział sprzedaży do instytucji dostaje codziennie mail z nowymi przetargami na prąd w Polsce i rankingiem, kto wygrywa i za ile. | ręczne przeglądanie TED i zestawianie wyników w arkuszu → jeden mail dziennie z gotowym rankingiem |
| 2 | [Kontrola rozliczeń 15-minutowych](#2-kontrola-rozliczeń-15-minutowych) | ❌ | Dział rozliczeń codziennie dostaje listę liczników, które stoją, skoków zużycia i klientów, którym opłaciłaby się cena dynamiczna. | ręczne wyszukiwanie anomalii w raportach z hurtowni → mail tylko z problemami i zapis w tabeli |

### 1. Przetargi na prąd i kto je wygrywa (TED)

**❌ błąd albo brak w Solvonie** — zwykłe uruchomienie identyczne jak w n8n (17 przetargów, 32 wyniki, 28 pozycji rankingu), ale przy niedostępnym TED n8n ponawia 3 razy, a Solvon ani razu — błąd zgodności (poprawiony 4.12)

**Co daje:** Dział sprzedaży do instytucji dostaje codziennie mail z nowymi przetargami na prąd w Polsce i rankingiem, kto wygrywa i za ile.

**Przed → po:** ręczne przeglądanie TED i zestawianie wyników w arkuszu → jeden mail dziennie z gotowym rankingiem

<a href="zrzuty/wf-01-prezes.png"><img src="zrzuty/wf-01-prezes.png" width="900" alt="Mail do działu przetargów: nowe przetargi na prąd i ranking zwycięzców z 14 dni"></a>

*Mail do działu przetargów: nowe przetargi na prąd i ranking zwycięzców z 14 dni* **Co z tego wynika:** widać, kto wygrywa przetargi na energię i ile ich jest; ranking jest zniekształcony, bo ta sama firma bywa w danych zapisana różnie.

**Co robi:**

1. Codziennie o 6:30 pyta równolegle TED o nowe przetargi na energię w Polsce i o wyniki przetargów.
2. Porządkuje ogłoszenia w kodzie i zapisuje tylko nowe (tabela „przetargi_energia”).
3. Z wyników wyciąga zwycięzców i zapisuje je w tabeli „wyniki_rynku”.
4. Liczy ranking sprzedawców od największych i łączy oba zestawienia.
5. Wysyła mail do działu przetargów; gdy TED nie odpowiada, osobny mail z ostrzeżeniem.

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| węzeł „Parametry”: od: 20261127; mailDo: przetargi@respect-energy.test | węzeł „Treść maila”: temat: Przetargi na prąd: 13 nowych, ranking 38 sprzedawców | węzeł „Treść maila”: temat: Przetargi na prąd: 13 nowych, ranking 38 sprzedawców |

**Jak wygląda** (po wykonaniu):

| Solvon | n8n 2.45.4 |
|---|---|
| <a href="zrzuty/wf-01-plotno-solvon.png"><img src="zrzuty/wf-01-plotno-solvon.png" width="440" alt="Płótno Solvona"></a> | <a href="zrzuty/wf-01-plotno-n8n.png"><img src="zrzuty/wf-01-plotno-n8n.png" width="440" alt="Płótno n8n"></a> |

**Od środka** (ustawienia węzłów):

*Codziennie 6:30 — harmonogram*

<a href="zrzuty/wf-01-wezel-01.png"><img src="zrzuty/wf-01-wezel-01.png" width="760" alt="Ustawienia: Codziennie 6:30"></a>

*Uruchom teraz — start ręczny*

<a href="zrzuty/wf-01-wezel-02.png"><img src="zrzuty/wf-01-wezel-02.png" width="760" alt="Ustawienia: Uruchom teraz"></a>

*Parametry — ustawienie pól*

<a href="zrzuty/wf-01-wezel-03.png"><img src="zrzuty/wf-01-wezel-03.png" width="760" alt="Ustawienia: Parametry"></a>

*TED — nowe przetargi — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-04.png"><img src="zrzuty/wf-01-wezel-04.png" width="760" alt="Ustawienia: TED — nowe przetargi"></a>

*TED — wyniki przetargów — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-05.png"><img src="zrzuty/wf-01-wezel-05.png" width="760" alt="Ustawienia: TED — wyniki przetargów"></a>

*Uporządkuj ogłoszenia — kod*

<a href="zrzuty/wf-01-wezel-06.png"><img src="zrzuty/wf-01-wezel-06.png" width="760" alt="Ustawienia: Uporządkuj ogłoszenia"></a>

<details><summary>Pozostałe węzły (12)</summary>

*Tylko nowe — tabela danych*

<a href="zrzuty/wf-01-wezel-07.png"><img src="zrzuty/wf-01-wezel-07.png" width="760" alt="Ustawienia: Tylko nowe"></a>

*Zapisz przetarg — tabela danych*

<a href="zrzuty/wf-01-wezel-08.png"><img src="zrzuty/wf-01-wezel-08.png" width="760" alt="Ustawienia: Zapisz przetarg"></a>

*Zestaw nowych — zebranie w całość*

<a href="zrzuty/wf-01-wezel-09.png"><img src="zrzuty/wf-01-wezel-09.png" width="760" alt="Ustawienia: Zestaw nowych"></a>

*Kto wygrał — kod*

<a href="zrzuty/wf-01-wezel-10.png"><img src="zrzuty/wf-01-wezel-10.png" width="760" alt="Ustawienia: Kto wygrał"></a>

*Zapisz wynik rynku — tabela danych*

<a href="zrzuty/wf-01-wezel-11.png"><img src="zrzuty/wf-01-wezel-11.png" width="760" alt="Ustawienia: Zapisz wynik rynku"></a>

*Ranking sprzedawców — zestawienie*

<a href="zrzuty/wf-01-wezel-12.png"><img src="zrzuty/wf-01-wezel-12.png" width="760" alt="Ustawienia: Ranking sprzedawców"></a>

*Od największych — sortowanie*

<a href="zrzuty/wf-01-wezel-13.png"><img src="zrzuty/wf-01-wezel-13.png" width="760" alt="Ustawienia: Od największych"></a>

*Ranking — zebranie w całość*

<a href="zrzuty/wf-01-wezel-14.png"><img src="zrzuty/wf-01-wezel-14.png" width="760" alt="Ustawienia: Ranking"></a>

*Oba zestawienia — łączenie*

<a href="zrzuty/wf-01-wezel-15.png"><img src="zrzuty/wf-01-wezel-15.png" width="760" alt="Ustawienia: Oba zestawienia"></a>

*Treść maila — kod*

<a href="zrzuty/wf-01-wezel-16.png"><img src="zrzuty/wf-01-wezel-16.png" width="760" alt="Ustawienia: Treść maila"></a>

*Mail do działu przetargów — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-17.png"><img src="zrzuty/wf-01-wezel-17.png" width="760" alt="Ustawienia: Mail do działu przetargów"></a>

*Mail: TED nie odpowiada — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-18.png"><img src="zrzuty/wf-01-wezel-18.png" width="760" alt="Ustawienia: Mail: TED nie odpowiada"></a>

</details>

**Od kodu — „Uporządkuj ogłoszenia”:**

<a href="zrzuty/wf-01-wezel-06.png"><img src="zrzuty/wf-01-wezel-06.png" width="760" alt="Kod: Uporządkuj ogłoszenia"></a>

```js
const teraz = new Date();
const pl = (o) => [].concat(o?.pol ?? o?.mul ?? Object.values(o ?? {})[0] ?? []);
const wynik = [];
for (const n of $input.first().json.notices ?? []) {
  const terminy = (n['deadline-receipt-tender-date-lot'] ?? []).map((d) => d.slice(0, 10)).sort();
  const termin = terminy[0];
  if (!termin) continue;
  const dni = Math.ceil((new Date(termin) - teraz) / 864e5);
  if (dni < 2) continue; // po terminie albo za późno
  const tytul = String(n['notice-title']?.pol ?? '').split(' – ').slice(2).join(' – ');
  const wartosc = Number(n['total-value'] ?? n['estimated-value-lot']?.[0] ?? 0) || null;
  wynik.push({ json: {
    nr: n['publication-number'], zamawiajacy: pl(n['buyer-name']).join('; '), miasto: pl(n['buyer-city']).join(', '),
    tytul, termin, dni, wartosc, pilne: dni <= 7, link: 'https://ted.europa.eu/pl/notice/-/detail/' + n['publication-number'],
  } });
}
return wynik;
```

**Od kodu — „Kto wygrał”:**

<a href="zrzuty/wf-01-wezel-10.png"><img src="zrzuty/wf-01-wezel-10.png" width="760" alt="Kod: Kto wygrał"></a>

```js
const pl = (o) => [].concat(o?.pol ?? o?.mul ?? Object.values(o ?? {})[0] ?? []);
const wynik = [];
for (const n of $input.first().json.notices ?? []) {
  const zwyciezcy = pl(n['winner-name']);
  if (zwyciezcy.length === 0) continue; // unieważniony albo bez nazwy
  const wartosc = (n['tender-value'] ?? []).map(Number).reduce((a, b) => a + b, 0) || Number(n['total-value'] ?? 0) || 0;
  wynik.push({ json: { nr: n['publication-number'], zwyciezca: zwyciezcy[0], zamawiajacy: pl(n['buyer-name']).join('; '), wartosc } });
}
return wynik;
```

**Od kodu — „Treść maila”:**

<a href="zrzuty/wf-01-wezel-16.png"><img src="zrzuty/wf-01-wezel-16.png" width="760" alt="Kod: Treść maila"></a>

```js
const zl = (x) => (x == null ? '—' : Math.round(x).toLocaleString('pl-PL') + ' zł');
const nowe = $json.ogloszenia ?? [];
const ranking = $json.ranking ?? [];
const linie = nowe.map((o) => (o.termin && (new Date(o.termin) - new Date()) / 864e5 <= 7 ? '[PILNE] ' : '') + o.tytul + '\n   ' + o.zamawiajacy + ' (' + o.miasto + '), termin ' + o.termin + ', wartość ' + zl(o.wartosc) + '\n   ' + o.link);
const top = ranking.slice(0, 10).map((r, i) => (i + 1) + '. ' + r.zwyciezca + ' — wygranych: ' + r.count_nr + ', razem ' + zl(r.sum_wartosc));
return [{ json: {
  temat: 'Przetargi na prąd: ' + nowe.length + ' nowych, ranking ' + ranking.length + ' sprzedawców',
  tekst: 'Nowe przetargi na dostawę energii (TED, Polska):\n\n' + (linie.join('\n\n') || 'brak nowych') + '\n\nKto wygrywał przetargi w ostatnich 14 dniach (wg wartości):\n' + (top.join('\n') || 'brak danych') + '\n\nŹródło: TED (Dziennik Urzędowy UE). Automat — eksperyment E-M6.',
} }];
```

**Output:**

*Dane wyjściowe węzła „Treść maila” w Solvonie*

<a href="zrzuty/wf-01-wezel-16.png"><img src="zrzuty/wf-01-wezel-16.png" width="760" alt="Dane wyjściowe węzła „Treść maila” w Solvonie"></a>

*Wykonanie w Solvonie — przebieg z 3.12.2026*

<a href="zrzuty/wf-01-output-solvon.png"><img src="zrzuty/wf-01-output-solvon.png" width="760" alt="Wykonanie w Solvonie — przebieg z 3.12.2026"></a>

*To samo wykonanie w n8n — przebieg z 3.12.2026*

<a href="zrzuty/wf-01-output-n8n.png"><img src="zrzuty/wf-01-output-n8n.png" width="760" alt="To samo wykonanie w n8n — przebieg z 3.12.2026"></a>

**Pliki:** [wf-01.json](workflowy/wf-01.json) (import w Solvonie i n8n) · [dane wejściowe](workflowy/tabele.json)

### 2. Kontrola rozliczeń 15-minutowych

**❌ błąd albo brak w Solvonie** — 1 000 i 10 000 punktów poboru: wynik jak w n8n (10 tys.: Solvon 5,6 s, n8n 2,2 s); 60 000 punktów (5,76 mln odczytów): Solvon staje na limicie 16 MB danych na uruchomienie, n8n liczy w 10,1 s

**Co daje:** Dział rozliczeń codziennie dostaje listę liczników, które stoją, skoków zużycia i klientów, którym opłaciłaby się cena dynamiczna.

**Przed → po:** ręczne wyszukiwanie anomalii w raportach z hurtowni → mail tylko z problemami i zapis w tabeli

<a href="zrzuty/wf-02-prezes.png"><img src="zrzuty/wf-02-prezes.png" width="900" alt="Mail do działu rozliczeń: liczniki, które stoją, i skoki zużycia za 2.12.2026"></a>

*Mail do działu rozliczeń: liczniki, które stoją, i skoki zużycia za 2.12.2026* **Co z tego wynika:** przy cenach RCE od 518 do 2 064 zł/MWh i umowie 650 zł/MWh nikomu nie opłacała się cena dynamiczna — zimą to realny wynik.

**Co robi:**

1. Startuje codziennie o 15:00 (za wczoraj) albo z webhooka z dniem i liczbą punktów.
2. Pobiera z PSE ceny RCE (96 kwadransów) i odczyty liczników (w teście atrapa z wstawionymi awariami).
3. Liczy w kodzie koszty, liczniki, które stoją, skoki i kandydatów na cenę dynamiczną.
4. Zapisuje tylko problemy w tabeli i wysyła mail do działu rozliczeń.
5. Odpowiada na webhook podsumowaniem.

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| dzień 2.12.2026, 1 000 punktów poboru (96 tys. odczytów), umowa 650 zł/MWh | ceny RCE 518–2 064 zł/MWh; 5 liczników stoi, 2 skoki; cena dynamiczna nikomu się nie opłaca | ten sam wynik |

**Jak wygląda** (po wykonaniu):

| Solvon | n8n 2.45.4 |
|---|---|
| <a href="zrzuty/wf-02-plotno-solvon.png"><img src="zrzuty/wf-02-plotno-solvon.png" width="440" alt="Płótno Solvona"></a> | <a href="zrzuty/wf-02-plotno-n8n.png"><img src="zrzuty/wf-02-plotno-n8n.png" width="440" alt="Płótno n8n"></a> |

**Od środka** (ustawienia węzłów):

*Sprawdź dzień (webhook) — webhook*

<a href="zrzuty/wf-02-wezel-01.png"><img src="zrzuty/wf-02-wezel-01.png" width="760" alt="Ustawienia: Sprawdź dzień (webhook)"></a>

*Codziennie 15:00 (za wczoraj) — harmonogram*

<a href="zrzuty/wf-02-wezel-02.png"><img src="zrzuty/wf-02-wezel-02.png" width="760" alt="Ustawienia: Codziennie 15:00 (za wczoraj)"></a>

*Parametry — ustawienie pól*

<a href="zrzuty/wf-02-wezel-03.png"><img src="zrzuty/wf-02-wezel-03.png" width="760" alt="Ustawienia: Parametry"></a>

*PSE — ceny RCE (96 × 15 min) — zapytanie HTTP*

<a href="zrzuty/wf-02-wezel-04.png"><img src="zrzuty/wf-02-wezel-04.png" width="760" alt="Ustawienia: PSE — ceny RCE (96 × 15 min)"></a>

*Odczyty liczników (atrapa) — kod*

<a href="zrzuty/wf-02-wezel-05.png"><img src="zrzuty/wf-02-wezel-05.png" width="760" alt="Ustawienia: Odczyty liczników (atrapa)"></a>

*Policz koszty i anomalie — kod*

<a href="zrzuty/wf-02-wezel-06.png"><img src="zrzuty/wf-02-wezel-06.png" width="760" alt="Ustawienia: Policz koszty i anomalie"></a>

<details><summary>Pozostałe węzły (4)</summary>

*Rozbij problemy — podział na elementy*

<a href="zrzuty/wf-02-wezel-07.png"><img src="zrzuty/wf-02-wezel-07.png" width="760" alt="Ustawienia: Rozbij problemy"></a>

*Zapisz problemy — tabela danych*

<a href="zrzuty/wf-02-wezel-08.png"><img src="zrzuty/wf-02-wezel-08.png" width="760" alt="Ustawienia: Zapisz problemy"></a>

*Mail do działu rozliczeń — zapytanie HTTP*

<a href="zrzuty/wf-02-wezel-09.png"><img src="zrzuty/wf-02-wezel-09.png" width="760" alt="Ustawienia: Mail do działu rozliczeń"></a>

*Odpowiedź — odpowiedź webhooka*

<a href="zrzuty/wf-02-wezel-10.png"><img src="zrzuty/wf-02-wezel-10.png" width="760" alt="Ustawienia: Odpowiedź"></a>

</details>

**Od kodu — „Odczyty liczników (atrapa)”:**

<a href="zrzuty/wf-02-wezel-05.png"><img src="zrzuty/wf-02-wezel-05.png" width="760" alt="Kod: Odczyty liczników (atrapa)"></a>

```js
// Atrapa danych z liczników (AMI): deterministyczna dla dnia i numeru punktu.
const p = $('Parametry').first().json;
const ziarnoDnia = Number(String(p.dzien).replace(/-/g, ''));
const los = (s) => () => { s |= 0; s = (s + 0x6d2b79f5) | 0; let t = Math.imul(s ^ (s >>> 15), 1 | s); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
const profile = ['biuro', 'sklep', 'chlodnia', 'ladowarki', 'prosument'];
const wynik = [];
for (let i = 0; i < p.ppe; i++) {
  const r = los(i * 7919 + ziarnoDnia);
  const profil = profile[i % profile.length];
  const skala = 0.5 + r() * 20;
  const odczyty = [];
  for (let q = 0; q < 96; q++) {
    const h = q / 4;
    const f = profil === 'biuro' ? (h >= 8 && h < 18 ? 1 : 0.15)
      : profil === 'sklep' ? (h >= 6 && h < 22 ? 0.9 : 0.2)
      : profil === 'chlodnia' ? 0.7 + 0.1 * Math.sin(q / 6)
      : profil === 'ladowarki' ? (h >= 17 && h < 23 ? 1 : h >= 7 && h < 9 ? 0.6 : 0.05)
      : (h >= 10 && h < 15 ? -0.4 : 0.5);
    odczyty.push(Math.round(skala * f * (0.85 + 0.3 * r()) * 100) / 100);
  }
  if (i % 211 === 5) for (let q = 20; q < 60; q++) odczyty[q] = 0; // licznik stoi 10 h
  if (i % 337 === 7) odczyty[50] = Math.round(odczyty[50] * 25 * 100) / 100; // skok odczytu
  wynik.push({ json: { ppe: 'PL-ATRAPA-' + String(i + 1).padStart(6, '0'), profil, odczyty } });
}
return wynik;
```

**Od kodu — „Policz koszty i anomalie”:**

<a href="zrzuty/wf-02-wezel-06.png"><img src="zrzuty/wf-02-wezel-06.png" width="760" alt="Kod: Policz koszty i anomalie"></a>

```js
const p = $('Parametry').first().json;
const ceny = ($('PSE — ceny RCE (96 × 15 min)').first().json.value ?? []).map((v) => v.rce_pln);
if (ceny.length !== 96) throw new Error('PSE zwróciło ' + ceny.length + ' cen zamiast 96 dla dnia ' + p.dzien + ' — ceny jeszcze nieopublikowane?');
const start = Date.now();
let energia = 0, kosztRce = 0, kosztUmowa = 0, przyUjemnej = 0;
const problemy = [];
const punkty = $input.all();
for (const { json: x } of punkty) {
  let e = 0, k = 0, zera = 0, maxZer = 0, max = 0;
  for (let q = 0; q < 96; q++) {
    const kwh = x.odczyty[q];
    e += kwh; k += (kwh * ceny[q]) / 1000;
    if (ceny[q] < 0 && kwh > 0) przyUjemnej += kwh;
    if (kwh === 0) { zera++; if (zera > maxZer) maxZer = zera; } else zera = 0;
    if (kwh > max) max = kwh;
  }
  const umowa = (e * p.cenaUmowna) / 1000;
  energia += e; kosztRce += k; kosztUmowa += umowa;
  const srednia = e / 96;
  if (maxZer >= 32) problemy.push({ ppe: x.ppe, rodzaj: 'LICZNIK_STOI', opis: 'brak poboru przez ' + maxZer / 4 + ' h z rzędu — sprawdź licznik albo dane od OSD', kwota: 0 });
  if (x.profil !== 'prosument' && srednia > 0 && max > 12 * srednia) problemy.push({ ppe: x.ppe, rodzaj: 'SKOK_ODCZYTU', opis: 'odczyt ' + max + ' kWh przy średniej ' + srednia.toFixed(2) + ' kWh — możliwy błąd odczytu', kwota: 0 });
  if (x.profil !== 'prosument' && umowa - k > p.progOszczednosci) problemy.push({ ppe: x.ppe, rodzaj: 'KANDYDAT_NA_CENY_DYNAMICZNE', opis: 'na cenach RCE tego dnia zapłaciłby o ' + (umowa - k).toFixed(2) + ' zł mniej', kwota: Math.round((umowa - k) * 100) / 100 });
}
const ile = (r) => problemy.filter((x) => x.rodzaj === r).length;
return [{ json: {
  dzien: p.dzien, punktow: punkty.length, odczytow: punkty.length * 96,
  energiaMWh: +(energia / 1000).toFixed(3), kosztRCE: +kosztRce.toFixed(2), kosztUmowa: +kosztUmowa.toFixed(2),
  energiaPrzyUjemnejCenieKWh: +przyUjemnej.toFixed(2), cenaMin: Math.min(...ceny), cenaMax: Math.max(...ceny),
  licznikiStoja: ile('LICZNIK_STOI'), skokiOdczytu: ile('SKOK_ODCZYTU'), kandydaciDynamiczne: ile('KANDYDAT_NA_CENY_DYNAMICZNE'),
  liczenieMs: Date.now() - start, problemy,
} }];
```

**Output:**

*Dane wyjściowe węzła „Odpowiedź” w Solvonie*

<a href="zrzuty/wf-02-wezel-10.png"><img src="zrzuty/wf-02-wezel-10.png" width="760" alt="Dane wyjściowe węzła „Odpowiedź” w Solvonie"></a>

*Wykonanie w Solvonie — przebieg z 3.12.2026*

<a href="zrzuty/wf-02-output-solvon.png"><img src="zrzuty/wf-02-output-solvon.png" width="760" alt="Wykonanie w Solvonie — przebieg z 3.12.2026"></a>

*To samo wykonanie w n8n — przebieg z 3.12.2026*

<a href="zrzuty/wf-02-output-n8n.png"><img src="zrzuty/wf-02-output-n8n.png" width="760" alt="To samo wykonanie w n8n — przebieg z 3.12.2026"></a>

**Pliki:** [wf-02.json](workflowy/wf-02.json) (import w Solvonie i n8n) · [dane wejściowe](workflowy/tabele.json)

## Wnioski

**Co działa jak w n8n:**

- Równoległe zapytania HTTP, łączenie strumieni, tabele danych („tylko nowe”, zapis), zestawienia (Summarize, Sort, Aggregate), webhook z odpowiedzią i wyjście błędu klocka HTTP działają jak w n8n.
- Przy 1 000 i 10 000 punktów poboru wynik w Solvonie i n8n jest identyczny.

**Czego brakuje:**

- „Retry On Fail” nie działał razem z „przy błędzie: kontynuuj (wyjście błędu)” (n8n ponawia 3 razy). `ponawianie-przy-wyjsciu-bledu` — naprawione 4.12.2026 (poprawki po rundzie M6)
- Surowy, angielski komunikat błędu sieci („getaddrinfo ENOTFOUND”). `bledy-po-polsku` — naprawione 4.12.2026: teksty błędów sieci po polsku w edytorze
- Limit 16 MB danych na jedno uruchomienie bez podpowiedzi, jak go obejść; przy 10 tys. punktów 2,5× wolniej niż n8n. `duze-dane-limit-16mb` — komunikat z podpowiedzią dodany 4.12.2026; limit i wydajność bez zmian
- Klocki baz danych (Postgres, MySQL, MSSQL, Snowflake) do odczytu wyników z hurtowni. `klocki-baz-danych` — w planie integracji, 1:1 z n8n

**Co z tego wynikło:**

- Ponawianie przy wyjściu błędu i polskie komunikaty błędów sieci poprawione dzień po rundzie (4.12.2026).
- Pomysły na funkcje: ujednolicanie nazw firm („to ta sama firma”) po NIP/KRS, a bez nich po podobieństwie nazw; tryb dużych danych z przyciskiem, który wstawia pod-workflow na partię; wyższy limit danych w planach dla firm.
- Dla firmy z własnym zespołem danych Solvon wygrywa jako narzędzie działów i warstwa działania nad hurtownią, nie jako miejsce na miliony wierszy.

**Źródła** (dostęp 3 grudnia 2026):

Strona spółki i raport ESG · rejestry i agregatory danych o spółkach (fragmenty) · ogłoszenia o pracę (fragmenty) · serwisy branżowe o energii · dokumenty URE i PSE · serwis Ministerstwa Finansów o KSeF · otwarte dane TED (UE) i API cen RCE (PSE).

<details><summary>Dziennik techniczny</summary>

- Odczyty liczników to atrapa (5 profili zużycia z wstawionymi awariami), bo prawdziwe dane liczników nie są publiczne.
- Próba wolumenu: 1 000 punktów (96 tys. odczytów) Solvon 1,4 s / n8n 1,3 s; 10 000 (960 tys.) 5,6 s / 2,2 s; 60 000 (5,76 mln) Solvon błąd limitu 16 MB / n8n 10,1 s.
- Próba „źródło nie odpowiada” (TED pod złym adresem): oba programy idą wyjściem błędu i wysyłają mail, ale tylko n8n ponawiał zapytanie (3 razy co 2 s).
- Maile szły przez HTTP do testowej skrzynki Mailpit, bo w M6 Solvon nie miał jeszcze klocka e-mail.
- Zdjęcia widoku prezesa, płócien i okien węzłów pochodzą z ponownego uruchomienia 11.12.2026 na stałej instancji testowej (ten sam plik workflowu, oba programy zakończyły się sukcesem) na żywych danych publicznych — liczby na nich różnią się od pomiarów z 3.12.2026 opisanych w werdyktach.

</details>

---

[← Wszystkie eksperymenty](../INDEX.md) · [Metodologia](../../METODOLOGIA.md)

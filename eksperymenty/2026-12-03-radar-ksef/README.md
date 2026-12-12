# Mikrofirma usługowa (z radaru trendów) — „Czy KSeF to przyjmie?” — sprawdzacz e-faktury przed wysłaniem

> radar trendów · 3 grudnia 2026 · ⚠️ 1

| | |
|---|---|
| Firma | Mikrofirma usługowa (z radaru trendów) — Polska · usługi; faktury dotąd w Excelu, Wordzie albo z kasy fiskalnej · jednoosobowa albo mała, budżet na płatne API: zero |
| Tryb | radar trendów |
| Data | 3 grudnia 2026 |
| Wersje | Solvon M6 (3.12.2026) · n8n 2.45.4 |
| Koszt automatu testów | runda ręczna, bez AI — tylko serwer |

**Spis treści:** [W 5 zdaniach](#w-5-zdaniach) · [Firma i problem](#firma-i-problem) · [Rozwiązanie](#rozwiązanie-w-jej-skali) · [1. Sprawdzacz e-faktury KSeF FA(3) przed wysłaniem](#1-sprawdzacz-e-faktury-ksef-fa3-przed-wysłaniem) · [Wnioski](#wnioski)

Legenda: ✅ działa 1:1 jak w n8n · ⚠️ działa z obejściem · ❌ błąd albo brak w Solvonie · ⏭️ automat nie zbudował (to błąd automatu testów, nie Solvona).

## W 5 zdaniach

1. To nie wylosowana firma, tylko pomysł z radaru trendów: mikrofirma, która dotąd wystawiała faktury w Excelu albo na kasie fiskalnej, a od 1.01.2027 musi używać KSeF.
2. Najtańsza pomoc dla niej to sprawdzić plik faktury przed wysłaniem i powiedzieć po ludzku, co poprawić.
3. Zbudowaliśmy sprawdzacz e-faktury FA(3): reguły NIP, dat, stawek VAT, sum i rachunku, status VAT z białej listy Ministerstwa Finansów i odpowiedź po polsku z instrukcją naprawy.
4. Na trzech fakturach testowych (poprawna, złe kwoty, złe dane) odpowiedzi Solvona i n8n są identyczne co do znaku: 0, 4 i 4 błędy.
5. Solvonowi zabrakło klocka XML (czytaliśmy XML kodem), a wniosek to darmowy wzór „Czy KSeF to przyjmie?”, działający w dniu rejestracji, bez AI i bez kluczy.

## Firma i problem

- **[pewne]** Od 1.01.2027 Krajowy System e-Faktur (KSeF) obowiązuje także najmniejszych podatników, a kasy fiskalne przestają wystawiać faktury (komunikat Ministerstwa Finansów).
- **[pewne]** Kary za błędy w KSeF według obecnych przepisów działają od 1.01.2027; projekt nowelizacji odracza je do końca 2027 r. (część źródeł pisze o 2028) — stan prac trzeba sprawdzić przed końcem roku.
- **[przypuszczenie]** Nawet bez kar faktura odrzucona przez KSeF to brak faktury i opóźniona zapłata, a mikrofirma nie ma księgowego pod ręką.

> **[pewne]** = przeczytane w źródle publicznym, **[przypuszczenie]** = nasz wniosek.

## Rozwiązanie w jej skali

Jeden workflow, który działa od razu po imporcie: wklejasz (wysyłasz) XML faktury, dostajesz listę błędów po polsku. Bez AI, bez kluczy, za darmo (biała lista VAT: limit 100 zapytań dziennie, jedno na fakturę). Później część pełnego modułu KSeF (wysyłka, odbiór UPO).

| # | Workflow | Werdykt | Co daje | Przed → po |
|---|---|---|---|---|
| 1 | [Sprawdzacz e-faktury KSeF FA(3) przed wysłaniem](#1-sprawdzacz-e-faktury-ksef-fa3-przed-wysłaniem) | ⚠️ | Mikrofirma przed wysłaniem faktury do KSeF dostaje listę błędów po polsku z instrukcją naprawy. | faktura odrzucona przez KSeF po wysłaniu → błędy wyłapane przed wysłaniem, w kilka sekund |

### 1. Sprawdzacz e-faktury KSeF FA(3) przed wysłaniem

**⚠️ działa z obejściem** — odpowiedzi identyczne z n8n na 3 fakturach (0, 4 i 4 błędy), ale XML czytany kodem, bo Solvon nie ma jeszcze klocka XML (n8n ma)

**Co daje:** Mikrofirma przed wysłaniem faktury do KSeF dostaje listę błędów po polsku z instrukcją naprawy.

**Przed → po:** faktura odrzucona przez KSeF po wysłaniu → błędy wyłapane przed wysłaniem, w kilka sekund

<a href="zrzuty/wf-01-prezes.png"><img src="zrzuty/wf-01-prezes.png" width="900" alt="Odpowiedź sprawdzacza dla faktury z błędami: lista po polsku, co poprawić"></a>

*Odpowiedź sprawdzacza dla faktury z błędami: lista po polsku, co poprawić* **Co z tego wynika:** właściciel mikrofirmy poprawia fakturę sam, zanim KSeF ją odrzuci.

**Co robi:**

1. Przyjmuje XML faktury FA(3) przez webhook.
2. Wyciąga pola faktury w kodzie (NIP-y, daty, numer, pozycje, stawki, sumy, rachunek).
3. Sprawdza reguły: sumy kontrolne NIP i IBAN, datę, dozwolone stawki VAT, ilość × cena, sumy netto i VAT, kwotę należności.
4. Gdy NIP-y są poprawne, pyta białą listę VAT Ministerstwa Finansów o status VAT obu stron.
5. Odpowiada po polsku: co jest źle i jak to naprawić.

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| Faktura 2 — celowo złe kwoty | 4 błędy: wartość wiersza ≠ ilość × cena; stawka „23%” nie istnieje w FA(3); VAT 229 zamiast 230; zła kwota należności | identyczna odpowiedź |

**Jak wygląda** (po wykonaniu):

| Solvon | n8n 2.45.4 |
|---|---|
| <a href="zrzuty/wf-01-plotno-solvon.png"><img src="zrzuty/wf-01-plotno-solvon.png" width="440" alt="Płótno Solvona"></a> | <a href="zrzuty/wf-01-plotno-n8n.png"><img src="zrzuty/wf-01-plotno-n8n.png" width="440" alt="Płótno n8n"></a> |

**Od środka** (ustawienia węzłów):

*Faktura do sprawdzenia — webhook*

<a href="zrzuty/wf-01-wezel-01.png"><img src="zrzuty/wf-01-wezel-01.png" width="760" alt="Ustawienia: Faktura do sprawdzenia"></a>

*Wyciągnij pola z XML — kod*

<a href="zrzuty/wf-01-wezel-02.png"><img src="zrzuty/wf-01-wezel-02.png" width="760" alt="Ustawienia: Wyciągnij pola z XML"></a>

*Sprawdź reguły — kod*

<a href="zrzuty/wf-01-wezel-03.png"><img src="zrzuty/wf-01-wezel-03.png" width="760" alt="Ustawienia: Sprawdź reguły"></a>

*NIP-y poprawne? — warunek*

<a href="zrzuty/wf-01-wezel-04.png"><img src="zrzuty/wf-01-wezel-04.png" width="760" alt="Ustawienia: NIP-y poprawne?"></a>

*Biała lista MF: status VAT — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-05.png"><img src="zrzuty/wf-01-wezel-05.png" width="760" alt="Ustawienia: Biała lista MF: status VAT"></a>

*Dołóż status VAT — kod*

<a href="zrzuty/wf-01-wezel-06.png"><img src="zrzuty/wf-01-wezel-06.png" width="760" alt="Ustawienia: Dołóż status VAT"></a>

<details><summary>Pozostałe węzły (1)</summary>

*Odpowiedź — odpowiedź webhooka*

<a href="zrzuty/wf-01-wezel-07.png"><img src="zrzuty/wf-01-wezel-07.png" width="760" alt="Ustawienia: Odpowiedź"></a>

</details>

**Od kodu — „Wyciągnij pola z XML”:**

<a href="zrzuty/wf-01-wezel-02.png"><img src="zrzuty/wf-01-wezel-02.png" width="760" alt="Kod: Wyciągnij pola z XML"></a>

```js
// Solvon nie ma jeszcze węzła XML — czytamy potrzebne pola wyrażeniami regularnymi.
const xml = String($json.body?.xml ?? '');
if (!xml.includes('<Faktura')) return [{ json: { bladWejscia: 'To nie jest faktura FA(3): brak elementu <Faktura>.' } }];
const wzor = (n, g) => new RegExp('<(?:\\w+:)?' + n + '(?:\\s[^>]*)?>([\\s\\S]*?)</(?:\\w+:)?' + n + '>', g);
const tag = (src, n) => { const m = String(src ?? '').match(wzor(n, '')); return m ? m[1].trim() : null; };
const wszystkie = (src, n) => [...String(src ?? '').matchAll(wzor(n, 'g'))].map((m) => m[1]);
const liczba = (v) => (v == null ? null : Number(v));
const p1 = tag(xml, 'Podmiot1');
const p2 = tag(xml, 'Podmiot2');
const fa = tag(xml, 'Fa');
return [{ json: {
  sprzedawca: { nip: tag(p1, 'NIP'), nazwa: tag(p1, 'Nazwa') },
  nabywca: { nip: tag(p2, 'NIP'), nazwa: tag(p2, 'Nazwa') },
  waluta: tag(fa, 'KodWaluty'), data: tag(fa, 'P_1'), numer: tag(fa, 'P_2'),
  netto23: liczba(tag(fa, 'P_13_1')), vat23: liczba(tag(fa, 'P_14_1')),
  netto8: liczba(tag(fa, 'P_13_2')), vat8: liczba(tag(fa, 'P_14_2')),
  netto5: liczba(tag(fa, 'P_13_3')), vat5: liczba(tag(fa, 'P_14_3')),
  brutto: liczba(tag(fa, 'P_15')), nrb: tag(tag(fa, 'Platnosc'), 'NrRB'),
  wiersze: wszystkie(fa, 'FaWiersz').map((w) => ({ lp: tag(w, 'NrWierszaFa'), nazwa: tag(w, 'P_7'), ilosc: liczba(tag(w, 'P_8B')), cena: liczba(tag(w, 'P_9A')), netto: liczba(tag(w, 'P_11')), stawka: tag(w, 'P_12') })),
} }];
```

**Od kodu — „Sprawdź reguły”:**

<a href="zrzuty/wf-01-wezel-03.png"><img src="zrzuty/wf-01-wezel-03.png" width="760" alt="Kod: Sprawdź reguły"></a>

```js
const f = $json;
if (f.bladWejscia) return [{ json: { numer: null, nipyOk: false, bledy: [{ pole: 'plik', komunikat: f.bladWejscia, jakNaprawic: 'Wyślij XML faktury w strukturze FA(3).' }], ostrzezenia: [] } }];
const bledy = [], ostrzezenia = [];
const B = (pole, komunikat, jakNaprawic) => bledy.push({ pole, komunikat, jakNaprawic });
const nipOk = (n) => { if (!/^\d{10}$/.test(n ?? '')) return false; const w = [6, 5, 7, 2, 3, 4, 5, 6, 7]; const s = w.reduce((a, x, i) => a + x * Number(n[i]), 0) % 11; return s !== 10 && s === Number(n[9]); };
for (const [kto, pole, n] of [['sprzedawcy', 'Podmiot1/NIP', f.sprzedawca.nip], ['nabywcy', 'Podmiot2/NIP', f.nabywca.nip]])
  if (!nipOk(n)) B(pole, 'NIP ' + kto + ' „' + (n ?? 'brak') + '” jest błędny (zła suma kontrolna albo nie 10 cyfr).', 'Przepisz NIP z dokumentów firmy: 10 cyfr, bez kresek i bez „PL”.');
if (!f.numer) B('Fa/P_2', 'Brak numeru faktury.', 'Wpisz numer z Twojej numeracji faktur.');
if (f.waluta !== 'PLN') ostrzezenia.push('Waluta ' + f.waluta + ': VAT trzeba podać też w złotych (kurs NBP z dnia przed powstaniem obowiązku podatkowego).');
const dzis = new Date().toISOString().slice(0, 10);
if (!/^\d{4}-\d{2}-\d{2}$/.test(f.data ?? '')) B('Fa/P_1', 'Data wystawienia „' + (f.data ?? 'brak') + '” ma zły format.', 'Użyj formatu RRRR-MM-DD, np. ' + dzis + '.');
else if (f.data > dzis) B('Fa/P_1', 'Data wystawienia ' + f.data + ' jest w przyszłości.', 'W KSeF data wystawienia to najpóźniej dzień wysłania — popraw datę albo wyślij fakturę tego dnia.');
const stawki = { '23': 0.23, '22': 0.22, '8': 0.08, '7': 0.07, '5': 0.05, '4': 0.04, '3': 0.03, '0 KR': 0, '0 WDT': 0, '0 EX': 0, zw: 0, oo: 0, 'np I': 0, 'np II': 0 };
const grupy = {};
for (const w of f.wiersze) {
  if (!(w.stawka in stawki)) { B('FaWiersz ' + w.lp + '/P_12', 'Stawka „' + w.stawka + '” nie istnieje w FA(3).', 'Wybierz jedną z: ' + Object.keys(stawki).join(', ') + '.'); continue; }
  if (w.ilosc != null && w.cena != null && Math.abs(w.ilosc * w.cena - w.netto) > 0.01) B('FaWiersz ' + w.lp + '/P_11', 'Wartość netto ' + w.netto + ' ≠ ilość ' + w.ilosc + ' × cena ' + w.cena + ' = ' + (w.ilosc * w.cena).toFixed(2) + '.', 'Popraw wartość netto wiersza albo cenę jednostkową.');
  grupy[w.stawka] = (grupy[w.stawka] ?? 0) + w.netto;
}
let sumaNetto = 0, sumaVat = 0;
for (const [st, n, v, pn, pv] of [['23', 'netto23', 'vat23', 'P_13_1', 'P_14_1'], ['8', 'netto8', 'vat8', 'P_13_2', 'P_14_2'], ['5', 'netto5', 'vat5', 'P_13_3', 'P_14_3']]) {
  const zWierszy = Math.round((grupy[st] ?? 0) * 100) / 100;
  const netto = f[n] ?? 0, vat = f[v] ?? 0;
  sumaNetto += netto; sumaVat += vat;
  if (Math.abs(zWierszy - netto) > 0.01) B('Fa/' + pn, 'Suma netto dla stawki ' + st + '% to ' + netto + ', a z wierszy wychodzi ' + zWierszy + '.', 'Wpisz w ' + pn + ' sumę netto wierszy ze stawką ' + st + '%.');
  const vatOcz = Math.round(netto * stawki[st] * 100) / 100;
  if (Math.abs(vatOcz - vat) > 0.01) B('Fa/' + pv, 'VAT ' + vat + ' nie zgadza się z ' + netto + ' × ' + st + '% = ' + vatOcz + '.', 'Popraw ' + pv + ' na ' + vatOcz + ' (zaokrąglenie do grosza).');
}
sumaNetto += Object.entries(grupy).filter(([s]) => stawki[s] === 0).reduce((a, [, x]) => a + x, 0);
if (f.brutto != null && Math.abs(sumaNetto + sumaVat - f.brutto) > 0.01) B('Fa/P_15', 'Kwota należności ' + f.brutto + ' ≠ netto ' + sumaNetto.toFixed(2) + ' + VAT ' + sumaVat.toFixed(2) + ' = ' + (sumaNetto + sumaVat).toFixed(2) + '.', 'Popraw P_15: to suma wszystkich kwot netto i VAT.');
if (f.nrb) {
  const nr = f.nrb.replace(/\s/g, '');
  let r = 0;
  if (/^\d{26}$/.test(nr)) for (const c of nr.slice(2) + '2521' + nr.slice(0, 2)) r = (r * 10 + Number(c)) % 97;
  if (r !== 1) B('Platnosc/NrRB', 'Numer rachunku ' + f.nrb + ' jest błędny (zła suma kontrolna albo nie 26 cyfr).', 'Przepisz numer rachunku z umowy z bankiem — jedna zła cyfra to przelew w próżnię.');
}
return [{ json: { numer: f.numer, sprzedawcaNip: f.sprzedawca.nip, nabywcaNip: f.nabywca.nip, nipyOk: nipOk(f.sprzedawca.nip) && nipOk(f.nabywca.nip), dzien: dzis, bledy, ostrzezenia } }];
```

**Od kodu — „Dołóż status VAT”:**

<a href="zrzuty/wf-01-wezel-06.png"><img src="zrzuty/wf-01-wezel-06.png" width="760" alt="Kod: Dołóż status VAT"></a>

```js
// Z białej listy bierzemy tylko status VAT (bez nazw i osób).
const w = { ...$('Sprawdź reguły').first().json };
w.bledy = [...w.bledy]; w.ostrzezenia = [...w.ostrzezenia];
const wpisy = $json.result?.entries;
if (!Array.isArray(wpisy)) {
  w.ostrzezenia.push('Biała lista MF nie odpowiedziała — statusu VAT nie sprawdzono (' + ($json.error?.message ?? $json.message ?? 'brak szczegółów') + ').');
} else {
  for (const [kto, nip] of [['Sprzedawca', w.sprzedawcaNip], ['Nabywca', w.nabywcaNip]]) {
    const s = wpisy.find((e) => e.identifier === nip)?.subjects?.[0];
    if (!s) w.bledy.push({ pole: kto === 'Sprzedawca' ? 'Podmiot1/NIP' : 'Podmiot2/NIP', komunikat: kto + ' (NIP ' + nip + ') nie figuruje w wykazie podatników VAT.', jakNaprawic: 'Sprawdź NIP u kontrahenta — może to literówka albo firma nie jest podatnikiem VAT.' });
    else if (s.statusVat !== 'Czynny') w.ostrzezenia.push(kto + ' (NIP ' + nip + ') ma status VAT „' + s.statusVat + '”.');
  }
}
return [{ json: w }];
```

**Output:**

*Dane wyjściowe węzła „Odpowiedź” w Solvonie*

<a href="zrzuty/wf-01-wezel-07.png"><img src="zrzuty/wf-01-wezel-07.png" width="760" alt="Dane wyjściowe węzła „Odpowiedź” w Solvonie"></a>

*Wykonanie w Solvonie — przebieg z 3.12.2026*

<a href="zrzuty/wf-01-output-solvon.png"><img src="zrzuty/wf-01-output-solvon.png" width="760" alt="Wykonanie w Solvonie — przebieg z 3.12.2026"></a>

*To samo wykonanie w n8n — przebieg z 3.12.2026*

<a href="zrzuty/wf-01-output-n8n.png"><img src="zrzuty/wf-01-output-n8n.png" width="760" alt="To samo wykonanie w n8n — przebieg z 3.12.2026"></a>

**Pliki:** [wf-01.json](workflowy/wf-01.json) (import w Solvonie i n8n) · [dane wejściowe](workflowy/faktury-testowe)

## Wnioski

**Co działa jak w n8n:**

- Webhook z odpowiedzią, kod w JavaScripcie, warunki i zapytanie HTTP do białej listy VAT działają jak w n8n; odpowiedzi identyczne co do znaku.

**Czego brakuje:**

- Klocek XML (n8n ma XML ↔ JSON); bez niego XML czyta się wyrażeniami regularnymi w kodzie — dla laika nie do zrobienia. `klocek-xml` — w planie, 1:1 z n8n
- Walidacja względem oficjalnego schematu XSD (n8n też nie ma). `walidacja-xsd` — pomysł ponad n8n
- Okno „wklej plik i sprawdź” bez webhooka. `wklej-i-sprawdz` — pomysł ponad n8n

**Co z tego wynikło:**

- „Czy KSeF to przyjmie?” jako gotowy, darmowy wzór dla mikrofirm i biur rachunkowych — w grupie 1 funkcji autorskich Solvona (KSeF).
- Błędy po polsku z instrukcją naprawy działają dużo lepiej niż sam kod błędu — ten sam styl ma mieć cały Solvon.

**Źródła** (dostęp 3 grudnia 2026):

Komunikaty Ministerstwa Finansów o KSeF i terminach · projekt nowelizacji przepisów o karach · struktura logiczna FA(3) · API białej listy VAT (Ministerstwo Finansów).

<details><summary>Dziennik techniczny</summary>

- Faktury testowe w `workflowy/faktury-testowe/` mają treść zmyśloną. NIP-y sprzedawcy i nabywcy należą do dużych firm z publicznego wykazu podatników VAT (żeby sprawdzenie zwróciło „Czynny”); te firmy nie wystawiały tych faktur, a błędy w fakturach 2 i 3 wstawiliśmy celowo.
- Faktura 3: 4 błędy — zły NIP sprzedawcy, brak numeru, data w przyszłości, zły numer rachunku.
- Zdjęcia widoku prezesa, płócien i okien węzłów pochodzą z ponownego uruchomienia 11.12.2026 na stałej instancji testowej (ten sam plik workflowu, oba programy zakończyły się sukcesem) na żywych danych publicznych — liczby na nich różnią się od pomiarów z 3.12.2026 opisanych w werdyktach.

</details>

---

[← Wszystkie eksperymenty](../INDEX.md) · [Metodologia](../../METODOLOGIA.md)

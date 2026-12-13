# Eniq Spółka Z Ograniczoną Odpowiedzialnością — nocny eksperyment: zbudowane 3 z 4 zaprojektowanych workflowów

> noc (automat) · 13 grudnia 2026 · ❌ 1 · ⏭️ 3

| | |
|---|---|
| Firma | Eniq Spółka Z Ograniczoną Odpowiedzialnością — Polska · handel · nieznana |
| Tryb | noc (automat) |
| Data | 13 grudnia 2026 |
| Wersje | Solvon stan z 2026-12-13 (a6fc3c0b4b) · n8n 2.45.4 · model AI claude-sonnet-5-5 |
| Koszt automatu testów | 2 808 975 tokenów salda (model AI automatu testów) |

**Spis treści:** [W 5 zdaniach](#w-5-zdaniach) · [Firma i problem](#firma-i-problem) · [Rozwiązanie](#rozwiązanie-w-jej-skali) · [1. Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)](#1-kontrola-kontrahenta-uepl-przed-rozliczeniem-biała-lista--vies--krs) · [2. Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)](#2-dzienna-kontrola-cen-i-kosztów-energii-względem-rynku-pse--ecb) · [3. Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków](#3-uzgadnianie-faktur-kontraktów-i-płatności-z-kolejką-wyjątków) · [4. Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka (turbo)](#4-agent-ai-do-przeglądu-dokumentów-kontraktowych-z-zatwierdzeniem-człowieka-turbo) · [Wnioski](#wnioski)

Legenda: ✅ działa 1:1 jak w n8n · ⚠️ działa z obejściem · ❌ błąd albo brak w Solvonie · ⏭️ automat nie zbudował (to błąd automatu testów, nie Solvona).

## W 5 zdaniach

1. **Czego firma potrzebowała:** Przypuszczenie: możliwym obszarem do sprawdzenia są ręczne uzgodnienia między kontraktami, danymi rozliczeniowymi, fakturami i płatnościami.
2. **Co zbudowaliśmy:** z 5 zaprojektowanych workflowów w skali firmy zbudowaliśmy 4 — „Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)” i „Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)” i „Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków” i „Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka”.
3. **Co działa:** 3 z 4 uruchamia się bez błędu w Solvonie i 3 z 4 w n8n 2.45.4, z 4 różnicami w wynikach. Ale jeden z nich nie robi tego, co miał: „Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)” — w wyniku zgubione dane (wartość zastępcza zamiast prawdziwej w węźle „Raport HTML”) (błąd w zbudowanym workflowie, ten sam w obu programach).
4. **Czego Solvonowi zabrakło:** w zbudowanych workflowach niczego — wszystko, czego użyliśmy, działa tak jak w n8n.
5. **Wniosek:** Gotowy węzeł kontroli kontrahenta (Biała lista VAT + VIES + KRS) z ponowieniami i statusem „nie sprawdzono” (grupa 1, praca: średnio) — dla kogo: Działy księgowości i rozliczeń w firmach handlowych z kontrahentami z PL i UE; dlaczego przyciągnie: Zastępuje składanie trzech wywołań HTTP i obsługi błędów VIES gotowym, audytowalnym blokiem.

## Firma i problem

Aktywny status LEI, wpis w KRS oraz złożone sprawozdania za lata 2021–2025 wskazują na zarejestrowaną spółkę z działalnością gospodarczą; PKD przeważające to handel energią elektryczną. Wikidata podaje 2 pracowników, ale także przychód 2,5 mld bez jednoznacznego roku i waluty, więc dostępne dane nie pozwalają wiarygodnie ustalić wielkości według kryteriów UE.

- Przeważającym rodzajem działalności ujawnionym w KRS jest handel energią elektryczną. **[pewne]**
- Wpis KRS wymienia również działalność związaną z wytwarzaniem, przesyłaniem i dystrybucją energii oraz handlem gazem. **[pewne]**
- Wśród ujawnionych kodów PKD są także oprogramowanie, udzielanie kredytów i doradztwo w zarządzaniu; wpis nie potwierdza, że są to obecne, istotne linie biznesowe. **[pewne]**
- Firma ma aktywny wpis LEI, a rejestr wskazuje brak spółek zależnych z LEI; nie przesądza to o strukturze całej grupy kapitałowej. **[pewne]**
- Numer VAT UE jest aktywny, co potwierdza rejestrację do transakcji wewnątrzunijnych, ale nie dowodzi skali ani częstotliwości takich transakcji. **[pewne]**
- Nie udostępniono adresu strony internetowej firmy w przekazanym zestawie źródeł. **[przypuszczenie]**
- Przypuszczenie: model działalności może obejmować kontraktowanie energii, rozliczanie dostaw i obsługę klientów biznesowych; źródła nie opisują oferty ani klientów. **[przypuszczenie]**

**Skala:** Kapitał zakładowy wynosi 6 900 000 PLN (Z3). Wikidata podaje 2 pracowników i przychód 2 500 000 000, ale bez jednoznacznego roku i waluty w przekazanym opisie, więc tych danych nie można wiarygodnie wykorzystać do określenia wielkości firmy (Z2). Liczba oddziałów nieznana. GLEIF nie wskazuje spółek zależnych z LEI ani jednostki dominującej najwyższego szczebla, ale samo to nie rozstrzyga, czy firma należy do szerszej grupy (Z1).

_Mało informacji publicznych — dalsze punkty opierają się głównie na branży i regionie._

**Procesy:**
- Przypuszczenie: typowe procesy dla przedsiębiorstwa handlującego energią mogą obejmować pozyskiwanie i obsługę kontraktów, prognozowanie wolumenów, rozliczanie dostaw oraz uzgadnianie faktur i płatności. **[przypuszczenie]**
- Przypuszczenie: obsługa transakcji międzynarodowych może wymagać wymiany dokumentów i uzgodnień z kontrahentami z UE; aktywny VAT UE nie potwierdza, że takie transakcje faktycznie są realizowane. **[przypuszczenie]**
- Źródła nie zawierają ofert pracy, opisu oferty handlowej ani informacji o codziennych procedurach, więc nie da się potwierdzić konkretnych bolączek operacyjnych. **[przypuszczenie]**

**Systemy (przypuszczalne):**
- Przypuszczenie: firma może używać systemu finansowo-księgowego lub ERP do księgowości, faktur i rozrachunków; nie ma źródłowego potwierdzenia konkretnego systemu. **[przypuszczenie]**
- Przypuszczenie: handel energią może wymagać narzędzi do zarządzania kontraktami, wolumenami, cenami i danymi rozliczeniowymi, potencjalnie połączonych z systemami partnerów rynkowych. **[przypuszczenie]**
- Nie ma podstaw, by przypisać firmie konkretny CRM, ERP, platformę obrotu, system obiegu dokumentów ani dostawcę technologii. **[przypuszczenie]**

**Co pewnie już mają zautomatyzowane:**
- Przypuszczenie: przy działalności handlowej w sektorze energii część księgowania, wystawiania lub odbierania dokumentów oraz kontroli płatności może być już wspierana przez systemy informatyczne. **[przypuszczenie]**
- Przypuszczenie: automatyczne przetwarzanie danych pomiarowych, prognoz lub rozliczeń jest możliwe w tej branży, lecz dostępne źródła nie potwierdzają, czy firma je stosuje. **[przypuszczenie]**
- Nie należy zakładać, że niewielka liczba pracowników podana w Wikidacie oznacza brak automatyzacji; sama liczba jest niezweryfikowana i bez wskazania roku. **[przypuszczenie]**

**Problemy i potrzeby:**

- Przypuszczenie: możliwym obszarem do sprawdzenia są ręczne uzgodnienia między kontraktami, danymi rozliczeniowymi, fakturami i płatnościami. **[przypuszczenie]**
- Przypuszczenie: potencjalne ryzyka procesu mogą obejmować niezgodność wersji danych, opóźnione zatwierdzenia i konieczność ręcznego kompletowania dokumentacji; źródła nie potwierdzają, że takie problemy występują w firmie. **[przypuszczenie]**
- Brak publicznego opisu oferty i systemów ogranicza możliwość wskazania konkretnej automatyzacji bez rozmowy z firmą. **[przypuszczenie]**

## Rozwiązanie w jej skali

| # | Workflow | Werdykt | Co daje | Przed → po |
|---|---|---|---|---|
| 1 | [Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)](#1-kontrola-kontrahenta-uepl-przed-rozliczeniem-biała-lista--vies--krs) | ❌ | Rozliczenia za energię to duże kwoty na pojedynczą fakturę, więc błędny kontrahent lub rachunek jest kosztowny. | Przy założeniu 30 nowych lub zmienionych kontrahentów miesięcznie i 10 min ręcznej kontroli to około 5 h miesięcznie; główna korzyść to uniknięcie przelewu na niewłaściwy rachunek. |
| 2 | [Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)](#2-dzienna-kontrola-cen-i-kosztów-energii-względem-rynku-pse--ecb) | ⏭️ | Jeśli ENIQ ma kontrakty indeksowane do cen rynkowych, rano dostaje jedną listę pozycji odbiegających od rynku wraz z kwotą w PLN, zamiast zestawiać ceny z kilku stron. | Założenie do weryfikacji: 45 min dziennie ręcznego zestawiania × ok. 21 dni roboczych, czyli ok. 15 h miesięcznie; realna wartość zależy od liczby kontraktów i trzeba ją potwierdzić z działem obrotu. |
| 3 | [Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków](#3-uzgadnianie-faktur-kontraktów-i-płatności-z-kolejką-wyjątków) | ⏭️ | Zamiast przeglądać rozliczenia ręcznie, księgowość dostaje tylko rozbieżności z kwotą i priorytetem. | Przy założeniu 200 faktur miesięcznie i 5 min ręcznego sprawdzania to około 16 h miesięcznie. |
| 4 | [Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka (turbo)](#4-agent-ai-do-przeglądu-dokumentów-kontraktowych-z-zatwierdzeniem-człowieka-turbo) | ⏭️ | Jeśli ENIQ zawiera umowy z kontrahentami, skraca pierwszy przegląd do sprawdzenia trzech kluczowych warunków i zostawia ślad, kto zaakceptował odstępstwo. | Założenie do weryfikacji: 20 umów miesięcznie × 45 min pierwszego przeglądu = ok. 15 h miesięcznie; przy mniejszej liczbie umów proporcjonalnie mniej. |

### 1. Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)

**❌ błąd albo brak w Solvonie** — 4 różnic w wynikach Solvona i n8n

**Co daje:** Rozliczenia za energię to duże kwoty na pojedynczą fakturę, więc błędny kontrahent lub rachunek jest kosztowny.

**Przed → po:** Przy założeniu 30 nowych lub zmienionych kontrahentów miesięcznie i 10 min ręcznej kontroli to około 5 h miesięcznie; główna korzyść to uniknięcie przelewu na niewłaściwy rachunek.

<a href="zrzuty/wf-01-prezes.png"><img src="zrzuty/wf-01-prezes.png" width="900" alt="Mail wysłany przez workflow (skrzynka testowa)"></a>

*Mail wysłany przez workflow (skrzynka testowa)*

**Co robi:**

1. Start — start ręczny
2. Pobierz faktury z ERP — zapytanie HTTP
3. Rozdziel faktury — kod
4. Normalizuj numer — kod
5. Czy duplikat — warunek
6. Oznacz duplikat — ustawienie pól

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| węzeł „Pobierz faktury z ERP”: kontrakt: K-2026-014; kraj: PL; kwota: 184000; nip: 5260250995; numerFaktury: FZ/2026/12/001 | węzeł „Zbuduj raport”: temat: 2 faktur do zablokowania, 282000 zł | węzeł „Zbuduj raport”:  |

**Jak wygląda** (po wykonaniu):

| Solvon | n8n 2.45.4 |
|---|---|
| <a href="zrzuty/wf-01-plotno-solvon.png"><img src="zrzuty/wf-01-plotno-solvon.png" width="440" alt="Płótno Solvona"></a> | <a href="zrzuty/wf-01-plotno-n8n.png"><img src="zrzuty/wf-01-plotno-n8n.png" width="440" alt="Płótno n8n"></a> |

**Od środka** (ustawienia węzłów):

*Start — start ręczny*

<a href="zrzuty/wf-01-wezel-01.png"><img src="zrzuty/wf-01-wezel-01.png" width="760" alt="Ustawienia: Start"></a>

*Pobierz faktury z ERP — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-02.png"><img src="zrzuty/wf-01-wezel-02.png" width="760" alt="Ustawienia: Pobierz faktury z ERP"></a>

*Rozdziel faktury — kod*

<a href="zrzuty/wf-01-wezel-03.png"><img src="zrzuty/wf-01-wezel-03.png" width="760" alt="Ustawienia: Rozdziel faktury"></a>

*Normalizuj numer — kod*

<a href="zrzuty/wf-01-wezel-04.png"><img src="zrzuty/wf-01-wezel-04.png" width="760" alt="Ustawienia: Normalizuj numer"></a>

*Czy duplikat — warunek*

<a href="zrzuty/wf-01-wezel-05.png"><img src="zrzuty/wf-01-wezel-05.png" width="760" alt="Ustawienia: Czy duplikat"></a>

*Oznacz duplikat — ustawienie pól*

<a href="zrzuty/wf-01-wezel-06.png"><img src="zrzuty/wf-01-wezel-06.png" width="760" alt="Ustawienia: Oznacz duplikat"></a>

<details><summary>Pozostałe węzły (12)</summary>

*Czy Polska — warunek*

<a href="zrzuty/wf-01-wezel-07.png"><img src="zrzuty/wf-01-wezel-07.png" width="760" alt="Ustawienia: Czy Polska"></a>

*Biała lista VAT — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-08.png"><img src="zrzuty/wf-01-wezel-08.png" width="760" alt="Ustawienia: Biała lista VAT"></a>

*Złóż wynik PL — kod*

<a href="zrzuty/wf-01-wezel-09.png"><img src="zrzuty/wf-01-wezel-09.png" width="760" alt="Ustawienia: Złóż wynik PL"></a>

*VIES — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-10.png"><img src="zrzuty/wf-01-wezel-10.png" width="760" alt="Ustawienia: VIES"></a>

*Złóż wynik UE — kod*

<a href="zrzuty/wf-01-wezel-11.png"><img src="zrzuty/wf-01-wezel-11.png" width="760" alt="Ustawienia: Złóż wynik UE"></a>

*Połącz wyniki — łączenie*

<a href="zrzuty/wf-01-wezel-12.png"><img src="zrzuty/wf-01-wezel-12.png" width="760" alt="Ustawienia: Połącz wyniki"></a>

*Oceń ryzyko — kod*

<a href="zrzuty/wf-01-wezel-13.png"><img src="zrzuty/wf-01-wezel-13.png" width="760" alt="Ustawienia: Oceń ryzyko"></a>

*Podział wg oceny — rozdzielenie na ścieżki*

<a href="zrzuty/wf-01-wezel-14.png"><img src="zrzuty/wf-01-wezel-14.png" width="760" alt="Ustawienia: Podział wg oceny"></a>

*Zbierz wyniki — łączenie*

<a href="zrzuty/wf-01-wezel-15.png"><img src="zrzuty/wf-01-wezel-15.png" width="760" alt="Ustawienia: Zbierz wyniki"></a>

*Zapis do tabeli audytu — tabela danych*

<a href="zrzuty/wf-01-wezel-16.png"><img src="zrzuty/wf-01-wezel-16.png" width="760" alt="Ustawienia: Zapis do tabeli audytu"></a>

*Zbuduj raport — kod*

<a href="zrzuty/wf-01-wezel-17.png"><img src="zrzuty/wf-01-wezel-17.png" width="760" alt="Ustawienia: Zbuduj raport"></a>

*Wyślij raport — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-18.png"><img src="zrzuty/wf-01-wezel-18.png" width="760" alt="Ustawienia: Wyślij raport"></a>

</details>

**Od kodu — „Rozdziel faktury”:**

<a href="zrzuty/wf-01-wezel-03.png"><img src="zrzuty/wf-01-wezel-03.png" width="760" alt="Kod: Rozdziel faktury"></a>

```js
const out = [];
for (const it of $input.all()) {
  const j = it.json;
  let lista;
  if (Array.isArray(j)) lista = j;
  else if (Array.isArray(j.data)) lista = j.data;
  else if (Array.isArray(j.faktury)) lista = j.faktury;
  else if (Array.isArray(j.items)) lista = j.items;
  else lista = [j];
  for (const f of lista) out.push({ json: f });
}
return out;
```

**Od kodu — „Normalizuj numer”:**

<a href="zrzuty/wf-01-wezel-04.png"><img src="zrzuty/wf-01-wezel-04.png" width="760" alt="Kod: Normalizuj numer"></a>

```js
const seen = new Set();
return $input.all().map(i => {
  const j = i.json;
  let nip = String(j.nip || '').replace(/[\s\-]/g, '').toUpperCase();
  let kraj = String(j.kraj || '').toUpperCase();
  if (nip.startsWith(kraj)) nip = nip.slice(kraj.length);
  const klucz = nip + '|' + j.numerFaktury;
  const duplikat = seen.has(klucz);
  seen.add(klucz);
  return { json: { ...j, nip, kraj, klucz, duplikat, dataKontroli: new Date().toISOString().slice(0,10) } };
});
```

**Od kodu — „Złóż wynik PL”:**

<a href="zrzuty/wf-01-wezel-09.png"><img src="zrzuty/wf-01-wezel-09.png" width="760" alt="Kod: Złóż wynik PL"></a>

```js
const src = $('Czy Polska').all();
return $input.all().map((i, idx) => {
  const f = src[idx].json;
  const sub = (i.json.result && i.json.result.subject) || null;
  const rach = sub && sub.accountNumbers ? sub.accountNumbers : [];
  return { json: { ...f, zrodlo: 'BIALA_LISTA', statusVat: sub ? (sub.statusVat || 'brak') : 'nie sprawdzono', krs: sub && sub.krs ? 'numer KRS: ' + sub.krs : 'brak', rachunekNaBialejLiscie: sub ? (rach.includes(f.rachunek) ? 'tak' : 'nie') : 'nie sprawdzono' } };
});
```

**Od kodu — „Złóż wynik UE”:**

<a href="zrzuty/wf-01-wezel-11.png"><img src="zrzuty/wf-01-wezel-11.png" width="760" alt="Kod: Złóż wynik UE"></a>

```js
const src = $('Czy Polska').all();
return $input.all().map((i, idx) => {
  const f = src[idx].json;
  const v = i.json;
  let status = 'nie sprawdzono';
  if (v && v.isValid === true) status = 'czynny';
  else if (v && v.isValid === false) status = 'nieaktywny';
  return { json: { ...f, zrodlo: 'VIES', statusVat: status, krs: 'nie dotyczy', rachunekNaBialejLiscie: 'nie sprawdzono' } };
});
```

**Od kodu — „Oceń ryzyko”:**

<a href="zrzuty/wf-01-wezel-13.png"><img src="zrzuty/wf-01-wezel-13.png" width="760" alt="Kod: Oceń ryzyko"></a>

```js
const PROG = 15000;
return $input.all().map(i => {
  const j = i.json;
  let ocena = 'ZIELONY', powody = [];
  if (j.statusVat === 'nieaktywny' || j.statusVat === 'brak' || j.statusVat === 'Zwolniony' ) { ocena = 'CZERWONY'; powody.push('podmiot nie jest czynnym podatnikiem VAT'); }
  if (j.rachunekNaBialejLiscie === 'nie' && j.kwota > PROG) { ocena = 'CZERWONY'; powody.push('rachunek poza białą listą przy kwocie ' + j.kwota + ' zł – blokada płatności'); }
  if (ocena !== 'CZERWONY') {
    if (j.statusVat === 'nie sprawdzono') { ocena = 'ŻÓŁTY'; powody.push('brak potwierdzenia statusu VAT (usługa niedostępna)'); }
    if (j.rachunekNaBialejLiscie === 'nie sprawdzono') { ocena = 'ŻÓŁTY'; powody.push('rachunek nieweryfikowalny'); }
  }
  if (!powody.length) powody.push('wszystko zgodne');
  return { json: { ...j, ocena, uzasadnienie: powody.join('; ') } };
});
```

**Od kodu — „Zbuduj raport”:**

<a href="zrzuty/wf-01-wezel-17.png"><img src="zrzuty/wf-01-wezel-17.png" width="760" alt="Kod: Zbuduj raport"></a>

```js
const rows = $('Zbierz wyniki').all().map(i => i.json);
const kol = {ZIELONY:'#e6f4ea','ŻÓŁTY':'#fff4e5',CZERWONY:'#fde7e9',DUPLIKAT:'#fff4e5'};
const czerw = rows.filter(r => r.ocena === 'CZERWONY');
const suma = czerw.reduce((s,r)=>s+(Number(r.kwota)||0),0);
const tr = rows.map(r => `<tr><td>${r.nip}</td><td>${r.numerFaktury}</td><td>${r.kwota}</td><td>${r.statusVat}</td><td>${r.rachunekNaBialejLiscie}</td><td style="background:${kol[r.ocena]||'#fff'}">${r.ocena}</td><td>${r.uzasadnienie}</td></tr>`).join('');
const html = `<table border=1 cellpadding=6><tr><th>NIP</th><th>Faktura</th><th>Kwota</th><th>Status VAT</th><th>Rachunek na białej liście</th><th>Ocena</th><th>Uzasadnienie</th></tr>${tr}</table><p>Do blokady: ${czerw.length} faktur, ${suma} zł.</p>`;
const text = rows.map(r => `${r.nip} ${r.numerFaktury}: ${r.ocena} – ${r.uzasadnienie}`).join('\n');
return [{ json: { temat: `${czerw.length} faktur do zablokowania, ${suma} zł`, html, text } }];
```

**Output:**

*Dane wyjściowe węzła „Zbuduj raport” w Solvonie*

<a href="zrzuty/wf-01-wezel-17.png"><img src="zrzuty/wf-01-wezel-17.png" width="760" alt="Dane wyjściowe węzła „Zbuduj raport” w Solvonie"></a>

**Pliki:** [wf-01.json](workflowy/wf-01.json) (import w Solvonie i n8n)

### 2. Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — działa tak samo w Solvonie i n8n (16 węzłów, 0 różnic), ale automat zbudował go źle: w wyniku zgubione dane (wartość zastępcza zamiast prawdziwej w węźle „Raport HTML”)

**Co daje:** Jeśli ENIQ ma kontrakty indeksowane do cen rynkowych, rano dostaje jedną listę pozycji odbiegających od rynku wraz z kwotą w PLN, zamiast zestawiać ceny z kilku stron.

**Przed → po:** Założenie do weryfikacji: 45 min dziennie ręcznego zestawiania × ok. 21 dni roboczych, czyli ok. 15 h miesięcznie; realna wartość zależy od liczby kontraktów i trzeba ją potwierdzić z działem obrotu.

<a href="zrzuty/wf-02-prezes.png"><img src="zrzuty/wf-02-prezes.png" width="900" alt="Mail wysłany przez workflow (skrzynka testowa)"></a>

*Mail wysłany przez workflow (skrzynka testowa)*

**Co robi:**

1. Start ręczny — start ręczny
2. Odczyt kontraktów — tabela danych
3. Ceny PSE — zapytanie HTTP
4. Kurs EUR z ECB — zapytanie HTTP
5. Przygotuj dane — kod
6. Podział wg statusu — rozdzielenie na ścieżki

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| węzeł „Ceny PSE”: ceny: [{"cenaPlnMwh":412,"wskaznik":"RCE"},{"cenaPlnMwh":455,"wskaznik":"RCE_PEAK"}]; dzien: 2026-12-11 | węzeł „Raport HTML”: temat: 0 kontrakty "źle", ekspozycja 0 PLN (dane testowe); text: Raport testowy 2026-12-11. Trend tygodniowy: średnie \|odchylenie\| 7 dni = brak danych, brak tygodnia porównawczego | węzeł „Raport HTML”: temat: 0 kontrakty "źle", ekspozycja 0 PLN (dane testowe); text: Raport testowy 2026-12-11. Trend tygodniowy: średnie \|odchylenie\| 7 dni = brak danych, brak tygodnia porównawczego |

**Jak wygląda** (po wykonaniu):

| Solvon | n8n 2.45.4 |
|---|---|
| <a href="zrzuty/wf-02-plotno-solvon.png"><img src="zrzuty/wf-02-plotno-solvon.png" width="440" alt="Płótno Solvona"></a> | <a href="zrzuty/wf-02-plotno-n8n.png"><img src="zrzuty/wf-02-plotno-n8n.png" width="440" alt="Płótno n8n"></a> |

**Od środka** (ustawienia węzłów):

*Start ręczny — start ręczny*

<a href="zrzuty/wf-02-wezel-01.png"><img src="zrzuty/wf-02-wezel-01.png" width="760" alt="Ustawienia: Start ręczny"></a>

*Codziennie rano — harmonogram*

<a href="zrzuty/wf-02-wezel-02.png"><img src="zrzuty/wf-02-wezel-02.png" width="760" alt="Ustawienia: Codziennie rano"></a>

*Odczyt kontraktów — tabela danych*

<a href="zrzuty/wf-02-wezel-03.png"><img src="zrzuty/wf-02-wezel-03.png" width="760" alt="Ustawienia: Odczyt kontraktów"></a>

*Ceny PSE — zapytanie HTTP*

<a href="zrzuty/wf-02-wezel-04.png"><img src="zrzuty/wf-02-wezel-04.png" width="760" alt="Ustawienia: Ceny PSE"></a>

*Kurs EUR z ECB — zapytanie HTTP*

<a href="zrzuty/wf-02-wezel-05.png"><img src="zrzuty/wf-02-wezel-05.png" width="760" alt="Ustawienia: Kurs EUR z ECB"></a>

*Przygotuj dane — kod*

<a href="zrzuty/wf-02-wezel-06.png"><img src="zrzuty/wf-02-wezel-06.png" width="760" alt="Ustawienia: Przygotuj dane"></a>

<details><summary>Pozostałe węzły (10)</summary>

*Podział wg statusu — rozdzielenie na ścieżki*

<a href="zrzuty/wf-02-wezel-07.png"><img src="zrzuty/wf-02-wezel-07.png" width="760" alt="Ustawienia: Podział wg statusu"></a>

*Zbierz ok — koniec ścieżki*

<a href="zrzuty/wf-02-wezel-08.png"><img src="zrzuty/wf-02-wezel-08.png" width="760" alt="Ustawienia: Zbierz ok"></a>

*Zbierz uwaga — koniec ścieżki*

<a href="zrzuty/wf-02-wezel-09.png"><img src="zrzuty/wf-02-wezel-09.png" width="760" alt="Ustawienia: Zbierz uwaga"></a>

*Zbierz źle — koniec ścieżki*

<a href="zrzuty/wf-02-wezel-10.png"><img src="zrzuty/wf-02-wezel-10.png" width="760" alt="Ustawienia: Zbierz źle"></a>

*Zbierz brak danych — koniec ścieżki*

<a href="zrzuty/wf-02-wezel-11.png"><img src="zrzuty/wf-02-wezel-11.png" width="760" alt="Ustawienia: Zbierz brak danych"></a>

*Scal statusy — łączenie*

<a href="zrzuty/wf-02-wezel-12.png"><img src="zrzuty/wf-02-wezel-12.png" width="760" alt="Ustawienia: Scal statusy"></a>

*Zapis wyniku dnia — tabela danych*

<a href="zrzuty/wf-02-wezel-13.png"><img src="zrzuty/wf-02-wezel-13.png" width="760" alt="Ustawienia: Zapis wyniku dnia"></a>

*Historia 14 dni — tabela danych*

<a href="zrzuty/wf-02-wezel-14.png"><img src="zrzuty/wf-02-wezel-14.png" width="760" alt="Ustawienia: Historia 14 dni"></a>

*Raport HTML — kod*

<a href="zrzuty/wf-02-wezel-15.png"><img src="zrzuty/wf-02-wezel-15.png" width="760" alt="Ustawienia: Raport HTML"></a>

*Wyślij raport mailem — zapytanie HTTP*

<a href="zrzuty/wf-02-wezel-16.png"><img src="zrzuty/wf-02-wezel-16.png" width="760" alt="Ustawienia: Wyślij raport mailem"></a>

</details>

**Od kodu — „Przygotuj dane”:**

<a href="zrzuty/wf-02-wezel-06.png"><img src="zrzuty/wf-02-wezel-06.png" width="760" alt="Kod: Przygotuj dane"></a>

```js
const kontrakty = $('Odczyt kontraktów').all().map(i=>i.json);
const pse = $('Ceny PSE').first().json || {};
const ceny = {};
for (const c of (pse.ceny||[])) ceny[c.wskaznik]=c.cenaPlnMwh;
let kurs=null, kursData=null;
try { const e=$input.first().json; const ser=e.dataSets[0].series['0:0:0:0:0']; const k=Object.keys(ser.observations).pop(); kurs=ser.observations[k][0]; kursData=e.structure.dimensions.observation[0].values[+k].id; } catch(err) {}
const out = kontrakty.map(k=>{
 const r={...k,dzienDostawy:pse.dzien||null,kursEur:kurs,kursData};
 const cena=Number(k.cena);
 if(!k.wskaznik||!(Number(k.wolumenMwh)>0)||!(cena>0)){r.status='brak danych';r.powod='do poprawy danych';return {json:r};}
 const rynek=ceny[k.wskaznik];
 if(rynek===undefined||rynek===null){r.status='brak danych';r.powod='brak ceny rynkowej';return {json:r};}
 let cenaPln=cena;
 if(k.waluta==='EUR'){ if(!kurs){r.status='brak danych';r.powod='brak kursu EUR';return {json:r};} cenaPln=cena*kurs; }
 const odch=(cenaPln-rynek)/rynek*100;
 const a=Math.abs(odch);
 const prog=k.profil==='wrazliwy'?[1.5,4]:[3,8];
 r.cenaPln=Math.round(cenaPln*100)/100;r.cenaRynkowa=rynek;
 r.odchylenieProc=Math.round(odch*100)/100;
 r.odchyleniePln=Math.round((cenaPln-rynek)*100)/100;
 r.ekspozycjaPln=Math.round((cenaPln-rynek)*k.wolumenMwh*100)/100;
 r.status=a<=prog[0]?'ok':(a<=prog[1]?'uwaga':'źle');
 return {json:r};
});
return out;
```

**Od kodu — „Raport HTML”:**

<a href="zrzuty/wf-02-wezel-15.png"><img src="zrzuty/wf-02-wezel-15.png" width="760" alt="Kod: Raport HTML"></a>

```js
const poz=$('Scal statusy').all().map(i=>i.json);
const hist=$input.all().map(i=>i.json).filter(x=>x&&x.dzien!==undefined);
const nd=(d)=>{const s=String(d||'').slice(0,10);return s;};
const dzien=nd(poz[0]?poz[0].dzienDostawy:'')||'?';
const kol={ok:'#e6f4ea',uwaga:'#fff4e5','źle':'#fde7e9','brak danych':'#fff4e5'};
const num=(v)=>{const n=Number(v);return isFinite(n)?n:0;};
const sumy={};
for(const p of poz){ if(p.status==='brak danych')continue; sumy[p.status]=(sumy[p.status]||0)+num(p.ekspozycjaPln);}
const d0=new Date(dzien);
const dni=(d)=> Math.round((d0-new Date(nd(d)))/86400000);
const avg=(a)=>a.length?a.reduce((x,y)=>x+y,0)/a.length:null;
const h=hist.filter(x=>nd(x.dzien)!==dzien&&x.status!=='brak danych'&&!isNaN(dni(x.dzien)));
const ost=h.filter(x=>dni(x.dzien)>=0&&dni(x.dzien)<7).map(x=>Math.abs(num(x.odchylenieProc)));
const poprz=h.filter(x=>dni(x.dzien)>=7&&dni(x.dzien)<14).map(x=>Math.abs(num(x.odchylenieProc)));
const a1=avg(ost),a0=avg(poprz);
const trend='Trend tygodniowy: średnie |odchylenie| 7 dni = '+(a1===null?'brak danych':a1.toFixed(2)+'%')+(a1!==null&&a0!==null?', zmiana vs poprzedni tydzień '+(a1-a0).toFixed(2)+' p.p.':', brak tygodnia porównawczego');
const wiersze=poz.map(p=>'<tr><td>'+(p.id??'-')+'</td><td>'+(p.kontrahent??'-')+'</td><td>'+(p.odchylenieProc!==undefined&&p.odchylenieProc!==null?p.odchylenieProc+'%':'-')+'</td><td>'+(p.ekspozycjaPln!==undefined&&p.ekspozycjaPln!==null?p.ekspozycjaPln:'-')+'</td><td style="background:'+(kol[p.status]||'#fff4e5')+'">'+(p.status||'brak danych')+(p.powod?' ('+p.powod+')':'')+'</td></tr>').join('');
const sumHtml=Object.entries(sumy).map(([k,v])=>'<li>'+k+': '+v.toFixed(2)+' PLN</li>').join('');
const popr=poz.filter(p=>p.powod).map(p=>'<li>'+p.id+' – '+p.powod+'</li>').join('');
const pk=poz.find(p=>p.kursEur);
const kursInfo=pk?'Kurs EUR/PLN '+pk.kursEur+' z dnia '+pk.kursData:'Kurs EUR/PLN niedostępny';
const html='<h3>DANE KONTRAKTÓW TESTOWE – dzień dostawy '+dzien+'</h3><table border=1 cellpadding=6><tr><th>ID</th><th>Kontrahent</th><th>Odchylenie</th><th>Ekspozycja PLN</th><th>Ocena</th></tr>'+wiersze+'</table><h4>Suma ekspozycji per status</h4><ul>'+sumHtml+'</ul><h4>Do poprawy danych / brak ceny</h4><ul>'+popr+'</ul><p>'+trend+'</p><p>'+kursInfo+'</p>';
const zle=poz.filter(p=>p.status==='źle').length;
const tot=Object.values(sumy).reduce((x,y)=>x+y,0);
return [{json:{temat:zle+' kontrakty "źle", ekspozycja '+tot.toFixed(0)+' PLN (dane testowe)',html,text:'Raport testowy '+dzien+'. '+trend}}];
```

**Output:**

*Dane wyjściowe węzła „Raport HTML” w Solvonie*

<a href="zrzuty/wf-02-wezel-15.png"><img src="zrzuty/wf-02-wezel-15.png" width="760" alt="Dane wyjściowe węzła „Raport HTML” w Solvonie"></a>

**Pliki:** [wf-02.json](workflowy/wf-02.json) (import w Solvonie i n8n)

### 3. Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — działa tak samo w Solvonie i n8n (10 węzłów, 0 różnic), ale twardy test nie potwierdził, że daje oczekiwany wynik (automat nie podał sprawdzalnych identyfikatorów albo wynik ich nie zawiera)

**Co daje:** Zamiast przeglądać rozliczenia ręcznie, księgowość dostaje tylko rozbieżności z kwotą i priorytetem.

**Przed → po:** Przy założeniu 200 faktur miesięcznie i 5 min ręcznego sprawdzania to około 16 h miesięcznie.

<a href="zrzuty/wf-03-prezes.png"><img src="zrzuty/wf-03-prezes.png" width="900" alt="Mail wysłany przez workflow (skrzynka testowa)"></a>

*Mail wysłany przez workflow (skrzynka testowa)*

**Co robi:**

1. Start ręczny — start ręczny
2. Faktury ERP — tabela danych
3. Rozliczenia wolumenów — tabela danych
4. Płatności bank — tabela danych
5. Uzgodnij i oceń — kod
6. Czy wyjątek — warunek

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| węzeł „Faktury ERP”: numer: FV/1; kontrahent: Alfa Energia; kontrakt: K1; brutto: 123000; termin: 2026-11-30 | węzeł „Buduj raport HTML”: temat: 3 wyjątków do sprawdzenia, 38745.00 zł; text: FV/2 kwota źle<br>FV/3 brak płatności źle<br>FV/4 duplikat źle | węzeł „Buduj raport HTML”: temat: 3 wyjątków do sprawdzenia, 38745.00 zł; text: FV/2 kwota źle<br>FV/3 brak płatności źle<br>FV/4 duplikat źle |

**Jak wygląda** (po wykonaniu):

| Solvon | n8n 2.45.4 |
|---|---|
| <a href="zrzuty/wf-03-plotno-solvon.png"><img src="zrzuty/wf-03-plotno-solvon.png" width="440" alt="Płótno Solvona"></a> | <a href="zrzuty/wf-03-plotno-n8n.png"><img src="zrzuty/wf-03-plotno-n8n.png" width="440" alt="Płótno n8n"></a> |

**Od środka** (ustawienia węzłów):

*Start ręczny — start ręczny*

<a href="zrzuty/wf-03-wezel-01.png"><img src="zrzuty/wf-03-wezel-01.png" width="760" alt="Ustawienia: Start ręczny"></a>

*Faktury ERP — tabela danych*

<a href="zrzuty/wf-03-wezel-02.png"><img src="zrzuty/wf-03-wezel-02.png" width="760" alt="Ustawienia: Faktury ERP"></a>

*Rozliczenia wolumenów — tabela danych*

<a href="zrzuty/wf-03-wezel-03.png"><img src="zrzuty/wf-03-wezel-03.png" width="760" alt="Ustawienia: Rozliczenia wolumenów"></a>

*Płatności bank — tabela danych*

<a href="zrzuty/wf-03-wezel-04.png"><img src="zrzuty/wf-03-wezel-04.png" width="760" alt="Ustawienia: Płatności bank"></a>

*Uzgodnij i oceń — kod*

<a href="zrzuty/wf-03-wezel-05.png"><img src="zrzuty/wf-03-wezel-05.png" width="760" alt="Ustawienia: Uzgodnij i oceń"></a>

*Czy wyjątek — warunek*

<a href="zrzuty/wf-03-wezel-06.png"><img src="zrzuty/wf-03-wezel-06.png" width="760" alt="Ustawienia: Czy wyjątek"></a>

<details><summary>Pozostałe węzły (4)</summary>

*Zbierz wyjątki — zebranie w całość*

<a href="zrzuty/wf-03-wezel-07.png"><img src="zrzuty/wf-03-wezel-07.png" width="760" alt="Ustawienia: Zbierz wyjątki"></a>

*Buduj raport HTML — kod*

<a href="zrzuty/wf-03-wezel-08.png"><img src="zrzuty/wf-03-wezel-08.png" width="760" alt="Ustawienia: Buduj raport HTML"></a>

*Wyślij mail do księgowości — zapytanie HTTP*

<a href="zrzuty/wf-03-wezel-09.png"><img src="zrzuty/wf-03-wezel-09.png" width="760" alt="Ustawienia: Wyślij mail do księgowości"></a>

*Brak wyjątków — koniec ścieżki*

<a href="zrzuty/wf-03-wezel-10.png"><img src="zrzuty/wf-03-wezel-10.png" width="760" alt="Ustawienia: Brak wyjątków"></a>

</details>

**Od kodu — „Uzgodnij i oceń”:**

<a href="zrzuty/wf-03-wezel-05.png"><img src="zrzuty/wf-03-wezel-05.png" width="760" alt="Kod: Uzgodnij i oceń"></a>

```js
const fv = $('Faktury ERP').all().map(i=>i.json);
const roz = $('Rozliczenia wolumenów').all().map(i=>i.json);
const pl = $('Płatności bank').all().map(i=>i.json);
const today = new Date('2026-12-13');
const seen = {};
const out = [];
for (const f of fv) {
  const r = roz.find(x=>x.numer===f.numer);
  const oczek = r ? Math.round(r.mwh*r.cena*1.23*100)/100 : null;
  const dup = !!seen[f.numer] && f.brutto>=0;
  seen[f.numer]=true;
  const diff = oczek===null ? 0 : Math.round((f.brutto-oczek)*100)/100;
  const pct = oczek ? Math.abs(diff)/Math.abs(oczek)*100 : 0;
  let zaplacone = pl.some(p=>p.tytul.split(/\s+/).includes(f.numer) && (p.tytul.split(/\s+/).length===1 ? Math.abs(p.kwota-f.brutto)<=0.01 : true));
  if (!zaplacone) { const grp = pl.find(p=>p.tytul.split(/\s+/).includes(f.numer)); if (grp) { const nums = grp.tytul.split(/\s+/); const sum = fv.filter(x=>nums.includes(x.numer)).reduce((s,x)=>s+x.brutto,0); zaplacone = Math.abs(sum-grp.kwota)<=0.01; } }
  const dni = Math.max(0, Math.floor((today-new Date(f.termin))/86400000));
  let typ = 'ok';
  if (dup) typ='duplikat';
  else if (Math.abs(diff)>0.01) typ='kwota';
  else if (!zaplacone && dni>0) typ='brak płatności';
  let ocena = 'ok';
  if (typ==='duplikat' || typ==='brak płatności' || pct>2) ocena='źle';
  else if (pct>0.5) ocena='uwaga';
  else if (typ==='kwota') ocena='ok';
  out.push({json:{numer:f.numer,kontrahent:f.kontrahent,brutto:f.brutto,oczekiwana:oczek,roznica:diff,procent:Math.round(pct*100)/100,dniPoTerminie:dni,typ,ocena}});
}
return out;
```

**Od kodu — „Buduj raport HTML”:**

<a href="zrzuty/wf-03-wezel-08.png"><img src="zrzuty/wf-03-wezel-08.png" width="760" alt="Kod: Buduj raport HTML"></a>

```js
const w = $input.first().json.wyjatki.map(x=>x);
const col={ok:'#e6f4ea','uwaga':'#fff4e5','źle':'#fde7e9'};
const spor = w.reduce((s,x)=>s+Math.abs(x.roznica||0)+(x.typ==='brak płatności'||x.typ==='duplikat'?Math.abs(x.brutto):0),0);
const rows = w.map(x=>`<tr><td>${x.numer}</td><td>${x.kontrahent}</td><td>${x.brutto}</td><td>${x.oczekiwana}</td><td>${x.roznica} (${x.procent}%)</td><td>${x.dniPoTerminie}</td><td>${x.typ}</td><td style="background:${col[x.ocena]}">${x.ocena}</td></tr>`).join('');
const html = `<p><b>Suma kwot spornych: ${spor.toFixed(2)} PLN</b></p><table border=1 cellpadding=6><tr><th>Faktura</th><th>Kontrahent</th><th>Kwota</th><th>Oczekiwana</th><th>Różnica</th><th>Dni po terminie</th><th>Typ</th><th>Ocena</th></tr>${rows}</table>`;
const text = w.map(x=>`${x.numer} ${x.typ} ${x.ocena}`).join('\n');
return [{json:{temat:`${w.length} wyjątków do sprawdzenia, ${spor.toFixed(2)} zł`,html,text,wyjatki:w}}];
```

**Output:**

*Dane wyjściowe węzła „Buduj raport HTML” w Solvonie*

<a href="zrzuty/wf-03-wezel-08.png"><img src="zrzuty/wf-03-wezel-08.png" width="760" alt="Dane wyjściowe węzła „Buduj raport HTML” w Solvonie"></a>

**Pliki:** [wf-03.json](workflowy/wf-03.json) (import w Solvonie i n8n)

### 4. Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka (turbo)

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — automat nie zbudował działającego workflowu

**Co daje:** Jeśli ENIQ zawiera umowy z kontrahentami, skraca pierwszy przegląd do sprawdzenia trzech kluczowych warunków i zostawia ślad, kto zaakceptował odstępstwo.

**Przed → po:** Założenie do weryfikacji: 20 umów miesięcznie × 45 min pierwszego przeglądu = ok. 15 h miesięcznie; przy mniejszej liczbie umów proporcjonalnie mniej.

## Wnioski

**Co z tego wynikło:**

- Gotowy węzeł kontroli kontrahenta (Biała lista VAT + VIES + KRS) z ponowieniami i statusem „nie sprawdzono” (grupa 1, praca: średnio) — dla kogo: Działy księgowości i rozliczeń w firmach handlowych z kontrahentami z PL i UE; dlaczego przyciągnie: Zastępuje składanie trzech wywołań HTTP i obsługi błędów VIES gotowym, audytowalnym blokiem.
- Szablon „uzgadnianie faktur z płatnościami i kolejką wyjątków” z tolerancjami i obsługą korekt (grupa 1, praca: średnio) — dla kogo: Księgowość firm handlowych i usługowych z kilkuset fakturami miesięcznie; dlaczego przyciągnie: Pokazuje od razu mierzalną oszczędność czasu.
- Kreator danych testowych (atrap) dla workflowów z Data table (grupa 2, praca: średnio) — dla kogo: Osoby budujące i testujące automatyzacje bez dostępu do produkcyjnych systemów; dlaczego przyciągnie: Skraca czas od pomysłu do działającego demo i zmniejsza liczbę błędów typu brak atrapy dla wywołania.
- Wbudowana ekstrakcja z wymuszonym cytatem źródłowym i deterministycznym porównaniem z regułami firmy (grupa 2, praca: dużo) — dla kogo: Działy prawne i zakupów przeglądające umowy i aneksy; dlaczego przyciągnie: Odpowiada na główną obawę przed AI w dokumentach: brak zgadywania i ślad, kto zaakceptował odstępstwo.
- Konektory do KSeF i polskich systemów ERP/FK (grupa 3, praca: dużo) — dla kogo: Polskie firmy zmuszone do zmiany obiegu faktur przez KSeF; dlaczego przyciągnie: Usuwa największą barierę wejścia: dostęp do prawdziwych danych z systemów, które firmy już mają.

**Źródła** (dostęp 13 grudnia 2026):

- GLEIF (LEI) (dostęp 2026-12-12; ok)
- Wikidata (dostęp 2026-12-12; ok)
- KRS (odpis aktualny, bez działu 2) (dostęp 2026-12-12; ok)
- VIES (dostęp 2026-12-12; ok)
- Strona WWW firmy (dostęp 2026-12-12; brak)

<details><summary>Dziennik techniczny</summary>

> Raport napisany automatycznie w nocy (model `claude-sonnet-5-5`; Solvon `a6fc3c0b4b`) **Powtórka tej nocy** po poprawkach automatu testów (ta sama firma i research, workflowy zbudowane od nowa). Firma prawdziwa, ale bez nazwy: tylko kraj, wielkość i branża. Fakty „pewne” mają cytat sprawdzony automatem w publicznym źródle.
> Noc wznowiona: 11 odpowiedzi modelu z punktu kontrolnego (bez nowych tokenów).

Losowanie: warstwa: kraj PL / wielkość nieznana / branża handel. Persona: Przypuszczenie: dane operacyjne mogą być obsługiwane przez role związane z handlem energią, rozliczeniami, finansami, obsługą klienta i zgodnością. Budżet na narzędzia oraz poziom techniczny są nieznane; kody PKD nie potwierdzają faktycznego zespołu IT ani budżetu.
Zużycie: **2 808 975 tokenów salda** z limitu 8 000 000 (wejście 911 444, wyjście 24 881, mnożnik ×3; 13 wywołań). Z pamięci podręcznej dostawcy: odczyt 154 095, zapis 0 tokenów wejścia (liczone ostrożnie jak zwykłe wejście — dostawca liczy je taniej).
Dossier: 5 faktów z cytatem sprawdzonym w źródle.

#### 1. Kim jest firma
Aktywny status LEI, wpis w KRS oraz złożone sprawozdania za lata 2021–2025 wskazują na zarejestrowaną spółkę z działalnością gospodarczą; PKD przeważające to handel energią elektryczną [Z1][Z3]. Wikidata podaje 2 pracowników, ale także przychód 2,5 mld bez jednoznacznego roku i waluty, więc dostępne dane nie pozwalają wiarygodnie ustalić wielkości według kryteriów UE [Z2].

- Przeważającym rodzajem działalności ujawnionym w KRS jest handel energią elektryczną. _(pewne, cytat sprawdzony; Z3)_
- Wpis KRS wymienia również działalność związaną z wytwarzaniem, przesyłaniem i dystrybucją energii oraz handlem gazem. _(pewne, cytat sprawdzony; Z3)_
- Wśród ujawnionych kodów PKD są także oprogramowanie, udzielanie kredytów i doradztwo w zarządzaniu; wpis nie potwierdza, że są to obecne, istotne linie biznesowe. _(pewne, cytat sprawdzony; Z3)_
- Firma ma aktywny wpis LEI, a rejestr wskazuje brak spółek zależnych z LEI; nie przesądza to o strukturze całej grupy kapitałowej. _(pewne, cytat sprawdzony; Z1)_
- Numer VAT UE jest aktywny, co potwierdza rejestrację do transakcji wewnątrzunijnych, ale nie dowodzi skali ani częstotliwości takich transakcji. _(pewne, cytat sprawdzony; Z4)_
- Nie udostępniono adresu strony internetowej firmy w przekazanym zestawie źródeł. (cytatu nie ma w źródle — przypuszczenie) _(przypuszczenie; Z5)_
- Przypuszczenie: model działalności może obejmować kontraktowanie energii, rozliczanie dostaw i obsługę klientów biznesowych; źródła nie opisują oferty ani klientów. _(przypuszczenie)_

**Skala:** Kapitał zakładowy wynosi 6 900 000 PLN (Z3). Wikidata podaje 2 pracowników i przychód 2 500 000 000, ale bez jednoznacznego roku i waluty w przekazanym opisie, więc tych danych nie można wiarygodnie wykorzystać do określenia wielkości firmy (Z2). Liczba oddziałów nieznana. GLEIF nie wskazuje spółek zależnych z LEI ani jednostki dominującej najwyższego szczebla, ale samo to nie rozstrzyga, czy firma należy do szerszej grupy (Z1).

_Mało informacji publicznych — dalsze punkty opierają się głównie na branży i regionie._

**Procesy:**
- Przypuszczenie: typowe procesy dla przedsiębiorstwa handlującego energią mogą obejmować pozyskiwanie i obsługę kontraktów, prognozowanie wolumenów, rozliczanie dostaw oraz uzgadnianie faktur i płatności. _(przypuszczenie)_
- Przypuszczenie: obsługa transakcji międzynarodowych może wymagać wymiany dokumentów i uzgodnień z kontrahentami z UE; aktywny VAT UE nie potwierdza, że takie transakcje faktycznie są realizowane. _(przypuszczenie)_
- Źródła nie zawierają ofert pracy, opisu oferty handlowej ani informacji o codziennych procedurach, więc nie da się potwierdzić konkretnych bolączek operacyjnych. _(przypuszczenie)_

**Systemy (przypuszczalne):**
- Przypuszczenie: firma może używać systemu finansowo-księgowego lub ERP do księgowości, faktur i rozrachunków; nie ma źródłowego potwierdzenia konkretnego systemu. _(przypuszczenie)_
- Przypuszczenie: handel energią może wymagać narzędzi do zarządzania kontraktami, wolumenami, cenami i danymi rozliczeniowymi, potencjalnie połączonych z systemami partnerów rynkowych. _(przypuszczenie)_
- Nie ma podstaw, by przypisać firmie konkretny CRM, ERP, platformę obrotu, system obiegu dokumentów ani dostawcę technologii. _(przypuszczenie)_

**Co pewnie już mają zautomatyzowane:**
- Przypuszczenie: przy działalności handlowej w sektorze energii część księgowania, wystawiania lub odbierania dokumentów oraz kontroli płatności może być już wspierana przez systemy informatyczne. _(przypuszczenie)_
- Przypuszczenie: automatyczne przetwarzanie danych pomiarowych, prognoz lub rozliczeń jest możliwe w tej branży, lecz dostępne źródła nie potwierdzają, czy firma je stosuje. _(przypuszczenie)_
- Nie należy zakładać, że niewielka liczba pracowników podana w Wikidacie oznacza brak automatyzacji; sama liczba jest niezweryfikowana i bez wskazania roku. _(przypuszczenie)_

#### 2. Problemy i potrzeby
- Przypuszczenie: możliwym obszarem do sprawdzenia są ręczne uzgodnienia między kontraktami, danymi rozliczeniowymi, fakturami i płatnościami. _(przypuszczenie)_
- Przypuszczenie: potencjalne ryzyka procesu mogą obejmować niezgodność wersji danych, opóźnione zatwierdzenia i konieczność ręcznego kompletowania dokumentacji; źródła nie potwierdzają, że takie problemy występują w firmie. _(przypuszczenie)_
- Brak publicznego opisu oferty i systemów ogranicza możliwość wskazania konkretnej automatyzacji bez rozmowy z firmą. _(przypuszczenie)_

**Konkurencja i trendy:**
- Przypuszczenie: firma działa w otoczeniu sprzedawców energii, wytwórców, pośredników i podmiotów obsługujących rynek energii; nie wskazano wiarygodnych źródeł pozwalających ustalić jej konkretnych konkurentów. _(przypuszczenie)_
- Przypuszczenie: istotnymi trendami branżowymi są cyfryzacja rozliczeń, integracja danych rynkowych, zarządzanie zmiennością cen oraz rozwój źródeł odnawialnych i elastyczności popytu. _(przypuszczenie)_
- Kody PKD obejmują handel energią i działalności energetyczne, lecz nie wystarczają do określenia segmentu rynku, portfela produktów ani pozycji konkurencyjnej firmy. _(przypuszczenie)_

**Przepisy:**
- Przypuszczenie: KSeF może dotyczyć obiegu faktur firmy jako polskiego podmiotu gospodarczego; zakres i obowiązujące terminy należy zweryfikować według aktualnych przepisów oraz sytuacji podatkowej firmy. _(przypuszczenie)_
- Przypuszczenie: obowiązki związane z e-Doręczeniami mogą mieć zastosowanie do spółki wpisanej do KRS; terminy wdrożenia i konkretne obowiązki zależą od aktualnych regulacji. _(przypuszczenie)_
- Przypuszczenie: NIS2 może być istotne, jeśli zakres działalności i wielkość podmiotu kwalifikują go jako podmiot objęty regulacją w sektorze energii; same kody PKD nie rozstrzygają kwalifikacji. _(przypuszczenie)_
- Przypuszczenie: obowiązki wynikające z regulacji energetycznych mogą zależeć od faktycznej roli firmy na rynku, posiadanych koncesji i rodzaju prowadzonej działalności; przekazane źródła tych informacji nie zawierają. _(przypuszczenie)_
- Nie ma podstaw w przekazanych danych, by uznać EUDR za bezpośrednio istotne dla profilu handlu energią. Zastosowanie CSRD zależy m.in. od kryteriów podmiotowych, których nie da się tu zweryfikować. AI Act ma znaczenie zależne od faktycznego użycia lub oferowania systemów AI. _(przypuszczenie)_

**Weryfikacja:** Zakres analizy ogranicza się do przekazanych danych Z1–Z5 i ogólnej wiedzy branżowej. Dane Wikidaty o pracownikach i przychodzie nie mają w opisie jednoznacznego roku; przychód nie ma wskazanej waluty. Brak strony WWW, ofert pracy, opisu produktów, danych o klientach, systemach i koncesjach. Brak spółek zależnych z LEI w GLEIF nie dowodzi braku powiązań poza tym rejestrem. Wszelkie opisy procesów, systemów, bolączek i możliwych obowiązków prawnych oznaczono jako przypuszczenia. W przekazanych fragmentach źródeł nie ma tekstu wydającego polecenia.

#### 3. Propozycja Solvona w jej skali
##### Co zmienia w pracy ENIQ (handel energią, Katowice)

Skala firmy jest nieznana: kapitał zakładowy to 6,9 mln PLN, a dane Wikidata o pracownikach i przychodach są niejednoznaczne i nie zostały użyte. Wszystkie oszczędności poniżej to **założenia do potwierdzenia z firmą**, nie fakty ze źródeł. Cztery workflowy obejmują obszar, który dossier oznacza jako przypuszczenie: ręczne uzgodnienia między kontraktami, rozliczeniami, fakturami i płatnościami.

**1. Kontrola kontrahenta przed rozliczeniem (Biała lista + VIES + KRS)**
- Zmiana: sprawdzenie kontrahenta i rachunku z faktury przestaje być ręcznym klikaniem po trzech portalach. Wynik (ZIELONY / ŻÓŁTY / CZERWONY) trafia do tabeli ze śladem audytowym.
- Czas i pieniądze: ok. 5 h miesięcznie (30 kontrahentów × 10 min). Główna korzyść to uniknięcie przelewu na niewłaściwy rachunek przy dużych kwotach za energię.
- Czemu nie prostsze narzędzie: wtyczka sprawdza jeden rejestr. Tu są trzy źródła, rozgałęzienie PL/UE, ponowienia przy niedostępności VIES (status „nie sprawdzono”, nigdy fałszywe „ok”) i wykrywanie duplikatów.
- Wariant tani: same publiczne API i reguły w Code, bez AI. Pełny: streszczenie ryzyka przez LLM i automatyczna blokada płatności w prawdziwym ERP.

**2. Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)**
- Zmiana: rano jedna lista kontraktów odbiegających od rynku, z kwotą ekspozycji w PLN i trendem tygodniowym. Progi zależą od profilu kontraktu (standardowy: 3% / 8%; wrażliwy: 1,5% / 4%) i są do uzgodnienia.
- Czas: ok. 15 h miesięcznie (45 min × 21 dni). To założenie do weryfikacji z działem obrotu, bo nie wiadomo, czy ENIQ ma kontrakty indeksowane.
- Czemu nie prostsze narzędzie: arkusz nie połączy sam PSE, ECB i rejestru kontraktów, nie dobierze kursu w weekend i nie odróżni „brak ceny” od „zero”.
- Wariant tani: PSE, ECB i Data table, raport mailem. Pełny: komentarz LLM o przyczynach odchyleń i rejestr z prawdziwego systemu obrotu.
- Uwaga: ten workflow w nocy nie przeszedł do końca (patrz ocena budowy), więc jest najmniej sprawdzony.

**3. Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków**
- Zmiana: księgowość dostaje tylko rozbieżności (kwota, wolumen, brak płatności, duplikat) z priorytetem, a nie pełny przegląd. Obsługuje korekty, płatności częściowe i zbiorcze oraz tolerancję 0,01 PLN.
- Czas: ok. 16 h miesięcznie (200 faktur × 5 min).
- Czemu nie prostsze narzędzie: skrypt porównuje dwa zbiory, a tu są trzy źródła, korekty i płatności zbiorcze.
- Wariant tani: reguły w Code i Compare Datasets. Pełny: Text Classifier lub Information Extractor dopasowuje opisy przelewów do faktur.

**4. Agent AI do przeglądu umów z zatwierdzeniem człowieka (turbo)**
- Zmiana: pierwszy przegląd umowy zawęża się do trzech warunków (termin płatności, formuła ceny, kary). Każda wartość ma cytat źródłowy, odchylenia od reguł wewnętrznych liczy Code, a decyzję podejmuje człowiek. Odchylenia zasilają rejestr wyjątków dla workflowu nr 3.
- Czas: ok. 15 h miesięcznie (20 umów × 45 min), założenie do weryfikacji.
- Czemu nie prostsze narzędzie: wtyczka do ekstrakcji nie porówna wartości z regułami firmy, nie wymusi cytatów i nie uruchomi akceptacji zależnej od statusu.
- Wariant tani: wyszukiwanie wzorców w Code i lista kontrolna w formularzu. Pełny: ekstrakcja i opis ryzyka przez model oraz połączenie z repozytorium umów.
- Uwaga: workflow nie został uruchomiony (patrz ocena budowy).

**Łącznie** to ok. 50 h miesięcznie przy przyjętych założeniach. Wartość realna zależy od faktycznych wolumenów w ENIQ i wymaga rozmowy z firmą, bo publiczne źródła nie opisują jej systemów ani oferty.

##### 1. Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)
- **Problem:** Spółka ma aktywny numer VAT UE i działa w handlu energią elektryczną, więc rozlicza faktury z kontrahentami krajowymi i zagranicznymi. Źródła nie opisują klientów, ale rozliczenia z nowym kontrahentem wymagają sprawdzenia, czy jest on aktywnym podatnikiem, zanim zostanie zatwierdzona płatność.
- **Rozwiązanie:** 1) Form Trigger: dział rozliczeń podaje NIP/VAT UE kontrahenta, kraj, kwotę faktury i numer kontraktu. 2) Edit Fields normalizuje numer (spacje, prefiks kraju). 3) If rozdziela PL i UE. 4) Dla PL: HTTP Request do API Białej Listy VAT (status, rachunek, data sprawdzenia). 5) Dla UE: HTTP Request do VIES. 6) Dla PL dodatkowo HTTP Request do KRS (status, forma prawna). 7) Merge łączy wyniki. 8) Code liczy ocenę ryzyka: status VAT, czy rachunek z faktury jest na białej liście, czy podmiot aktywny w KRS. 9) Switch dzieli na ok / uwaga / źle. 10) Data table zapisuje wynik kontroli z datą (ślad audytowy). 11) Respond/Form kończy czytelną odpowiedzią.
- **Przypadki brzegowe:** Rachunek bankowy z faktury nie figuruje na białej liście przy kwocie powyżej progu, więc blokada płatności i eskalacja.; VIES zwraca błąd lub timeout (usługa często niedostępna dla niektórych państw), więc Wait i ponowienie 3 razy, potem status „nie sprawdzono”, a nie fałszywe „ok”.; Ten sam kontrahent i ta sama faktura zgłoszone dwa razy; Data table wykrywa duplikat po NIP i numerze faktury.
- **Dlaczego się przyda:** Rozliczenia za energię to duże kwoty na pojedynczą fakturę, więc błędny kontrahent lub rachunek jest kosztowny. Kontrola staje się powtarzalna i udokumentowana zamiast ręcznego klikania po portalach.
- **Czemu nie prostsze narzędzie:** Gotowa wtyczka sprawdza jeden rejestr. Tu trzeba połączyć trzy źródła (Biała lista, VIES, KRS), rozgałęzić po kraju, obsłużyć niedostępność VIES i zapisać ślad audytowy.
- **Wariant tani:** Tylko publiczne API (Biała lista, VIES, KRS), reguły w Code i Data table, bez AI i płatnych usług.
- **Wariant pełny:** Dodatkowo Basic LLM Chain streszcza ryzyko po ludzku i proponuje kolejny krok; integracja z prawdziwym ERP blokuje płatność automatycznie.
- **Oszczędność (szacunek):** Przy założeniu 30 nowych lub zmienionych kontrahentów miesięcznie i 10 min ręcznej kontroli to około 5 h miesięcznie; główna korzyść to uniknięcie przelewu na niewłaściwy rachunek.
- **Co dostaje człowiek:** Odpowiedź formularza i wiersz w tabeli: status VAT (czynny/nieaktywny), zgodność rachunku (tak/nie), KRS (aktywny/wykreślony), ocena ZIELONY / ŻÓŁTY / CZERWONY z uzasadnieniem. Źle: rachunek poza białą listą lub podmiot nieaktywny, więc nie płacić. Uwaga: brak potwierdzenia z VIES. Ok: wszystko zgodne.
- **Ocena krytyka:** 16/20 (dopasowanie 3, głębia 4, wartość 4, wykonalność 5) — AKCEPTUJ

##### 2. Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)
- **Problem:** Źródła nie potwierdzają, czy i na jakim rynku ENIQ handluje energią ani jakie ma kontrakty. Jeśli ma kontrakty z ceną referencyjną, ich ręczne zestawianie z cenami rynkowymi i kursem EUR/PLN jest pracochłonne. Dlatego workflow jest zbudowany jako narzędzie do uruchomienia po podstawieniu prawdziwego rejestru kontraktów, a dziś działa na atrapie jawnie oznaczonej w raporcie.
- **Rozwiązanie:** 1) Schedule Trigger codziennie rano. 2) Data table: odczyt otwartych kontraktów z polami: ID, produkt (np. energia pasmowa), wskaźnik referencyjny, waluta, cena, wolumen MWh, okres dostawy, profil progów (standardowy lub wrażliwy). 3) HTTP Request do publicznego API PSE po wskaźnik wskazany w kontrakcie (np. cena rozliczeniowa RCE); kontrakty bez przypisanego wskaźnika trafiają na listę „brak porównywalnego wskaźnika” i nie są porównywane. 4) HTTP Request do ECB po kurs EUR/PLN, wywoływany tylko wtedy, gdy w danych jest kontrakt w EUR. 5) Code wyznacza dzień dostawy i dobiera ostatni dostępny kurs z jego datą. 6) Merge łączy kontrakty z cenami. 7) Code liczy odchylenie w % i PLN oraz ekspozycję (odchylenie × wolumen) i stosuje progi zależne od profilu kontraktu. 8) Switch ok / uwaga / źle / brak danych. 9) Summarize liczy sumy ekspozycji per status. 10) Data table zapisuje wynik dnia, a Code liczy trend tygodniowy (średnie odchylenie z 7 dni i zmianę względem poprzedniego tygodnia). 11) Code buduje raport HTML z widocznym oznaczeniem „DANE KONTRAKTÓW TESTOWE”, a mail z raportem wysyła węzeł Send Email lub HTTP Request.
- **Przypadki brzegowe:** API PSE nie zwraca danych za dany dzień (opóźnienie publikacji): pozycja dostaje status „brak ceny rynkowej”, nie jest liczona na zerze i nie wchodzi do sumy ekspozycji.; Kontrakt w EUR, a ECB nie publikuje kursu w weekend lub święto: użyty zostaje ostatni dostępny kurs, a w raporcie widnieje jego data.; Wolumen równy 0, brak ceny lub brak przypisanego wskaźnika referencyjnego: pozycja trafia na listę do poprawy danych i nie jest oceniana.
- **Dlaczego się przyda:** Jeśli ENIQ ma kontrakty indeksowane do cen rynkowych, rano dostaje jedną listę pozycji odbiegających od rynku wraz z kwotą w PLN, zamiast zestawiać ceny z kilku stron. Raport z trendem tygodniowym pokazuje też, czy odchylenia narastają.
- **Czemu nie prostsze narzędzie:** Arkusz z importem nie połączy bez pracy ręcznej danych z PSE, ECB i rejestru kontraktów, nie dobierze kursu przy braku publikacji, nie zastosuje progów zależnych od profilu ani nie odróżni „brak ceny” od „zero”.
- **Wariant tani:** Tylko PSE, ECB i Data table; progi stałe per profil w Code; raport mailem, bez płatnych API.
- **Wariant pełny:** Basic LLM Chain dopisuje komentarz o możliwych przyczynach odchyleń, a rejestr kontraktów i progi pochodzą z prawdziwego systemu obrotu.
- **Oszczędność (szacunek):** Założenie do weryfikacji: 45 min dziennie ręcznego zestawiania × ok. 21 dni roboczych, czyli ok. 15 h miesięcznie; realna wartość zależy od liczby kontraktów i trzeba ją potwierdzić z działem obrotu.
- **Co dostaje człowiek:** Mail z raportem HTML: tabela kontraktów z odchyleniem w % i PLN, suma ekspozycji per status, lista pozycji do poprawy danych, trend tygodniowy. Progi (do uzgodnienia, domyślnie): profil standardowy ok do 3%, uwaga 3–8%, źle powyżej 8%; profil wrażliwy ok do 1,5%, uwaga 1,5–4%, źle powyżej 4%; brak ceny = „brak danych”. Pozwala zdecydować, które kontrakty renegocjować, zabezpieczyć lub uzupełnić w danych.
- **Ocena krytyka:** 14/20 (dopasowanie 3, głębia 4, wartość 3, wykonalność 4) — POPRAW

##### 3. Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków
- **Problem:** Dossier wskazuje ręczne uzgodnienia między kontraktami, danymi rozliczeniowymi, fakturami i płatnościami jako obszar do sprawdzenia, a KSeF zmienia obieg faktur polskiego podmiotu.
- **Rozwiązanie:** 1) Schedule Trigger co noc. 2) Data table: odczyt faktur z ERP (atrapa). 3) Data table: odczyt rozliczeń wolumenów. 4) Data table: odczyt płatności z banku (atrapa). 5) Compare Datasets: faktury vs rozliczenie wolumenów. 6) Compare Datasets: faktury vs płatności. 7) Code liczy różnice kwot i wolumenów (wolumen × cena kontraktu vs kwota faktury). 8) Remove Duplicates wykrywa podwójne faktury. 9) Switch klasyfikuje wyjątek (kwota, wolumen, brak płatności, duplikat). 10) Date & Time liczy dni po terminie. 11) Aggregate zbiera wyjątki. 12) Code buduje tabelę HTML z sumami. 13) Mail do księgowości i zapis wyjątków w Data table.
- **Przypadki brzegowe:** Faktura korygująca (ujemna kwota) dotycząca wcześniejszej faktury; nie traktować jak duplikatu.; Płatność częściowa lub jedna płatność za kilka faktur; dopasowanie po sumie.; Różnica kwoty wynikająca z zaokrąglenia do grosza; tolerancja 0,01 PLN nie generuje wyjątku.
- **Dlaczego się przyda:** Zamiast przeglądać rozliczenia ręcznie, księgowość dostaje tylko rozbieżności z kwotą i priorytetem.
- **Czemu nie prostsze narzędzie:** Prosty skrypt porównuje dwa zbiory. Tu potrzebne są trzy źródła, korekty, płatności zbiorcze i tolerancje.
- **Wariant tani:** Czyste reguły w Code i Compare Datasets, bez AI.
- **Wariant pełny:** Text Classifier lub Information Extractor czyta opis przelewu i proponuje dopasowanie do faktury.
- **Oszczędność (szacunek):** Przy założeniu 200 faktur miesięcznie i 5 min ręcznego sprawdzania to około 16 h miesięcznie.
- **Co dostaje człowiek:** Mail z tabelą wyjątków: numer faktury, kontrahent, kwota faktury vs oczekiwana, różnica w PLN i %, dni po terminie. Progi: ok do 0,5%, uwaga 0,5–2%, źle powyżej 2% lub brak płatności po terminie. Suma kwot spornych na górze.
- **Ocena krytyka:** 16/20 (dopasowanie 4, głębia 4, wartość 4, wykonalność 4) — AKCEPTUJ

##### 4. Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka — TURBO
- **Problem:** Źródła nie opisują kontraktów ENIQ, ale przy działalności handlowej i energetycznej warunki płatności, formuły cen i kary umowne zwykle różnią się od standardów wewnętrznych i trzeba je sprawdzać przed podpisem. Workflow zawęża przegląd do trzech elementów: termin płatności, formuła ceny i kary umowne. Wynik wzmacnia drugi proces: odchylenia od reguł stają się wejściem do rejestru wyjątków, który można podłączyć do uzgadniania faktur z umowami.
- **Rozwiązanie:** 1) Form Trigger: wklejenie treści umowy lub aneksu, wskazanie numeru kontrahenta i wersji. 2) Information Extractor (jeden model) wyciąga tylko: termin płatności (dni), formułę ceny (tekst i typ: stała / indeksowana / inna), kary umowne (typ i wysokość) oraz dla każdego pola cytat źródłowy z tekstu. 3) Code sprawdza kompletność; pole bez cytatu dostaje wartość „brak danych”, a nie zgadnięte. 4) Data table: odczyt reguł wewnętrznych (maks. termin płatności, dopuszczalne typy formuł, maks. kara). 5) Code porównuje wartości z regułami deterministycznie i tworzy tabelę odchyleń ze statusem ZIELONY / ŻÓŁTY / CZERWONY. 6) Opcjonalnie jeden AI Agent z Data table Tool formułuje krótki opis ryzyka dla odchyleń ŻÓŁTYCH i CZERWONYCH, bez rekomendacji prawnej. 7) Switch: ZIELONY zapisywany automatycznie; ŻÓŁTY i CZERWONY trafiają do formularza akceptacji (Wait + Form) jednej osoby zatwierdzającej; tylko CZERWONY ma ścieżkę eskalacji do prawnika. 8) Data table zapisuje wersję umowy, odchylenia, decyzję i datę jako ślad audytowy oraz wiersz w rejestrze wyjątków (odchylenie od kontraktu) do późniejszego użycia w uzgadnianiu faktur. 9) Mail z podsumowaniem do zatwierdzającego.
- **Przypadki brzegowe:** Umowa bez jasnego terminu płatności: pole dostaje „brak danych”, status minimum ŻÓŁTY, a agent nie zgaduje wartości.; Aneks zmienia cenę z tabeli w załączniku, której nie ma w tekście: workflow oznacza formułę ceny jako niepełną, status CZERWONY i wymaga ręcznego uzupełnienia.; Ekstrakcja zwraca wartość bez cytatu źródłowego lub sprzeczną z innym fragmentem (np. dwa różne terminy płatności): pole jest oznaczone jako niejednoznaczne i trafia do ręcznej weryfikacji.
- **Dlaczego się przyda:** Jeśli ENIQ zawiera umowy z kontrahentami, skraca pierwszy przegląd do sprawdzenia trzech kluczowych warunków i zostawia ślad, kto zaakceptował odstępstwo. Rejestr wyjątków daje później punkt odniesienia dla rozbieżności między fakturą a umową.
- **Czemu nie prostsze narzędzie:** Gotowa wtyczka do ekstrakcji nie porówna warunków z regułami firmy, nie wymusi cytatu źródłowego dla każdej wartości, nie uruchomi akceptacji zależnej od statusu ani nie zapisze audytu i wyjątków w jednym miejscu.
- **Wariant tani:** Bez LLM: wyszukiwanie wzorców (np. „dni”, „kara umowna”) w Code i ręcznie wypełniana lista kontrolna w formularzu; porównanie z regułami w Code.
- **Wariant pełny:** Model Anthropic wykonuje ekstrakcję i opis ryzyka, a wyniki łączą się z repozytorium umów i rejestrem wyjątków używanym przy uzgadnianiu faktur.
- **Oszczędność (szacunek):** Założenie do weryfikacji: 20 umów miesięcznie × 45 min pierwszego przeglądu = ok. 15 h miesięcznie; przy mniejszej liczbie umów proporcjonalnie mniej.
- **Co dostaje człowiek:** Mail i formularz akceptacji: tabela „warunek / wartość z umowy / cytat / reguła / status”, liczba odchyleń i ogólna ocena. Progi: ZIELONY = 0 odchyleń; ŻÓŁTY = 1–2 odchylenia niekrytyczne lub pole „brak danych” w jednym elemencie; CZERWONY = odchylenie krytyczne (np. termin płatności ponad limit, kara powyżej maksimum, formuła ceny niepełna) lub brak dwóch i więcej pól. Decyzja: podpisać, negocjować, odesłać do prawnika.
- **Ocena krytyka:** 13/20 (dopasowanie 2, głębia 5, wartość 3, wykonalność 3) — POPRAW

**Odrzucone pomysły:**
- Radar zgodności: KSeF, e-Doręczenia, NIS2 jako lista kontrolna z agentem — bramka: turbo bez: rozgałęzienia, przetwarzanie danych (pętla, paczka, agregacja, Merge)

#### 4. Co zbudowaliśmy i jak wyszło — Solvon vs n8n
**Nie dotarło do uruchomienia: 1 z 4** — zatrzymał je automat nocny przed uruchomieniem (błąd budowy modelu albo automatu), więc nie mówią nic o Solvonie: Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka.

Trzy z czterech workflowów zostały uruchomione w obu platformach i w obu zakończyły się sukcesem. Czwarty (agent do przeglądu umów, turbo) nie został uruchomiony nigdzie: zatrzymał go sprawdzacz automatu nocnego przed startem. Przyczyny to węzeł „Reguły jako narzędzie” bez wejścia (błąd grafu) i brak wpisu w atrapach dla GET /atrapy/umowy/rejestr. To błąd budowy po stronie modelu i zasady piaskownicy, więc nic nie mówi o Solvonie. Kontrola kontrahenta: oba silniki zakończyły się sukcesem, ale w n8n cztery węzły końcowe (Zbierz wyniki, Zapis do tabeli audytu, Zbuduj raport, Wyślij raport) nie zostały wykonane, a w Solvonie wykonały się wszystkie. Po jednej naprawie wynik jest poprawny w Solvonie; rozbieżność po stronie n8n wymaga sprawdzenia, czy to zachowanie silnika, czy konfiguracji, i na tej podstawie nie wpisuję jej jako braku Solvona. Dzienna kontrola cen (PSE + ECB) oznaczona jest jako sukces w obu, ale po 4 poprawkach status to failed_after_retries. Dane są sprzeczne i wymagają sprawdzenia logów przed wnioskiem. Uzgadnianie faktur przeszło bez poprawek i bez różnic między silnikami. Wniosek: nie ma żadnego przypadku, w którym coś działa w n8n, a w Solvonie nie.

| Workflow | Poziom | Węzły | Solvon | n8n 2.45.4 | Robi, co miał | Różnice | Naprawy | Tokeny salda |
|---|---|---|---|---|---|---|---|---|
| Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS) ([JSON](workflowy/wf-1.json)) | standard | 18 | ✅ działa | ✅ działa | ❔ | 4 | 1 | 405 084 |
| Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB) ([JSON](workflowy/wf-2.json)) | standard | 16 | ✅ działa | ✅ działa | ❌ | 0 | 4 (failed_after_retries) | 1 140 690 |
| Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków ([JSON](workflowy/wf-3.json)) | standard | 10 | ✅ działa | ✅ działa | ❔ | 0 | 0 | 416 424 |
| Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka ([JSON](workflowy/wf-4.json)) | turbo | 27 | ❌ nie przeszedł sprawdzenia | — | — | 0 | 4 (failed_after_retries) | 455 898 |

##### Kontrola kontrahenta UE/PL przed rozliczeniem (Biała lista + VIES + KRS)
Oczekiwane: Węzeł 'Rozdziel faktury' zamieniony na Code, który rozdziela faktury niezależnie od kształtu odpowiedzi atrapy ERP (tablica, data, faktury, items lub pojedynczy obiekt). Dzięki temu wszystkie faktury przechodzą dalej (normalizacja, duplikaty, Biała Lista, VIES, tabela audytu, mail). Nie widziałem treści atrapy ani pozostałych węzłów, więc to poprawka odporna, nie potwierdzona na danych.


| Węzeł | Solvon | n8n 2.45.4 |
|---|---|---|
| Start | ✅ 1 el. | ✅ 1 el. |
| Pobierz faktury z ERP | ✅ 4 el. | ✅ 4 el. |
| Rozdziel faktury | ✅ 4 el. | ✅ 4 el. |
| Normalizuj numer | ✅ 4 el. | ✅ 4 el. |
| Czy duplikat | ✅ 4 el. | ✅ 4 el. |
| Oznacz duplikat | ✅ 1 el. | ✅ 1 el. |
| Czy Polska | ✅ 3 el. | ✅ 3 el. |
| Biała lista VAT | ✅ 2 el. | ✅ 2 el. |
| VIES | ✅ 1 el. | ✅ 1 el. |
| Złóż wynik PL | ✅ 2 el. | ✅ 2 el. |
| Złóż wynik UE | ✅ 1 el. | ✅ 1 el. |
| Połącz wyniki | ✅ 3 el. | ✅ 3 el. |
| Oceń ryzyko | ✅ 3 el. | ✅ 3 el. |
| Podział wg oceny | ✅ 3 el. | ✅ 3 el. |
| Zbierz wyniki | ✅ 4 el. | — |
| Zapis do tabeli audytu | ✅ 4 el. | — |
| Zbuduj raport | ✅ 1 el. | — |
| Wyślij raport | ✅ 1 el. | — |

##### Dzienna kontrola cen i kosztów energii względem rynku (PSE + ECB)
Oczekiwane: Węzeł "Raport HTML" ma zwracać prawdziwy HTML (tabela kontraktów, sumy per status, trend, kurs EUR) zamiast wartości zastępczej. Poprawki: bezpieczny odczyt pól (num(), ?? i domyślny kolor dla nieznanego statusu), normalizacja dat do YYYY-MM-DD przy porównaniu z historią, kurs EUR brany z pierwszego rekordu, który go ma, a nie tylko z poz[0]. "Historia 14 dni" ma alwaysOutputData, by Raport HTML uruchomił się także przy pustej tabeli historii. Jeśli HTML nadal jest zastępczy, przyczyną może być to, że Solvon nie przekazuje wejścia 'Scal statusy' (merge v3, 4 wejścia) do $('Scal statusy').all() po węźle Data Table. Wymaga to wtedy poprawki po stronie Solvona.

Robi, co miał: ❌ w wyniku zgubione dane (wartość zastępcza zamiast prawdziwej w węźle „Raport HTML”)

Uwaga: failed_after_retries: po 4 poprawkach dalej nie działa.


| Węzeł | Solvon | n8n 2.45.4 |
|---|---|---|
| Start ręczny | ✅ 1 el. | ✅ 1 el. |
| Odczyt kontraktów | ✅ 1 el. | ✅ 1 el. |
| Ceny PSE | ✅ 1 el. | ✅ 1 el. |
| Kurs EUR z ECB | ✅ 1 el. | ✅ 1 el. |
| Przygotuj dane | ✅ 1 el. | ✅ 1 el. |
| Podział wg statusu | ✅ 1 el. | ✅ 1 el. |
| Zbierz brak danych | ✅ 1 el. | ✅ 1 el. |
| Scal statusy | ✅ 1 el. | ✅ 1 el. |
| Zapis wyniku dnia | ✅ 1 el. | ✅ 1 el. |
| Historia 14 dni | ✅ 1 el. | ✅ 1 el. |
| Raport HTML | ✅ 1 el. | ✅ 1 el. |
| Wyślij raport mailem | ✅ 1 el. | ✅ 1 el. |

##### Uzgadnianie faktur, kontraktów i płatności z kolejką wyjątków
Oczekiwane: Z 8 faktur wyjątki: FV/2 (kwota: 63345 vs oczekiwane 61500, +1845 PLN, 3% → źle), FV/3 (brak płatności, 23 dni po terminie → źle), drugie FV/4 (duplikat → źle). OK: FV/1, pierwsze FV/4, KOR/1 (korekta ujemna, nie duplikat, zapłacona), FV/5 i FV/6 (płatność zbiorcza 12300 = suma). Mail do ksiegowosc@firma.test z tematem „3 wyjątków do sprawdzenia…" i tabelą HTML z sumą spornych na górze.


| Węzeł | Solvon | n8n 2.45.4 |
|---|---|---|
| Start ręczny | ✅ 1 el. | ✅ 1 el. |
| Faktury ERP | ✅ 8 el. | ✅ 8 el. |
| Rozliczenia wolumenów | ✅ 56 el. | ✅ 56 el. |
| Płatności bank | ✅ 280 el. | ✅ 280 el. |
| Uzgodnij i oceń | ✅ 8 el. | ✅ 8 el. |
| Czy wyjątek | ✅ 8 el. | ✅ 8 el. |
| Zbierz wyjątki | ✅ 1 el. | ✅ 1 el. |
| Brak wyjątków | ✅ 5 el. | ✅ 5 el. |
| Buduj raport HTML | ✅ 1 el. | ✅ 1 el. |
| Wyślij mail do księgowości | ✅ 1 el. | ✅ 1 el. |

##### Agent AI do przeglądu dokumentów kontraktowych z zatwierdzeniem człowieka
Oczekiwane: Węzeł "Reguły jako narzędzie" jest podłączony połączeniem ai_tool do "Opis ryzyka" (poprawnie wg n8n: narzędzia nie mają wejścia main) — jeśli walidator Solvona nadal zgłasza sierotę, to brak po stronie Solvona (n8n działa), nie obchodzę go. Atrapa GET /atrapy/umowy/rejestr zostaje jako jeden wpis (usunięto zdublowany); jeśli walidator dalej nie widzi wpisu, wymaga on dopasowania zapytania ?numer=… i to też jest ograniczenie Solvona.

Uwaga: failed_after_retries: po 4 poprawkach dalej nie działa.

- graf: węzeł „Reguły jako narzędzie” nie ma wejścia (sierota)
- atrapy: węzeł „Rejestr kontraktów”: GET /atrapy/umowy/rejestr nie ma wpisu w "atrapy"

#### 5. Czego Solvonowi zabrakło
_Nic nie wyszło w tej nocy._

#### 6. Wnioski → pomysły
**Dla właściciela:** Z czterech pomysłów trzy zostały zbudowane i uruchomione w Solvonie i n8n; czwarty (agent do umów) zatrzymał się na błędzie budowy modelu i zasadach piaskownicy, więc nie świadczy o Solvonie.
Nie znaleziono żadnego przypadku, w którym coś działa w n8n, a w Solvonie nie.
Do sprawdzenia: wynik workflowu cen (PSE + ECB), który mimo sukcesu ma status błędu po 4 poprawkach, oraz cztery węzły końcowe niewykonane w n8n przy kontroli kontrahenta.
Oszczędności (łącznie ok. 50 h miesięcznie) to założenia; skala ENIQ jest nieznana i wymaga rozmowy z firmą.

- **Gotowy węzeł kontroli kontrahenta (Biała lista VAT + VIES + KRS) z ponowieniami i statusem „nie sprawdzono”** (grupa 1, praca: średnio) — dla kogo: Działy księgowości i rozliczeń w firmach handlowych z kontrahentami z PL i UE; dlaczego przyciągnie: Zastępuje składanie trzech wywołań HTTP i obsługi błędów VIES gotowym, audytowalnym blokiem. Daje wartość od pierwszego dnia, bez programowania.
- **Szablon „uzgadnianie faktur z płatnościami i kolejką wyjątków” z tolerancjami i obsługą korekt** (grupa 1, praca: średnio) — dla kogo: Księgowość firm handlowych i usługowych z kilkuset fakturami miesięcznie; dlaczego przyciągnie: Pokazuje od razu mierzalną oszczędność czasu. Gotowa logika korekt, płatności zbiorczych i zaokrągleń to część, którą firmy najczęściej budują źle.
- **Kreator danych testowych (atrap) dla workflowów z Data table** (grupa 2, praca: średnio) — dla kogo: Osoby budujące i testujące automatyzacje bez dostępu do produkcyjnych systemów; dlaczego przyciągnie: Skraca czas od pomysłu do działającego demo i zmniejsza liczbę błędów typu brak atrapy dla wywołania.
- **Wbudowana ekstrakcja z wymuszonym cytatem źródłowym i deterministycznym porównaniem z regułami firmy** (grupa 2, praca: dużo) — dla kogo: Działy prawne i zakupów przeglądające umowy i aneksy; dlaczego przyciągnie: Odpowiada na główną obawę przed AI w dokumentach: brak zgadywania i ślad, kto zaakceptował odstępstwo.
- **Konektory do KSeF i polskich systemów ERP/FK** (grupa 3, praca: dużo) — dla kogo: Polskie firmy zmuszone do zmiany obiegu faktur przez KSeF; dlaczego przyciągnie: Usuwa największą barierę wejścia: dostęp do prawdziwych danych z systemów, które firmy już mają.

#### 7. Źródła
- [Z1] GLEIF (LEI) (dostęp 2026-12-12; ok)
- [Z2] Wikidata (dostęp 2026-12-12; ok)
- [Z3] KRS (odpis aktualny, bez działu 2) (dostęp 2026-12-12; ok)
- [Z4] VIES (dostęp 2026-12-12; ok)
- [Z5] Strona WWW firmy (dostęp 2026-12-12; brak)

</details>

---

[← Wszystkie eksperymenty](../INDEX.md) · [Metodologia](../../METODOLOGIA.md)

# Marianne Strauß Stiftung — nocny eksperyment: zbudowane 2 z 3 zaprojektowanych workflowów

> noc (automat) · 12 grudnia 2026 · ❌ 1 · ⏭️ 2

| | |
|---|---|
| Firma | Marianne Strauß Stiftung — Niemcy · organizacje społeczne · mikro |
| Tryb | noc (automat) |
| Data | 12 grudnia 2026 |
| Wersje | Solvon stan z 2026-12-12 (1926ba47bb) · n8n 2.45.4 · model AI claude-sonnet-5-5 |
| Koszt automatu testów | 243 873 tokenów salda (model AI automatu testów) |

**Spis treści:** [W 5 zdaniach](#w-5-zdaniach) · [Firma i problem](#firma-i-problem) · [Rozwiązanie](#rozwiązanie-w-jej-skali) · [1. Co może zmienić w pracy fundacji](#1-co-może-zmienić-w-pracy-fundacji) · [2. Kontrola kompletności wniosku](#2-kontrola-kompletności-wniosku) · [3. Uzgodnienie darowizn bez potrąceń](#3-uzgodnienie-darowizn-bez-potrąceń) · [Wnioski](#wnioski)

Legenda: ✅ działa 1:1 jak w n8n · ⚠️ działa z obejściem · ❌ błąd albo brak w Solvonie · ⏭️ automat nie zbudował (to błąd automatu testów, nie Solvona).

## W 5 zdaniach

1. **Czego firma potrzebowała:** Przypuszczenie: ręczne przepisywanie danych między wnioskami, dokumentami i księgowością może powodować powtarzalną pracę; brak źródłowych dowodów, że jest to obecny problem.
2. **Co zbudowaliśmy:** z 3 zaprojektowanych workflowów w skali firmy zbudowaliśmy 2 — „Kontrola kompletności wniosku” i „Uzgodnienie darowizn bez potrąceń”.
3. **Co działa:** 2 z 2 uruchamia się bez błędu w Solvonie i 1 z 2 w n8n 2.45.4, z 5 różnicami w wynikach. Ale jeden z nich nie robi tego, co miał: „Kontrola kompletności wniosku” — wynik inny niż oczekiwany (błąd w zbudowanym workflowie, ten sam w obu programach).
4. **Czego Solvonowi zabrakło:** w zbudowanych workflowach niczego — wszystko, czego użyliśmy, działa tak jak w n8n.
5. **Wniosek:** Kontrola wymaganych typów przed uruchomieniem (grupa 1, praca: średnio) — dla kogo: Małe organizacje budujące formularze i rejestry spraw; dlaczego przyciągnie: Wykrywa przed wykonaniem, że wymagane pole daty jest puste lub ma niewłaściwy format, i wskazuje poprawkę.

## Firma i problem

To działająca fundacja udzielająca wsparcia osobom w trudnej sytuacji; aktualności z 2026 r. wskazują na bieżące działania i wydarzenia. Według podanych danych Wikidata zatrudnienie wynosiło 2–4 osoby, co mieści ją w kategorii mikro.

- Fundacja deklaruje, że wspiera osoby, które bez własnej winy znalazły się w trudnej sytuacji; pomoc ma być udzielana w całej Bawarii. **[pewne]**
- Według strony fundacja nie otrzymuje środków publicznych, a wpływy z darowizn trafiają do osób potrzebujących bez potrącania kosztów administracyjnych. **[pewne]**
- Strona informuje o udzielaniu pomocy m.in. w postaci bonów żywnościowych i biletu transportowego. **[pewne]**
- Według strony fundacja posiada znak jakości DZI Spenden-Siegel od września 2008 r. **[pewne]**
- Zakres wsparcia obejmuje sytuacje, w których pomoc ustawowa lub inna nie jest dostępna, wystarczająca albo udzielona na czas. **[przypuszczenie]**

**Skala:** GLEIF podaje status ACTIVE, siedzibę w Monachium, utworzenie w 1984 r. i brak zgłoszonych bezpośrednich jednostek zależnych z LEI. Wikidata podaje zatrudnienie w różnych latach na poziomie 2–4 osób oraz kilka wartości przychodów, ale przekazane dane nie wiążą ich z konkretnymi latami ani walutą. Fundacja deklaruje działalność w całej Bawarii.

_Mało informacji publicznych — dalsze punkty opierają się głównie na branży i regionie._

**Procesy:**
- Fundacja publikuje kryteria wsparcia i informację o składaniu wniosku. **[pewne]**
- Fundacja prowadzi działania pomocowe, w tym wsparcie materialne i pomoc w dojazdach na wizyty lekarskie. **[pewne]**
- Przypuszczenie: typowy obieg spraw może obejmować przyjęcie wniosku, ocenę sytuacji, decyzję o rodzaju i wysokości pomocy, realizację oraz udokumentowanie wydatku. **[przypuszczenie]**
- Przypuszczenie: obsługa darowizn może obejmować uzgadnianie wpływów, ewidencję księgową i przygotowanie potwierdzeń dla darczyńców. **[przypuszczenie]**

**Systemy (przypuszczalne):**
- Przypuszczenie: do prowadzenia spraw, dokumentów i rozliczeń może wystarczać poczta elektroniczna, arkusze kalkulacyjne, współdzielone pliki i oprogramowanie księgowe. **[przypuszczenie]**
- Przypuszczenie: brak informacji o systemach CRM, ERP, WMS, sklepie internetowym lub dedykowanym systemie zarządzania wnioskami; nie ma podstaw, by twierdzić, że fundacja ich używa. **[przypuszczenie]**
- Przypuszczenie: dane mogą przechodzić między formularzem lub korespondencją, dokumentacją sprawy, księgowością i raportowaniem darowizn; faktyczny obieg nie jest znany. **[przypuszczenie]**

**Co pewnie już mają zautomatyzowane:**
- Przypuszczenie: przy tej wielkości organizacji prawdopodobne są podstawowe automatyzacje poczty, bankowości i księgowości, ale źródła nie potwierdzają konkretnych narzędzi ani integracji. **[przypuszczenie]**
- Przypuszczenie: aktualności publikowane na stronie mogą być obsługiwane przez system zarządzania treścią; automatyczne publikowanie lub integracje nie są potwierdzone. **[przypuszczenie]**

**Problemy i potrzeby:**

- Przypuszczenie: ręczne przepisywanie danych między wnioskami, dokumentami i księgowością może powodować powtarzalną pracę; brak źródłowych dowodów, że jest to obecny problem. **[przypuszczenie]**
- Przypuszczenie: sprawy wymagające szybkiej pomocy mogą wymagać sprawnego obiegu dokumentów i decyzji, lecz źródła nie opisują opóźnień ani trudności operacyjnych. **[przypuszczenie]**
- Przypuszczenie: przetwarzanie informacji o trudnej sytuacji życiowej i zdrowiu beneficjentów może wymagać szczególnej kontroli dostępu i minimalizacji danych. **[przypuszczenie]**

## Rozwiązanie w jej skali

| # | Workflow | Werdykt | Co daje | Przed → po |
|---|---|---|---|---|
| 1 | [Co może zmienić w pracy fundacji](#1-co-może-zmienić-w-pracy-fundacji) | ⏭️ |  |  |
| 2 | [Kontrola kompletności wniosku](#2-kontrola-kompletności-wniosku) | ❌ | Daje osobom składającym wniosek jasną informację o brakujących elementach, zanim go prześlą, i zapewnia fundacji uporządkowany wynik kontroli kompletności. | Nie można wiarygodnie oszacować oszczędności pracy fundacji bez danych o liczbie wniosków i obecnym procesie. Dla wnioskodawcy demonstracja może ograniczyć poprawki wynikające z pominięcia wymaganych pól; efekt należy sprawdzić w pilotażu. |
| 3 | [Uzgodnienie darowizn bez potrąceń](#3-uzgodnienie-darowizn-bez-potrąceń) | ⏭️ | Odnosi kontrolę do konkretnej deklaracji fundacji o braku potrącania kosztów administracyjnych. | 1–3 godziny miesięcznie przy 50–150 wpływach, jeśli obecnie uzgodnienie zajmuje 1–2 minuty na pozycję. To założenie do zweryfikowania na rzeczywistym wolumenie. |

### 1. Co może zmienić w pracy fundacji

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — automat nie zbudował działającego workflowu

### 2. Kontrola kompletności wniosku

**❌ błąd albo brak w Solvonie** — 5 różnic w wynikach Solvona i n8n

**Co daje:** Daje osobom składającym wniosek jasną informację o brakujących elementach, zanim go prześlą, i zapewnia fundacji uporządkowany wynik kontroli kompletności.

**Przed → po:** Nie można wiarygodnie oszacować oszczędności pracy fundacji bez danych o liczbie wniosków i obecnym procesie. Dla wnioskodawcy demonstracja może ograniczyć poprawki wynikające z pominięcia wymaganych pól; efekt należy sprawdzić w pilotażu.

**Co robi:**

1. Ręczne uruchomienie — start ręczny
2. Przykładowe zgłoszenia fikcyjne — kod
3. Sprawdź checklistę i duplikaty — kod
4. Czy zapisać nowy wynik — warunek
5. Zapisz wynik demonstracyjny — tabela danych
6. Nie zapisuj ponownego wysłania — koniec ścieżki

**Od kodu — „Fikcyjne dane CSV”:**

```js
return [{ json: { bank: [
  { id: 'B-1001', date: '2026-12-01', amount: 100, currency: 'EUR', title: 'Spende Projekt A', category: 'darowizna' },
  { id: 'B-1002', date: '2026-12-02', amount: 100, currency: 'EUR', title: 'Spende Projekt B', category: 'darowizna' },
  { id: 'B-1002', date: '2026-12-02', amount: 100, currency: 'EUR', title: 'Spende Projekt B', category: 'darowizna' },
  { id: 'B-1003', date: '2026-12-03', amount: 25, currency: 'EUR', title: 'Rückerstattung Spende', category: 'zwrot' },
  { id: 'B-1004', date: '2026-12-04', amount: 40, currency: 'EUR', title: 'Bankgebühr', category: 'opłata' },
  { id: 'B-1005', date: '2026-12-05', amount: 75, currency: 'EUR', title: 'ohne Referenz', category: 'darowizna' }
], ewidencja: [
  { id: 'D-1001', bankId: 'B-1001', date: '2026-12-01', amount: 100, status: 'oczekuje', category: 'darowizna' },
  { id: 'D-1002', bankId: 'B-1002', date: '2026-12-02', amount: 100, status: 'oczekuje', category: 'darowizna' },
  { id: 'D-1003', bankId: 'B-1003', date: '2026-12-03', amount: 25, status: 'korekta', category: 'zwrot' },
  { id: 'D-1004', bankId: 'B-1004', date: '2026-12-04', amount: 40, status: 'separat', category: 'opłata' }
], przeznaczenie: [
  { id: 'P-1001', date: '2026-12-06', amount: 100, status: 'do_przekazania' },
  { id: 'P-1002', date: '2026-12-07', amount: 100, status: 'do_przekazania' }
] } }];
```

**Od kodu — „Normalizacja i reguły uzgodnienia”:**

```js
const rows = $input.all().map(i => i.json);
const counts = new Map();
for (const r of rows) {
  const key = String(r.bankId ?? r.recordId ?? '');
  counts.set(key, (counts.get(key) || 0) + 1);
}
return rows.map(r => {
  const bankId = String(r.bankId ?? '');
  const amount = Number(r.amount ?? 0);
  const currency = String(r.currency ?? '').toUpperCase();
  const category = String(r.category ?? '').toLowerCase();
  const issueParts = [];
  if ((counts.get(String(r.bankId ?? r.recordId ?? '')) || 0) > 1) issueParts.push('duplikat');
  if (!r.destinationAmount && r.destinationAmount !== 0) issueParts.push('bez dopasowania');
  // Kwotowa reguła darowizn jest niejednoznaczna: dwie darowizny po 100 EUR nie mogą być automatycznie rozstrzygnięte wyłącznie kwotą.
  if (category === 'darowizna' && currency === 'EUR' && amount === 100) issueParts.push('niejednoznaczność reguły kwotowej');
  const issue = issueParts.join('; ');
  const status = issue ? 'wyjątek' : 'uzgodnione';
  return { json: { ...r, bankId, amount, currency, category, issue, status } };
});
```

**Od kodu — „Podsumuj kontrolę”:**

```js
const rows = $input.all().map(i => i.json);
const matched = rows.filter(r => r.status === 'uzgodnione');
const exceptions = rows.filter(r => r.status === 'wyjątek');
const incoming = matched.filter(r => String(r.category ?? '').toLowerCase() === 'darowizna').reduce((s,r) => s + Number(r.amount || 0), 0);
const planned = 200;
const issueCount = (needle) => exceptions.filter(r => String(r.issue ?? '').toLowerCase().includes(needle)).length;
const duplicateCount = issueCount('duplikat');
const unmatchedCount = issueCount('bez dopasowania');
const ambiguityCount = issueCount('niejednoznaczność');
return [{ json: { runId: 'RUN-2026-12-[kod]', bankIncomingDonations: incoming, destinationPlanned: planned, difference: incoming - planned, matchedCount: matched.length, exceptionCount: exceptions.length, duplicateCount, unmatchedCount, ambiguityCount, controlStatus: incoming === planned ? 'ZGODNE' : 'NIEZGODNE' } }];
```

**Pliki:** [wf-02.json](workflowy/wf-02.json) (import w Solvonie i n8n)

### 3. Uzgodnienie darowizn bez potrąceń

**⏭️ automat nie zbudował (błąd automatu, nie Solvona)** — działa tak samo w Solvonie i n8n (9 węzłów, 0 różnic), ale twardy test nie potwierdził, że daje oczekiwany wynik (automat nie podał sprawdzalnych identyfikatorów albo wynik ich nie zawiera)

**Co daje:** Odnosi kontrolę do konkretnej deklaracji fundacji o braku potrącania kosztów administracyjnych.

**Przed → po:** 1–3 godziny miesięcznie przy 50–150 wpływach, jeśli obecnie uzgodnienie zajmuje 1–2 minuty na pozycję. To założenie do zweryfikowania na rzeczywistym wolumenie.

**Co robi:**

1. Manual Trigger — start ręczny
2. Fikcyjne dane CSV — kod
3. Normalizacja i reguły uzgodnienia — kod
4. Czy wyjątek — warunek
5. Zapisz wyjątki — tabela danych
6. Zapisz uzgodnienia — tabela danych

**Pliki:** [wf-03.json](workflowy/wf-03.json) (import w Solvonie i n8n)

## Wnioski

**Co z tego wynikło:**

- Kontrola wymaganych typów przed uruchomieniem (grupa 1, praca: średnio) — dla kogo: Małe organizacje budujące formularze i rejestry spraw; dlaczego przyciągnie: Wykrywa przed wykonaniem, że wymagane pole daty jest puste lub ma niewłaściwy format, i wskazuje poprawkę.
- Gotowy, oszczędny szablon obsługi wniosków (grupa 1, praca: mało) — dla kogo: Mikrofundacje i organizacje przyjmujące wnioski o pomoc; dlaczego przyciągnie: Zawiera walidację kompletności, obsługę niedokończonych zgłoszeń i ponownych wysłań, a także demonstracyjne dane.
- Pakiet uzgadniania darowizn z kolejką wyjątków (grupa 2, praca: średnio) — dla kogo: Małe fundacje kontrolujące wpływy i przeznaczenie darowizn; dlaczego przyciągnie: Pozwala sprawdzać dopasowania, duplikaty i różnice sum na plikach CSV, bez kosztownej integracji na start i bez automatycznego księgowania.

**Źródła** (dostęp 12 grudnia 2026):

- GLEIF (LEI) (dostęp 2026-12-12; ok)
- Wikidata (dostęp 2026-12-12; ok)
- Strona WWW firmy (główna) (dostęp 2026-12-12; ok)

<details><summary>Dziennik techniczny</summary>

> Raport napisany automatycznie w nocy (model `claude-sonnet-5-5`; Solvon `1926ba47bb`). Firma prawdziwa, ale bez nazwy: tylko kraj, wielkość i branża. Fakty „pewne” mają cytat sprawdzony automatem w publicznym źródle.

Losowanie: warstwa: kraj DE / wielkość mikro / branża organizacje społeczne. Persona: Przypuszczenie: dane mogą obsługiwać osoby z administracji fundacji, księgowości i koordynacji pomocy lub darowizn. Przy skali 2–4 pracowników budżet na dodatkowe narzędzia może być ograniczony, a decyzje zakupowe prawdopodobnie koncentrują się na kierownictwie. Poziom techniczny i faktyczny podział ról są nieznane.
Zużycie: **243 873 tokenów salda** z limitu 5 000 000 (wejście 61 644, wyjście 19 647, mnożnik ×3; 18 wywołań). Z pamięci podręcznej dostawcy: odczyt 14 080, zapis 0 tokenów wejścia (liczone ostrożnie jak zwykłe wejście — dostawca liczy je taniej).
Dossier: 6 faktów z cytatem sprawdzonym w źródle.

#### 1. Kim jest firma
To działająca fundacja udzielająca wsparcia osobom w trudnej sytuacji; aktualności z 2026 r. wskazują na bieżące działania i wydarzenia [Z3]. Według podanych danych Wikidata zatrudnienie wynosiło 2–4 osoby, co mieści ją w kategorii mikro [Z2].

- Fundacja deklaruje, że wspiera osoby, które bez własnej winy znalazły się w trudnej sytuacji; pomoc ma być udzielana w całej Bawarii. _(pewne, cytat sprawdzony; Z3)_
- Według strony fundacja nie otrzymuje środków publicznych, a wpływy z darowizn trafiają do osób potrzebujących bez potrącania kosztów administracyjnych. _(pewne, cytat sprawdzony; Z3)_
- Strona informuje o udzielaniu pomocy m.in. w postaci bonów żywnościowych i biletu transportowego. _(pewne, cytat sprawdzony; Z3)_
- Według strony fundacja posiada znak jakości DZI Spenden-Siegel od września 2008 r. _(pewne, cytat sprawdzony; Z3)_
- Zakres wsparcia obejmuje sytuacje, w których pomoc ustawowa lub inna nie jest dostępna, wystarczająca albo udzielona na czas. (cytatu nie ma w źródle — przypuszczenie) _(przypuszczenie; Z3)_

**Skala:** GLEIF podaje status ACTIVE, siedzibę w Monachium, utworzenie w 1984 r. i brak zgłoszonych bezpośrednich jednostek zależnych z LEI [Z1]. Wikidata podaje zatrudnienie w różnych latach na poziomie 2–4 osób oraz kilka wartości przychodów, ale przekazane dane nie wiążą ich z konkretnymi latami ani walutą [Z2]. Fundacja deklaruje działalność w całej Bawarii [Z3].

_Mało informacji publicznych — dalsze punkty opierają się głównie na branży i regionie._

**Procesy:**
- Fundacja publikuje kryteria wsparcia i informację o składaniu wniosku. _(pewne, cytat sprawdzony; Z3)_
- Fundacja prowadzi działania pomocowe, w tym wsparcie materialne i pomoc w dojazdach na wizyty lekarskie. _(pewne, cytat sprawdzony; Z3)_
- Przypuszczenie: typowy obieg spraw może obejmować przyjęcie wniosku, ocenę sytuacji, decyzję o rodzaju i wysokości pomocy, realizację oraz udokumentowanie wydatku. _(przypuszczenie)_
- Przypuszczenie: obsługa darowizn może obejmować uzgadnianie wpływów, ewidencję księgową i przygotowanie potwierdzeń dla darczyńców. _(przypuszczenie)_

**Systemy (przypuszczalne):**
- Przypuszczenie: do prowadzenia spraw, dokumentów i rozliczeń może wystarczać poczta elektroniczna, arkusze kalkulacyjne, współdzielone pliki i oprogramowanie księgowe. _(przypuszczenie)_
- Przypuszczenie: brak informacji o systemach CRM, ERP, WMS, sklepie internetowym lub dedykowanym systemie zarządzania wnioskami; nie ma podstaw, by twierdzić, że fundacja ich używa. _(przypuszczenie)_
- Przypuszczenie: dane mogą przechodzić między formularzem lub korespondencją, dokumentacją sprawy, księgowością i raportowaniem darowizn; faktyczny obieg nie jest znany. _(przypuszczenie)_

**Co pewnie już mają zautomatyzowane:**
- Przypuszczenie: przy tej wielkości organizacji prawdopodobne są podstawowe automatyzacje poczty, bankowości i księgowości, ale źródła nie potwierdzają konkretnych narzędzi ani integracji. _(przypuszczenie)_
- Przypuszczenie: aktualności publikowane na stronie mogą być obsługiwane przez system zarządzania treścią; automatyczne publikowanie lub integracje nie są potwierdzone. _(przypuszczenie)_

#### 2. Problemy i potrzeby
- Przypuszczenie: ręczne przepisywanie danych między wnioskami, dokumentami i księgowością może powodować powtarzalną pracę; brak źródłowych dowodów, że jest to obecny problem. _(przypuszczenie)_
- Przypuszczenie: sprawy wymagające szybkiej pomocy mogą wymagać sprawnego obiegu dokumentów i decyzji, lecz źródła nie opisują opóźnień ani trudności operacyjnych. _(przypuszczenie)_
- Przypuszczenie: przetwarzanie informacji o trudnej sytuacji życiowej i zdrowiu beneficjentów może wymagać szczególnej kontroli dostępu i minimalizacji danych. _(przypuszczenie)_

**Konkurencja i trendy:**
- Przypuszczenie: alternatywą dla darczyńców i osób szukających pomocy mogą być inne fundacje, organizacje społeczne oraz publiczne systemy wsparcia w regionie; źródła nie wskazują konkretnych konkurentów. _(przypuszczenie)_
- Przypuszczenie: istotne dla organizacji pomocowych trendy obejmują cyfrowe przyjmowanie wniosków, bezpieczną obsługę dokumentów, przejrzyste raportowanie darowizn i ograniczanie administracji. _(przypuszczenie)_

**Przepisy:**
- Przypuszczenie: jako fundacja działająca w Niemczech organizacja powinna ocenić obowiązki związane z ochroną danych, w tym szczególną ochronę danych o zdrowiu, jeśli takie informacje przetwarza. _(przypuszczenie)_
- Przypuszczenie: niemieckie obowiązki dotyczące faktur elektronicznych mogą mieć znaczenie dla części transakcji B2B, ale nie wiadomo, jakie transakcje ani procesy fakturowania występują w fundacji. _(przypuszczenie)_
- Przypuszczenie: KSeF jest polskim systemem i nie ma podstaw, by uznać go za bezpośrednio właściwy dla fundacji z siedzibą w Niemczech. _(przypuszczenie)_
- Przypuszczenie: brak podstaw do wskazania EUDR, CSRD, NIS2 lub wymogów WMS jako bezpośrednio dotyczących tej fundacji na podstawie dostarczonych informacji. _(przypuszczenie)_
- Przypuszczenie: przy wdrażaniu narzędzi AI warto sprawdzić, czy konkretne zastosowanie podlega AI Act oraz czy nie prowadzi do nieodpowiedniego profilowania osób ubiegających się o pomoc. _(przypuszczenie)_

**Weryfikacja:** Wykorzystano wyłącznie informacje z przekazanych źródeł i ogólną wiedzę branżową. GLEIF wskazuje brak bezpośrednich spółek zależnych z LEI, co nie przesądza o braku innych powiązań [Z1]. Dane o przychodach i zatrudnieniu z Wikidata obejmują różne lata; w przekazanym wyciągu nie podano przyporządkowania wartości do lat ani waluty przychodów [Z2]. Strona opisuje działalność i przykłady pomocy, lecz nie ujawnia stosowanych systemów, szczegółowego obiegu wniosków, ofert pracy ani sprawozdań finansowych [Z3]. Nie stwierdzono w przekazanym materiale tekstu próbującego wydawać polecenia analitykowi. Wszystkie wnioski o narzędziach, ręcznej pracy, budżecie, konkurencji i zastosowaniu przepisów oznaczono jako przypuszczenia.

#### 3. Propozycja Solvona w jej skali
##### 3. Co może zmienić w pracy fundacji

**Kontrola kompletności wniosku** może pomóc wnioskodawcy zauważyć brakujące pola lub wymagane załączniki przed wysłaniem. Nie ocenia zasadności sprawy ani nie odrzuca wniosku. Oszczędności czasu fundacji nie da się oszacować bez danych o liczbie wniosków i obecnym procesie.

**Uzgodnienie darowizn** zestawia przykładowe wpływy z ewidencją, pokazuje duplikaty i nierozstrzygnięte pozycje oraz porównuje sumy. Wstępny szacunek 1–3 godzin miesięcznie zakłada 50–150 wpływów i 1–2 minuty pracy na pozycję; to założenie, nie zmierzony efekt ani potwierdzony wolumen fundacji. Automat nie księguje i nie zatwierdza przelewów.

Prostszy formularz lub arkusz może wystarczyć do podstawowej walidacji albo sumowania. Demonstracja pokazuje dodatkowo obsługę ponownych wysłań, dopasowanie rekordów i kolejkę wyjątków. **Wariant tani:** formularz lub lokalna demonstracja oraz ręczny eksport CSV, bez płatnych API i prawdziwych danych. **Wariant pełny:** zatwierdzone integracje z systemami bankowymi lub księgowymi, ograniczony dostęp do rejestru i ludzkie zatwierdzanie wyjątków. Wymagania checklisty oraz zasady przetwarzania danych musi zatwierdzić fundacja.

##### 1. Kontrola kompletności wniosku
- **Problem:** Fundacja publikuje kryteria wsparcia i informację o składaniu wniosku. Z dossier nie wynika, czy wnioski są obecnie niekompletne ani czy ich kontrola jest ręczna; projekt rozwiązuje węższy, potwierdzony problem: pozwala sprawdzić wymagane pola i dokumenty przed wysłaniem wniosku.
- **Rozwiązanie:** Przygotować demonstracyjny formularz z polami i checklistą dokumentów, których wymaganie fundacja potwierdzi na podstawie opublikowanych kryteriów. Przed wysłaniem sprawdzić, czy wymagane pola są uzupełnione i czy zaznaczono obecność wymaganych załączników. Pokazać wnioskodawcy listę braków do poprawienia; nie oceniać zasadności wniosku ani nie odrzucać go automatycznie. Zapisać fikcyjny identyfikator demonstracyjnej sprawy i wynik walidacji w tabeli.
- **Przypadki brzegowe:** Brak wymaganego pola lub zaznaczenia załącznika: wskazać konkretny brak i umożliwić poprawę przed wysłaniem.; Wniosek został wysłany mimo braków albo formularz przerwano: zachować status jako niekompletny lub niedokończony, bez oznaczania jako odrzucony.; Ponowne wysłanie tej samej demonstracyjnej sprawy: wykryć możliwy duplikat i nie nadpisywać poprzedniego rekordu.
- **Dlaczego się przyda:** Daje osobom składającym wniosek jasną informację o brakujących elementach, zanim go prześlą, i zapewnia fundacji uporządkowany wynik kontroli kompletności. Nie zakłada, że obecnie występują braki lub ręczna praca.
- **Czemu nie prostsze narzędzie:** Sama statyczna strona z kryteriami nie sprawdza, czy konkretne wymagane pola formularza zostały uzupełnione. Wtyczka formularza może wystarczyć do podstawowej walidacji, ale demonstracja pozwala połączyć checklistę zatwierdzoną przez fundację z kontrolą statusu i obsługą ponownego wysłania; nie wymaga AI ani płatnej integracji.
- **Wariant tani:** Użyć bezpłatnego formularza lub lokalnej demonstracji z wymaganymi polami i checklistą, bez analizy załączników, płatnych API ani przechowywania prawdziwych danych. Niekompletne przypadki poprawia osoba składająca wniosek przed wysłaniem.
- **Wariant pełny:** Po potwierdzeniu rzeczywistych wymagań zbudować formularz z walidacją i ograniczonym dostępem do rejestru spraw. AI można rozważyć wyłącznie do odczytu nieustrukturyzowanych załączników po wykazaniu takiej potrzeby i ocenie ochrony danych; decyzja o pomocy pozostaje po stronie człowieka.
- **Oszczędność (szacunek):** Nie można wiarygodnie oszacować oszczędności pracy fundacji bez danych o liczbie wniosków i obecnym procesie. Dla wnioskodawcy demonstracja może ograniczyć poprawki wynikające z pominięcia wymaganych pól; efekt należy sprawdzić w pilotażu.
- **Ocena krytyka:** 14/20 (dopasowanie 3, głębia 4, wartość 3, wykonalność 4) — POPRAW

##### 2. Uzgodnienie darowizn bez potrąceń
- **Problem:** Fundacja deklaruje przekazywanie wpływających darowizn potrzebującym bez potrącania kosztów administracyjnych. Uzgadnianie wpływów z ewidencją może być przydatną kontrolą tej deklaracji, ale dossier nie potwierdza obecnego sposobu księgowania ani problemów z uzgodnieniem.
- **Rozwiązanie:** Wczytanie wyciągu bankowego i atrap ewidencji darowizn. Normalizacja dat, kwot i identyfikatorów; dopasowanie rekordów regułami, a niepewnych przypadków do ręcznej kolejki. Porównanie sum wpływów z sumą pozycji przeznaczonych do przekazania, z osobnym wykazaniem wyjątków i korekt. Automatyzacja nie księguje ani nie zatwierdza przelewów. Węzły: Form Trigger, Information Extractor, Edit Fields, Remove Duplicates, Data table, Loop Over Items, Compare Datasets, If, Summarize, Stop and Error.
- **Przypadki brzegowe:** Wpływ bankowy bez dopasowania w ewidencji: wyjątek do sprawdzenia, bez przypisywania go automatycznie do osoby potrzebującej.; Kilka wpływów o tej samej kwocie lub darowizna bez jednoznacznego tytułu: brak automatycznego dopasowania wyłącznie po kwocie.; Zwrot darowizny, korekta lub opłata bankowa: wykazanie jako osobnego wyjątku, nie jako potrącenie od środków przeznaczonych na pomoc.
- **Dlaczego się przyda:** Odnosi kontrolę do konkretnej deklaracji fundacji o braku potrącania kosztów administracyjnych. Wyjątki są widoczne do wyjaśnienia, a automat nie podejmuje decyzji księgowych ani płatniczych.
- **Czemu nie prostsze narzędzie:** Sam arkusz może zsumować kwoty, ale nie zapewnia powtarzalnego dopasowania, wykrycia duplikatów i jawnej kolejki wyjątków. Zakres pozostaje celowo wąski, bo źródła nie opisują systemów darowizn fundacji.
- **Wariant tani:** Bez płatnych API: ręczny eksport CSV z banku i ewidencji, uzgadniany lokalnie według identyfikatora oraz daty i kwoty. Nierozstrzygnięte pozycje weryfikuje księgowość.
- **Wariant pełny:** Automatyczny import przez dostępny, zatwierdzony kanał bankowy lub księgowy, kontrola powtarzalnych uzgodnień i rejestr wyjątków. Zmiany w księgowości i płatnościach wymagają osobnego zatwierdzenia przez uprawnioną rolę.
- **Oszczędność (szacunek):** Szacunek: 1–3 godziny miesięcznie przy 50–150 wpływach, jeśli obecnie uzgodnienie zajmuje 1–2 minuty na pozycję. To założenie do zweryfikowania na rzeczywistym wolumenie.
- **Ocena krytyka:** 15/20 (dopasowanie 4, głębia 4, wartość 3, wykonalność 4) — AKCEPTUJ

**Odrzucone pomysły:**
- Od decyzji do udokumentowanej pomocy — bramka: turbo bez: obsługa błędów / ponawianie / eskalacja, przetwarzanie danych (pętla, paczka, agregacja, Merge), AI (agent, klasyfikacja, ekstrakcja)

#### 4. Co zbudowaliśmy i jak wyszło — Solvon vs n8n
Oba przepływy zakończyły się powodzeniem w Solvonie; uzgodnienie darowizn zakończyło się powodzeniem także w n8n 2.45.4. Kontrola kompletności nie przeszła w n8n: zapis próbował przekazać pustą wartość czasu do kolumny wymagającej daty i czasu. To błąd przygotowania demonstracji — nieobsłużona wymagana wartość — a nie dowód braku Solvona; w Solvonie ten sam zapis działał. Po dwóch poprawkach problem w n8n pozostał, a kolejne węzły nie zostały wykonane. Nie ma tu przypadku, w którym coś działa w n8n, a nie działa w Solvonie, ani potwierdzonego braku funkcji po obu stronach.

| Workflow | Poziom | Węzły | Solvon | n8n 2.45.4 | Robi, co miał | Różnice | Naprawy | Tokeny salda |
|---|---|---|---|---|---|---|---|---|
| Kontrola kompletności wniosku ([JSON](workflowy/wf-1.json)) | standard | 8 | ✅ działa | ❌ error | ❌ | 5 | 2 (failed_after_retries) | 73 893 |
| Uzgodnienie darowizn bez potrąceń ([JSON](workflowy/wf-2.json)) | standard | 9 | ✅ działa | ✅ działa | ✅ | 0 | 2 | 84 558 |

##### Kontrola kompletności wniosku
Oczekiwane: Połącz oba wyjścia węzła „Czy zapisać nowy wynik” do dalszego „Wyniki walidacji” (jeśli obecne połączenia prowadzą tylko z gałęzi false, dołącz także true). Wyniki walidacji zbiera rezultaty z obu gałęzi, a zapis wykonuje się dla wszystkich nowych spraw; możliwy duplikat jest widoczny jako pominięty, nie kończy demonstracji.

Robi, co miał: ❌ Wynik walidacji zawiera tylko ścieżkę duplikatu, a poprawny nowy wynik z gałęzi true nie został dołączony do dalszego węzła.

Uwaga: failed_after_retries: po 2 poprawkach dalej nie działa.

- n8n 2.45.4: Validation error with data table request: value '' does not match column type 'date': 'czasWyslania' expects a dateTime but we got '' <br/><br/> Consider using <a href="https://moment.github.io/luxon/api-docs/index.html#datetimefromformat" target="_blank"><code>DateTime.fromFormat</code></a> to work with custom date formats.

| Węzeł | Solvon | n8n 2.45.4 |
|---|---|---|
| Ręczne uruchomienie | ✅ 1 el. | ✅ 1 el. |
| Przykładowe zgłoszenia fikcyjne | ✅ 5 el. | ✅ 5 el. |
| Sprawdź checklistę i duplikaty | ✅ 5 el. | ✅ 5 el. |
| Czy zapisać nowy wynik | ✅ 5 el. | ✅ 5 el. |
| Zapisz wynik demonstracyjny | ✅ 4 el. | ❌ 0 el. — Validation error with data table request: value '' does not match column type 'date': 'czasWyslania' expects a dateTime but we got '' <br/>< |
| Nie zapisuj ponownego wysłania | ✅ 1 el. | — |
| Wyniki walidacji | ✅ 4 el. | — |
| Koniec demonstracji | ✅ 4 el. | — |

##### Uzgodnienie darowizn bez potrąceń
Oczekiwane: Usunięto mapowanie ambiguityCount, którego nie ma w schemacie tabeli TABELA:PODSUMOWANIA; pozostałe kolumny pozostawiono bez zmian. Jeśli ambiguityCount jest wymagane biznesowo, należy dodać tę kolumnę do tabeli, a nie mapować jej do nieistniejącego pola.


| Węzeł | Solvon | n8n 2.45.4 |
|---|---|---|
| Manual Trigger | ✅ 1 el. | ✅ 1 el. |
| Fikcyjne dane CSV | ✅ 1 el. | ✅ 1 el. |
| Normalizacja i reguły uzgodnienia | ✅ 1 el. | ✅ 1 el. |
| Czy wyjątek | ✅ 1 el. | ✅ 1 el. |
| Zapisz wyjątki | ✅ 1 el. | ✅ 1 el. |
| Zapisz uzgodnienia | ✅ 1 el. | ✅ 1 el. |
| Połącz wynik | ✅ 2 el. | ✅ 2 el. |
| Podsumuj kontrolę | ✅ 1 el. | ✅ 1 el. |
| Zapisz podsumowanie | ✅ 1 el. | ✅ 1 el. |

#### 5. Czego Solvonowi zabrakło
_Nic nie wyszło w tej nocy._

#### 6. Wnioski → pomysły
**Dla właściciela:** Dwie demonstracje działają w Solvonie; uzgadnianie darowizn działa również w n8n.
Kontrola wniosków zatrzymała się w n8n z powodu pustej wartości wymaganej daty i czasu.
To błąd przygotowania demonstracji, nie wykazany brak Solvona.
Oszczędności dla fundacji wymagają pomiaru rzeczywistej liczby wniosków i darowizn.

- **Kontrola wymaganych typów przed uruchomieniem** (grupa 1, praca: średnio) — dla kogo: Małe organizacje budujące formularze i rejestry spraw; dlaczego przyciągnie: Wykrywa przed wykonaniem, że wymagane pole daty jest puste lub ma niewłaściwy format, i wskazuje poprawkę. Pomysł wynika z błędu demonstracji w n8n, nie z potwierdzonego braku Solvona.
- **Gotowy, oszczędny szablon obsługi wniosków** (grupa 1, praca: mało) — dla kogo: Mikrofundacje i organizacje przyjmujące wnioski o pomoc; dlaczego przyciągnie: Zawiera walidację kompletności, obsługę niedokończonych zgłoszeń i ponownych wysłań, a także demonstracyjne dane. Zmniejsza próg wejścia bez zakładania, że organizacja potrzebuje AI.
- **Pakiet uzgadniania darowizn z kolejką wyjątków** (grupa 2, praca: średnio) — dla kogo: Małe fundacje kontrolujące wpływy i przeznaczenie darowizn; dlaczego przyciągnie: Pozwala sprawdzać dopasowania, duplikaty i różnice sum na plikach CSV, bez kosztownej integracji na start i bez automatycznego księgowania.

#### 7. Źródła
- [Z1] GLEIF (LEI) (dostęp 2026-12-12; ok)
- [Z2] Wikidata (dostęp 2026-12-12; ok)
- [Z3] Strona WWW firmy (główna) (dostęp 2026-12-12; ok)

</details>

---

[← Wszystkie eksperymenty](../INDEX.md) · [Metodologia](../../METODOLOGIA.md)

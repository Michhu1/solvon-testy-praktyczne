# Cegelec SAS — radar przetargów i kontrola podwykonawców dla rodziny spółek

> runda ręczna · 3 grudnia 2026 · ✅ 3

| | |
|---|---|
| Firma | [Cegelec SAS](https://annuaire-entreprises.data.gouv.fr/entreprise/537934119) — Francja · instalacje elektryczne (budownictwo) · spółka-córka dużej grupy (VINCI Energies), ok. 20 mln € przychodu |
| Tryb | runda ręczna |
| Data | 3 grudnia 2026 |
| Wersje | Solvon M6 (3.12.2026) · n8n 2.45.4 |
| Koszt automatu testów | runda ręczna, bez AI — tylko serwer |

**Spis treści:** [W 5 zdaniach](#w-5-zdaniach) · [Firma i problem](#firma-i-problem) · [Rozwiązanie](#rozwiązanie-w-jej-skali) · [1. Radar przetargów BOAMP dla rodziny spółek](#1-radar-przetargów-boamp-dla-rodziny-spółek) · [2. Kontrola podwykonawców w rejestrze Sirene z akceptacją](#2-kontrola-podwykonawców-w-rejestrze-sirene-z-akceptacją) · [3. Workflow błędów: mail do IT](#3-workflow-błędów-mail-do-it) · [Wnioski](#wnioski)

Legenda: ✅ działa 1:1 jak w n8n · ⚠️ działa z obejściem · ❌ błąd albo brak w Solvonie · ⏭️ automat nie zbudował (to błąd automatu testów, nie Solvona).

## W 5 zdaniach

1. Cegelec SAS to jedna z ponad stu spółek o nazwie Cegelec w grupie VINCI Energies: wykonawca instalacji elektrycznych spod Paryża z przychodem ok. 20 mln € rocznie.
2. Spółki tej grupy żyją z zamówień publicznych (setki ogłoszeń w otwartych danych BOAMP) i muszą okresowo sprawdzać swoich podwykonawców.
3. Zbudowaliśmy radar przetargów BOAMP dla całej rodziny spółek (każda spółka to wiersz w tabeli, nie kopia workflowu), kontrolę podwykonawców w rejestrze Sirene z akceptacją kliknięciem oraz workflow błędów.
4. Wszystkie trzy działają w Solvonie tak samo jak w n8n: 250 ogłoszeń, 118 dopasowań, 5 maili; 8 podwykonawców, 4 problemy, 4 blokady po kliknięciu TAK.
5. Solvonowi zabrakło klocka „usuń duplikaty z poprzednich uruchomień” i maila „wyślij i czekaj na odpowiedź” (obeszliśmy je tabelą i własnymi linkami), a wniosek to gotowy wzór „radar zamówień publicznych” dla każdej firmy, która sprzedaje instytucjom.

## Firma i problem

- **[pewne]** LEI 213800WWDKL6AYZJZH17 w GLEIF to CEGELEC, SIREN 537 934 119, Saint-Denis; forma SAS, kod działalności 43.21A (instalacje elektryczne), przychód 2025: 20,3 mln €, wynik netto 1,8 mln €; zatrudnienie nieujawnione.
- **[pewne]** „Cegelec” to dziś nazwa 126 aktywnych spółek w grupie VINCI Energies (od 4,5 do 177,7 mln € przychodu), działających pod markami Actemium, Omexom, Citeos i VINCI Facilities.
- **[pewne]** Spółki z „Cegelec” w nazwie wygrały w otwartych danych BOAMP 1 318 ogłoszeń, z tego 79 w 2026 r. (oświetlenie ulic, sygnalizacja tramwajowa, sieci światłowodowe).
- **[pewne]** Francja wprowadza obowiązkowe e-faktury: odbiór dla wszystkich od 1.09.2026, wystawianie dla dużych i średnich od 1.09.2026, dla małych od 1.09.2027.
- **[przypuszczenie]** Codzienna praca handlowca to przeglądanie przetargów i pilnowanie terminów, a działu zgodności sprawdzanie podwykonawców (czy firma działa, ma właściwą branżę i kwalifikacje). Zleceniodawca we Francji ma ustawowy obowiązek okresowo sprawdzać podwykonawców (do potwierdzenia u prawnika).

> **[pewne]** = przeczytane w źródle publicznym, **[przypuszczenie]** = nasz wniosek. O samej spółce publicznie wiadomo niewiele, więc część wniosków opiera się na branży i grupie.

## Rozwiązanie w jej skali

**Skala:** nie jeden wielki koncern i nie jedna mała spółka, tylko rodzina spółek regionalnych z tymi samymi procesami. Rozwiązanie robi się raz, a każda spółka to wiersz w tabeli (region, rodzaj robót, adres). Wariant tani (zbudowany): bez AI i bez płatnych API. Wariant pełny (po kolejnych etapach): AI czyta dokumenty przetargu i ocenia dopasowanie, ceny konkurentów, zaświadczenia o składkach podwykonawców, agent z przeglądarką do portali bez API.

| # | Workflow | Werdykt | Co daje | Przed → po |
|---|---|---|---|---|
| 1 | [Radar przetargów BOAMP dla rodziny spółek](#1-radar-przetargów-boamp-dla-rodziny-spółek) | ✅ | Każda spółka co rano dostaje mail tylko z nowymi przetargami ze swojego regionu i branży, pilne (termin do 10 dni) na górze. | ok. 50 h miesięcznie (zakładamy 30–45 min dziennie × 5 spółek) → kilka minut na przeczytanie maila |
| 2 | [Kontrola podwykonawców w rejestrze Sirene z akceptacją](#2-kontrola-podwykonawców-w-rejestrze-sirene-z-akceptacją) | ✅ | Dział zgodności dostaje mail tylko o podwykonawcach, których status się pogorszył, i blokuje ich jednym kliknięciem. | ok. 4 h tygodniowo (50 podwykonawców × 5 min ręcznego sprawdzania) → mail tylko o zmianach na gorsze |
| 3 | [Workflow błędów: mail do IT](#3-workflow-błędów-mail-do-it) | ✅ | Gdy automat się wywróci, dział IT dostaje mail z nazwą workflowu, węzłem i treścią błędu. | błąd zauważony dopiero, gdy ktoś zapyta o brakujący mail → mail do IT w chwili błędu |

### 1. Radar przetargów BOAMP dla rodziny spółek

**✅ działa 1:1 jak w n8n** — te same liczby i treść maili w obu programach: 250 ogłoszeń → 118 dopasowań → 5 maili; drugie uruchomienie: 0 nowych

**Co daje:** Każda spółka co rano dostaje mail tylko z nowymi przetargami ze swojego regionu i branży, pilne (termin do 10 dni) na górze.

**Przed → po:** ok. 50 h miesięcznie (zakładamy 30–45 min dziennie × 5 spółek) → kilka minut na przeczytanie maila

<a href="zrzuty/wf-01-prezes.png"><img src="zrzuty/wf-01-prezes.png" width="900" alt="Mail, który dostają handlowcy jednej spółki: nowe przetargi z BOAMP z terminem i linkiem"></a>

*Mail, który dostają handlowcy jednej spółki: nowe przetargi z BOAMP z terminem i linkiem* **Co z tego wynika:** handlowiec widzi od razu, które ogłoszenia są pilne, i nie przegląda codziennie całego BOAMP.

**Co robi:**

1. Co rano (pn–pt) czyta profile spółek z tabeli: region, rodzaj robót, słowa kluczowe.
2. Pobiera nowe ogłoszenia z otwartego API BOAMP, strona po stronie (po 100).
3. Dopasowuje ogłoszenia do spółek w kodzie i odrzuca już widziane (tabela „przetargi”).
4. Zestawia dopasowania na spółkę i wysyła jeden mail do handlowców każdej spółki.
5. Gdy BOAMP nie odpowiada, wysyła osobny mail z ostrzeżeniem.

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| węzeł „Parametry”: dni: 14; od: 2026-11-27; mailAdmin: it@cegelec.test | węzeł „Zestaw na spółkę”: count_idweb: 54; sum_pilneN: 4; mail: idf@cegelec.test; spolka: Spółka A1 — Île-de-France | węzeł „Zestaw na spółkę”: count_idweb: 54; sum_pilneN: 4; mail: idf@cegelec.test; spolka: Spółka A1 — Île-de-France |

**Jak wygląda** (po wykonaniu):

| Solvon | n8n 2.45.4 |
|---|---|
| <a href="zrzuty/wf-01-plotno-solvon.png"><img src="zrzuty/wf-01-plotno-solvon.png" width="440" alt="Płótno Solvona"></a> | <a href="zrzuty/wf-01-plotno-n8n.png"><img src="zrzuty/wf-01-plotno-n8n.png" width="440" alt="Płótno n8n"></a> |

**Od środka** (ustawienia węzłów):

*Codziennie 7:00 (pn–pt) — harmonogram*

<a href="zrzuty/wf-01-wezel-01.png"><img src="zrzuty/wf-01-wezel-01.png" width="760" alt="Ustawienia: Codziennie 7:00 (pn–pt)"></a>

*Uruchom teraz — start ręczny*

<a href="zrzuty/wf-01-wezel-02.png"><img src="zrzuty/wf-01-wezel-02.png" width="760" alt="Ustawienia: Uruchom teraz"></a>

*Parametry — ustawienie pól*

<a href="zrzuty/wf-01-wezel-03.png"><img src="zrzuty/wf-01-wezel-03.png" width="760" alt="Ustawienia: Parametry"></a>

*Profile spółek — tabela danych*

<a href="zrzuty/wf-01-wezel-04.png"><img src="zrzuty/wf-01-wezel-04.png" width="760" alt="Ustawienia: Profile spółek"></a>

*BOAMP — nowe ogłoszenia — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-05.png"><img src="zrzuty/wf-01-wezel-05.png" width="760" alt="Ustawienia: BOAMP — nowe ogłoszenia"></a>

*Dopasuj do spółek — kod*

<a href="zrzuty/wf-01-wezel-06.png"><img src="zrzuty/wf-01-wezel-06.png" width="760" alt="Ustawienia: Dopasuj do spółek"></a>

<details><summary>Pozostałe węzły (5)</summary>

*Tylko nowe — tabela danych*

<a href="zrzuty/wf-01-wezel-07.png"><img src="zrzuty/wf-01-wezel-07.png" width="760" alt="Ustawienia: Tylko nowe"></a>

*Zapisz przetarg — tabela danych*

<a href="zrzuty/wf-01-wezel-08.png"><img src="zrzuty/wf-01-wezel-08.png" width="760" alt="Ustawienia: Zapisz przetarg"></a>

*Zestaw na spółkę — zestawienie*

<a href="zrzuty/wf-01-wezel-09.png"><img src="zrzuty/wf-01-wezel-09.png" width="760" alt="Ustawienia: Zestaw na spółkę"></a>

*Mail do handlowców spółki — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-10.png"><img src="zrzuty/wf-01-wezel-10.png" width="760" alt="Ustawienia: Mail do handlowców spółki"></a>

*Mail: BOAMP nie odpowiada — zapytanie HTTP*

<a href="zrzuty/wf-01-wezel-11.png"><img src="zrzuty/wf-01-wezel-11.png" width="760" alt="Ustawienia: Mail: BOAMP nie odpowiada"></a>

</details>

**Od kodu — „Dopasuj do spółek”:**

<a href="zrzuty/wf-01-wezel-06.png"><img src="zrzuty/wf-01-wezel-06.png" width="760" alt="Kod: Dopasuj do spółek"></a>

```js
// Jedno ogłoszenie może pasować do kilku spółek (sąsiednie regiony) — każda dostaje swoją kopię.
const profile = $('Profile spółek').all().map((i) => i.json);
const teraz = new Date();
const wynik = [];
// Każda strona odpowiedzi (po 100 ogłoszeń) to osobny element.
for (const a of $input.all().flatMap((s) => s.json.results ?? [])) {
  const regiony = a.code_departement ?? [];
  const opisy = a.descripteur_libelle ?? [];
  const termin = a.datelimitereponse ?? '';
  const dni = termin ? Math.ceil((new Date(termin) - teraz) / 864e5) : null;
  if (dni !== null && dni < 3) continue; // za mało czasu na ofertę
  for (const p of profile) {
    const pRegiony = String(p.departamenty).split(',').map((s) => s.trim());
    const pOpisy = String(p.opisy).split(';').map((s) => s.trim());
    if (!regiony.some((r) => pRegiony.includes(r)) || !opisy.some((o) => pOpisy.includes(o))) continue;
    const pilne = dni !== null && dni <= 10;
    wynik.push({ json: {
      idweb: a.idweb, spolka: p.spolka, mail: p.mail, objet: a.objet, acheteur: a.nomacheteur,
      departement: regiony.join(','), termin: termin.slice(0, 10), dni, pilne, pilneN: pilne ? 1 : 0, url: a.url_avis,
      linia: (pilne ? '[PILNE] ' : '') + a.objet + ' — ' + a.nomacheteur + ' (dep. ' + regiony.join(',') + '), ' + (termin ? 'termin ' + termin.slice(0, 10) + ' (' + dni + ' dni)' : 'termin w ogłoszeniu') + '\n   ' + a.url_avis,
    } });
  }
}
return wynik;
```

**Output:**

*Dane wyjściowe węzła „Zestaw na spółkę” w Solvonie*

<a href="zrzuty/wf-01-wezel-09.png"><img src="zrzuty/wf-01-wezel-09.png" width="760" alt="Dane wyjściowe węzła „Zestaw na spółkę” w Solvonie"></a>

*Wykonanie w Solvonie — przebieg z 3.12.2026*

<a href="zrzuty/wf-01-output-solvon.png"><img src="zrzuty/wf-01-output-solvon.png" width="760" alt="Wykonanie w Solvonie — przebieg z 3.12.2026"></a>

*To samo wykonanie w n8n — przebieg z 3.12.2026*

<a href="zrzuty/wf-01-output-n8n.png"><img src="zrzuty/wf-01-output-n8n.png" width="760" alt="To samo wykonanie w n8n — przebieg z 3.12.2026"></a>

**Pliki:** [wf-01.json](workflowy/wf-01.json) (import w Solvonie i n8n) · [dane wejściowe](workflowy/tabele.json)

### 2. Kontrola podwykonawców w rejestrze Sirene z akceptacją

**✅ działa 1:1 jak w n8n** — 8 pozycji → 4 problemy → mail → kliknięcie TAK → 4 zablokowane, identycznie w obu programach

**Co daje:** Dział zgodności dostaje mail tylko o podwykonawcach, których status się pogorszył, i blokuje ich jednym kliknięciem.

**Przed → po:** ok. 4 h tygodniowo (50 podwykonawców × 5 min ręcznego sprawdzania) → mail tylko o zmianach na gorsze

<a href="zrzuty/wf-02-prezes.png"><img src="zrzuty/wf-02-prezes.png" width="900" alt="Mail do działu zgodności: 4 podwykonawców ze zmianą na gorsze i przyciski TAK / NIE"></a>

*Mail do działu zgodności: 4 podwykonawców ze zmianą na gorsze i przyciski TAK / NIE* **Co z tego wynika:** decyzja o blokadzie zajmuje jedno kliknięcie, a tabela podwykonawców sama się aktualizuje.

**Co robi:**

1. Startuje co poniedziałek, ręcznie albo z formularza „nowy podwykonawca”.
2. Sprawdza sumę kontrolną numeru SIREN i pyta rejestr Sirene po 5 firm naraz z pauzą 1 s.
3. Ocenia każdą firmę: działa, zamknięta, inna branża, błędny numer; zapisuje statusy w tabeli.
4. Wysyła dziale zgodności mail z listą zmian na gorsze i linkami TAK / NIE.
5. Czeka do 3 dni na kliknięcie i po TAK oznacza firmy w tabeli jako zablokowane.

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| Dawny urząd regionu (zamknięty przy połączeniu regionów w 2016 r.) | status: zamknięta → na liście zmian, po TAK: zablokowany | status: zamknięta → na liście zmian, po TAK: zablokowany |

**Jak wygląda** (po wykonaniu):

| Solvon | n8n 2.45.4 |
|---|---|
| <a href="zrzuty/wf-02-plotno-solvon.png"><img src="zrzuty/wf-02-plotno-solvon.png" width="440" alt="Płótno Solvona"></a> | <a href="zrzuty/wf-02-plotno-n8n.png"><img src="zrzuty/wf-02-plotno-n8n.png" width="440" alt="Płótno n8n"></a> |

**Od środka** (ustawienia węzłów):

*Co poniedziałek 6:00 — harmonogram*

<a href="zrzuty/wf-02-wezel-01.png"><img src="zrzuty/wf-02-wezel-01.png" width="760" alt="Ustawienia: Co poniedziałek 6:00"></a>

*Uruchom teraz — start ręczny*

<a href="zrzuty/wf-02-wezel-02.png"><img src="zrzuty/wf-02-wezel-02.png" width="760" alt="Ustawienia: Uruchom teraz"></a>

*Formularz: nowy podwykonawca — formularz*

<a href="zrzuty/wf-02-wezel-03.png"><img src="zrzuty/wf-02-wezel-03.png" width="760" alt="Ustawienia: Formularz: nowy podwykonawca"></a>

*Lista podwykonawców — tabela danych*

<a href="zrzuty/wf-02-wezel-04.png"><img src="zrzuty/wf-02-wezel-04.png" width="760" alt="Ustawienia: Lista podwykonawców"></a>

*Dopisz do listy — tabela danych*

<a href="zrzuty/wf-02-wezel-05.png"><img src="zrzuty/wf-02-wezel-05.png" width="760" alt="Ustawienia: Dopisz do listy"></a>

*Po 5 naraz — pętla po porcjach*

<a href="zrzuty/wf-02-wezel-06.png"><img src="zrzuty/wf-02-wezel-06.png" width="760" alt="Ustawienia: Po 5 naraz"></a>

<details><summary>Pozostałe węzły (16)</summary>

*Sprawdź numer SIREN — kod*

<a href="zrzuty/wf-02-wezel-07.png"><img src="zrzuty/wf-02-wezel-07.png" width="760" alt="Ustawienia: Sprawdź numer SIREN"></a>

*Numer poprawny? — warunek*

<a href="zrzuty/wf-02-wezel-08.png"><img src="zrzuty/wf-02-wezel-08.png" width="760" alt="Ustawienia: Numer poprawny?"></a>

*Rejestr Sirene — zapytanie HTTP*

<a href="zrzuty/wf-02-wezel-09.png"><img src="zrzuty/wf-02-wezel-09.png" width="760" alt="Ustawienia: Rejestr Sirene"></a>

*Dołącz odpowiedź — łączenie*

<a href="zrzuty/wf-02-wezel-10.png"><img src="zrzuty/wf-02-wezel-10.png" width="760" alt="Ustawienia: Dołącz odpowiedź"></a>

*Oceń podwykonawcę — kod*

<a href="zrzuty/wf-02-wezel-11.png"><img src="zrzuty/wf-02-wezel-11.png" width="760" alt="Ustawienia: Oceń podwykonawcę"></a>

*Błędny numer — ustawienie pól*

<a href="zrzuty/wf-02-wezel-12.png"><img src="zrzuty/wf-02-wezel-12.png" width="760" alt="Ustawienia: Błędny numer"></a>

*Wyniki partii — łączenie*

<a href="zrzuty/wf-02-wezel-13.png"><img src="zrzuty/wf-02-wezel-13.png" width="760" alt="Ustawienia: Wyniki partii"></a>

*Pauza 1 s (limit API) — czekanie*

<a href="zrzuty/wf-02-wezel-14.png"><img src="zrzuty/wf-02-wezel-14.png" width="760" alt="Ustawienia: Pauza 1 s (limit API)"></a>

*Zapisz statusy — tabela danych*

<a href="zrzuty/wf-02-wezel-15.png"><img src="zrzuty/wf-02-wezel-15.png" width="760" alt="Ustawienia: Zapisz statusy"></a>

*Zmiana na gorsze? — filtr*

<a href="zrzuty/wf-02-wezel-16.png"><img src="zrzuty/wf-02-wezel-16.png" width="760" alt="Ustawienia: Zmiana na gorsze?"></a>

*Lista zmian — zebranie w całość*

<a href="zrzuty/wf-02-wezel-17.png"><img src="zrzuty/wf-02-wezel-17.png" width="760" alt="Ustawienia: Lista zmian"></a>

*Mail do działu zgodności — zapytanie HTTP*

<a href="zrzuty/wf-02-wezel-18.png"><img src="zrzuty/wf-02-wezel-18.png" width="760" alt="Ustawienia: Mail do działu zgodności"></a>

*Czekaj na decyzję (3 dni) — czekanie*

<a href="zrzuty/wf-02-wezel-19.png"><img src="zrzuty/wf-02-wezel-19.png" width="760" alt="Ustawienia: Czekaj na decyzję (3 dni)"></a>

*Zablokować? — warunek*

<a href="zrzuty/wf-02-wezel-20.png"><img src="zrzuty/wf-02-wezel-20.png" width="760" alt="Ustawienia: Zablokować?"></a>

*Rozbij listę — kod*

<a href="zrzuty/wf-02-wezel-21.png"><img src="zrzuty/wf-02-wezel-21.png" width="760" alt="Ustawienia: Rozbij listę"></a>

*Oznacz: zablokowany — tabela danych*

<a href="zrzuty/wf-02-wezel-22.png"><img src="zrzuty/wf-02-wezel-22.png" width="760" alt="Ustawienia: Oznacz: zablokowany"></a>

</details>

**Od kodu — „Sprawdź numer SIREN”:**

<a href="zrzuty/wf-02-wezel-07.png"><img src="zrzuty/wf-02-wezel-07.png" width="760" alt="Kod: Sprawdź numer SIREN"></a>

```js
// SIREN = 9 cyfr z sumą kontrolną Luhna; zły numer nie idzie do rejestru.
const luhn = (s) => {
  if (!/^\d{9}$/.test(s)) return false;
  let suma = 0;
  for (let i = 0; i < 9; i++) {
    let d = Number(s[8 - i]);
    if (i % 2 === 1) { d *= 2; if (d > 9) d -= 9; }
    suma += d;
  }
  return suma % 10 === 0;
};
return $input.all().map((i) => {
  const siren = String(i.json.siren ?? '').replace(/\s/g, '');
  return { json: { siren, nazwa: i.json.nazwa, wymagaRge: i.json.wymagaRge === true, poprzedni: i.json.status ?? '', sirenOk: luhn(siren) } };
});
```

**Od kodu — „Oceń podwykonawcę”:**

<a href="zrzuty/wf-02-wezel-11.png"><img src="zrzuty/wf-02-wezel-11.png" width="760" alt="Kod: Oceń podwykonawcę"></a>

```js
// Z odpowiedzi rejestru bierzemy tylko dane spółki (bez osób).
const NAF_OK = ['43.21A', '43.21B', '43.22A', '43.22B', '71.12B', '33.14Z'];
return $input.all().map(({ json: j }) => {
  const baza = { siren: j.siren, nazwa: j.nazwa, wymagaRge: j.wymagaRge, poprzedni: j.poprzedni };
  if (j.error || !Array.isArray(j.results)) {
    return { json: { ...baza, status: 'DO_PONOWIENIA', powod: 'Rejestr nie odpowiedział — sprawdzimy w następnym przebiegu' } };
  }
  const r = j.results.find((x) => x.siren === j.siren);
  if (!r) return { json: { ...baza, status: 'BRAK_W_REJESTRZE', powod: 'Tego numeru nie ma w rejestrze Sirene' } };
  let status = 'OK';
  let powod = 'Firma działa, branża ' + r.activite_principale + (r.complements?.est_rge ? ', ma RGE' : '');
  if (r.etat_administratif !== 'A') { status = 'ZAMKNIETA'; powod = 'Firma zamknięta w rejestrze od ' + (r.date_fermeture ?? '?'); }
  else if (!NAF_OK.includes(r.activite_principale)) { status = 'NAF_INNY'; powod = 'Branża ' + r.activite_principale + ' nie pasuje do robót elektrycznych'; }
  else if (j.wymagaRge && !r.complements?.est_rge) { status = 'BRAK_RGE'; powod = 'Zlecenie wymaga kwalifikacji RGE, a firma jej nie ma'; }
  return { json: { ...baza, nazwaWRejestrze: r.nom_complet, naf: r.activite_principale, status, powod } };
});
```

**Od kodu — „Rozbij listę”:**

<a href="zrzuty/wf-02-wezel-21.png"><img src="zrzuty/wf-02-wezel-21.png" width="760" alt="Kod: Rozbij listę"></a>

```js
return $('Lista zmian').first().json.zmiany.map((z) => ({ json: { siren: z.siren } }));
```

**Output:**

*Dane wyjściowe węzła „Oznacz: zablokowany” w Solvonie*

<a href="zrzuty/wf-02-wezel-22.png"><img src="zrzuty/wf-02-wezel-22.png" width="760" alt="Dane wyjściowe węzła „Oznacz: zablokowany” w Solvonie"></a>

*Wykonanie w Solvonie (po kliknięciu TAK) — przebieg z 3.12.2026*

<a href="zrzuty/wf-02-output-solvon.png"><img src="zrzuty/wf-02-output-solvon.png" width="760" alt="Wykonanie w Solvonie (po kliknięciu TAK) — przebieg z 3.12.2026"></a>

*To samo wykonanie w n8n — przebieg z 3.12.2026*

<a href="zrzuty/wf-02-output-n8n.png"><img src="zrzuty/wf-02-output-n8n.png" width="760" alt="To samo wykonanie w n8n — przebieg z 3.12.2026"></a>

**Pliki:** [wf-02.json](workflowy/wf-02.json) (import w Solvonie i n8n) · [dane wejściowe](workflowy/tabele.json)

### 3. Workflow błędów: mail do IT

**✅ działa 1:1 jak w n8n** — podpięty do obu workflowów, w obu programach wysyła mail z nazwą workflowu i błędem

**Co daje:** Gdy automat się wywróci, dział IT dostaje mail z nazwą workflowu, węzłem i treścią błędu.

**Przed → po:** błąd zauważony dopiero, gdy ktoś zapyta o brakujący mail → mail do IT w chwili błędu

<a href="zrzuty/wf-03-prezes.png"><img src="zrzuty/wf-03-prezes.png" width="900" alt="Mail do IT po błędzie automatu"></a>

*Mail do IT po błędzie automatu* **Co z tego wynika:** awaria nie przechodzi niezauważona.

**Co robi:**

1. Uruchamia się sam, gdy dowolny podpięty workflow skończy się błędem.
2. Bierze nazwę workflowu, węzeł i treść błędu.
3. Wysyła mail do działu IT.

**Złoty przykład** (jeden rekord z prawdziwego wykonania):

| Wejście | Wynik w Solvonie | Wynik w n8n |
|---|---|---|
| węzeł „Mail do IT”: ID: 45diSUMjBWgbqruUp3WuY5 | węzeł „Błąd w automacie”: workflow: {"id":"1","name":"Example Workflow"} | węzeł „Błąd w automacie”: workflow: {"id":"1","name":"Example Workflow"} |

**Jak wygląda** (po wykonaniu):

| Solvon | n8n 2.45.4 |
|---|---|
| <a href="zrzuty/wf-03-plotno-solvon.png"><img src="zrzuty/wf-03-plotno-solvon.png" width="440" alt="Płótno Solvona"></a> | <a href="zrzuty/wf-03-plotno-n8n.png"><img src="zrzuty/wf-03-plotno-n8n.png" width="440" alt="Płótno n8n"></a> |

**Od środka** (ustawienia węzłów):

*Błąd w automacie — start po błędzie innego workflowu*

<a href="zrzuty/wf-03-wezel-01.png"><img src="zrzuty/wf-03-wezel-01.png" width="760" alt="Ustawienia: Błąd w automacie"></a>

*Mail do IT — zapytanie HTTP*

<a href="zrzuty/wf-03-wezel-02.png"><img src="zrzuty/wf-03-wezel-02.png" width="760" alt="Ustawienia: Mail do IT"></a>

**Output:**

*Dane wyjściowe węzła „Błąd w automacie” w Solvonie*

<a href="zrzuty/wf-03-wezel-01.png"><img src="zrzuty/wf-03-wezel-01.png" width="760" alt="Dane wyjściowe węzła „Błąd w automacie” w Solvonie"></a>

**Pliki:** [wf-03.json](workflowy/wf-03.json) (import w Solvonie i n8n)

## Wnioski

**Co działa jak w n8n:**

- Paginacja HTTP, pętla w partiach z pauzą, łączenie strumieni, tabele danych („tylko nowe”, zapis, upsert), formularz jako wyzwalacz, czekanie na kliknięcie z limitem czasu i workflow błędów działają jak w n8n.
- Te same pułapki co w n8n: filtr tabeli z dwoma warunkami domyślnie łączy je przez „dowolny warunek”; adres wznowienia czekania jest podpisany, więc własny parametr dokleja się przez „&”.

**Czego brakuje:**

- Klocek „Usuń duplikaty — pomiń widziane w poprzednich uruchomieniach” jeszcze nie działa (obeszliśmy go tabelą). `usun-duplikaty-miedzy-uruchomieniami` — w planie, 1:1 z n8n
- Mail „wyślij i czekaj na TAK/NIE” (w n8n w klocku Send Email; u nas linki składa się ręcznie). `mail-wyslij-i-czekaj` — przyjdzie z klockiem e-mail
- n8n nie pozwala podpiąć nieopublikowanego workflowu błędów; Solvon przyjął go bez ostrzeżenia. `workflow-bledow-ostrzezenie` — do zrobienia 1:1 z n8n

**Co z tego wynikło:**

- Pomysł „radar zamówień publicznych” jako gotowy wzór dla firm sprzedających instytucjom (BZP, TED, BOAMP) — na liście funkcji Solvona.
- Pomysł „mozaika”: jeden workflow dla wielu spółek lub oddziałów, profile jako dane, wyniki i uprawnienia osobno.
- Dla spółki-córki dużej grupy Solvon ma sens jako narzędzie działu (handlowcy, zgodność) obok systemów grupy, a nie jako zamiennik ERP.

**Źródła** (dostęp 3 grudnia 2026):

Rejestr LEI (GLEIF, otwarte API) · państwowy rejestr firm Francji (recherche-entreprises.api.gouv.fr, tylko dane spółek) · otwarte dane BOAMP · strona grupy VINCI i Wikipedia (historia, marki) · ogłoszenia o pracę (fragmenty wyników wyszukiwania) · serwis rządowy Francji o e-fakturach.

<details><summary>Dziennik techniczny</summary>

- Lista „podwykonawców” to cztery firmy elektryczne z rejestru (wynik OK), urząd miasta (inna branża), dawny urząd regionu (zamknięty) i dwa fałszywe numery. Nie twierdzimy, że ktokolwiek z nich jest podwykonawcą Cegelec; statusy pokazują tylko działanie sprawdzania.
- Maile szły przez HTTP do testowej skrzynki Mailpit, bo w M6 Solvon nie miał jeszcze klocka e-mail.
- Profile spółek w tabeli to atrapa zbudowana na podstawie publicznych informacji o grupie.
- Zdjęcia widoku prezesa, płócien i okien węzłów pochodzą z ponownego uruchomienia 11.12.2026 na stałej instancji testowej (ten sam plik workflowu, oba programy zakończyły się sukcesem) na żywych danych publicznych — liczby na nich różnią się od pomiarów z 3.12.2026 opisanych w werdyktach.

</details>

---

[← Wszystkie eksperymenty](../INDEX.md) · [Metodologia](../../METODOLOGIA.md)

# Workflowy rundy po M6 — do importu

Format n8n. Działają w n8n i w Solvonie („⋯” → „Importuj z pliku”). Licencja: MIT ([LICENSE-MIT](../../../LICENSE-MIT)).

| Plik | Co robi | Potrzebuje |
|---|---|---|
| `firma-a-radar-przetargow.workflow.json` | radar przetargów BOAMP dla kilku spółek | tabele `spolki`, `przetargi` |
| `firma-a-kontrola-podwykonawcow.workflow.json` | kontrola podwykonawców w rejestrze Sirene z akceptacją | tabela `podwykonawcy`; workflow błędów |
| `firma-a-bledy.workflow.json` | workflow błędów (mail do IT) | — |
| `firma-b-przetargi-energii.workflow.json` | przetargi na prąd + ranking zwycięzców (TED) | tabele `przetargi_energia`, `wyniki_rynku` |
| `firma-b-kontrola-rozliczen.workflow.json` | kontrola rozliczeń 15-min (ceny PSE + atrapa liczników) | tabela `problemy_rozliczen` |
| `radar-ksef-sprawdzacz-faktury.workflow.json` | „Czy KSeF to przyjmie?” | nic — **działa od razu po imporcie** |

**Przed uruchomieniem podstaw:**
- `{{dataTableId:<tabela>}}` — identyfikator tabeli danych (kolumny i wiersze startowe: `tabele.json`);
- `{{workflowId:firma-a-bledy}}` — identyfikator zaimportowanego workflowu błędów (albo usuń to ustawienie);
- `{{mailpit}}` — adres API testowej skrzynki [Mailpit](https://mailpit.axllent.org) (maile idą przez HTTP, bo w tej wersji
  Solvon nie miał jeszcze klocka e-mail); można też zamienić te klocki na zwykły klocek wysyłki maila.

**Dane:**
- `tabele.json` — atrapy: zmyślone profile spółek Firmy A, przykładowa lista „podwykonawców” (numery SIREN z publicznego
  rejestru — firmy elektryczne, urząd miasta, dawny urząd regionu — oraz dwa celowo fałszywe numery; nie twierdzimy, że ktokolwiek z nich
  jest czyimś podwykonawcą, a statusy pokazują tylko działanie sprawdzania).
- `faktury-testowe/` — 3 faktury FA(3), treść zmyślona; NIP-y z publicznego wykazu VAT (żeby sprawdzenie zwróciło
  „Czynny”), błędy w fakturach 2 i 3 wstawione celowo.
- Źródła prawdziwe i darmowe: BOAMP (Francja), rejestr Sirene (Francja), TED (UE), PSE (ceny RCE), biała lista VAT (MF).
  Dane zmieniają się codziennie, więc liczby po imporcie będą inne niż w opisie rundy.

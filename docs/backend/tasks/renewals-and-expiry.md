---
sidebar_position: 5
title: Wznowienia i wygasanie
---

# Wznowienia, wygasanie i alerty

Trzy zadania systemowe działają co godzinę, każde z blokadą, więc na kilku instancjach nie wykonają się podwójnie. W Czynnościach ich wpisy mają `source: "System"`.

## Automatyczne wznowienia

System tworzy zadanie `Renewal` dla polisy zawartej, której koniec ochrony wypada w okresie wyprzedzenia ustawionym dla jej kategorii.

| Reguła | Działanie |
|---|---|
| Wyprzedzenie | Z ustawień: kategoria + leasing (np. komunikacja 30 dni, komunikacja w leasingu 45, transport 60). Polisa leasingowa bez osobnego wpisu korzysta z wpisu zwykłego. Wyłączony wpis = brak wznowień tej kategorii. |
| Pomijane | Doubezpieczenia, polisy ze sprzedanym pojazdem, polisy już podpięte pod zadanie. Krótkoterminowe tylko, gdy wpis na to pozwala (`includeShortTerm`). |
| Łączenie | Polisy tego samego ubezpieczającego i tego samego pojazdu (bez pojazdu: tej samej kategorii), z końcem ochrony w odstępie max. 1 dnia, trafiają do jednego zadania. Nowa pasująca polisa dołącza do otwartego zadania wznowieniowego. |
| Właściciel | Opiekun klienta, jeśli jest aktywny. W przeciwnym razie jego menedżer albo menedżer klienta, a zadanie ma `hasNoCaretaker = true`. Gdy opiekun ma aktywne zastępstwo, zadanie od razu trafia do zastępcy. Bez nikogo do przypisania: próba przy następnym uruchomieniu. |
| Termin | 7 dni przed końcem ochrony, nie wcześniej niż dziś. Priorytet z ustawień. |
| Podpowiedź zakresów | Komunikacja z OC bez AC: `suggestedCoverages` podpowiada AC, Assistance i Szyby. |

Uruchomienie jest idempotentne: ta sama polisa nigdy nie dostanie dwóch zadań wznowieniowych.

## Wygasanie

Zadanie z końcem ochrony (`insuranceEndDate`) ma dzień wygaśnięcia `expiresOn` = koniec ochrony + liczba dni z ustawień. Otwarte zadanie, którego `expiresOn` minął, dostaje status `Expired`, a właściciel i menedżer powiadomienie `TaskExpired`.

Liczbę dni wybiera najbardziej szczegółowy aktywny wpis: kategoria + segment klienta, potem sama kategoria, potem sam segment. Bez wpisu: **7 dni**. Domyślne wpisy dają 45 dni klientom firmowym oraz kategoriom grupowe zamknięte i transport.

**Przedłużenie** (`canExtendExpiry`, `Tasks.ExtendExpiry`): `POST /api/app/tasks/{id}/extend-expiry` z `expiryDays` (1–365 dni po końcu ochrony; wynikowy dzień nie może być w przeszłości). Działa na otwartym zadaniu i wznawia zadanie `Expired` do statusu sprzed wygaśnięcia. Zadanie bez końca ochrony zwraca 409 `Tasks.ExpiryNotApplicable`.

## Alerty

Każdy alert przychodzi raz dla danej sytuacji (np. raz na okres bez aktywności), nawet gdy zadanie systemowe uruchomi się wiele razy.

| Alert | Kiedy | Do kogo |
|---|---|---|
| `TaskNoActivity` | Otwarte zadanie bez aktywności od 7 dni. | Właściciel, menedżer |
| `PolicyEndingIn14Days` | Otwarte zadanie z końcem ochrony za 8–14 dni. | Właściciel, menedżer |
| `PolicyEndingIn7Days` | Otwarte zadanie z końcem ochrony za 0–7 dni. | Menedżer, dyrektor |
| `DecisionDeadline` | Otwarte zadanie z końcem ochrony dziś lub jutro (decyzja klienta wciąż nie zapadła). | Menedżer |
| `ClientDecisionNoResponse` | Zadanie od 7 dni w `ClientDecision`. | Właściciel |
| `LeaveWithoutSubstitution` | Urlop za 7 dni lub mniej, bez zastępcy. | Menedżer |

Zdarzenia (bez harmonogramu): `RenewalLost` do menedżera, gdy wznowienie albo nowa sprzedaż zamyka się jako `ClientRejection`, `InsuredByLeasing` lub `NoContact`. Pozostałe są opisane na stronie [Powiadomienia](./notifications-sse.md).

## Ustawienia

Wymagają `Tasks.ManageSettings`. Ścieżki względem `/api/app/tasks/settings`.

| Co | Endpointy |
|---|---|
| Wyprzedzenie wznowień | `GET /renewal-configs`, `PUT /renewal-configs/{id}` (wyprzedzenie 1–365 dni, priorytet, krótkoterminowe, aktywny). Wpisy kategoria + leasing są stałe, można je tylko zmieniać. |
| Wygasanie | `GET /expiry-configs`, `POST /expiry-configs`, `PUT /expiry-configs/{id}`, `DELETE /expiry-configs/{id}`. Kategoria i/lub segment, 1–365 dni. Druga reguła dla tej samej pary: 409 `Tasks.ExpiryConfigExists`. |
| Reguły cross-sell | Patrz [Cross-sell](./cross-sell.md). |

Zmiany działają od następnego uruchomienia; istniejące zadania zachowują swój `expiresOn`.

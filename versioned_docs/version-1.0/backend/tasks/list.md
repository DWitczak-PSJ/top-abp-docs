---
sidebar_position: 3
title: Lista i eksport
---

# Lista zadań i eksport

`GET /api/app/tasks`. Wynik zawiera tylko zadania widoczne dla użytkownika (`View.O` / `View.S` / `View.A`).

## Zakładki (`tab`)

| `tab` | Pokazuje |
|---|---|
| `My` (domyślnie) | Przypisane do mnie, bez leadów, cross-sellu i zadań przejętych w zastępstwie. |
| `Substitution` | Przypisane do mnie w ramach zastępstwa. |
| `Leads` | Moje leady (bez cross-sellu). |
| `CrossSell` | Moje leady cross-sell. |
| `CreatedLeads` | Leady utworzone przeze mnie, niezależnie od wykonawcy. |
| `Team` | Widoczne zadania przypisane do innych osób. |
| `All` | Wszystkie widoczne zadania. |

## Filtry

| Parametr | Opis |
|---|---|
| `open` | `true` (domyślnie): tylko otwarte. `false`: tylko zamknięte. Brak wartości: wszystkie. |
| `overdue` | `true`: otwarte z terminem przed dziś. |
| `filter` | Min. 3 znaki. Szuka po numerze zadania, kliencie (imię, nazwisko, firma, NIP), pojeździe (nr rej., VIN) i numerze polisy. `#123` albo krótka liczba szuka tylko po numerze zadania. |
| `types[]`, `departments[]`, `statuses[]`, `priorities[]`, `categories[]` | Wiele wartości. |
| `insurerIds[]`, `assigneeIds[]` | TU (z polis i kalkulacji zadania), właściciele. |
| `clientId`, `vehicleId` | Zadania klienta lub pojazdu. |
| `dueFrom` / `dueTo`, `insuranceEndFrom` / `insuranceEndTo` | Zakresy dni (włącznie). Początek po końcu zwraca 400. |

## Sortowanie i stronicowanie

- `sorting`, np. `"dueDate asc"`. Dozwolone pola: `number` (domyślnie, malejąco), `dueDate`, `insuranceEndDate`, `lastActivityAt`, `premiumTotal`, `creationTime`, `status`. Inne pole zwraca `Tasks.InvalidSorting` z listą w `error.data.AllowedFields`.
- `skipCount` (maks. 10 000, potem `Tasks.PagingOutOfRange`: zawęź filtry), `maxResultCount` (maks. 100).

## Pola wiersza

Lista zwraca to, czego potrzebuje tabela, bez dodatkowych zapytań: nazwę klienta, pojazd, inicjały właściciela, `isUnderSubstitution`, `isOverdue`, `daysToInsuranceEnd` (ujemne po końcu ochrony), składkę, nazwy TU, numer najnowszej kalkulacji i `lastActivityAt`.

## Licznik na pulpicie

`GET /api/app/tasks/summary` zwraca jednym zapytaniem:

| Pole | Znaczenie |
|---|---|
| `dueToday` | Moje otwarte z terminem dziś. |
| `overdue` | Moje otwarte po terminie. |
| `renewalsEndingIn14Days` | Moje wznowienia z końcem ochrony w ciągu 14 dni (lub już po końcu). |
| `newLeads` | Moje leady w statusie `NewLead`. |
| `tabs` | Liczba otwartych zadań na każdej zakładce (klucz = wartość `tab`), do znaczków przy zakładkach. |

## Eksport CSV

`GET /api/app/tasks/export` z **tymi samymi parametrami** co lista (zakładka, filtry, sortowanie), ale bez `skipCount` i `maxResultCount`: plik zawiera wszystkie pasujące zadania. Wymaga `Tasks.Export`.

- Plik `zadania-RRRR-MM-DD.csv`, `text/csv`, UTF-8 z BOM, separator `;`. Otwiera się poprawnie w Excelu z polskimi ustawieniami.
- Nagłówki i etykiety (rodzaj, status, priorytet, dział, kategoria, zakresy) są w języku użytkownika. Daty to `RRRR-MM-DD`, momenty `RRRR-MM-DD GG:MM` w czasie polskim, kwoty z przecinkiem.
- Maks. **10 000** zadań. Więcej zwraca 400 `Tasks.ExportTooLarge` (`error.data.MaxRows`, `error.data.Count`): poproś użytkownika o zawężenie filtrów.
- Wartości zaczynające się od `=`, `+`, `-` lub `@` dostają na początku apostrof, żeby Excel nie wykonał ich jako formuły.

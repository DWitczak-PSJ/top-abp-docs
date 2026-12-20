---
sidebar_position: 2
title: Przepływ zadania
---

# Przepływ zadania

## Statusy według rodzaju

| Rodzaj | Statusy robocze | Zamknięcie przez użytkownika | Tylko system |
|---|---|---|---|
| `NewSales`, `Renewal` | `ToDo`, `Contact`, `Confirmation`, `Quoting`, `ClientDecision`, `Renegotiation`, `SentToLeasing` | `PolicyIssued`, `ClientRejection`, `InsuredByLeasing`, `SoldVehicle`, `NoContact` (w dziale Administracja także `Completed`) | `Expired` |
| `Amendment` | `ToDo`, `Contact`, `Confirmation`, `Quoting`, `ClientDecision`, `Renegotiation` | `Completed`, `ClientRejection`, `SoldVehicle`, `NoContact` | `Expired` |
| `PostSales` | `ToDo`, `Contact`, `Confirmation` | `Completed`, `NoContact` | `Expired` |
| `Lead` | `NewLead`, `LeadInProgress` | `Ineffective` | `LeadConverted` (akcja konwersji) |
| `AdditionalCoverage` | brak | brak | powstaje od razu jako `PolicyIssued` |

- Statusy **wymagające notatki:** `ClientRejection`, `InsuredByLeasing`, `Ineffective`.
- Statusy **nieodwracalne:** `PolicyIssued`, `LeadConverted`, `Expired` (wygasłe zadanie wznawia się przez przedłużenie terminu, patrz [Wznowienia i wygasanie](./renewals-and-expiry.md)).
- Status startowy: `NewLead` dla leadu, `Quoting` dla zadania z kalkulacji, w pozostałych `ToDo`.

## Tworzenie i edycja

`POST /api/app/tasks`. Ręcznie można utworzyć tylko `NewSales`, `Amendment`, `Lead` i `PostSales`.

- Wymagane: dział, rodzaj, termin, klient, właściciel, opis. Termin od dziś do 730 dni naprzód.
- Kategoria musi należeć do działu (`workflow.departments`), zakresy do kategorii (maks. 20). Pojazd tylko dla kategorii komunikacyjnej i tylko pojazd tego klienta.
- Priorytet `Normal` lub `High`. `Low` jest zarezerwowany dla cross-sell.
- **`clientRequestId`** (opcjonalnie, do 64 znaków): ponowienie z tym samym identyfikatorem zwraca już utworzone zadanie zamiast tworzyć drugie. Generuj go raz na otwarcie formularza.

`PUT /api/app/tasks/{id}` zmienia tytuł, opis, oczekiwany rezultat, termin, priorytet, kategorię, zakresy i pojazd otwartego zadania. Opisu nie można usunąć (`Tasks.DescriptionRequired`). Zadanie systemowe bez opisu (np. starsze wznowienie) można zapisać z pustym opisem. Nowe wznowienia dostają opis i oczekiwany rezultat automatycznie.

## Zmiana statusu i zamknięcie

| Akcja | Endpoint | Uwagi |
|---|---|---|
| Status roboczy | `POST /{id}/change-status` | Tylko statusy z `permissions.allowedStatuses`. Ten sam status niczego nie zmienia. |
| Zamknięcie | `POST /{id}/close` | Tylko `permissions.allowedCloseStatuses`. Notatka wymagana dla statusów z listy wyżej. Zadanie już zamknięte tym samym statusem jest zwracane bez zmian, nawet ze starym `concurrencyStamp`. |
| Cofnięcie zamknięcia | `POST /{id}/revert-status` | Notatka wymagana. Zadanie wraca do statusu sprzed zamknięcia. |

Endpointy są względem `/api/app/tasks`.

**Zamknięcie jako `PolicyIssued`** wymaga co najmniej jednej wystawionej polisy w zadaniu i żadnej oczekującej (`Tasks.PolicyRequired`, `Tasks.PoliciesPending`). Zwykle nie trzeba tego robić ręcznie: zadanie zamyka się samo, gdy ostatnia polisa zostanie zawarta (patrz niżej). Przycisk „Zakończ zadanie” w oknie „Wystawiona polisa” może mimo to wysłać `close` z `PolicyIssued`: gdy zadanie zamknęło się już samo, odpowiedź to aktualne szczegóły zadania, a nie błąd.

Zamknięcie innym statusem końcowym pomija oczekujące polisy zadania. Cofnięcie przywraca je do stanu oczekiwania.

**Cofnięcie:** właściciel może cofnąć status końcowy w ciągu **48 godzin** od zamknięcia. Później tylko osoba z `Tasks.RevertFinalStatus` (menedżer), bezpośrednio, z notatką. Właściciel i jego menedżer dostają powiadomienie `FinalStatusReverted`. Po 48 godzinach bez uprawnienia: **403** `Tasks.RevertWindowExpired`.

**Sugestia „Brak kontaktu”:** po 5 nieudanych kontaktach z rzędu (`outcome: NotReached`) szczegóły mają `suggestNoContact = true`. Pokaż podpowiedź zamknięcia jako `NoContact`; backend niczego nie zamyka sam.

## Przepisanie

`POST /{id}/reassign` z `assigneeId` i `reason` (wymagany). Kandydatów zwraca `GET /api/app/tasks/assignable-users?search=&taskType=` (maks. 20).

- Bez dodatkowych uprawnień: na siebie i na osoby z własnej struktury (zespół i podległe).
- `Tasks.AssignCrossTeam`: na dowolnego aktywnego użytkownika. Leady można przepisać na każdego aktywnego użytkownika.
- Nowy właściciel dostaje powiadomienie `TaskReassigned`.

## Polisy w zadaniu

Polisy łączą się z zadaniem automatycznie, frontend ich nie dodaje:

- **Zawarcie polisy z zadania:** polisa trafia do `policies` jako `Issued` (dla wznowienia: oczekująca pozycja ze starą polisą zmienia status). Gdy nie zostały polisy oczekujące, zadanie zamyka się jako `PolicyIssued`.
- **Druga polisa po zamknięciu:** do zadania zamkniętego jako `PolicyIssued` można jeszcze przez 48 godzin podpiąć kolejną polisę (np. AC w innym TU). Później tworzenie polisy z tym zadaniem zwraca `Policies.TaskClosed`.
- **Anulowanie polisy:** pozycja dostaje `Cancelled`, w Czynnościach pojawia się wpis, właściciel dostaje powiadomienie `PolicyCancelledOnTask`.
- **Sprzedaż pojazdu** (akcja na polisie): otwarte wznowienie tego pojazdu zamyka się jako `SoldVehicle`.

Polisę, której klient nie wznawia, pomija się ręcznie: `POST /{id}/policies/{taskPolicyId}/skip` z `reason`. Ponowne pominięcie obsłużonej pozycji: **409** `Tasks.PolicyAlreadyHandled`.

## Kalkulacje

- Kalkulator zewnętrzny rejestruje wynik przez `POST /api/app/tasks/calculations` (`Tasks.RegisterCalculation`). Ten sam `externalId` drugi raz nie tworzy duplikatu. Kalkulacja trafia do otwartego zadania sprzedażowego lub wznowieniowego tego klienta i pojazdu jako nowa wersja, a gdy takiego nie ma, powstaje zadanie `NewSales` w statusie `Quoting`.
- Zadanie w `ToDo`, `Contact` lub `Confirmation` przechodzi po rejestracji na `Quoting`.
- **Wysłanie oferty:** `POST /{id}/calculations/{calculationId}/send`. Wysłać można tylko najnowszą kalkulację, z której nie wystawiono polisy. Zadanie przechodzi na `ClientDecision`, w Czynnościach pojawia się `OfferSent`.

## Czynności i załączniki

| Akcja | Endpoint |
|---|---|
| Oś czasu (najnowsze pierwsze) | `GET /api/app/tasks/{taskId}/activities?skipCount=&maxResultCount=` |
| Kontakt lub notatka, z plikami lub bez (multipart, `files` 0–5) | `POST /api/app/tasks/{taskId}/activities` |
| Lista załączników | `GET /api/app/tasks/{taskId}/attachments?type=&includeRemoved=` |
| Dodanie plików (multipart) | `POST /api/app/tasks/{taskId}/attachments` |
| Pobranie / podgląd | `GET .../attachments/{attachmentId}/download`, `.../preview` |
| Usunięcie | `POST .../attachments/{attachmentId}/remove` |

- Użytkownik dodaje wpisy `PhoneOut`, `PhoneIn`, `EmailSent`, `EmailReceived`, `Sms` (kontakty) i `Note`. Pozostałe typy dodaje system.
- `callDurationSec` (0–14 400) tylko przy telefonach, `outcome` (`Reached` / `NotReached`) tylko przy kontaktach. Notatka wymaga treści albo pliku.
- **Automatyczny status:** udany kontakt (bez `NotReached`) przenosi `ToDo` → `Contact` i `NewLead` → `LeadInProgress`.
- Wpisy i pliki można dodawać tylko do otwartych zadań.
- Pliki: maks. 5 naraz, do 10 MB każdy. Dozwolone formaty zależą od typu załącznika (`workflow.attachmentFormats`); backend sprawdza też faktyczną zawartość pliku, nie tylko rozszerzenie.
- Usunąć plik może osoba, która go dodała, albo menedżer. Plik znika z listy i nie da się go pobrać, ale w Czynnościach zostaje wpis o usunięciu.

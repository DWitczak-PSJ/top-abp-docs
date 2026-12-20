---
sidebar_position: 9
title: Uprawnienia i kody błędów
---

# Uprawnienia i kody błędów

## Uprawnienia

Wszystkie zaczynają się od `TopCrmAbp.Tasks`. Akcja na konkretnym zadaniu wymaga uprawnienia, widoczności zadania **i** prawa do zmiany (właściciel albo menedżer, patrz [Przegląd](./index.md#kto-może-zmieniać-zadanie)). Flagi w `permissions` szczegółów zadania uwzględniają wszystkie trzy warunki.

| Uprawnienie | Akcja w UI |
|---|---|
| `TopCrmAbp.Tasks` | Dostęp do modułu: lista, szczegóły, licznik, workflow, Czynności, załączniki (podgląd). |
| `.Create` | Nowe zadanie lub lead; konwersja leadu. |
| `.Update` | Edycja zadania. |
| `.ChangeStatus` | Zmiana statusu, zamknięcie, cofnięcie w oknie 48 h, pominięcie polisy, wysłanie oferty. |
| `.Comment` | Kontakty, notatki i pliki. |
| `.View.O` / `.View.S` / `.View.A` | Widoczność: własne, zespół (struktura podległa), wszystkie. |
| `.Assign` | Menedżer: zmiana i przepisywanie zadań zespołu. |
| `.AssignCrossTeam` | Przepisanie na dowolnego użytkownika. |
| `.RevertFinalStatus` | Cofnięcie statusu końcowego po 48 h. |
| `.ExtendExpiry` | Przedłużenie terminu wygaśnięcia, wznowienie zadania `Expired`. |
| `.Export` | Eksport CSV. |
| `.ManageSettings` | Ustawienia wznowień, wygasania i reguł cross-sell. |
| `.RegisterCalculation` | Kalkulator zewnętrzny: rejestracja kalkulacji. |
| `TopCrmAbp.Clients.Assign` | Zmiana opiekuna klienta i przeniesienie portfela. |
| `TopCrmAbp.Clients.ManageCrossSellOptOut` | Blokady cross-sell klienta (także z leadu). |

## Kody błędów

Wszystkie kody mają prefiks `TopCrmAbp:`. Komunikat w `error.message` jest przetłumaczony i można go pokazać bez zmian.

### Ogólne

| Kod | HTTP | Obsługa |
|---|---|---|
| konflikt `concurrencyStamp` | 409 | Pobierz zadanie ponownie, pokaż że ktoś je zmienił. |
| brak zadania (także brak widoczności) | 404 | Wróć do listy. |
| `Tasks.ReadOnly` | 403 | Użytkownik widzi zadanie, ale nie może go zmieniać. Ukryj akcje. |
| `Tasks.Closed` / `Tasks.NotClosed` | 409 | Odśwież zadanie; akcja nie pasuje do jego stanu. |
| `Tasks.InvalidSorting` | 400 | Błąd integracji. `error.data.AllowedFields` podaje dozwolone pola. |
| `Tasks.SearchTooShort` | 400 | Wyszukiwanie od 3 znaków. |
| `Tasks.PagingOutOfRange` | 400 | Zawęź filtry (maks. 10 000 pozycji). |
| `Tasks.ExportTooLarge` | 400 | Zawęź filtry. `error.data.MaxRows`, `error.data.Count`. |
| `Tasks.ClientRequestConflict` | 409 | To samo `clientRequestId` jest właśnie zapisywane. Ponów żądanie. |

### Formularz zadania

| Kod | HTTP | Obsługa |
|---|---|---|
| `Tasks.ClientNotFound` | 400 | Komunikat przy kliencie. |
| `Tasks.VehicleNotFound`, `.VehicleArchived`, `.VehicleNotOwnedByClient`, `.VehicleNotAllowed` | 400 | Komunikat przy pojeździe (pojazd tylko dla komunikacji). |
| `Tasks.CategoryNotAllowed`, `.CoverageNotAllowed`, `.CoveragesInvalid` | 400 | Komunikat przy kategorii lub zakresach. |
| `Tasks.TypeNotCreatable` | 400 | Ten rodzaj tworzy tylko system. |
| `Tasks.PriorityNotAllowed` | 400 | Priorytet niski jest tylko dla cross-sell. |
| `Tasks.DescriptionRequired` | 400 | Komunikat przy opisie. |
| `Tasks.DueDateInvalid` | 400 | Termin od dziś do `error.data.MaxDays` dni. |
| `Tasks.AssigneeInvalid`, `.AssigneeOutOfScope`, `.AssigneeUnchanged` | 400 | Komunikat przy właścicielu; odśwież listę `assignable-users`. |

### Statusy

| Kod | HTTP | Obsługa |
|---|---|---|
| `Tasks.StatusNotAllowed` | 400 | Status spoza `allowedStatuses` / `allowedCloseStatuses`. Odśwież zadanie. |
| `Tasks.NoteRequired`, `Tasks.ReasonRequired` | 400 | Komunikat przy notatce lub powodzie. |
| `Tasks.PolicyRequired` | 409 | Zamknięcie jako „Polisa wystawiona” bez wystawionej polisy. |
| `Tasks.PoliciesPending` | 409 | Najpierw wystaw, pomiń lub anuluj polisy (`error.data.PendingCount`). |
| `Tasks.RevertNotAllowed` | 409 | Tego statusu nie da się cofnąć. |
| `Tasks.RevertWindowExpired` | 403 | Minęło 48 h; cofnąć może menedżer. |
| `Tasks.NotLead` | 409 | Konwertować można tylko otwarty lead. |
| `Tasks.NotCrossSell` | 409 | Blokada z leadu tylko na otwartym leadzie cross-sell. |
| `Tasks.ExpiryNotApplicable` | 409 | Zadanie bez końca ochrony nie wygasa. |
| `Tasks.ExpiryDaysInvalid` | 400 | 1–`error.data.MaxDays` dni, dzień wygaśnięcia nie w przeszłości. |

### Czynności i załączniki

| Kod | HTTP | Obsługa |
|---|---|---|
| `Tasks.ActivityTypeNotAllowed` | 400 | Ten typ wpisu dodaje tylko system. |
| `Tasks.ActivityContentRequired` | 400 | Notatka wymaga treści albo pliku. |
| `Tasks.ActivityDetailsNotAllowed` | 400 | Czas rozmowy tylko przy telefonie, wynik tylko przy kontakcie. |
| `Tasks.AttachmentEmpty`, `.AttachmentTooLarge`, `.AttachmentFormatNotAllowed`, `.AttachmentCountInvalid` | 400 | Komunikat przy pliku (maks. 5 plików po 10 MB, formaty z `workflow`). |
| `Tasks.AttachmentNotFound` | 404 | Odśwież listę plików. |
| `Tasks.AttachmentRemoved` | 409 | Plik został już usunięty. |
| `Tasks.AttachmentRemoveNotAllowed` | 403 | Usunąć może autor pliku albo menedżer. |

### Polisy i kalkulacje

| Kod | HTTP | Obsługa |
|---|---|---|
| `Tasks.PolicyNotFound`, `Tasks.CalculationNotFound` | 404 | Odśwież zadanie. |
| `Tasks.PolicyAlreadyHandled` | 409 | Pozycja jest już wystawiona, pominięta lub anulowana. |
| `Tasks.CalculationNotSendable` | 409 | Wysłać można tylko najnowszą kalkulację bez polisy. |
| `Tasks.CalculationConflict` | 409 | Kalkulator: `externalId` należy do innego klienta. |
| `Tasks.CalculationTaskInvalid`, `Tasks.InsurerNotFound` | 400 | Kalkulator: błędne zadanie lub TU. |

### Ustawienia, opiekun, cross-sell, powiadomienia

| Kod | HTTP | Obsługa |
|---|---|---|
| `Tasks.ConfigNotFound` | 404 | Odśwież ustawienia. |
| `Tasks.ExpiryConfigExists`, `Tasks.CrossSellRuleExists` | 409 | Taki wpis już istnieje; edytuj go. |
| `Tasks.CrossSellRuleInvalid` | 400 | Opóźnienie 1–`error.data.MaxDays`, priorytet niski lub normalny, produkt inny niż polisy wyzwalającej. |
| `Clients.CaretakerInvalid`, `Clients.CaretakerUnchanged` | 400 | Komunikat przy nowym opiekunie. |
| `Clients.CrossSellOptOutNotFound` | 404 | Blokada już nie istnieje; odśwież listę. |
| `Notifications.InAppMandatory` | 400 | Tego powiadomienia nie można wyłączyć w aplikacji. |
| `Notifications.NotFound` | 404 | Odśwież listę. |
| `Notifications.StreamLimit` | 429 | Za dużo otwartych kart; zamknij inne połączenie. |

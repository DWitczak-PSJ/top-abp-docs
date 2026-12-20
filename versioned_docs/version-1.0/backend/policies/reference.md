---
sidebar_position: 9
title: Uprawnienia i kody błędów
---

# Uprawnienia i kody błędów

## Uprawnienia

Wszystkie zaczynają się od `TopCrmAbp.Policies`. Akcja na konkretnej polisie wymaga uprawnienia **i** widoczności tej polisy.

| Uprawnienie | Akcja w UI |
|---|---|
| `TopCrmAbp.Policies` | Dostęp do modułu, lookupów, katalogu, Czynności i pobierania dokumentów. |
| `.Create` | Dodanie polisy. |
| `.Update` | Edycja, zawarcie, powiązania. |
| `.Correct` | Korekta numeru i dat polisy zawartej (z powodem). |
| `.Cancel` | Anulowanie. |
| `.CreateWithoutTask` | Dodanie polisy bez zadania (OFWCA B2B). |
| `.Annex` / `.AdditionalCoverage` / `.VehicleSale` | Akcje na polisie zawartej. |
| `.ManageDocuments` | Upload i wycofywanie dokumentów. |
| `.RecordPayments` | Oznaczanie wpłat (z plikiem potwierdzenia, bez `.ManageDocuments`). |
| `.View.O` / `.View.S` / `.View.A` | Widoczność: własne, zespół, wszystkie. |
| `.Export` | „Pobierz dokumenty” (ZIP). |
| `.Insurers.Manage` / `.Partners.Manage` | Administracja TU i partnerami. |
| `.CommissionReports.Import` | Import i zatwierdzanie zestawień. |

„Własne” polisy to te, w których użytkownik jest Dodającym, opiekunem z chwili utworzenia, bieżącym opiekunem klienta albo osobą przypisaną do zadania.

## Kody błędów

Wszystkie kody mają prefiks `TopCrmAbp:`. Komunikat w `error.message` jest przetłumaczony i można go pokazać bez zmian.

### Ogólne

| Kod | HTTP | Obsługa |
|---|---|---|
| konflikt `concurrencyStamp` | 409 | Pobierz rekord ponownie, pokaż że ktoś go zmienił. |
| `Policies.NotFound` (także brak widoczności) | 404 | Wróć do listy. |
| `Policies.InvalidStatus` | 409 | Odśwież polisę; akcja nie jest już dostępna w tym statusie. |
| `Policies.InvalidSorting`, `Insurers.InvalidSorting`, `Partners.InvalidSorting` | 400 | Błąd integracji. `error.data.AllowedFields` podaje dozwolone pola. |
| `Policies.SearchTooShort` | 400 | Wyszukiwanie od 3 znaków. |

### Formularz polisy

| Kod | HTTP | Obsługa |
|---|---|---|
| `Policies.DuplicateNumber` | 409 | Podświetl numer polisy. |
| `Policies.RenewalExists` | 409 | Podświetl polisę źródłową; ma już wznowienie. |
| `Policies.ScheduleLocked` | 409 | Harmonogramu nie można zmienić po wpłacie. |
| `Policies.TaskRequired`, `.TaskNotFound`, `.TaskClosed`, `.TaskClientMismatch`, `.TaskTypeMismatch` | 400 | Komunikat przy polu zadania. |
| `Policies.CategoryNotAllowed`, `.PropertyTypeInvalid`, `.CoverageRequired`, `.CoverageNotAllowed`, `.CoverageProfessionInvalid`, `.CoverageDuplicate`, `.SumInsuredInvalid` | 400 | Komunikat przy kategorii lub zakresach. `error.data.Coverage` wskazuje zakres. |
| `Policies.VehicleRequired`, `.VehicleNotAllowed`, `.VehicleNotFound`, `.VehicleArchived`, `.VehicleNotOwnedByClient` | 400 | Komunikat przy polu pojazdu. |
| `Policies.PremiumInvalid`, `.ScheduleCountMismatch`, `.ScheduleSumMismatch`, `.ScheduleInvalidNumbering`, `.ScheduleDueDatesNotIncreasing`, `.InstallmentAmountInvalid` | 400 | Komunikat przy harmonogramie. `error.data` ma np. `Number`, `Expected`/`Actual`, `Premium`/`Sum`. |
| `Policies.EndDateNotAllowed`, `.EndDateRequired`, `.EndDateInvalid` | 400 | Komunikat przy dacie końca. `error.data.MaxEndDate` podaje ostatni dozwolony dzień. |
| `Dates.*` | 400 | Komunikat przy dacie lub liczbie rat. |
| `Policies.NumberRequired`, `.ContractedAtRequired`, `.ContractedAtInFuture` | 400 | Komunikat przy numerze lub dacie zawarcia. |
| `Policies.ClientNotFound`, `.InsurerNotAvailable`, `.PartnerNotAvailable`, `.CalculationNotInTask` | 400 | Komunikat przy odpowiednim polu; odśwież lookup. |
| `Policies.SourcePolicyRequired`, `.SourcePolicyNotAllowed`, `.SourcePolicyInvalid`, `.InvalidType` | 400 | Komunikat przy rodzaju polisy lub polisie źródłowej. |

### Korekta, anulowanie, powiązania

| Kod | HTTP | Obsługa |
|---|---|---|
| `Policies.ReasonRequired` | 400 | Podświetl pole powodu. |
| `Policies.NothingToCorrect` | 400 | Korekta niczego nie zmienia. |
| `Policies.CancellationDateInvalid` | 400 | Data spoza okresu ochrony. `error.data` ma `StartDate`, `EndDate`. |
| `Policies.LinkInvalid`, `.LinkMainWithoutOc` | 400 | Komunikat przy wyborze polisy głównej. |
| `Policies.LinkLimitReached` | 409 | Polisa główna ma już 2 powiązane. |

### Dokumenty

| Kod | HTTP | Obsługa |
|---|---|---|
| `Policies.DocumentNotPdf`, `.DocumentTooLarge`, `.DocumentEmpty`, `.DocumentTypeMismatch` | 400 | Komunikat przy polu pliku. Rozmiar sprawdź też przed wysłaniem (10 MB). |
| `Policies.BatchDownloadLimit` | 400 | Maks. 100 polis w jednym ZIP. |
| `Policies.DocumentSuperseded` | 409 | Odśwież listę dokumentów. |
| `Policies.DocumentNotFound` | 404 | Odśwież listę dokumentów. |

### Płatności

| Kod | HTTP | Obsługa |
|---|---|---|
| `Policies.PaymentExceedsInstallment` | 400 | Pokaż `error.data.Remaining` przy kwocie. |
| `Policies.PaymentAmountInvalid`, `.PaymentDateInFuture`, `.PaymentNoteRequired`, `.PaymentConfirmationRequired`, `.PaymentConfirmationInvalid` | 400 | Komunikat przy polu formularza wpłaty. |
| `Policies.InstallmentCancelled`, `.PaymentReferenceConflict` | 409 | Odśwież zakładkę Płatności. |
| `Policies.InstallmentNotFound` | 404 | Odśwież zakładkę Płatności. |

### Akcje na polisie zawartej

| Kod | HTTP | Obsługa |
|---|---|---|
| `Policies.AnnexInvalid`, `.AnnexNothingToChange`, `.AnnexDateInvalid`, `.AnnexDocumentInvalid` | 400 | Komunikat w formularzu aneksu. |
| `Vehicles.DuplicateVin` | 409 | VIN z aneksu ma już inny pojazd. |
| `Policies.AdditionalCoverageStartInvalid`, `.VehicleSaleDateInvalid`, `.VehicleSaleDocumentsInvalid` | 400 | Komunikat przy dacie lub dokumentach. |
| `Policies.NotLeasing`, `.VehicleAlreadySold`, `.AdditionalCoverageParentInvalid` | 409 | Odśwież polisę; akcja nie jest dostępna. |

### Słowniki i zestawienia

| Kod | HTTP | Obsługa |
|---|---|---|
| `Insurers.DuplicateCode` | 409 | Podświetl pole „Kod”. |
| `Partners.InvalidBankAccount` | 400 | Podświetl numer rachunku. |
| `Insurers.NotFound`, `Partners.NotFound` | 404 | Odśwież listę. |
| `Policies.CommissionReportParserMissing`, `.CommissionReportParseFailed`, `.CommissionReportFileInvalid` | 400 | Komunikat przy pliku. `error.data.Reason` opisuje błąd formatu. |
| `Policies.CommissionReportAlreadyCommitted`, `.CommissionReportInvalidStatus` | 409 | Odśwież listę zestawień. |
| `Policies.CommissionReportNotFound` | 404 | Wróć do listy zestawień. |

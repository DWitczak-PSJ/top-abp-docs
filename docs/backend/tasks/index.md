---
sidebar_position: 1
sidebar_label: Przegląd
title: Moduł Zadania
---

# Moduł Zadania

Zadanie jest operacyjnym centrum ERP v2. Każda polisa jest podpięta pod zadanie, KPI (Dodający) liczy się z zadania, a wznowienia, leady, cross-sell, zastępstwa i alerty działają przez zadania. Ta sekcja opisuje, jak frontend korzysta z API i jakie reguły egzekwuje backend.

Pola i typy są w Swaggerze (`/swagger`). Każde pole i każda wartość enuma mają tam krótki opis po polsku.

## Słownik

| Pojęcie | Znaczenie |
|---|---|
| **Rodzaj** (`taskType`) | `NewSales` (nowa sprzedaż), `Renewal` (wznowienie), `Amendment` (aneks), `Lead`, `PostSales` (inne / posprzedażowe), `AdditionalCoverage` (doubezpieczenie). |
| **Pochodzenie** (`origin`) | Skąd się wzięło: `Manual`, `Renewal` (automat), `Calculation`, `CrossSell`, `LeadConversion`, `AdditionalCoverage`, `Legacy` (dane sprzed v5). |
| **Właściciel** (`assigneeId`) | Osoba, która prowadzi zadanie. Zawsze ustawiony. |
| **Opiekun** (`caretakerId`) | Opiekun klienta (`Client.OwnerId`) zapamiętany na zadaniu. `hasNoCaretaker = true`: klient nie miał aktywnego opiekuna i zadanie trafiło do menedżera. |
| **Pierwotny właściciel** (`originalOwnerId`) | Właściciel sprzed zastępstwa. Zadanie wraca do niego po końcu zastępstwa. |
| **Status roboczy / końcowy** | Roboczy: zadanie otwarte. Końcowy: zamknięte (`isClosed = true`). |
| **Polisy zadania** (`policies`) | Polisy wznawiane (`oldPolicyId`) i wystawione (`newPolicyId`) w ramach zadania, ze statusem `Pending` / `Issued` / `Skipped` / `Cancelled`. |
| **Kalkulacje** (`calculations`) | Wersje oferty z kalkulatora zewnętrznego. Najnowsza jest aktualna, starsze mają status `Superseded`. |
| **Czynności** | Oś czasu zadania: kontakty, notatki, pliki i zdarzenia systemowe. Wpisów nie da się zmienić ani usunąć. |

## Zasady wspólne dla całego API

- **Enumy to stringi**, np. `"Renewal"`, nigdy liczby. Etykiety: klucz lokalizacji `Enum:<Typ>.<Wartość>`, np. `Enum:TaskStatus.ClientDecision` → „Decyzja klienta”.
- **Co wolno zrobić, mówi backend.** `GET /api/app/tasks/{id}` zwraca `permissions`: `canEdit`, `canChangeStatus`, `canClose`, `canRevert`, `canReassign`, `canAddActivity`, `canConvertLead`, `canExtendExpiry`, `canOptOutCrossSell` oraz listy `allowedStatuses` i `allowedCloseStatuses`. Pokazuj przyciski według tych flag, nie licz ich w UI.
- **Reguły przepływu:** `GET /api/app/tasks/workflow` zwraca statusy robocze i końcowe każdego rodzaju, statusy wymagające notatki, statusy nieodwracalne, okno cofnięcia (48 h), kategorie działów i formaty załączników. Formularze budujesz z tych danych.
- **`concurrencyStamp`:** każda zmiana wymaga wartości z ostatniego odczytu. Nieaktualna wartość zwraca **409**: pobierz zadanie ponownie. Odpowiedź po zapisie zawiera nowy stamp.
- **Widoczność:** zadanie niewidoczne dla użytkownika zwraca **404**, tak jak nieistniejące. Zadanie widoczne, którego użytkownik nie może zmieniać (np. twórca leadu, opiekun), zwraca **403** `Tasks.ReadOnly` przy próbie zmiany.
- **Błędy domenowe** mają `error.code` (np. `TopCrmAbp:Tasks.NoteRequired`), przetłumaczony `error.message` i szczegóły w `error.data`. Pełna lista: [Uprawnienia i błędy](./reference.md).
- **Daty:** momenty w czasie to ISO 8601 w UTC. Dni (`dueDate`, `insuranceEndDate`, `expiresOn`) to `yyyy-MM-dd` i oznaczają dzień w Polsce.

## Kto może zmieniać zadanie

Zmieniać zadanie może jego **właściciel** albo **menedżer**: uprawnienie `Tasks.Assign` i zasięg co najmniej zespołu (`View.S` lub `View.A`). Pozostali, którzy widzą zadanie, mają tylko podgląd.

Zadanie widzi właściciel, opiekun, twórca, twórca leadu, pierwotny właściciel (przy zastępstwie), a z `View.S` / `View.A` także zespół lub wszyscy.

## Gdzie co jest

| Temat | Strona |
|---|---|
| Statusy, zamykanie, cofanie, przepisanie, polisy i kalkulacje, czynności i pliki | [Przepływ zadania](./workflow.md) |
| Lista, zakładki, licznik, wyszukiwanie, eksport CSV | [Lista i eksport](./list.md) |
| Leady ręczne i konwersja | [Leady](./leads.md) |
| Automatyczne wznowienia, wygasanie, alerty, ustawienia | [Wznowienia i wygasanie](./renewals-and-expiry.md) |
| Zastępstwa i zmiana opiekuna | [Zastępstwa i opiekun](./substitution.md) |
| Centrum powiadomień i strumień SSE | [Powiadomienia](./notifications-sse.md) |
| Leady cross-sell i blokady klienta | [Cross-sell](./cross-sell.md) |
| Uprawnienia i kody błędów | [Uprawnienia i błędy](./reference.md) |
| Dlaczego moduł działa tak, a nie inaczej | [Decyzje biznesowe](./decisions.md) |

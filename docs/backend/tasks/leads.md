---
sidebar_position: 4
title: Leady
---

# Leady

Lead to szansa sprzedaży przekazana innej osobie lub działowi, np. agent komunikacji widzi, że klient pyta o polisę na życie.

## Utworzenie

`POST /api/app/tasks` z `taskType: "Lead"`. Właścicielem może być dowolny aktywny użytkownik, także z innego działu. Twórca leadu (`leadCreatorId`) widzi go na zakładce `CreatedLeads` przez cały czas, także po konwersji, ale nie może go zmieniać. Właściciel dostaje powiadomienie `NewLead`.

Statusy: `NewLead` → `LeadInProgress` (automatycznie po pierwszym udanym kontakcie albo ręcznie) → zamknięcie.

## Zamknięcie

| Wynik | Akcja | Efekt |
|---|---|---|
| Klient zainteresowany | `POST /api/app/tasks/{id}/convert-lead` | Lead dostaje `LeadConverted`. Powstaje zadanie `NewSales` (`origin: LeadConversion`, `sourceTaskId` = lead), a lead ma `convertedTaskId`. Twórca leadu dostaje `LeadConverted`. |
| Klient niezainteresowany | `POST /api/app/tasks/{id}/close` ze statusem `Ineffective` i notatką | Twórca leadu dostaje `LeadIneffective`. |

**Konwersja** (`canConvertLead`, wymaga `Tasks.Create`) przyjmuje dane nowego zadania: dział, priorytet, właściciela, termin, kategorię, zakresy, opcjonalnie pojazd, tytuł, opis i oczekiwany rezultat, oraz `concurrencyStamp` leadu. Obowiązują te same reguły co przy tworzeniu zadania. Konwersja zamkniętego leadu zwraca 409 `Tasks.NotLead`.

`LeadConverted` jest nieodwracalny. `Ineffective` można cofnąć jak każdy inny status końcowy.

Leady cross-sell działają tak samo, a dodatkowo mają akcję blokady produktu: patrz [Cross-sell](./cross-sell.md).

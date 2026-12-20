---
sidebar_position: 8
title: Czynności (historia zmian)
---

# Czynności (historia zmian)

`GET /api/app/policy/{id}/timeline?skipCount=&maxResultCount=` zasila zakładkę Czynności. Jedna pozycja to jedna operacja (np. zapis formularza, wpłata) z listą zmienionych pól. Historii nie da się zmienić ani usunąć.

## Pozycja

| Pole | Opis |
|---|---|
| `changedAt` | Kiedy (UTC). |
| `changeType` | Rodzaj operacji, tabela niżej. |
| `source` | `Manual` albo `System` (zadanie automatyczne, integracja). |
| `changedByName` | Kto. Puste = SYSTEM. |
| `reason` | Powód korekty lub anulowania, notatka wpłaty, opis aneksu. |
| `changes[]` | `fieldName`, `oldValue`, `newValue`, `oldDisplayValue`, `newDisplayValue`. |

| `changeType` | Kiedy |
|---|---|
| `Created`, `Updated`, `Correction` | Utworzenie, edycja, korekta polisy zawartej. |
| `Concluded`, `Cancelled`, `Expired` | Zmiana statusu. |
| `Linked`, `Unlinked` | Powiązanie z polisą główną (wpis jest na obu polisach). |
| `DocumentUploaded`, `DocumentSuperseded` | Dokumenty. |
| `PaymentRecorded` | Wpłata. |
| `CommissionReportApplied` | Zatwierdzone zestawienie zmieniło statusy rat. |
| `AnnexAdded`, `AdditionalCoverageCreated`, `VehicleSold` | Akcje na polisie zawartej. |

## Wartości pól

- `oldDisplayValue` / `newDisplayValue` są wypełnione dla pól-identyfikatorów (klient, TU, partner, pojazd, polisa). Pokazuj je zamiast GUID-ów.
- Nazwy pól to stałe `PolicyFieldNames`. Elementy kolekcji mają postać `Coverage[Oc]`, `Coverage[Oc].SumInsured`, `Installment[2].Amount`.
- Format wartości: daty ISO 8601 (UTC), dni `yyyy-MM-dd`, kwoty `0.00`, enumy jako nazwa wartości (np. `Cancelled`).

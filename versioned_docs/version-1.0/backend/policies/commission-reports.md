---
sidebar_position: 6
title: Zestawienia prowizyjne
---

# Zestawienia prowizyjne

Moduł administracyjny dla Księgowości, uprawnienie `Policies.CommissionReports.Import`.

Zestawienie TU za miesiąc rozliczeniowy potwierdza wpłaty rat. Raty z terminem w tym miesiącu, których zestawienie nie zawiera, stają się zaległe.

## Przepływ

```mermaid
flowchart LR
    A[Wybór TU i miesiąca] --> B[Upload pliku]
    B --> C[Podgląd]
    C -->|Zatwierdź| D[Zaksięgowane]
    C -->|Odrzuć| E[Odrzucone]
```

**Podgląd niczego nie zmienia na polisach.** Pokaż:
- `summary`
- tabelę `lines` z kolorem według `status`
- `missingInstallments` z opisem „te raty dostaną status Zaległość”

## Endpointy

| Endpoint | Działanie |
|---|---|
| `GET /api/app/commission-report/supported-insurers` | TU, dla których istnieje parser. Tylko je pokazuj w wyborze. Pusta lista = import niedostępny. |
| `GET /api/app/commission-report?insurerId=&status=&skipCount=&maxResultCount=` | Lista zestawień, od najnowszego miesiąca. |
| `POST /api/app/commission-report/preview` | `multipart/form-data`: `insurerId`, `settlementMonth` (`yyyy-MM-dd`, dowolny dzień miesiąca), `file` (maks. 20 MB). Zwraca podgląd. |
| `GET /api/app/commission-report/{id}` | Zestawienie z wierszami. |
| `POST /api/app/commission-report/{id}/commit` | Body `{ concurrencyStamp }`. Księguje wszystko w jednej transakcji. |
| `POST /api/app/commission-report/{id}/discard` | Body `{ concurrencyStamp }`. Odrzuca podgląd. |
| `GET /api/app/commission-report/{id}/file` | Plik źródłowy. |

## Status wiersza

| Status | W podglądzie | Po zatwierdzeniu |
|---|---|---|
| `Matched` | Zostanie zaksięgowana wpłata. | `Applied` z `paymentId`. |
| `AmountExceedsInstallment` | Kwota większa niż pozostała do zapłaty. | `Skipped`, powód w `message`. |
| `AlreadyPaid` | Rata opłacona innym kanałem. Zmieni status na `PaidReport`, bez nowej wpłaty. | `Applied`, `paymentId` = null. |
| `PolicyNotFound`, `InstallmentNotFound`, `InstallmentCancelled`, `PolicyNotPayable`, `Invalid` | Nie zostanie zaksięgowany. | Bez zmian. |

Zatwierdzenie dopasowuje wiersze od nowa, bo stan rat mógł się zmienić od podglądu. Dlatego status po zatwierdzeniu może się różnić od podglądu.

## Zasady

- **Jedno zatwierdzone zestawienie na TU i miesiąc.** Kolejny import zwraca `CommissionReportAlreadyCommitted`. Odrzuconych podglądów może być dowolnie wiele.
- **Dopasowanie:** po numerze polisy w ramach TU (spacje i wielkość liter bez znaczenia). Gdy ten sam numer ma polisa i jej doubezpieczenie, wygrywa rata otwarta o pozostałej kwocie równej wpłacie, potem polisa nadrzędna, potem najwcześniejszy termin.
- **Data wpłaty:** z pliku, a gdy jej brak, ostatni dzień miesiąca rozliczeniowego (albo dzisiaj, jeśli miesiąc jeszcze trwa).
- **Zaległość:** dotyczy rat `Pending` (także częściowo opłaconych) tego TU z terminem w miesiącu rozliczeniowym, których nie ma w pliku.

## Skutki na polisach

- Wpłaty widać w zakładce Płatności ze źródłem `CommissionReport`, wyświetlane jako SYSTEM.
- Każda polisa, której raty zmieniły status, ma w Czynnościach pozycję `CommissionReportApplied` z powodem „Zestawienie {KOD} {yyyy-MM}”.
- Polisa z ratą `Delinquent` ma `paymentStatus` = `Delinquent`.

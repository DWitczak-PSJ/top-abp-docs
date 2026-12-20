---
sidebar_position: 3
title: Lista polis
---

# Lista polis

`GET /api/app/policy`. Wynik zawiera tylko polisy widoczne dla użytkownika (`View.O` / `View.S` / `View.A`).

## Zakładki (`tab`)

| `tab` | Pokazuje |
|---|---|
| `All` | Wszystkie (domyślnie). |
| `ContractedToday` | Zawarte dzisiaj (dzień w Polsce). |
| `Unpaid` | Status płatności `Unpaid` lub `PartiallyPaid`. |
| `Delinquent` | Status płatności `Delinquent`. |
| `NoApk` | Wymagają APK i nie mają aktualnego (doubezpieczenia się nie pojawiają). |
| `EndingIn30Days` | Koniec ochrony w ciągu najbliższych 30 dni. |

Zakładki `Unpaid`, `Delinquent`, `NoApk` i `EndingIn30Days` pokazują tylko polisy zawarte, chyba że przekażesz `statuses`. Zakładki `Unpaid` i `Delinquent` nadpisują filtr `paymentStatuses`.

## Filtry

| Parametr | Opis |
|---|---|
| `filter` | Min. 3 znaki. Szuka po numerze polisy lub oferty, kliencie (imię, nazwisko, firma, NIP) i pojeździe (VIN, nr rej.; spacje są ignorowane). |
| `statuses[]`, `paymentStatuses[]`, `categories[]` | Wiele wartości. |
| `insurerIds[]`, `addedByUserIds[]` | TU, Dodający. |
| `hasApk` | `true`: ma aktualne APK. `false`: wymaga APK i go nie ma. |
| `partner` + `partnerId` | `Organic` (bez partnera), `Partner` (dowolny partner) albo konkretny `partnerId`. |
| `clientId`, `vehicleId` | Polisy klienta lub pojazdu. |
| `dateField` + `dateFrom` + `dateTo` | Zakres dni (włącznie, dni w Polsce) dla pola `Created`, `Contracted`, `Start` albo `End`. |

## Sortowanie i stronicowanie

- `sorting`, np. `"endDate desc"`. Dozwolone pola: `creationTime` (domyślnie, malejąco), `policyNumber`, `premiumAmount`, `status`, `contractedAt`, `applicationAt`, `startDate`, `endDate`, `cancelledAt`. Inne pole zwraca `Policies.InvalidSorting` z listą dozwolonych w `error.data.AllowedFields`.
- `skipCount`, `maxResultCount` (maks. 100).

## Kolumny płatności

| Pole | Jak pokazać |
|---|---|
| `paidInstallmentsCount` / `installmentsCount` | Tekst „X/N zapłacono”. |
| `paymentStatus` | Kolor: `Unpaid` czerwony, `PartiallyPaid` żółty, `Paid` zielony, `Delinquent` pomarańczowy. |
| `isOverdue` | „Termin minął”: najbliższa nieopłacona rata ma termin przed dzisiaj. To **nie** jest Zaległość, patrz [Płatności](./payments.md#termin-minął-a-zaległość). |

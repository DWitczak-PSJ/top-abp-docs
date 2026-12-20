---
sidebar_position: 7
title: Akcje na polisie zawartej
---

# Akcje na polisie zawartej

Trzy akcje dostępne tylko dla polisy zawartej. Zmieniają też inne obiekty (pojazd, klienta, zadania), wszystko w jednej transakcji.

| Endpoint | Uprawnienie | Zwraca |
|---|---|---|
| `POST /api/app/policy/{id}/annex` | `Policies.Annex` | `PolicyDto` z nowym `concurrencyStamp`. |
| `POST /api/app/policy/{id}/additional-coverage` | `Policies.AdditionalCoverage` | **Nową** polisę podrzędną. |
| `POST /api/app/policy/{id}/record-vehicle-sale` | `Policies.VehicleSale` | `PolicyDto` z nowym `concurrencyStamp`. |

Dokumenty potrzebne do akcji (aneks, dokumenty sprzedaży) wgraj wcześniej przez [Dokumenty](./documents.md) i przekaż ich id.

## Aneks

Body:
- `type`: rodzaj aneksu, patrz tabela
- `description`: wymagany
- `effectiveDate`: dzień w okresie ochrony
- `documentId`: opcjonalnie, aktualny dokument typu `Annex` tej polisy
- `concurrencyStamp`
- pole właściwe dla typu:

| `type` | Pole | Co się zmienia |
|---|---|---|
| `VehicleData` | `vehicle: { vin?, registrationNumber? }` | Dane pojazdu. W historii pojazdu źródło „Aneks do polisy”. Zajęty VIN zwraca `Vehicles.DuplicateVin`. |
| `VehicleReplace` | `newVehicleId` | Pojazd na polisie. Ubezpieczający lub ubezpieczony musi być bieżącą stroną nowego pojazdu. Polisa nie może być w grupie powiązanej (najpierw usuń powiązanie). Leasing jest przeliczany. |
| `InsuredData` / `PolicyholderData` | `client: { name?, surname?, company?, streetAddress?, zipPostalCode?, city? }` | Dane klienta. `null` = bez zmian, pusty tekst czyści pole. Zmiana trafia do historii klienta. |
| `LeasingBuyout` | opcjonalnie `newOwnerClientId` | Wykup z leasingu. Szczegóły niżej. |
| `Other` | — | Tylko opis. |

Zasady:
- Pole spoza typu zwraca `Policies.AnnexInvalid`.
- Aneks, który niczego nie zmienia, zwraca `Policies.AnnexNothingToChange` (nie dotyczy `Other`).
- `annexes[]` w `PolicyDto` (od najnowszych) ma listę `changes[]`: `targetEntity` (`Vehicle` / `Client` / `Policy`), `targetId`, `field`, `oldValue`, `newValue`. Stare wartości zawsze pochodzą z bazy, nie z formularza.

### Wykup z leasingu (`LeasingBuyout`)

Tylko dla polisy leasingowej. Od `effectiveDate`:
- Właścicielem pojazdu zostaje `newOwnerClientId`. Domyślnie: użytkownik pojazdu, potem ubezpieczony, potem ubezpieczający.
- Użytkownik pojazdu jest usuwany.
- Polisa przestaje być leasingowa.

## Doubezpieczenie

Tworzy osobną polisę podrzędną (`type: AdditionalCoverage`) z własną składką, ratami i zakresami.

Body:
- `startDate`: dzień w okresie polisy nadrzędnej
- `contractedAt`: nie z przyszłości
- `premiumAmount`, `installmentsCount`, `installments[]` (np. z `suggest-schedule`)
- `coverages[]`: z katalogu kategorii polisy nadrzędnej
- opcjonalnie `policyNumber` (puste = numer polisy nadrzędnej), `offerNumber`, `paymentMethod`, `comment`

Co robi backend:
- **Kopiuje z polisy nadrzędnej:** ubezpieczającego, ubezpieczonego, pojazd, TU, pakiet dealerski, kategorię, przedmiot i koniec ochrony. Partnera **nie** kopiuje.
- **Nowa polisa** jest od razu zawarta, ma `parentPolicyId` i `requiresApk: false`. Dodającym jest bieżący użytkownik.
- **Zadanie:** tworzy zadanie typu „Doubezpieczenie” w statusie „Polisa wystawiona”, przypisane do bieżącego użytkownika (`taskId` w odpowiedzi).
- Polisa nadrzędna pokazuje swoje doubezpieczenia w `additionalCoverages[]`.

Nie można doubezpieczyć doubezpieczenia ani polisy ze zgłoszoną sprzedażą pojazdu (`Policies.AdditionalCoverageParentInvalid`).

## Sprzedaż pojazdu

Body:
- `saleDate`: nie z przyszłości i nie przed początkiem ochrony
- `documentIds[]`: co najmniej jeden aktualny dokument typu `VehicleSale` tej polisy
- `concurrencyStamp`

Skutki:
- **Polisy:** `vehicleSoldOn` dostaje ta polisa oraz wszystkie zawarte polisy z jej grupy powiązanej i ich doubezpieczenia. Każda ma wpis `VehicleSold` w Czynnościach. Pozostałe polisy mają też pole `VehicleSaleReportedOnPolicyId`.
- **Pojazd:** wszystkie bieżące relacje (ubezpieczający, właściciel, współwłaściciel, użytkownik) kończą się w dniu sprzedaży. Pojazd może zostać bez właściciela; uzupełnienie wymusi dopiero następna edycja pojazdu.
- **Zadania:** otwarte zadania wznowień tych polis przechodzą w status „Sprzedany pojazd”, z automatycznym wpisem w historii zadania.
- Ponowne zgłoszenie zwraca `Policies.VehicleAlreadySold` (409).

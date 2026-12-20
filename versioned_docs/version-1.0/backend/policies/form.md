---
sidebar_position: 2
title: Tworzenie i edycja polisy
---

# Tworzenie i edycja polisy

## Przepływ formularza

1. `GET /api/app/policy-catalog` (raz przy otwarciu): kategorie, zakresy, zawody i przedmioty dostępne w dziale użytkownika.
2. Lookupy:
   - `GET /api/app/insurer/lookup`. Gdy zaznaczono „Pakiet Dealer”, dodaj `?dealerPackage=Mak` albo `Quotify`.
   - `GET /api/app/partner/lookup`.
3. Po wpisaniu składki, liczby rat i daty startu: `POST /api/app/policy/suggest-schedule`.
4. `POST /api/app/policy`.

## Katalog: reguły pól

Odpowiedź katalogu zależy od działu użytkownika. Frontend nie powiela tych reguł, tylko czyta flagi:

| Flaga w kategorii | Zachowanie UI |
|---|---|
| `requiresPropertyType` | Wymagane pole „Przedmiot” (`propertyTypes`). Tylko Majątek. |
| `requiresVehicle` | Pojazd wymagany (Komunikacja). |
| `allowsVehicle` | Pole „Pojazd” widoczne. W Komunikacji (UG) jest opcjonalne. |
| `coverages[]` | Multi-select zakresów. Wymagany co najmniej jeden. |
| `coverages[].professions` | Gdy niepuste, zawód jest wymagany. Ten sam zakres można dodać kilka razy, z różnymi zawodami. |

## Lookupy

| Endpoint | Zwraca |
|---|---|
| `GET /api/app/insurer/lookup?dealerPackage=` | Aktywne TU, posortowane. Z `dealerPackage` tylko TU z tego pakietu. |
| `GET /api/app/partner/lookup` | Aktywni partnerzy. Brak wyboru = polisa **organiczna**. |

Administracja słownikami (lista, dodawanie, edycja, aktywacja) jest pod `/api/app/insurer` i `/api/app/partner` z uprawnieniami `Policies.Insurers.Manage` i `Policies.Partners.Manage`. TU i partnerów się nie usuwa, tylko dezaktywuje. Kod TU jest zapisywany wielkimi literami i nie da się go zmienić. Numer rachunku partnera przyjmuje 26 cyfr (opcjonalnie z „PL”, spacjami, myślnikami) i jest zapisywany jako `PL` + 26 cyfr.

## Tworzenie: `POST /api/app/policy`

Ustaw `status`:
- `Application`: powstaje Wniosek.
- `Concluded`: od razu Polisa zawarta. Wymaga `policyNumber` i `contractedAt`.

`type` to `New` albo `Renewal`. Doubezpieczenie ma osobną akcję, patrz [Akcje na polisie zawartej](./actions.md#doubezpieczenie).

Reguły, które sprawdza backend. UI może je podpowiadać, ale nie musi ich powielać:

| Obszar | Reguła |
|---|---|
| Zadanie (`taskId`) | Wymagane, chyba że użytkownik ma `Policies.CreateWithoutTask`. Zadanie musi być otwarte i należeć do ubezpieczającego. Typ zadania: Nowa → `NewSales`, Wznowienie → `Renewal`. |
| Kalkulacja (`calculationId`) | Opcjonalna. Musi należeć do zadania polisy. |
| Okres ochrony | Polisa roczna: wysyłasz tylko `startDate`, a `endDate` musi być puste. Koniec = start + 1 rok − 1 dzień. Krótkoterminowa (`isShortTerm: true`): `endDate` wymagane, krótsze niż rok. |
| Składka i raty | `installmentsCount` to 1, 2, 4 albo 12. Raty numerowane 1..N, terminy rosnące, suma = składka co do grosza. |
| Numer polisy | Opcjonalny na Wniosku. Unikalny w ramach TU; spacje i wielkość liter nie mają znaczenia. |
| Pojazd | Nie może być zarchiwizowany. Ubezpieczający lub ubezpieczony musi być jego bieżącą stroną. |
| TU i partner | Muszą być aktywne. TU musi należeć do wybranego pakietu dealerskiego. |
| Ubezpieczony | `insuredClientId` puste albo równe ubezpieczającemu oznacza, że ubezpieczony = ubezpieczający. |

Pola wyliczane przy tworzeniu (nie wysyłaj ich):

| Pole | Skąd |
|---|---|
| `addedByUserId` (Dodający) | `kpiOwnerOverrideId` zadania, a gdy go brak, osoba przypisana do zadania. Bez zadania: zalogowany użytkownik. |
| `department` | Dział Dodającego. |
| `clientSegment` | `businessSegment` ubezpieczającego (`Retail` / `Corporate`). |
| `caretakerUserId` | Opiekun ubezpieczającego w chwili tworzenia. |
| `isLeasing` | `true`, gdy właścicielem pojazdu jest leasingodawca. |
| `endDate` (roczna) | Start + 1 rok − 1 dzień. |

### Propozycja harmonogramu

`POST /api/app/policy/suggest-schedule` z `{ premiumAmount, installmentsCount, startDate }` zwraca równe raty: 1. w dniu startu, kolejne co 12/N miesięcy. Reszta groszy trafia na 1. ratę. Wynik można wysłać bez zmian w `installments`, a agent może poprawić kwoty i terminy.

## Edycja

| Endpoint | Status | Co zmienia |
|---|---|---|
| `PUT /api/app/policy/{id}` | tylko Wniosek | Wszystko. Body jak przy tworzeniu, bez `type`, `status`, `taskId`, `sourcePolicyId`, z `concurrencyStamp`. |
| `PUT /api/app/policy/{id}/details` | Wniosek, zawarta | Komentarz, nr oferty, partner, sposób płatności. |

## Zawarcie: `POST /api/app/policy/{id}/conclude`

Wniosek → Polisa zawarta. Body: `policyNumber`, `contractedAt` (nie z przyszłości), `concurrencyStamp`.

## Korekta: `POST /api/app/policy/{id}/correct`

Tylko polisa zawarta, uprawnienie `Policies.Correct`. Poprawia błędy we wprowadzonych danych.

- Wysyłaj tylko zmieniane pola: `policyNumber`, `contractedAt`, `startDate`, `endDate`.
- `reason` jest wymagany i trafia do Czynności.
- Polisa roczna: zmiana `startDate` przesuwa koniec automatycznie, a `endDate` jest odrzucane.
- Korekta, która niczego nie zmienia, zwraca `Policies.NothingToCorrect`.

## Anulowanie: `POST /api/app/policy/{id}/cancel`

Wniosek albo polisa zawarta. Body:
- `reasonType`: `Client`, `Insurer` albo `Agent`
- `reason`: opis, wymagany
- `effectiveDate`: dzień w okresie ochrony

Skutek: raty bez żadnej wpłaty z terminem po `effectiveDate` dostają status `Cancelled`. Raty częściowo opłacone zostają bez zmian.

## Wznowienie

`POST /api/app/policy` z `type: "Renewal"` i `sourcePolicyId`:
- Polisa źródłowa musi być zawarta albo wygasła, z tą samą kategorią.
- W Komunikacji musi dotyczyć tego samego pojazdu.
- Polisa może mieć tylko jedno nieanulowane wznowienie (`Policies.RenewalExists`, 409).
- Ubezpieczający może się różnić od tego na polisie źródłowej.

## Polisy powiązane

| Endpoint | Działanie |
|---|---|
| `POST /api/app/policy/{id}/set-main-policy` | Body `{ mainPolicyId, concurrencyStamp }`. Podpina polisę pod polisę główną. |
| `POST /api/app/policy/{id}/clear-main-policy` | Body `{ concurrencyStamp }`. Usuwa powiązanie. |

Reguły (model gwiazdy):
- Obie polisy aktywne (Wniosek lub zawarta) i na ten sam pojazd.
- Polisa główna musi mieć zakres OC.
- Maksymalnie 2 polisy powiązane z jedną główną.
- Bez łańcuchów: polisa główna nie może być podpięta pod inną, a polisa, pod którą są już podpięte inne, nie może zostać podpięta.

`GET /api/app/policy/{id}` zwraca całą grupę w `linkedPolicies`, niezależnie od tego, którą polisę z grupy otwarto.

---
sidebar_position: 5
title: Płatności
---

# Płatności

Status raty i polisy wynika **wyłącznie** z zarejestrowanych wpłat. Frontend nigdy nie wysyła statusu ani kwoty zapłaconej. Wpłat nie da się edytować ani usuwać.

## Endpointy

| Endpoint | Uprawnienie | Działanie |
|---|---|---|
| `GET /api/app/policy/{policyId}/payments` | `Policies` | Zakładka Płatności: raty z wpłatami, `remainingAmount`, `paymentStatus`, suma `paidAmount`. |
| `POST /api/app/policy/{policyId}/installments/{number}/payments` | `Policies.RecordPayments` | Ręczne oznaczenie wpłaty (Księgowość). |

## Ręczne oznaczenie wpłaty

`multipart/form-data`:

| Pole | Reguła |
|---|---|
| `amount` | Liczba z kropką, np. `250.50`. Może być częściowa, ale nie większa niż `remainingAmount` raty. |
| `paidOn` | Dzień wpłaty `yyyy-MM-dd`, nie z przyszłości. |
| `note` | Wymagana. |
| `concurrencyStamp` | Aktualny stamp polisy. |
| `confirmation` **albo** `confirmationDocumentId` | Dokładnie jedno: nowy PDF potwierdzenia przelewu (maks. 10 MB) albo istniejący dokument `PaymentConfirmation` tej polisy (np. jeden przelew za kilka rat). |

- **Kiedy można:** polisa zawarta, wygasła lub anulowana. Na Wniosku zwraca 409. Rata `Cancelled` nie przyjmuje wpłat.
- **Odpowiedź:** cały stan zakładki z nowym `concurrencyStamp`. Podmień go w formularzu polisy.
- Nowy plik potwierdzenia pojawia się też w zakładce Dokumenty. Do dodania go wystarczy `RecordPayments`, bez `ManageDocuments`.

## Statusy raty

| Status | Znaczenie |
|---|---|
| `Pending` | Oczekuje (także gdy jest częściowo opłacona). |
| `PaidManual` / `PaidGateway` / `PaidApi` / `PaidReport` | Opłacona w całości. Status zależy od źródła wpłaty, która domknęła ratę. `PaidReport` ma pierwszeństwo, gdy którakolwiek wpłata pochodzi z zestawienia. |
| `Delinquent` | Zaległość: zestawienie TU nie potwierdziło wpłaty. Późniejsza pełna wpłata zmienia status na opłacony. |
| `Cancelled` | Anulowana razem z polisą. Nie liczy się do statusu płatności. |

## Status płatności polisy (`paymentStatus`)

Liczony z rat poza anulowanymi, w tej kolejności:

1. `Delinquent`, gdy choć jedna rata jest zaległa.
2. `Paid`, gdy wszystkie raty są opłacone.
3. `PartiallyPaid`, gdy jakaś rata jest opłacona albo ma częściową wpłatę.
4. `Unpaid` w pozostałych przypadkach.

## Termin minął a Zaległość

| | „Termin minął” (`isOverdue`) | Zaległość (`Delinquent`) |
|---|---|---|
| Skąd | Liczone przy odczycie: rata otwarta, termin przed dzisiaj. | Zapisane przy zatwierdzeniu zestawienia prowizyjnego. |
| Znaczenie | Po terminie nie ma w CRM pełnej wpłaty. To jeszcze nie jest zaległość. | Zestawienie TU nie potwierdziło wpłaty raty. |
| Gdzie | Rata i wiersz listy (najbliższa nieopłacona rata). | Rata i `paymentStatus` polisy. |

## Wpłaty systemowe

Wpłaty z bramki, API TU i zestawień mają `source` ≠ `Manual` i puste `recordedByUserId` / `recordedByName`. Pokaż je jako „SYSTEM”.

| Źródło (`source`) | Kiedy | Status raty |
|---|---|---|
| `Gateway` | Powiadomienie Przelewy24 (`POST /api/payments/przelewy24/notification`, wywołuje bramka). `externalReference` = numer transakcji P24. | `PaidGateway` |
| `InsurerApi` | Pobierane z API TU o 06:00 i 18:00, z ostatnich 60 dni. | `PaidApi` |
| `CommissionReport` | Zatwierdzenie zestawienia prowizyjnego. | `PaidReport` |

Frontend tych wpłat nie wywołuje. Stan na dziś:
- Przelewy24 przyjmuje powiadomienia, ale rejestracja płatności (link do zapłaty raty) przyjdzie razem z modułem płatności online.
- Adaptery API poszczególnych TU są dodawane osobno. Do tego czasu synchronizacja nic nie pobiera.

## W Czynnościach

Każda wpłata to jedna pozycja `PaymentRecorded`, z notatką w `reason`. Zmienione pola:
- `Installment[n].PaidAmount`, `Installment[n].PaidOn`, `Installment[n].Status`
- `Installment[n].Payment[id]`, np. `250.50 Manual 2026-12-01`
- `Document[id]`, gdy dodano plik potwierdzenia

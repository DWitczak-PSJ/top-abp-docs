---
sidebar_position: 3
title: Wnioski i operacje na polisach
---

# Wnioski i operacje na polisach

Wszystkie trasy na tej stronie wymagają klucza z dostępem `Full`. Wyślij `X-Agent-Id` agenta, który składa wniosek lub obsługuje polisę: bramka pobierze jego login agencyjny i ustawienia dostępu TU z bazy, tak jak przy kalkulacji (patrz [Dane dostępowe](./index.md#dane-dostępowe)). Treść żądania nie zawiera danych dostępowych.

Gdy TU nie obsługuje operacji dla danego typu polisy, bramka zwraca **404**. Listę obsługiwanych operacji podaje [`GET /api/v1/insurers`](./calculations.md#lista-tu).

## Wniosek

`POST /api/v1/{typ}/applications`

```json
{ "input": { "insurerName": "Allianz", … } }
```

- `input` to model wniosku typu polisy (`VehicleApplicationInput` …). TU wybiera `input.insurerName`.
- Odpowiedź: `{ "application": { … } }`.
- **Błąd TU wraca ze statusem 200** w `application.errors`, z `application.insurerName`. Tak działał monolit.

## Finalizacja

`POST /api/v1/policies/finalize`

```json
{ "input": { "insurerName": "…", "segment": "Vehicle", "offerNumber": "…", … }, "checkPolicyPayment": true }
```

Odpowiedź: `{ "finalization": { … }, "pendingPayment": "None" }`.

| `pendingPayment` | Co zrobić |
|---|---|
| `None` | Nic. Bez `checkPolicyPayment` zawsze `None`. |
| `BeforeFinalization` | Utwórz oczekującą płatność. **Polisa nie została sfinalizowana**, `finalization` jest puste. |
| `AfterFinalization` | Polisa sfinalizowana, utwórz oczekującą płatność. |

- Z `checkPolicyPayment` oczekująca płatność jest tworzona przed finalizacją, chyba że adapter TU decyduje inaczej (`IHasConditionalPendingPayment`). Wtedy może przyjść `AfterFinalization` albo `None`.
- **Błąd TU wraca ze statusem 200** w `finalization.errors`, jak przy wniosku.

## Potwierdzenie płatności

`POST /api/v1/policies/confirm-payment`

```json
{
  "insurerName": "…",
  "policyType": "Vehicle",
  "input": {
    "installmentNumber": 1, "fee": 520.00,
    "paymentType": "…", "paymentPlan": "…", "paymentMethod": "…",
    "policyNumber": "…", "offerNumber": "…", "policyIdentifier": "…", "policyAccountNumber": "…",
    "installment": { … }, "agreementsList": []
  }
}
```

Odpowiedź: `{ "confirmation": { … } }`, odpowiedź TU. Błąd TU zwraca problem details (patrz [Błędy](./errors.md)).

## Anulowanie

`POST /api/v1/policies/cancel`

```json
{ "insurerName": "…", "policyType": "Vehicle", "offerNumber": "…", "policyNumber": "…" }
```

Odpowiedź: `{ "cancelled": true }`. `cancelled` to odpowiedź TU; `false` oznacza, że TU nie anulowało polisy.

## Eksport dokumentów

`POST /api/v1/policies/export`

```json
{ "insurerName": "…", "policyType": "Vehicle", "policyId": "…", "policyNumber": "…", "offerNumber": "…", "calculationType": "standard" }
```

- Pobiera dokumenty polisy z TU, zwykle PDF.
- Odpowiedź: `{ "documents": [ … ] }`, każdy dokument z nazwą pliku i treścią w base64. TU bez dokumentów zwraca pustą listę.
- `calculationType` domyślnie `standard`.

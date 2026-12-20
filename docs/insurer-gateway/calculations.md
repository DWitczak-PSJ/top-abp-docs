---
sidebar_position: 2
title: Kalkulacje
---

# Kalkulacje

## Lista TU

`GET /api/v1/insurers` zwraca każde TU z operacjami, które obsługuje per typ polisy:

```json
{
  "insurers": [
    {
      "name": "Allianz",
      "gnInsurerId": "…",
      "policyTypes": [
        { "policyType": "vehicle", "operations": ["Calculation", "Application", "Finalization", "Export"] }
      ]
    }
  ]
}
```

- Operacje: `Calculation`, `Application`, `Finalization`, `PaymentConfirmation`, `Cancellation`, `Export`.
- `?policyType=vehicle` zawęża listę do TU tego typu. Nieznany typ: **400**.
- Lista wynika z adapterów wkompilowanych w bramkę, nie z bazy. To, które TU liczą dany produkt, ustala `TopInsurerAvailabilities` (patrz niżej).

## Kalkulacja we wszystkich TU produktu

`POST /api/v1/{typ}/calculations`, nagłówki `X-Api-Key` i `X-Agent-Id`:

```json
{
  "productId": "…",
  "discountCodes": {
    "Allianz": { "enteredCode": "ABC", "appliedCode": "ABC", "appliedCodeId": 12, "errorMessage": null }
  },
  "input": { }
}
```

- **`productId` jest wymagany.** Brak: **400**. Bramka liczy w TU, które mają w `TopInsurerAvailabilities` dostępność dla produktu (`Availability = true`).
- **`input`** to model kalkulacji typu polisy (`VehicleCalculationInput`, `HomeCalculationInput` …), ten sam co w monolicie.
- **TU liczą równolegle.** Odpowiedź przychodzi po odpowiedzi ostatniego TU: `{ "calculations": [ … ] }`.
- **Każdy wynik to pozycja w `calculations`**, także błąd. Pozycja z błędem ma `insurerName`, `gnInsurerId` i `errors` lub `rideryErrors`. Status HTTP jest wtedy 200.
- **Ukryte pozycje są usuwane.** Proama i Generali zwracają błąd ridery, gdy AC nie jest dla nich dostępne; takie pozycje nie trafiają do odpowiedzi.

### Loginy agencyjne

- Bramka czyta loginy agenta z `X-Agent-Id` i ustawienia dostępu TU z bazy, jak przy każdej operacji (patrz [Dane dostępowe](./index.md#dane-dostępowe)).
- TU wymaga loginu, gdy ma uzupełnione `TopInsurers.AgencyLoginInputNames`. Agent bez loginu (pusty login i PESEL) dostaje dla tego TU pozycję z błędem ridery **„Brak loginu OFWCA”**, a TU nie jest wywoływane.
- Wyjątek: `calculationType = olo_clever_default` liczy bez loginów agencyjnych.

### Kody rabatowe

Backend rozwiązuje kod przed wywołaniem i przekazuje wynik w `discountCodes`, kluczem jest nazwa TU:

| Pole | Znaczenie |
|---|---|
| `enteredCode` | Kod wpisany przez użytkownika. |
| `appliedCode`, `appliedCodeId` | Kod, który trafi do TU. Brak `appliedCodeId` przy wpisanym kodzie oznacza kod odrzucony. |
| `errorMessage` | Komunikat dla odrzuconego kodu. Domyślnie „Nieprawidłowy kod. Spróbuj ponownie.” |

- Kod zastosowany: każda oferta ma `discountCode` i `discountCodeId`.
- Kod odrzucony: oferta jest liczona bez kodu, a komunikat trafia do `discountInformations` (przy błędzie do `errors`).
- TU odrzuci kod (komunikat błędu zawiera np. „rabat”, „zniżk”, „promo”, „voucher”): bramka liczy ponownie bez kodu i dopisuje komunikat o kodzie.
- Podróż, rezygnacja z podróży, dzieci i GAP: z zastosowanym kodem bramka liczy drugi raz bez kodu i uzupełnia `priceWithoutDiscount`, `discountAmount`, `discountPercent`.

### Prezentacje produktów

Bramka dołącza do kalkulacji prezentacje produktów (`TopProductPresentations`) i, dla komunikacji, assistance (`TopAssistancePresentations`) danego TU. Dane czyta z bazy i trzyma w pamięci 5 minut.

## Strumień wyników (SSE)

`POST /api/v1/{typ}/calculations/stream` przyjmuje to samo co kalkulacja we wszystkich TU, ale odpowiada `text/event-stream` i wysyła wyniki każdego TU, gdy tylko są gotowe:

```text
event: insurer
data: {"insurerName":"Allianz","response":{"calculations":[…]}}

event: insurer
data: {"insurerName":"Generali","response":{"calculations":[…]}}

event: completed
data: {}
```

- Jedno zdarzenie `insurer` na TU, w kolejności odpowiedzi. `response` ma ten sam kształt co odpowiedź zwykłej kalkulacji.
- `completed` kończy strumień.
- Błędne żądanie (np. bez `productId`) dostaje **400** z problem details, zanim padnie pierwsze zdarzenie.

## Kalkulacja w jednym TU

`POST /api/v1/{typ}/calculations/{insurerName}`

- Liczy tylko w `insurerName`, z loginem agencyjnym agenta dla tego TU i jego wpisem w `discountCodes`. `productId` nie jest używany.
- Brak loginu nie blokuje wywołania: TU dostaje puste dane dostępowe.
- Nieznana nazwa TU zwraca pozycję z błędem `Insurer '…' was not found.` i `gnInsurerId: "NotFound"`, status 200.

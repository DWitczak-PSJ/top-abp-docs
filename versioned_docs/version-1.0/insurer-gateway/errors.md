---
sidebar_position: 4
title: Błędy
---

# Błędy

## Gdzie wraca błąd TU

| Operacja | Błąd TU |
|---|---|
| Kalkulacje | Pozycja w `calculations` z `errors` lub `rideryErrors`, status 200. Jedno TU nie psuje wyników pozostałych. |
| Wniosek, finalizacja | `errors` w `application` / `finalization`, status 200. |
| Potwierdzenie płatności, anulowanie, eksport | `application/problem+json` ze statusem z tabeli niżej. |

## Statusy HTTP

| Status | Kiedy | Obsługa |
|---|---|---|
| 400 | Nieprawidłowa treść (zły JSON, zły enum), brak `productId`, nieznany `policyType` na liście TU. | Błąd integracji. `detail` mówi, co jest nie tak. |
| 401 | Brak `X-Api-Key` albo nieznany klucz. | Sprawdź konfigurację klucza w backendzie. |
| 403 | Klucz z dostępem `Calculate` na trasie wymagającej `Full`. | Użyj klucza `Full`. |
| 404 | TU nie obsługuje operacji dla typu polisy. | Nie pokazuj akcji dla tego TU (patrz `GET /api/v1/insurers`). |
| 422 | TU odrzuciło żądanie (`errorKind: Rejected`). | Pokaż `detail` użytkownikowi. |
| 502 | TU niedostępne: timeout, błąd sieci, 5xx (`errorKind: Unavailable`). | Pokaż komunikat, pozwól ponowić. |
| 500 | Błąd w bramce lub adapterze (`errorKind: Internal`). | Zgłoś. Szczegóły są w logach bramki. |

Problem details przy 422 może mieć dodatkowe pola:

| Pole | Znaczenie |
|---|---|
| `errorKind` | `Rejected`, `Unavailable` albo `Internal`. |
| `code`, `details` | Kod i szczegóły z `UserFriendlyException` adaptera. |
| `rideryErrors` | Lista błędów ridery. |
| `innerMessage` | Komunikat wyjątku wewnętrznego. |

## Klasyfikacja błędów

Ta sama klasyfikacja decyduje o statusie HTTP, o komunikacie w `errors` i o poziomie logu.

| Rodzaj | Wyjątki | Komunikat | Log |
|---|---|---|---|
| `Rejected` | `RideryException`, `UserFriendlyException`, `EntityNotFoundException`, SOAP `FaultException`, HTTP 4xx, każdy inny wyjątek rzucony przez kod adaptera TU. | Komunikat wyjątku i wyjątku wewnętrznego. | Information |
| `Unavailable` | Timeout, anulowanie, błąd gniazda lub połączenia, HTTP 5xx, wygenerowany klient (`ApiException`) z kodem 5xx. | „Ubezpieczyciel jest chwilowo niedostępny. Spróbuj ponownie później.” | Warning |
| `Internal` | `NullReferenceException`, `InvalidCastException`, `KeyNotFoundException` i inne błędy programistyczne, także w adapterze; wszystko spoza adapterów. | „Wystąpił nieoczekiwany błąd. Spróbuj ponownie później.” | Error |

Komunikaty `Unavailable` i `Internal` nie ujawniają szczegółów. Pełny wyjątek jest w logach bramki.

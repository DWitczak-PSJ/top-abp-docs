---
sidebar_position: 1
sidebar_label: Przegląd
title: Insurer Gateway
---

# Insurer Gateway

Insurer Gateway to osobna usługa HTTP z integracjami z towarzystwami ubezpieczeniowymi (TU), wydzielonymi z monolitu TopAbp. Liczy oferty, składa wnioski, finalizuje polisy, potwierdza płatności, anuluje polisy i pobiera ich dokumenty. Wywołuje ją backend, nie frontend.

Pola i typy są w dokumencie OpenAPI (`GET /openapi/v1.json`). W środowisku Development jest też Swagger UI pod `/swagger`.

## Architektura

```mermaid
flowchart LR
    B[Backend] -- "X-Api-Key, X-Agent-Id" --> G[Insurer Gateway]
    G -- "SOAP / REST" --> TU[Towarzystwa ubezpieczeniowe]
    G -- "odczyt ustawień TU, danych dostępowych, prezentacji" --> DB[(PostgreSQL monolitu)]
    G -- "zapis komunikacji z TU" --> DB
    G -- "certyfikaty, pliki zgód" --> S[(Azure Blob Storage)]
```

- .NET 10, Minimal API, bez ABP.
- Adaptery TU (`src/Insurers/TopAbp.Insurer.*`) zachowują nazwy folderów i przestrzenie nazw z monolitu.
- Bramka nie ma własnej bazy. Korzysta z bazy monolitu przez rolę z wąskimi uprawnieniami (patrz [Konfiguracja i wdrożenie](./configuration.md#baza-danych)).

## Słownik

| Pojęcie | Znaczenie |
|---|---|
| **Typ polisy** | `vehicle`, `home`, `travel`, `cancel-travel`, `children`, `lease-insurance` w ścieżce. W treści żądania (`policyType`) jako enum: `Vehicle`, `Home`, `Travel`, `CancelTravel`, `Children`, `LeaseInsurance`. |
| **Produkt** (`productId`) | Produkt z `TopInsurerAvailabilities`. Wyznacza, które TU liczą ofertę. |
| **Agent** (`X-Agent-Id`) | Użytkownik, w imieniu którego idzie wywołanie. Bramka pobiera jego loginy agencyjne i zapisuje go jako twórcę komunikacji. |
| **Login agencyjny** | Login, hasło, numer agencji i PESEL agenta u danego TU (`TopUserAgencyLogins`). Niektóre TU bez niego nie liczą. |
| **Ustawienia dostępu TU** | Login, hasło, token, client id i secret TU per segment (`TopInsurerAccessSettings`). Należą do TU, nie do agenta. |
| **Dane dostępowe** | Login agencyjny agenta i ustawienia dostępu TU. Bramka czyta je z bazy przy każdym wywołaniu; nikt ich nie wysyła. |
| **Błąd ridery** (`rideryErrors`) | Błąd biznesowy TU przy kalkulacji, np. „Brak loginu OFWCA”. Wraca jako pozycja w liście kalkulacji, nie jako błąd HTTP. |
| **Komunikacja** | Żądania i odpowiedzi wymienione z TU. Bramka zapisuje je do `TopInsurerCommunications`. |

## Zasady wspólne dla całego API

- **Wszystkie trasy `/api/v1` wymagają `X-Api-Key`.** Klucz ma poziom dostępu `Calculate` (tylko lista TU i kalkulacje) albo `Full` (wszystko). Brak lub nieznany klucz: **401**. Klucz `Calculate` na innej trasie: **403**.
- **`X-Agent-Id`** (uuid) wskazuje agenta, którego loginy agencyjne idą do TU. Jest opcjonalny, ale bez niego żadna operacja nie dostanie loginu agencyjnego, a komunikacja zapisze się bez twórcy. Szczegóły: [Dane dostępowe](#dane-dostępowe).
- **Enumy to stringi**, np. `"Vehicle"`. Klient .NET powinien serializować przez `InsurerGatewayJson.CreateOptions()` z pakietu `InsurerGateway.Contracts`: dodaje konwertery enumów tekstowych TU i modeli polis.
- **Błędy** to `application/problem+json`. Odrzucenie przez TU: **422**, TU niedostępne: **502**. Wnioski i finalizacje zwracają błąd TU ze statusem 200 w `errors`. Szczegóły: [Błędy](./errors.md).
- **Bramka nie zwraca komunikacji z TU w odpowiedzi.** Zapisuje ją w tle do bazy (patrz [Konfiguracja i wdrożenie](./configuration.md#komunikacja-z-tu)).

## Dane dostępowe

Żądania nie zawierają loginów ani haseł. Przed każdym wywołaniem bramka składa dane dostępowe wszystkich TU z bazy monolitu, tak jak robił to monolit:

| Część | Źródło | Kiedy czytane |
|---|---|---|
| Login agencyjny (login, hasło, numer agencji, PESEL agenta) | `TopUserAgencyLogins` agenta z `X-Agent-Id` | Przy każdym wywołaniu. |
| Ustawienia dostępu TU (login, hasło, token, client id, client secret) | `TopInsurerAccessSettings`, wpis dla segmentu typu polisy albo dla `All` | Z pamięci, odświeżane co 5 minut (`Gateway__ReferenceData__CacheDuration`). |

- Hasła są zaszyfrowane w bazie i bramka odszyfrowuje je tym samym kluczem co monolit (`Gateway__AgencyLogins__*`).
- Puste pole w ustawieniach dostępu nie nadpisuje wartości z konfiguracji bramki (`ApiInsurers__*`).
- Zmiana loginu agencyjnego działa od następnego wywołania. Zmiana ustawień dostępu TU: najpóźniej po czasie cache.

## Trasy

| Trasa | Dostęp | Opis |
|---|---|---|
| `GET /api/v1/insurers?policyType=` | Calculate | Lista TU i operacji, które wspierają per typ polisy. |
| `POST /api/v1/{typ}/calculations` | Calculate | Kalkulacja we wszystkich TU dostępnych dla produktu. |
| `POST /api/v1/{typ}/calculations/stream` | Calculate | To samo, wyniki strumieniowane (SSE) w miarę odpowiedzi TU. |
| `POST /api/v1/{typ}/calculations/{insurerName}` | Calculate | Kalkulacja w jednym TU. |
| `POST /api/v1/{typ}/applications` | Full | Wniosek o polisę w `input.insurerName`. |
| `POST /api/v1/policies/finalize` | Full | Finalizacja polisy. |
| `POST /api/v1/policies/confirm-payment` | Full | Potwierdzenie płatności lub raty. |
| `POST /api/v1/policies/cancel` | Full | Anulowanie polisy. |
| `POST /api/v1/policies/export` | Full | Dokumenty polisy z TU (base64). |
| `GET /health` | bez klucza | Liveness. |
| `GET /openapi/v1.json` | bez klucza | Dokument OpenAPI. |

## Gdzie co jest

| Temat | Strona |
|---|---|
| Lista TU, kalkulacje, strumień SSE, loginy agencyjne, kody rabatowe | [Kalkulacje](./calculations.md) |
| Wniosek, finalizacja, płatność, anulowanie, eksport dokumentów | [Wnioski i operacje na polisach](./policies.md) |
| Statusy HTTP, klasyfikacja błędów TU, komunikaty | [Błędy](./errors.md) |
| Klucze API, ustawienia, baza, komunikacja z TU, logi, wdrożenie | [Konfiguracja i wdrożenie](./configuration.md) |
| Dlaczego bramka działa tak, a nie inaczej | [Decyzje techniczne](./decisions.md) |

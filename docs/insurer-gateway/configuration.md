---
sidebar_position: 5
title: Konfiguracja i wdrożenie
---

# Konfiguracja i wdrożenie

Wartości pochodzą ze zmiennych środowiskowych (`__` oddziela sekcje) albo z `appsettings.{Environment}.json`. W repozytorium nie ma sekretów produkcyjnych.

## Klucze API

Każdy system wywołujący bramkę ma własny klucz z nazwą i poziomem dostępu:

```bash
Gateway__ApiKeys__0__Name=backend
Gateway__ApiKeys__0__Key=…
Gateway__ApiKeys__0__Access=Full
Gateway__ApiKeys__1__Name=kalkulator
Gateway__ApiKeys__1__Key=…
Gateway__ApiKeys__1__Access=Calculate
```

| Dostęp | Trasy |
|---|---|
| `Calculate` | `GET /api/v1/insurers` i kalkulacje. |
| `Full` | Wszystkie trasy. |

- `Gateway__ApiKey` to pojedynczy klucz z dostępem `Full` i nazwą `default`, dla prostych wdrożeń. Można go łączyć z listą.
- Bramka nie wystartuje, gdy wpis nie ma nazwy lub klucza, poziom dostępu jest inny niż `Calculate` / `Full`, albo nazwa lub wartość klucza się powtarza.
- Bez żadnego klucza każde wywołanie `/api` dostaje 401.
- Nazwa klucza trafia do logów jako `Client`.

## Ustawienia bramki

| Klucz | Znaczenie |
|---|---|
| `ConnectionStrings__Default` | PostgreSQL monolitu (patrz [Baza danych](#baza-danych)). |
| `Gateway__AgencyLogins__PassPhrase`, `__Salt`, `__InitVector` | **Wymagane.** Klucz szyfrowania haseł loginów agencyjnych i ustawień dostępu TU, te same wartości co w monolicie. Bez nich bramka nie wystartuje. |
| `Gateway__ReferenceData__CacheDuration` | Jak długo trzymać w pamięci ustawienia TU, ustawienia dostępu TU, dostępności produktów i prezentacje. Domyślnie `00:05:00`. |
| `Azure__Storage__ConnectionString` | Blob storage z certyfikatami i plikami zgód. |
| `Azure__Storage__CertificatesContainerName` | Kontener z certyfikatami klienta Generali i Proama. |
| `Azure__Storage__StaticFilesContainerName` | Kontener z plikami zgód. |
| `Azure__Storage__LocalRootPath` | Tylko lokalnie: czytaj bloby z `{ścieżka}/{kontener}/{plik}` zamiast z Azure. |
| `TZ` | Strefa czasowa kontenera, domyślnie `Etc/UTC`, jak w kontenerze monolitu. |

## Ustawienia TU

Te same klucze co w `appsettings.json` monolitu: `ApiInsurers__<TU>__<Klucz>`.

| TU | Klucze |
|---|---|
| Allianz | `WebServiceEndpoint`, `WebServiceEndpointTravel`, `WebServiceEndpointTravelAuth`, `Username`, `Password`, `UsernameTravel`, `PasswordTravel`, `NameTravel`, `AgentRef`, `BranchCode`, `FirstGreenCardNumber`, `LastGreenCardNumber`, `DigitalGreenCard`, `GnInsurerId` |
| Balcia | `Name`, `ApiEndpoint`, `CrmAddressEndpoint`, `Username`, `Password`, `GnInsurerId` |
| Benefia | `WebServiceEndpoint`, `Username`, `Password`, `Encoding`, `GnInsurerId` |
| Colonnade | `NameTravel`, `ApiTravelEndpoint`, `TokenEndpoint`, `ClientId`, `ClientSecret`, `Scope`, `Username`, `GnInsurerId` |
| Compensa | `WebServiceEndpoint`, `WebServiceEndpointTravel`, `WebServiceEndpointInfoExpert`, `WebServiceEndpointNNW`, `TokenEndpoint`, `ClientId`, `ClientSecret`, `Username`, `Password`, `UsernameBasicAuth`, `PasswordBasicAuth`, `UsernameChildren`, `PasswordChildren`, `GnInsurerId` |
| Defend | `Name`, `ApiEndpoint`, `Username`, `Password`, `ClientId`, `SellerNode`, `GnInsurerId` |
| Generali, Proama | `WebServiceEndpoint`, `UserLogin`, `CertificatePath`, `CertificatePassword`, `InsurerPortal`, `GnInsurerId` |
| Ominimo | `Name`, `ApiEndpoint`, `Username`, `Password`, `ClientId`, `ClientSecret`, `GrantType`, `OfwcaKnfNumber`, `GnInsurerId` |
| Pevno | `WebServiceEndpoint`, `Username`, `Password`, `Token`, `UserId`, `ExternalRequestId`, `ExternalSystemId`, `ExternalSystemName`, `GnInsurerId` |
| Trasti | `Name`, `ApiEndpoint`, `ClientId`, `ClientSecret`, `AgentId`, `OfwcaId`, `SubOfwcaId`, `Channel`, `UseTokenExpiredTime`, `GnInsurerId` |
| TUZ (`Tuz`) | `Name`, `NameTravel`, `ApiEndpoint`, `ApiEndpointTravel`, `Username`, `Password`, `OfwcaKnfNumber`, `ContractToolId`, `GnInsurerId` |
| UNIQA (`Uniqa`) | `WebServiceEndpoint`, `WebServiceEndpointTravel`, `WebServiceEndpointChildren`, `Username`, `Password`, `UsernameTravel`, `PasswordTravel`, `NameTravel`, `Token`, `TokenTravel`, `TokenChildren`, `ApiKey`, `KeyValue`, `PartnerType`, `UserId`, `ExternalRequestId`, `ExternalSystemId`, `ExternalSystemName`, `GnInsurerId` |
| Wefox | `Name`, `ApiEndpoint`, `Username`, `Password`, `X-UserNameName`, `X-UserNameValue`, `GnInsurerId` |
| Wiener | `Name`, `WebServiceEndpointCalculate`, `WebServiceEndpointOffer`, `WebServiceEndpointPolicy`, `WebServiceEndpointPrint`, `Username`, `Password`, `Encoding`, `GnInsurerId` |

Pozostałe:

- `ApiClients__EuroTax__Endpoint`, `__Username`, `__Password`: EuroTax.
- `Azure__Storage__StaticFile__Agreements__<plik>`: nazwy plików zgód w kontenerze plików statycznych: `BalciaVehicleAgremeents`, `ColonnadeTravelAgremeents`, `OminimoAgremeents`, `TuzAgremeents`, `TuzTravelAgremeents`, `UniqaChildrenAgremeents`, `WienerAgremeents`.

## Baza danych

Bramka pracuje na bazie monolitu przez rolę `insurer_gateway`. Rolę tworzy skrypt `deploy/sql/gateway-db-user.sql`:

```bash
psql -v gateway_password=... -v database_name=top -f deploy/sql/gateway-db-user.sql
```

| Tabela | Dostęp | Po co |
|---|---|---|
| `EuroTaxs`, `InfoExperts` | odczyt | Słowniki pojazdów dla adapterów. |
| `TopInsurers` | odczyt wybranych kolumn, zapis licznika zielonej karty | Nazwy TU, wymóg loginu agencyjnego (`AgencyLoginInputNames`), numeracja zielonych kart Allianz. |
| `TopInsurerAvailabilities` | odczyt | Które TU liczą dany produkt. |
| `TopUserAgencyLogins` | odczyt | Loginy agencyjne agenta. |
| `TopInsurerAccessSettings` | odczyt | Ustawienia dostępu TU per segment. |
| `TopProductPresentations`, `TopAssistancePresentations` | odczyt | Prezentacje produktów i assistance. |
| `TopInsurerCommunications` | wstawianie | Komunikacja z TU. |

Ustawienia TU, ustawienia dostępu TU, dostępności i prezentacje są w pamięci przez `Gateway__ReferenceData__CacheDuration`. Loginy agencyjne bramka czyta przy każdym wywołaniu.

### Zielone karty

Allianz pobiera numer zielonej karty z puli `FirstGreenCardNumber`–`LastGreenCardNumber`. Ostatni wydany numer jest w `TopInsurers.LastNumberGreenCard`. Po wyczerpaniu puli wniosek kończy się błędem „The range of green card numbers has run out”.

## Komunikacja z TU

- Każde żądanie i odpowiedź adaptera (XML lub JSON) jest przechwytywane z czasem odpowiedzi i endpointem.
- **Numery PESEL są maskowane** (`***********`) w treści i adresie przed zapisem. Maskowany jest każdy ciąg 11 cyfr z poprawną sumą kontrolną i datą.
- Po wywołaniu bramka zapisuje komunikację do `TopInsurerCommunications` w tle, w tym samym formacie co monolit. Twórcą (`CreatorId`) jest agent z `X-Agent-Id`. `UserRequestInformationId` zostaje puste.
- Kolejka mieści 10 000 paczek. Gdy jest pełna, komunikacja jest odrzucana z ostrzeżeniem w logu. Przy zatrzymaniu bramka zapisuje to, co zostało w kolejce.
- Komunikacja TU, którego nie ma w `TopInsurers`, nie jest zapisywana (błąd w logu).

## Logi

- Serilog na konsolę. Development: czytelny tekst. Pozostałe środowiska: JSON (compact).
- Każde żądanie ma linię `{metoda} {ścieżka} responded {status} in {ms} ms` z właściwościami `Client` (nazwa klucza API) i `AgentId`. `/health` loguje na poziomie Debug.
- Poziomy: sekcja `Serilog` w konfiguracji, np. `Serilog__MinimumLevel__Default=Information`.

## Uruchomienie lokalne

```bash
dotnet test
docker compose up --build
```

- Bramka słucha na `http://localhost:5080`, klucz API `dev`.
- Bloby lokalnie: `.local-storage/{kontener}/{plik}`. Certyfikaty Generali i Proama w `.local-storage/certificates`.
- Ustawienia TU: opcjonalny plik `.env`.
- W Development klucze `dev-calculate` (`Calculate`) i `dev-full` (`Full`) są w `appsettings.Development.json`.

## Wdrożenie

`azure-pipelines.yml`:

- **Każdy push i PR na `main`:** restore, build, testy.
- **Push na `main`:** obraz `top-insurer-gateway` do ACR z tagami `BuildId` i `staging`.
- **Tag `contracts-v*`:** pakiety NuGet `InsurerGateway.Contracts` i `TopAbp.Insurer.Models` do feedu Artifacts.

Parametry pipeline'u: `dockerRegistryServiceConnection` (połączenie z ACR) i `nugetFeed` (feed Artifacts).

Obraz: ASP.NET 10, port 8080, użytkownik bez uprawnień roota, `TZ=Etc/UTC`.

## Pakiety NuGet

| Pakiet | Zawartość |
|---|---|
| `InsurerGateway.Contracts` | Typy żądań i odpowiedzi API, nagłówki (`InsurerGatewayHeaders`), ustawienia JSON dla klientów (`InsurerGatewayJson`). |
| `TopAbp.Insurer.Models` | Modele TU: wejścia i wyjścia kalkulacji i wniosków. Zachowuje przestrzenie nazw `TopAbp.Insurer.Core.*` z monolitu, więc klient przechodzi na pakiet bez zmian w kodzie. |

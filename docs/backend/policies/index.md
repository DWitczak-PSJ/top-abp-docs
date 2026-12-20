---
sidebar_position: 1
sidebar_label: Przegląd
title: Moduł Polisy
---

# Moduł Polisy

Centralny rejestr polis: od Wniosku, przez zawarcie i płatności, po wygaśnięcie lub anulowanie. Ta sekcja opisuje, jak frontend korzysta z API i jakie reguły egzekwuje backend.

Pola i typy są w Swaggerze (`/swagger`). Każde pole i każda wartość enuma mają tam krótki opis po polsku.

## Słownik

| Pojęcie | Znaczenie |
|---|---|
| **Wniosek** (`Application`) | Polisa przed zawarciem. W pełni edytowalna. |
| **Polisa zawarta** (`Concluded`) | Ma numer polisy i datę zawarcia. Edycja tylko wybranych pól i korekta z powodem. |
| **Wygasła** (`Expired`) / **Anulowana** (`Cancelled`) | Stany końcowe, tylko do odczytu (poza rejestrowaniem wpłat). |
| **TU** | Towarzystwo ubezpieczeniowe (`insurer`). |
| **Dodający** | Osoba, której KPI liczy się z polisy (`addedByUserId`). Zwykle nie jest to osoba, która kliknęła „Zapisz”. |
| **Opiekun** | Opiekun klienta w chwili utworzenia polisy (`caretakerUserId`). |
| **Wznowienie** (`Renewal`) | Nowa polisa kontynuująca wcześniejszą (`sourcePolicyId`). |
| **Doubezpieczenie** (`AdditionalCoverage`) | Osobna polisa podrzędna do polisy zawartej (`parentPolicyId`), z własną składką i ratami. |
| **Aneks** | Zmiana danych polisy zawartej (pojazd, klient, leasing). Nie tworzy nowej polisy. |
| **Grupa powiązana** | Do 2 polis tego samego pojazdu podpiętych pod polisę główną z OC (`mainPolicyId`). |
| **Zestawienie prowizyjne** | Miesięczny plik od TU, który potwierdza wpłaty rat. |

## Cykl życia polisy

```mermaid
stateDiagram-v2
    state "Wniosek" as Application
    state "Polisa zawarta" as Concluded
    state "Wygasła" as Expired
    state "Anulowana" as Cancelled

    [*] --> Application: utworzenie
    [*] --> Concluded: utworzenie od razu jako zawarta
    Application --> Concluded: conclude
    Application --> Cancelled: cancel
    Concluded --> Cancelled: cancel
    Application --> Expired: po dacie końca (automat)
    Concluded --> Expired: po dacie końca (automat)
```

| Status | Edycja | Dostępne akcje |
|---|---|---|
| Wniosek | pełna (`PUT`) i `details` | zawarcie, anulowanie, powiązania, dokumenty |
| Polisa zawarta | tylko `details` i korekta | anulowanie, powiązania, dokumenty, wpłaty, aneks, doubezpieczenie, sprzedaż pojazdu |
| Wygasła / Anulowana | brak | wpłaty (Księgowość) |

Przejście w Wygasłą wykonuje zadanie systemowe co godzinę. W Czynnościach ma ono `source: "System"`.

## Zasady wspólne dla całego API

- **Enumy to stringi**, np. `"Communication"`, nigdy liczby.
- **Etykiety enumów podaje backend:** `displayName` w katalogu albo klucz lokalizacji `Enum:<Typ>.<Wartość>` (np. `Enum:PolicyCategory.Fleet` → „Komunikacja (UG)”). Nie wpisuj nazw na sztywno w UI.
- **Pola wyliczane są tylko do odczytu.** Dział, segment, opiekun, leasing, Dodający, status płatności i flagi APK ustala backend. Żądania ich nie zawierają.
- **`concurrencyStamp`:** każda zmiana wymaga wartości z ostatniego odczytu. Nieaktualna wartość zwraca **409**: pobierz rekord ponownie i pokaż, że ktoś go zmienił. Odpowiedź po zapisie zawiera nowy stamp, podmień go w formularzu.
- **Widoczność:** każda akcja na polisie wymaga uprawnienia **i** widoczności tej polisy. Polisa niewidoczna dla użytkownika zwraca **404**, tak jak nieistniejąca.
- **Błędy domenowe** mają `error.code` (np. `TopCrmAbp:Policies.DuplicateNumber`) i przetłumaczony `error.message`, który można pokazać bez zmian. `error.data` zawiera szczegóły (np. pole albo dozwolony zakres).
- **Daty:** momenty w czasie to ISO 8601 w UTC. Dni kalendarzowe (`DateOnly`) to `yyyy-MM-dd` i zawsze oznaczają dzień w Polsce.

## Gdzie co jest

| Temat | Strona |
|---|---|
| Formularz, zawarcie, korekta, anulowanie, wznowienia, powiązania | [Tworzenie i edycja](./form.md) |
| Lista, zakładki, filtry, wyszukiwanie | [Lista polis](./list.md) |
| Upload, APK, pobieranie | [Dokumenty](./documents.md) |
| Raty, wpłaty, statusy płatności | [Płatności](./payments.md) |
| Import zestawień TU | [Zestawienia prowizyjne](./commission-reports.md) |
| Aneks, doubezpieczenie, sprzedaż pojazdu | [Akcje na polisie zawartej](./actions.md) |
| Zakładka Czynności | [Czynności](./timeline.md) |
| Uprawnienia i kody błędów | [Uprawnienia i błędy](./reference.md) |
| Dlaczego moduł działa tak, a nie inaczej | [Decyzje biznesowe](./decisions.md) |

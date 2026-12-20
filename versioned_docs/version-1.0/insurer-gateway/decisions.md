---
sidebar_position: 6
title: Decyzje techniczne
---

# Decyzje techniczne

Dlaczego bramka działa tak, a nie inaczej. Przy każdej decyzji: co ustalono, z jakiego powodu (jeśli powód został zapisany) i jak to zrealizowano.

## Wydzielenie z monolitu

### Adaptery TU bez zmian

- **Decyzja:** adaptery TU przeniesiono z monolitu z tymi samymi nazwami folderów i przestrzeniami nazw (`TopAbp.Insurer.*`, `TopAbp.Insurer.Core.*`).
- **Dlaczego:** klient przechodzi na pakiet modeli bez zmian w kodzie, a zmiany adapterów z monolitu dają się przenieść.
- **Realizacja:** bramka to Minimal API bez ABP. Usługi, których adaptery oczekiwały od ABP (loginy agencyjne, pliki, komunikacja, repozytoria), mają w bramce własne implementacje.

### Zachowanie jak w monolicie

- **Decyzja:** wnioski i finalizacje zwracają błąd TU ze statusem 200 w `errors`, a kalkulacje jako pozycję w liście.
- **Dlaczego:** tak obsługiwał je monolit i tego oczekuje kod, który z nich korzysta.
- **Realizacja:** problem details tylko dla płatności, anulowania, eksportu i błędów samego żądania.

## Dane i bezpieczeństwo

### Dane dostępowe tylko z bazy

- **Decyzja:** żadne żądanie nie zawiera loginów ani haseł. Bramka czyta login agencyjny agenta z `X-Agent-Id` (`TopUserAgencyLogins`) i ustawienia dostępu TU (`TopInsurerAccessSettings`) z bazy, przy każdej operacji.
- **Dlaczego:** backend nie przesyła odszyfrowanych haseł przez sieć, wszystkie operacje widzą te same dane, a ustawienia dostępu TU działają tak jak w monolicie, także przy kalkulacji.
- **Realizacja:** ustawienia dostępu należą do TU, więc są w pamięci (odświeżane co `Gateway__ReferenceData__CacheDuration`). Loginy agencyjne są czytane przy każdym wywołaniu. Hasła są odszyfrowywane tym samym algorytmem co w monolicie (AES-256-CBC, klucz PBKDF2); w ustawieniach dostępu zaszyfrowane jest tylko hasło, jak w monolicie. Hasło, którego nie da się odszyfrować, jest używane tak, jak jest zapisane.

### Poziomy dostępu kluczy API

- **Decyzja:** klucz `Calculate` liczy, klucz `Full` może wszystko.
- **Realizacja:** każdy klucz ma nazwę widoczną w logach. Trasa bez jawnego poziomu wymaga `Full`. Klucze są porównywane przez skrót SHA-256 w stałym czasie.

### Maskowanie PESEL w komunikacji

- **Decyzja:** zapisana komunikacja z TU nie zawiera numerów PESEL.
- **Realizacja:** każdy ciąg 11 cyfr z poprawną sumą kontrolną i datą jest zamieniany na `***********` przed zapisem, w treści i w adresie.

### Komunikacja zapisywana w tle

- **Decyzja:** wywołanie nigdy nie czeka na zapis komunikacji, jak w monolicie (`InsurerCommunicationCacheWorker`).
- **Realizacja:** kolejka w pamięci na 10 000 paczek, zapis paczkami w transakcji. Format treści taki sam jak w monolicie, więc wiersze wyglądają tak samo. Przy zatrzymaniu bramka dopisuje to, co zostało w kolejce.

## Błędy

### Klasyfikacja wyjątków TU

- **Decyzja:** błędy dzielą się na odrzucone przez TU, niedostępność TU i błędy wewnętrzne. Użytkownik widzi treść tylko przy odrzuceniu.
- **Realizacja:** klasyfikacja po typie wyjątku i po tym, czy rzucił go kod adaptera (patrz [Błędy](./errors.md#klasyfikacja-błędów)). Niedostępność i błąd wewnętrzny mają stały komunikat po polsku, pełny wyjątek idzie do logów.

---
sidebar_position: 10
title: Decyzje biznesowe
---

# Decyzje biznesowe i ich realizacja

Dlaczego moduł działa tak, a nie inaczej. Przy każdej decyzji: co ustalono, z jakiego powodu (jeśli powód został zapisany) i jak to zrealizowano w backendzie.

## Dane i spójność

### Pola wyliczane nigdy nie przychodzą z frontendu

- **Decyzja:** dział, segment, opiekun, leasing, Dodający, data Wniosku, koniec polisy rocznej, status płatności i flagi APK ustala backend.
- **Dlaczego:** dane, które baza już zna, nie mogą pochodzić z formularza. Stary system przyjmował całe DTO z klienta i dane się rozjeżdżały.
- **Realizacja:** DTO wejściowe nie mają tych pól. `PolicyManager` czyta je z bazy (klient, pojazd, zadanie) przy każdym zapisie.

### Dział, segment i opiekun to stan z dnia utworzenia

- **Decyzja:** polisa zapisuje dział, segment klienta i opiekuna w chwili utworzenia. Późniejsze zmiany u klienta nie zmieniają polisy. Gdy klient nie miał opiekuna, pole zostaje puste i nie jest uzupełniane później.
- **Realizacja:** kopie pól na polisie. Bieżący opiekun klienta i tak widzi polisę, bo widoczność sprawdza też bieżącego opiekuna.

### Status płatności ma jedno źródło: wpłaty

- **Decyzja:** status raty i polisy wynika tylko z zarejestrowanych wpłat. Nie da się go ustawić ręcznie.
- **Dlaczego:** w starym systemie status płatności miał dwa źródła prawdy, które się rozjeżdżały.
- **Realizacja:** po każdej zmianie rat, wpłat lub dokumentów agregat przelicza status płatności, licznik opłaconych rat, najbliższy termin i flagi APK. Te pola są zapisane na polisie, więc lista nie potrzebuje złączeń.

### Kwoty w złotych, co do grosza

- **Decyzja:** składka zawsze w PLN (bez kolumny waluty), maks. 2 miejsca po przecinku. Suma rat musi równać się składce co do grosza.
- **Realizacja:** reguły w `PolicyRules` oraz ograniczenia w bazie (`PremiumAmount > 0`, `0 ≤ PaidAmount ≤ Amount`, liczba rat 1/2/4/12).

### Enumy jako tekst

- **Decyzja:** wszystkie enumy w bazie i API są stringami.
- **Dlaczego:** standard projektu ustalony przy module Pojazdy.

### Daty w UTC, dni w polskiej strefie

- **Decyzja:** momenty w czasie są zapisywane w prawdziwym UTC. Dni kalendarzowe (start, koniec, terminy rat) liczy się w strefie Europe/Warsaw. Koniec ochrony obejmuje cały ostatni dzień (do 23:59:59.999999).
- **Dlaczego:** stary system zapisywał czas warszawski oznaczony jako UTC, co powodowało błędy dat.
- **Realizacja:** czas bieżący tylko z `IClock`, wszystkie reguły dat polis w jednej klasie `IDateHelper`.

## Historia i audyt

### Historia każdego pola, której nie da się zmienić

- **Decyzja:** każda zmiana polisy zapisuje jeden wiersz na każde zmienione pole, z wartością przed i po. Czynności grupują je w operacje.
- **Dlaczego:** priorytetem jest audyt; historia w starym systemie pomijała część pól.
- **Realizacja:** tabela `PolicyChangeLog`, różnice liczone z migawki całej polisy (także rat, zakresów, dokumentów). Wyzwalacz w bazie blokuje UPDATE i DELETE na tej tabeli.

### Nic nie jest usuwane

- **Decyzja:**
  - polis się nie usuwa (nie ma nawet usuwania „miękkiego”)
  - dokumenty są tylko zastępowane lub wycofywane
  - wpłat nie da się edytować ani usuwać
  - TU i partnerzy są tylko dezaktywowani
- **Realizacja:** brak endpointów usuwania. Wpłaty i historia klienta są chronione wyzwalaczem w bazie. Zmiany TU i partnerów zapisuje historia encji ABP, bo zmiana numeru rachunku partnera jest wrażliwa na nadużycia.

### Aneks zostawia ślad na pojeździe i kliencie

- **Decyzja:** zmiana danych przez aneks trafia do historii pojazdu albo klienta, ze źródłem „Aneks do polisy”, oraz do historii polisy.
- **Realizacja:** pojazd zmienia `VehicleManager`, klienta `ClientDataManager` (tylko imię, nazwisko, firma i adres). Nowa tabela `ClientChangeLog` powstała na potrzeby aneksów.

## Proces sprzedaży

### Polisa jest przypięta do zadania

- **Decyzja:** polisa wymaga otwartego zadania tego samego klienta i pasującego typu: Nowa → Nowa sprzedaż, Wznowienie → Wznowienie. Bez zadania polisę doda tylko osoba z uprawnieniem `CreateWithoutTask` (docelowo rola OFWCA B2B).
- **Realizacja:** walidacja w `PolicyManager`, uprawnienie ABP.

### KPI liczy się dla Dodającego

- **Decyzja:** Dodający to `kpiOwnerOverrideId` zadania, a gdy go brak, osoba przypisana do zadania. Bez zadania: zalogowany użytkownik.
- **Realizacja:** Dodający jest wyliczany przy tworzeniu. Faktyczny autor zapisu zostaje osobno (`CreatorId`).

### Dział użytkownika: rozwiązanie tymczasowe

- **Decyzja:** dział, który decyduje o dostępnych kategoriach, pochodzi na razie z ustawienia ABP `TopCrmAbp.Policies.Department` (per użytkownik, domyślnie `NonLife`). Zostanie zastąpiony, gdy biznes ustali docelowe źródło.
- **Realizacja:** interfejs `IPolicyDepartmentResolver`, który można podmienić bez zmian w reszcie modułu. Kategorie sprawdza się według działu **Dodającego**, nie zalogowanego użytkownika.

### Katalog kategorii i zakresów w kodzie

- **Decyzja:** dział → kategoria → zakres → zawód to stała macierz w kodzie, a nie tabela edytowana w panelu. Frontend dostaje ją z `GET /api/app/policy-catalog` i nie powiela reguł.
- **Realizacja:** `PolicyCatalog`, jedno źródło dla walidacji i endpointu. Segment klienta nie ogranicza jeszcze kategorii.

### Numer polisy

- **Decyzja:** numer jest opcjonalny na Wniosku i wymagany od zawarcia. Musi być unikalny w ramach TU, bez względu na spacje i wielkość liter. Doubezpieczenie może mieć numer polisy nadrzędnej.
- **Realizacja:** znormalizowany numer w osobnej kolumnie i unikalny indeks w bazie, który pomija doubezpieczenia.

### Edycja zależy od statusu

- **Decyzja:** Wniosek można zmieniać w całości. Polisa zawarta pozwala zmienić tylko komentarz, nr oferty, partnera i sposób płatności oraz poprawić numer i daty przez korektę z powodem. Wygasła i Anulowana są tylko do odczytu.
- **Realizacja:** osobne endpointy (`PUT`, `details`, `correct`). Korekta jest widoczna w Czynnościach jako `Correction` z powodem.

### Okres ochrony

- **Decyzja:** polisa roczna kończy się dzień przed rocznicą startu i jej końca nie podaje się ręcznie. Polisa krótkoterminowa ma koniec podany ręcznie, krótszy niż rok.
- **Uwaga:** start 29 lutego daje koniec 27 lutego następnego roku. Reguła przeniesiona ze starego systemu.

### Automatyczne wygasanie

- **Decyzja:** Wniosek i polisa zawarta przechodzą w Wygasłą po dacie końca ochrony.
- **Realizacja:** zadanie w tle co godzinę, partiami po 500 polis. Każde wygaśnięcie jest w Czynnościach ze źródłem System.

### Anulowanie

- **Decyzja:** anulować można Wniosek albo polisę zawartą. Wymagany rodzaj powodu (Klient / Towarzystwo / Agent), opis i data skutku w okresie ochrony. Raty bez wpłat z terminem po dacie skutku są anulowane.
- **Realizacja:** czas anulowania ustawia serwer. Raty z jakąkolwiek wpłatą zostają bez zmian.

### Wznowienie

- **Decyzja:** wznowienie wskazuje polisę źródłową: zawartą lub wygasłą, tej samej kategorii, w Komunikacji na ten sam pojazd. Jedna polisa ma najwyżej jedno nieanulowane wznowienie. Ubezpieczający może być inny.
- **Realizacja:** walidacja w `PolicyManager` i unikalny indeks w bazie na polisie źródłowej (bez wznowień anulowanych).

### Polisy powiązane: model gwiazdy

- **Decyzja:** do polisy głównej z OC można podpiąć najwyżej 2 polisy tego samego pojazdu. Bez łańcuchów. Relacja jest widoczna z obu stron.
- **Realizacja:** pole `mainPolicyId`. Szczegóły polisy zwracają całą grupę (`linkedPolicies`).

### Leasing wynika z pojazdu

- **Decyzja:** polisa jest leasingowa, gdy bieżącym właścicielem pojazdu jest leasingodawca. Nie da się tego ustawić ręcznie.
- **Realizacja:** flaga wyliczana przy zapisie i przeliczana przy aneksie zmiany pojazdu oraz wykupie z leasingu.

### APK

- **Decyzja:** APK jest wymagane na każdej polisie poza doubezpieczeniem, które korzysta z APK polisy nadrzędnej.
- **Realizacja:** `requiresApk` i `hasApk` wyliczane z dokumentów, zakładka listy `NoApk`.

## Płatności

### Jeden punkt księgowania wpłat

- **Decyzja:** wpłaty ręczne, z bramki, z API TU i z zestawień przechodzą przez tę samą logikę i te same reguły.
- **Realizacja:** `PolicyPaymentManager`. Wpłata zewnętrzna z identyfikatorem jest idempotentna: powtórzone powiadomienie lub ponowny import niczego nie dubluje (unikalny indeks na źródło + identyfikator).

### Księgowanie musi być niezawodne i logowane

- **Decyzja:** każda zaksięgowana, powtórzona i odrzucona wpłata zostaje w logach.
- **Realizacja:**
  - odrzucona wpłata systemowa jest logowana jako ostrzeżenie: pieniądze wpłynęły, ale nie są zaksięgowane
  - wpłata z Przelewy24, której nie da się zaksięgować (np. rata anulowana), jest potwierdzana bramce i logowana jako błąd do ręcznego zaksięgowania
  - przy synchronizacji z TU każda wpłata ma osobną transakcję, więc błąd jednej nie blokuje pozostałych

### Wpłaty częściowe, bez nadpłat

- **Decyzja:** ratę można płacić w częściach. Wpłata większa niż pozostała kwota raty jest odrzucana.
- **Realizacja:** rata zmienia status na opłacony dopiero po wpłacie całości.

### Ręczna wpłata wymaga dowodu

- **Decyzja:** ręczne oznaczenie wpłaty wymaga notatki i potwierdzenia przelewu (nowy PDF albo istniejący dokument). Jeden przelew może potwierdzać kilka rat.
- **Realizacja:** jedno wywołanie zapisuje plik i wpłatę, więc Księgowości wystarcza uprawnienie `RecordPayments`, bez `ManageDocuments`.

### Kiedy można przyjąć wpłatę

- **Decyzja:** wpłaty przyjmuje polisa zawarta, wygasła i anulowana. Wniosek i rata anulowana nie przyjmują wpłat.

### „Termin minął” to nie Zaległość

- **Decyzja:** „Termin minął” jest liczony przy odczycie i nie jest zapisywany. Zaległość jest zapisywana i ustawia ją **tylko** zatwierdzone zestawienie prowizyjne. Polisa ma status Zaległość, gdy choć jedna jej rata jest zaległa.
- **Dla UI:** „Termin minął” nie oznacza, że klient nie zapłacił. Brak wpłaty potwierdza dopiero zestawienie TU.

### Zestawienia: podgląd przed zmianą danych

- **Decyzja:** import zestawienia ma dwa kroki: podgląd bez skutków, potem zatwierdzenie. Na jedno TU i miesiąc może być jedno zatwierdzone zestawienie. Raty TU z terminem w tym miesiącu, których nie ma w pliku, stają się zaległe.
- **Realizacja:** zatwierdzenie w jednej transakcji, z ponownym dopasowaniem wierszy, bo stan rat mógł się zmienić od podglądu. Plik źródłowy jest przechowywany. Parser jest wybierany według kodu TU.

## Akcje na polisie zawartej

### Doubezpieczenie to osobna polisa

- **Decyzja:** doubezpieczenie jest nową polisą podrzędną z własną składką, ratami, zakresami i dokumentami. Akcja sama tworzy zadanie typu Doubezpieczenie w statusie „Polisa wystawiona”, przypisane do bieżącego użytkownika.
- **Realizacja:** typ `AdditionalCoverage` i `parentPolicyId`. Polisa powstaje od razu jako zawarta, z końcem ochrony polisy nadrzędnej. Partner nie jest kopiowany, a Dodającym jest bieżący użytkownik.

### Aneks nie jest polisą

- **Decyzja:** aneks to zapis przy polisie, nie nowy wiersz polisy. Ma konkretny typ (dane pojazdu, wymiana pojazdu, dane klienta, wykup z leasingu, inny) zamiast dowolnych par pole–wartość.
- **Realizacja:** `PolicyAnnex` z listą propagowanych zmian. Stare wartości zawsze z bazy. Wymiana pojazdu jest zablokowana, gdy polisa należy do grupy powiązanej.

### Sprzedaż pojazdu dotyczy całej grupy

- **Decyzja:**
  - sprzedaż zgłoszona na jednej polisie oznacza wszystkie zawarte polisy z jej grupy powiązanej i ich doubezpieczenia
  - wszystkie bieżące relacje pojazdu kończą się w dniu sprzedaży, nawet jeśli pojazd zostaje bez właściciela
  - otwarte zadania wznowień przechodzą w „Sprzedany pojazd”
- **Realizacja:** jedna transakcja przez `PolicyActionManager`. Brak właściciela wymusi dopiero następna edycja pojazdu. Polisa ze zgłoszoną sprzedażą nie blokuje archiwizacji pojazdu.

## Dostęp i pliki

### Widoczność

- **Decyzja:** zakres „własne” obejmuje polisy, w których użytkownik jest Dodającym, opiekunem z dnia utworzenia, bieżącym opiekunem klienta albo osobą przypisaną do zadania. Każda akcja wymaga uprawnienia i widoczności. Niewidoczna polisa zwraca 404, tak jak nieistniejąca.
- **Realizacja:** ten sam warunek dla listy i dla pojedynczej polisy, liczony w bazie.

### Pliki

- **Decyzja:** dokumenty to tylko PDF do 10 MB, w magazynie Azure Blob.
- **Realizacja:** typ pliku sprawdzany po zawartości, nie po rozszerzeniu. Plik trafia do magazynu przed zapisem w bazie i jest usuwany, gdy transakcja się nie powiedzie.

### Wydajność listy i wyszukiwania

- **Decyzja:** lista nie ładuje pełnych polis, a wyszukiwanie po numerze, kliencie i pojeździe musi być szybkie.
- **Realizacja:** lista czyta tylko potrzebne kolumny (pola płatności są zapisane na polisie). Wyszukiwanie korzysta z indeksów trigramowych PostgreSQL (`pg_trgm`). Na Azure rozszerzenie trzeba raz dopuścić w konfiguracji serwera.

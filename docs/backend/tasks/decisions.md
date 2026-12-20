---
sidebar_position: 10
title: Decyzje biznesowe
---

# Decyzje biznesowe i ich realizacja

Dlaczego moduł działa tak, a nie inaczej. Przy każdej decyzji: co ustalono, z jakiego powodu (jeśli powód został zapisany) i jak to zrealizowano w backendzie.

## Model zadania

### Jeden opiekun klienta

- **Decyzja:** opiekunem jest `Client.OwnerId`, jeden na klienta, bez opiekunów per dział.
- **Realizacja:** zadanie zapamiętuje opiekuna (`caretakerId`). Zmiana opiekuna przenosi otwarte zadania starego opiekuna i odświeża `caretakerId` na pozostałych otwartych. Polisy zachowują opiekuna z dnia utworzenia.

### Zadania nie da się usunąć

- **Decyzja:** zadanie kończy się wyłącznie statusem końcowym. Nie ma endpointu usuwania ani miękkiego usuwania.
- **Dlaczego:** polisy wskazują na zadanie (KPI, widoczność). Usunięte zadanie ukryłoby się za polisą.
- **Realizacja:** uprawnienie `Tasks.Delete` usunięte. Stan zamknięcia (`isClosed`) ustawia tylko agregat, a ograniczenie w bazie pilnuje zgodności ze statusem.

### Status `LeadConverted` zamiast `NewSales`

- **Decyzja:** końcowy status leadu po konwersji to `LeadConverted`.
- **Dlaczego:** stary status nazywał się tak samo jak rodzaj zadania `NewSales`, co myliło UI i raporty.

### Dni w polskiej strefie, momenty w UTC

- **Decyzja:** termin, koniec ochrony i dzień wygaśnięcia to dni kalendarzowe w Polsce; momenty (zmiana statusu, aktywność) w UTC.
- **Realizacja:** jak w module Polisy: czas z `IClock`, dni przez `IDateHelper`.

### Istniejące dane przekonwertowane na miejscu

- **Decyzja:** stare zadania zostają (te same identyfikatory, polisy dalej na nie wskazują). Enumy liczbowe zamieniono na tekst, brakujące pola uzupełniono z polis i historii.
- **Realizacja:** migracja `TasksV5Core` ze skryptem kontrolnym `db/tasks-v5-preflight.sql`, który przed wdrożeniem liczy wiersze nie do przekonwertowania. Zadania sprzed v5 mają `origin: Legacy`.

## Przepływ

### Cofnięcie statusu końcowego bez akceptacji

- **Decyzja:** właściciel cofa sam w ciągu 48 h. Później cofa bezpośrednio menedżer z `Tasks.RevertFinalStatus`, z notatką. Nie ma wniosku o cofnięcie.
- **Realizacja:** reguła okna w domenie (`Tasks.RevertWindowExpired`, 403). Cofnięcie przywraca status sprzed zamknięcia i pominięte przy zamknięciu polisy; właściciel i menedżer dostają powiadomienie.

### Zadanie zamyka się samo po wystawieniu polisy

- **Decyzja:** gdy w zadaniu jest wystawiona polisa i żadna nie czeka, zadanie przechodzi na `PolicyIssued`. Przez 48 h można dopiąć kolejną polisę (np. AC w innym TU).
- **Dlaczego:** agent nie powinien pamiętać o ręcznym zamykaniu, a klient często kupuje OC i AC w różnych TU.
- **Realizacja:** zdarzenie zawarcia polisy obsługiwane w tej samej transakcji. Inny status końcowy pomija oczekujące polisy.

### Co wolno, mówi backend

- **Decyzja:** UI nie liczy uprawnień ani dozwolonych statusów.
- **Realizacja:** szczegóły zadania mają flagi `permissions` i listy statusów, a `GET workflow` zwraca całą macierz przejść.

### Niski priorytet tylko dla cross-sell

- **Decyzja:** ręczne zadania mają priorytet normalny lub wysoki. Niski jest zarezerwowany dla automatycznych leadów cross-sell.
- **Dlaczego:** leady z automatu nie mogą zagłuszać wznowień i pracy bieżącej.

## Automatyzacja

### Zastępstwo przepisuje zadania

- **Decyzja:** w zastępstwie pełnym właścicielem zadań jest zastępca; po zastępstwie wracają do pierwotnego właściciela. KPI: zadanie przejęte w `ClientDecision` liczy się pierwotnemu właścicielowi (reguła B), każde inne zastępcy (reguła A).
- **Realizacja:** przejęcie i zwrot przy starcie i końcu zastępstwa, w paczkach po 500. Zadanie pamięta `originalOwnerId` i zastępstwo.

### Wznowienia według wyprzedzenia per kategoria

- **Decyzja:** wyprzedzenie zależy od kategorii i leasingu (np. komunikacja 30 dni, w leasingu 45, transport 60). Polisy tego samego klienta i pojazdu, kończące się w odstępie max. 1 dnia, trafiają do jednego zadania. Krótkoterminowe domyślnie bez wznowień.
- **Realizacja:** zadanie systemowe co godzinę. Ta sama polisa nie dostanie dwóch zadań, bo pilnuje tego unikalny indeks w bazie, więc ponowne uruchomienie jest bezpieczne.

### Wygasanie po końcu ochrony

- **Decyzja:** zadanie bez decyzji wygasa 7 dni po końcu ochrony; klienci firmowi, grupowe zamknięte i transport po 45 dniach. Menedżer może przedłużyć termin.
- **Realizacja:** konfigurowalne wpisy (kategoria, segment, oba), najbardziej szczegółowy wygrywa.

### Alerty raz na sytuację

- **Decyzja:** alert nie może przychodzić co godzinę.
- **Realizacja:** każdy alert ma klucz (zadanie + sytuacja, np. data ostatniej aktywności). Wysłany klucz jest zapisywany i nie wraca; klucze są czyszczone po 90 dniach.

### Cross-sell sprawdzany w dniu terminu

- **Decyzja:** lead cross-sell powstaje dopiero w dniu terminu, po ponownym sprawdzeniu, czy klient nadal nie ma produktu i go nie zablokował.
- **Dlaczego:** w ciągu 30–60 dni klient często kupuje produkt sam. Lead utworzony od razu byłby nieaktualny.
- **Realizacja:** przy zawarciu powstaje zaplanowany kandydat, a zadanie systemowe co godzinę tworzy lead albo odrzuca kandydata z powodem (produkt posiadany, blokada, istniejący lead, wyłączona reguła). Każdy kandydat w osobnej transakcji, więc błąd jednego nie zatrzymuje reszty.

### Cross-sell na grupach produktów

- **Decyzja:** reguły i blokady dotyczą produktów (komunikacja, mieszkanie, życie, NNW), nie pojedynczych kategorii.
- **Dlaczego:** klient z polisą floty ma „komunikację”, a z polisą grupową na życie ma „życie”. Blokada „nie mam samochodu” ma działać dla obu kategorii komunikacyjnych.

## Powiadomienia

### Powiadomienia w transakcji, SSE po zapisie

- **Decyzja:** powiadomienia w aplikacji, e-mail i push przez SSE (nie SignalR).
- **Realizacja:** wiersze powiadomień i zlecenia e-maili zapisują się w tej samej transakcji co zmiana, więc wycofanie zmiany niczego nie wysyła. Push SSE idzie dopiero po zapisie. Powiadomień wysokiego i krytycznego priorytetu nie można wyłączyć w aplikacji.
- **Ograniczenie:** strumień SSE działa w pamięci jednej instancji API. Przy skalowaniu na kilka instancji potrzebny będzie Redis lub Postgres `LISTEN/NOTIFY` za tym samym interfejsem.

## Eksport

### CSV zamiast Excela

- **Decyzja:** eksport listy do CSV (UTF-8 z BOM, `;`), maks. 10 000 zadań.
- **Dlaczego:** CSV z tymi ustawieniami otwiera się poprawnie w polskim Excelu, a nie wymaga dodatkowej biblioteki. Limit chroni bazę i API przed eksportem całej historii.
- **Realizacja:** te same filtry i widoczność co lista; wartości zaczynające się od `=`, `+`, `-`, `@` są neutralizowane apostrofem (ochrona przed wstrzyknięciem formuł).

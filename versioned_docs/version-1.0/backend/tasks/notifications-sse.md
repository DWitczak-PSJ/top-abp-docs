---
sidebar_position: 7
title: Powiadomienia
---

# Centrum powiadomień i SSE

Powiadomienie zapisuje się w tej samej transakcji co zmiana, która je wywołała. Gdy zmiana się nie powiedzie, nikt nie dostanie powiadomienia ani e-maila. Osoba wykonująca akcję nie dostaje powiadomienia o własnej akcji.

## API

Ścieżki względem `/api/app/notification`.

| Akcja | Endpoint |
|---|---|
| Lista (najnowsze pierwsze) | `GET ?isRead=&category=&priority=&skipCount=&maxResultCount=` (maks. 100) |
| Licznik nieprzeczytanych | `GET /unread-count` → `total` i `byCategory` |
| Oznacz jako przeczytane | `POST /{id}/mark-as-read` |
| Oznacz wszystkie | `POST /mark-all-as-read` (opcjonalnie `category`), zwraca liczbę zmienionych |
| Preferencje | `GET /preferences`, `PUT /preferences` z `items: [{ type, inAppEnabled, emailEnabled }]` |
| Strumień na żywo | `GET /stream` (SSE) |

Pola: `type`, `category` (`Task`, `Renewal`, `Lead`, `Leave`, `Client`, `System`), `priority` (`Normal`, `High`, `Critical`), `title`, `body`, `data` (np. `taskNumber`), `relatedTaskId` (link do zadania), `isRead`. Powiadomienia są usuwane po **30 dniach**.

**Preferencje:** powiadomień o priorytecie `High` i `Critical` nie można wyłączyć w aplikacji (`canDisableInApp = false`; próba zwraca 400 `Notifications.InAppMandatory`), można wyłączyć tylko e-mail. Domyślne ustawienie e-maila zależy od rodzaju.

## Rodzaje związane z zadaniami

| Rodzaj | Kiedy | Do kogo |
|---|---|---|
| `NewTask`, `NewLead` | Utworzenie zadania lub leadu dla kogoś innego. | Właściciel |
| `TaskReassigned` | Przepisanie. | Nowy właściciel |
| `FinalStatusReverted` | Cofnięcie statusu końcowego. | Właściciel, menedżer |
| `LeadConverted`, `LeadIneffective` | Zamknięcie leadu. | Twórca leadu |
| `RenewalLost` | Wznowienie lub sprzedaż zamknięte jako `ClientRejection`, `InsuredByLeasing` lub `NoContact`. | Menedżer |
| `PolicyCancelledOnTask` | Anulowanie polisy z zadania. | Właściciel |
| `TaskExpired` | Automatyczne wygaśnięcie. | Właściciel, menedżer |
| `CaretakerChanged` | Zmiana opiekuna klienta. | Nowy opiekun, menedżer |
| Alerty okresowe | Patrz [Wznowienia i wygasanie](./renewals-and-expiry.md#alerty). | |

## Strumień SSE

`GET /api/app/notification/stream` z nagłówkiem `Authorization: Bearer ...`. Przeglądarkowy `EventSource` nie wysyła nagłówków, więc użyj klienta SSE opartego o `fetch` (np. `@microsoft/fetch-event-source`).

| Zdarzenie | Dane |
|---|---|
| `notification` | Pełne powiadomienie (jak w liście). `id` zdarzenia = id powiadomienia. |
| `unread-count` | `{ total, byCategory }` po połączeniu i po każdej zmianie. |
| komentarz `:` | Heartbeat co 25 s; zignoruj. |

- Po zerwaniu połączenia wyślij nagłówek `Last-Event-ID` z ostatnim odebranym `id`, a serwer dośle pominięte powiadomienia (maks. 50). Serwer podpowiada ponowienie po 5 s (`retry: 5000`).
- Maks. **5** otwartych połączeń na użytkownika. Szóste zwraca **429** `Notifications.StreamLimit`. Używaj jednego połączenia na kartę i zamykaj je przy wylogowaniu.
- Strumień działa na jednej instancji API. Przy kilku instancjach powiadomienia nadal zapisują się w bazie, a licznik z `unread-count` pozostaje poprawny przy odświeżeniu.

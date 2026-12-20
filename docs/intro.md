---
slug: /
sidebar_position: 1
title: Wprowadzenie
---

# Dokumentacja TOP ERP v2

Dokumentacja projektów TOP-Ubezpieczenia ERP v2.

## Backend (TopCrmAbp)

Repozytorium: [grupapsj/top-abp-backend-2.0](https://github.com/grupapsj/top-abp-backend-2.0).

Przewodniki po modułach opisują przepływy, reguły biznesowe, uprawnienia i kody błędów. Szczegóły pól i typów są w Swaggerze API (`/swagger`).

- [Polisy](./backend/policies/index.md): przewodnik dla frontendu i [decyzje biznesowe](./backend/policies/decisions.md)
- [Zadania](./backend/tasks/index.md): przewodnik dla frontendu i [decyzje biznesowe](./backend/tasks/decisions.md)

## Insurer Gateway

Osobna usługa z integracjami z towarzystwami ubezpieczeniowymi: kalkulacje, wnioski, finalizacja, płatności, anulowanie i dokumenty polis. Wywołuje ją backend.

- [Insurer Gateway](./insurer-gateway/index.md): API, błędy, konfiguracja i wdrożenie oraz [decyzje techniczne](./insurer-gateway/decisions.md)

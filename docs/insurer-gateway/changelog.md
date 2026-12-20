---
sidebar_position: 7
title: Lista zmian
---

# Lista zmian

## 1.1 (2026-12-20)

- Dane dostępowe TU tylko z bazy: wnioski, finalizacja, płatności, anulowanie i eksport czytają login agencyjny agenta z `X-Agent-Id`, jak kalkulacje. Pole `credentials` usunięte z żądań.
- Wszystkie operacje, także kalkulacje, stosują ustawienia dostępu TU z `TopInsurerAccessSettings`.

## 1.0 (2026-12-20)

- Dokumentacja Insurer Gateway: API v1 z trasami per typ polisy, strumieniem kalkulacji, kluczami API z poziomem dostępu i zapisem komunikacji z TU do bazy.

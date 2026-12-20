---
sidebar_position: 4
title: Dokumenty
---

# Dokumenty

- Tylko PDF, maks. **10 MB**. Backend sprawdza zawartość pliku, nie rozszerzenie.
- Dodawanie i wycofywanie działa dla Wniosku i polisy zawartej.
- Dokumentów się nie usuwa: można je zastąpić nową wersją albo wycofać. Wycofane zostają w historii i da się je pobrać.

## Endpointy

| Endpoint | Uprawnienie | Działanie |
|---|---|---|
| `GET /api/app/policy/{policyId}/documents` | `Policies` | Lista od najnowszych, z wycofanymi (`isSuperseded`), oraz `hasApk` i `requiresApk`. |
| `POST /api/app/policy/{policyId}/documents` | `Policies.ManageDocuments` | Upload. `multipart/form-data`: `type`, `file`, opcjonalnie `replacesDocumentId`. |
| `POST /api/app/policy/{policyId}/documents/{documentId}/supersede` | `Policies.ManageDocuments` | Wycofanie bez następcy, opcjonalnie `{ "reason": "..." }`. |
| `GET /api/app/policy/{policyId}/documents/{documentId}/download` | `Policies` | Pobranie (`attachment`). |
| `GET /api/app/policy/{policyId}/documents/{documentId}/preview` | `Policies` | Podgląd (`inline`), np. w `<iframe>`. |
| `POST /api/app/policy/documents/download` | `Policies.Export` | ZIP z wielu polis, opis niżej. |

Typy (`type`): `PolicyPdf`, `Apk`, `Annex`, `PurchaseInvoice`, `BuyoutInvoice`, `Valuation`, `VehicleSale`, `PaymentConfirmation`.

## Nowa wersja dokumentu

Wyślij `replacesDocumentId` z id aktualnego dokumentu **tego samego typu**. Stary dokument dostaje `isSuperseded: true`.

## Odpowiedź po zmianie

Upload i wycofanie zwracają cały stan zakładki, w tym nowy `concurrencyStamp` polisy. Podmień go w formularzu polisy, inaczej kolejny zapis polisy zwróci 409.

## APK

- APK jest wymagane na każdej polisie poza doubezpieczeniem (`requiresApk`). Doubezpieczenie korzysta z APK polisy nadrzędnej.
- `hasApk` jest `true`, dopóki istnieje niewycofany dokument `Apk`.
- Przycisk „Prześlij podpisany APK” wysyła `type: "Apk"`, a gdy APK już jest, także `replacesDocumentId`.

## Pobieranie zbiorcze („Pobierz dokumenty”)

`POST /api/app/policy/documents/download`, body `{ "policyIds": [...], "types": ["Apk"] }`:
- Puste `types` oznacza wszystkie typy.
- Maksymalnie 100 polis naraz.
- ZIP zawiera folder na polisę (numer polisy, a gdy go brak, id) z aktualnymi dokumentami.
- Polisa niewidoczna dla użytkownika daje 404 dla całego żądania.

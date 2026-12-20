---
sidebar_position: 8
title: Cross-sell
---

# Cross-sell

Po zawarciu polisy system sprawdza, jakich produktów klient nie ma, i po ustalonym czasie tworzy lead do opiekuna.

## Produkty

Cross-sell działa na grupach produktów (`CrossSellProduct`), nie na pojedynczych kategoriach:

| Produkt | Kategorie polis, które go „zamykają” | Kategoria i dział leadu |
|---|---|---|
| `Motor` | `Communication`, `Fleet` | `Communication`, Majątek (indywidualny lub korporacje wg segmentu klienta) |
| `Home` | `Property` | `Property`, Majątek |
| `Life` | `LifeIndividual`, `LifeGroupOpen`, `LifeGroupClosed` | `LifeIndividual`, Życie |
| `PersonalAccident` | `Personal` | `Personal`, Życie |

Klient **ma** produkt, gdy jest ubezpieczającym lub ubezpieczonym na polisie zawartej, której ochrona jeszcze trwa.

## Reguły

Domyślne reguły (wszystkie z priorytetem niskim, żeby leady nie zagłuszały wznowień):

| Zawarta polisa | Brakujący produkt | Lead po |
|---|---|---|
| Komunikacja | Mieszkanie / dom | 30 dniach |
| Komunikacja | Życie | 60 dniach |
| Mieszkanie / dom | Komunikacja | 30 dniach |
| Mieszkanie / dom | Życie | 30 dniach |
| Turystyczne | Komunikacja | 30 dniach |
| Turystyczne | Mieszkanie / dom | 60 dniach |

## Jak powstaje lead

1. **Zawarcie polisy** (także wznowienia, bez doubezpieczeń): dla każdego brakującego produktu, który klient nie ma zablokowanego, system planuje lead na dzień zawarcia + opóźnienie z reguły. Gdy kilka reguł wskazuje ten sam produkt, wygrywa najkrótsze opóźnienie. Kolejna polisa nie tworzy duplikatu, może tylko przyspieszyć termin.
2. **W dniu terminu** (sprawdzane co godzinę) system ponownie sprawdza sytuację. Lead nie powstaje, gdy reguła została wyłączona, klient ma już produkt, klient go zablokował albo ma już otwarty lead cross-sell na ten produkt.
3. **Lead:** rodzaj `Lead`, `origin: CrossSell`, `crossSellProduct`, priorytet z reguły, termin = dziś, właściciel = opiekun klienta (nieaktywny opiekun: jego menedżer i `hasNoCaretaker`; aktywne zastępstwo: zastępca). Bez nikogo do przypisania system ponawia próbę przy kolejnym uruchomieniu.

Leady cross-sell są na zakładce `CrossSell` (nie na `Leads`). Obsługuje się je jak zwykłe [leady](./leads.md).

## Blokady klienta

| Typ | Znaczenie |
|---|---|
| `NotOwned` | Klient nie posiada przedmiotu ubezpieczenia (np. nie ma samochodu). |
| `NotInterested` | Klient nie jest zainteresowany. |
| `Paused12Months` | Wstrzymane na 12 miesięcy (`expiresAt`); potem produkt znów może wygenerować lead. |

Jedna blokada na klienta i produkt; ustawienie nowej zastępuje poprzednią. Każda zmiana trafia do historii klienta z polem `CrossSellOptOut.<Produkt>`. Ponowne ustawienie tej samej blokady niczego nie zapisuje.

**Na leadzie** (`canOptOutCrossSell`): `POST /api/app/tasks/{id}/opt-out-cross-sell` z `type`, opcjonalnym `reason` i `concurrencyStamp` leadu. Ustawia blokadę i zamyka lead jako `Ineffective` (notatka = powód albo opis blokady). Wymaga `Tasks.ChangeStatus` i `Clients.ManageCrossSellOptOut`. Na zadaniu, które nie jest otwartym leadem cross-sell: 409 `Tasks.NotCrossSell`.

**Na kliencie** (zakładka klienta, wymaga widoczności klienta):

| Akcja | Endpoint | Uprawnienie |
|---|---|---|
| Lista (z `isActive`) | `GET /api/app/client-cross-sell-opt-out?clientId=` | `Clients` |
| Ustawienie | `POST /api/app/client-cross-sell-opt-out/set/{clientId}?product=` z `type`, `reason` | `Clients.ManageCrossSellOptOut` |
| Usunięcie | `DELETE /api/app/client-cross-sell-opt-out?clientId=&product=` | `Clients.ManageCrossSellOptOut` |

Usunięcie nieistniejącej blokady: 404 `Clients.CrossSellOptOutNotFound`.

## Ustawienia reguł

`Tasks.ManageSettings`. Ścieżki względem `/api/app/tasks/settings`: `GET /cross-sell-rules`, `POST /cross-sell-rules`, `PUT /cross-sell-rules/{id}`.

- Opóźnienie 1–365 dni, priorytet `Low` lub `Normal`, opis do 1000 znaków.
- Polisa wyzwalająca nie może należeć do brakującego produktu (np. komunikacja → komunikacja): 400 `Tasks.CrossSellRuleInvalid`.
- Jedna reguła na parę kategoria + produkt: 409 `Tasks.CrossSellRuleExists`. Reguły się nie usuwa, tylko wyłącza (`isActive: false`). Zaplanowane leady z wyłączonej reguły nie powstaną.

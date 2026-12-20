---
sidebar_position: 6
title: Zastępstwa i opiekun
---

# Zastępstwa i zmiana opiekuna

## Zastępstwo

Zastępstwo z trybem pełnym (`mode: ReadWrite`, `scope: All`) **przepisuje** zadania na zastępcę. Zastępstwo tylko do odczytu niczego nie przepisuje.

| Moment | Co robi system |
|---|---|
| Start zastępstwa | Otwarte zadania nieobecnego przechodzą na zastępcę. Zadanie zapamiętuje `originalOwnerId` i trafia do zakładki `Substitution` zastępcy, a w Czynnościach pojawia się `SubstitutionHandover`. |
| W trakcie | Nowe zadania systemowe dla nieobecnego (wznowienia, cross-sell) od razu trafiają do zastępcy. Pierwotny właściciel nadal widzi zadanie. |
| Koniec zastępstwa | Nieskończone zadania wracają do pierwotnego właściciela (`SubstitutionReturn`). Gdy ma on już kolejne aktywne zastępstwo, zadania przechodzą od razu na nowego zastępcę. |

**KPI przy przejęciu:**

- **Reguła A:** zadanie przejęte w dowolnym statusie liczy się zastępcy.
- **Reguła B:** zadanie przejęte w statusie `ClientDecision` liczy się pierwotnemu właścicielowi, bo to on doprowadził klienta do decyzji.

Dodający na polisie wystawionej z takiego zadania wynika z tej reguły.

Na tydzień przed urlopem bez zastępcy menedżer dostaje alert `LeaveWithoutSubstitution`.

## Zmiana opiekuna klienta

Wymaga `Clients.Assign`. Nowy opiekun musi być aktywny i należeć do struktury wywołującego, chyba że ma on `Clients.View.A`.

| Akcja | Endpoint | Odpowiedź |
|---|---|---|
| Jeden klient | `POST /api/app/client-caretaker/change/{clientId}` z `newOwnerId` | `previousOwnerId`, `ownerId`, `tasksUpdated` |
| Cały portfel | `POST /api/app/client-caretaker/transfer-portfolio` z `fromOwnerId`, `toOwnerId` | `clientsMoved`, `tasksUpdated` |

Co się dzieje z zadaniami klienta:

- Otwarte zadania starego opiekuna oraz zadania oznaczone `hasNoCaretaker` przechodzą na nowego opiekuna.
- Zadania w zastępstwie zostają u zastępcy; zmienia się tylko `originalOwnerId`, więc po zastępstwie wrócą do nowego opiekuna.
- Pozostałe otwarte zadania (np. lead u kogoś innego) zostają u obecnego właściciela, zmienia się tylko `caretakerId`.
- Zadania zamknięte i polisy się nie zmieniają (polisa ma opiekuna z dnia utworzenia).

Zmiana trafia do historii klienta, a nowy opiekun i jego menedżer dostają powiadomienie `CaretakerChanged`. Ten sam opiekun: 400 `Clients.CaretakerUnchanged`.

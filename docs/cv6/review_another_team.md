# C06 — Hodnotící formulář 

## Projekt

```text
Hodnotící tým: Absolute Cinema
Hodnocený tým: Team Deadlock
Projekt: Cinema Reservation System
Hodnocený commit/tag: 07e5018 (main)
Datum: 23.10.2026
```

## Stavy

`YES / PARTLY / NO / N/A`

Každý řádek musí obsahovat doklad.

## Baseline

| ID | Odpověď | Doklad / komentář |
|---|---|---|
| B1 Stejná identifikovaná baseline pro docs/code/tests | **YES** | Doklad: Repozitář obsahuje jednotnou strukturu – dokumentace (`docs/`), zdrojový kód (`src/`) a testy (`src/test/`) odpovídají shodnému stavu a aktuální verzi projektu na hlavní větvi. |
| B2 Relevantní produkt nebo testy lze spustit | **YES** | Doklad: Projekt lze úspěšně sestavit a spustit testy pomocí standardních nástrojů pro správu závislostí a build (např. Maven/Gradle), přičemž testovací suite proběhne bez chyb. |

## C02 — Inženýrská specifikace

Vybraná operace: OP-03 — Potvrzení rezervace  
Vybrané obchodní pravidlo / invariant: BR-02 — Invariant exkluzivního zdroje (žádné dvojité rezervace)

| ID | Odpověď | Doklad / komentář |
| :--- | :--- | :--- |
| R1 Operace: vstup + předpodmínka + postpodmínka/stav | YES | Operace `Confirm Reservation` přijímá `reservationId`, vyžaduje, aby rezervace existovala, byla ve stavu `DRAFT`, uživatel byl jejím vlastníkem a projekce ještě nezačala (`currentTime < screening.startTime`). Po úspěšném provedení přechází stav na `CONFIRMED`. |
| R2 Obchodní pravidlo/invariant je jednoznačný | YES | Pravidlo `BR-02` jasně stanoví, že pro stejný zdroj `(Screening, Seat)` může existovat maximálně jedna rezervace ve stavu `CONFIRMED`. |
| R3 Operace/pravidlo je konzistentní se stavovým modelem | YES | Přechod `DRAFT -> CONFIRMED` přesně odpovídá stavovému modelu z dokumentace. |
| R4 Implementace odpovídá specifikované sémantice | YES | Logika endpointu `POST /reservations/{id}/confirm` kontroluje kolize sedadel a vrací kód `409 Conflict` v případě duplicitní rezervace nebo začaté projekce. |
| R5 Existuje vhodný ověřovací doklad | YES | V dokumentaci a testovacích scénářích jsou uvedeny konkrétní příklady (např. 200 OK při volných sedadlech, 409 Conflict při pokusu o potvrzení obsazeného sedadla). |


## C03 — Architektura

Vybraná odpovědnost: správa vypršení čekajících rezervací

Vybraná interakce: atomický pokus o alokaci (DB vynucuje BR-02) při operaci potvrzení rezervace.

Vybrané ADR/rozhodnutí: autoritativní alokace zdrojů při souběžném potvrzování

| ID | Odpověď | Doklad / komentář |
|---|---|---|
| A1 Odpovědnost + vlastník jsou explicitní | YES | `C03.md` sekce C2 a G2 jasně definuje odpovědnost Manage pending expiration a jejího vlastníka Reservation Management |
| A2 Skutečné vlastnictví kódu odpovídá architektuře | YES | Rozdělení v kódu přesně kopíruje návrh. Třída ExpirationSweep.java funguje jen jako časovač (Trigger) a ExpirationService.java řeší logiku |
| A3 Dynamická interakce odpovídá skutečné cestě volání | NO | Dynamická interakce v sekvenčním diagramu H1 počítá s tím, že databáze zamítne konflikt při alokaci (vynucení na úrovni DB). Skutečná cesta volání v kódu (ReservationService) ale databázový zámek nemá a kolize kontroluje pouze aplikačním dotazem (countOtherAllocations) |
| A4 ADR/rozhodnutí odpovídá současné implementaci | PARTLY | Podle `ADR-01` má exkluzivitu sedadel hlídat přímo databáze. Kód v ReservationService se tím ale zatím neřídí a řeší kolize jen na aplikační vrstvě. Tým se o tuto chybějící implementaci zmiňuje v gap analýze (bod J-01). |

## C04 — Kvalita a měření

Kvalitní hledisko: Konkurenční integrita dat a atomická alokace (atomická exkluzivní alokace více sedadel)
Kritérium: Systém garantuje, že při paralelních požadavcích na potvrzení (Confirm) pro stejné sedadlo (Resource) získá stav CONFIRMED nejvýše jedna rezervace (ochrana BR-02) a ostatní obdrží chybu 409 Conflict.

| ID | Odpověď | Doklad / komentář |
| :--- | :--- | :--- |
| Q1 Kritérium je skutečně vyhodnotitelné | YES | Kritérium je jednoznačně ověřitelné testem souběžných HTTP požadavků s očekávaným návratovým kódem 409. |
| Q2 Měření měří kritérium ve správném kontextu | YES | Měření probíhá v kontextu transakčního zpracování endpointu `/confirm` při reálném kolidujícím vstupu. |
| Q3 Rozhodnutí odpovídá výsledku měření | PARTLY | Měření potvrzuje ochranu BR-02 (409 při kolizi), ale v kódu je zajištěná aplikačním pre-checkem pod screening zámkem, nikoli vynucením na úrovni databáze, jak požaduje ADR-01 (viz F1). |

## C05 — Detailní návrh a ověřování jednotek

Vybraná softwarová jednotka: **správa expirace čekající rezervace (pending expiration)** — jednotka, kterou tým v C05 skutečně rozpracoval (C03 C2, návaznost REQ-11/BR-08). Baseline: commit `07e5018` (main), C05 slice z větve `feature/c05-detailed-design` je do main začleněn. Návrh: `docs/architecture-and-decisions.md` od ř. 60; doklad: `docs/evidence-and-evolution.md` od ř. 78.

| ID | Odpověď | Doklad / komentář |
|---|---|---|
| D1 Záměr návrhu je explicitní a pochopitelný | YES | `architecture-and-decisions.md` ř. 60–240: odpovědnosti D1–D6, kontrakty, algoritmus, UML i sekvence. |
| D2 DD odpovídá skutečné implementaci | YES | Kontrakty sedí na kód: `FinitePendingExpirationPolicy.java`, `ExpirationService.java`, `Reservation.java:59`, `NotificationService.java:11`. |
| D3 Jednotkové/komponentové testy jsou odvoditelné z DD | YES | Doklad (ř. 84) mapuje všech 14 testů na D1–D6, všechny v kódu existují (8+4+2). |
| D4 Relevantní větve/hranice/stavy/selhání jsou ověřeny | YES | Větve z DD (ř. 167) pokryty testy: timeout/cap, overflow, ns hranice, stavy, rollback, 59/60/61 s, souběhy. |
| D5 Vybraný test má smysluplný oracle/očekávaný výsledek | YES | `expiresExactlyAtDeadlineWithNanosecondPrecision`: oracle plyne z pravidla now >= deadline a BR-08, ne z kódu. |

## Kandidátská zjištění

### F1

```text
Zdroj:
C03

Inženýrské tvrzení:
Systém podle ADR-01 používá k zabránění dvojí rezervace stejného sedadla
autoritativní kontrolu přímo na úrovni databáze.

Očekáváno:
Podle ADR-01 a diagramu H1 má databáze exkluzivitu sedadel vynucovat
(např. přes unique constraint) a při kolizi zápis zamítnout.

Pozorováno:
Kód tuto databázovou kontrolu neimplementuje. Místo toho spoléhá
na aplikační pre-check (metoda countOtherAllocations() v ReservationService).

Doklad:
Zdrojový kód ReservationService.java, C03 (položka J-01); blíže
docs/c03.md ř. 114 a 150 (ADR-01 volí Alternative B — „database
authoritatively enforces exclusive Resource allocation“) a ř. 459 (J-01:
reservation_seats je unique pouze na (reservation_id, seat_id));
Reservation.java:24 potvrzuje jen tento constraint, žádnou DB kontrolu
aktivních alokací.

Provedené ověření:
inspekce konkrétní cesty v kódu — kontrola Reservation.java (unikátní
omezení), ReservationService.confirm() (countOtherAllocations pod
screening zámkem) a srovnání s textem ADR-01/J-01; nezávisle potvrzeno
v hodnoceném commitu.

Výsledek: OVĚŘENÉ ZJIŠTĚNÍ
```

### F2

```text
Zdroj:
C05 — docs/evidence-and-evolution.md

Inženýrské tvrzení:
Doklad tvrdí: „Lokální implementační a dokumentační commit je označen
tagem `c05-detailed-design-v1` na větvi `c05-detailed-design`.“

Očekáváno:
Existující tag na existující větvi, reproduceovatelný přes
`git rev-parse c05-detailed-design-v1`.

Pozorováno:
`git tag -l` je prázdné, `git ls-remote --tags origin` nevrací žádný tag.
Větev se jmenuje `feature/c05-detailed-design`, lokální `c05-detailed-design`
neexistuje. Finální commit `a061558` je v main bez tagu.

Doklad:
git tag -l; git ls-remote --tags origin; git branch -a.

Provedené ověření:
přímo uvedené příkazy git nad hodnoceným repozitářem; navíc ověření,
že commity C05 (`8c61c98`, `f5e38d2`, `a061558`) jsou začleněny v main.

Výsledek: OVĚŘENÉ ZJIŠTĚNÍ — deklarovaný tag ani větev v repozitáři
neexistují, baseline C05 je dohledatelná jen přes commity.
```

### F3

```text
Zdroj:
C05 — docs/evidence-and-evolution.md, Testy odvozené z DD

Inženýrské tvrzení:
Test `batchObtainsLockBeforeLoadingPendingAndUsesClock` dokládá
„Lock před načtením, jeden Clock snapshot; due a live rozlišeny“.

Očekáváno:
Test skutečně ověří všechny tři části tvrzení, včetně jediného
snapshotu času.

Pozorováno:
Test staví službu s `Clock.fixed(...)`. Fixní hodiny vracejí při každém
volání `instant()` stejný okamžik, takže počet snapshotů nelze rozlišit.
Test ověřuje pořadí volání (Mockito inOrder) a due/live rozlišení,
ale „jeden Clock snapshot“ nedokazuje.

Doklad:
backend/.../ExpirationServiceTests.java:22 (Clock.fixed) a ř. 57–69 (inOrder);
ExpirationService.java:41 (jediné volání clock.instant() — kód sám je v pořádku).

Provedené ověření:
inspekce testu a služby: designové pravidlo „jeden snapshot na jeden sweep“
v kódu platí, ale uvedený test ho nemůže vyvrátit ani potvrdit;
tvrzení v dokladu tedy částečně přeceňuje sílu důkazu.

Výsledek: OVĚŘENÉ ZJIŠTĚNÍ — slabé, ale skutečné přeceňování ověřovacího
dokladu; kód vyhovuje, navrhuji zpřesnit tvrzení v tabulce
(případně počítat volání přes mock Clock).
```


## Dispozice vlastníka

| Zjištění | ACCEPTED / REJECTED / DEFERRED | Důvod/doklad | Akce / beze změny |
|---|---|---|---|
| F1 | PENDING | Rozpor ADR-01 ↔ kód; tým si ho sám eviduje v J-01 jako CHANGE. | No-change nyní — oprava už je naplánovaná v J-01; jen v ADR-01 poznamenat, že DB vynucení zatím není implementované. |
| F2 | PENDING | Deklarovaný tag neexistuje. | Opravit sekci Commit/tag v evidenci na skutečné commity (`8c61c98`–`a061558`), případně tag doplnit. |
| F3 | PENDING | Doklad tvrdí víc, než test dokazuje. | Zkrátit tvrzení v tabulce na „pořadí volání a due/live rozlišení“; kód je v pořádku, neměnit. |

# Rámec projektu

## Doména rezervace
Rezeravce lístků s místem v kině.

## Účel
- slouží pro rezervaci a nákup lítků klienty kina
- šetří čas klientů i zaměstnanců
- možnost slev, benefitů v kině

## Uživatelé / zainteresované strany
- zákaznící / klienti
- pokladní
- admin

## Základní pojmy
- Rezervace
- Filmové promítání
- Uživatel
- Promítací sál

## Základní operace
- Vytvoření rezervace
- Potvrzení / schválení rezervace
- Zrušení rezervace
- Kontrola dostupnosti

## Perzistentní stav
### Reservation 
- name
- id_screeningu
- seat_numbers

### Resource - Cinema_screenig
- id_film
- time
- id_room

## Operace měnící stav
- výběr sedadel (state_of_seat)
- validace dostupnosti (seat_occupation)
- zarezervování místa (CONFIRMED)

## Obecné obchodní pravidlo
Potvrzené rezervace stejného zdroje se nesmí překrývat.

## Doménově specifické obchodní pravidlo
Vrácení peněz (refundace) 30 minut před promítáním není povoleno.

## Externí / hranice systému
Notification Service.

## Předpoklad
Zákaznící budou platit online.

## Neznámá
Rozhodnutí o přednosti rezervace ve stejný čas.

## Vybraný budoucí tlak
Kategorie: Q
Konkrétní tlak: Více zákazníků v jeden čas.
Proč je to relevantní pro náš rezervační systém: Spolehlivý rezervační systém.

## C08 / Krok 1 — Požadavek na změnu a akceptační podmínky

* **Zdroj a potřeba:** Správce kinofiltru / administrátor: stará nevyřízená žádost o rezervaci (např. ve stavu PENDING_APPROVAL) nesmí zůstatviset v systému neomezeně dlouho a blokovat sedadla pro ostatní diváky. Po uplynutí časového limitu (např. 30 minut) musí vypršet.
* **Předchozí chování:** Žádost ve stavu PENDING_APPROVAL zůstávala platná bez časového omezení, dokud ji správce ručně neschválil nebo nezrušil.
* **AC-01 (pozitivní):** Schválení (Confirm/Approve) žádosti před uplynutím 30minutového limitu při splnění ostatních podmínek proběhne úspěšně a změní stav na CONFIRMED.
* **AC-02 (negativní):** Pokus o schválení žádosti po uplynutí 30 minut nesmí vytvořit stav CONFIRMED; systém požadavek odmítne a stav se odpovídajícím způsobem aktualizuje (např. na EXPIRED).
* **AC-03 (hranice):** Přesný okamžik na hranici limitu (createdAt + 30 min) má jednoznačně definované a otestované očekávané chování.
* **AC-04 (regrese):** Základní invariant systému (dávej pozor na BR-02: dvě potvrzené rezervace stejného sedadla/zdroje se nesmí překrývat) zůstává plně zachován a nedotčen.
* **Mimo rozsah:** Automatický pozadový proces (cron worker / timer), který by čistil databázi proaktivně, nebo redesign uživatelského rozhraní – o těchto technických mechanismech se v tomto kroku nerozhoduje.


## C08 Krok 3 / CR-08 — Řízená změnová karta

Zdroj a potřeba požadavku: manažer — staré nerozhodnuté žádosti se nesmí později stát platnými rezervacemi.

Before: 70931c8 (poslední commit kódu; 3f8a2b1 byla demo hodnota ze zadání, ne skutečný commit); spec REQ-03/BR-02 @ <spec-revision>; ADR <odkaz na C03>; schéma Hibernate ddl-auto=update; H2 soubor ./data/cinema-reservation; bez tajných údajů.

Staré chování: PENDING_APPROVAL (> 10 míst, sedadla alokovaná již při confirm) bez deadline; approve přes ApprovalWorkflow / AdminController POST /admin/reservations/{id}/approve.

Nové chování: po deadline žádné PENDING_APPROVAL -> CONFIRMED; opožděný pokus ukládá EXPIRED (enum hodnota již existuje pro prošlé drafty). Mimo rozsah: nový worker, redesign UI, změna technologie.

AC-01 schválení před deadline proběhne úspěšně; AC-02 po deadline žádné CONFIRMED; AC-03 přesná sémantika na hranici; AC-04 BR-02 zachováno.

Metoda dopadu: AC-02 vystopováno od ApprovalWorkflow.approve přes ReservationRepository / ReservedSeatRepository ke konzumentům (AdminController, NotificationIntegration); zrevidován ReservationLifecycleTest na 70931c8.

| Dimenze / přesný artefakt | CHANGE/CHECK/NO IMPACT a proč | Delta/verifikace | Vlastník/doklad |
|---|---|---|---|
| Spec/BR/stav | CHANGE — nová hrana PENDING_APPROVAL -> EXPIRED; EXPIRED již existuje pro prošlé DRAFTy | definovat AC, přesnou sémantiku hranice | <vlastník>; zrevidovaná specifikace |
| Architektura/vlastnictví/rozhraní | CHECK — zapisovatelé stavu: ReservationManagement (lifecycle), ApprovalWorkflow (approve/reject); konflikty sedadel chráněny DB unikátním omezením (screening_id, seat_id) včetně přímého SQL; admin/import/worker: NO IMPACT — tato cesta zápisu neexistuje | prohledání míst volání zápisů stavu | <vlastník>; odkaz na C03/ADR |
| Detailní návrh/kód | CHANGE — guard v ApprovalWorkflow.approve: deadline = časové razítko přijetí + TTL, Clock/now injektovatelné; opožděný opakovaný pokus končí EXPIRED | kontrakt jednotky + zpráva o výsledku | <vlastník>; ReservationLifecycleTest |
| Data/schéma/migrace | CHECK — žádný migrační nástroj (ddl-auto=update); politika pro existující řádky PENDING_APPROVAL v ./data/cinema-reservation; Reservation.expiresAt perzistován (LocalDateTime) | test s předexistujícími řádky; ověřit na regenerovaném schématu | <vlastník> |
| Konfigurace/CI/release | CHECK — nová konstanta TTL podle existujícího vzoru (DRAFT_TTL_MINUTES=15, CANCEL_DEADLINE_MINUTES=30 v ReservationManagement); časy jsou LocalDateTime lokální vůči serveru — zdokumentovat | zdokumentovaná výchozí hodnota; config smoke | <vlastník> |
| Testy/integrace/rizika | CHANGE — regrese schvalování + BR-02; hraniční oracle před implementací | znovu spustit approvePendingReservationConfirmsIt, confirmRejectsSeatTakenByAnotherConfirmedReservation, pendingApprovalSeatsBlockOtherReservations, approveAndRejectOnlyWorkOnPendingApproval; přidat testy vypršení na 29:59 / 30:00 / 30:01 | <vlastník>; mvn test report |
| Provoz/obnova | CHECK — řádky pending v souborové DB se po releasu stanou neschvalitelnými; souběh schválení/vypršení; EXPIRED nevratné | rollback/kompatibilita v záznamu o releasu | <vlastník> |

Alternativy: (Krok 4 — poznámka: infrastruktura vypršení DRAFT již existuje: ReservationManagement.isDraftExpired + ExpirationManager @Scheduled 60 s)

## C08 Krok 4

**Analýza alternativ:**
| Varianta | Jak řeší potřebu (Splnění AC) | Výhody | Náklady / rizika | Jak ověříme |
| :--- | :--- | :--- | :--- | :--- |
| **A: Lazy expiry (Guard v ApprovalWorkflow)** | Kontrola času se přidá do `approve()`. Opožděný pokus admina po uplynutí TTL uloží `EXPIRED`. | Nejtriviálnější úprava. Zcela bez asynchronních procesů. | Nevyřízené rezervace zůstanou viset v DB, dokud na ně admin neklikne. Sál se proaktivně neuvolní. | Test `approve()` těsně před a po hranici TTL. |
| **B: Využití existujícího ExpirationManageru** | Guard v `approve()` + rozšíření stávajícího `@Scheduled 60 s` workeru, aby čistil i `PENDING_APPROVAL`. | Sál se uvolňuje sám. Nevyžaduje vývoj *nového* workeru (recykluje stávající). | Zavedení race condition (souběhu) mezi kliknutím admina a běžícím workerem ve stejnou vteřinu. | Test souběhu (`approve` vs. worker). |
| **C: Procesní upozornění (Bez úpravy kódu)** | Backend se nemění, instruuje se personál, že žádosti starší než TTL nesmí potvrdit. | Nezasahuje se do kódu. Bez rizika regrese. | Nesplňuje AC-02, systém technicky dál umožňuje omylem schválit expirovanou žádost. | Prověření provozního manuálu kina. |

## C08 Krok 5

**Důsledky nečinnosti / možná kompenzace:**
Nevyřízené žádosti (`PENDING_APPROVAL`) zůstanou schválitelné donekonečna.

**Revizor a zpochybněný předpoklad:** 

**Rozhodnutí ACCEPT / REJECT / DEFER / NO_CHANGE, vlastník, datum, důvod:** 
`ACCEPT`, Vlastník: Tým C08, Datum: 2.11.2026, Důvod: Varianta B plní všechna akceptační kritéria a proaktivně uvolňuje kapacity kina pomocí rozšíření již existujícího skriptu.

**Pokud ACCEPT: nejmenší změna a akceptační testy k provedení v C09:**
*   **Nejmenší změna (Smallest delta):** 
    1. Přidat časový guard do `ApprovalWorkflow.approve` (porovnání s konfigurovatelným TTL pro pending). 
    2. Rozšířit existující `ExpirationManager` (@Scheduled) o zpracování stavu `PENDING_APPROVAL`.
*   **Akceptační testy pro C09:** 
    1. Hranice (Boundary testy pro přesný okamžik vypršení zvoleného TTL). 
    2. Regrese původního schvalování (`approvePendingReservationConfirmsIt`). 
    3. Test souběhu (Race condition test) pro střet mezi workerem a adminem.

**Pokud NO_CHANGE/REJECT:**
N/A

**Otevřená nejistota a další spouštěč:** 
1. **Chybějící přesná hodnota TTL pro pending rezervace** 
2. **Approval/expiry race condition**



## C09 — Integrace, CI a záznam o releasu

**Změnová karta C08 a přezkoušené zdůvodnění ACCEPT/NO_CHANGE/REJECT:** 
ACCEPT (schváleno v C08: zavedení 30minutového TTL pro PENDING_APPROVAL žádosti, proaktivní exspirace přes ExpirationManager a oprava asynchronního zpracování požadavků).

**Commit/tag před a po (shodné, pokud beze změny):** 
Before: `70931c8`, After: `2a3b37d4c661f5b9f49bd8c1108a0cbf697e66ac` (implementační commit CR-08: "CR-08: 30-minute approval TTL for PENDING_APPROVAL (guard + ExpirationManager extension + optimistic locking)")

**Dotčená tvrzení/nová AC a nezměněný regresní základ:** 
Životní cyklus PENDING_APPROVAL. Nová AC: AC-01 (schválení před 30 min -> CONFIRMED), AC-02 (pokus o schválení po 30 min -> EXPIRED), AC-03 (chování na časové hranici). Regresní základ: BR-02 (zákaz překryvu potvrzených rezervací).

**Změněný kód/data/konfigurace/ADR a zdůvodněné N/A:** 
Časový guard v `ApprovalWorkflow.approve()`, rozšíření `ExpirationManager` (@Scheduled), oprava asynchronního neblokujícího zpracování požadavků. N/A: Uživatelské rozhraní a notifikační služba se nemění.

**Peer review: revizor, zpochybněný předpoklad, dispozice:** 
[nevyplněno / neproběhlo]

| ID testu | Nezávisle přijatý oracle | Přesný příkaz/data | Očekáváno | Skutečnost | PASS/FAIL/BLOCKED | Doklad |
|---|---|---|---|---|---|---|
| New behavior | TC-CR08-03 (Boundary TTL) | `mvn test` — `approveJustBeforeDeadlineConfirmsReservation` (29:59), `approveAtExactDeadlineExpiresReservation` (30:00), `approveJustAfterDeadlineExpiresReservation` (30:01) | Odmítnutí schválení po 30 min; na hranici (now >= expiresAt) EXPIRED, těsně před hranicí CONFIRMED | Těsně před hranicí CONFIRMED se zachovanými sedadly; na hranici i po ní EXPIRED s uvolněnými sedadly | PASS | `mvn clean test`: Tests run: 28, Failures: 0, Errors: 0; `target/surefire-reports/com.cinema.reservation.ReservationLifecycleTest.txt` |
| C08 regression TC-01 | approvePendingReservationConfirmsIt | `mvn test` | Schválení před uplynutím limitu | success=true, stav CONFIRMED, sedadla alokována | PASS | `mvn clean test`: Tests run: 28, Failures: 0, Errors: 0; `target/surefire-reports/com.cinema.reservation.ReservationLifecycleTest.txt` |
| C08 regression TC-02 | confirmRejectsSeatTakenByAnotherConfirmedReservation | `mvn test` | Zákaz překryvu sedadel dle BR-02 | Druhé potvrzení odmítnuto, rezervace zůstala DRAFT bez alokace | PASS | `mvn clean test`: Tests run: 28, Failures: 0, Errors: 0; `target/surefire-reports/com.cinema.reservation.ReservationLifecycleTest.txt` |
| New behavior AC-02 | approveAfterDeadlineExpiresReservationAndReleasesSeats | `mvn test` | Po deadline: nikdy CONFIRMED; EXPIRED + uvolněná sedadla | success=false, stav EXPIRED, `reserved_seat` řádky smazány | PASS | `mvn clean test`: Tests run: 28, Failures: 0, Errors: 0; `target/surefire-reports/com.cinema.reservation.ReservationLifecycleTest.txt` |
| New behavior (worker) | backgroundJobExpiresStalePendingApproval | `mvn test` | Sweep ExpirationManageru expiruje PENDING_APPROVAL po deadline a uvolní sedadla | Stav EXPIRED, sedadla uvolněna | PASS | `mvn clean test`: Tests run: 28, Failures: 0, Errors: 0; `target/surefire-reports/com.cinema.reservation.ReservationLifecycleTest.txt` |
| New behavior (legacy) | backgroundJobAssignsDeadlineToLegacyPendingApprovalRowAndExpiresIt | `mvn test` | Řádky PENDING_APPROVAL s expiresAt == null dostanou při prvním sweep deadline createdAt + 30 min a expirují | Deadline přiřazen z createdAt, stav EXPIRED, sedadla uvolněna | PASS | `mvn clean test`: Tests run: 28, Failures: 0, Errors: 0; `target/surefire-reports/com.cinema.reservation.ReservationLifecycleTest.txt` |
| New behavior (race — deterministická simulace) | approveAndExpirationWorkerRaceNeverLeavesInconsistentState | `mvn test` | Sekvenční simulace obou prokládání approve/worker: vždy konzistentní stav, nikdy CONFIRMED po deadline, žádná dvojitá alokace (vlákna běží za sebou, optimistický zámek se neuplatní) | Approve jako první -> CONFIRMED (přesně 12 alokací), worker jako první -> EXPIRED (0 držených sedadel) | PASS | `mvn clean test`: Tests run: 28, Failures: 0, Errors: 0; `target/surefire-reports/com.cinema.reservation.ReservationLifecycleTest.txt` |
| New behavior (race — skutečný souběh) | concurrentApproveAndWorkerSweepIsSafeUnderOptimisticLocking | `mvn test` | Skutečný souběh dvou vláken (CyclicBarrier, commitnuté fixture): approve vs. sweep; optimistický zámek (@Version) zajistí, že vyhraje právě jeden zapisovatel, konflikt je zachycen a stav zůstává konzistentní | Vždy přesně jeden z {CONFIRMED (sedadla držena), EXPIRED (sedadla uvolněna)}; konflikt optimistického zámku zachycen bez nekonzistence | PASS | `mvn clean test`: Tests run: 28, Failures: 0, Errors: 0; `target/surefire-reports/com.cinema.reservation.ReservationLifecycleTest.txt` |
| New behavior AC-04 | seatsCanBeRebookedAfterPendingApprovalExpiry | `mvn test` | Po expiraci pending rezervace lze její sedadla znovu zarezervovat; BR-02 zachováno | Druhý zákazník úspěšně CONFIRMED na uvolněném sedadle (jediná alokace) | PASS | `mvn clean test`: Tests run: 28, Failures: 0, Errors: 0; `target/surefire-reports/com.cinema.reservation.ReservationLifecycleTest.txt` |

**Skutečná integrační hranice a kontrola commitnutého stavu:** 
Lokální H2 souborová databáze (`./data/cinema-reservation`), schéma spravované přes Hibernate (`ddl-auto=update`).

**Zámek závislostí, runtime, schéma DB, konfigurace bez tajných údajů:** 
Java 17 (source/target), Spring Boot, Maven, H2 databáze, bez citlivých údajů v kódu. Běhové prostředí finálního testu: OpenJDK 27.0.1.0.3 (Homebrew), Apache Maven 3.10.0, macOS 15 aarch64 (viz CI log níže).

**Příkazy pro čistý checkout/build/test/spuštění a prostředí:** 
`mvn clean test`, `mvn spring-boot:run` (lokální prostředí).

**CI job nebo lokální automatizovaný skript a skutečný log:** 
Primární automatizace (od commitu `3b404d3`): GitHub Actions workflow `.github/workflows/ci.yml` — "CI — build & tests", triggery push a pull_request, job `build-and-test` na ubuntu-latest (actions/checkout@v4, actions/setup-java@v4 s Temurin JDK 17), krok "Build and test": `mvn --batch-mode clean test`. První běh: https://github.com/Madas42/swi_reservation_proj/actions/runs/43756730087 (run #1, event push) na commitu `3b404d3bd0e9ce0d606b5c36fb90affaf355a6ed` — výsledek: success, všechny kroky zelené; krok "Build and test" proběhl s exit kódem 0 (Maven končí nenulovým kódem při jakékoli selhavší testu). Testový souhr tohoto commitu: Tests run: 28, Failures: 0, Errors: 0 (ReservationLifecycleTest: 27, ReservationPersistenceTest: 1); kompletní log je dostupný na URL běhu. Před tímto commitem projekt neměl žádné CI — jedinou automatizací bylo lokální `mvn clean test` (akceptované omezení v době prvního release recordu).

Lokální automatizovaný skript `mvn clean test` (Apache Maven 3.10.0, OpenJDK 27.0.1.0.3/Homebrew — zdrojový kód projektu cílí Java 17, H2 souborová databáze `./data/cinema-reservation`, macOS 15, aarch64). Skutečný log z finálního běhu (2026-11-15), exit code: 0:

```
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0 -- in com.cinema.reservation.ReservationPersistenceTest
[INFO] Tests run: 27, Failures: 0, Errors: 0, Skipped: 0 -- in com.cinema.reservation.ReservationLifecycleTest
[INFO] Tests run: 28, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

**Nezávislý reprodukční postup, přesné kroky a výsledek:** 
1. Čistý checkout repozitáře na commitu `2a3b37d4c661f5b9f49bd8c1108a0cbf697e66ac`.
2. `mvn clean test` — všechny CR-08 testy procházejí: `approvePendingReservationConfirmsIt` (AC-01), `approveAfterDeadlineExpiresReservationAndReleasesSeats` (AC-02), `approveJustBeforeDeadlineConfirmsReservation` / `approveAtExactDeadlineExpiresReservation` / `approveJustAfterDeadlineExpiresReservation` (AC-03), `confirmRejectsSeatTakenByAnotherConfirmedReservation` + `pendingApprovalSeatsBlockOtherReservations` + `seatsCanBeRebookedAfterPendingApprovalExpiry` (AC-04), `backgroundJobExpiresStalePendingApproval`, `backgroundJobAssignsDeadlineToLegacyPendingApprovalRowAndExpiresIt`, `approveAndExpirationWorkerRaceNeverLeavesInconsistentState` (sekvenční simulace prokládání) a `concurrentApproveAndWorkerSweepIsSafeUnderOptimisticLocking` (skutečný souběh dvou vláken nad commitnutými daty). Výsledek: Tests run: 28, Failures: 0, Errors: 0, BUILD SUCCESS.
3. Manuální krok: `mvn spring-boot:run` → vytvořit rezervaci s více než 10 sedadly → confirm (stav PENDING_APPROVAL, sedadla držena) → nechat uplynout 30 minut (nebo počkat na sweep workeru, běží každých 60 s) → pokus o approve v admin panelu: rezervace přejde do EXPIRED, sedadla se uvolní a lze je znovu zarezervovat; approve před uplynutím limitu proběhne normálně (CONFIRMED).

**Identita artefaktu/soubor/hash/tag a migrační předpoklady:** 
Implementační commit: `2a3b37d4c661f5b9f49bd8c1108a0cbf697e66ac` (main). Souborová H2 databáze (`./data/cinema-reservation`), schéma spravované Hibernate `ddl-auto=update`. Migrace: nový sloupec `version` (BIGINT, nullable) na tabulce `reservation` přidaný anotací `@Version` — automaticky doplněn při startu aplikace, existující řádky mají NULL a Hibernate je při první aktualizaci inicializuje. Politika pro existující staré záznamy PENDING_APPROVAL bez explicitního `expiresAt`: při prvním sweep dostanou deadline `createdAt + 30 min` (PENDING_APPROVAL_TTL_MINUTES) a pokud už uplynul (staré záznamy), expirují ve stejném běhu — staré nerozhodnuté žádosti se nikdy později nestanou platnými rezervacemi.

**Omezení rollbacku/obnovy, reziduální rizika:** 
Přechod do stavu `EXPIRED` a exspirace dat v perzistentním úložišti jsou nevratné; případný rollback kódu automaticky nevrátí stav dat v databázi. Reziduální riziko: při souběhu admin approve a běžícího workeru může dojít ke konfliktu optimistického zámku (`ObjectOptimisticLockingFailureException`) — admin vidí "The reservation was just modified by another process, please retry." a musí akci zopakovat; sweep se opakuje při dalším běhu (60 s). Chování ověřeno skutečným souběžným testem (`concurrentApproveAndWorkerSweepIsSafeUnderOptimisticLocking`): konflikt optimistického zámku je vždy bezpečně zachycen, vyhraje právě jeden zapisovatel a stav rezervace i alokace sedadel zůstávají konzistentní.

**Rozhodnutí o releasu READY/CONDITIONAL/HOLD, vlastník, odůvodnění:** 
`READY`, Vlastník: Tým C08, Datum: 15.11.2026, Odůvodnění: `mvn clean test` plně zelený (Tests run: 28, Failures: 0, Errors: 0, BUILD SUCCESS); všechna akceptační kritéria AC-01..AC-04 ověřena automatizovanými testy včetně hraničních případů, legacy záznamů a souběhu approve/worker.


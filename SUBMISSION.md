# Final project submission / Závěrečné odevzdání

<!-- Fill in CZ or EN. Use paths relative to this project, with sections, pages, IDs or methods as needed. Refer to actual artifacts. Replace ...; mark missing or unverified items honestly. Do not copy entire documents into this file. -->

## 1. Identification / Identifikace

- Project / reservation domain: Cinema Reservation System (Rezervační systém kina)
- Team / exercise group: ABSOLUTE CINEMA
- Members (name, student ID):
  - Jakub Češka, CES0023
  - Karolina Trybunska, TRY0008
  - Adéla Bílková, BIL0175
- Repository URL: https://github.com/Madas42/swi_reservation_proj
- Final submitted commit/tag (note any differences from ZIP): Kód aplikace (Java / Spring Boot): `main` @ `2a3b37d4c661f5b9f49bd8c1108a0cbf697e66ac`; Dokumentace a verifikace: `main` @ `e4d5d2d`
- Build, run, test instructions (path and section): Odkaz na `README.md` (sekce Quick Start / Running & Testing). Příkazy: sestavení a testy `mvn clean test`, spuštění aplikace `mvn spring-boot:run` (běží na `http://localhost:8080`).
- Test data/configuration instructions: Aplikace využívá lokalizovanou souborovou databázi H2 (`./data/cinema-reservation`) se schématem spravovaným přes Hibernate (`ddl-auto=update`). Při prvním spuštění třída `CinemaReservationApplication` automaticky nasází (seedne) testovací data: 3 filmy (Interstellar, Inception, The Dark Knight), 1 sál se 40 sedadly (5 řad × 8 sedadel), nadcházející promítání na 7 dní dopředu a 1 demo potvrzenou rezervaci. Reset testovacích dat se provede zastavením aplikace a smazáním složky/souborů databáze v `./data/cinema-reservation*`.

## 2. Product status / Stav produktu

<!-- YES / PARTLY / NO; justified N/A only where genuinely applicable. Add Approve if separate; include other agreed functions. The four core operations are not optional. -->

| Function / rule | Specified | Designed | Implemented | Verified | Evidence or known gap |
|---|---|---|---|---|---|
| Create Reservation | YES | YES | YES | YES | Specifikace: REQ-01 / OP-01. Kód: `ReservationManagement.createDraft()` vytváří DRAFT s TTL 15 minut a držením sedadel bez trvalé alokace. Testy: `createDraftCreatesUnallocatedDraftReservation()`, `createDraftRejectsPastScreening()`, `createDraftRejectsSecondActiveReservationForSameCustomerAndScreening()` |
| Check Availability | YES | YES | YES | YES | Specifikace: OP-02. Kód: `SeatAvailability.areAvailable()` a `heldSeatCount()` ověřují volná a blokovaná sedadla[9]. Testy: `confirmRejectsSeatTakenByAnotherConfirmedReservation()`, `pendingApprovalSeatsBlockOtherReservations()` |
| Confirm Reservation | YES | YES | YES | YES | Specifikace: REQ-03 / OP-03. Kód: `ReservationManagement.confirm()` mění DRAFT na CONFIRMED (≤ 10 sedadel) nebo PENDING_APPROVAL ( > 10 sedadel) a zapisuje alokaci v `SeatAvailability`. Testy: `confirmAllocatesSeatsAndConfirmsReservation()`, `confirmLargeDraftRequiresAdminApproval()`, `confirmExpiredDraftMarksReservationExpired()` |
| Cancel Reservation | YES | YES | YES | YES | Specifikace: OP-04. Kód: `ReservationManagement.cancel()` provádí storno a `SeatAvailability.release()` uvolňuje sedadla. Testy: `cancelConfirmedReservationFreesSeats()`, `cancelRejectedWhenLessThanThirtyMinutesRemain()` (BR-04), `cancelIsIdempotentForAlreadyCancelledReservation()` (BR-03) |
| Approval workflow (C02 v0.2) | YES | YES | YES | YES | Specifikace: REQ-05 / C02 / CR-08 (pro > 10 sedadel). Kód: `ApprovalWorkflow.approve()` / `reject()` pro administrátora + `ExpirationManager.expireStalePendingApprovals()` pro vypršení 30minutového limitu. Testy: `approvePendingReservationConfirmsIt()`, `rejectPendingReservationReleasesSeats()`, `approveAfterDeadlineExpiresReservationAndReleasesSeats()`, `concurrentApproveAndWorkerSweepIsSafeUnderOptimisticLocking()` |
| Relevant business rules / invariant | YES | YES | YES | YES | Pravidla: BR-01/02 (exkluzivita sedadel a zábrana overbookingu), BR-03 (idempotence storna), BR-04 (storno max 30 min předem), BR-05 (pouze budoucí promítání), TTL 15 min pro DRAFT a 30 min pro PENDING_APPROVAL. Všechna pravidla jsou vynucena v `ReservationManagement` / `SeatAvailability` / `ApprovalWorkflow` a plně pokryta JUnit testy v `ReservationLifecycleTest` (celkem 28/28 testů prošlo). Známá drobná odchylka v dokumentaci: Sémantika `allocateIfAvailable` v kódu vrací výsledek `Outcome`/`boolean` místo vyhození výjimky a kontrola `null` spoléhá na Spring Data. |

## 3. Declared completed functionality / Deklarovaná dokončená funkcionalita 
- Selected functionality (at least one; ideally the C03/C05/C07 thread): Schvalovací proces a potvrzování rezervací (`OP-03` / `OP-05`) 
- User goal, scope and success outcome (1–3 sentences): Zákazník potvrdí dočasnou rezervaci ve stavu `DRAFT` na vybraná sedadla nadcházejícího promítání, čímž se sedadla trvale uloží do databáze a zablokují proti dvojité rezervaci (`BR-02`). Rezervace do 10 sedadel přecházejí přímo do stavu `CONFIRMED`, zatímco rezervace nad 10 sedadel přecházejí do stavu `PENDING_APPROVAL` ke schválení manažerem (`Approve` -> `CONFIRMED` nebo `Reject` -> `REJECTED`). 
- Relevant main and alternative/failure scenario IDs: 
    - Main flows:
        - **`OP-03` (`REQ-03`):** Přímé potvrzení běžné rezervace do 10 sedadel (`DRAFT -> CONFIRMED`). Sedadla se trvale zablokují v databázi pro daného zákazníka.
        - **`OP-05` (`REQ-05`):** Schvalovací proces velkých rezervací nad 10 sedadel (`DRAFT -> PENDING_APPROVAL -> CONFIRMED` po schválení správcem).
    - Alternativní a chybové toky (Alternative / failure flows):
        - `OP-03 Alt 1` (Neexistující ID): Zadaná rezervace nebyla v systému nalezena.
        - `OP-03 Alt 2` (Neplatný stav): Pokus o potvrzení rezervace, která již není ve stavu `DRAFT` (např. již byla stornována nebo vypršela).
        - `OP-03 Alt 3` (Vypršení TTL limitu): Časový limit dočasné rezervace (15 minut) vypršel před jejím potvrzením (`RESERVATION_EXPIRED` -> přechod do stavu `EXPIRED`, sedadla jsou uvolněna zpět do nabídky).
        - `OP-03 Alt 4` (Promítání již začalo / brzký začátek): Pokus o potvrzení nebo zrušení rezervace na promítání, které již proběhlo nebo do jehož začátku zbývá méně než 30 minut (`BR-04` / `BR-05`).
        - `OP-03 Alt 5` (Kolize sedadel při souběžném požadavku): Jiný zákazník potvrdil rezervaci na stejné sedadlo o okamžik dříve (`CONFIRMED_SEAT_CONFLICT` / porušení invariantu `BR-02`). Systém požadavek odmítne.
        - `OP-05 Alt 1` (Zamítnutí manažerem): Správce zamítne žádost o velkou rezervaci ve stavu `PENDING_APPROVAL` (`Reject -> REJECTED`), čímž se zarezervovaná sedadla okamžitě uvolní pro ostatní zákazníky.

| Existing artifact / claim | Exact path + locator (section, ID, diagram, class, method, test) |
|---|---|
| Requirements, scenarios and acceptance conditions | `docs/cv2/requirements_cv2.md` (`OP-01` až `OP-05`, `REQ-01` až `REQ-05`, `Změnová karta.md` / `C02` pro schvalování nad 10 sedadel) |
| Use case, activity and state views; business rules/invariants | `docs/cv2/diagrams/state_diagram_v2.0.png`, `docs/cv2/requirements_cv2.md` (`BR-01`, `BR-02`, `BR-03`, `BR-04`, `BR-05`) |
| Architecture (ownership, interfaces, static/runtime view), relevant ADR | `docs/architecture-and-decisions.md` (sekce A1–A8), `docs/cv3/adr.md` (`ADR-01`), `docs/cv5/architecture_responsibility.md` (vlastnictví: `ReservationManagement`, `SeatAvailability`, `ApprovalWorkflow`) |
| Design sequence and class diagram | `docs/architecture-and-decisions.md` (sekce A2, A3, runtime sekvence `API -> Reservation Management -> Availability -> Persistence`), `docs/cv5/architecture_responsibility.md` (detailní sekvence a pseudokód pro `allocateIfAvailable`, `confirm`, `cancel`, `decide`) |
| Detailed design (unit, contract, significant logic and branches) | `docs/architecture-and-decisions.md` & `docs/evidence-and-evolution.md` (sekce C05 Detailní návrh: odpovědnosti D1–D6, kontrakty `SeatAvailability.allocateIfAvailable`, `ReservationManagement.confirm`, `ApprovalWorkflow.approve/reject`, pravidla TTL 15m/30m a hranice `LARGE_RESERVATION_SEATS = 10`), `docs/cv5/example.md` (matice shody DD ↔ kód) |
| Actual implementation and persistent state handling | `src/main/java/com/cinema/reservation/Reservation.java`, `ReservationManagement.java` (`createDraft`, `confirm`, `cancel`, `expireStaleDrafts`), `SeatAvailability.java` (`allocateIfAvailable`, `release`, `areAvailable`), `ApprovalWorkflow.java` (`approve`, `reject`), `ExpirationManager.java`, `ReservationController.java`, `AdminController.java`, `NotificationIntegration.java`, H2 tabulky `RESERVATION` & `RESERVED_SEAT` |
| Verification cases (positive + relevant negative/boundary) | `src/test/java/com/cinema/reservation/ReservationLifecycleTest.java` (pozitivní: `confirmAllocatesSeatsAndConfirmsReservation`, `approvePendingReservationConfirmsIt`; negativní/hraniční: `confirmRejectsSeatTakenByAnotherConfirmedReservation`, `confirmLargeDraftRequiresAdminApproval`, `confirmExpiredDraftMarksReservationExpired`, `createDraftRejectsPastScreening`, `cancelRejectedWhenLessThanThirtyMinutesRemain`, `approveAfterDeadlineExpiresReservationAndReleasesSeats`, `concurrentApproveAndWorkerSweepIsSafeUnderOptimisticLocking`), `ReservationPersistenceTest.java` |
| Executed test results / oracle / tested version | `docs/evidence-and-evolution.md` (sekce C08 / CR-08: 28/28 testů prošlo, `BUILD SUCCESS` na commitu `2a3b37d4c661f5b9f49bd8c1108a0cbf697e66ac` / `70931c8`, JUnit asserce a databázové oracla nad perzistentním stavem H2 DB v `ReservationLifecycleTest`) |
| Related findings, changes and relevant operational/validation evidence (if applicable) | `docs/evidence-and-evolution.md` (C01 spike, C02 živé předvedení flow a admin panelu, C05 ověřovací doklady, C08 změnová karta CR-08 pro 30minutové okno schvalování), `docs/cv6/review_another_team.md` (peer-review zjištění F1 týkající se ADR-01 vs. aplikační kontroly a F2 týkající se tagů) |

-Known limitations / unverified claims within this scope:
    - Komponenta `NotificationIntegration` v lokálním režimu pouze loguje selhání doručení bez připojení k externí SMTP/SMS bráně; zákazníci si finální stav schválení ověřují na stránce detailu rezervace. 
    - Autentizace administrátora využívá základní demo přihlašovací údaje (`admin` / `admin`) uložené v session bez hešování hesel a řízení přístupu na základě rolí vhodné pro produkční nasazení. 
    - Zpracování plateb a storno poplatky jsou mimo rozsah (bude upřesněno v doménových pravidlech) a výkonnostní testy při vysokém produkčním zátěžovém souběhu nebyly prováděny nad rámec lokálních automatizovaných testů souběžnosti.

## 4. Index of existing deliverables / Index existujících výstupů

<!-- A file or section may cover multiple exercises. Preserve actual historical baselines; give a relevant included extract if an issue, PR or CI log is otherwise private/unavailable. No new standalone report is required. -->


| Assignment | Existing artifact locations, version / evidence / gap |
|---|---|
| C01 — Project Frame, review, engineering spike, walking skeleton | Project Frame - `docs/intent-and-change.md`; Engineering Spike - `docs/evidence-and-evolution.md`; Walking Skeleton - `README.md` |
| C02 — Specification v0.1/v0.2, approval change, behavior verification | `docs/cv2` (`docs/cv2/requirements_cv2.md`, `Změnová karta.md`) |
| C03–C04 — AS-IS, architecture, decisions, design, implementation/conformance | `docs/cv3` (`docs/architecture-and-decisions.md`, `docs/cv3/adr.md`) |
| C05 — Detailed design, derived tests, execution and DD/code consistency | `docs/cv5`; Detailed Design - `docs/architecture-and-decisions.md`; Verification Evidence - `docs/evidence-and-evolution.md` |
| C06 — Assessment of another team, received findings and owner disposition | `docs/cv6` (`docs/cv6/review_another_team.md`) |
| C07/C08 (CP1) — A Technical Review, B Risks, C Six-slide Status Report | `docs/evidence-and-evolution.md` |
| C08 — Controlled Change, baseline tests, impact/options and decision | `docs/intent-and-change.md` (Změnová karta CR-08) |
| C09 — Change outcome, review, integration/regression, build/CI, clean checkout, release | `docs/intent-and-change.md` |
| C10 — Four operational situations, observed outcomes and logs | `docs/evidence-and-evolution.md` |
| C11 — All four validation plans A–D | `validation_plan.md` |
| C12 — Executed validation, findings and conclusion | `validation_record_c12.md` (Metoda B: rozhovor + použití, účastník P1, commit `main` @ `e4d5d2d`) |


## 5. Final engineering conclusion / Závěrečné technické zhodnocení

<!-- Keep concise. Refer to existing decisions/evidence instead of repeating them. This replaces the oral defence for this submission. -->


- What can actually be delivered and demonstrated? Which evidence supports that claim?: Plně funkční webová aplikace Spring Boot podporující kompletní životní cyklus rezervací sedadel v kině (vytvoření `OP-01`, kontrola dostupnosti `OP-02`, potvrzení `OP-03`, zrušení `OP-04`), automatické vypršení `DRAFT` rezervací po 15 minutách TTL (`DRAFT -> EXPIRED`), vynucení 30minutového limitu pro storno před promítáním (`BR-04`) a manažerské schvalování/zamítání velkých rezervací nad 10 sedadel (`OP-05` / `> 10` sedadel). Tvrzení je podloženo automatizovanými JUnit integračními a perzistentními testy (`ReservationLifecycleTest`, `ReservationPersistenceTest`, 28/28 prošlých testů na commitu `2a3b37d4c661f5b9f49bd8c1108a0cbf697e66ac`), provozním ověřením restartu a odolnosti vůči selhání (`docs/evidence-and-evolution.md`, C10) a validačním experimentem s externím proxy uživatelem (`validation_record_c12.md`, C12).

- Most important engineering decision and its trade-off (link to existing ADR/decision): ADR-01 — Autoritativní alokace sedadel v doménové/databázové vrstvě (`docs/cv3/adr.md` / `docs/architecture-and-decisions.md`): Rozhodnutí provádět kontrolu dostupnosti a samotný zápis alokace sedadel atomicky u jednoho vlastníka (`SeatAvailability.allocateIfAvailable`) v rámci jedné transakce, vynucené na úrovni databázového unikátního indexu `(screening_id, seat_id)` v H2 databázi a podpořené optimistickým zamykáním (`@Version`). Kompromis (Trade-off): Získali jsme maximální datovou konzistenci a garanci pravidla zamezení overbookingu (`BR-02`) i při vysoce souběžných požadavkách za cenu mírného zvýšení složitosti perzistentní vrstvy a nutnosti ošetření transakčních výjimek při souběžných konfliktech zápisu.

- What is still incomplete, failed, blocked or not verified? What risk or practical limitation follows?: Auditní logování doménových událostí (pokusy o konfliktní rezervace sedadel, automatické čistící cykly vypršených rezervací) je zapisováno pouze do standardního aplikačního logu a není perzistováno do samostatné databázové auditní tabulky (zdokumentováno v C10). Komponenta `NotificationIntegration` běží v lokálním simulovaném režimu bez připojení k externí SMTP/SMS bráně a autentizace administrátora využívá statické demo údaje (`admin` / `admin`) v HTTP session. Riziko / Omezení: Aplikaci nelze bez doplnění produkčního zabezpečení správcovského přístupu, reálného notifikačního transportu a pokročilého auditního monitoringu nasadit do ostrého veřejného provozu.

- Release decision (READY / CONDITIONAL / HOLD) for the stated scope, with reasons and evidence references: CONDITIONAL (Připraveno s podmínkou): Aplikace je plně READY (připravena) pro lokální akademické a demonstrační nasazení i obhajobu, protože všechny klíčové operace (`OP-01` až `OP-05`), doménové invarianty (`BR-01` až `BR-05`) i perzistence stavu při restartu jsou plně implementovány a verifikovány (`docs/cv2/requirements_cv2.md`, `ReservationLifecycleTest`, `docs/evidence-and-evolution.md` C10–C12). Vydání pro produkční provoz je CONDITIONAL (podmíněno) nahrazením demo přihlašovacích údajů administrátora produkčním autentizačním systémem a připojením reálné notifikační brány.
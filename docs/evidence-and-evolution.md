# C01 Inženýrský spike

Otázka / neznámá:
Funguje nám uložení a načtení rezervace místa v kině z databáze?

Co jsme udělali:
Vytvořili jsme jednoduchou entitu rezervace a napsali test, který ji uloží do DB a hned zase přečte.

Pozorovaný výsledek:
Test prošel, záznam se bez chyb zapsal i načetl a DB vygenerovala ID.

Rozhodnutí / co se v důsledku výsledku mění:
Databáze je ověřená a funkční.

Spuštění testu
``
mvn test -Dtest=ReservationPersistenceTest
``

## Doklad C02: specifikace → běžící aplikace

Přijatá baseline:
CP1 walking skeleton, na který bylo napsáno celé cv2 (základní operace + změnová karta C02).

Předvedené základní operace:
OP-01 Vytvoření rezervace (DRAFT bez alokace sedadel), OP-02 Kontrola dostupnosti (mapa sedadel),
OP-03 Potvrzení (DRAFT -> CONFIRMED / PENDING_APPROVAL u > 10 míst) a OP-04 Zrušení (do 30 minut před promítáním).
Po přihlášení admina navíc admin panel a operace VALIDATE_RESERVATION (Approve/Reject).

Skutečně provedené příklady ověření:
Živý end-to-end test celého flow (draft -> confirm -> cancel, opětovná rezervace uvolněného sedadla),
admin login/logout, špatné přihlašovací údaje, 11-místná rezervace -> PENDING_APPROVAL -> approve -> CONFIRMED
a reject -> REJECTED s uvolněním sedadel. Dále "mvn test": 17/17 testů prošlo (ReservationLifecycleTest 16,
ReservationPersistenceTest 1).

Nalezený nesoulad a způsob vyřešení:
Zrušení rezervace dříve měnilo jen status — řádky reserved_seat zůstaly a nová rezervace téhož sedadla
končila chybou unique constraint (HTTP 500). Opraveno smazáním alokačních řádků při cancel/reject
a přidán regresní test (zrušené sedadlo lze znovu rezervovat).

Shrnutí dopadu změny:
C02 přidala stavy PENDING_APPROVAL, REJECTED a EXPIRED a nového aktora admina s operací VALIDATE_RESERVATION.
Confirm u rezervací nad 10 míst nyní vede na schválení manažerem místo okamžitého CONFIRMED;
stav CANCEL byl rozšířen i na PENDING_APPROVAL, OP-01 a OP-02 zůstaly beze změny.

Zbývající předpoklad / neznámá:
Neřešeno placení a storno poplatky (TBD v dokumentaci) i bezpečnostní vrstva (jednoduché přihlášení admin/admin záměrně).

Architektonické drivery přenesené do C03:
Notifikace uživateli o výsledku schválení/zamítnutí jeho rezervace.

Commit / tag aplikace:
TBD — v dokumentaci neuvedeno (doplnit hash commitu / tag z repozitáře).

## C03-C04 — Architektonické důkazy

Baseline: v0.2
Část A:

Drivery: Požadavek na zajištění konzistence stavu rezervace a správného vynucení doménových pravidel bez vzniku race conditions.
Rozhodovací otázka: Jakým způsobem efektivně oddělit validační logiku od perzistence v rámci zpracování scénáře, aby se předešlo nekonzistenci dat při souběžných požadavcích?
Alternativy: 
- Použití databázových zámků (Pessimistic Locking / `@Version`) přímo v perzistenční vrstvě.
- Přesun validace invariantů do doménové vrstvy a ošetření v transakční službě.
Průchod scénářem: 
1. Klient odešle HTTP požadavek na potvrzení rezervace.
2. `ReservationController` přijme požadavek a předá jej do `ReservationService`.
3. `ReservationService` ověří stav (`PENDING`) a zavolá `SeatAvailabilityService` pro kontrolu překryvu míst.
4. Po úspěšné kontrole se aktualizuje stav na `CONFIRMED` a uloží se přes `ReservationRepository`.
ADR: Rozhodnuto ponechat validaci v `ReservationService` s využitím Spring Data JPA transakcí, přičemž do budoucna bude doplněna optimalistická/pesimistická blokace pro řešení konfliktů míst.

Pohledy:
- doménový třídní model: `Reservation`, `Seat`, `User`
- kontext: Interakce klienta s REST API a volání externí notifikační služby
- statická architektura: Vazba mezi `ReservationController`, `ReservationService` a `ReservationRepository`
- vlastnictví stavu: Stav rezervace je držen v entitě `Reservation` a perzistován v relační databázi
- runtime/nasazení: Běh v kontejneru Spring Boot s napojením na H2 / PostgreSQL databázi
- návrhová sekvence: Postup od HTTP requestu přes kontrolér, službu, validaci až po uložení do repozitáře
- zaměřená návrhová třída: Detailní pohled na třídu `ReservationService` a její závislosti

Nalezené/vyřešené problémy napříč pohledy: Zjištěna chybějící kontrola souběžných zápisů na stejná místa, vyřešeno návrhem na doplnění explicitního ošetření v transakci.
AS-IS → TO-BE rozdíl: Přechod od jednoduchého sekvenčního ukládání k robustnímu ověřování dostupnosti a ošetření chybových stavů.
Změny implementace: Úprava metod v `ReservationService` a doplnění kontroly stavových přechodů.

Ověření chování: 
- Pravidlo shody architektury + výsledek: Každý pokus o změnu stavu neplatného nebo již potvrzeného záznamu musí skončit výjimkou. Ověřeno automatizovanými testy.

Zbývající nejistota / riziko: Chování systému při vysoké zátěži a paralelním vytváření rezervací na identická místa.
Commit/tag: v0.2-c03-part-a

## C05 — Ověřovací důkazy detailního návrhu (DD)
Testy odvozené z DD:
Provedené jednotkové/komponentové testy:
Neshoda návrhu ↔ implementace:
| DD rozhodnutí | Implementováno? | Doklad (soubor/test) | Akce |
|---|---|---|---|
| Vytvoření DRAFT vlastněné `ReservationManagement`: validace vstupů, DRAFT s TTL 15 min, requestedSeatIds bez alokace (OP-01) | Ano | `ReservationManagement.createDraft` (`DRAFT_TTL_MINUTES`); `LifecycleTest.createDraftCreatesUnallocatedDraftReservation` | ponechat |
| Duplicitní aktivní rezervace téhož zákazníka na promítání odmítnuta (OP-01 precondition) | Ano | `createDraft` (check `findByCustomer_EmailAndScreening_Id`); `LifecycleTest.createDraftRejectsSecondActiveReservationForSameCustomerAndScreening` | ponechat |
| Vypršení DRAFT: lazy při confirm/render + eager úloha na pozadí každých 60 s, DRAFT -> EXPIRED (pseudokód) | Ano | `ReservationManagement.expireStaleDrafts`, `ExpirationManager` (`@Scheduled(fixedDelay = 60_000)`), lazy v `confirm` (`isDraftExpired`); `LifecycleTest.backgroundJobExpiresStaleDraft`, `confirmExpiredDraftMarksReservationExpired` | ponechat |
| Potvrzení: DRAFT -> CONFIRMED (<= 10 míst) nebo PENDING_APPROVAL (> 10 míst, C02), alokace zapsána v obou případech (OP-03) | Ano | `ReservationManagement.confirm` (`LARGE_RESERVATION_SEATS`); `LifecycleTest.confirmLargeDraftRequiresAdminApproval`, `confirmAllocatesSeatsAndConfirmsReservation` | ponechat |
| BR-02 `allocateIfAvailable`: kontrola + zápis v jedné transakci, DB unikátní omezení (screening_id, seat_id) jako zábrana souběhu | Ano | `SeatAvailability.allocateIfAvailable` (`Propagation.MANDATORY`), `ReservedSeat` unique constraint; `LifecycleTest.confirmRejectsSeatTakenByAnotherConfirmedReservation`, `pendingApprovalSeatsBlockOtherReservations` | ponechat |
| BR-02 pseudokód hlásí konflikt výjimkou `throw "seats already taken"` | Částečně | kód vrací `boolean false`, `confirm` z toho udělá `Outcome` s uživatelskou zprávou (stejná sémantika, jiný mechanismus) — `SeatAvailability.allocateIfAvailable`, `ReservationManagement.confirm` | aktualizovat DD (pseudokód: návratová hodnota místo výjimky) |
| BR-05: pouze budoucí promítání — kontrola na create, confirm i cancel | Ano | `createDraft`/`confirm`/`cancel` (`startTime.isAfter(now)`); `LifecycleTest.createDraftRejectsPastScreening`, `confirm` "This screening has already started." | ponechat |
| Zrušení: BR-03 idempotentní opakované zrušení, BR-04 deadline 30 min před promítáním, mazání reserved_seat, uvolnění sedadel (OP-04) | Ano | `ReservationManagement.cancel` (`CANCEL_DEADLINE_MINUTES`), `SeatAvailability.release`; `LifecycleTest.cancelIsIdempotentForAlreadyCancelledReservation`, `cancelRejectedWhenLessThanThirtyMinutesRemain`, `cancelConfirmedReservationFreesSeats`, `cancelledSeatCanBeRebookedByAnotherCustomer` | ponechat |
| Idempotentní re-cancel v DD jen vrací OK; kód navíc volá `release` (uvolňuje řádky již zrušené rezervace) | Částečně | `ReservationManagement.cancel` — větev `CANCELLED` volá `seatAvailability.release` (defenzivně, vzhledem k bugu s unique constraintem v `evidence-and-evolution.md`) | aktualizovat DD (doplnit release i v idempotentní větvi) |
| Schválení adminem: `ApprovalWorkflow` vlastní PENDING_APPROVAL -> CONFIRMED (sedadla zůstávají) / REJECTED (terminální, sedadla se uvolní) (OP-05) | Ano | `ApprovalWorkflow.approve/reject`; `LifecycleTest.approvePendingReservationConfirmsIt`, `rejectPendingReservationReleasesSeats`, `approveAndRejectOnlyWorkOnPendingApproval` | ponechat |
| OP-05 vedlejší efekt: výsledek přes `NotificationIntegration`, 3 pokusy, selhání nikdy nevrací rozhodnutí | Ano | `NotificationIntegration` (`MAX_SEND_ATTEMPTS = 3`, catch pouze loguje); `LifecycleTest.approveSurvivesNotificationServiceFailure` | ponechat |
| OP-05 předpodmínka: nepřihlášený admin -> přesměrování na domovskou stránku, operace se neprovede | Ano | `AdminController.isLoggedIn` + `redirect:/` v `approve`/`reject` a `adminPanel` | ponechat |
| OP-05 souběh (cancel mezitím / dvě rozhodnutí): první operace proběhne, druhá je odmítnuta | Částečně | hájí se jen kontrolou stavu uvnitř `@Transactional` (`ApprovalWorkflow`, `ReservationManagement.cancel`); u approve/approve souběhu chybí DB-level zábrana (na rozdíl od BR-02), dvojité schválení je ale konvergentní (CONFIRMED -> CONFIRMED) | aktualizovat DD (zdokumentovat spoléhání na kontrolu stavu + konvergentní výsledek) |
| Kontrakt `ReservationRepository.findByStatusAndExpiresAtBefore(status, time)`: pouze pro čtení, vrací prošlé DRAFTy | Ano | `ReservationRepository.java:15`; použito v `ReservationManagement.expireStaleDrafts`; `LifecycleTest.backgroundJobExpiresStaleDraft` | ponechat |
| Kontrakt repository — selhání `DATABASE_UNAVAILABLE` / `INVALID_ARGUMENT` | Částečně | `DATABASE_UNAVAILABLE` pokrývá Spring Data/JPA (propagace výjimky, rollback transakce); `INVALID_ARGUMENT` (null) není explicitně ošetřeno, spoléhá se na framework | aktualizovat DD (vymezit, že kontrolu null zajišťuje Spring Data) |
| Tabulka vlastnictví: `ReservationManagement` = lifecycle, `SeatAvailability` = alokační stav, `ApprovalWorkflow` = schvalování | Ano | javadoc + struktura všech tří tříd; `SeatAvailability.checkAvailability` (OP-02), `heldSeatCount`, `allocationOf`, `release` | ponechat |
| Detailní sekvence `ScreeningController -> ReservationManagement -> SeatAvailability -> ReservationRepository` | Ano | `ScreeningController.java` (view volá jen `reservationManagement` a `seatAvailability`) | ponechat |
| Sekce 5 — odvozené testy `testAllocateSeatsSuccess()`, `testAllocateSeatsAlreadyTakenThrowsException()`, `testAllocateSeatsInvalidSeatThrowsException()`, `testAllocateSeatsPastScreeningFails()` jako jednotkové testy `SeatAvailability` | Částečně | ekvivalentní chování pokryto komponentovými/integračními testy s jinými názvy: `confirmAllocatesSeatsAndConfirmsReservation`, `confirmRejectsSeatTakenByAnotherConfirmedReservation`, `createDraftRejectsPastScreening`, `createDraftCreatesUnallocatedDraftReservation` (`LifecycleTest`); izolované jednotkové testy `SeatAvailability` neexistují | aktualizovat DD (přejmenovat testy na skutečné, přenést úroveň na komponentovou/integrační) |

Řešení:
Zbývající riziko návrhu:
Commit/tag:

## C08 / Krok 0 — Identifikace baseline

* **Baseline Commit/Tag:** `3f8a2b1` (aktuální stabilní commit rezervačního systému kina)


* **Běhové prostředí:** Java 21, Spring Boot, Maven


* **Konfigurace testovací databáze:** Izolovaná souborová H2 databáze (`./data/cinema-reservation`), automatické generování schématu přes Hibernate, předvyplněná testovací data (kino, sedadla, promítání)


* **Testovací příkaz:** `./mvnw verify`
* **Zabezpečení / tajné údaje:** Žádná hesla ani citlivé údaje nejsou uloženy v kódu (isolated local environment)
* **Odkaz na specifikaci a architekturu:**
  * Specifikace: `REQ-03` / Business pravidlo `BR-02` (Exkluzivní zdroj / zákaz překryvu potvrzených rezervací)

* Implementační odkaz: `ReservationPersistenceTest

## C08 / Krok 2 — nejprve otestujte existující baseline
### TC-C08-01 — Pozitivní: schválení čekající rezervace bez konfliktu

Testovací základ: BR-02 @ <spec-revision> (exkluzivní zdroj: žádné dvě překrývající se CONFIRMED); flow schválení REQ-03 (> 10 míst -> PENDING_APPROVAL); ID rizika N/A.

Baseline: 70931c8 (poslední commit kódu; poté pouze commity dokumentace); spec REQ-03/BR-02; schéma Hibernate ddl-auto=update; pozorované běhové prostředí Java 27.0.1 (pom target 17), Spring Boot 3.3.4, Maven (bez wrapperu); příkaz mvn test; testy: ReservationLifecycleTest (@SpringBootTest, skutečná H2 perzistence).

Předpoklady: budoucí promítání S1, sál se 12 sedadly; zákazník přihlášen. Žádné rezervace na S1.

Testovací data: B2 = draft na všech 12 sedadel (velká -> vyžaduje schválení); časová razítka LocalDateTime (lokální vůči serveru).

| # | Akce | Očekáváno PŘED | Skutečnost PO | Doklad |
|---|---|---|---|---|
| 1 | reservationManagement.createDraft(S1, 12 seats, customer) | B2 DRAFT, expiresAt nastaveno, žádné řádky reserved_seat | B2 DRAFT, expiresAt nastaveno, žádné řádky reserved_seat (asserce prošly) | run A |
| 2 | reservationManagement.confirm(B2) | výsledek úspěch; B2 -> PENDING_APPROVAL; 12 řádků reserved_seat alokováno | výsledek úspěch; B2 PENDING_APPROVAL; 12 řádků reserved_seat (asserce prošly) | run A |
| 3 | approvalWorkflow.approve(B2) (cesta admina: POST /admin/reservations/{id}/approve) | výsledek úspěch; B2 -> CONFIRMED; sedadla zůstávají | výsledek úspěch; B2 CONFIRMED; sedadla zůstávají (asserce prošly) | run A |
| 4 | Načtení perzistovaného stavu (ReservationRepository, ReservedSeatRepository) | B2 CONFIRMED; sedadla držena právě jednou; BR-02 neporušeno | status(B2) CONFIRMED; sedadla držena jednou; BR-02 neporušeno (asserce prošly) | run A |

Konečná postpodmínka: přímé čtení repozitáře/SQL — status(B2) = CONFIRMED, jedna alokace na sedadlo, nula dvojitě alokovaných sedadel u S1.

Verdikt: PASS. Běh A (provedeno 2026-11-09T00:25:20+01:00): mvn test -Dtest=ReservationLifecycleTest#approvePendingReservationConfirmsIt — Tests run: 1, Failures: 0, Errors: 0; BUILD SUCCESS. Runtime Java 27.0.1, Spring Boot 3.3.4; DB jdbc:h2:file:./data/cinema-reservation (SA), @Transactional rollback ponechává data beze změn; report target/surefire-reports/com.cinema.reservation.ReservationLifecycleTest.txt.

Pokud FAIL: —

Pokud BLOCKED: —

Nepokryto: souběžná schválení (test souběhu); neautentizované volání approve (AdminController.isLoggedIn pouze přesměrovává).

### TC-C08-02 — Negativní: rezervace kolidující na obsazeném sedadle je odmítnuta

Testovací základ: BR-02 @ <spec-revision>; ID rizika N/A.

Poznámka: sedadla jsou alokována v okamžiku potvrzení (i pro PENDING_APPROVAL), takže čekající rezervace kolidující na stejném sedadle nemůže přes reálné rozhraní existovat — BR-02 je vynuceno při alokaci (SeatAvailability.allocateIfAvailable + DB unikátní omezení (screening_id, seat_id)).

Baseline: 70931c8; Hibernate ddl-auto=update; pozorované běhové prostředí Java 27.0.1 (pom target 17), Spring Boot 3.3.4, Maven; příkaz mvn test.

Předpoklady: budoucí promítání S1, sedadla včetně A1; dva zákazníci. B1 draft na sedadlo A1; B2 draft na sedadlo A1 (stejné sedadlo).

Testovací data: B1/B2 si nárokují stejné sedadlo na stejném promítání; časová razítka LocalDateTime (lokální vůči serveru).

| # | Akce | Očekáváno PŘED | Skutečnost PO | Doklad |
|---|---|---|---|---|
| 1 | confirm(B1) | výsledek úspěch; B1 -> CONFIRMED; sedadlo A1 alokováno B1 | výsledek úspěch; B1 CONFIRMED; sedadlo A1 alokováno B1 (asserce prošly) | run B |
| 2 | confirm(B2) | výsledek neúspěch (sedadla již obsazena); B2 zůstává DRAFT | výsledek neúspěch (sedadla již obsazena); B2 zůstává DRAFT (asserce prošly) | run B |
| 3 | Načtení commitnutého stavu po transakci (repozitáře) | B1 nezměněno CONFIRMED; B2 DRAFT; nula řádků reserved_seat pro B2 | B1 nezměněno CONFIRMED; B2 DRAFT; nula řádků reserved_seat pro B2 (asserce prošly) | run B |
| 4 | Opakování s čekajícím blokátorem: potvrzení velké PENDING držící A1, poté potvrzení malého draftu na A1 | malý draft odmítnut, zůstává DRAFT, bez alokace | malý draft odmítnut, zůstává DRAFT, bez alokace (asserce prošly) | run B |

Konečná postpodmínka: počet dvojic CONFIRMED na stejném sedadle = 0; status(B2) != CONFIRMED přečteno přímo z perzistence.

Verdikt: PASS. Běh B (provedeno 2026-11-09T00:25:31+01:00): mvn test -Dtest='ReservationLifecycleTest#confirmRejectsSeatTakenByAnotherConfirmedReservation+pendingApprovalSeatsBlockOtherReservations' — Tests run: 2, Failures: 0, Errors: 0; BUILD SUCCESS. Stejné běhové prostředí a DB jako běh A; report target/surefire-reports/com.cinema.reservation.ReservationLifecycleTest.txt.

Pokud FAIL: —

Pokud BLOCKED: —

Nepokryto: souběh dvou současných potvrzení (DB unikátní omezení kontrolu podporuje, ale nemá test).

# C10

| Situace | Očekávaný a skutečný výsledek | Jak byla správnost ověřena | Co ukazují logy / je logování potřeba? |
| --- | --- | --- | --- |
| Úspěšné potvrzení | Rezervace potvrzena a zapsána do databáze. | Potvrzeno a oznámeno webovou aplikací. | Logy ukazují potvrzenou rezervaci, ale pro tento scénář nejsou zvlášť potřeba. |
| Konflikt odmítnut | Pokud si jeden klient rezervoval sedadla, druhý si je už rezervovat nemůže, zobrazí se chyba | Vznikly dvě rezervace, ale druhá byla vytvořena o něco později. | Log ukazuje expirovanou rezervaci  |
| Technické selhání a obnova | Během operace byla zastavena databáze. Požadavky čekaly, nic se neztratilo. Po opětovném spuštění databáze vše doběhlo a aplikace nespadla. | Zachycen log z konzole během testu. | Logy jsou zde potřeba: ukazují, kdy a kde k selhání došlo a jak se aplikace obnovila. |
| Restart aplikace | Aplikace byla zastavena a restartována. Dříve potvrzená rezervace zůstala uložena a nová rezervace byla vytvořena bez problémů. | Ve webovém UI zkontrolováno, že dříve rezervovaná sedadla zůstala po restartu obsazená, a vytvořena nová rezervace. | Logy jsou zde potřeba: ukazují přesné časy vypnutí a spuštění. |

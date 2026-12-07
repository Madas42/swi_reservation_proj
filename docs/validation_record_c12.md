# C12 — Proveďte validaci svého rezervačního systému

**Cíl:** zjistit, zda váš skutečný produkt umožňuje uživateli dosáhnout zamýšleného cíle. Navazujete na čtyři připravené validační postupy z C11.

## 1. Vyberte metodu a účastníka

Ponechte v projektu podklady pro všechny čtyři metody A–D z C11. Vyberte **nejméně jednu metodu nebo smysluplnou kombinaci** podle otázky, kterou potřebujete zodpovědět. Stručně zdůvodněte výběr. Pokud je to vhodné, zahrňte funkci, kterou deklarujete jako dokončenou.

Experiment proveďte alespoň s jedním člověkem **mimo váš tým, který dosud nezná vaši aplikaci**. Ideální je výměna účastníků mezi projektovými týmy. Můžete využít také jiného studenta, kolegu nebo známého, pokud dokáže převzít zamýšlenou uživatelskou roli. Uveďte, pokud jde pouze o zástupce cílového uživatele (proxy).

Můžete pracovat ve cvičení nebo samostatně mimo něj. Přítomnost vyučujícího není nutná. Účastník musí s účastí souhlasit; v evidenci stačí anonymní označení, např. P1. Nezaznamenávejte zbytečné osobní údaje.

**Vyplnění — náš případ:**

- **Vybraná metoda:** B – Rozhovor + použití.
- **Zdůvodnění výběru:** Ověřujeme funkci deklarovanou jako dokončenou a potřebujeme zodpovědět, jak uživatel rozumí průběhu vytvoření rezervace ve srovnání se skutečným chováním systému.
- **Funkce deklarovaná jako dokončená:** vytvoření rezervace včetně potvrzení (DRAFT → CONFIRMED).
- **Účastník:** P1 — kamarád/známý mimo tým, mimo IT, aplikaci dosud neznal; převzal roli návštěvníka kina; jde o **proxy** cílového uživatele; s účastí souhlasil; v evidenci anonymně jako P1, osobní údaje nevedeny.
- Podklady pro všechny čtyři metody A–D zůstávají v projektu v `validation_plan.md`.

## 2. Proveďte připravený postup na běžícím systému

Použijte vlastní plán C11, jeho předem stanovené podmínky, bezpečná testovací data a identifikovanou verzi aplikace. Případné změny protokolu zdůvodněte a zaznamenejte před provedením. Účastník dostává běžné uživatelské podklady, nikoli skrytý postup nebo očekávaný výsledek. Zaznamenejte případnou pomoc.

| Vybraná metoda | Co skutečně provedete a zaznamenáte |
|---|---|
| B – Rozhovor + použití | Připravených pět otevřených otázek a praktickou sondu na aplikaci; odpovědi a očekávání odděleně od výsledku použití. |

Při každém tvrzení o dokončení rezervace či jiné operace ověřte nezávisle relevantní uložený stav. Hláška na obrazovce, samotný názor nebo spokojenost účastníka není dostačující důkaz. Neúspěšný, neprovedený nebo blokovaný krok přiznejte; neoznačujte jej za úspěšný.

**Vyplnění — náš případ:**

- **Použitý plán C11:** `validation_plan.md`, sekce B (pět otevřených otázek + sonda).
- **Změna protokolu zaznamenaná před provedením:** sonda zúžena na samostatné vytvoření rezervace včetně potvrzení (bez vyhledání a zrušení existující rezervace). Zdůvodnění: ověřovanou deklarovanou funkcí je vytvoření včetně potvrzení; zrušení zůstává připraveno v plánech A, C a D.
- **Identifikovaná verze aplikace:** `main` @ `e4d5d2d` (Spring Boot 3.3.4, H2 souborová DB `./data/cinema-reservation`).
- **Podmínky a testovací data:** lokální běh `http://localhost:8080`, UI v angličtině, rozhovor v češtině; účastník dostal roli, cíl, URL aplikace a `../README.md` (nikoli skrytý postup ani očekávaný výsledek); zvolené promítání mělo 0 obsazených sedadel. Databáze nebyla předem čerstvě re-seedována (obsahovala rezervace z předchozích sezení) — přiznáno jako odchylka od plánovaných podmínek.
- **Skutečně provedeno a zaznamenáno:** pět připravených otázek položeno účastníkovi (otázky 1–3 až po sondě — přiznáno); sonda: účastník samostatně vytvořil rezervaci na 2 sedadla na promítání následujícího dne a potvrdil ji (čas 1 min 23 s, bez chyb); zaznamenány doslovné odpovědi, poskytnutá pomoc (dovysvětlení přepnutí na jiný den; ukázka obsazených sedadel) a reálný stav ověřený nezávisle.
- **Nezávislé ověření uloženého stavu:** readback v H2 DB — rezervace 768 existuje, status CANCELLED (průběh DRAFT → CONFIRMED → CANCELLED), v `reserved_seat` žádné řádky pro tuto rezervaci (sedadla uvolněna); vytvoření a potvrzení podloženo aplikačními logy. Neúspěšný ani blokovaný krok nenastal; účastník po sondě navíc samostatně rezervaci zrušil (krok mimo upravenou sondu).

## 3. Zapište výsledek do existujícího projektu

Použijte připravené formuláře C11. Stačí doplnit jeden stručný záznam s odkazy na skutečnou evidenci:

| Položka | Co doložit |
|---|---|
| Metoda a otázka | B – Rozhovor + použití. Zdůvodnění: ověřujeme funkci deklarovanou jako dokončenou (vytvoření rezervace včetně potvrzení) a srovnáváme, jak jí uživatel rozumí, se skutečným chováním systému. Odkaz na připravený protokol: `validation_plan.md`, sekce B. Změna protokolu zaznamenaná před provedením: sonda zúžena na vytvoření včetně potvrzení (zdůvodnění viz sekce 2). |
| Provedení | Datum: 2026-12-07. Testovaný commit: `main` @ `e4d5d2d`. Účastník: P1 (anonymní), mimo tým, role návštěvníka kina, proxy, se souhlasem. Podmínky: localhost:8080, anglické UI, rozhovor česky, účastník dostal roli, cíl, URL a `../README.md`; pomoc jen při úplné blokaci. Odchylky: otázky 1–3 až po sondě; databáze nečerstvě re-seedována; P1 zrušila rezervaci mimo sondu. |
| Výsledky | **Odpovědi (doslovně):** 1. „Vše jasné, orientovala jsem se dobře. Překvapená, že na aktuální den nebyl vypsaný žádný film (nový seed databáze, pro ten samý den je databáze čistá a na první den není žádné promítání), musela jsem si překliknout na jiný den." 2. „Vyhledání rezervace není možné, pouze v aktuálním okně při vytvoření rezervace. Její zrušení jasné a jednoduché." 3. „Databáze byla čistá, takže jsem si mohla vybrat, jaké jsem chtěla. Byla mi ukázána situace, kdy je promítání naplněno — obsazená sedadla si nemohu vybrat a jsou označena červeně." 4. „Žádné promítání aktuální den (muselo být dovysvětleno)." 5. „Rezervace byla vytvořena, viděla jsem všechny informace ohledně rezervace a jednoduše jsem ji mohla zrušit." **Pozorování a měření:** vytvoření rezervace na 2 sedadla a potvrzení za 1 min 23 s, bez chyb; váhání jen nad prázdným dnešním programem. **Pomoc:** dovysvětleno přepnutí na jiný den; tým ukázal obsazená sedadla u demo rezervace, která P1 sama neobjevila. **Očekávání a reálný stav:** čistá očekávání před použitím nebyla zaznamenána (otázky 1–3 až po sondě); reálný stav ověřen nezávisle v DB (rezervace 768: DRAFT → CONFIRMED → CANCELLED, sedadla uvolněna) a podložen logy. |
| Zjištění | Co fungovalo: vytvoření rezervace včetně potvrzení — P1 ho zvládla samostatně, rychle a bez chyb; zrušení označila za jasné a jednoduché a reálně ho provedla, sedadla se uvolnila. Co ne / tření: dnešní program je prázdný (definované chování seedu, promítání se plánují až od následujícího dne); existující rezervaci nelze vyhledat, jen z odkazu při vytvoření; obsazená sedadla P1 sama neobjevila. Tvrzení: výsledek podporuje deklarovanou funkci „vytvoření rezervace včetně potvrzení"; zpochybňuje předpoklad, že si uživatel najde svou existující rezervaci. |
| Rozhodnutí | Ponechat: flow vytvoření → potvrzení (funkční a srozumitelné). Změnit: výchozí pohled domovské stránky (nejbližší nadcházející promítání napříč dny, nebo seed i dnešních promítání) a zpřístupnění existující rezervace (např. podle e-mailu/ID) — aby uživatel nezůstal na prázdné stránce a rezervaci skutečně našel. Dále ověřit: reakci uživatele na obsazená sedadla (připravené metody A nebo C) a opakování metody B se záznamem očekávání před použitím. Aplikace nebyla po experimentu měněna; testovaná verze `e4d5d2d` zůstává aktuální. |
| Omezení | Jeden proxy účastník mimo tým — výsledek nelze generalizovat na ostatní uživatele. Očekávání před použitím nebyla zaznamenána; porovnání očekávání a skutečnosti je oslabeno. Sonda zúžená na vytvoření; zrušení ověřeno jen příležitostně; obsazená sedadla ukázána asistencí. Databáze nebyla čerstvě re-seedována (bez vlivu na zvolené promítání). Experiment neprokazuje kvantitativní spolehlivost, souběžný provoz, zátěž, chování bez pozorovatele ani dlouhodobý provoz. |

**Hotovo:** čtyři plány C11 (`validation_plan.md`) + skutečně provedený a vyhodnocený experiment C12 (tento záznam). Aplikace nebyla po experimentu změněna, takže testovaná verze `main` @ `e4d5d2d` zůstává aktuální a nic nezůstává neověřeno kvůli změnám po experimentu.

# C11 - Plan validace (CZ)

## Společné informace

| Položka | Váš údaj |
|---|---|
| Tým / repozitář | Tým / `https://github.com/Madas42/swi_reservation_proj` (`main`) |
| Verze / commit | `main` (a437a5e80b2fa8e5222911f65ee779bdf6b2f7c2) |
| Cílová role a skutečný účel produktu | Návštěvník kina / administrátor; rezervace sedadel na konkrétní promítání (bez VIP sedadel), schvalování rezervace administrátorem při více než 10 sedadlech |
| Podporované rozhraní a běžná dokumentace | Webové rozhraní na `http://localhost:8080/` (resp. lokální rozhraní / API), dokumentace v `README.md` a `docs/` |
| Prostředí, testovací data, přístupy a reset | Lokální prostředí s H2 databází (`./data/cinema-reservation`), výchozí seed data (1 sál se 40 sedadly, 3 filmy, nadcházející promítání); reset zastavením aplikace a obnovením/smazáním H2 dat před během |
| Jak nezávisle ověříme stav produktu | Kontrola záznamů v H2 DB (`reservation`, `reserved_seat`, `screening`, `seat`) a integrační testy (např. `ReservationPersistenceTest`) |
| Kdo může být proxy účastníkem, limity reprezentativnosti | Jiný student nebo člen týmu mimo přímé testování dané úlohy; neodpovídá plně běžným návštěvníkům kina, časovému tlaku ani reálnému souběžnému provozu více lidí |

## A - Pozorované uživatelské úlohy

- Validační otázka: Dokáže účastník bez návodu vytvořit běžnou rezervaci na konkrétní promítání a rozpoznat výsledek při souběžném pokusu o rezervaci stejných míst ve dvou oknech?
- Karta účastníka - úloha A1 (jen cíl, nikoli návod): Vyberte dostupné promítání a vytvořte rezervaci na několik volných sedadel (do 10 sedadel); na závěr popište, co se stalo.
- Karta účastníka - úloha A2 (nezávislá na A1): Na jiném vybraném promítání otevřete dvě okna, zkuste v obou paralelně rezervovat stejná místa a řekněte, jaký výsledek nastal u druhé rezervace.
- Počáteční stav a testovací data A1/A2: Spuštěná aplikace se seedovanými daty (1 sál se 40 sedadly, 3 filmy, promítání); v A1 jsou vybraná sedadla volná, v A2 jsou na zvoleném promítání sedadla na začátku volná pro souběžný střet ve dvou oknech.
- Co zaznamenáme (čas, chyby, pomoc, přesná slova): Čas na každou úlohu, chyby a hlášky zobrazené účastníkovi, poskytnutou pomoc/nápovědy, přesná slova při popisu stavu a chybové hlášky.
- Jak zní předem dané úspěšné dokončení obou úloh: V A1 účastník vytvoří rezervaci na zvolená sedadla a popíše její výsledek; v A2 při paralelní rezervaci ve dvou oknech alespoň druhá rezervace skončí odmítnutím kvůli obsazení míst s výzvou vybrat jiná sedadla a účastník tento výsledek správně popíše.
- Nezávislý oracle / readback: Kontrola tabulek `reservation` a `reserved_seat` v H2 DB po dokončení úlohy a ověření, zda sedadla drží jen jedna platná rezervace.
- Co metoda neprokáže: Neprokáže chování při rezervaci více než 10 sedadel, dlouhodobý provoz, reálnou síťovou/uživatelskou souběžnost ani shodu s chováním běžných návštěvníků.

## B - Strukturovaný rozhovor a použití

- Validační otázka: Jak účastník rozumí průběhu rezervace, situaci při rezervaci více než 10 sedadel se schválením administrátora a hlášce o již obsazených místech — a souhlasí to se skutečným chováním systému?
- Nevodící otevřené otázky (pět):
  1. Jak pro vás probíhá rezervace od výběru promítání až po konečný výsledek?
  2. Co podle vás znamená, když rezervace vyžaduje další krok ze strany administrátora?
  3. Jak si vysvětlujete situaci, kdy systém při rezervaci upozorní, že místa už jsou obsazená a máte vybrat jiná?
  4. Kde jste během práce narazili na nejasnost nebo informaci, která vám chyběla?
  5. Jak byste popsal/a, jaký je výsledek vaší akce v systému?
- Navazující reálná úloha / sonda s produktem: Účastník samostatně provede rezervaci na vybrané promítání včetně případu s více než 10 sedadly a sleduje, jak se rezervace chová dále.
- Způsob záznamu výroků a očekávání: Doslovný záznam odpovědí na pět otázek, zápis očekávání účastníka před akcí a porovnání se skutečným chováním aplikace.
- Jak zvlášť zkontrolujeme tvrzení o dokončení v produktu: Při každém tvrzení účastníka, že je rezervace vytvořena, schválena nebo odmítnuta, ověříme skutečný stav v H2 DB (`reservation`, `reserved_seat`) a opakovaným dotazem/pohledem do systému.
- Co metoda neprokáže: Neprokáže kvantitativní spolehlivost v provozu, chování při vysoké zátěži ani to, jak by účastník postupoval bez přítomnosti pozorovatele.

## C - Scénářové akceptační posouzení

| Scénář / uživatelský význam | Předem dané akceptační podmínky | Karta pro účastníka / námitky | Jak ověříme reálný výsledek |
|---|---|---|---|
| C1: Paralelní rezervace ve dvou oknech a konflikt obsazených míst | Při souběžné rezervaci stejných míst ve dvou oknech nelze obě potvrdit na stejné promítání; druhá rezervace vrátí chybu obsazených míst s výzvou vybrat jiná | Rezervujete místa na promítání současně ve dvou oknech. Námitka: „Když jsem místa vybíral v obou oknech najednou, čekal jsem, že se to buď zamkne hned, nebo projdou obě.“ | Kontrola záznamů v `reservation` a `reserved_seat` v H2 DB + ověření chybové hlášky u druhé rezervace |
| C2: Rezervace více než 10 sedadel a potvrzení administrátorem | Rezervace s více než 10 sedadly vyžaduje potvrzení administrátorem a nestane se platně potvrzenou bez jeho potvrzení | Chcete rezervovat větší skupinu (více než 10 míst) na jedno promítání. Námitka: „Nechápu, proč u 11 míst nestačí samotné odeslání a musí to potvrdit administrátor.“ | Kontrola stavu rezervace a přiřazených sedadel v H2 DB před a po potvrzení administrátorem |

- Jak účastník posoudí vhodnost pro použití: Účastník po scénářích slovně a na krátké škále zhodnotí srozumitelnost a vhodnost chování pro danou situaci a řekne, za jakých podmínek by postup přijal nebo odmítl.
- Co metoda neprokáže (např. formální zákaznické schválení): Nepředstavuje formální zákaznické schválení (sign-off), neověřuje provozní/bezpečnostní požadavky ani nasazení v ostrém provozu.

## D - Krátký pilot

- Validační otázka: Jak systém obstojí při plynulém sledu běžných požadavků, souběžné rezervace ve dvou oknech a rezervace více než 10 sedadel v krátkém pilotu?
- Karta účastníka - realistický pracovní příběh v souvislém textu: Začíná prodej lístků na večerní promítání a přicházejí různé požadavky na místa. Nejprve odbavujete běžnou rezervaci na několik míst, poté řešíte situaci, kdy se stejná místa na promítání zkoušejí rezervovat paralelně ve dvou oknech, a nakonec přichází požadavek na více než 10 sedadel, který vyžaduje potvrzení administrátorem. Postupujte přirozeně a při nejasnostech nahlas řekněte, co právě děláte a proč.
- Počáteční podmínky, délka a běžná dokumentace: Připravené seedované prostředí, délka cca 15–20 minut; k dispozici běžná dokumentace (`README.md`, `docs/`) a běžící aplikace.
- Co se má v příběhu postupně změnit (bez technického návodu pro účastníka): Nejdříve běžná rezervace do 10 sedadel, pak paralelní pokus o rezervaci stejných míst ve dvou oknech s chybou obsazených míst a nutností vybrat jiná, nakonec rezervace více než 10 sedadel vyžadující potvrzení administrátorem.
- Co a kdy budeme pozorovat: Průběžně během celého běhu sledujeme reakce při přechodu mezi běžnou rezervací, chybou ze dvou oken a rezervací nad 10 sedadel, místa váhání a práci s dokumentací.
- Jaký skutečný stav ověříme v klíčových bodech: Po každé fázi příběhu zkontrolujeme skutečný stav v H2 DB (`reservation`, `reserved_seat`) a viditelný výsledek v aplikaci.
- Dvě stručné otázky pro závěrečný debrief:
  1. Která část příběhu pro vás byla nejméně jasná a proč?
  2. Co by bylo potřeba upřesnit, abyste se na tento postup v praxi spolehl/a?
- Co se v simulaci nedá prokázat: Nedá se prokázat dlouhodobý provoz, skutečný souběžný provoz více nezávislých uživatelů, zátěž špičky ani reakce na výpadky prostředí.

## Před C12

- [x] Každá metoda odpovídá skutečné existující aplikaci.
- [x] Účastnické podklady neobsahují skrytý správný postup ani oracle.
- [x] Interní očekávání jsou stanovena předem; při tvrzeném dokončení máme readback.
- [x] Je možné aplikaci a seed data bezpečně připravit.
- [x] Jsou uvedeny limity všech čtyř metod a účastníka.
- [x] Plán je uložen pod identifikovatelnou verzí/commitem.
- [x] **Skutečné výsledky jsou prázdné (`NOT RUN`).**

**Metoda/metody, které se opravdu provedou na C12:** upřesní cvičící později.

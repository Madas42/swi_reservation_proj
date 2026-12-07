# C11 - Plan validace (CZ)

## Společné informace

| Položka | Váš údaj |
|---|---|
| Tým / repozitář | Tým / `https://github.com/Madas42/swi_reservation_proj` (`main`) |
| Verze / commit | `main` (a437a5e80b2fa8e5222911f65ee779bdf6b2f7c2) |
| Cílová role a skutečný účel produktu | Návštěvník kina / administrátor; vytvoření a zrušení rezervace sedadel na konkrétní promítání |
| Podporované rozhraní a běžná dokumentace | Webové rozhraní na `http://localhost:8080/` (resp. lokální rozhraní / API), dokumentace v `../README.md` a `docs/` |
| Prostředí, testovací data, přístupy a reset | Lokální prostředí s H2 databází (`./data/cinema-reservation`), výchozí seed data (1 sál se 40 sedadly, 3 filmy, nadcházející promítání); reset zastavením aplikace a obnovením/smazáním H2 dat před během |
| Jak nezávisle ověříme stav produktu | Kontrola záznamů v H2 DB (`reservation`, `reserved_seat`, `screening`, `seat`) a integrační testy (např. `ReservationPersistenceTest`) |
| Kdo může být proxy účastníkem, limity reprezentativnosti | Jiný člen týmu; neodpovídá plně běžným návštěvníkům kina, časovému tlaku ani reálnému souběžnému provozu více lidí |

## A - Pozorované uživatelské úlohy

- Validační otázka: Dokáže účastník bez návodu vytvořit běžnou rezervaci na konkrétní promítání a v samostatném úkolu zrušit existující rezervaci?
- Karta účastníka - úloha A1 (jen cíl, nikoli návod): Vyberte dostupné promítání a vytvořte rezervaci na několik volných sedadel; na závěr popište, co se stalo.
- Karta účastníka - úloha A2 (nezávislá na A1): Vyhledejte předem připravenou existující rezervaci a zrušte ji; na závěr popište, co se stalo.
- Počáteční stav a testovací data A1/A2: Spuštěná aplikace se seedovanými daty (1 sál se 40 sedadly, 3 filmy, promítání); v A1 jsou vybraná sedadla volná, pro A2 je v systému předem připravená platná rezervace s přiřazenými sedadly.
- Co zaznamenáme (čas, chyby, pomoc, přesná slova): Čas na každou úlohu, chyby a hlášky zobrazené účastníkovi, poskytnutou pomoc/nápovědy, přesná slova při popisu stavu a výsledku.
- Jak zní předem dané úspěšné dokončení obou úloh: V A1 účastník vytvoří rezervaci na zvolená sedadla a popíše její výsledek; v A2 účastník zruší předem připravenou rezervaci, místa se uvolní a účastník tento výsledek správně popíše.
- Nezávislý oracle / readback: Kontrola tabulek `reservation` a `reserved_seat` v H2 DB po každé úloze a ověření, zda v A1 vznikla platná rezervace a v A2 byla rezervace zrušena a sedadla uvolněna.
- Co metoda neprokáže: Neprokáže chování systému při vysoké zátěži a souběžném přístupu velkého množství uživatelů.

## B - Strukturovaný rozhovor a použití

- Validační otázka: Jak účastník rozumí průběhu vytvoření a zrušení rezervace a hlášce o již obsazených místech — a souhlasí to se skutečným chováním systému?
- Nevodící otevřené otázky (pět):
  1. Jak pro vás probíhá vytvoření rezervace od výběru promítání až po konečný výsledek?
  2. Jak vnímáte postup při vyhledání a zrušení existující rezervace a co se podle vás v tu chvíli stane se sedadly?
  3. Jak si vysvětlujete situaci, kdy systém při rezervaci upozorní, že místa už jsou obsazená a máte vybrat jiná?
  4. Kde jste během práce narazili na nejasnost nebo informaci, která vám chyběla?
  5. Jak byste popsal/a, jaký je výsledný stav vaší rezervace v systému po dokončení akce?
- Navazující reálná úloha / sonda s produktem: Účastník samostatně vytvoří rezervaci na vybrané promítání, následně vyhledá existující rezervaci a zruší ji, přičemž sleduje, jak systém reaguje.
- Způsob záznamu výroků a očekávání: Doslovný záznam odpovědí na pět otázek, zápis očekávání účastníka před akcí a porovnání se skutečným chováním aplikace.
- Jak zvlášť zkontrolujeme tvrzení o dokončení v produktu: Při každém tvrzení účastníka, že je rezervace vytvořena nebo zrušena, ověříme skutečný stav v H2 DB (`reservation`, `reserved_seat`) a opakovaným dotazem/pohledem do systému.
- Co metoda neprokáže: Neprokáže kvantitativní spolehlivost v provozu, chování při vysoké zátěži ani to, jak by účastník postupoval bez přítomnosti pozorovatele.

## C - Scénářové akceptační posouzení

| Scénář / uživatelský význam | Předem dané akceptační podmínky | Karta pro účastníka / námitky | Jak ověříme reálný výsledek |
|---|---|---|---|
| C1: Běžná rezervace volných sedadel na promítání | Při výběru volných sedadel na zvolené promítání se rezervace úspěšně vytvoří a vybraná sedadla se označí jako obsazená | Potřebujete pro návštěvníka vytvořit běžnou rezervaci na konkrétní večerní promítání. Námitka: „Nebylo mi hned jasné, jestli po odeslání rezervace jsou místa skutečně závazně uložená.“ | Kontrola záznamů v `reservation` a `reserved_seat` v H2 DB + ověření stavu sedadel v aplikaci |
| C2: Zrušení existující rezervace a uvolnění sedadel | Po zrušení existující rezervace se stav rezervace změní na zrušenou a původně rezervovaná sedadla jsou opět volná pro další rezervaci | Zákazník mění plány a potřebujete zrušit jeho existující rezervaci na promítání. Námitka: „Nebylo mi hned jasné, jestli po zrušení rezervace jsou místa opravdu hned volná pro dalšího návštěvníka.“ | Kontrola stavu rezervace a uvolněných sedadel v `reservation` a `reserved_seat` v H2 DB po zrušení rezervace |

- Jak účastník posoudí vhodnost pro použití: Účastník po scénářích slovně a na krátké škále zhodnotí srozumitelnost a vhodnost chování pro danou situaci a řekne, za jakých podmínek by postup přijal nebo odmítl.
- Co metoda neprokáže (např. formální zákaznické schválení): Nepředstavuje formální zákaznické schválení (sign-off), neověřuje provozní/bezpečnostní požadavky ani nasazení v ostrém provozu.

## D - Krátký pilot

- Validační otázka: Jak systém obstojí při plynulém sledu běžné rezervace a zrušení existující rezervace v krátkém pilotu?
- Karta účastníka - realistický pracovní příběh v souvislém textu: Začíná prodej lístků na večerní promítání a přicházejí různé požadavky na místa. Nejprve odbavujete běžnou rezervaci na několik volných míst a poté přichází požadavek na zrušení existující rezervace. Postupujte přirozeně a při nejasnostech nahlas řekněte, co právě děláte a proč.
- Počáteční podmínky, délka a běžná dokumentace: Připravené seedované prostředí, délka cca 15–20 minut; k dispozici běžná dokumentace (`../README.md`, `docs/`) a běžící aplikace.
- Co se má v příběhu postupně změnit (bez technického návodu pro účastníka): Nejdříve běžná rezervace volných sedadel, poté zrušení existující rezervace a uvolnění jejích míst.
- Co a kdy budeme pozorovat: Průběžně během celého běhu sledujeme reakce při přechodu mezi běžnou rezervací a zrušením rezervace, místa váhání a práci s dokumentací.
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


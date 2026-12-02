# Závěrečné odevzdání projektu SWI

[Zadání SWI Final](assigments/SWI_Final_Submission_Students/Final_Project_Submission_CZ_EN.md)
· [Stav produktu](#2-stav-produktu)
· [Schvalování rezervace](#3-deklarovaná-dokončená-funkcionalita)
· [Výstupy C01–C12](#4-index-výstupů-c01c12)
· [Technické zhodnocení](#5-závěrečné-technické-zhodnocení)

## 1. Identifikace

- **Projekt:** Rezervační systém sportovišť. [Účel a rozsah](docs/requirements/overview.md)
- **Tým a skupina cvičení:** Doplnit oficiální označení týmu a skupiny.
- **Členové:** Jakub Petrov (`PET0471`), Filip Matůš (`MAT0508`),
  Patrik Vachník (`VAC0289`). [Schválení baseline týmem](docs/history/baseline-approval.md)
- **Repozitář:** [Filipm64/sport_reservation](https://github.com/Filipm64/sport_reservation).
- **Verze produktu doložená v tomto přehledu:** [`13ee506`](https://github.com/Filipm64/sport_reservation/commit/13ee506515c5f7671d8179c5ef3c47794f2256d8).
  Finální commit doplnit před odevzdáním zipu.
- **Instalace, spuštění a testy:** Python 3.14, [závislosti](requirements.txt)
  a souborová SQLite. [README — instalace a migrace](README.md#spuštění-z-kořene-projektu)
  · [README — verifikace](README.md#reprodukovatelné-ověření)
  · [automatizované kontroly](README.md#automatické-ověření-a-github-ci)
- **Testovací data a konfigurace:** Postup C11 vytváří izolovanou SQLite,
  dva testovací účty, dvě sportoviště a připravenou rezervaci. Automatické
  testy připravují vlastní data. [Příprava a reset dat](docs/history/evidence-and-evolution.md#testovací-prostředí-c11)
  · [automatické ověření](scripts/check.py)

## 2. Stav produktu

Hodnocení `YES` se vztahuje k uvedenému rozsahu a doložené verifikaci
verze výše. Stav uživatelské validace je uveden u [C12](#c12).

| Funkce / pravidlo | Specifikováno | Navrženo | Implementováno | Ověřeno | Důkaz nebo známá mezera |
| --- | --- | --- | --- | --- | --- |
| Create Reservation | YES | YES | YES | YES | [REQ-01 / OP-01](docs/requirements/create-reservation.md) · [návrh, kód a testy](docs/verification/coverage.md#req-01) |
| Check Availability | YES | YES | YES | YES | [REQ-02 / OP-02](docs/requirements/check-availability.md) · [vazby a testy](docs/verification/coverage.md#req-02) |
| Confirm Reservation | YES | YES | YES | YES | Potvrzení probíhá při Create pro sportoviště bez schvalování, jinak při Approve. Historický samostatný krok OP-03 byl odstraněn. [Aktuální REQ-03](docs/requirements/confirm-reservation.md) · [změna životního cyklu](docs/verification/reservation-lifecycle.md) · [vazby a testy](docs/verification/coverage.md#req-03) |
| Cancel Reservation | YES | YES | YES | YES | [REQ-05 / OP-04](docs/requirements/cancel-reservation.md) · [vazby a testy](docs/verification/coverage.md#req-05) · [storno lhůta C09](docs/verification/c09-release-record.md#5-provedená-implementace-a-její-ověření--krok-2) |
| Approve Reservation a schvalovací proces C02 v0.2 | YES | YES | YES | YES | [REQ-06 / OP-05](docs/requirements/approve-reservation.md) · [REQ-11 — fronta správce](docs/requirements/staff-approval-queue.md) · [testy schválení](docs/verification/coverage.md#req-06) |
| Exkluzivita při souběhu | YES | YES | YES | YES | [BR-02 — vyloučení potvrzeného překryvu](docs/requirements/business-rules.md#br-02) · [REQ-04 — transakce a testy nad SQLite](docs/verification/coverage.md#req-04) |
| Katalog, registrace, přihlášení a vlastní rezervace | YES | YES | YES | YES | [REQ-07 až REQ-11 — návrh a verifikace portálu](docs/verification/portal-requirements.md) |
| Hodinový rozvrh a provozní doba | YES | YES | YES | YES | [REQ-12 — výběr termínu](docs/verification/coverage.md#req-12) · [REQ-13 — provozní doba](docs/verification/coverage.md#req-13) · [provedené testy](docs/verification/weekly-operating-hours.md) |

## 3. Deklarovaná dokončená funkcionalita

**Schvalování rezervace správcem (OP-05 / REQ-06).** Správce potřebuje
rozhodnout, zda čekající žádost získá termín. Úspěšné schválení uloží
`CONFIRMED`, zablokuje termín a ve stejné transakci zamítne překrývající
se čekající žádosti pro stejné sportoviště.

[Scénáře OP-05](docs/requirements/approve-reservation.md) pokrývají
schválení, zamítnutí, odmítnutí bez oprávnění, neplatný stav, expiraci při
začátku, nedostupnost, neplatný čas a kolizi. [REQ-04](docs/requirements/prevent-double-booking.md)
doplňuje souběh a ochranu proti dvojí alokaci.

| Artefakt nebo tvrzení | Přesný odkaz a umístění |
| --- | --- |
| Požadavky, scénáře, podmínky úspěchu | [OP-05 — hlavní a alternativní scénáře, příklady ověření](docs/requirements/approve-reservation.md) · [REQ-11 — přehled správce](docs/requirements/staff-approval-queue.md) |
| Případy užití, aktivita, stavy a invarianty | Historická [mapa use cases v0.2](docs/assets/diagrams/use-case-v0.2.svg) a [diagram aktivity v0.2](docs/assets/diagrams/reservation-activity-v0.2.svg). Aktuální [stavový diagram G3](docs/design/reservation-lifecycle.md), [BR-02 — exkluzivita](docs/requirements/business-rules.md#br-02), [BR-06 — souběh](docs/requirements/business-rules.md#br-06), [BR-07 — expirace](docs/requirements/business-rules.md#br-07) a [BR-08 — konkurenti](docs/requirements/business-rules.md#br-08). |
| Architektura a rozhodnutí | [ODP-05 a ODP-08](docs/architecture/responsibilities.md#významné-odpovědnosti) · [G2 — vlastnictví v aplikaci](docs/architecture/static-structure.md#hlavní-vlastník-každé-odpovědnosti) · [G4 — runtime a databáze](docs/architecture/runtime-deployment.md#mapování-prvků-z-g2) · [ADR-01 — volba společné části aplikace](docs/architecture/decisions/ADR-001-reservation-coordination.md#adr-01--má-potvrzování-a-schvalování-rezervací-řídit-společná-část-aplikace-nebo-samostatná-služba) |
| Sekvence a třídy | [H1 — sekvence schválení](docs/design/approval-sequence.md) · [H2 — návrhový třídní diagram](docs/design/design-classes.md) · [mapování na kód](docs/design/design-classes.md#mapování-na-realizovaný-kód) |
| Detailní návrh | [Kontrakt Approve](docs/design/detailed-design.md#kontrakt-approve) · [algoritmus, hranice transakce a rollback](docs/design/detailed-design.md#algoritmus-potvrzení) |
| Implementace a uložený stav | Web [`reservation_action`](sport_booking/reservations/web_views.py#L257) a API [`ReservationEndpoint.approve`](sport_booking/reservations/api.py#L92) volají službu [`ReservationService.approve`](sport_booking/reservations/services.py#L57). Oprávnění kontroluje [`IdentityAccess.require_approver`](sport_booking/reservations/identity.py#L22). Uložení zajišťuje [`DjangoDataStore`](sport_booking/reservations/persistence.py#L32) přes [`save`](sport_booking/reservations/persistence.py#L144). |
| Pozitivní verifikace | [Web: přechod z čekající do potvrzené](sport_booking/reservations/test_portal.py#L91) · [API: čekající žádost neblokuje termín](sport_booking/reservations/tests.py#L181) · [zamítnutí překrývajícího konkurenta](sport_booking/reservations/test_portal.py#L146) |
| Negativní a hraniční verifikace | [Zamítnutí správcem a odmítnutí běžného účtu](sport_booking/reservations/tests.py#L216) · [přesná hranice expirace](sport_booking/reservations/tests.py#L305) · [souběžná schválení](sport_booking/reservations/test_concurrency.py#L73) · [další případy REQ-06](docs/verification/coverage.md#req-06) |
| Provedené testy a kontrola výsledku | Dne 2. 12. 2026 prošlo na revizi `13ee506` lokálně všech 123 testů bez přeskočení a CI na stejném commitu doběhlo úspěšně. Testy kontrolují očekávanou HTTP odpověď, stav znovu načtený z DB a u souběhu právě jednu potvrzenou alokaci. [CI pro `13ee506`](https://github.com/Filipm64/sport_reservation/actions/runs/46877576957) · [archivovaný lokální běh C09](docs/verification/evidence/c09-automation.log) |
| Související nálezy a změny | [C06 — F2, uložená expirace](docs/history/evidence-and-evolution.md#f2--chování-při-expiraci-v-c05-dd) · [C06 — F3, odpovědnosti v H1/H2](docs/history/evidence-and-evolution.md#f3--kdo-kontroluje-deadline-v-h1h2) · [aktuální změna životního cyklu](docs/verification/reservation-lifecycle.md) · [storno po schválení C09](docs/requirements/cancel-reservation.md#nastavení-a-zachování-storno-podmínek--c09) · [plán pilotu D](docs/history/evidence-and-evolution.md#d--krátký-realistický-pilot) |

**Omezení ověření:** Souběh je doložen na SQLite. Jiný databázový backend
ani zátěžové chování nejsou ověřeny. Expirace se kontroluje při operaci
a lze ji spustit příkazem; plánované spuštění není nakonfigurováno.
Uživatelská validace je otevřená v [C12](#c12).
[Provozní mapování](docs/architecture/runtime-deployment.md#spuštění-a-hranice)
· [rizika R-01 a R-02](docs/history/evidence-and-evolution.md#registr-rizik--c07c08)

## 4. Index výstupů C01–C12

| Cvičení | Artefakty, verze a stav |
| --- | --- |
| C01 — Project Frame, review, spike a walking skeleton | [Původní Project Frame (`3be89b6`)](https://github.com/Filipm64/sport_reservation/blob/3be89b6/docs/intent-and-change.md) · [zadání spike v issue #1](https://github.com/Filipm64/sport_reservation/issues/1) · [implementace, testy a schválení PR #2](https://github.com/Filipm64/sport_reservation/pull/2) · [výsledky spike](docs/history/evidence-and-evolution.md#c01-engineering-spike). Aktuální skeleton Create → validace → uložení → vrácení ID má [návod API](README.md#api-a-předvedení), [test vytvoření a neplatného intervalu](sport_booking/reservations/tests.py#L147) a [test načtení uložené žádosti podle vráceného ID](sport_booking/reservations/tests.py#L156). |
| C02 — specifikace a ověření | [Baseline v0.1 (`2c3c00c`)](docs/history/baseline-v0.1.md) · [baseline v0.2 (`bfd2ff2`), změna schvalování](docs/history/baseline-v0.2.md) · [schválení](docs/history/baseline-approval.md) · [provedená verifikace](docs/history/evidence-and-evolution.md#evidence-c02-specifikace--běžící-aplikace) |
| C03–C04 — architektura a konformance | [Historická změna AS-IS → TO-BE](docs/history/as-is-to-be-delta.md) · [architektonické drivery](docs/architecture/drivers.md) · [ADR-01](docs/architecture/decisions/ADR-001-reservation-coordination.md) · [realizace C03](docs/history/evidence-and-evolution.md#evidence-c03-návrh--realizace-a-ověření) · [L1 chování](docs/verification/behavior.md) · [L2 architektura](docs/verification/architecture-rules.md) · [kontrola konzistence pohledů I](docs/verification/cross-view-check.md). Samostatný výstup C04 se podle finálního zadání nevyžaduje. |
| C05 — detailní návrh a odvozené testy | [Detailní návrh](docs/design/detailed-design.md) · [H1](docs/design/approval-sequence.md) · [H2](docs/design/design-classes.md) · [tehdejší provedené testy a shoda návrhu s kódem](docs/history/evidence-and-evolution.md#c05-dd-verification-evidence) · [aktuální vazby REQ-06](docs/verification/coverage.md#req-06) |
| C06 — externí hodnocení a vypořádání | [Přijaté nálezy F1–F3 a jejich rozhodnutí](docs/history/evidence-and-evolution.md#c06--reakce-na-externí-hodnocení) pro baseline `4bb9ebc`, opravy [`431b7da`](https://github.com/Filipm64/sport_reservation/commit/431b7da). Hodnocení jiného týmu vypracované naším týmem se zatím nepodařilo dohledat. |
| C07/C08 (CP1) — technické review, rizika a status report | [A — doložená reakce na technické nálezy](docs/history/evidence-and-evolution.md#c06--reakce-na-externí-hodnocení) · [B — registr rizik R-01 až R-04](docs/history/evidence-and-evolution.md#registr-rizik--c07c08) · [C — chybějící původní report](#c07) |
| C08 — řízená změna | [CR-C08-01 — podmínky, dopady, varianty a schválené rozhodnutí](docs/requirements/C08-change-request.md) · [baseline a dva skutečně provedené integrační testy](docs/verification/c08-cancellation-baseline.md) |
| C09 — implementace, CI a release | [Rozsah a integrační ověření](docs/verification/c09-release-record.md) · [verzovaný before → after diff](https://github.com/Filipm64/sport_reservation/compare/ae698d9...6dcf2bd) · [CI pro after `6dcf2bd`](https://github.com/Filipm64/sport_reservation/actions/runs/44141510936) · [zbývající release evidence](#c09) |
| C10 — provozní situace a logy | [Čtyři skutečně provedené pokusy, kontrola stavu a výřezy logů](docs/history/evidence-and-evolution.md#c10--provozní-situace-a-logy) na `6dcf2bd`: potvrzení, kolize, výpadek databáze a restart. |
| C11 — příprava validace | [Čtyři validační protokoly A–D](docs/history/evidence-and-evolution.md#c11--plán-uživatelské-validace) · [účastnické karty](docs/history/c11-participant-materials.md) · [ověřený start a reset](docs/history/evidence-and-evolution.md#testovací-prostředí-c11) |
| C12 — uživatelská validace | [Zpětná vazba P1 a samostatné technické ověření](docs/history/evidence-and-evolution.md#c12--záznam-uživatelské-validace) · [stav a chybějící evidence](#c12) |

### C07

**Chybí původní šestislidový status report (část C).** Je potřeba dohledat
a přiložit původní soubor nebo jeho dostupný export a odkázat na konkrétní
slidy. Pro část A jsou dohledatelné vypořádání technických nálezů a související
důkazy v oddílu [reakce na C06](docs/history/evidence-and-evolution.md#c06--reakce-na-externí-hodnocení).
[Zadání C07/C08](assigments/SWI_C07_C08_Assignment_CZ_EN_FINAL.html)

### C09

**Chybí doložené peer review implementace, čistý checkout a reprodukce
jiným členem týmu, identifikace release artefaktu a rozhodnutí o release
kandidátovi.** Záznam C09 zachycuje dřívější stav s CI `NOT RUN`.
Navazující [skutečný běh CI pro `6dcf2bd`](https://github.com/Filipm64/sport_reservation/actions/runs/44141510936)
skončil úspěšně. Do release evidence doplnit odkaz a dostupný výpis
CI. Výsledek automatizace dokládá také [lokální log](docs/verification/evidence/c09-automation.log).
Ruční vizuální kontrola změněného webu C09 zůstává v release záznamu
označená `NOT RUN`.
[Otevřené kroky v záznamu C09](docs/verification/c09-release-record.md#co-tento-výsledek-ještě-neuzavírá)

### C12

**Pilot proběhl podle očekávání.** Podle [záznamu C12](docs/history/evidence-and-evolution.md#c12--záznam-uživatelské-validace)
P1 na revizi `13ee506` dokončil pilot bez pomoci, včetně storna.
Po stornu tým v databázi ověřil stav rezervace P1 `CANCELLED`.
Všechny tři uložené stavy a dostupnost dokládá samostatný technický běh.
[Zadání C12](assigments/SWI_Final_Submission_Students/C12_Validation_Execution_CZ_EN.md)

## 5. Závěrečné technické zhodnocení

- **Co lze předvést.** Lokální web a API pokrývají vytvoření rezervace,
  kontrolu dostupnosti, potvrzení, schvalování a storno. Zásadní případy
  včetně souběhu a práce s uloženým stavem dokládají [testy](docs/verification/coverage.md)
  a [výsledky CI](https://github.com/Filipm64/sport_reservation/actions/runs/46877576957).
- **Hlavní technické rozhodnutí.** Jedna rezervační služba sdílí pravidla
  pro Create a Approve a chrání rozhodnutí o alokaci transakcí. SQLite
  v režimu `IMMEDIATE` serializuje zápisy celé databáze, což omezuje
  souběžnou propustnost. Přenos záruky exkluzivity na jiný backend
  vyžaduje nové ověření. [ADR-01](docs/architecture/decisions/ADR-001-reservation-coordination.md)
  · [G4](docs/architecture/runtime-deployment.md)
- **Co zbývá.** Doplnit identifikaci týmu a finální verze, dohledat
  [původní report C07](#c07) a uzavřít [release evidenci C09](#c09).
  Bez nezávislé reprodukce
  chybí druhý doložený průchod instalačním postupem.
- **Rozhodnutí pro finální odevzdání: `HOLD`.** Aktuální revize je
  technicky předveditelná a automaticky ověřená. Stav `HOLD` platí pro
  kompletní odevzdávací ZIP, dokud zůstávají otevřené povinné položky
  výše a není identifikován obsah finálního archivu.

# Changelog

## [Unreleased]

**11 / 71 minor entries** <!-- pending-tally -->

### DEPLOY: feat/migrate-team-family · 20261130-191817Z

The specialists now load under their new plugin names, `dkj-specialists-*`, and the specialists folder
moved from `.claude/specialists/` to `.dkj/dkj-specialists/`. Nothing changes in what the app does.

**Score:** 1

#### What makes this deploy extra special

N/A -- nobody who uses this app can see it; it changes how the specialists load in this repo only.

**Score:** N/A

#### Pull Request

Migrate to the dkj-specialists team-family names (dkj-marketplace #4618)

[PR #135](https://github.com/DKJ-Solutions/dkj-recipes/pull/135)

---

### DEPLOY: feat/126-own-items-storage · 20261119-115254Z

Own shopping-list items can now be stored on the device, ready for the list page to use in #127.
Nothing changes on screen yet. The repo also has its first unit tests: `npm test`, run in CI.

Nothing visible yet; it prevents the list UI in #127 from shipping storage bugs (lost items, ticks
landing on the wrong line) that no test would catch.

**Score:** 1

#### What makes this deploy extra special

N/A

**Score:** N/A

#### Pull Request

Storage helpers for own list items, with unit tests

[PR #132](https://github.com/DKJ-Solutions/dkj-recipes/pull/132)

---

### DEPLOY: fix/130-house-style-v7 · 20261117-211542Z

The app follows the brand book at v7.0.0 again. The house style files are the current ones, retired
colour and size names have their successors, and type weights come from the house scale. The app looks
slightly different: regular text is weight 500 instead of 400, emphasis goes from 600 to 700, and the
headings that read the retired 18px step now take the 16px `h3`.

**Score:** 2

#### What makes this deploy extra special

People using the app see the small weight and size changes above, but nothing works differently.

**Score:** 2

#### Pull Request

Bring the house style up to the brand book at v7.0.0

[PR #131](https://github.com/DKJ-Solutions/dkj-recipes/pull/131)

---

### DEPLOY: fix/migrate-dkj-repo-workflow-v7 · 20261117-205055Z

Migrated to dkj-marketplace v7.0.0: the workflow plugin is now `dkj-repo-workflow` (with `dkj-repo-workflow-dkj`
and the new `dkj-subagents-developers` team), the workflow folder moved to `.dkj/dkj-repo-workflow/`, and
every CI runner and gate caller is pinned to v7.0.0. The pilot's findings on the release note are
DKJ-Solutions/dkj-marketplace#4251, DKJ-Solutions/dkj-marketplace#4252 and
DKJ-Solutions/dkj-marketplace#4253.

For whoever works in this repo: sessions load the v7 plugins and their twenty-one specialists again,
and the slash commands are now `/dkj-repo-workflow:*` and `/dkj-subagents-developers:*`.

**Score:** 4

#### What makes this deploy extra special

Nothing changes in the recipe app itself; its users take nothing from this.

**Score:** N/A

#### Pull Request

Migrate to dkj-marketplace v7.0.0 (dkj-repo-workflow)

[PR #129](https://github.com/DKJ-Solutions/dkj-recipes/pull/129)

---

### DEPLOY: docs/123-offline-teststappen · 20261111-200232Z

The README now carries a five-step offline test for the phone, and a desktop variant, to rerun after
any change to the service worker, the layout that registers it or the manifest.

**Score:** 2

#### What makes this deploy extra special

N/A

**Score:** N/A

#### Pull Request

Write the repeatable offline test steps in the README

[PR #125](https://github.com/DKJ-Solutions/dkj-recipes/pull/125)

---

### DEPLOY: feat/107-priya-uma-adopteren · 20261111-154505Z

De specialisten van plugin v6.14.0 zijn geadopteerd: Priya (Product Owner) en Uma (UX) hebben een
lens, Cody, Tycho en Sebastian kregen hun tech-lead-, QA-lead- en privacyhelft, en
`.claude/specialists/SPECIALISTS.md` heeft nu een volledige roster met de routering voor het
rollenspel. De drie lege lenzen van verdwenen specialisten zijn weg; de roster-check is groen.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen de werkwijze van de specialisten in deze repo; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Adopt Priya and Uma from plugin v6.14.0

[PR #117](https://github.com/DKJ-Solutions/dkj-recipes/pull/117)

---

### DEPLOY: docs/73-evaluatie-akkoord · 20261111-153858Z

Het antwoord van de klant op de lanceringsdag van het rollenspel is vastgelegd: het bureau factureert de
ingehouden 5 procent, er komt een onderhoudscontract na de garantie, en versie 1.1 begint met meten met
toestemming. Daarmee is fase 5 rond, en het hele project. Vastgelegd in
`docs/studio-hellofresh/26-lancering-en-evaluatie.md` en het logboek.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Record the client's answers on the role-play's launch and evaluation

[PR #116](https://github.com/DKJ-Solutions/dkj-recipes/pull/116)

---

### DEPLOY: docs/73-lancering-voorbereid · 20261111-152839Z

De lanceringsdag van het rollenspel is gespeeld tot het woord van de klant: de review zonder afwijzing,
Thuiskok op 11 mei 2027 in beide stores, de eerste twee weken, het project tegen het plan en wat het team
leerde. Drie vragen liggen bij de klant. Vastgelegd in `docs/studio-hellofresh/26-lancering-en-evaluatie.md`,
de leesvolgorde en het logboek.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Play the role-play's launch day and evaluation up to the client's word

[PR #115](https://github.com/DKJ-Solutions/dkj-recipes/pull/115)

---

### DEPLOY: docs/72-inzending-akkoord · 20261111-152300Z

De klant van het rollenspel is akkoord met de inzending: de voorwaarden van go/no-go 3 zijn af, de
store-pagina's zijn akkoord zoals geschreven, en de app wordt met de hand vrijgegeven, in beide stores op de
lanceringsdag. Het bureau dient versie 1.0.5 op 4 mei 2027 in. Vastgelegd in
`docs/studio-hellofresh/25-store-paginas-en-inzending.md` en het logboek; de lanceringsdag (#73) is de
volgende stap.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Record the client's answers and the submission of the role-play

[PR #114](https://github.com/DKJ-Solutions/dkj-recipes/pull/114)

---

### DEPLOY: docs/72-inzending-voorbereid · 20261111-151242Z

De inzending van het rollenspel is voorbereid tot het woord van de klant: versie 1.0.5 met de
toestemmingsvraag voor de allergieën en zonder PostHog, de Nederlandse store-pagina's, de vragenlijsten
over privacy, wat de reviewers nodig hebben, en wat Thuiskok vóór de inzending regelt. Drie vragen liggen
bij de klant. Vastgelegd in `docs/studio-hellofresh/25-store-paginas-en-inzending.md`, de leesvolgorde en
het logboek.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Prepare the role-play's store pages and submission up to the client's word

[PR #113](https://github.com/DKJ-Solutions/dkj-recipes/pull/113)

---

### DEPLOY: docs/70-go-no-go-3-akkoord · 20261111-150826Z

Go/no-go 3 van het rollenspel is genomen: go. Release candidate 1.0.4 mag naar Apple en Google, op
voorwaarde dat de jurist van Thuiskok de privacyverklaring goedkeurt en de verwerkersovereenkomsten
getekend zijn; de allergieën krijgen een uitdrukkelijke toestemmingsvraag in de onboarding; en PostHog
stopt bij de lancering. Vastgelegd in `docs/studio-hellofresh/24-afronding-en-go-no-go-3.md` en het
logboek; de inzending (#72) is de volgende stap.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Record the client's go on go/no-go 3 of the role-play

[PR #112](https://github.com/DKJ-Solutions/dkj-recipes/pull/112)

---

### DEPLOY: docs/70-go-no-go-3-voorbereid · 20261111-150215Z

Go/no-go 3 van het rollenspel is voorbereid, in `docs/studio-hellofresh/24-afronding-en-go-no-go-3.md`:
wat de bèta achterliet en wat het team ermee deed, de AVG-check, de toegankelijkheid tegen WCAG 2.1 AA en
de release candidate. Het advies is go, onder twee voorwaarden. Drie vragen liggen bij de klant: go/no-go
3, hoe de app met de allergieën omgaat, en of er na de lancering gemeten wordt. Taak #70 blijft open voor
het besluit.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Prepare the role-play's go/no-go 3: beta fixes, GDPR and accessibility

[PR #111](https://github.com/DKJ-Solutions/dkj-recipes/pull/111)

---

### DEPLOY: docs/69-beta-gespeeld · 20261111-145733Z

De bèta van het rollenspel is gespeeld, in `docs/studio-hellofresh/23-beta.md`. De klant zei ja op de
drie vragen: de allergenen en de open ingrediënten zijn af, het bureau meet met PostHog in de EU, en wie
in beide weken meedeed krijgt drie maanden premium. Daarna de twee weken zelf, met fictieve testers: 143
deden mee, vier blokkades zijn in de bèta opgelost, en vijf van de zes latten zijn gehaald. Wat overblijft
gaat naar taak #70 en go/no-go 3.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Play the beta of the role-play through its two weeks

[PR #110](https://github.com/DKJ-Solutions/dkj-recipes/pull/110)

---

### DEPLOY: docs/69-beta-voorbereid · 20261111-143546Z

De bèta van het rollenspel is voorbereid tot aan de start, in
`docs/studio-hellofresh/23-beta.md`: 150 fictieve testers verdeeld over de persona's, het testplan met
wat een blokkade is en de twaalf metingen die de sprints aan de bèta meegaven, en de lat waaraan de bèta
vooraf gemeten wordt. Drie vragen liggen bij de klant: de allergenen en de open ingrediënten, meten met
PostHog in de EU, en een bedankje voor de testers. Taak #69 blijft open voor de bèta zelf.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Prepare the beta of the role-play up to its start

[PR #109](https://github.com/DKJ-Solutions/dkj-recipes/pull/109)

---

### DEPLOY: docs/67-sprint-8-akkoord · 20261111-143014Z

Sprint 8 van het rollenspel is akkoord, en daarmee de bouw: *Over na deze week* wordt zichtbaar voor
iedereen terwijl het restjesslim plannen premium blijft; tot de lancering komt er geen nieuwe functie
meer bij; en de demo is akkoord, zodat de bèta (#69) met deze testversie mag beginnen. Vastgelegd in
`docs/studio-hellofresh/22-sprint-8-restjes-en-afronden.md` en het logboek.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Record the client's sign-off on sprint 8 of the role-play

[PR #108](https://github.com/DKJ-Solutions/dkj-recipes/pull/108)

---

### DEPLOY: docs/67-sprint-8-restjes · 20261111-141722Z

Sprint 8 van het rollenspel is gespeeld tot de demo, de laatste sprint van de bouw: *Niet weer* als
zevende regel van het voorstel, restjesslim plannen als stap na de regels met *Over na deze week* op de
lijst, de blokkerende fouten eruit en de app sneller, klaar voor de bèta. Vastgelegd in
`docs/studio-hellofresh/22-sprint-8-restjes-en-afronden.md` en het logboek; drie vragen liggen bij de
klant (#67).

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Play sprint 8 of the role-play up to the demo

[PR #106](https://github.com/DKJ-Solutions/dkj-recipes/pull/106)

---

### DEPLOY: docs/66-sprint-7-akkoord · 20261111-141114Z

Sprint 7 van het rollenspel is akkoord: de wekelijkse herinnering blijft standaard uit, met één vraag na
het tweede weekmenu; *Niet weer* wordt de zevende regel van het voorstel, in sprint 8 (#67); en de
gedeelde lijst, de herinnering en *Hoe was het?* zijn akkoord zoals gedemonstreerd, ook de omweg voor de
uitnodiging op een iPhone. Vastgelegd in `docs/studio-hellofresh/21-sprint-7-gedeelde-lijst.md` en het
logboek; sprint 8 (#67) kan beginnen.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Record the client's sign-off on sprint 7 of the role-play

[PR #105](https://github.com/DKJ-Solutions/dkj-recipes/pull/105)

---

### DEPLOY: docs/66-sprint-7-gedeelde-lijst · 20261111-130456Z

Sprint 7 van het rollenspel is gespeeld tot de demo: de gedeelde lijst met samen afvinken, ook zonder
bereik, hooguit één herinnering per week, en *Hoe was het?* na het koken met de beoordelingen in het
portaal. Vastgelegd in `docs/studio-hellofresh/21-sprint-7-gedeelde-lijst.md` en het logboek; drie
vragen liggen bij de klant (#66).

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Play sprint 7 of the role-play up to the demo

[PR #104](https://github.com/DKJ-Solutions/dkj-recipes/pull/104)

---

### DEPLOY: docs/65-sprint-6-akkoord · 20261111-125940Z

Sprint 6 van het rollenspel is akkoord: Thuiskok maakt de catalogus in productie compleet vóór de bèta
(#69), het recept toont de prijs per portie aan wat je opeet, premium kost € 2,49 per maand zonder
proefperiode of jaarabonnement en Dave regelt de afspraken met de stores vóór de inzending (#72), en de
prijzen, premium en het weekbudget zijn akkoord zoals gedemonstreerd. Vastgelegd in
`docs/studio-hellofresh/20-sprint-6-prijzen-en-premium.md` en het logboek; sprint 7 (#66) kan beginnen.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Record the client's sign-off on sprint 6 of the role-play

[PR #103](https://github.com/DKJ-Solutions/dkj-recipes/pull/103)

---

### DEPLOY: docs/65-sprint-6-prijzen · 20261111-125007Z

Sprint 6 van het rollenspel is gespeeld tot de demo: de weekprijs en de prijs per portie, wat een wissel
scheelt, premium via de app stores met opzeggen in drie tikken, het weekbudget, en de favoriet als zesde
regel in het voorstel. Vastgelegd in `docs/studio-hellofresh/20-sprint-6-prijzen-en-premium.md` en het
logboek; vier vragen liggen bij de klant (#65).

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Play sprint 6 of the role-play up to the demo

[PR #102](https://github.com/DKJ-Solutions/dkj-recipes/pull/102)

---

### DEPLOY: docs/64-sprint-5-akkoord · 20261111-124317Z

Sprint 5 van het rollenspel is akkoord: het bureau herschrijft de 41 stappen met een vast getal vóór de
bèta (#69), de favorieten tellen licht mee in het voorstel van de week (hooguit één per week, als zesde
regel, regel 2 blijft voorgaan), en de kookmodus, het aantal eters per recept en de favorieten zijn
akkoord zoals gedemonstreerd. Vastgelegd in `docs/studio-hellofresh/19-sprint-5-kookmodus.md` en het
logboek; sprint 6 (#65) kan beginnen.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Record the client's sign-off on sprint 5 of the role-play

[PR #101](https://github.com/DKJ-Solutions/dkj-recipes/pull/101)

---

### DEPLOY: docs/64-sprint-5-kookmodus · 20261111-113701Z

Sprint 5 van het rollenspel is gespeeld tot de demo: het aantal eters per recept, de kookmodus met de
timer als volle knop en een scherm dat aan blijft, en de favorieten. Vastgelegd in
`docs/studio-hellofresh/19-sprint-5-kookmodus.md` en het logboek; drie vragen liggen bij de klant (#64).

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Play sprint 5 of the role-play up to the demo

[PR #100](https://github.com/DKJ-Solutions/dkj-recipes/pull/100)

---

### DEPLOY: docs/63-sprint-4-akkoord · 20261111-113134Z

Sprint 4 van het rollenspel is akkoord: Thuiskok vult de verpakkingen van de 31 ingrediënten zelf in
vóór sprint 6 (#65), één vaste afdelingsvolgorde is genoeg voor de lancering (klachten gemeten in de
bèta, #69), en de boodschappenlijst is akkoord zoals gedemonstreerd, ook zonder prijzen tot sprint 6.
Vastgelegd in `docs/studio-hellofresh/18-sprint-4-boodschappenlijst.md` en het logboek; sprint 5 (#64)
kan beginnen.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Record the client's sign-off on sprint 4 of the role-play

[PR #99](https://github.com/DKJ-Solutions/dkj-recipes/pull/99)

---

### DEPLOY: docs/63-sprint-4-boodschappenlijst · 20261111-112058Z

Sprint 4 van het rollenspel is gespeeld tot de demo: de boodschappenlijst, samengevoegd in hele
verpakkingen, per afdeling, af te vinken en werkend zonder bereik. Vastgelegd in
`docs/studio-hellofresh/18-sprint-4-boodschappenlijst.md` en het logboek; drie vragen liggen bij de
klant (#63).

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Play sprint 4 of the role-play up to the demo

[PR #98](https://github.com/DKJ-Solutions/dkj-recipes/pull/98)

---

### DEPLOY: docs/62-sprint-3-akkoord · 20261111-111556Z

Sprint 3 van het rollenspel is akkoord: Thuiskok kijkt de allergenen per ingrediënt zelf na vóór de
bèta (#69), en de onboarding en het weekmenu zijn akkoord zoals gedemonstreerd, ook zonder weekprijs
tot sprint 6. Vastgelegd in `docs/studio-hellofresh/17-sprint-3-onboarding-en-weekmenu.md` en het
logboek; sprint 4 (#63) kan beginnen.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Record the client's sign-off on sprint 3 of the role-play

[PR #97](https://github.com/DKJ-Solutions/dkj-recipes/pull/97)

---

### DEPLOY: docs/62-sprint-3-onboarding-weekmenu · 20261111-110954Z

Sprint 3 van het rollenspel is gespeeld tot de demo: de onboarding in drie schermen, het voorstel van
de week met vijf vaste regels, wisselen, het aantal eters per week en de eerste testversie via
TestFlight. De catalogus kreeg de allergenen die er nog niet in zaten. Twee vragen liggen bij de klant,
in `docs/studio-hellofresh/17-sprint-3-onboarding-en-weekmenu.md`.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: sprint 3, onboarding en het weekmenu kiezen

[PR #96](https://github.com/DKJ-Solutions/dkj-recipes/pull/96)

---

### DEPLOY: docs/61-sprint-2-akkoord · 20261111-110455Z

Sprint 2 van het rollenspel is akkoord: minstens 30 recepten staan live (12 vegetarisch), de twee
store-accounts bestaan en de testversie gaat vanaf sprint 3 via TestFlight en de Play Console.
Vastgelegd in `docs/studio-hellofresh/16-sprint-2-recepten-en-portaal.md` en het logboek; sprint 3
(#62) kan beginnen.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: sprint 2 akkoord van de klant

[PR #95](https://github.com/DKJ-Solutions/dkj-recipes/pull/95)

---

### DEPLOY: docs/61-sprint-2-recepten-portaal · 20261111-105326Z

Sprint 2 van het rollenspel staat in `docs/studio-hellofresh/16-sprint-2-recepten-en-portaal.md`: het
beheerportaal met de catalogus en de prijstabel, en het eerste recept in de app. Drie vragen liggen bij
de klant op #61.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: sprint 2, recepten tonen en het beheerportaal

[PR #94](https://github.com/DKJ-Solutions/dkj-recipes/pull/94)

---

### DEPLOY: docs/60-sprint-1-akkoord · 20261111-104840Z

Sprint 1 van het rollenspel is akkoord: Thuiskok maakt de twee store-accounts deze week zelf aan en de
bèta blijft op schema. Vastgelegd in `docs/studio-hellofresh/15-sprint-1-fundament.md` en het logboek;
sprint 2 (#61) kan beginnen.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: sprint 1 akkoord van de klant

[PR #93](https://github.com/DKJ-Solutions/dkj-recipes/pull/93)

---

### DEPLOY: docs/60-sprint-1-fundament · 20261111-103634Z

Sprint 1 van het rollenspel staat in `docs/studio-hellofresh/15-sprint-1-fundament.md`: de technische
keuzes, inloggen als gast eerst, de lopende band en de demo. Twee vragen liggen bij de klant op #60.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

Part of #60

#### Pull Request

Rollenspel: sprint 1, het fundament (inloggen, database, CI)

[PR #92](https://github.com/DKJ-Solutions/dkj-recipes/pull/92)

---

### DEPLOY: docs/58-go-no-go-2 · 20261111-103140Z

Go/no-go 2 van het rollenspel is vastgelegd: go, met klein de prijs per portie onder de weekprijs.
Het besluit staat in `14-prototype-en-usertest.md`, de weekprijs-kaart in `13-designsysteem.md` en het
logboek; fase 2 is rond en de bouw begint met sprint 1 (#60).

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: go/no-go 2 vastgelegd (go, met prijs per portie)

[PR #91](https://github.com/DKJ-Solutions/dkj-recipes/pull/91)

---

### DEPLOY: docs/58-prototype-usertest · 20261111-102131Z

Het rollenspel heeft een getest prototype: `docs/studio-hellofresh/14-prototype-en-usertest.md`
beschrijft twaalf klikbare schermen, de usertest met vijf fictieve deelnemers en de drie opties voor
go/no-go 2. Het designsysteem in `13-designsysteem.md` volgt nu het DKJ brand book.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: klikbaar prototype en usertest met 5 mensen (go/no-go 2)

[PR #90](https://github.com/DKJ-Solutions/dkj-recipes/pull/90)

---

### DEPLOY: docs/57-designsysteem · 20261111-095955Z

Het designsysteem van het rollenspel staat in `docs/studio-hellofresh/13-designsysteem.md`: een
merkvoorstel zonder logo, met de kleuren en hun gemeten contrast, de letters, de maten en de onderdelen
van de negen wireframes.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: het designsysteem

[PR #89](https://github.com/DKJ-Solutions/dkj-recipes/pull/89)

---

### DEPLOY: docs/56-wireframes · 20261111-094321Z

De wireframes van het rollenspel staan in `docs/studio-hellofresh/12-wireframes.md`: negen kernschermen
voor de eerste keer, het weekmenu, de boodschappenlijst en de keuken, met het weekmenu als het
belangrijkste scherm.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: de wireframes van de kernschermen

[PR #88](https://github.com/DKJ-Solutions/dkj-recipes/pull/88)

---

### DEPLOY: docs/55-user-flows · 20261111-093758Z

De user flows van het rollenspel staan in `docs/studio-hellofresh/11-user-flows.md`: zeven routes door
de app, met de week (menu kiezen, boodschappen doen, koken) als hoofdroute, en vier keuzes die de
usertest als eerste moet toetsen.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: de user flows

[PR #87](https://github.com/DKJ-Solutions/dkj-recipes/pull/87)

---

### DEPLOY: docs/53-go-no-go-1 · 20261111-093120Z

Go/no-go 1 van het rollenspel is vastgelegd: Thuiskok koos voor **go, met deze scope**. Restjesslim
plannen wordt Should, het plafond van deel B is € 1.159.000, en het design begint. Het besluit staat
in hoofdstuk 6 van het discovery-rapport en in het logboek.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: go/no-go 1 vastgelegd

[PR #86](https://github.com/DKJ-Solutions/dkj-recipes/pull/86)

---

### DEPLOY: docs/53-discovery-rapport · 20261111-091917Z

Het discovery-rapport voor het rollenspel staat in `docs/studio-hellofresh/10-discovery-rapport.md`: de MoSCoW na de discovery (restjesslim plannen naar Should, een prijstabel erbij), een definitief plafond voor deel B van € 1.159.000, en drie opties voor go/no-go 1, waarover de klant nog beslist.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: de MoSCoW en het discovery-rapport

[PR #85](https://github.com/DKJ-Solutions/dkj-recipes/pull/85)

---

### DEPLOY: docs/52-technische-verkenning · 20261111-091522Z

De technische verkenning voor het rollenspel staat in `docs/studio-hellofresh/09-technische-verkenning.md`: het datamodel voor recepten (hoeveelheden per portie, één ingrediëntencatalogus), het verschil tussen prijs per portie en weekprijs, en een advies voor de prijsbron (een eigen prijstabel, niet scrapen).

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: de technische verkenning van prijzen en receptbron

[PR #84](https://github.com/DKJ-Solutions/dkj-recipes/pull/84)

---

### DEPLOY: docs/51-personas · 20261111-091005Z

De persona's voor het rollenspel zijn uitgewerkt in `docs/studio-hellofresh/08-personas.md`: Noor (de boxmoeë, primair, op de echte stem), Marieke (het krappe gezin) en Daan (de starter), de laatste twee alleen op fictie. Met een voorstel voor de MoSCoW van taak #53.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: de persona's uitgewerkt

[PR #83](https://github.com/DKJ-Solutions/dkj-recipes/pull/83)

---

### DEPLOY: docs/50-interviews-uitkomsten · 20261111-090125Z

De interviews voor het rollenspel zijn afgenomen: Dave speelde één deelnemer, Chris schreef er acht als gemarkeerde fictie. De uitkomsten per hypothese staan in `docs/studio-hellofresh/07-interviews.md`, met de echte stem apart geteld. Prijs is de reden om op te zeggen (voorlopig), maar de prijs per recept is geen reden om te kiezen.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel: de interviews afnemen en de uitkomsten

[PR #82](https://github.com/DKJ-Solutions/dkj-recipes/pull/82)

---

### DEPLOY: docs/50-interviews-leidraad · 20261111-084419Z

Het rollenspel krijgt de gespreksleidraad voor de interviews: zes hypotheses met de prijs als reden om op te zeggen voorop, wie we spreken, de regels voor de interviewer, 21 vragen in 45 minuten en een verslagsjabloon. De uitkomsten volgen zodra Dave de deelnemers heeft gespeeld.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel studio: de gespreksleidraad voor de interviews

[PR #81](https://github.com/DKJ-Solutions/dkj-recipes/pull/81)

---

### DEPLOY: docs/49-teardown-controleren · 20261111-083041Z

De teardown van het rollenspel is gecontroleerd tegen openbare bronnen. Per functie staat erbij wat klopt. De keuzes volgen nu de besluiten uit de intake: de premiumfuncties zijn Must en de supermarktkoppelingen Won't. Erbij gekomen zijn de prijs van HelloFresh en de vijf meest gehoorde klachten, met bronnen. Een kanttekening voor de interviews: dat mensen vanwege de prijs opzeggen, is niet bewezen.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel studio: de HelloFresh-teardown gecontroleerd

[PR #80](https://github.com/DKJ-Solutions/dkj-recipes/pull/80)

---

### DEPLOY: docs/47-kick-off · 20261111-082508Z

Het rollenspel krijgt de kick-off met het kernteam: de agenda, wat het team moet onthouden, wie wat doet in de vier weken discovery tot go/no-go 1, de afspraken en tools, en drie vragen aan de klant die nog openstaan.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel studio: de kick-off met het kernteam

[PR #79](https://github.com/DKJ-Solutions/dkj-recipes/pull/79)

---

### DEPLOY: docs/46-offerte-getekend · 20261111-082115Z

De offerte van het rollenspel is door beide partijen getekend zoals hij stond: het bureau en Thuiskok B.V. gaan akkoord met de vaste prijs voor de discovery en het plafond voor de rest. Fase 0 is daarmee rond en de kick-off (#47) is de volgende stap.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel studio: de offerte aan Thuiskok getekend

[PR #78](https://github.com/DKJ-Solutions/dkj-recipes/pull/78)

---

### DEPLOY: docs/46-offerte · 20261110-221138Z

Het rollenspel krijgt de offerte aan Thuiskok: een vaste prijs voor de discovery, een begroting met een plafond voor design tot en met lancering, de betaling, wat erin zit en wat niet, en de afspraken die volgen uit de antwoorden van de klant. Beide handtekeningen staan nog open.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel studio: de offerte aan Thuiskok opgesteld

[PR #77](https://github.com/DKJ-Solutions/dkj-recipes/pull/77)

---

### DEPLOY: docs/45-intake-antwoorden · 20261110-220716Z

Het rollenspel legt de antwoorden van de klant Thuiskok op de laatste open intakevragen vast: eigen recepten (wij bouwen alleen het beheerportaal), geschatte prijzen die als indicatief worden vermeld, en zes maanden als streefdatum in plaats van een harde deadline.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel studio: de open intakevragen van de klant beantwoord

[PR #76](https://github.com/DKJ-Solutions/dkj-recipes/pull/76)

---

### DEPLOY: fix/triage-labels-roleplay · 20261110-212459Z

De tracker heeft nu de huidige parkeerlabels van de plugin. De repo noemde zelf nog een kopie van de labels met de namen van vóór de hernoemingen (`needs-decision`, `dossier`, `awaiting-recurrence`), zodat een sweep vastliep op `awaiting-decision-dev`. Die kopie is weg, en de plugin levert de lijst nu zelf. Daarnaast legt `this-repo.md` vast dat Dave in het rollenspel ook de klant is, zodat een klantkeuze bij `issues-sweep-decisions` terechtkomt en het doel en de mijlpalen niet als werk worden opgepakt.

**Score:** 3

#### What makes this deploy extra special

N/A: alleen de tracker en de werkafspraken; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Huidige parkeerlabels en de klantrol in het rollenspel

[PR #75](https://github.com/DKJ-Solutions/dkj-recipes/pull/75)

---

### DEPLOY: docs/studio-verdienmodel · 20261110-211334Z

Het rollenspel legt het verdienmodel van Thuiskok vast (de basis gratis, premium voor €2 à €3 per maand), verwerkt het gevolg in sprint 6 en de risico's van het plan van aanpak, en koppelt het logboek aan doel #43 op de Goals-pagina.

**Score:** 1

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel studio: verdienmodel en de Goals-boom vastgelegd

[PR #74](https://github.com/DKJ-Solutions/dkj-recipes/pull/74)

---

### DEPLOY: docs/studio-hellofresh-kickoff · 20261110-210750Z

Legt de aftrap van het rollenspel vast in `docs/studio-hellofresh/`: een verzonnen bureau van 20 mensen dat voor de verzonnen klant Thuiskok B.V. een betaalbaar HelloFresh-alternatief plant, met de intake, een teardown van HelloFresh met MoSCoW-keuzes, een plan van aanpak van 26 weken en een logboek per sessie.

**Score:** 2

#### What makes this deploy extra special

N/A: alleen documentatie voor het rollenspel; de recepten-app zelf verandert niet.

**Score:** N/A

#### Pull Request

Rollenspel studio: kick-off HelloFresh-alternatief vastgelegd

[PR #42](https://github.com/DKJ-Solutions/dkj-recipes/pull/42)

---

### DEPLOY: fix/40-marketplace-paths · 20261110-205204Z

The repo now points at `dkj-marketplace` instead of the renamed `dkj-claude-plugins`: the three DKJ plugins are enabled from the marketplace that actually exists, and `CLAUDE.md` loads the dkj-policy constitution and Chris's persona again.

**Score:** 2

#### What makes this deploy extra special

N/A -- the recipes app itself is unchanged; this only touches the Claude setup.

**Score:** N/A

#### Pull Request

Point at dkj-marketplace instead of dkj-claude-plugins

[PR #41](https://github.com/DKJ-Solutions/dkj-recipes/pull/41)

---

### DEPLOY: fix/38-source-branch-prefixes · 20261107-193625Z

`scripts/lib/branch-info.ps1` now carries the source's branch-prefix table and functions (DKJ-Solutions/dkj-marketplace#3886): a `docs/` branch gets no label instead of the retired `documentation`, and `new-branch` refuses a `chore/` branch, so this repo reads its branches the same way every DKJ repo does.

**Score:** 2

#### What makes this deploy extra special

N/A -- the recipes app itself is unchanged; this only touches the branch workflow.

**Score:** N/A

#### Pull Request

Use the source's branch prefixes

[PR #39](https://github.com/DKJ-Solutions/dkj-recipes/pull/39)

---

### DEPLOY: feat/35-dkj-folder-move · 20261107-181445Z

The workflow folder moved from the repo root `dkj-policy/` to `.dkj/dkj-policy/`, the home every plugin of the marketplace now uses (DKJ-Solutions/dkj-marketplace#3870). `scripts/repo-config.ps1` points at the new paths, and `CLAUDE.md` imports the `dkj-solutions` extension at its current path, so that extension's rules load again.

**Score:** 2

#### What makes this deploy extra special

N/A

**Score:** N/A

#### Pull Request

Move the workflow folder from dkj-policy/ to .dkj/dkj-policy/

[PR #36](https://github.com/DKJ-Solutions/dkj-recipes/pull/36)

---

### DEPLOY: fix/33-recept-tag-class · 20261027-222003Z

The tag filters on the home page now carry their own class `.recept-tag` instead of the house class
`.tag`, so the house style's tag look no longer bleeds into them and the `house-style` check is clean.

**Score:** 1 -- prevents the house `.tag` rule from repainting the filter buttons at a later house-style update.

#### What makes this deploy extra special

Nothing reaches a reader of this app beyond the unchanged look of the filter row.

**Score:** N/A

#### Pull Request

Home page tag filters get a domain class instead of the house .tag

[PR #34](https://github.com/DKJ-Solutions/dkj-recipes/pull/34)

---

### DEPLOY: feat/house-style-v0-2-0 · 20261027-221419Z

The app now renders from the house style the `house-style` skill pins at `v5.35.0` instead of `house-style-v3`, and opens in its own default theme, Roest (`rust`), until the user picks another (#28). The repo's own layer reads the current token names (#31): pages, cards and lines take `--paper-*`, text `--fg-*`, the highlight `--primary` and greys `--muted`, so the `house-style` check is green again. Visible: every colour follows the new palette, headings follow the house's smaller scale (`h1` 32px), and the portions stepper and the chip's remove glyph sit at 18px.

**Score:** 2

#### What makes this deploy extra special

N/A -- the same app in the house's current look and its own colour; nothing new to learn or decide.

**Score:** N/A

#### Pull Request

Take the house style at v5.35.0, with the default theme rust

[PR #32](https://github.com/DKJ-Solutions/dkj-recipes/pull/32)

---

### DEPLOY: feat/29-hub-routes · 20261027-190224Z

The dev preview follows the plugin's hub contract: the hub's ports 4890-4899 open in VS Code's Simple
Browser, the hub opens in the product's own theme (`teal`), and the ignored `Name` is gone, so the
session-start config-drift line no longer fires.

**Score:** 2

#### What makes this deploy extra special

N/A -- the recipes app itself is unchanged; this only touches the local development hub.

**Score:** N/A

#### Pull Request

Bring the dev preview up to the plugin's hub

[PR #30](https://github.com/DKJ-Solutions/dkj-recipes/pull/30)

---

### DEPLOY: fix/24-feature-label · 20261015-152051Z

`feat/` pull requests are now labelled `feature`, as in every DKJ-Solutions repo; the earlier ones were
moved over from `enhancement`.

**Score:** 1

#### What makes this deploy extra special

Nothing a user of the recipe app sees.

**Score:** N/A

#### Pull Request

Label feat/ pull requests 'feature', not 'enhancement'

[PR #27](https://github.com/DKJ-Solutions/dkj-recipes/pull/27)

---

### DEPLOY: feat/23-dev-preview · 20261015-151756Z

A session in this repo now starts or reuses the local `astro dev` server and opens
`http://localhost:4321/dkj-recipes/` in VS Code's Simple Browser, through the `dkj-solutions` dev-preview
hook (`Get-DevPreview` in `scripts/repo-config.ps1`, routing in `.vscode/settings.json`).

**Score:** 3

#### What makes this deploy extra special

Nothing a user of the recipe app sees: it changes only how the repo is worked on.

**Score:** N/A

#### Pull Request

Opt in to the dev-preview hook for a Simple Browser link at session start

[PR #26](https://github.com/DKJ-Solutions/dkj-recipes/pull/26)

---

### DEPLOY: feat/22-house-style-v3 · 20261015-151458Z

The app now renders from the DKJ-Solutions house style (`house-style-v3`, vendored unchanged in
`src/styles/`), with its own layer in `src/styles/recepten.css` on house tokens, and a
`House style` CI check that holds both.

**Score:** 3

#### What makes this deploy extra special

The recipe app looks like the other DKJ-Solutions apps, and a round settings button lets you pick one of
twelve colour themes, remembered on your phone. It opens in Petrol (light) or Cyaan (dark).

**Score:** 3

#### Pull Request

Adopt the DKJ-Solutions house style (house-style-v3) and its settings button

[PR #25](https://github.com/DKJ-Solutions/dkj-recipes/pull/25)

---

### DEPLOY: feat/enable-dkj-solutions · 20261013-084852Z

This repo enables the `dkj-solutions` extension. Every session here now reads the DKJ-Solutions house style rules: visual work starts from the stylesheet in [DKJ-Solutions/dkj-brandbook](https://github.com/DKJ-Solutions/dkj-brandbook), and a change to the house style itself is filed as an issue there instead of being made in this repo. Nothing renders differently yet.

**Score:** 2

#### What makes this deploy extra special

This app now follows the same look as every other DKJ-Solutions app, and a styling fix to the shared house style lands once, in the brand book, instead of drifting into a local variant.

**Score:** 2

#### Pull Request

Enable dkj-solutions: the house style comes from dkj-brandbook

[PR #21](https://github.com/DKJ-Solutions/dkj-recipes/pull/21)

---

### DEPLOY: feat/recept-boerenkool · 20261004-155158Z

Nieuw recept: boerenkoolstamppot met rookworst voor twee personen, met kooktijden per stap.

**Score:** 1

#### What makes this deploy extra special

Een nieuw recept in de app, met de kooktijd in de stappen.

**Score:** 2

#### Pull Request

Recept boerenkoolstamppot met rookworst

[PR #20](https://github.com/DKJ-Solutions/dkj-recipes/pull/20)

---

### DEPLOY: feat/14-lijst-porties · 20261001-151449Z

`roundAmount` is los van `scaleAmount`; de opslag van het gekozen aantal porties zit nu in
`src/lib/lijst.ts`.

**Score:** 1

#### What makes this deploy extra special

Kies je op een recept een ander aantal porties, dan rekent de boodschappenlijst daar nu ook mee. Op de
lijst zie je bij elk recept voor hoeveel porties het meetelt.

**Score:** 3

#### Pull Request

Boodschappenlijst rekent met het gekozen aantal porties

[PR #19](https://github.com/DKJ-Solutions/dkj-recipes/pull/19)

---

### DEPLOY: feat/10-tags-filters · 20261001-144657Z

Alleen de startpagina verandert.

**Score:** 1

#### What makes this deploy extra special

Onder het zoekveld staan nu de tags als knoppen (bijvoorbeeld "pasta" of "snel"). Tik er een aan en je
ziet alleen de recepten met die tag.

**Score:** 3

#### Pull Request

Tags en filters in de receptenlijst

[PR #18](https://github.com/DKJ-Solutions/dkj-recipes/pull/18)

---

### DEPLOY: feat/9-porties · 20261001-144453Z

`formatIngredient` kan nu schalen (`scaleAmount`). De receptpagina zet porties niet meer in de kop, maar
in een eigen keuzeknop.

**Score:** 1

#### What makes this deploy extra special

Op een recept met porties kies je met − en + voor hoeveel mensen je kookt, en de hoeveelheden rekenen
mee, afgerond op wat je in de winkel kunt pakken. Het aantal blijft staan als je later terugkomt.

**Score:** 3

#### Pull Request

Porties aanpassen met meeschalende hoeveelheden

[PR #17](https://github.com/DKJ-Solutions/dkj-recipes/pull/17)

---

### DEPLOY: feat/8-afdelingen · 20261001-144152Z

Nieuwe `src/lib/afdeling.ts`; de ingrediënten op de receptpagina en de lijst staan nu in een container
met een lijst per afdeling.

**Score:** 1

#### What makes this deploy extra special

Ingrediënten staan nu onder kopjes per afdeling (groente, vlees, zuivel, houdbaar, ...) in de volgorde
waarin je door de supermarkt loopt, op elk recept en op de boodschappenlijst.

**Score:** 3

#### Pull Request

Ingrediënten groeperen per supermarktafdeling

[PR #16](https://github.com/DKJ-Solutions/dkj-recipes/pull/16)

---

### DEPLOY: feat/7-boodschappenlijst · 20261001-143937Z

Nieuwe pagina `/lijst/` en een gedeelde `src/lib/lijst.ts`. De stijlen voor de ingrediëntenlijst
staan nu in `Base.astro` in plaats van op de receptpagina.

**Score:** 2

#### What makes this deploy extra special

Zet je meerdere recepten op de boodschappenlijst, dan krijg je hun ingrediënten in één lijst om af te
vinken, met de hoeveelheden opgeteld. Op elk recept staat de knop "Op de boodschappenlijst", en op de
startpagina zie je hoeveel recepten erop staan.

**Score:** 4

#### Pull Request

Meerdere recepten samenvoegen tot één boodschappenlijst

[PR #15](https://github.com/DKJ-Solutions/dkj-recipes/pull/15)

---

### DEPLOY: feat/12-update-melding · 20261001-141231Z

De service worker van de app meldt een nieuwe versie nu in de pagina zelf, en controleert bij elke
terugkeer naar de app of er een update is.

**Score:** 2

#### What makes this deploy extra special

Na een nieuwe versie verschijnt onderin "Nieuwe versie beschikbaar — Verversen"; één tik en je ziet de
wijziging, zonder de app eerst af te sluiten.

**Score:** 3

#### Pull Request

Melding bij een nieuwe versie van de app

[PR #13](https://github.com/DKJ-Solutions/dkj-recipes/pull/13)

---

### DEPLOY: chore/remove-plan-md · 20261001-102716Z

`PLAN.md` is verwijderd: fase 1 tot en met 3 en de deploy zijn gebouwd, de eisen en besluiten staan in
issue #1, en de wensen staan nu als losse issues in de tracker (#7, #8, #9, #10). Het besluit dat
recepten via Claude in de repo komen, staat in de repo-regels.

**Score:** 1

#### What makes this deploy extra special

Alleen documentatie in de repo; wie de app gebruikt merkt er niets van.

**Score:** N/A

#### Pull Request

PLAN.md verwijderd; wensen naar issues

[PR #11](https://github.com/DKJ-Solutions/dkj-recipes/pull/11)

---

### DEPLOY: feat/1-recepten-app · 20261001-101700Z

De eerste versie van de recepten-app. Er komt nog geen gebruiker bij, maar de app staat er nu: Astro,
GitHub Pages en een CI die bouwt.

**Score:** 5

#### What makes this deploy extra special

De recepten-app bestaat. Op de telefoon zoek je een recept, zie je de ingrediënten bovenaan en vink je ze
af terwijl je winkelt. De app werkt ook zonder bereik en kun je op het startscherm zetten. Live op
<https://dkj-solutions.github.io/dkj-recipes/>.

**Score:** 5

#### Pull Request

Mobile-first recepten-app als statische PWA op GitHub Pages

[PR #6](https://github.com/DKJ-Solutions/dkj-recipes/pull/6)

---

### DEPLOY: chore/release-audience-tier-2 · 20261001-095529Z

#### What does the change on this branch deploy to main?

##### Tier 0

Release notes worden voortaan geschreven voor de gebruikers van de app (tier 2). Nieuwe
branch-documenten vragen alleen nog naar Tier 0 en de gebruikers, niet meer naar management of
opdrachtgever.

**Score:** 2

##### Tier 1

Geen opdrachtgever of management bij deze repo.

**Score:** N/A

##### Tier 2

Gebruikers van de app merken hier zelf niets van; het bepaalt alleen voor wie de notes worden geschreven.

**Score:** N/A

#### Pull Request

Release notes schrijven voor de app-gebruikers (tier 2)

[PR #5](https://github.com/DKJ-Solutions/dkj-recipes/pull/5)

---

### DEPLOY: chore/ci-workflow · 20261001-094226Z

#### What does the change on this branch deploy to main?

##### Tier 0

Er is nu een CI-check `ci` die de lint-gate op elke PR en elke push naar `main` draait. Dat is de check
die als required check op `main` kan dienen, zodat de staleness-guard van `ship-pr` aangaat.

**Score:** 3

##### Tier 1

Interne werkwijze; niets wat opdrachtgever of management merkt.

**Score:** N/A

##### Tier 2

Gebruikers van de app merken hier niets van.

**Score:** N/A

#### Pull Request

Een CI-workflow die de lint-gate draait, als required check

[PR #4](https://github.com/DKJ-Solutions/dkj-recipes/pull/4)

---

### DEPLOY: chore/adopt-dkj-policy · 20261001-093941Z

#### What does the change on this branch deploy to main?

##### Tier 0

De repo draait nu op de dkj-policy-workflow: branch-document en changelog per branch, CI-gates op elke
PR (branch-entry, always-on-budget), de fold- en resolves-runners na een merge, en een progress-bar in
de statusline. Pas na #2 staat de staleness-guard van `ship-pr` aan.

**Score:** 4

##### Tier 1

Interne werkwijze; niets wat opdrachtgever of management merkt.

**Score:** N/A

##### Tier 2

Gebruikers van de app merken hier niets van.

**Score:** N/A

#### Pull Request

dkj-policy adopteren: workflowmap, config-seams, CI-vloer en statusline

[PR #3](https://github.com/DKJ-Solutions/dkj-recipes/pull/3)

---


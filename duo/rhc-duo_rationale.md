# Rationale: Common-kleurtokens Rijkshuisstijl (DUO)

Hoort bij `rhc-common-colors--duo.json` (light) en `rhc-common-colors-dark--duo.json` (dark). Beschrijft hoe de Brand-tokens van DUO (`rhc.color.*`) zijn toegewezen aan de Common-tokens (`basis.color.*`). Bij een conflict gaat contrast voor de beschikbare documentatie.

## Hoe de stappen zich verhouden tot de beschikbare documentatie

| Stap | In de beschikbare documentatie |
|---|---|
| 50 | Bestaat niet; extra lichte tint |
| 100 t/m 500 | Tint 1 t/m 5 |
| 600 | Basiskleur |
| 700, 800, 900 | Ongeveer schaduwtint 5, 4 en 3 |
| Bestaat niet | Schaduwtint 2 en 1 |

Het ontbreken van de twee donkerste stappen heeft vooral gevolgen voor dark mode.

## Het recept voor de Common-tokens

De 18 kleuren volgen drie recepten. Welk recept een kleur volgt, hangt af van hoe licht of donker de basiskleur is. Wijkt een kleur in een tabel af, dan staat dat eronder bij de uitzonderingen.

| Kolom | Kleuren | Gebruikt in de basisset voor |
|---|---|---|
| Kleur | Hemelblauw, robijnrood, rood, bruin, groen en mosgroen | `info` (hemelblauw), `negative` (rood) en `positive` (groen) |
| Donkere kleur | Lintblauw, donkerblauw, paars, violet, donkerbruin en donkergroen | `accent-*`, `action-*` en `selected` (lintblauw) |
| Lichte kleur | Lichtblauw, roze, oranje, donkergeel, geel en mintgroen | `warning` en `highlight` (donkergeel) |
| Neutral | De grijstinten | `default` en `disabled` |

Deze indeling gaat alleen over contrast. Het is niet de indeling in donkere, midden en lichte kleuren uit de beschikbare documentatie.

N = neutral. Een getal zonder letter is een stap van de kleur zelf. **Vet** is de basiskleur. Staat er één waarde bij default, hover en active, dan is die voor alle drie gelijk. De kleuren die niet in de basisset zitten, zijn uitgewerkt voor `accent-2`.

### Light

| Token | Kleur | Donkere kleur | Lichte kleur | Neutral |
|---|---|---|---|---|
| bg-document | wit | wit | wit | wit |
| bg-subtle | 50 | 50 | 50 | N50 |
| bg-default / hover / active | 100 / 200 / 300 | 100 / 200 / 300 | 100 / 200 / 300 | N100 / N200 / N300 |
| border-subtle | 400 | 400 | **600** | N300 |
| border-default / hover / active | **600** / 700 / 800 | **600** / 700 / 800 | 800 / 900 / 900 | N500 / N600 / N700 |
| color-default / hover / active | 700 / 800 / 900 | **600** / 800 / 900 | 900 / N900 / N900 | N700 / N800 / N900 |
| color-subtle | 700 | **600** | 900 | N600 |
| color-document | N900 | N900 | N900 | N900 |

Uitzonderingen:

| Kleur | Verschil met de eigen kolom |
|---|---|
| Oranje | Zoals de kolom Kleur, maar met border-default / hover / active: 700 / 800 / 900; color-default / hover / active: 800 / 900 / 900; color-subtle: 800 |
| Geel | border-default / hover / active: 900; color-default / hover / active: N900; color-subtle: N900 |

### Light inverse

| Token | Kleur | Donkere kleur | Lichte kleur | Neutral |
|---|---|---|---|---|
| bg-document | **600** | **600** | **600** | N800 |
| bg-subtle | 700 | 700 | 700 | N900 |
| bg-default / hover / active | **600** / 800 / 900 | **600** / 800 / 900 | **600** / 700 / 800 | N700 / N800 / N900 |
| border-subtle | 500 | 500 | 800 | N500 |
| border-default / hover / active | 100 / wit / wit | 300 / 200 / 100 | N900 | N300 / N200 / N100 |
| color-default / hover / active | wit | wit | N900 | wit |
| color-subtle | wit | 200 | N900 | N300 |
| color-document | wit | wit | N900 | wit |

Uitzonderingen:

| Kleur | Verschil met de eigen kolom |
|---|---|
| Donkerblauw en violet | Zoals de kolom Kleur |
| Roze | bg-default / hover / active: **600** / 700 / 700 |
| Oranje | bg-subtle: 500; bg-default / hover / active: **600** / 500 / 400; border-subtle: 700 |

### Dark

| Token | Kleur | Donkere kleur | Lichte kleur | Neutral |
|---|---|---|---|---|
| bg-document | N900 | N900 | N900 | N900 |
| bg-subtle | 900 | 900 | N800 | N800 |
| bg-default / hover / active | 900 / 800 / 700 | 800 / 700 / **600** | N800 / N700 / N600 | N800 / N700 / N600 |
| border-subtle | **600** | 500 | 900 | N600 |
| border-default / hover / active | 500 / 400 / 300 | 400 / 300 / 200 | 500 / 400 / 300 | N400 / N300 / N200 |
| color-default / hover / active | 300 / 200 / 100 | 200 / 100 / 50 | 400 / 300 / 200 | N200 / N100 / N50 |
| color-subtle | 300 | 300 | 500 | N300 |
| color-document | N50 | N50 | N50 | N50 |

Uitzonderingen:

| Kleur | Verschil met de eigen kolom |
|---|---|
| Robijnrood | border-default / hover / active: 400 / 300 / 200 |
| Donkerblauw en donkergroen | Zoals de kolom Kleur |
| Paars | bg-subtle: 800; bg-default / hover / active: 700 / **600** / 500; color-default / hover / active: 300 / 200 / 100 |
| Violet | Zoals de kolom Kleur, maar met border-default / hover / active: 400 / 300 / 200 |
| Donkerbruin | color-default / hover / active: 300 / 200 / 100 |
| Oranje | Zoals de kolom Donkere kleur, maar met bg-default / hover / active: 900 / 800 / 800; border-subtle: 700; color-subtle: 200 |

### Dark inverse

| Token | Kleur | Donkere kleur | Lichte kleur | Neutral |
|---|---|---|---|---|
| bg-document | 700 | 100 | 700 | N700 |
| bg-subtle | 800 | 200 | 800 | N800 |
| bg-default / hover / active | **600** / 700 / 800 | 100 / 200 / 300 | **600** / 700 / 800 | N500 / N600 / N700 |
| border-subtle | 500 | 300 | 800 | N400 |
| border-default / hover / active | 100 / wit / wit | **600** / 800 / 900 | N900 | N200 / N100 / N50 |
| color-default / hover / active | wit | **600** / 800 / 900 | N900 | wit |
| color-subtle | 100 | **600** | N900 | N300 |
| color-document | wit | N900 | N900 | wit |

Uitzonderingen:

| Kleur | Verschil met de eigen kolom |
|---|---|
| Groen | bg-default / hover / active: **600** / 800 / 900 |
| Donkerblauw en violet | color-subtle: 800 |
| Roze | bg-subtle: 700; bg-default / hover / active: **600** / 700 / 700 |
| Oranje | bg-document: **600**; bg-subtle: 500; bg-default / hover / active: **600** / 500 / 400; border-subtle: 700 |

## Waar en waarom we afwijken van de beschikbare documentatie

| Keuze | Waarom |
|---|---|
| **Light: donkere stappen als tekstkleur** bij info, positive, negative, warning en highlight | Volgens de beschikbare documentatie zijn schaduwtinten voor states. Op stap 100 haalt de basiskleur geen 4.5:1: hemelblauw 3.69, rood 3.96, donkergeel 1.60. Groen haalt het wel (4.64), maar volgt voor de eenheid hetzelfde recept. |
| **Light: warning en highlight krijgen N900 als tekst bij hover en active** | Stap 900 is de donkerste stap en haalt op hover 4.45. N900 is op lichte kleuren toegestaan. |
| **Dark: vlakken van warning en highlight zijn neutral** | Donkergeel 900 is te licht voor een donker vlak: 3.35:1 met de pagina, en een link haalt er maar 3.06. De beschikbare documentatie staat grijs toe als een communicatiekleur niet kan. Lijnen, tekst en iconen blijven geel. |
| **Dark: vlakken van info, positive en negative starten bij 900** | Dit komt overeen met schaduwtint 3. Schaduwtint 1 en 2 bestaan niet in deze set. `bg-subtle` is daardoor gelijk aan `bg-default`. |
| **Dark: lintblauwe vlakken starten bij 800** | Stap 900 heeft 1.14:1 met de pagina (N900) en valt vrijwel weg. De beschikbare documentatie staat een lichtere stap toe om een vlak te laten opvallen. |
| **Dark: lintblauwe tekst start bij 200** | Met stap 300 haalt een link in een infomelding maar 4.26 en in een succesmelding 4.27. Met 200 is dat minimaal 5.9. |
| **Dark: basiskleur niet op 90% opacity** | Een verwijzing naar een Brand-token kan geen opacity meegeven; dat zou een vaste waarde worden. Grote vlakken (`info/positive/negative/warning/highlight-inverse.bg-document`) gebruiken stap 700, die er het dichtst bij ligt. `bg-default` houdt de volle basiskleur, zoals de beschikbare documentatie bij knoppen in hemelblauw en groen laat zien. |
| **Dark: `default.bg-subtle` is N800**, niet N900 | Strikt omdraaien (50 wordt 900) geeft dezelfde kleur als `bg-document`. Navigatiebalk en alleen-lezen-velden vallen dan weg. Gevolg: `bg-subtle` is gelijk aan `bg-default`. |
| **Dark: `default-inverse` blijft een donker vlak met witte tekst** | Dit token vult ook de backdrop. Omgedraaid zou die in dark mode licht oplichten. |
| **Dark: hover en active van info- en negative-inverse zijn 700 en 800**, in light 800 en 900 | Zo blijft de knop beter zichtbaar op de donkere pagina. |
| **Dark: hover en active van positive-inverse zijn 800 en 900** | Groen 600 en 700 zijn bijna gelijk (1.04:1), dus hover zou met 700 niet opvallen. |

## Keuzes die direct uit de beschikbare documentatie komen

| Keuze | Waarom |
|---|---|
| **Light: hover is 800 en active is 900** bij de inverse-varianten van lintblauw, hemelblauw, groen en rood | Komt overeen met de knoppen in de beschikbare documentatie (schaduwtint 4 en 3). |
| **`warning-inverse` en `highlight-inverse`: donkergeel met donkere tekst** | Donkergeel is een lichte kleur; daar hoort lintblauw of N900 op. Gekozen is N900, want lintblauw haalt op hover 4.20 en op active 2.89. |
| **Dark: accent-, action- en selected-inverse zijn stap 100 met lintblauwe tekst** | Zo toont de beschikbare documentatie lintblauwe knoppen in dark mode. Lintblauw zelf heeft 1.75:1 met de pagina. |

## Eigen kleuren per organisatie

Rijksorganisaties mogen naast lintblauw eigen kleuren gebruiken. Daarom verwijzen `accent-1`, `accent-2`, `accent-3`, `action-1` en `action-2` (en hun inverse-varianten) elk rechtstreeks naar lintblauw, en niet naar elkaar. Standaard zien ze er dus hetzelfde uit, maar een organisatie kan ze los van elkaar instellen.

- **`accent-2` en `accent-3`** zijn de plek voor eigen kleuren van de organisatie, bijvoorbeeld in vlakken of om iets uit te lichten. Voor `accent-2` is elke kleur uitgewerkt in `rhc-accent-2--duo.zip`.
- **`action-1`** kleurt de knoppen en **`action-2`** de links. Een andere kleur op `accent-2` verandert die dus niet. Wil een organisatie ook gekleurde knoppen, dan is dat een aparte, bewuste keuze.

| Type organisatie | Kleurgebruik volgens de beschikbare documentatie | Invulling |
|---|---|---|
| Type 1: Wetgevend (ministeries en agentschappen) | Lintblauw, met een klein aandeel accentkleur | `accent-2` = accentkleur |
| Type 2: Uitvoerend (uitvoeringsorganisaties) | Lintblauw en een primaire kleur, met een klein aandeel accentkleur | `accent-2` = primaire kleur, `accent-3` = accentkleur |

Een eigen kleur moet aan dezelfde contrasteisen voldoen, in light en dark mode.

## Overige keuzes

- **`action-2` is lintblauw.** Dit token kleurt de links, en die zijn in de beschikbare documentatie lintblauw.
- **`selected` verwijst naar `accent-1`.** Een geselecteerd element volgt zo altijd de hoofdkleur.
- **`warning` en `highlight` zijn bewust gelijk**: beide donkergeel. Ze verwijzen elk zelf naar Brand-tokens, zodat je er later één kunt wijzigen.

## Contrast

Per modus zijn 202 combinaties uit de NL Design System-eisen doorgerekend; alle halen de norm. Daarnaast halen overal 4.5:1:

- `color-document` en `color-subtle` op het eigen `bg-document`;
- gewone tekst en links op de `bg-default` van elke familie.

| | Laagste tekst (eis 4.5) | Laagste lijn (eis 3) |
|---|---|---|
| Light | 4.51, `info-inverse.color-default` | 3.22, `warning.border-default` |
| Dark | 4.51, `info-inverse.color-default` | 3.08, `info.border-active` |

Niet meegeteld: de lijnen van `disabled` en `disabled-inverse`. Die halen geen 3:1; WCAG stelt die eis niet aan uitgeschakelde elementen. De tekst van `disabled` haalt wel 4.5:1.

Let op in gebruik: een donkergeel vlak heeft 1.76:1 met wit. Gebruik je `warning-inverse` voor een knop, geef die dan een outline, zoals de beschikbare documentatie vraagt.

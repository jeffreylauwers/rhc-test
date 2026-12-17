# Rationale: Common-kleurtokens Rijkshuisstijl

Hoort bij `rhc-common-colors.json` (light) en `rhc-common-colors-dark.json` (dark). Beschrijft hoe de Brand-tokens (`rhc.color.*`) zijn toegewezen aan de Common-tokens (`basis.color.*`). Bij een conflict gaat contrast voor de beschikbare documentatie.

## Het recept voor de Common-tokens

De 18 kleuren volgen drie recepten. Welk recept een kleur volgt, hangt af van hoe licht of donker de basiskleur is. Wijkt een kleur in een tabel af, dan staat dat eronder bij de uitzonderingen.

| Kolom | Kleuren | Gebruikt in de basisset voor |
|---|---|---|
| Kleur | Hemelblauw, robijnrood, rood, bruin, groen en mosgroen | `info` (hemelblauw), `negative` (rood) en `positive` (groen) |
| Donkere kleur | Lintblauw, donkerblauw, paars, violet, donkerbruin en donkergroen | `accent-*`, `action-*` en `selected` (lintblauw) |
| Lichte kleur | Lichtblauw, roze, oranje, donkergeel, geel en mintgroen | `warning` en `highlight` (donkergeel) |
| Cool-gray | De grijstinten | `default` en `disabled` |

Deze indeling gaat alleen over contrast. Het is niet de indeling in donkere, midden en lichte kleuren uit de beschikbare documentatie.

T = tint, S = schaduwtint, B = basiskleur, G = cool-gray. **Vet** is de basiskleur. Staat er één waarde bij default, hover en active, dan is die voor alle drie gelijk. De kleuren die niet in de basisset zitten, zijn uitgewerkt voor `accent-2`.

### Light

| Token | Kleur | Donkere kleur | Lichte kleur | Cool-gray |
|---|---|---|---|---|
| bg-document | wit | wit | wit | wit |
| bg-subtle | T1 | T1 | T1 | G050 |
| bg-default / hover / active | T1 / T2 / T3 | T1 / T2 / T3 | T1 / T2 / T3 | G100 / G200 / G300 |
| border-subtle | T4 | T4 | **B** | G300 |
| border-default / hover / active | **B** / S5 / S4 | **B** / S5 / S4 | S4 / S3 / S2 | G500 / G600 / G700 |
| color-default / hover / active | S5 / S4 / S3 | **B** / S4 / S2 | S3 / S2 / S1 | G700 / G800 / G900 |
| color-subtle | S5 | **B** | S3 | G600 |
| color-document | G900 | G900 | G900 | G900 |

Uitzonderingen:

| Kleur | Verschil met de eigen kolom |
|---|---|
| Oranje | Zoals de kolom Kleur, maar met border-default / hover / active: S5 / S4 / S3; color-default / hover / active: S4 / S3 / S2; color-subtle: S4 |
| Geel | border-default / hover / active: S3 / S2 / S1; color-default / hover / active: S2 / S1 / S1; color-subtle: S2 |

### Light inverse

| Token | Kleur | Donkere kleur | Lichte kleur | Cool-gray |
|---|---|---|---|---|
| bg-document | **B** | **B** | **B** | G800 |
| bg-subtle | S5 | S5 | S5 | G900 |
| bg-default / hover / active | **B** / S4 / S2 | **B** / S4 / S2 | **B** / S5 / S4 | G700 / G800 / G900 |
| border-subtle | T5 | T5 | S4 | G500 |
| border-default / hover / active | T1 / wit / wit | T3 / T2 / T1 | S2 / S1 / S1 | G300 / G200 / G100 |
| color-default / hover / active | wit | wit | G900 | wit |
| color-subtle | wit | T2 | S1 | G300 |
| color-document | wit | wit | G900 | wit |

Uitzonderingen:

| Kleur | Verschil met de eigen kolom |
|---|---|
| Donkerblauw en violet | Zoals de kolom Kleur |
| Roze | bg-default / hover / active: **B** / S5 / S5; color-subtle: G900 |
| Oranje | bg-subtle: T5; bg-default / hover / active: **B** / T5 / T4; border-subtle: S5; color-subtle: G900 |

### Dark

| Token | Kleur | Donkere kleur | Lichte kleur | Cool-gray |
|---|---|---|---|---|
| bg-document | G900 | G900 | G900 | G900 |
| bg-subtle | S1 | S2 | S1 | G800 |
| bg-default / hover / active | S1 / S2 / S3 | S3 / S4 / S5 | S1 / S2 / S3 | G800 / G700 / G600 |
| border-subtle | S4 | **B** | S4 | G600 |
| border-default / hover / active | T5 / T4 / T3 | T4 / T3 / T2 | T5 / T4 / T3 | G400 / G300 / G200 |
| color-default / hover / active | T4 / T3 / T2 | T3 / T2 / T1 | T4 / T3 / T1 | G200 / G100 / G050 |
| color-subtle | T5 | T3 | T5 | G300 |
| color-document | G050 | G050 | G050 | G050 |

Uitzonderingen:

| Kleur | Verschil met de eigen kolom |
|---|---|
| Robijnrood | Zoals de kolom Donkere kleur |
| Paars | bg-subtle: S3; bg-default / hover / active: S4 / S5 / **B**; border-subtle: T5 |
| Oranje | Zoals de kolom Kleur |
| Geel | bg-default / hover / active: S1 / S2 / S2 |

### Dark inverse

| Token | Kleur | Donkere kleur | Lichte kleur | Cool-gray |
|---|---|---|---|---|
| bg-document | S5 | T1 | S5 | G700 |
| bg-subtle | S4 | T2 | S4 | G800 |
| bg-default / hover / active | **B** / S5 / S4 | T1 / T2 / T3 | **B** / S5 / S4 | G500 / G600 / G700 |
| border-subtle | T5 | T3 | S4 | G400 |
| border-default / hover / active | T1 / wit / wit | **B** / S4 / S3 | S2 / S1 / S1 | G200 / G100 / G050 |
| color-default / hover / active | wit | **B** / S4 / S3 | G900 | wit |
| color-subtle | T1 | **B** | G900 | G300 |
| color-document | wit | G900 | G900 | wit |

Uitzonderingen:

| Kleur | Verschil met de eigen kolom |
|---|---|
| Donkerblauw en violet | color-subtle: S4 |
| Roze | bg-subtle: S5; bg-default / hover / active: **B** / S5 / S5 |
| Oranje | bg-document: **B**; bg-subtle: T5; bg-default / hover / active: **B** / T5 / T4; border-subtle: S5 |

## Waar en waarom we afwijken van de beschikbare documentatie

| Keuze | Waarom |
|---|---|
| **Light: schaduwtint als tekstkleur** bij info, positive, negative, warning en highlight | Volgens de beschikbare documentatie zijn schaduwtinten voor states. De basiskleur haalt op de eigen tint 1 geen 4.5:1: hemelblauw 3.69, groen 3.73, rood 3.96, donkergeel 1.61. De eerste schaduwtint die het wel haalt is gekozen. |
| **`*-inverse.bg-active` is schaduwtint 2**, niet 3 (light) | Geeft meer verschil met hover (schaduwtint 4). Donkergeel is de uitzondering, zie hieronder. |
| **Dark: basiskleur niet op 90% opacity** | Een verwijzing naar een Brand-token kan geen opacity meegeven; dat zou een vaste waarde worden. Grote vlakken (`info/positive/negative/warning/highlight-inverse.bg-document`) gebruiken schaduwtint 5, die er het dichtst bij ligt. `bg-default` houdt de volle basiskleur, zoals de beschikbare documentatie bij knoppen in hemelblauw en groen laat zien. |
| **Dark: lintblauw-vlakken op schaduwtint 3, 4, 5** in plaats van 1, 2, 3 | Schaduwtint 1 heeft 1.02:1 met de pagina (G900) en is dus onzichtbaar. De beschikbare documentatie staat een lichtere schaduwtint toe om een vlak te laten opvallen. |
| **Dark: `default.bg-subtle` is G800**, niet G900 | Strikt omdraaien (050 wordt 900) geeft dezelfde kleur als `bg-document`. Navigatiebalk en alleen-lezen-velden vallen dan weg. Gevolg: `bg-subtle` is gelijk aan `bg-default`. |
| **Dark: `default-inverse` blijft een donker vlak met witte tekst** | Dit token vult ook de backdrop. Omgedraaid zou die in dark mode licht oplichten. |
| **Dark: hover en active van info-, positive- en negative-inverse zijn S5 en S4**, in light S4 en S2 | Zo blijft de knop beter zichtbaar op de donkere pagina. |

## Keuzes die direct uit de beschikbare documentatie komen

| Keuze | Waarom |
|---|---|
| **`warning-inverse` en `highlight-inverse`: donkergeel met donkere tekst** | Donkergeel is een lichte kleur; daar hoort lintblauw of G900 op. Gekozen is G900, want lintblauw haalt op hover 4.23 en op active 2.95. Schaduwtint 5 en 4 zijn de states; donkerder kan niet met donkere tekst. |
| **Dark: accent-, action- en selected-inverse zijn tint 1 met lintblauwe tekst** | Zo toont de beschikbare documentatie lintblauwe knoppen in dark mode. Lintblauw zelf heeft 1.75:1 met de pagina. |

## Eigen kleuren per organisatie

Rijksorganisaties mogen naast lintblauw eigen kleuren gebruiken. Daarom verwijzen `accent-1`, `accent-2`, `accent-3`, `action-1` en `action-2` (en hun inverse-varianten) elk rechtstreeks naar lintblauw, en niet naar elkaar. Standaard zien ze er dus hetzelfde uit, maar een organisatie kan ze los van elkaar instellen.

- **`accent-2` en `accent-3`** zijn de plek voor eigen kleuren van de organisatie, bijvoorbeeld in vlakken of om iets uit te lichten.
- **`action-1`** kleurt de knoppen en **`action-2`** de links. Een andere kleur op `accent-2` verandert die dus niet. Wil een organisatie ook gekleurde knoppen, dan is dat een aparte, bewuste keuze.

| Type organisatie | Kleurgebruik volgens de beschikbare documentatie | Invulling |
|---|---|---|
| Type 1: Wetgevend (ministeries en agentschappen) | Lintblauw, met een klein aandeel accentkleur | `accent-2` = accentkleur |
| Type 2: Uitvoerend (uitvoeringsorganisaties) | Lintblauw en een primaire kleur, met een klein aandeel accentkleur | `accent-2` = primaire kleur, `accent-3` = accentkleur |

Een eigen kleur moet aan dezelfde contrasteisen voldoen, in light en dark mode.

## Overige keuzes

- **`bg-subtle` is gelijk aan `bg-default`** bij de gekleurde families in light (en bij info, positive, negative, warning en highlight in dark): er is geen tint lichter dan tint 1.
- **`action-2` is lintblauw.** Dit token kleurt de links, en die zijn in de beschikbare documentatie lintblauw.
- **`selected` verwijst naar `accent-1`.** Een geselecteerd element volgt zo altijd de hoofdkleur.
- **`warning` en `highlight` zijn bewust gelijk**: beide donkergeel. Ze verwijzen elk zelf naar Brand-tokens, zodat je er later één kunt wijzigen.

## Contrast

Per modus zijn 202 combinaties uit de NL Design System-eisen doorgerekend; alle halen de norm. Daarbovenop halen ook `color-document` en `color-subtle` op `bg-document` overal 4.5:1.

| | Laagste tekst (eis 4.5) | Laagste lijn (eis 3) |
|---|---|---|
| Light | 4.51, `info-inverse.color-default` | 3.17, `warning.border-default` |
| Dark | 4.51, `info-inverse.color-default` | 3.54, `warning-inverse.border-active` |

Niet meegeteld: de lijnen van `disabled` en `disabled-inverse`. Die halen geen 3:1; WCAG stelt die eis niet aan uitgeschakelde elementen. De tekst van `disabled` haalt wel 4.5:1.

Let op in gebruik: een donkergeel vlak heeft 1.76:1 met wit. Gebruik je `warning-inverse` voor een knop, geef die dan een outline, zoals de beschikbare documentatie vraagt.

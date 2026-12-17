# Rationale: Brand- en Common-kleurtokens Rijkshuisstijl (OKLCH)

Hoort bij `rhc-brand-colors--oklch.json`, `rhc-common-colors--oklch.json` (light) en `rhc-common-colors-dark--oklch.json` (dark). Beschrijft hoe de Brand-tokens (`rhc.color.*`) zijn opgebouwd en hoe ze zijn toegewezen aan de Common-tokens (`basis.color.*`). Bij een conflict gaat contrast voor de beschikbare documentatie.

## De Brand-schaal

De 18 basiskleuren van de Rijkshuisstijl zijn het uitgangspunt en staan exact in de schaal. Daaromheen is per kleur een schaal van 9 stappen berekend in OKLCH.

| Stap | Contrast met wit | Waarvoor |
|---|---|---|
| 50 | 1.05 | Subtiele achtergrond (light) |
| 100 / 200 / 300 | 1.10 / 1.23 / 1.48 | Achtergrond default, hover en active (light); lijnen en tekst (dark) |
| 400 | 2.2, of de basiskleur bij lichte kleuren | Subtiele lijn (light); tekst (dark) |
| 500 | De basiskleur, of 5.1 bij lichte kleuren | Tekst, lijn en inverse vlak |
| 600 / 700 | Gelijke stappen tussen 500 en 800 | Hover en active (light); achtergrond active en hover (dark) |
| 800 | 15.1 | Achtergrond default (dark) |

- **Waarom 9 stappen.** Elke stap heeft een taak in light of dark mode. Een tiende stap zou nergens voor nodig zijn.
- **Vaste contrastwaarden.** Dezelfde stap heeft bij vrijwel elke kleur hetzelfde contrast met wit. Daardoor werkt hetzelfde recept voor bijna alle kleuren.
- **De basiskleur staat op 500, of op 400 bij lichte kleuren.** Licht zijn lichtblauw, roze, oranje, donkergeel, geel en mintgroen. Op 400 blijft de schaal van licht naar donker lopen, en op 500 staat dan een donkerdere variant die wel leesbaar is. De basiskleur is te herkennen aan de `$description`.
- **Tint.** De kleurtoon (hue) is per kleur in elke stap gelijk. De verzadiging (chroma) neemt af naar wit en zwart, en blijft binnen sRGB.
- **Cool-gray en wit** komen uit de beschikbare documentatie, met dezelfde waarden, omgezet naar OKLCH. De lichte stappen van de kleuren sluiten daarop aan. Cool-gray heeft één stap extra: 900, voor tekst en de donkere pagina.

Uitzonderingen in de schaal:

| Kleur | Wat | Waarom |
|---|---|---|
| Geel | Stap 50 t/m 300 zijn lichter dan bij andere kleuren | De basiskleur is zelf al heel licht (1.33 met wit) |
| Paars | Stap 800 is donkerder (17.97 met wit) | De basiskleur is al bijna 15.1, er bleef geen ruimte over voor hover en active |

## Waar de basiskleur staat

| Kleuren | Light: `color-default` | Light: `border-default` | Light: `inverse.bg-default` | Dark |
|---|---|---|---|---|
| Lintblauw, donkerblauw, paars, violet, donkerbruin, donkergroen | Ja | Ja | Ja | Als tekst op de lichte inverse |
| Robijnrood | Ja | Ja | Ja | `inverse.bg-default` |
| Rood | Ja | Ja | Ja | `border-default` en `inverse.bg-default` |
| Hemelblauw, groen, bruin, mosgroen | Nee, 600 | Ja | Ja | `border-default` en `inverse.bg-default` |
| Lichtblauw, roze, oranje, donkergeel, geel, mintgroen | Nee, 500 | Nee, 500 | Ja | Alle drie |

De basiskleur staat dus bij alle 18 kleuren op `inverse.bg-default` in light mode. Waar het op de andere plekken niet lukt:

- **Hemelblauw, groen, bruin en mosgroen** halen op wit net 4.5:1 (4.51 tot 4.55). Op elke getinte achtergrond zakken ze eronder: hemelblauw haalt 4.09 op stap 100.
- **De lichte kleuren** halen als tekst of lijn op stap 100 de eis niet: donkergeel haalt 1.59.

## Hoe deze set zich verhoudt tot de eerdere kleuropties

Met alle drie de sets zijn de Common-tokens zo in te vullen dat ze aan de contrasteisen voldoen. Ze verschillen in hoe dat lukt. De cijfers gaan over alle 18 kleuren.

| | Nieuwe kleuropties | DUO-kleuropties | Deze set (OKLCH) |
|---|---|---|---|
| Stappen per kleur | 11 | 10 | 9 |
| Basiskleuren gelijk aan de Rijkshuisstijl | Alle | Alle, behalve groen | Alle |
| Basiskleur op `color-default`, `border-default` en `inverse.bg-default`, light en dark samen | 48 van de 108 plekken | 48 van de 108 plekken | 67 van de 108 plekken |
| Contrast van de lichtste achtergrondtint (tint 1 of stap 100) met wit | 1.05 tot 1.34 | 1.05 tot 1.34 | 1.05 tot 1.11 |
| Light: `bg-subtle` verschilt van `bg-default` | Nee | Ja | Ja |
| Dark: achtergrond in de eigen kleur | Alle kleuren | 13 kleuren, de rest is grijs | Alle kleuren |
| Tinten zoals in de beschikbare documentatie | Ja | Grotendeels | Nee, opnieuw berekend |

De eerste twee sets gaan uit van een bestaand palet, waar de contrasteisen achteraf op zijn toegepast. Bij deze set zijn de eisen het vertrekpunt van de schaal. Daar staat tegenover dat de tinten nieuw zijn en nog afgestemd moeten worden met de beheerders van de Rijkshuisstijl.

## Het recept voor de Common-tokens

De 18 kleuren volgen drie recepten. Welk recept een kleur volgt, hangt af van hoe licht of donker de basiskleur is. Wijkt een kleur in een tabel af, dan staat dat eronder bij de uitzonderingen.

| Kolom | Kleuren | Gebruikt in de basisset voor |
|---|---|---|
| Kleur | Hemelblauw, robijnrood, rood, bruin, groen en mosgroen | `info` (hemelblauw), `negative` (rood) en `positive` (groen) |
| Donkere kleur | Lintblauw, donkerblauw, paars, violet, donkerbruin en donkergroen | `accent-*`, `action-*` en `selected` (lintblauw) |
| Lichte kleur | Lichtblauw, roze, oranje, donkergeel, geel en mintgroen | `warning` en `highlight` (donkergeel) |
| Cool-gray | De grijstinten | `default` en `disabled` |

Deze indeling gaat alleen over contrast. Het is niet de indeling in donkere, midden en lichte kleuren uit de beschikbare documentatie.

G = cool-gray. Een getal zonder letter is een stap van de kleur zelf. **Vet** is de basiskleur. Staat er één waarde bij default, hover en active, dan is die voor alle drie gelijk. De kleuren die niet in de basisset zitten, zijn uitgewerkt voor `accent-2`.

### Light

| Token | Kleur | Donkere kleur | Lichte kleur | Cool-gray |
|---|---|---|---|---|
| bg-document | wit | wit | wit | wit |
| bg-subtle | 50 | 50 | 50 | G50 |
| bg-default / hover / active | 100 / 200 / 300 | 100 / 200 / 300 | 100 / 200 / 300 | G100 / G200 / G300 |
| border-subtle | 400 | 400 | **400** | G300 |
| border-default / hover / active | **500** / 600 / 700 | **500** / 600 / 700 | 500 / 600 / 700 | G500 / G600 / G700 |
| color-default / hover / active | 600 / 700 / 800 | **500** / 600 / 700 | 500 / 600 / 700 | G700 / G800 / G900 |
| color-subtle | 600 | **500** | 500 | G600 |
| color-document | G900 | G900 | G900 | G900 |

Uitzonderingen:

| Kleur | Verschil met de eigen kolom |
|---|---|
| Robijnrood en rood | Zoals de kolom Donkere kleur |

### Light inverse

| Token | Kleur | Donkere kleur | Lichte kleur | Cool-gray |
|---|---|---|---|---|
| bg-document | **500** | **500** | **400** | G800 |
| bg-subtle | 600 | 600 | 300 | G900 |
| bg-default / hover / active | **500** / 600 / 700 | **500** / 700 / 800 | **400** / 300 / 200 | G700 / G800 / G900 |
| border-subtle | 400 | 400 | 500 | G500 |
| border-default / hover / active | 300 / 200 / 100 | 300 / 200 / 100 | 700 / 800 / 800 | G300 / G200 / G100 |
| color-default / hover / active | wit | wit | G900 | wit |
| color-subtle | wit | 200 | 800 | G300 |
| color-document | wit | wit | G900 | wit |

Uitzonderingen:

| Kleur | Verschil met de eigen kolom |
|---|---|
| Robijnrood en rood | color-subtle: 100 |
| Donkerblauw en violet | Zoals de kolom Kleur, maar met color-subtle: 100 |

### Dark

| Token | Kleur | Donkere kleur | Lichte kleur | Cool-gray |
|---|---|---|---|---|
| bg-document | G900 | G900 | G900 | G900 |
| bg-subtle | 800 | 800 | 800 | G800 |
| bg-default / hover / active | 800 / 700 / 600 | 800 / 700 / 600 | 800 / 700 / 600 | G800 / G700 / G600 |
| border-subtle | 600 | **500** | 500 | G600 |
| border-default / hover / active | **500** / 400 / 300 | 400 / 300 / 200 | **400** / 300 / 200 | G400 / G300 / G200 |
| color-default / hover / active | 400 / 300 / 200 | 400 / 300 / 200 | **400** / 300 / 200 | G200 / G100 / G50 |
| color-subtle | 400 | 400 | **400** | G300 |
| color-document | G50 | G50 | G50 | G50 |

Uitzonderingen:

| Kleur | Verschil met de eigen kolom |
|---|---|
| Robijnrood | Zoals de kolom Donkere kleur |
| Paars | bg-subtle: 600; bg-default / hover / active: 600 / **500** / **500**; color-default / hover / active: 300 / 200 / 200; color-subtle: 300 |

### Dark inverse

| Token | Kleur | Donkere kleur | Lichte kleur | Cool-gray |
|---|---|---|---|---|
| bg-document | 600 | 100 | **400** | G700 |
| bg-subtle | 700 | 200 | 300 | G800 |
| bg-default / hover / active | **500** / 600 / 700 | 100 / 200 / 300 | **400** / 300 / 200 | G500 / G600 / G700 |
| border-subtle | 400 | 400 | 500 | G400 |
| border-default / hover / active | 300 / 200 / 100 | **500** / 600 / 700 | 700 / 800 / 800 | G200 / G100 / G50 |
| color-default / hover / active | wit | **500** / 600 / 700 | G900 | wit |
| color-subtle | 100 | **500** | 800 | G300 |
| color-document | wit | G900 | G900 | wit |

Geen uitzonderingen.

## Waar en waarom we afwijken van de beschikbare documentatie

| Keuze | Waarom |
|---|---|
| **Eigen tinten en donkere stappen** in plaats van de tinten en schaduwtinten | Zo heeft elke stap een voorspelbaar contrast en een taak in light of dark mode. De basiskleuren en grijstinten zijn niet veranderd. |
| **Light: een donkere stap als tekstkleur** bij info, positive, warning en highlight | Volgens de beschikbare documentatie zijn donkere tinten voor states. De basiskleur haalt hier geen 4.5:1. |
| **Inverse van donkergeel wordt lichter bij hover en active**, niet donkerder | De tekst is donker. Met een lichter vlak wordt het contrast hoger, en dat werkt voor alle lichte kleuren, ook oranje. |
| **Dark: basiskleur niet op 90% opacity** | Een verwijzing naar een Brand-token kan geen opacity meegeven; dat zou een vaste waarde worden. Grote vlakken van info, positive en negative (`*-inverse.bg-document`) gebruiken daarom de donkerdere stap 600. Donkergeel houdt de basiskleur. |
| **Dark: `default.bg-subtle` is G800**, niet G900 | Strikt omdraaien (50 wordt 900) geeft dezelfde kleur als `bg-document`. Navigatiebalk en alleen-lezen-velden vallen dan weg. |
| **Dark: `default-inverse` blijft een donker vlak met witte tekst** | Dit token vult ook de backdrop. Omgedraaid zou die in dark mode licht oplichten. |

## Keuzes die direct uit de beschikbare documentatie komen

| Keuze | Waarom |
|---|---|
| **Light: hover en active van de lintblauwe knop zijn 700 en 800** | Deze stappen hebben hetzelfde contrast als schaduwtint 4 en 3 in de knoppen van de beschikbare documentatie. |
| **`warning-inverse` en `highlight-inverse`: donkergeel met donkere tekst** | Donkergeel is een lichte kleur; daar hoort lintblauw of G900 op. |
| **Dark: accent-, action- en selected-inverse zijn stap 100 met lintblauwe tekst** | Zo toont de beschikbare documentatie lintblauwe knoppen in dark mode. Lintblauw zelf heeft 1.75:1 met de pagina. |

## Eigen kleuren per organisatie

Rijksorganisaties mogen naast lintblauw eigen kleuren gebruiken. Daarom verwijzen `accent-1`, `accent-2`, `accent-3`, `action-1` en `action-2` (en hun inverse-varianten) elk rechtstreeks naar lintblauw, en niet naar elkaar. Standaard zien ze er dus hetzelfde uit, maar een organisatie kan ze los van elkaar instellen.

- **`accent-2` en `accent-3`** zijn de plek voor eigen kleuren van de organisatie, bijvoorbeeld in vlakken of om iets uit te lichten. Voor `accent-2` is elke kleur uitgewerkt in `rhc-accent-2--oklch.zip`.
- **`action-1`** kleurt de knoppen en **`action-2`** de links. Een andere kleur op `accent-2` verandert die dus niet. Wil een organisatie ook gekleurde knoppen, dan is dat een aparte, bewuste keuze.

| Type organisatie | Kleurgebruik volgens de beschikbare documentatie | Invulling |
|---|---|---|
| Type 1: Wetgevend (ministeries en agentschappen) | Lintblauw, met een klein aandeel accentkleur | `accent-2` = accentkleur |
| Type 2: Uitvoerend (uitvoeringsorganisaties) | Lintblauw en een primaire kleur, met een klein aandeel accentkleur | `accent-2` = primaire kleur, `accent-3` = accentkleur |

Een eigen kleur moet aan dezelfde contrasteisen voldoen, in light en dark mode.

## Overige keuzes

- **Dark: `bg-subtle` is gelijk aan `bg-default`.** Een aparte kleur zou een extra stap kosten voor een verschil dat nauwelijks zichtbaar is.
- **`action-2` is lintblauw.** Dit token kleurt de links, en die zijn in de beschikbare documentatie lintblauw.
- **`selected` verwijst naar `accent-1`.** Een geselecteerd element volgt zo altijd de hoofdkleur.
- **`warning` en `highlight` zijn bewust gelijk**: beide donkergeel. Ze verwijzen elk zelf naar Brand-tokens, zodat je er later één kunt wijzigen.

## Contrast

Per modus zijn 202 combinaties uit de NL Design System-eisen doorgerekend; alle halen de norm. Daarnaast halen overal 4.5:1:

- `color-document` en `color-subtle` op het eigen `bg-document`;
- gewone tekst en links op de `bg-default` van elke familie.

| | Laagste tekst (eis 4.5) | Laagste lijn (eis 3) |
|---|---|---|
| Light | 4.51, `info-inverse.color-default` | 3.04, `info-inverse.border-default` |
| Dark | 4.51, `info-inverse.color-default` | 3.00, `negative.border-default` |

Niet meegeteld: de lijnen van `disabled` en `disabled-inverse`. Die halen geen 3:1; WCAG stelt die eis niet aan uitgeschakelde elementen. De tekst van `disabled` haalt wel 4.5:1.

Let op in gebruik: een donkergeel vlak heeft 1.76:1 met wit. Gebruik je `warning-inverse` voor een knop, geef die dan een outline, zoals de beschikbare documentatie vraagt.

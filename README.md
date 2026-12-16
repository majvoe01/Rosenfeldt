Lavet til gruppen.

## 1. Farver

-Black: #000000
-Dark grey: #4B4B4B
-Light grey: #D9D9D9
-Off-white: #F7F7F7

## 2. Typografi

Skrifttype: Jost

## 3. Desktop typografi

H1: 64px / 4rem
H2: 32px / 2rem
H3: 20px / 1.25rem
H4: 18px / 1.125rem
Brødtekst: 16px / 1rem
Introduktionstekst: 18px / 1.125rem
Lille tekst: 14px / 0.875rem
Knapper: 14px / 0.875rem

## 4. Tablet typografi

H1: 48px / 3rem
H2: 28px / 1.75rem
H3: 20px / 1.25rem
H4: 18px / 1.125rem
Brødtekst: 16px / 1rem

## 5. Mobil typografi

H1: 36px / 2.25rem
H2: 24px / 1.5rem
H3: 20px / 1.25rem
H4: 18px / 1.125rem
Brødtekst: 16px / 1rem
Introduktionstekst: 16px / 1rem

På små mobiler reduceres H1 til 32px / 2rem. Se scss.

## 6. Store skærme og TV typografi

H1: 80px / 5rem
H2: 40px / 2.5rem
H3: 24px / 1.5rem
H4: 20px / 1.25rem
Brødtekst: 18px / 1.125rem
Introduktionstekst: 20px / 1.25rem
Lille tekst: 16px / 1rem
Knapper: 16px / 1rem

Alle fontstørrelser er skreves i rem i SCSS.

## 7. Font-weight

H1: 800
H2: 700
H3: 700
H4: 600
Brødtekst: 400
Navigation: 500
Dropdown: 400
Knapper: 500
Tekstlinks med pil: 700

Heroens anden tekstlinje anvender 300 som en grafisk undtagelse,
Logo og footer har deres egen komponenttypografi.

## 8. Line-height

H1: 1.1
H2: 1.2
H3: 1.3
H4: 1.4
Brødtekst: 1.6
Introduktionstekst: 1.6
Lille tekst: 1.5
Navigation: 1.5
Knapper: 1.5

Line-height skrives uden måleenhed i scss

## 9. 4-point spacing system

4-point spacing systemet bruges til padding, margin og gap. Det er et fælles system for afstande på hjemmesiden.

Anvendelse:

4px: Små detaljer.
8px: Afstand mellem overskrift og brødtekst.
12px: Indvendig afstand i knapper.
16px: Afstand mellem billede og overskrift.
20px: Sideafstand på mobil.
24px: Afstand mellem tekst og knap.
32px: Afstand mellem kort på desktop.
40px: Mindre sektionsafstande.
48px: Sektionsafstand på mobil.
64px: Sektionsafstand på tablet.
80px: Sektionsafstand på desktop.

## Sideafstande / vandret padding

Desktop: 64px
Tablet: 32px
Mobil: 20px
Lille mobil: 16px

## Sektionsafstande

Desktop: 80px
Tablet: 64px
Mobil: 48px
Lille mobil: 48px

## 10. Knapper

Minimumshøjde: 44px
Minimumsbredde: 44px
Padding top og bund: 12px
Padding højre og venstre: 24px
Afstand mellem tekst og pil: 12px
Border: 1px
Border-radius: 0
Font-weight: 500
Line-height: 1.5

Knapper skal have en tydelig hover.
Knapper skal have en synlig fokusmarkering WCAG 2.2 kriterie.
Knapper med baggrund understreges ikke ved hover.

## 11. Responsive breakpoints

Lille mobil: Op til 375px / 23.4375rem
Mobil: Op til 768px / 48rem
Tablet: Op til 1024px / 64rem
Desktop: Over 1024px
Store skærme: Fra 1920px / 120rem

Hjemmesiden skal testes fra 320px til 3840px.

## 12. WCAG 2.2 

Hjemmesiden udvikles med udgangspunkt i WCAG 2.2 AA.

Minimum 4,5:1 kontrast for almindelig tekst.
Minimum 3:1 kontrast for stor tekst.
Minimum 3:1 kontrast for relevante brugerfladeelementer.
Klikområder på mindst 24 x 24 CSS pixels. Vi anvender 44 x 44 for knapper.
Synlige fokusmarkeringer og mulighed for tastaturnavigation.
Logisk rækkefølge ved tastaturnavigation.
Semantisk HTML.
Logisk overskriftshierarki h1, h2, h3 etc.
Beskrivende linktekster.
Tilgængelige tekstalternativer til billeder og videoer.
Mulighed for 200% tekstforstørrelse uden tab af indhold.
Layout skal fungere ved 320 CSS pixels.
Ingen unødvendig vandret scrolling.
Tekst må ikke blive afskåret.
Brugeren skal kunne ændre tekstafstande.
Brugeren skal have mulighed for at zoom.

Det hele skal testes.

Kilde:
https://www.w3.org/TR/WCAG22/

## 13. HTML regler

Anvend semantisk HTML.
Anvend header, nav, main, section og footer.
Anvend som udgangspunkt 1 H1 pr. side.
Anvend H2 til hovedsektioner.
Anvend H3 til undersektioner.
Anvend H4 til yderligere undersektioner.
Anvend a til navigation.
Anvend button til knapper.
Anvend beskrivende klassenavne på engelsk.
Anvend små bogstaver i klassenavne.
Adskil ord i klassenavne med bindestreg.
Husk viewport meta-tag.

Håber det giver mening, ellers tjek opdateret styletile også

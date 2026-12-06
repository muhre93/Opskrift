# Design – Opskrifter (enkel udgave)

Bygger på "Mike’s opskrifter" (repo `muhre93/Mine-Opskrifter`), men er enklere.
Tema: **Dæmpet salvie** (Himmel let i grønt). Lyst, luftigt og mildt, med en salviegrøn accent og bløde pastelfliser. (Har tidligere været blå og rosa – grøn er valgt.) Appen er altid lys – den følger ikke telefonens mørke tilstand, så den ser ens ud på computer, tablet og telefon.

## Navn
- Første gang man logger ind, spørger appen om ens fornavn. Det gemmes i `users/{uid}/settings/main.name`.
- Overskriften bliver "<Navn>s opskrifter" (eller "<Navn>’ opskrifter", når navnet ender på s, x eller z). Navnet kan rettes under ⚙︎.
- Ikonet på hjemmeskærmen hedder "Opskrifter". På iPhone bruges navnet fra appen, hvis man lægger den på hjemmeskærmen, efter man har logget ind.

## Layout: Bento-forside → tre-panels køkkenbog
- Forsiden (`#/`) har søgefelt øverst, "Senest åbnet" som vandret billedrække og fliser (Favoritter stor, én flise pr. kategori, Alle opskrifter og Rediger kategorier).
- Gennemse (`#/c/<kategori>`) og opskrift (`#/r/<id>`):
  - **≥ 1024 px:** tre paneler: kategorier | liste | opskrift.
  - **1024–1499 px (tablet):** når en opskrift er åben, skjules kategorierne, så der kun står liste | opskrift. Kategorierne vises igen ved ‹ tilbage til listen.
  - **≥ 1500 px:** alle tre paneler også med en opskrift åben.
  - **760–1023 px:** kategorier | liste. Opskriften åbner i fuld bredde.
  - **< 760 px:** ét panel ad gangen, med kategorier som vandrette chips over listen.
- Tilføj opskrift: lille rund knap med **kokkehue** nederst til højre, med et gult "+"-mærke.

## Tilføj opskrift – enkel formular
Synligt fra start, i denne rækkefølge: Titel, Kategori, Ingredienser, Fremgangsmåde, Tid + Portioner, Noter, Original opskrift (foto).
- **AI-scanning** (Gemini) er gemt bag et lille rundt ✦-ikon til højre for "Titel". Et tryk folder boksen ud (Tag billede · Vælg billede · Indsæt tekst). Ikonet vises kun på en ny opskrift.
- **Flere felter ⌄** folder Tags, Kilde/link og Billede af retten ud; samme knap hedder så **Færre felter ⌃** og folder dem ind igen. Åbner af sig selv, hvis en af dem allerede har indhold.
- "Består af andre opskrifter", deling via link, eksport/import, PDF og "Scan mange" findes ikke i denne udgave. Nye felter skal bag "Flere felter", ikke i hovedformularen.

## Farver
| Rolle | Lys | Mørk (bruges ikke – gemt til senere) |
|---|---|---|
| Baggrund | #D3E0D8 | #0F1712 |
| Kort | #E3ECE6 | #17221B |
| Tekst | #1C2A22 | #E8F2EC |
| Dæmpet tekst | #4D6156 | #A3B8AC |
| Linjer | #BCCFC3 | #26352C |
| Accent (knapper, aktiv, trin-numre, AI-ikon) | #2A6B4D (hover #22583F) | #8FD3AE |
| Accent blød (valgt række, favorit-flise) | #B4D3C1 | #1E3A2B |
| Chips / felter | #CBDBD1 | #1C2A22 |
| Smørgul (plus-mærke, "hold skærm tændt") | #FFD76A | #E9C25A |
| Fejl | #B42318 | #FF8F8F |

App-ikon: den hvide skål med gul kant på salviegrøn baggrund (ca. #67B08C). Manifest: theme_color #2A6B4D, background_color #D3E0D8.

Pastel pr. kategori (baggrund / tekst). Kategori nr. *i* får `pal-((i+1) % 8)`:
`p0` rosa #F7CCDB/#6E1F3D · `p1` smørgul #FBE3A0/#5A4506 · `p2` lyseblå #C7DAF2/#1D3A63 · `p3` rosa #F6CBD6/#6B2236 ·
`p4` lavendel #DAD1F3/#3A2C6B · `p5` fersken #FAD2AF/#5E3210 · `p6` aqua #C3E4E4/#1C4A4A · `p7` salvie #D8E6BE/#33421A

## Skrift
- Overskrifter: **Instrument Serif** (400): appnavn, opskriftstitel, sektionstitler, trin-numre "01, 02 …"
- Brødtekst og knapper: **Geist** (400/500/600/700)

## Mål
Radius: kort og fliser 16–20 px, knapper 14 px, chips og piller 999 px, AI-knap rund 44 px.
Spacing-skala: 4 / 8 / 12 / 16 / 24 / 32.
Ikoner: emoji til kategorier, enkle linje-SVG'er i topbjælken, kokkehue-knappen og AI-ikonet (✦ gnister).

## Opskriftsvisningen
- Topbjælke: ‹ 🏠 til venstre, og ☀️ (hold skærmen tændt), ♡ (favorit), ✏️ (rediger) og ⋯ til højre. ⋯ indeholder kun "Send som tekst" og "Slet" (rød).
- Under titlen: én stille linje med kategori · tid · portioner. Derefter billede, ingredienser (kan krydses af), fremgangsmåde, noter og originalfotos. Tags og kilde står som en lille grå sektion nederst.

## Regler
- Opskrifter uden billede (i "Senest åbnet" og listerne) får deres første kategoris pastelfarve, aldrig grøn baggrundsfarve.
- Fliser, kort og rækker skal stå tydeligt mod den grønne baggrund: kraftige pasteller, tynd kant og let skygge. Ingen blege pasteller, der flyder ud i baggrunden.
- Lyst men dæmpet: baggrunden er en bleg salvie (#D3E0D8) og kortene råhvide (#E3ECE6), ikke rent hvide – rent hvidt blænder på telefonen. Accenten må ikke blive lysere end #2A6B4D. Intet i appen er rent hvidt (valgt tema: "Dæmpet salvie").
- Accentgrøn kun på det vigtigste: primærknap, aktiv/valgt, trin-numre, links og AI-ikonet.
- Lyst men dæmpet: baggrunden er en bleg salvie (#D3E0D8) og kortene råhvide (#E3ECE6), ikke rent hvide – rent hvidt blænder på telefonen. Accenten må ikke blive lysere end #2A6B4D. Intet i appen er rent hvidt (valgt tema: "Dæmpet salvie").
- Lister bruger mikrokort (billede · titel · tid og kategori · ♥), ikke tabeller.
- Brødtekst mindst 4.5:1 i kontrast, og touch-flader mindst 44 px.
- Skal virke på telefon (~375 px), tablet og computer.

## Data
- Kategorier og navn ligger i `users/{uid}/settings/main`, så hver person har sine egne.
Samme Firebase-projekt som Mike’s opskrifter (`mine-opskrifter`). Hver bruger har sine egne data under `users/{uid}/…`, så opskrifterne blandes ikke.

## Login og hjemmeskærm
- I browseren logger man ind med Google i et pop op-vindue.
- Åbnet fra hjemmeskærmen på Android kan pop op-vinduet ikke finde tilbage til appen (hvid side). Derfor sender knappen én videre til Chrome (`?login=app`), hvor man logger ind. Appen deler login med Chrome og genindlæser selv, når man vender tilbage.
- "Tilføj"/"Læg appen på hjemmeskærmen" bruger Chromes egen installér-dialog (`beforeinstallprompt`, fanget i `<head>`). Hvor den ikke findes (iPhone, andre browsere), vises en kort vejledning.

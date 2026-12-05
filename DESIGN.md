# Design – Opskrifter (enkel udgave)

Bygger på "Mike’s opskrifter" (repo `muhre93/Mine-Opskrifter`), men er enklere.
Tema: **Himmel let**. Lyst, luftigt og mildt, med en klar blå accent og bløde pastelfliser. Appen følger telefonens lyse eller mørke tilstand.

## Navn
- Første gang man logger ind, spørger appen om ens fornavn. Det gemmes i `users/{uid}/settings/main.name`.
- Overskriften bliver "<Navn>s opskrifter" (eller "<Navn>’ opskrifter", når navnet ender på s, x eller z). Navnet kan rettes under ⚙︎.
- Ikonet på hjemmeskærmen hedder "Opskrifter". På iPhone bruges navnet fra appen, hvis man lægger den på hjemmeskærmen, efter man har logget ind.

## Layout: Bento-forside → tre-panels køkkenbog
- Forsiden (`#/`) har søgefelt øverst, "Senest åbnet" som vandret billedrække og fliser (Favoritter stor, én flise pr. kategori, Alle opskrifter og Rediger kategorier).
- Gennemse (`#/c/<kategori>`) og opskrift (`#/r/<id>`):
  - **≥ 1024 px:** tre paneler: kategorier | liste | opskrift.
  - **760–1023 px:** kategorier | liste. Opskriften åbner i fuld bredde.
  - **< 760 px:** ét panel ad gangen, med kategorier som vandrette chips over listen.
- Tilføj opskrift: lille rund knap med **kokkehue** nederst til højre, med et gult "+"-mærke.

## Tilføj opskrift – enkel formular
Synligt fra start, i denne rækkefølge: Titel, Kategori, Ingredienser, Fremgangsmåde, Tid + Portioner, Noter, Original opskrift (foto).
- **AI-scanning** (Gemini) er gemt bag et lille rundt ✦-ikon til højre for "Titel". Et tryk folder boksen ud (Tag billede · Vælg billede · Indsæt tekst). Ikonet vises kun på en ny opskrift.
- **Flere felter** (link med "?") folder Tags, Kilde/link og Billede af retten ud. Feltet åbner af sig selv, hvis en af dem allerede har indhold.
- "Består af andre opskrifter", deling via link, eksport/import, PDF og "Scan mange" findes ikke i denne udgave. Nye felter skal bag "Flere felter", ikke i hovedformularen.

## Farver
| Rolle | Lys | Mørk |
|---|---|---|
| Baggrund | #F4F8FD | #0E141C |
| Kort | #FFFFFF | #16202B |
| Tekst | #172433 | #E8EEF6 |
| Dæmpet tekst | #5D6E85 | #93A3B8 |
| Linjer | #DCE6F3 | #243243 |
| Accent (knapper, aktiv, trin-numre, AI-ikon) | #2F6BC6 (hover #2559A8) | #7FA8EE |
| Accent blød (valgt række, favorit-flise, "?") | #D6E5F8 | #1F3352 |
| Smørgul (plus-mærke, "hold skærm tændt") | #FFD76A | #E9C25A |
| Fejl | #C2364F | #FF8FA3 |

Pastel pr. kategori (baggrund / tekst). Kategori nr. *i* får `pal-((i+1) % 8)`:
`p0` blå #D6E5F8/#1D3A63 · `p1` smørgul #FFF1C9/#5A4506 · `p2` mint #E3F3EA/#1E4B33 · `p3` rosa #FDE7EC/#6B2236 ·
`p4` lavendel #ECE8F8/#3A2C6B · `p5` fersken #FFE9D6/#5E3210 · `p6` aqua #DFF1F1/#1C4A4A · `p7` salvie #E9F0DC/#33421A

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
- Accentblå kun på det vigtigste: primærknap, aktiv/valgt, trin-numre, links og AI-ikonet.
- Lyst og luftigt: ingen brune eller creme-toner i appen. Madbillederne leverer de varme farver.
- Lister bruger mikrokort (billede · titel · tid og kategori · ♥), ikke tabeller.
- Brødtekst mindst 4.5:1 i kontrast, og touch-flader mindst 44 px.
- Skal virke på telefon (~375 px), tablet og computer.

## Data
Samme Firebase-projekt som Mike’s opskrifter (`mine-opskrifter`). Hver bruger har sine egne data under `users/{uid}/…`, så opskrifterne blandes ikke.

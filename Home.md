# Intro
Pensjonssimulator er en applikasjon som eksponerer APIer som er relatert til simulering av alderspensjon.

Følgende APIer er relevante for tjenestepensjonsordninger:

* For personer født før 1963:
    * Simuler alderspensjon fra folketrygden (V3)
    * Simuler folketrygdberegnet AFP etterfulgt av alderspensjon fra folketrygden
* For personer født fra og med 1963:
    * Simuler alderspensjon fra folketrygden (V4)
    * Simuler folketrygdbeholdning
    * Tidligst Mulig Uttak (TMU)

# APIer for personer født før 1963
## Simuler alderspensjon fra folketrygden (V3)
### Funksjonelt
Returnerer simulert beregning av alderspensjon fra folketrygden for de født før 1963 (beregninger etter kapittel 19 og/eller kapittel 20 i folketrygdloven).
### Teknisk
[Swagger](https://navikt.github.io/pensjon-ekstern-api/api/alderspensjon/simulering/simulerAlderspensjonV3.html)
## Simuler folketrygdberegnet AFP etterfulgt av alderspensjon fra folketrygden
### Funksjonelt
Returnerer simulert folketrygdberegnet AFP etterfulgt av alderspensjon fra folketrygden for brukere født før 1963 (beregninger etter kapittel 19 og/eller kapittel 20 i folketrygdloven). Kan brukes av tjenestepensjonsordninger for veiledning av sine medlemmer.
### Teknisk
[Swagger](https://navikt.github.io/pensjon-ekstern-api/api/alderspensjon/simuler-afp-etterfulgt-av-alder/afpogalder.html#/afp-etterfulgt-av-alderspensjon-controller/simulerAfpEtterfulgtAvAlderspensjonV0)

# APIer for personer født fra og med 1963
## Simuler alderspensjon fra folketrygden (V4)
### Funksjonelt
Returnerer årlig simulert beregning av alderspensjon fra folketrygden, gitt følgende input:
* dato for helt uttak
* optional: ønske om gradert uttak (uttaksgrad og tidspunkt)
* parametre som trengs for å beregne garantipensjon, som:
    * "år i utlandet etter fylt 16 år"
    * om ektefelle/partner/samboer (EPS) har alderspensjon eller inntekt over 2G)
        * brukes til å finne [hvilken sats (ordinær eller høy) som skal brukes for å beregne garantipensjon](https://lovdata.no/nav/rundskriv/r20-00)
* dato for når personen vil ha rett til AFP Offentlig Livsvarig
    * vil kunne ha betydning for første mulige uttak av alderspensjonen fra folketrygden
* antatt fremtidig inntekt

Det er lagt opp til maks en periode med gradert uttak (i tillegg til dato for helt uttak)

Resultatet er delt opp i inntektspensjon og garantipensjon. Garantitillegg er besluttet å ikke beregne (og dermed trenger vi heller ikke informasjon om sivilstand), siden det gjelder et veldig lavt antall (og færre og færre) personer

#### Nært Angitt Uttak (NAU)
Dersom personen har for lav opptjening til å kunne starte uttak med gitt input, vil tjenesten returnere et forslag til alder for uttak av gradert alderspensjon, uttaksgrad og alder for uttak av hel alderspensjon. Ingen beregning for dette vil bli returnert. Forslaget er basert på en algoritme for å finne det vi i NAV har kalt "Nært Angitt Uttak" (NAU). Algoritmen er i korthet slik:

Finn to punkter i det 3-dimensjonale koordinatsystemet der aksene er alder for gradert uttak, uttaksgrad og alder for helt uttak.

Det ene punktet er det som de angitte parameterne utgjør (det er ansett som det "beste" punktet, la oss kalle det "B").

Det andre punktet er det "dårligste" punktet for gradert uttak, dvs. det med høyest alder og lavest uttaksgrad. Punktet er: alder for gradert uttak = 1 måned før 67 år, uttaksgrad = 20 %, alder for helt uttak = 67 år. La oss kalle punktet "D".

Finn midtpunktet, "M", mellom de to punktene B og D, og simuler med parameterne som dette utgjør. Hvis vilkårsprøvingen gir avslag (pga. for lav opptjening), gjenta med midtpunktet mellom M og D. Hvis vilkårsprøvingen isteden gir innvilget, gjenta med midtpunktet mellom B og M (for å finne et bedre punkt nærmere B enn M). Fortsett inntil det ikke er flere punkter å forsøke.

Ved å velge midtpunktene blir algoritmen et binærsøk, der maks. antall nødvendige forsøk (simuleringer) blir 6. Det er fordi 2 opphøyd i 6 er 64, som er mer enn det maksimale antall punkter (60). Dette antallet kommer av at laveste alder for gradert uttak er 62 år, og høyeste er 66 år 11 måneder, hvilket utgjør et spenn på 60 måneder.

### Teknisk
[Swagger](https://navikt.github.io/pensjon-ekstern-api/api/alderspensjon/simulering2025/simulering2025.html#/alderspensjon-controller/simulerAlderspensjon)

## Simuler Folketrygdbeholdning
### Funksjonelt
Tjenesten utleverer simulert folketrygdbeholdninger som tjenestepensjonsordningene trenger for å fastsette samordningsbeholdning som danner grunnlag for beregning av samordningsfradrag i offentlig tjenestepensjon
### Teknisk
[Swagger](https://navikt.github.io/pensjon-ekstern-api/api/alderspensjon/simulering2025/simulering2025.html#/beholdning-controller/simulerFolketrygdbeholdning)

## Tidligst Mulig Uttak (TMU)
### Funksjonelt
* Returnerer tidligst mulige uttakstidspunkt gitt input om ønsket uttaksgrad og ønsket uttakstidspunkt for helt uttak
* Dersom man ikke har nok opptjening til å ta ut angitt uttaksgrad før helt uttak, vil tjenesten ikke returnere noe resultat
* Responsen inneholder en liste, grunnen til det er at man i utgangspunktet så for seg å kunne returnere tidligst mulige uttakstidspunkt for alle mulige uttaksgrader, men i første versjon av tjenesten vil det kun være (maks) et element i listen, nemlig tidligst mulige uttakstidspunkt for angitt uttaksgrad.
* Tidligst mulig uttak kan være avhengig av AFP Offentlig (for tidliguttak ved for lav opptjening), så om brukeren har eller kommer til å få rett til AFP Offentlig, kan datoen for når bruker har rett på AFP Offentlig sendes inn til tjenesten, og tjenesten vil da ta hensyn til det.
* Det er også mulig å bruke APIet til å feks sjekke når man tidligst kan ta ut 100% alderspensjon fra folketrygden uavhengig av AFP Offentlig ved å spesifisere uttaksgrad 100 og ingen datoer (teknisk sett sette dato for ønsket helt uttak og dato for når brukeren vil ha rett til AFP Offentlig lik NULL).
### Teknisk
[Swagger](https://navikt.github.io/pensjon-ekstern-api/api/alderspensjon/simulering2025/simulering2025.html#/uttak-controller/tidligstMuligUttak)

# Eksempler


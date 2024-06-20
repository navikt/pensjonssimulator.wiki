# Intro
Pensjonssimulator er en applikasjon som eksponerer APIer som er relatert til simulering av alderspensjon for personer født fra og med 1963:
* Simuler Alderspensjon
* Simuler Folketrygdbeholdning
* Tidligst Mulig Uttak (TMU)

# Funksjonell dok per API
## Simuler Alderspensjon
* Returnerer årlig simulert beregning av alderspensjon fra folketrygden fra tidspunktet pensjonen endres, gitt følgende input:
    * ønske om gradert uttak (uttaksgrad og tidspunkt) og dato for helt uttak
    * parametre som trengs for å beregne garantipensjon, som:
        * "år i utlandet etter fylt 16 år"
        * om ektefelle/partner/samboer (EPS) har alderspensjon eller inntekt over 2G)
            * brukes til å finne [hvilken sats (ordinær eller høy) som skal brukes for å beregne garantipensjon](https://lovdata.no/nav/rundskriv/r20-00)
    * dato for når personen vil ha rett til AFP Offentlig Livsvarig
        * vil kunne ha betydning for første mulige uttak av alderspensjonen fra folketrygden
    * antatt fremtidig inntekt
* lagt opp til maks en periode med gradert uttak (i tillegg til dato for helt uttak)
* resultatet er delt opp i inntektspensjon og garantipensjon
    * garantitillegg er besluttet å ikke beregne (og dermed trenger vi heller ikke informasjon om sivilstand), siden det gjelder et veldig lavt antall personer
* dersom personen har for lav opptjening til å kunne starte uttak med gitt input, vil tjenesten returnere et forslag til alder for uttak av gradert alderspensjon, uttaksgrad og alder for uttak av hel alderspensjon. Ingen beregning for dette vil bli returnert. Forslaget er basert på en algoritme for å finne det vi i NAV har kalt "Nært Angitt Uttak" (NAU).

## Simuler Folketrygdbeholdning

## Tidligst Mulig Uttak (TMU)
* Returnerer tidligst mulige uttakstidspunkt gitt input om ønsket uttaksgrad og ønsket uttakstidspunkt for helt uttak
* Dersom man ikke har nok opptjening til å ta ut angitt uttaksgrad før helt uttak, vil tjenesten ikke returnere noe resultat
* Responsen inneholder en liste, grunnen til det er at man i utgangspunktet så for seg å kunne returnere tidligst mulige uttakstidspunkt for alle mulige uttaksgrader, men i første versjon av tjenesten vil det kun være (maks) et element i listen, nemlig tidligst mulige uttakstidspunkt for angitt uttaksgrad.

# Eksempler

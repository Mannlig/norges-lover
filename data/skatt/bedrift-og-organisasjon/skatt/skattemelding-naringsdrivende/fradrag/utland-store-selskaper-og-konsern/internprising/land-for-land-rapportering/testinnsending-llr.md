<!-- innholds-hash: 2c0b12e92484ee988421690963169e91aa69c40114f527fa9449191751e05922 -->

# Testinnsending av land-for-land-rapport

## Kildeinformasjon

- **Kilde:** Skatteetaten – https://www.skatteetaten.no/bedrift-og-organisasjon/skatt/skattemelding-naringsdrivende/fradrag/utland-store-selskaper-og-konsern/internprising/land-for-land-rapportering/testinnsending-llr/
- **Sist oppdatert (kilde):** ukjent
- **Sist oppdatert i arkivet:** 2026-12-06T19:46:27Z

## Innhold

## Testinnsending av land-for-land-rapport

Før dere sender [land-for-land-rapport,](https://www.skatteetaten.no/bedrift-og-organisasjon/skatt/skattemelding-naringsdrivende/fradrag/utland-store-selskaper-og-konsern/internprising/land-for-land-rapportering/) kan dere teste filformatet.

### Kort om testinnsending

Vi anbefaler alle som skal levere opplysninger som filvedlegg å gjennomføre testinnsending. Ved å gjennomføre testinnsending får dere mulighet til å teste hele verdikjeden, både validering av filformatet, selve innsendingsprosessen og sjekk av tilbakemelding på innsendte data.

Testmiljøet er åpent hele året. 1. september endrer vi rapporteringsåret i skjemaet til kommende rapporteringsår.

#### Test filformatet selv

Før dere sender inn opplysninger på XML-format ønsker vi at dere tester filformatet selv. Som offentlig virksomhet kan ikke Skatteetaten anbefale noen valideringsverktøy fremfor andre. Det finnes mange gratis valideringsverktøy på internett som kan brukes. Det er også en XSD-validator i testmiljøet, slik at filvedlegg med formatfeil ikke skal være mulig å sende inn. Når filen dere skal sende godkjennes i testmiljøet er dere kommet langt på vei til en problemfri innrapportering.

### Innsending av testada

Når dere har en XML-fil klar, kan dere sende inn testdata her:

[Send land-for-land-rapport (TEST)](https://skatt-test.sits.no/web/innrapportering-land-for-land/)

Innsendte testdata kan bli benyttet til testformål i Skatteetaten. Testinnsendingene skal derfor ikke inneholde skarpe data om innsender eller tredjeparter.

#### Dere må ha en testperson

Dere må ha en testperson for å sende inn testfiler til Skatteetaten. Dere finner informasjon om dette på [Tenor testdatasøk](https://www.skatteetaten.no/testdata/). Når dere søker frem testperson er det viktig å sørge for at denne har riktig rolle i firma. Vi anbefaler å velge en testbruker som er daglig leder.

Vi gjør oppmerksom på at testpersonene ikke er personlige. Samme testperson kan dermed benyttes av flere testinnsendere.

#### Filens innhold

Testmiljøet inneholder kun syntetiske parter. Sender dere inn skarpe data blir innsendingen avvist. Filer som er pakket (zippet) blir også avvist.

I XML-filen må dere benytte følgende koder for MessageTypeIndic og DocTypeIndic:

- MessageTypeIndic skal være CBC401=This message contains new information. (Dette gjelder også for eventuelle endringer av tidligere innsendte leveranser. Ny leveranse erstatter den gamle i sin helhet. Derfor må både korrigert og uendret informasjon innrapporteres i den nye leveransen.)
- DocTypeIndic skal være OECD11=New Test Data. (Siden dette er en testinnsending)

### Tilbakemelding

Etter innsendingen vil dere motta en tilbakemelding i innboksen på Min side til TENOR-testbrukeren. Tilbakemeldingen viser status på innsendingen og lister ut eventuelle feil i innholdet.

---
*Automatisk hentet fra [Skatteetaten](https://www.skatteetaten.no/bedrift-og-organisasjon/skatt/skattemelding-naringsdrivende/fradrag/utland-store-selskaper-og-konsern/internprising/land-for-land-rapportering/testinnsending-llr/) av norges-lover-bot.*

## Endringshistorikk

- **2026-12-06** Første gang hentet

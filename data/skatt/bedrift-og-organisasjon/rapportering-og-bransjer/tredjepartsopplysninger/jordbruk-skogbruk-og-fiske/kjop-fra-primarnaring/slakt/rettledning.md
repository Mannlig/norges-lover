<!-- innholds-hash: 6e7290aa2e007e0d67643a87acd9b78454d1ce3b851034092d19d07d21a3d73f -->

# Rettledning for utfylling og innlevering av oppgaver over kjøp fra primærnæring – slakt

## Kildeinformasjon

- **Kilde:** Skatteetaten – https://www.skatteetaten.no/bedrift-og-organisasjon/rapportering-og-bransjer/tredjepartsopplysninger/jordbruk-skogbruk-og-fiske/kjop-fra-primarnaring/slakt/rettledning/
- **Sist oppdatert (kilde):** ukjent
- **Sist oppdatert i arkivet:** 2026-11-29T08:55:00Z

## Innhold

## Rettledning for utfylling og innlevering av oppgaver over kjøp fra primærnæring – slakt

### Kort om

Denne rettledningen gjelder for rapportering av opplysninger om omsatt slakt. Rettledningen angir hvilke næringsdrivende som er opplysningspliktige, hva som omfattes av opplysningsplikten og hvordan rapporteringen skal foregå.

### Hvem skal levere opplysninger

Næringsdrivende som utøver næring ved å kjøpe eller omsette slakt er pliktig til ukrevet å gi opplysninger om all omsetning direkte fra produsent. Næringsdrivende som kjøper slakt videreforedlet fra slakteri, eller fra grossist, er ikke rapporteringspliktige på ordningen.

### Hvilken informasjon skal rapporteres

#### Organisasjonsnummer og navn til opplysningspliktig

Oppgavegivernummeret er identisk med den opplysningspliktiges organisasjonsnummer i Enhetsregisteret i Brønnøysund. Alle opplysningspliktige som rapporterer kontrollopplysninger over omsatt slakt til Skatteetaten blir registrert med organisasjonsnummer i Skatteetatens oppgavegiverregister. Bruk alltid dette nummeret når du leverer kontrollopplysninger, også dersom du tar kontakt med Skatteetaten.

Du skal også oppgi navnet til den opplysningspliktige.

#### Identifisering av produsent

Oppgi organisasjonsnummer eller fødselsnummer til produsenten

For personlig skattepliktige som er eneinnehaver av virksomhet (enkeltmannsforetak) skal oppgaven enten inneholde innehaverens fødselsnummer eller virksomhetens ni-sifrede organisasjonsnummer, tildelt av Enhetsregisteret i Brønnøysund. Ett av disse numrene må alltid benyttes.

Oppgaver for upersonlige skattepliktige (aksjeselskap og lignende) skal rapporteres med ni-sifret organisasjonsnummer.

Du skal også oppgi fullstendig navn til produsenten.

#### Beløpspostene

Oppgi omsetningen med produsenten. Det er samlet nettoverdi eksklusiv merverdiavgift av omsetningen pr produkt pr produsent inkludert eventuelle tilskudd som utbetales i forbindelse med salgsoppgjøret som skal oppgis. Beløpet skal angis i kroner med eller uten desimaler. Dersom det benyttes desimaler, skal punktum være skille mellom kroner og øre i XML-filen.

#### Antall dyr

Det skal oppgis antall dyr pr slaktekode pr produsent. Antall dyr skal oppgis som positivt heltall eller null. En verdi i elementet må oppgis.

#### Produkttype/slaktekode

Det finnes ulike typer slakt. Type og verdi som skal legges i formatet er:

| Type slakt | Verdi |
| --- | --- |
| Hest/føll | hest/foell |
| Storfe | storfe |
| Kalv | kalv |
| Gris | gris |
| Purke/råne | purke/raan |
| Sau/lam | sau/lam |
| Geit/kje | geit/kje |
| Smågris | smaagris |
| For.dyr/kalv | for.dyr/kalv |
| Livdyr | livdyr |
| Ull | ull |
| Annet | annet |
| Retur | retur |
| Reinsdyr | reinsdyr |
| Hjort | hjort |
| Fjørfe | fjoerfe |
| Frakt | frakt |

Husk at retur og frakt normalt skal oppgis med negativt fortegn i beløpsfeltet.

### Når skal du rapportere

Kontrollopplysninger skal sendes via skatteetaten.no til Skatteetaten. Frist for rapportering av kontrollopplysninger er 1. februar året etter inntektsåret.

Dersom opplysningspliktig får problemer med å overholde innleveringsfristen, skal Skatteetaten kontaktes via e-postadresse grunnlagsdata@skatteetaten.no

Det gjøres oppmerksom på at det ikke blir gitt utsettelse med rapporteringsfristen.

### Hvordan skal du rapportere

#### Riktig identifisering av oppgaven

Hver oppgave må ha en unik identifikator (nøkkel). Den unike identifikatoren for en oppgave er satt sammen av:

- Inntektsår
- Organisasjonsnummer til opplysningspliktig
- Oppgaveeiers organisasjonsnummer, fødsels- eller D-nummer
- Produkt

Det er viktig å rapportere nøyaktig på disse feltene. Trenger du senere å korrigere eller slette opplysninger på en tidligere rapportert oppgave, må den nye oppgaven ha samme unike identifikator som den opprinnelige oppgaven.

#### Innsending

Oppgaver over kjøp fra primærnæring – slakt skal sendes inn via skatteetaten.no.

Det er tre måter å sende inn oppgaver :

Tredjepartsopplysninger kan sendes direkte fra sluttbrukersystemet til Skatteetaten med maskin-til-maskin-integrasjon (M2M) i JSON-format. Dette krever at systemet ditt er koblet til Skatteetatens mottaks-API med en systembruker. [Les mer om Skatteetatens API-er her.](https://skatteetaten.github.io/api-dokumentasjon/)

#### [RF-1301 Tredjepartsopplysninger som vedlegg](https://www.skatteetaten.no/skjema/tredjepartsopplysninger-som-vedlegg/)

Når du åpner "RF-1301 Tredjepartsopplysninger som vedlegg", må oppgavetype: "primærnæringene – kjøp og tilskudd" velges som type tredjepartsopplysning i hovedskjema, deretter må "type primærnæringsoppgave" settes til "slakt". Deretter går du til fanen: "Oversikt – skjema og vedlegg". Der kan du laste opp XML-fil (se "Beskrivelse av filformatet") med kontrollopplysninger for slakt og sende inn.

#### [Manuelt skjema kjøp fra primærnæring – slakt](https://www.skatteetaten.no/bedrift-og-organisasjon/rapportering-og-bransjer/tredjepartsopplysninger/jordbruk-skogbruk-og-fiske/kjop-fra-primarnaring/slakt/)

På grunn av begrensninger bør du ikke sende inn flere enn ca 50 oppgaver i en leveranse. (Send heller flere leveranser med færre oppgaver)

Vi gjør oppmerksom på at vi ikke kan motta kontrollopplysningene via e-post.

#### Ingen oppgaver å levere

Opplysningspliktige som ikke har oppgaver å levere for året det rapporteres for, må rapportere elektronisk at de ikke har noen oppgaver å levere. Dette gjøres i skjemaet for manuell registrering Kjøp fra primærnæring - slakt, som egen leveransetype i skjema RF-1301 Tredjepartsopplysninger som vedlegg, eller gjennom vår maskin- til- maskin løsning.

#### Beskrivelse av filformatet

Formatbeskrivelsene viser hvordan en JSON eller en XML-fil for rapportering av oppgavene skal bygges opp. Lenker:

- [Formatbeskrivelse Slakt- JSON](https://skatteetaten.github.io/api-dokumentasjon/api/innrapportering-slakt)
- [Formatbeskrivelse Slakt- XML](https://www.skatteetaten.no/bedrift-og-organisasjon/rapportering-og-bransjer/tredjepartsopplysninger/jordbruk-skogbruk-og-fiske/kjop-fra-primarnaring/slakt/formater-og-tekniske-spesifikasjoner/)

Eventuelle endringer fra fjorårets rapportering er flagget.

Formatbeskrivelsene skal benyttes av opplysningspliktige/innsendere som skal rapportere kontrolloppgaver via Altinn-skjemaet RF-1301 Tredjepartsopplysninger som vedlegg. Eller gjennom vår maskin- til- maskin løsning.

### Rette feil

#### Erstatningsoppgaver

En erstatningsoppgave er en helt ny oppgave med ny informasjon om en produsent og produkttype for slakt som er levert tidligere i et inntektsår. All informasjon som var riktig i opprinnelig oppgave skal også være med i erstatningsoppgaven, i tillegg til korrigert beløp.

Dersom opplysningspliktig oppdager feil på kontrollopplysninger som er innsendt, må det sendes inn erstatningsoppgaver for å korrigere feilene. Korrigeringer kan enten sendes:

- via manuelt skjema Kjøp fra primærnæring – slakt
- via skjema RF-1301 Tredjepartsopplysninger som vedlegg
- via maskin- til- maskin løsning

Erstatningsoppgaver skal sendes til Skatteetaten så snart som mulig. Dette gjelder uansett når på året feilen blir oppdaget.

#### Uidentifiserbare oppgaver

Dersom det blir levert oppgaver med ugyldig eller manglende fødsels-/organisasjonsnummer for produsent, vil disse bli listet ut på en feilliste som følger med tilbakemeldingen.

Disse oppgavene må rapporteres på nytt med riktig fødselsnummer eller organisasjonsnummer (se "Identifisering av oppgavene").

#### Dubletter

Dubletter betyr at det er sendt inn to oppgaver med samme produsent-identifikasjon for slakt i samme leveranse. Disse vil fremgå av tilbakemeldingens feilliste. For å korrigere en oppgave som har blitt avvist i dublettkontrollen, må det sendes inn en ny oppgave med produsent-identifikasjon og korrekt beløp.

#### Unumeriske beløp

Ved rapportering av oppgaver kan det oppgis heltall eller desimaltall i beløpsposten. Dersom det fylles inn bokstaver og andre tegn i elementene, vil oppgaven(e) avvises og vises på feillisten, som er vedlagt tilbakemeldingen for innsendte kontrollopplysninger. For å korrigere slike feil må hele oppgaven med all informasjon om produsenten sendes inn på nytt etter at unumeriske verdier er rettet i beløpselementene.

#### Feil i oppgitt beløp eller antall dyr

Dersom en opplysningspliktig ønsker å endre opplysninger i en kontrolloppgave for en produsent, må opplysningspliktig rapportere en erstatningsoppgave. Det vil si at det må rapporteres en ny korrigert kontrolloppgave for denne produsenten og produktet. Ønsker opplysningspliktig å fjerne en kontrolloppgave, må kontrolloppgaven for denne produsenten rapporteres på nytt med null i beløps- og antall-feltene. Ved utarbeidelse av erstatningsoppgave for slakt må man være spesielt oppmerksom hvis det er endringer i slaktekode/produkt. Da må det rapporteres en erstatningsoppgave med null i beløp og antall for produsenten med det opprinnelige produktet og en ordinær oppgave for produsenten med nytt produkt, antall og beløp. Husk at selv om det bare skal rapporteres en korrigert kontrolloppgave for produsent og produkt må leveransen inneholde leveranse- og oppgavegiverelement, samt oppgavesummering.

#### Eksempel:

Kr 13 200 er rapportert i første leveranse og antall er 20. Dersom riktig beløp skal være kr 14 100 og antall skulle være 5, må det sendes inn en erstatningsoppgave på denne produsenten og produktet med kr 14 100 i beløpsfeltet og 5 i antallsfeltet. I Skatteetaten erstatter denne nye oppgaven den tidligere innsendte oppgaven i sin helhet.

Dersom riktig beløp skulle være mindre enn det som tidligere er rapportert, for eksempel kr 0, må det sendes inn en erstatningsoppgave med kr 0. I Skatteetaten erstatter denne nye oppgaven den tidligere innsendte oppgaven i sin helhet.

#### Feil oppgitt organisasjons- eller fødselsnummer på produsent

Ved feil i organisasjons- eller fødselsnummer i oppgaven, må det rapporteres to nye oppgaver, en oppgave med feilen i organisasjons- eller fødselsnummer der slakt rapporteres med null i beløp og antall og en ny oppgave der riktig fødsels- eller organisasjonsnummer/slakt rapporteres med beløp og antall.

### Hva bruker vi opplysningene til

Kontrollopplysninger for primærnæring brukes ved kontroll av skattepliktige og utgjør Skatteetatens kontrollgrunnlag. Behandlingen av kontrollopplysningene innebærer:

- mottaks- og kvalitetskontroll i Skatteetaten i forbindelse med rapporteringen
- kontroll av skattepliktiges oppførte beløp i næringsoppgaven
- kontroll av skattepliktiges årsoppgave for merverdiavgift

evt. skjønnsfastsettelse av næringsdrivende

### Aktuelt regelverk

- skatteforvaltningsloven § 7-5 femte ledd, jf.
- skatteforvaltningsforskriften §§ 7-5-10 til 7-5-12.

#### Ingen dispensasjonsadgang ved opplysningsplikt

Skatteetaten kan ikke gi den enkelte opplysningspliktige dispensasjon fra opplysningsplikten. Tredjepartsopplysninger som ikke er levert innen fristen kan som hovedregel ilegges tvangsmulkt.

#### Tvangsmulkt ved for sent eller ikke leverte oppgaver

Opplysningspliktige som ikke har levert oppgaver innen fristen, kan ilegges tvangsmulkt, jf. skatteforvaltningsloven § 14-1

Opplysninger anses ikke levert når de:

- er helt uteblitt
- Ikke er sendt elektronisk, men er sendt eller levert til lokalt skattekontor
- mangler 11-sifret fødselsnummer eller D-nummer for personlige skattepliktige
- mangler 9-sifret organisasjonsnummer
- mangler fullt navn, adresse og landkode til personer som ikke er tildelt fødsels- eller organisasjonsnummer
- er levert på en måte som ikke følger Skatteetatens bestemmelser

Vedtak om tvangsmulkt sendes ut noen dager etter ordinær frist med orientering om at mulkt vil løpe fra en bestemt fremtidig dato hvis opplysningene ikke blir levert. Tvangsmulkten utgjør ett halvt [rettsgebyr](https://www.skatteetaten.no/satser/rettsgebyr/) per dag opplysningene uteblir og opp til 50 rettsgebyr.

Du unngår tvangsmulkt ved å levere opplysningene innen den nye fristen som er gitt i vedtaket. Da starter ikke den varslede tvangsmulkten å løpe.

#### Oppdatering av kontaktopplysninger

Skatteetatens oppgavegiverregister henter opplysningspliktiges organisasjonsnavn og adresse automatisk fra Enhetsregisteret i Brønnøysund. Det er derfor viktig at disse opplysningene til enhver tid er oppdatert. Dette gjøres ved å fylle ut [samordnet registermelding](https://www.altinn.no/skjemaoversikt/bronnoysundregistrene/samordnet-registermelding---registrering-av-nye-og-endring-av-eksisterende-foretak-og-enheter/).

Skatteetaten sender ut informasjonsbrev og vedtak til opplysningspliktige elektronisk i innboks på altinn.no eller innboks hos Skatteetaten.no. De som skal motta varsel om nye meldinger i innboksene på vegne av virksomheten, må registrere e-postadresse og mobilnummer for SMS i Altinn. Fyll ut «Din kontaktinformasjon for virksomheten» og «Varslingsadresser for virksomheten» under virksomhetens «Profil» i Altinn.

Endringer i Skatteetatens oppgavegiverregister om kontaktinformasjon, dvs. navn og telefon-/mobilnummer og e-postadresse til kontaktperson i forbindelse med innsending av tredjepartsopplysninger, kvitteringer og feilmeldinger, må meldes til Skatteetaten på skjema: [RF-1312 Nye opplysninger til oppgavegiverregisteret – tredjepartsopplysninger](https://www.skatteetaten.no/skjema/tredjepartsopplysninger---nye-opplysninger-til-oppgavegiverregisteret/).

### Kontaktinformasjon for leveransen

Ved innsending må du oppgi kontaktinformasjon for leveransen, dvs. navn og telefonnummer for kontaktperson for den spesifikke leveransen. Du bør i tillegg oppgi en e-postadresse og et mobilnummer hvor varsel (SMS) om meldinger (kvitteringer/feilmeldinger) kan sendes.

### Tilbakemelding fra Skatteetaten

Den opplysningspliktige får en tilbakemelding i innboksen på skatteetaten.no når Skatteetaten har behandlet opplysningene. Har du oppgitt mobilnummer eller e-post i innsendingen, får du varsel på SMS/e-post når tilbakemeldingen har kommet.

Det er viktig at du kontrollerer tilbakemeldingen ved mottak, slik at eventuelle feil i de innleverte oppgavene kan rettes opp snarest mulig. Har du ikke mottatt tilbakemeldingen innen et par dager, må du kontakte oss på e-post: grunnlagsdata@skatteetaten.no

### Feil på innsendte leveranser

Leveranser som er avvist vil vises på tilbakemelding og feilliste. Avviste leveranser kan skyldes at det er for mange feil eller avvik på innsendte oppgaver, eller at oppgitt leveransetype på leveransen er feil eller mangler. Det er derfor viktig at du setter deg inn i hvordan korreksjoner rapporteres. Ta kontakt for å avklare fremgangsmåte for å korrigere feil hvis du er usikker.

### Annullering av leveranser

Dersom du har behov for å annullere en leveranse, må Skatteetaten kontaktes.

### Testing

For å avdekke mulige feil slik at selve rapporteringen blir mest mulig korrekt, anbefaler Skatteetaten at opplysningspliktig sender inn testoppgaver. Les mer om [innsending av testoppgaver her](https://www.skatteetaten.no/no/Bedrift-og-organisasjon/rapportering-og-bransjer/tredjepartsopplysninger/Testinnsending-xml/).

### Roller og rettigheter

Når du skal sende inn tredjepartsopplysninger må du ha tilgang på vegne av virksomheten du skal rapportere for. For å logge inn på Skatteetaten.no må du ha et norsk fødselsnummer eller D-nummer.

For å fylle ut og sende inn skjemaet må du ha en av disse tilgangspakkene, eller tilgang via enkelttjenestedelegering.

- Ansvarlig revisor
- Regnskapsfører med signeringsrett
- Regnskapsfører uten signeringsrett
- Revisormedarbeider
- Skattegrunnlag
- [Enkelttjenestedelegering](https://info.altinn.no/hjelp/ny-tilgangsstyring/enkelttjenester/) må gjøres på nytt for de nye skjemaene.

Hvis tilgangen til Altinn II-skjemaet var gjort med direkte tjenestedelegering, det vil si tilgang uten rolle eller pakke, må tilgangen delegeres på nytt.

Hvis du ikke har noen av disse rollene, må du kontakte en person i virksomheten din som kan administrere tilganger i Altinn.

Kontakt [Altinn brukerservice](https://www.altinn.no/hjelp/) hvis du har problemer med tilganger.

### Innhenting av fødsels- og organisasjonsnummer

Dersom du som opplysningspliktig har behov for å innhente fødselsnummer eller D-nummer fra andre enn eier, må du sende en skriftlig og begrunnet søknad til skattekontoret. Du kan kostnadsfritt få utlevert inntil 4 opplysninger per uke.

Har du en lengre liste med opplysninger du ønsker å få utlevert, må du betale for å få opplysningene. Omfatter forespørselen mer enn 4 personer, skal den sendes til:

Skatteetaten Postboks 9200 Grønland 0134 Oslo

Du kan også bruke vårt [kontaktskjema](https://www.skatteetaten.no/skjema/rf-1306-kontaktskjema-skatteetaten-bedrift/).

Organisasjonsnummer kan innhentes hos:

Brønnøysundregistrene Enhetsregisteret Postboks 900 8910 Brønnøysund [www.brreg.no](https://www.brreg.no/)

### Tildeling av D-nummer

Tildeling av D-nummer er regulert i forskrift 14. juli 2017 nr. 1201 til folkeregisterloven. Det kommer frem av forskriften hvem som fysisk kan tildeles et D-nummer og hvem som kan rekvirere D-nummer, se [§ 2-2-3](https://lovdata.no/SF/forskrift/2017-07-14-1201/%C2%A72-2-3) og [§ 2-2-4](https://lovdata.no/SF/forskrift/2017-07-14-1201/%C2%A72-2-4)

Skattepliktige som ikke har/kan få fødselsnummer skal ha D-nummer. De skattepliktige kan henvende seg til spesifikke skattekontor for tildeling av D-nummer. For mer informasjon om fremgangsmåten for å rekvirere D-nummer, se [her.](https://www.skatteetaten.no/person/folkeregister/identitetsnummer-og-elektronisk-id/d-nummer/)

---
*Automatisk hentet fra [Skatteetaten](https://www.skatteetaten.no/bedrift-og-organisasjon/rapportering-og-bransjer/tredjepartsopplysninger/jordbruk-skogbruk-og-fiske/kjop-fra-primarnaring/slakt/rettledning/) av norges-lover-bot.*

## Endringshistorikk

- **2026-11-29** Første gang hentet

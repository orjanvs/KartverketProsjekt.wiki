Welcome to the KartverketProsjekt wiki!

# Bruksanvisning for å kjøre applikasjonen:

## Startside – ikke innlogget (Home):
### Det første en møter er en side hvor du har en håndfull valg:
* Logo på toppen til venstre av nettsiden som alltid tar deg tilbake til startsiden, uansett hvilken side du er på.
* Du kan trykke på knappen på midten av skjermen, som tar deg til en innloggingsside (Login).
* Du kan trykke på dropdown-knappen oppe til høyre for å enten registrere bruker eller logge inn.
* Du kan trykke på knappen på bunn av nettsiden («Registrer deg») for å komme rett til registreringssiden (Register).

## Startside – innlogget (Home):
### Du har en nav-bar på toppen av nettsiden som inneholder flere ting:
* En knapp som tar deg til registrering av ny innmelding (AddForm).
* En dropdown-meny som gir deg valget mellom Innmeldingsoversiktene (ListForm og MapListForm).
* En knapp (din e-mail) som tar deg til din profilside (ProfilePage).
* En dropdown-meny som viser en knapp hvor du kan logge ut.

## Registreringsside (Register):
### Her møter du en side hvor du kan registrere bruker:
* Du må skrive inn:
1. Fornavn.
2. Etternavn.
3. E-mail.
4. Passord som inneholder minimum 12 tegn, et spesialtegn, minimum en stor og en liten bokstav og minimum ett tall.

## Innloggingsside (Login):
### Her møter du en side hvor du kan logge inn:
* Du må skrive inn:
1. E-mail.
2. Passord.
* Når du logger inn, kommer du videre til innmeldingsoversikten.

## Innmeldingsoversikt – Tabellvisning (ListForm):
* Som innmelder ser du en oversikt over dine innmeldinger, eller hvis du er logget inn som saksbehandler, ser du en oversikt over alle                     innmeldinger fra alle innmeldere.
* Du har flere ulike valg her:
1. Du kan bruke filter som viser status eller kartlag
2. Du kan søke etter alt innhold i innmeldingene
3. Du kan sortere ved å trykke på knappene «Dato», «Tittel», «Fylke», «Kommune», «Kartlag», «Vedlegg» og «Status».
* Du har også en pil som peker mot høyre bak hver innmelding som ved klikk tar deg videre til ViewReport (Innmeldingen).

## Innmeldingsoversikt – Kartvisning (MapListForm):
* Her har du mulighet til å endre kartlag på høyresiden av kartet.
* Du ser også alle innmeldingene dine (som innmelder) og alle innmeldinger (som saksbehandler) visuelt i kartet, som du også kan trykke           deg inn på og komme rett til Innmeldingen i seg selv. 
* I områder med mange innmeldinger vil visningen se annerledes ut ved å vise hvor mange innmeldinger det er i det området. Ved å trykke           på disse vil kartet zoomes mer og mer inn og til slutt vise eksakt hvor innmeldingen befinner seg på kartet.

## Melde inn feil (AddForm):
* Her legger du inn tittel og beskrivelse på innmeldingen du ønsker å gjøre. 
* Du har mulighet til å legge inn vedlegg som for eksempel bilder (dette er kun et proof of concept). Dette lagrer filstien som en      string. 
* Du må også velge kartobjekter på venstre side av kartet og markere hva du ønsker å registrere som feil. Her har du også mulighet til      å endre eller slette objektene du plasserer i kartet underveis. Du kan også endre kartlag ut ifra hva innmeldingen gjelder.
* Nederst i kartet har du også en mulighet til å søke etter stedsnavn for å lettere navigere i kartet.
* Til slutt har du en knapp som sender inn innmeldingen og som da sender deg til ViewReport.

## Innmeldingen (ViewReport):
* Her har du som innmelder mulighet til å slette innmeldingen din så lenge den ikke er påbegynt behandling av saksbehandler. 
* Som saksbehandler har du noen flere valg:
1. Du kan starte behandling av innmeldingen.
2. Du kan slette innmeldingen.
3. Du kan åpne koordinatene rett inn i Google Maps satellittvisning.
* Hvis du starter behandling av innmelding, vil du videre få enda et par valg: 
1. Du kan fullføre behandling.
2. Du kan tildele saken videre til andre saksbehandlere.

## Profilside (ProfilePage): 
* Hvis du som innlogget trykker inn på e-mailen til venstre for profilavataren, kommer du rett til profilsiden. Her ser du      informasjonen du la inn når du opprettet brukeren. 


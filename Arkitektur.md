Systemets arkitekturmodell kan beskrives svært enkelt:

![Arkitektur](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2FArkitektur.png?alt=media&token=2c1101bf-3748-4969-9a5c-6d45efd93f8a)

Denne beskriver hvordan data flyter innad i systemet. Legg merke til at det ikke er en tradisjonell Frontend <-> Server <-> Database struktur, men heller kommunikasjon mellom alle parter. Både frontend og server (Functions) har tilgang til database (Firestore) og autentiseringstjenesten (Authentication), men bruker de til forskjellige ting. De fleste tunge søk og beregninger er lagt til backend, men mindre endringer i databasen (som å sende meldinger) kan legges til frontend. Brukerregistrering og innlogging skjer også kun fra frontend. Mange større databasendringer starter også gjerne som en liten endring gjort av brukeren, hvor en funksjon på backend fullfører arbeidet. Et eksempel på dette er når brukeren oppdaterer filteret sitt i databasen, og funksjonen `onFilter` utfører den faktiske filtreringen av kollektiv og gir brukeren en oppdatert liste over de som er relevante. Storage er litt alene på ene siden, og det er fordi i den nåværende løsningen er det kun frontend som bruker skylagringen for å legge profilbilder der.

Vi har også laget en del tegninger for å vise hvordan data flyter på et mer detaljert plan:

![Forklaring av dataflytelementer](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2Fprosesser%2FProsessLegend.png?alt=media&token=6b4bb4ab-5045-4717-8478-085d54cf4a18)

Dette er en forklaring på de forskjellige elementene som brukes i tegningene under. De bruker idéen bak Data Flow Diagram som utgangspunkt [DFD].

# Autentiseringsprosess
![Autentiseringsprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2Fprosesser%2FAutentiseringsprosess.png?alt=media&token=304cd143-e091-49f7-bf7d-9afe00e89411)

# Kartprosess
![Kartprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2Fprosesser%2FKartprosess.png?alt=media&token=615c6764-8388-47c2-8b06-f44ed7cb1558)

# Profilendringsprosess
![Profilprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2Fprosesser%2FProfilendringsprosess.png?alt=media&token=2152d501-5000-4985-82e9-8c5045f91d65)

# Meldingsprosess
![Meldingsprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2Fprosesser%2FMeldingsprosess.png?alt=media&token=28f75e8e-57a8-4055-81c2-e1622643306b)

# Matchingprosess
![Matchingsprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2Fprosesser%2FLikeprosess.png?alt=media&token=4eabb689-8520-485c-b542-379e93245d44)

# Handleprosess
![Handleprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2Fprosesser%2FHandleprosess.png?alt=media&token=2c91fedc-be7e-407b-ae23-ded7e9c0fc1b)

# Forespørselsprosess
![Forespørselsprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2Fprosesser%2FForesp%C3%B8rselsprosess.png?alt=media&token=8882d7a5-6703-48c2-8f46-a58574818fd7)

# Kilder
[DFD](https://www.visual-paradigm.com/guide/data-flow-diagram/what-is-data-flow-diagram/)
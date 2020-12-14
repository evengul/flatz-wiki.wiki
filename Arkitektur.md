Systemets arkitekturmodell kan beskrives svært enkelt:

![Arkitektur](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2FArkitektur.png?alt=media&token=534d6e23-1c3a-4ad9-b69e-ae2e64ee3998)

Denne beskriver hvordan data flyter innad i systemet. Legg merke til at det ikke er en tradisjonell Frontend <-> Server <-> Database struktur, men heller kommunikasjon mellom alle parter. Både frontend og server (Functions) har tilgang til database (Firestore) og autentiseringstjenesten (Athentication), men bruker de til forskjellige ting. De fleste tunge søk og beregninger er lagt til backend, men mindre endringer i databasen (som å sende meldinger) kan legges til frontend. Brukerregistrering og innlogging skjer også kun fra frontend. Storage er litt alene på ene siden, og det er fordi i den nåværende løsningen er det kun frontend som bruker skylagringen for å legge profilbilder der.

Vi har også laget en del tegninger for å vise hvordan data flyter på et mer detaljert plan:

![Forklaring av dataflytelementer](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2FProsessLegend.png?alt=media&token=5066f11a-9761-4e40-b23a-3a77363e8fe2)

Dette er en forklaring på de forskjellige elementene som brukes i tegningene under. De bruker idéen bak Data Flow Diagram som utgangspunkt [DFD].

# Autentiseringsprosess
![Autentiseringsprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2FAutentiseringsprosess.png?alt=media&token=7cef8a14-85b5-47ce-9661-8bb1dde4fa92)

# Kartprosess
![Kartprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2FKartprosess.png?alt=media&token=1e8602e7-84a4-4db6-a99c-8370adea8a21)

# Profilprosess
![Profilprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2FProfilprosess.png?alt=media&token=aca53783-0a7d-45f2-bab8-6657e82421c6)

# Meldingsprosess
![Meldingsprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2FMeldingsprosess.png?alt=media&token=bdec65a4-71e9-4a2d-a5e9-72318492fc1f)

# Matchingprosess
![Matchingsprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2FMatchingprosess.png?alt=media&token=06b13776-f9e4-406e-a123-9de5f29050f4)

# Handleprosess
![Handleprosess](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2FHandleprosess.png?alt=media&token=f0bc85fe-0d08-49b7-8fc0-70f450eb8a06)

# Kilder
[DFD](https://www.visual-paradigm.com/guide/data-flow-diagram/what-is-data-flow-diagram/)
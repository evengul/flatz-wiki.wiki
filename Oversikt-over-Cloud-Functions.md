Systemet bruker Firebase Cloud Functions som backend, et sett uavhengige mikrotjenester som skalerer individuelt. Listen er delt i 2, hvor noen tilhører systemets admin-side, og resten tilhører mobilapplikasjonen. Sammen med funksjonen er tilhørende trigger (hva som får funksjonen til å kjøre) og en kort oversikt over funksjonens ansvar.

De forskjellige mulige triggere er:

* HTTPS: Kjøres ved et kall til det tilhørende endepunktet
* Firestore: Kjøres ved endring/opprettelse/sletting av et tilhørende databasedokument eller kolleksjon
* GCS: Kjøres ved endring/opplasting/sletting av et element i Google Cloud Storage
* Auth: Kjøres ved opprettelse/sletting av en bruker i Firebase autentiseringstjeneste
* PubSub: Kjøres til spesifikke tider
* EXT: Firebase-utvidelser, spesifisert med egen type

**App-funksjoner**

* init (HTTPS): Setter opp emulatorer med ferdige testdata
* createCollective (HTTPS): Oppretter et kollektiv med brukernes data
* joinCollective (HTTPS): Lar en bruker bli med i et kollektiv
* leaveCollective (HTTPS): Lar en bruker forlate et kollektiv
* onUserDelete (Auth): Sletter en brukers tilhørende data i databasen når brukeren slettes i Autentiseringstjenesten.
* resizeImages (EXT:GCS): Nedskalerer bildene etter opplasting fra brukerne for å minimere båndbreddebruk
* onImageUpload (GCS): Oppdaterer lenker til kollektiv og brukere i databasen når bildene er ferdig skalerte fra funksjonen over
* deleteRequests (PubSub): Sletter forespørsler eldre enn 3 timer hver time
* remindWashing (PubSub): Minner brukerne på at de fortsatt har vaskeansvar igjen denne uken
* scheduleWashing (PubSub): Setter opp nytt vaskeansvar for neste uke
* onFilter (Firestore): Henter ut nye kartmarkører for brukeren basert på det nye filteret og lagre det i databasen slik at brukeren kan se de
* onUpdateCollective (Firestore): 
    * Sletter kollektivet om det er tomt for brukere. 
    * Lagrer eventuell navneendring for å holde styr på unike navn. 
    * Sletter fjernede bilder fra GCS. 
    * Setter nytt bilde i chat. 
    * Sletter innkommende forespørsler om status har endret seg. 
    * Endrer kartmarkør om data tilhørende denne har endret seg.
* onDeleteCollective (Firestore): 
    * Sletter alle meldingsrom kollektivet er med i
    * Fjerner alle markører dette kollektivet lytter til
    * Sletter markøren
    * Sletter vaskerutinen
    * Fjerner brukernes tilhørighet til kollektivet
    * Sletter kollektivets bilder i GCS
* onUserUpdate (Firestore):
    * Om bildet er nytt vil det gamle slettes i GCS, og det nye lagres til chatten
    * Oppdaterer brukerobjektet i det tilhørende kollektivet om brukeren er i et kollektiv
* onGroceries (Firestore): Sender notifikasjon til brukerne om å huske å handle inn den nye varen
* onMessageCreate (Firestore):
    * Setter "siste melding" i meldingsrommet så denne er tilgjengelig
    * Sender notifikasjon til alle brukere i meldingsrommet
* onMessageUpdate (Firestore): Om det er den siste meldingen, oppdater denne i meldingsrommet.
* onRequest (Firestore): Send nødvendige notifikasjoner og reager på forespørselen om nødvendig. Reaksjon kommer an på type forespørsel (invitasjon, forespørsel om å bli med på fest osv.)
* onRoutine (Firestore):
    * Stopp vaskerutinen om algoritmetype eller brukerrekkefølge har endret seg.
    * Sett opp ny rutine om den har startet.
    * Fjern alle straffer om den har stoppet.
    * Gi et ansvar om det legges til en ny oppgave
* onLike (Firestore): Om det eksisterer en like fra før, opprett en match og et meldingsrom.
* onDislike (Firestore): Fjern lytterne fra tilhørende kartmarkører.
* onBlock (Firestore): Fjerner eventuelle matches og muligheten for å matche igjen i fremtiden mellom to kollektiv

**Admin-funksjoner**
* addUserToCollective (HTTPS): Legg til en bruker i et kollektiv
* removeUserFromCollective (HTTPS): Fjerner en bruker fra et kollektiv
* createLikes (HTTPS): Lag en eller flere likes mellom kollektiv
* deleteAllUsers (HTTPS): Sletter alle non-admin brukere
* deleteUsers (HTTPS): Sletter utvalgte brukere
* getAllCollectives (HTTPS): Henter alle kollektiv
* getUsers (HTTPS): Henter alle brukere
* requestAccess (HTTPS): Spør om tilgang til adminsiden
* getAdminRequests (HTTPS): Henter alle forespørsler om å bli admins
* answerRequest (HTTPS): Svar på en adminforespørsel
* setCustomClaims (HTTPS): Setter custom claims for en bruker (admin eller kollektiv-id)
* setDisabledUser (HTTPS): Disabler en bruker (forskjellig fra sletting fordi en slettet bruker kan lages på nytt, men en disabled bruker er utestengt)
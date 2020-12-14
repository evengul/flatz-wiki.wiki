Systemets domenemodell:

![Domenemodell](https://firebasestorage.googleapis.com/v0/b/flatz-60aa7.appspot.com/o/documentation%2FDomenemodell.png?alt=media&token=4fa39994-a93a-43b3-9e8b-0ef75805a0ab)

Som du kan se i [Arkitektur](Arkitektur) er ikke brukerne i denne modellen faktisk en del av databasen, men heller en del av autentiseringstjenesten. Alt annet er i databasen, bortsett fra kartmarkører. Disse blir generert fra en liste med kollektiv, siden de kun inneholder informasjon som kan leses fra kollektivet. Det går an å se på typescript-interfacene for å se hvordan disse dokumentene faktisk ser ut: [Interfaces](https://github.com/Hollum/Flatz/tree/master/functions/functions/src/interfaces).
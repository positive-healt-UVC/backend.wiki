# Veranderingen/ toevoegingen per release

## Release 0.0.1:
In deze release is het project geïnitialiseerd.
Toevoegingen zijn:
- De twee microservices events en gateway
- Docker wordt gebruikt voor de ontwikkelingsomgeving: dus het bestand   docker-compose.yml is toegevoegd
- Workflows:het bestand  run-test-suites.yml for het uitvoeren van unit-tests bij het pushen. En het bestand deployment.yml met als doel de release te deployen.
- In de microservice events: een database waar de tabel wordt aangemaakt en een index.js bestand met routes om de functies te behandelen en connectie te maken met de frontend via de gateway.
De tabel is gemaakt om de gegevens van de activiteiten te bewaren, zodat activiteiten worden toegevoegd/ aangepast of verwijdert.
Er wordt gebruik gemaakt van sqlite voor de databases.
- De gateway microservice is toegevoegd om de verbinding te maken tussen de microservices en de frontend. De gateway maakt gebruik van axios.
Daarnaast zijn unit-tests toegevoegd om de routes te testen.  De tests staan in gateway/tests/test.js

Belangrijkste Functies: 
- Activiteiten toevoegen en aanpassen
- De activiteiten latenzien in agenda

Deze release is de eerste en er worden nog meerdere functie toegevoegd in de komende release
Voorbeelden daarvan zijn:
- Groepen toevoegen/ bewerken
- Handicaps en instructie daarover toevoegen
- Groepen koppelen aan activiteiten
- Bepaalde handicaps koppelen aan gebruikers
- Login

## Release 1.0.0
In deze Ralease is de applicatie uitgebreid met meerdere functionaliteiten zoals gepland

- Groepen toevoegen/ bewerken
- Handicaps en instructie daarover toevoegen
- Groepen koppelen aan activiteiten
- Bepaalde handicaps koppelen aan gebruikers
- Login
- Deelnemers koppelen aan groepen
Daarvoor zijn de microservices groups, handicaps en login geïmplementeerd.

Belangrijkste Aanpassingen/ toevoegingen per microservice:
### Login:
- Gebruikers kunnen registeren en inloggen
- Gebruikers worden toegevoegd aan de database (tabel “users”)
### Handicaps:
- database: tabel handicaps is toegevoegd om de data van handicaps weer te geven. De tabel bevat gegevens over handicaps en instructie voor begeleiders over het omgaan met zulke handicaps 

### Groups:
- Functies om groepen, toe te voegen en verwijderen
- Database: een tabel met en begeleider groepsnaam is toegevoegd
- index.js bestand met de (add/ put en delete) routes om de functies van groepen te behandelen
### Events:
- Bug fixes: bijvoorbeeld om de juiste datum weer te geven, de activiteiten van de huidige week weer te geven
- Activiteiten verwijderen
- Activiteiten koppelen aan groepen: daarvoor is de tabel “members”. In deze tabel wordt de activiteit gelinkt aan een groep met bepaalde ID.


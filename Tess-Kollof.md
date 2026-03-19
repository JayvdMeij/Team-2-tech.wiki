# Wiki van Tess

***

## Frontend en ontwerpen
Voor ons project heb ik een deel van de home pagina gemaakt, en het login en registratie formulier. Hiervoor heb ik multer, bcrypt en mongodb gebruikt.

***

## Ontwerpproces
### Figma + designkeuzes
Ik heb in figma samen met Charlotte aan het ontwerp van de gamingmatch site gewerkt. Hiervoor hebben we in Miro een moodboard gemaakt om inspiratie op te doen voor het uiteindelijke ontwerp. Hierna heb ik op basis van het ontwerp in Figma het login/registratie formulier gemaakt met een paar aanpassingen design wise. Zo heb ik bijvoorbeeld een carrousel achtergrond toegevoegd die afbeeldingen van de games van onze RAWG API gebruikt. Zo vond ik het de look en feel van een gaming website echt versterken.<br>
<img width="700" alt="image" src="https://github.com/user-attachments/assets/90960553-b2f6-437f-9a99-6b5e11c035b9" /> <br>
Hier zie je in de achtergrond de carrousel met afbeeldingen van games. Deze beweegt ook. Verder heb ik voor de home screen geen carrousel achtergrond gedaan, maar een controller zoals in Figma. Zodat wanneer bezoekers op de landingpagina meer hun focus houden op onze quote in plaats van de achtergrond. Zo behoud het de rust. Want de home page is er puur om de bezoeker te leiden naar de login/registratie pagina en hen te introduceren aan ons concept. Namelijk het zoeken van een gaming buddy.<br>
<img width="700" alt="image" src="https://github.com/user-attachments/assets/b815f2c9-1ab4-48f2-9613-3f3280bb0d2b" /> <br>

### Bcrypt
Bij het maken van een login/registratie pagina komt natuurlijk veel kijken, denk aan security bijvoorbeeld. Zo ben ik tijdens de lessen over security op Bcryptjs gekomen! Op deze manier kan je de gegevens van de gebruikers beschermen en veilig houden door hun wachtwoorden te hashen. Dit houd het volgende in. Voordat het wachtwoord van een gebruiker wordt gehasht, voegt bcrypt er een "salt" aan toe. Dit is een willekeurige tekenreeks. Dit zorgt ervoor dat als twee gebruikers hetzelfde wachtwoord hebben, hun hashes toch verschillend zijn. Wat het kraken van een wachtwoord moeilijker maakt. Tijdens het "hashing" word het wachtwoord + salt door een complex algoritme gehaald, wat resulteert in een lange, unieke tekenreeks. Super handig dus voor een login en registratie pagina! Zo blijven de wachtwoorden veilig opgeslagen in MongoDB. <br>
<img width="659" height="62" alt="image" src="https://github.com/user-attachments/assets/610e7fad-f2ee-4f2b-8f76-a6a2c3edfe35" /> <br>

### MongoDB
Met MongoDB heb ik veel ruzie gehad maar gelukkig zijn we eruit gekomen. Ik had namelijk eerst alle registraties laten opslaan in een lokale server in MongoDB compass waardoor niemand in mijn groepje erbij kon. Dus toen moest ik uitvogelen hoe ik dit kon oplossen. Want we willen het uiteindelijk in een cluster op kunnen slaan in MongoDB Atlas. Zo heb ik veel lopen knoeien met servers, linkjes, MongoDB for VSCode en na een paar uurtjes kwam ik er eindelijk uit met behulp van Daniël en wat youtube video's. Waardoor mijn hele team nu vanaf hun eigen computer accounts aan kan maken op hun lokale server, die de registraties doorstuurt naar de cluster! Dus dat was erg fijn toen dat eindelijk was opgelost en achteraf ook erg simpel. Ik heb in MongoDB eerst een cluster aangemaakt, deze heb ik GameMatch genoemd, vervolgens heb ik op connect > MongoDB for VS code gedrukt, de connection string gekopiëerd en geplakt in VS Code in het .env bestand achter MONGO_URI, en toen werkte het! Hierna heb ik mijn hele team toegevoegd als Admin van de cluster en hun persoonlijke connection strings gemaakt en opgestuurd. Deze moesten ze alleen nog in hun eigen .env bestand zetten samen met de DB_NAME, zodat de data naar de juiste database word gestuurd. <br>
<img width="625" height="498" alt="image" src="https://github.com/user-attachments/assets/e8eff99c-27ac-443f-8c0f-4b3b7f2e461a" /> <br>

### Multer
Tijdens het login en registratie proces is het natuurlijk wel leuk voor de gebruiker om een profielfoto toe te kunnen voegen. Hiervoor heb ik na advies van Jay Multer voor gebruikt, hier hebben we ook lessen over gehad. Met Multer kunnen gebruikers via het registratie formulier afbeeldingen uplaoden waarna deze lokaal worden opgeslagen.
### Onderzoek + ontwerpkeuzes

***

## Eigen ontwikkeling
**Wat vond je lastig?**<br>
**Wat ging er goed?**<br>
**Wat kon er beter?**<br>
**Waar ben je trots op?**<br>
**Hoe heb je problemen opgelost?**
Voor ons project heb ik het login en registratie formulier gemaakt, hiervoor heb ik multer, bcrypt en mongodb gebruikt.
# Wiki van Tess

***

## Frontend en ontwerpen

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
Met MongoDB heb ik veel ruzie gehad maar gelukkig zijn we eruit gekomen. Ik had namelijk eerst alle registraties laten opslaan in een lokale server in MongoDB compass waardoor niemand in mijn groepje erbij kon. Dus toen moest ik uitvogelen hoe ik dit kon oplossen. Want we willen het uiteindelijk in een cluster op kunnen slaan in MongoDB Atlas
### Pagina + ontwerpen
### Onderzoek + ontwerpkeuzes

***

## Eigen ontwikkeling
**Wat vond je lastig?**<br>
**Wat ging er goed?**<br>
**Wat kon er beter?**<br>
**Waar ben je trots op?**<br>
**Hoe heb je problemen opgelost?**
Voor ons project heb ik het login en registratie formulier gemaakt, hiervoor heb ik multer, bcrypt en mongodb compass gebruikt.
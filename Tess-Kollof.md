# Wiki van Tess

***

## Frontend en ontwerpen
Voor ons project heb ik een deel van de home pagina gemaakt, en het login en registratie formulier. Hiervoor heb ik multer, bcrypt en mongodb gebruikt. Verder heb ik samen met Charlotte het ontwerp bedacht voor de Gaming matching site.

***

## Ontwerpproces
### Ideeën ontwikkeling en API
Iedereen had eerst in miro ideeën bedacht voor een matching website, zo kwam ik op het idee om een matching website te maken voor gamers. Ik ben zelf namelijk ook een gamer dus het was niet moeilijk om hierop te komen. Tijdens de eerste lessen keken we ook naar alle soorten API's die er waren waardoor ik op de RAWG API kwam. Ik heb hier toen meteen een API key voor aangevraagd en gekeken of het een goede documentatie had en dit bleek allemaal top te zijn! Uiteindelijk was de rest van ons team het er ook mee eens om een matching websites voor gamers te maken en om de RAWG API te gebruiken. Dus dit was super fijn. Het is namelijk erg fijn om iets te maken voor iets waar je zelf toevallig ook nog eens een passie voor hebt. Hieronder zie je de ideeën waar ik mee was gekomen voor het project, en uiteindelijk is het dus de "Game buddy" geworden! <br>
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/dab24c03-231a-480e-98c5-97d633699c27" />


### Figma + designkeuzes
Ik heb in figma samen met Charlotte aan het ontwerp van de gamingmatch site gewerkt. Hiervoor hebben we in Miro een moodboard gemaakt om inspiratie op te doen voor het uiteindelijke ontwerp. Hierna heb ik op basis van het ontwerp in Figma het login/registratie formulier gemaakt met een paar aanpassingen design wise. Zo heb ik bijvoorbeeld een carrousel achtergrond toegevoegd die afbeeldingen van de games van onze RAWG API gebruikt. Zo vond ik het de look en feel van een gaming website echt versterken.<br>
<img width="700" alt="image" src="https://github.com/user-attachments/assets/90960553-b2f6-437f-9a99-6b5e11c035b9" /> <br>
Hier zie je in de achtergrond de carrousel met afbeeldingen van games. Deze beweegt ook. Verder heb ik voor de home screen geen carrousel achtergrond gedaan, maar een controller zoals in Figma. Zodat wanneer bezoekers op de landingpagina meer hun focus houden op onze quote in plaats van de achtergrond. Zo behoud het de rust. Want de home page is er puur om de bezoeker te leiden naar de login/registratie pagina en hen te introduceren aan ons concept. Namelijk het zoeken van een gaming buddy.<br>
<img width="700" alt="image" src="https://github.com/user-attachments/assets/b815f2c9-1ab4-48f2-9613-3f3280bb0d2b" /> <br>
Verder had ik ook veel inspiratie gehaald van het Discord dashboard voor ons eigen dashboard. Discord is ook een goede bron om inspiratie vandaan te halen omdat discord ook specifiek is gemaakt voor gamers net als onze site!

### Bcrypt
Bij het maken van een login/registratie pagina komt natuurlijk veel kijken, denk aan security bijvoorbeeld. Zo ben ik tijdens de lessen over security op Bcryptjs gekomen! Op deze manier kan je de gegevens van de gebruikers beschermen en veilig houden door hun wachtwoorden te hashen. Dit houd het volgende in. Voordat het wachtwoord van een gebruiker wordt gehasht, voegt bcrypt er een "salt" aan toe. Dit is een willekeurige tekenreeks. Dit zorgt ervoor dat als twee gebruikers hetzelfde wachtwoord hebben, hun hashes toch verschillend zijn. Wat het kraken van een wachtwoord moeilijker maakt. Tijdens het "hashing" word het wachtwoord + salt door een complex algoritme gehaald, wat resulteert in een lange, unieke tekenreeks. Super handig dus voor een login en registratie pagina! Zo blijven de wachtwoorden veilig opgeslagen in MongoDB. <br>
<img width="659" height="62" alt="image" src="https://github.com/user-attachments/assets/610e7fad-f2ee-4f2b-8f76-a6a2c3edfe35" /> <br>

### MongoDB
Met MongoDB heb ik veel ruzie gehad maar gelukkig zijn we eruit gekomen. Ik had namelijk eerst alle registraties laten opslaan in een lokale server in MongoDB compass waardoor niemand in mijn groepje erbij kon. Dus toen moest ik uitvogelen hoe ik dit kon oplossen. Want we willen het uiteindelijk in een cluster op kunnen slaan in MongoDB Atlas. Zo heb ik veel lopen knoeien met servers, linkjes, MongoDB for VSCode en na een paar uurtjes kwam ik er eindelijk uit met behulp van Daniël en wat youtube video's. Waardoor mijn hele team nu vanaf hun eigen computer accounts aan kan maken op hun lokale server, die de registraties doorstuurt naar de cluster! Dus dat was erg fijn toen dat eindelijk was opgelost en achteraf ook erg simpel. Ik heb in MongoDB eerst een cluster aangemaakt, deze heb ik GameMatch genoemd, vervolgens heb ik op connect > MongoDB for VS code gedrukt, de connection string gekopiëerd en geplakt in VS Code in het .env bestand achter MONGO_URI, en toen werkte het! Hierna heb ik mijn hele team toegevoegd als Admin van de cluster en hun persoonlijke connection strings gemaakt en opgestuurd. Deze moesten ze alleen nog in hun eigen .env bestand zetten samen met de DB_NAME, zodat de data naar de juiste database word gestuurd. <br>
<img width="625" height="498" alt="image" src="https://github.com/user-attachments/assets/e8eff99c-27ac-443f-8c0f-4b3b7f2e461a" /> <br>

Verder heb ik in mongoDB nu meerdere fields toegevoegd, zoals gaming platform, language en playstyle. Dit heb ik gedaan op advies van Charlotte. Zo kan zei met matching een nog betere gaming buddy vinden. Ook word de avatar van de gebruiker nu geüpload naar mongoDB, inplaats van lokaal in mercel. Dit heeft Daniël gedaan. Wanneer een gebruiker iets niet invult komt er "null" te staan.<br>
<img width="625" alt="image" src="https://github.com/user-attachments/assets/0e8be914-2a1f-4c0a-98b9-4fa29265a659" />


### Multer
Tijdens het login en registratie proces is het natuurlijk wel leuk voor de gebruiker om een profielfoto toe te kunnen voegen. Hiervoor heb ik na advies van Jay Multer voor gebruikt, hier hebben we ook lessen over gehad. Met Multer kunnen gebruikers via het registratie formulier afbeeldingen uplaoden waarna deze lokaal worden opgeslagen.
### Onderzoek + ontwerpkeuzes

***

## Eigen ontwikkeling
**Wat vond je lastig?**<br>
Ik vond het coderen lastig, ik ben ook tijdens dit project erachter gekomen hoe moeilijk ik het blijf vinden en dat je eigenlijk bijna elke dag moet coderen om het echt onder de knie te kunnen krijgen. Gelukkig helpen mijn projectpartners, youtube en chatGPT me wel goed opweg en als ik eenmaal bezig ben begrijp ik het ook wel en snap ik hoe het in elkaar zit. Maar het blijft ingewikkeld! Maar ik blijf desondanks volhouden omdat ik in de toekomst wel graag iets wil gaan doen met code. Verder vond ik het lastig om met mongoDB te werken omdat dit aan het begin niet zo soepeltjes verliep. En om met een team in GitHub te werken vond ik wel een uitdaging! Gelukkig heeft Jay hier veel verstand van dus heb ik hem ook om hulp kunnen vragen en heeft hij ons ook goed geholpen om onze code uiteindelijk te kunnen pushen en mergen met elkaar. Hij nam hier wel echt leiderschap in dus dat was erg fijn en voorkwam ook verwarring binnen ons team.
<br>
**Wat ging er goed?**<br>
Het samenwerken binnen ons team. Iedereen is erg relaxed wat veel rust geeft. Verder ging het toepassen van bcrypt.js erg goed en het gebruiken van multer. Ik had aan het begin natuurlijk wel wat problemen met mongoDB maar toen dit eenmaal was opgelost verliep alles eigenlijk enorm soepel. Ik vond het ook erg leuk om het login/registratie formulier te ontwerpen en vervolgens te coderen. En dat het ook echt werkt is super cool en iets om trots op te zijn. Ik heb ook nog nooit zo vaak de terminal gebruikt voor een project maar dat er dus zoveel node modules zijn is ook cool om te leren. Hier zal ik in de toekomst ook zeker gebruik van maken. Ik heb verder ook nooit echt nagedacht over de veiligheid/security van een website dus het idee dat je wachtwoorden kan hashen met in dit geval bcryptjs is enorm mooi meegenomen voor een volgend project! En zal dan ook zeker een prioriteit zijn want security is enorm belangrijk. Vooral na die datalek van Odido word dit idee ook alleen maar versterkt. Verder ging het gebruiken van de API ook erg goed, en ben ik enorm tevreden met hoe goed deze API in elkaar zit.
<br>
**Wat kon er beter?**<br>
Text
<br>
**Waar ben je trots op?**<br>
Ik ben trots op het eindresultaat van mijn login/registratie formulier. Omdat ik hem er enorm goed uit vind zien, maar ook omdat hij echt werkt! Maar waar ik het aller trotst op ben is dat wanneer je registreert je games kan toevoegen die je speelt en wanneer je deze zoekt de API ook de afbeeldingen van de games laat zien. zoals je in de afbeelding kunt zien. Dit vind ik een super goeie toevoeging aan het ontwerp maar ook voor de gebruiker zodat deze niet alleen tekstuele maar ook visuele feedback krijgt van het spel.
<img width="719" height="351" alt="image" src="https://github.com/user-attachments/assets/601b39b4-a47e-4e39-aeb0-a97abe1992d0" />

<br>
**Hoe heb je problemen opgelost?**<br>
Text bla bla

***

[Persoonlijk verslag](https://docs.google.com/document/d/14bPZijDBBfMfD44E8PK9LUYeeXteAb9UhSOs6sN0lUA/edit?usp=sharing)
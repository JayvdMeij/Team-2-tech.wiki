# Persoonlijke Wiki Reflectie – Charlotte

**Project:** Matching website  
**Focus:** Matchmaking / ListJS  

## Inleiding

Binnen dit project heb ik samen met anderen (Tess, Jay en Daniel) gewerkt aan een matching website voor gamers. Het doel van de applicatie is om gebruikers te koppelen aan andere spelers op basis van gedeelde interesses en voorkeuren, zoals games, talen en speelstijl.

In deze persoonlijke wiki reflecteer ik op mijn rol binnen het team, mijn technische en persoonlijke bijdrage en mijn ontwikkeling gedurende het project. Daarbij laat ik zien hoe ik feedback heb opgehaald en toegepast, hoe ik hulpvragen heb ingezet en hoe mijn keuzes tot stand zijn gekomen.

## Mijn rol binnen het team

Binnen het team had ik vooral de rol van organisator en developer (frontend en backend).

### Aan de organisatiekant hield ik mij bezig met:
- het opzetten en bijhouden van de planning in Trello en GitHub
- het structureren en bijwerken van de teamwiki
- het beheren van overzicht en voortgang tijdens meet-ups
- het meedenken over teamafspraken zoals PR-structuur en werkwijze

<img width="1080" alt="trello board team" src="https://github.com/user-attachments/assets/2cfd9fdd-63a5-4dc1-a78c-7eaa9a4d62ff" />

<img width="1080" alt="github board" src="https://github.com/user-attachments/assets/db666003-ca1c-4335-a740-e09635aa4e3f" />

<img width="1080" alt="team-wiki github" src="https://github.com/user-attachments/assets/47776724-0ef5-4092-91cf-14ad7b46db1e" />


### Aan de technische kant werkte ik aan:
- de matchmaking-functionaliteit
- het opzetten en verbeteren van filtering met ListJS
- het vergelijken en verwerken van gebruikersdata
- het beheren van consistentie in styling samen met Tess

Gedurende het project ben ik steeds meer gaan combineren tussen deze rollen. Ik merkte dat goed technisch werk pas echt waarde heeft wanneer het zichtbaar, gestructureerd en afgestemd is binnen het team, bijvoorbeeld door duidelijke PR's.

## Oriëntatie en uitgangspunten

Bij de start van het project heb ik gekeken naar wat belangrijk is voor de gebruiker van de matching website. Hierbij heb ik samen met Tess gekeken naar het concept, doelgroep en belangen.

De doelgroep bestaat uit gamers die op zoek zijn naar andere spelers met vergelijkbare interesses. Daaruit kwamen voor mij de volgende uitgangspunten:

- matches moeten relevant zijn en gebaseerd op echte voorkeuren
- gebruikers willen snel overzicht van mogelijke matches
- filtering moet logisch en niet overweldigend zijn
- de interface moet duidelijk en consistent zijn met de hele applicatie
- gebruikersdata moet betrouwbaar worden verwerkt

Deze uitgangspunten hebben richting gegeven aan mijn keuzes tijdens het ontwerpen en maken van de matchmaking en filtering.

<img width="1080" alt="gebruikersbelangen team-wiki" src="https://github.com/user-attachments/assets/3d3e4deb-d55f-458c-8e5e-506339470123" />

## Technische aanpak en inzichten

Tijdens het project heb ik gewerkt met verschillende manieren van data verwerken. In eerste instantie heb ik geprobeerd om data op te halen via JSON. Dit was de eerste stap, zodat ik wist welke data ik nodig had, hoe het vergelijken ervan werkte en hoe het eruit kwam te zien. Later ben ik overgestapt naar MongoDB om echte gebruikersgegevens te laten matchen.

Ik heb onderzocht:

- hoe data vanuit registratie wordt opgeslagen
- hoe sessiedata en database-data samenhangen
- hoe data via templating op de pagina wordt weergegeven
- hoe gebruikers met elkaar vergeleken kunnen worden voor matchmaking
- hoe ListJS gebruikt kan worden voor filtering (zoeken / sorteren / filteren)

Een belangrijk inzicht was dat de matchmaking alleen goed werkt wanneer alle gebruikersdata volledig en correct in de database staat. Dit werd duidelijk toen bleek dat bepaalde gegevens alleen in de sessie stonden en daardoor niet beschikbaar waren voor matching.

<img width="1080" alt="matching page json gebruikersdata" src="https://github.com/user-attachments/assets/fc085515-a095-48eb-a1da-29413eab12b9" />

<img width="1080" alt="matching pagina styling verbeterd" src="https://github.com/user-attachments/assets/87ef58bc-c393-4f06-b16f-3e32ab7a6a4c" />


## Ontwerpkeuzes en uitwerking

Tijdens het ontwerpen van de matchmaking en filtering heb ik verschillende opties overwogen. Vooral bij filtering liep ik tegen een belangrijk probleem aan: gebruikers werden al vooraf gematcht, waardoor een standaardfiltersysteem niet logisch werkte.

Ik heb verschillende richtingen bekeken:

- alle mogelijke filteropties tonen (te breed)
- alleen filteren op basis van de huidige gebruiker (te klein)
- filteren op basis van de gematchte gebruikers

De eerste optie zorgde voor te veel irrelevante keuzes. De tweede optie sloot niet altijd aan op de resultaten. Op basis hiervan en de brainstormsessie die ik samen met het team had, heb ik gekozen voor filtering op basis van de tags van de gematchte gebruikers. Hierdoor blijven de filteropties relevant en overzichtelijk.

Deze keuze heb ik technisch uitgewerkt met ListJS, waarbij de filtering wordt gemaakt op de zichtbare matches.

<img width="1080" alt="matching-pagina filtering" src="https://github.com/user-attachments/assets/2790caf2-7910-4141-a3e8-48bf7c1419cb" />

## Testen en verbeteren

Tijdens het project heb ik een gebruikerstest uitgevoerd om te evalueren of de matchmaking en filtering logisch en begrijpelijk zijn voor gebruikers. Het doel van deze test was om te controleren of de gemaakte ontwerpkeuzes aansluiten op de verwachtingen en behoeften van de doelgroep.

### 1. Methode

Voor deze evaluatie heb ik gebruikgemaakt van een eenvoudige testmethode gebaseerd op CMD Methods, waarbij observatie en een kort interview centraal stonden.

De test bestond uit:

- het laten uitvoeren van een aantal taken door een gebruiker
- het observeren van het gedrag tijdens deze taken
- het stellen van gerichte vragen achteraf

### 2. Testopzet

De gebruiker kreeg de volgende taken:

- een match zoeken op basis van voorkeuren
- filters gebruiken om resultaten te verfijnen
- beoordelen of de getoonde matches relevant zijn

Tijdens de test heb ik gelet op:

- hoe snel de gebruiker de juiste functies vindt
- of de filtering logisch wordt begrepen
- of de gebruiker begrijpt waarom bepaalde resultaten zichtbaar zijn

### 3. Resultaten

Uit de test kwamen de volgende inzichten naar voren:

- gebruiker raakte in de war bij de filteropties
- gebruikers verwachten dat filters aansluiten op de zichtbare matches
- duidelijke en beperkte filteropties werken beter dan een uitgebreide lijst

### 4. Verwerking van feedback

Op basis van deze inzichten en de validatie vanuit het team heb ik de filtering aangepast. In plaats van alle mogelijke filteropties te tonen, worden nu alleen filters weergegeven die gebaseerd zijn op de gematchte gebruikers.

Hierdoor:

- blijven filteropties relevant
- wordt de interface overzichtelijker
- sluit de filtering beter aan op de verwachtingen van de gebruiker

### 5. Conclusie

Deze evaluatie bevestigde dat mijn ontwerpkeuze voor filtering binnen gematchte gebruikers beter aansluit bij de gebruikersbehoefte. In de toekomst zou ik:

- meerdere gebruikers testen voor betere en betrouwbaardere resultaten
- een meer gestructureerde evaluatie toepassen
- gedetailleerde data (bijvoorbeeld tijd tot taakafronding) meenemen

## Kwaliteit: toegankelijkheid en performance

Tijdens het ontwikkelen van de functionaliteit heb ik ook gekeken naar de kwaliteit van de website op het gebied van performance en toegankelijkheid.

### Toegankelijkheid

Bij het bouwen van de interface heb ik rekening gehouden met basisprincipes van toegankelijkheid en WCAG-richtlijnen. Dit heb ik samen met mijn team besproken, waarbij ik uiteindelijk ook standaarden had gemaakt die iedereen kon volgen.

Ik heb hierbij gelet op:

- een duidelijke en semantische HTML-structuur
- het gebruik van juiste headings en elementen
- voldoende kleurcontrast tussen tekst en achtergrond
- een overzichtelijke en consistente layout (vanuit het Figma-ontwerp)

Dit zorgt ervoor dat de website beter leesbaar en bruikbaar is voor verschillende soorten gebruikers.

<img width="1080" alt="code HTML/CSS structuur" src="https://github.com/user-attachments/assets/6799c147-a4d9-4838-81ec-a4ffa9d23b41" />

<img width="1080" alt="kleur contrast test" src="https://github.com/user-attachments/assets/8bc748d5-1576-400f-af21-2a9dc3613097" />

### Performance

Tijdens het project heb ik nagedacht over performance, met name in relatie tot schaalbaarheid. Naarmate er meer gebruikers en data in de applicatie komen, kan het laden van matches en filtering langer duren.

Daarom heb ik gebrainstormd over mogelijke verbeteringen, zoals:

- het optimaliseren van data-ophaalmomenten
- het beperken van onnodige rendering
- het toevoegen van een laadscherm of loading state

Een laadscherm kan bijvoorbeeld duidelijk maken dat data nog wordt geladen, waardoor de gebruikerservaring beter blijft, zelfs als de laadtijd toeneemt.

Dit is een mogelijke vervolgstap voor verdere optimalisatie van de website.

<img width="1080" alt="laadscherm schets flow" src="https://github.com/user-attachments/assets/d960a270-2430-48cb-937f-6c2cadca2976" />

## Feedback en ontwikkeling

Tijdens het project heb ik verschillende feedbackgesprekken gehad waarin ik actief vragen stelde en feedback teruggaf. Door deze feedbackmomenten ben ik mij bewuster geworden van het belang van communicatie binnen een team en hoe dit een directe invloed heeft op het eindresultaat.

### Feedbacksessies GitHub (Ivo Nijhuis en team)

#### Voorbereiding (vragen):
- Is onze huidige communicatie via Trello voldoende?
- Hoe kan ik mijn werk en voortgang beter zichtbaar maken binnen het team?
- Is de structuur van onze GitHub (wiki, README, projecten) duidelijk genoeg?
- Hoe kunnen we onze samenwerking beter organiseren?

Tijdens deze feedbacksessie kregen we te horen dat onze communicatie via Trello goed was opgezet, maar dat de zichtbaarheid binnen het project vanuit de docent beter via GitHub kon verlopen. Op basis hiervan heb ik een GitHub Project board ingericht, zodat de voortgang centraler en transparanter werd. Ook heb ik met het team besproken hoe we dit het beste en duidelijkst konden neerzetten, zoals met labels, titels en beschrijvingen.

<img width="1080" alt="github board" src="https://github.com/user-attachments/assets/2e195fa5-8a81-40f8-b5b2-b9159bc4b326" />

Daarnaast werd aangegeven dat de teamwiki uitgebreider en consistenter moest worden bijgehouden, inclusief de koppeling met de persoonlijke wiki. Ik heb dit direct opgepakt door de structuur van de wiki te verbeteren en deze overzichtelijker en actueler te maken.

<img width="1080" alt="team-wiki structuur" src="https://github.com/user-attachments/assets/e407a431-517d-4734-bb49-b6b958bb7fe5" />

Ook de README en de algemene GitHub-structuur konden duidelijker. Samen met Jay en Tess heb ik daarom standaarden opgesteld, zoals richtlijnen voor ESLint en pull requests, zodat iedereen binnen het team volgens dezelfde werkwijze werkte.

<img width="1080" alt="github team-wiki standaarden" src="https://github.com/user-attachments/assets/4f8baa8a-c2c3-463a-8ceb-f2b16d6030a5" />

### Feedbacksessies codekwaliteit en werkwijze

#### Voorbereiding (vragen):
- Waar moeten we nog op letten?
- Zijn mijn pull requests duidelijk en overzichtelijk genoeg voor het team?
- Hoe kunnen we als team consistent werken in GitHub?

Tijdens deze sessie kregen we de feedback dat we niet alleen moeten focussen op het schrijven van code, maar ook aandacht moeten besteden aan performance en security bij onze functionaliteiten. Dit heeft mij bewuster gemaakt van het belang van de kwaliteit van mijn code en dat het niet alleen om code schrijven gaat, maar ook om het gebruik ervan door de eindgebruiker.

Ik heb dit toegepast door mijn code kritischer te bekijken en te controleren op mogelijke kwetsbaarheden, zoals het valideren van zoekopdrachten. Daarnaast heb ik mijn pull requests verbeterd door gebruik te maken van labels, duidelijke beschrijvingen en een gestructureerde opzet. Deze werkwijze heb ik ook gedeeld met het team om meer consistentie aan te brengen binnen het project.

<img width="1080" alt="Github PR door Charlotte voorbeeld" src="https://github.com/user-attachments/assets/6dd89dfd-d3d8-4180-bc7e-e33f3ce19a7b" />

### Feedbacksessie persoonlijke wiki (Sonja Rouwhorst)

#### Voorbereiding (vragen):
- Is de opbouw van mijn persoonlijke wiki logisch en duidelijk?
- Kan ik mijn wiki goed gebruiken voor mijn design rationale?
- Wat mis ik nog om mijn persoonlijke ontwikkeling goed te laten zien?

Tijdens een feedbacksessie met Sonja kreeg ik terug dat mijn persoonlijke wiki, opgebouwd per taak, een goede basis was en goed gebruikt kan worden voor mijn design rationale.

<img width="1080" alt="Versie 1 persoonlijke wiki Charlotte" src="https://github.com/user-attachments/assets/e4586196-8cce-4465-8a51-ab1cadaaae3f" />

Wel werd benadrukt dat ik mijn reflectie verder moest uitwerken en de wiki vollediger moest invullen. De persoonlijke wiki is namelijk het centrale document waarin mijn ontwikkeling en onderbouwing samenkomen.

Op basis van deze feedback ben ik mijn reflectie verder gaan uitwerken en heb ik mijn wiki aangevuld met inhoud, zodat deze beter aansluit op de beoordelingscriteria.

## Hulpvragen en samenwerking

Tijdens het project heb ik actief hulp gevraagd bij technische vraagstukken en deze ook concreet toegepast in mijn werk.

Bij het maken van de matchmaking liep ik tegen het probleem aan dat bepaalde data, zoals talen, niet werden opgehaald. Mijn vraag hierbij was hoe ik ervoor kon zorgen dat alle benodigde gebruikersdata volledig en correct beschikbaar was voor de matchmaking. Ik heb dit besproken met Jay, die aangaf dat het mogelijk lag aan de manier waarop de data werd opgehaald of opgeslagen. Naar aanleiding hiervan ben ik zelf verder gaan onderzoeken en ontdekte ik dat het probleem lag bij het registratieproces: de data werd alleen in de sessie opgeslagen en niet in de MongoDB-database. Ik heb dit opgelost door de voorkeuren correct op te slaan in de backend en heb vervolgens een pull request aangemaakt om het te laten controleren.

<img width="1080" alt="code voorbeeld probleem data gebruikers" src="https://github.com/user-attachments/assets/f0443295-9884-44bc-a0a6-f7b519f9acf0" />

Daarnaast liep ik bij het filteren met ListJS vast. Omdat gebruikers direct gematcht werden, was het onduidelijk hoe filtering logisch toegepast moest worden, aangezien elke gebruiker andere preferenties heeft. Mijn vraag was hoe ik een filtersysteem kon opzetten dat zowel logisch als gebruiksvriendelijk is. Ik heb dit besproken met mijn team en verschillende opties overwogen, zoals het tonen van alle gebruikers of alleen werken met de voorkeuren van de huidige gebruiker. Beide opties bleken nadelen te hebben. Uiteindelijk heb ik ervoor gekozen om de filters te baseren op de voorkeuren van de gematchte gebruikers. Hierdoor blijven de filteropties relevant en overzichtelijk en sluit het beter aan op de matchmaking.

<img width="1080" alt="Matching-pagina" src="https://github.com/user-attachments/assets/bb300286-9812-4aab-9628-5d975d869122" />

Naast het vragen om hulp heb ik ook actief bijgedragen aan het team door anderen te ondersteunen. Ik hielp teamleden bij HTML en CSS en bij het structureren van code. Daarnaast heb ik regelmatig code reviews gevraagd en gegeven om de kwaliteit van het werk te waarborgen. Deze rolwisseling tussen hulp vragen en hulp bieden heeft voor mij de samenwerking versterkt en gezorgd voor een efficiënter werkproces en een mooi eindresultaat.

## Mijn bijdrage aan het teamproces

Ik heb een actieve rol gespeeld bij het organiseren en structureren van het project. Aan het begin van het project heb ik de planning in Trello en GitHub opgezet, waarbij ik een duidelijk overzicht van taken en fasen heb gemaakt. Dit gaf het team een duidelijk overzicht en zorgde ervoor dat iedereen wist waar hij of zij mee bezig was.

Daarnaast hebben we regelmatig meet-ups gepland om de voortgang te bespreken. Tijdens deze meet-ups hield ik de taken bij en zorgde ik ervoor dat de volgende stappen duidelijk waren in Trello en Teams.

Ik heb ook bijgedragen aan de structuur binnen GitHub. Ik gebruikte labels en duidelijke beschrijvingen voor pull requests (PR's) en bracht waar nodig aanpassingen aan om ze zo duidelijk mogelijk te maken voor het team.

<img width="1080" alt="Pull requests Charlotte" src="https://github.com/user-attachments/assets/15e0ac64-3053-4a8b-83ab-f1ec551ffdd9" />

Door deze aanpak heb ik bijgedragen aan een georganiseerde workflow en een betere samenwerking binnen het team.

## Persoonlijke reflectie op samenwerking

Tijdens dit project heb ik een duidelijke ontwikkeling doorgemaakt in mijn manier van samenwerken binnen een team.

In de beginfase werkte ik voornamelijk zelfstandig en probeerde ik problemen eerst zelf op te lossen. Dit was effectief voor technische stukken, maar had als nadeel dat mijn voortgang minder zichtbaar was voor het team. Hierdoor kwam feedback vaak pas laat en werden keuzes minder gezamenlijk gemaakt, wat het proces minder duidelijk maakte.

Op basis van feedback van mijn team heb ik mijn werkwijze aangepast. Ik ben actiever gaan communiceren over mijn voortgang, zowel tijdens meet-ups als via GitHub. Daarnaast ben ik eerder hulp gaan vragen wanneer ik vastliep, in plaats van te lang zelfstandig door te werken.

Deze verandering zag ik duidelijk binnen de samenwerking van het team:

- mijn werk werd beter afgestemd op dat van anderen
- feedback kwam eerder en duidelijker, waardoor ik sneller kon bijsturen
- beslissingen werden meer gezamenlijk genomen

Een voorbeeld hiervan is het probleem met de matchmakingdata. In plaats van dit volledig zelfstandig te blijven oplossen, heb ik het besproken met een teamgenoot, Jay. Hierdoor kwam ik sneller tot het probleem en kon ik een betere oplossing doorzetten in de backend.

Wat ik uit deze ervaring meeneem, is dat samenwerking draait om zichtbaarheid, communicatie en het betrekken van anderen. In toekomstige projecten zal ik vanaf het begin mijn voortgang actief delen in meet-ups en eerder hulp inschakelen om efficiënter te werken.

## Persoonlijke reflectie op samenwerking

### Wat was mijn rol?

Binnen het team had ik de rol van organisator en developer. Ik was verantwoordelijk voor het aanbrengen van structuur binnen het project, zoals de planning in Trello en GitHub en het onderhouden van de teamwiki. Daarnaast droeg ik bij aan de technische kant van de website, met name op het gebied van matchmaking en filtering.

Ik zorgde ervoor dat het team niet alleen aan functionaliteiten werkte, maar dit ook deed volgens een duidelijke en consistente werkwijze. Op die manier droeg ik bij aan een efficiënte samenwerking en een goed eindresultaat.

### Hoe vroeg ik om hulp?

In het begin probeerde ik problemen vooral zelf op te lossen. Hierdoor duurde het soms langer voordat ik tot een oplossing kwam en was mijn werk minder zichtbaar voor het team. Later in het project ben ik sneller hulp gaan vragen. Vooral bij problemen waarbij meerdere oplossingen mogelijk waren, heb ik dit besproken met mijn team.

### Voorbeelden

- Bij het matchmakingprobleem heb ik hulp gevraagd, waardoor ik erachter kwam dat het probleem in de backend zat
- Bij het filteren met ListJS heb ik samen met het team en buitenaf gekeken naar de beste oplossing

### Wat heb ik geleerd?

- samen ontwerpen betekent dat je niet alles alleen doet, maar samen keuzes maakt
- hulp vragen zorgt ervoor dat je sneller en beter tot een oplossing komt
- het is belangrijk om je werk zichtbaar te maken voor je team en docent

### Wat neem ik mee?

- mijn werk eerder delen met het team
- sneller hulp vragen als ik vastloop
- blijven overleggen om samen tot betere oplossingen te komen

## Eigen ontwikkeling

Tijdens dit project heb ik me op verschillende vlakken verder ontwikkeld.

Op technisch vlak (backend) heb ik een beter inzicht gekregen in hoe gegevens binnen een applicatie werken en hoe belangrijk het is dat deze correct worden opgeslagen en verwerkt.

Wat samenwerking betreft, heb ik geleerd hoe belangrijk communicatie, feedback en openheid binnen een team zijn.

Ik heb ook mijn vaardigheden op het gebied van projectmanagement ontwikkeld door structuur aan te brengen in planning, documentatie en samenwerking. Niet alleen in Trello, maar ook in GitHub.

Ik zal deze combinatie van technische en georganiseerde ontwikkeling zeker toepassen in toekomstige projecten.
# Matching Website Documentatie Ontwerpproces

**Deze wiki documenteert:**

* Wat we hebben onderzocht (product)
* Hoe we dit hebben gemaakt (proces)
* Waarom keuzes zijn gemaakt (onderbouwing)

## Concept
De Matching Website is er om gamers met gelijke interesses eenvoudig met elkaar in contact te brengen. Het platform biedt gebruikers de mogelijkheid om profielen aan te maken en via gedetailleerde filters medespelers te vinden die hetzelfde spelen, dezelfde apparaten gebruiken, en op vergelijkbare tijden beschikbaar zijn. Het doel is om gamers te helpen nieuwe connecties te maken, zodat ze niet langer alleen hoeven te gamen.

## Probleemdefinitie

Uit analyse van de doelgroep blijkt:
* Gamers hebben moeite om geschikte medespelers te vinden
* Huidige platformen (Discord, forums) zijn ongestructureerd
* Matchen gebeurt vaak handmatig en inefficiënt

**Kernprobleem:** _"Gebruikers missen een centrale en duidelijke manier om snel gaming partners te vinden."_

## Gebruikersonderzoek
**1. Methode**
* Desk research (bestaande platforms zoals Discord en Steam)
* Analyse van gebruikersgedrag binnen gaming communities
* Aannames gevalideerd via teamdiscussie en testscenario’s

**2. Belangrijkste inzichten**
* Gebruikers willen snel matches, niet eindeloos zoeken
* Beschikbaarheid is net zo belangrijk als gamekeuze
* Platform (pc/console) is een harde filter
* Direct contact (bijv. Discord) verlaagt frictie

**3. Vertaling naar ontwerp**
* Focus op filtering i.p.v. algoritmische matching
* Realtime beschikbaarheid zichtbaar maken
* Integratie met bestaande communicatieplatformen

## Werking van de Website
Na registratie en inloggen kunnen gebruikers hun profiel opstellen, inclusief voorkeuren zoals leeftijd, geslacht, favoriete games, gebruikte apparaten (bijv. Nintendo Switch, pc, mobiel, Steamdeck) en ervaring per game. Via de zoekpagina kunnen ze andere gamers vinden door voorkeuren in te stellen, zoals gametype, platform, en online beschikbaarheid.

## Filters en Zoekopties (ListJS)
De website heeft de volgende filtermogelijkheden om relevante matches te vinden:
- Leeftijd en geslacht
- Beschikbaarheid (dagen/tijden)
- Online/offline status
- Game genre (actie, avontuur, RPG, etc.)
- Gebruikte apparaten (Nintendo Switch, pc, mobiel, Steamdeck)
- Ervaring per game
- Discord of Steam profiel

## Profielpagina en Functionaliteiten
Op hun profiel kunnen gebruikers hun games, vrienden en meest gespeelde games zien. Ook wordt de game die op dat moment gespeeld wordt weergegeven, evenals de beschikbaarheid van de gebruiker. Dit maakt het mogelijk snel een actieve gamer te vinden die direct beschikbaar is voor een game.

1. Matching en filteren: Deze zijn direct afgeleid van gebruikersbehoeften en verhogen de kans op relevante matches.
2. Inloggen/Registreren: Gebruikers opslaan en veilighouden.
3. Profielpagina: Transparantie versnelt beslissingen en verlaagt contactdrempel.
4. Vriendensysteem: Bestaande connecties zichtbaar maken.

## Tech en Back-End
- **Frontend**: HTML, CSS, JavaScript
- **Backend**: Node.js, MongoDB voor gebruikersdata
- **API's**:
  - **Rawg API**: Levert game-informatie, zoals genres en platformen, voor een dynamische gebruikerservaring.
  - **Discord API**: Integreert Discord voor eenvoudig contact en gebruikersinteractie met profielfoto's en namen. (We zitten deze API nog te onderzoeken)

## Gebruikersflow
1. **Startpagina**: Introductie van de website en uitleg over het gebruik.
2. **Inloggen / Registreren**: Gebruikers kunnen voorkeuren invullen die de gebruikerservaring personaliseren. Optioneel kan dit proces worden overgeslagen voor een snellere registratie.
3. **Laadscherm**: Na inloggen wordt automatisch een match gevonden op basis van voorkeuren, zodat de gebruiker snel kan beginnen.
4. **Matching**: Gebruikers kunnen matches zoeken door filters en voorkeuren toe te passen. Bij een match kunnen gebruikers verzoeken sturen.
5. **Profiel**: Gebruikers kunnen hun profiel bewerken, voorkeuren aanpassen en hun gegevens bijwerken na een match.
6. **Vriendenlijst**: Gebruikers hebben toegang tot een overzicht van hun vrienden, dat eenvoudig kan worden uitgeklapt voor efficiënte connectiebeheer.

<img width="400" alt="flow-paginas" src="https://github.com/user-attachments/assets/b1650354-8ff3-490d-8994-3a2efc7692b5" />

## Functionaliteiten en Toewijzing
- **Login / Registreren / Voorkeuren**: Tess
- **Verzoeken naar andere gebruikers + meldingen**: Jay
- **Gebruikersdashboard / Profiel**: Daniel
- **Matchmaking / ListJS**: Charlotte

## Organisatie en Beheer
- **Backend Database**: Jay en Daniel
- **Stylesheet**: Charlotte en Tess

<img width="720" alt="image" src="https://github.com/user-attachments/assets/e87e2fb9-ed79-4890-9967-94ce32424a11" />
<br>Trello Board: https://trello.com/invite/b/69a6c2e4801bbab646fc731a/ATTIa6e038c3463435151995a53035dec335C72432E8/groep-2-project-tech

## Job Stories
1. Wanneer ik op zoek ben naar nieuwe mensen om te gamen, wil ik kunnen filteren op genre, apparaat, ervaring en beschikbaarheid, zodat ik de juiste mensen kan vinden die passen bij mijn speelschema en voorkeuren.
2. Wanneer ik mijn profiel aan een andere gamer laat zien, wil ik dat mijn favoriete games, gamestatus en vriendenlijst zichtbaar zijn, zodat ik gemakkelijk mijn interesses en beschikbaarheid kan delen en snel in contact kan komen met andere gamers (matches).
3. Als ik een match vind die aan mijn voorkeuren voldoet, wil ik gemakkelijk een verzoek naar diegene sturen, zodat ik snel kan beginnen met gamen of een gesprek kan starten om plannen te maken.
4. Als ik contact heb met meerdere gamers, wil ik een overzicht van mijn vriendenlijst kunnen bekijken, zodat ik mijn vrienden makkelijk een overzicht kan houden en snel de actieve gamesessies zie.

## Gebruikersbelangen

Op basis van de job stories en het doel van de matching website zijn de belangrijkste gebruikersbelangen vastgesteld. Deze belangen vormen de basis voor de keuzes binnen matchmaking, filtering en interface.

De doelgroep bestaat uit gamers die op zoek zijn naar andere spelers met vergelijkbare interesses. Vanuit dit oogpunt hebben we de volgende gebruikersbelangen neergezet:

* Gebruikers willen snel relevante matches vinden die aansluiten op hun interesses
* Gebruikers willen gericht kunnen filteren op voorkeuren zoals game, platform, ervaring en beschikbaarheid
* Gebruikers willen een overzichtelijke interface zonder overbodige of irrelevante opties
* Gebruikers willen direct zien wie online is en beschikbaar om te spelen
* Gebruikers willen hun profiel duidelijk kunnen tonen, zodat anderen snel kunnen beoordelen of er een match is
* Gebruikers willen eenvoudig contact kunnen leggen met andere gamers
* Gebruikers willen dat hun gegevens correct worden opgeslagen en gebruikt binnen de matching
* Gebruikers verwachten een consistente en duidelijke visuele structuur

Deze gebruikersbelangen worden doorvertaald naar concrete ontwerpkeuzes binnen het platform.

## Moodboard en Layout (Tess en Charlotte)
- **Inspiratie**: Website

![Matching - Project Tech 26 - Inspiratie (1)](https://github.com/user-attachments/assets/376cc5a8-8a8c-41f3-af92-6cfef659d2ad)

- layout gebaseerd op de me-fi prototype (Gemaakt door Charlotte)

<img width="1920" alt="Me-Fi Prototype matching website Figma" src="https://github.com/user-attachments/assets/475796ba-f32d-47a6-938d-c546d35a1d02" />

## Teamverdeling

* Login / Registratie: Tess
* Verzoeken & notificaties: Jay
* Profiel: Daniel
* Matching & filters: Charlotte

## Standaarden

### Codestandaarden

#### Naamgeving

- Gebruik camelCase voor variabelen, functies en parameters: `userName`, `getProfileData`
- Bestandsnamen zijn lowercase met koppeltekens: `user-profile.js`, `login-form.ejs`

---

#### Commentaar

- Schrijf commentaar en code altijd in het Engels
- Elke functie krijgt een korte beschrijving boven de definitie
- Beschrijf wat de functie doet, niet hoe
- Vermijd onnodige commentaar bij voor de hand liggende code
- Gebruik inline commentaar alleen bij complexe of niet-vanzelfsprekende logica

---

#### Code opmaak

- Inspringing: 2 spaties (afgedwongen via ESLint)
- Puntkomma's: altijd aan het einde van een statement
- Aanhalingstekens: enkele aanhalingstekens `'` voor strings
- Max regellengte: 80 tekens
- Gebruik `const` standaard, `let` als de waarde verandert — gebruik nooit `var`

---

#### Tools

- **Nodemon** — auto-restart tijdens development
- **dotenv** — omgevingsvariabelen; commit het `.env`-bestand **nooit**


***


### Stylesheet standaarden
- Groepeer styles per pagina/component
- Gebruik duidelijke comments
- Gebruik classes (geen tags)
- Houd styles gegroepeerd en logisch
- Gebruik duidelijke naming (consistent)
- Vermijd duplicatie en inline styles
- Gebruik nesting (SCSS-stijl) voor structuur

<img height="480" alt="css nesting bron" src="https://github.com/user-attachments/assets/d9485c2d-6404-408b-b12d-ac34551fc018" />

### Github Standaarden
- Werk in eigen branch (naam/feature)
- Commits: type(scope): beschrijving (bv. feat(frontend): add login)
- Houd commits klein en duidelijk
- Maak altijd een Pull Request voor een merge!!
- Pull Request = wat / waarom / waar op letten
- Test alles voor een Pull Request
- Minimaal 1 review nodig (Gebruik `assigns` als je een specifieke persoon nodig hebt)
- Geen vage commit messages
- Laat altijd een korte comment achter bij goedkeuring
- Benoem wat je hebt gecontroleerd
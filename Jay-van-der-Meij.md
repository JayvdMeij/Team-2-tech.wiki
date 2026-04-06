# Wiki van Jay – Back-end Developer

## Functionaliteit: Back-end (Express + EJS)

### Taken en verantwoordelijkheden

Binnen dit project ben ik voornamelijk verantwoordelijk voor de back-end van de matching website. Hierin valt het opzetten van de server met Express, het renderen van pagina's met EJS, het verwerken van verzoeken tussen gebruikers en de melding maken die daarbij hoort. Daarnaast heb ik bijgedragen aan de projectplanning via Trello en GitHub Projects, en heb ik samen met Charlotten ESLint opgezet om codekwaliteit te waarborgen.

---

## Inleiding

In deze wiki leg ik mijn persoonlijk projectproces vast. Voor elke taak beschrijf ik wat ik heb gedaan, welke beslissingen ik heb genomen en wat het resultaat was. 

De competenties zijn verwerkt in de taken zelf. Dit laat zien hoe oriëntatie, conceptontwikkeling, implementatie, evaluatie en samenwerking samenkomen in mijn proces en bijdragen aan het eindproduct.

---

## Ontwerpproces

### Taak 1 – Opzetten van de site (Express + EJS)

**Competentie: Oriënteren & begrijpen | Prototypen & uitwerken**

Aan het begin van het project heb ik de basis gelegd voor de website. Ik heb gekeken hoe Express het beste ingezet kan worden als back-end framework en hoe EJS als templating werkt om dynamische pagina's in te laden.

Ik ben gestart met een standaard `routes/pages.js` die alle routes bevatte. Al snel merkte ik dat dit onoverzichtelijk werd naarmate het project groeide, dus heb ik dit verbeterd naar losse routebestanden per functie (bijvoorbeeld `routes/auth.js`, `routes/profile.js`). Dit maakt de code beter leesbaar en makkelijker te onderhouden.

Ze afbeelding van de mappen structuur hieronder.


`dotenv` heb ik opgezet om gevoelige data zoals de MongoDB-connectiestring en sessie-sleutels op te slaan in een `.env`-bestand, zodat deze niet op github terechtkomen.

**Beslissingen:**
- Begonnen met één centrale `routes/pages.js`, later omgezet naar losse routebestanden per functie voor betere structuur, overzicht en verminderen van merge conflicten.
- `views/partials` voor herbruikbare onderdelen zoals de header, footer en formulieren. Zo hoef je deze maar op één plek aan te passen.
- `dotenv` voor het beheren van omgevingsvariabelen, zodat het project veilig en configureerbaar blijft.

**Bewijs:**
<br>
<img width="299" height="743" alt="Schermafbeelding 2026-04-06 151010" src="https://github.com/user-attachments/assets/e3a34d0d-85e3-4421-ac07-0e4480c20ffb" />
<img width="304" height="722" alt="Schermafbeelding 2026-04-06 150947" src="https://github.com/user-attachments/assets/bb64a431-14ba-405c-9b0f-2a8f32a654e9" />

---

### Taak 2 – Verzoeken naar andere gebruikers + meldingen (Requests)

**Competentie: Prototypen & uitwerken | Vakkundig & onderzoekend ontwerpen**

Een kernfunctionaliteit van de matching website is dat gebruikers elkaar kunnen matchen via verzoeken. Ik heb de volledige request-flow opgezet: een gebruiker stuurt een verzoek, de ontvanger krijgt een melding en kan accepteren of weigeren.

Voor de real-time meldingen heb ik `Socket.io` gebruikt. Zodra een gebruiker een verzoek verstuurt, wordt dit via een socket-event direct doorgestuurd naar de ontvanger — zonder dat de pagina herladen hoeft te worden.

Omdat een gebruiker niet altijd online is op het moment dat er een verzoek binnenkomt, sla ik alle verzoeken ook op in `MongoDB`. Bij het inloggen worden openstaande verzoeken opgehaald uit de database en alsnog getoond. Zo mist een gebruiker nooit een verzoek.

**Technische keuzes:**
- `Socket.io` voor real-time communicatie, zoals de directe melding als de ontvanger online is.
- `MongoDB` als fallback zodat verzoeken worden opgeslagen voor als de gebruiker offline is en ze later nog kan ontvangen
- Status-veld in de database (`pending`, `accepted`, `declined`) voor overzichtelijk statusbeheer.
- Aparte collectie voor verzoeken, los van gebruikersdata, voor schaalbaarheid en overzicht.

**Bewijs:**
<br>
<img width="674" height="445" alt="Schermafbeelding 2026-04-06 152327" src="https://github.com/user-attachments/assets/43ceac72-c45e-4712-8b4a-2ae7a37959de" />

---

### Taak 3 – Job stories opzetten

**Competentie: Conceptualiseren & verbeelden | Oriënteren & begrijpen**

Om de functionaliteiten te bedenken en onderbouwen, hebben we job stories gemaakt vanuit het perspectief van de gebruiker. Hiermee konden we bedenken wat wel en niet belangrijk is tijdens het project. Deze job stories zijn te vinden in de team wiki

**Bewijs:**
(https://github.com/JayvdMeij/Team-2-tech/wiki/Team-Wiki#job-stories)

---

### Taak 4 – Begin maken van de README

**Competentie: Prototypen & uitwerken | Professioneel & georganiseerd ontwerpen**

Een goede README is belangrijk voor elk technisch project. Ik heb de eerste versie van de README opgezet, zodat andere snel begrijpen wat het project inhoudt, hoe ze het lokaal kunnen draaien en welke technologieën gebruikt worden. Het was een hele simpele versie met maar een paar onderdelen, zoals:
- Projectomschrijving en doel
- Installatie-instructies (Node.js, MongoDB, npm install)
- Omgevingsvariabelen (`.env`-bestand)
- Mappenstructuur

---

### Taak 5 – Projectplanning (Trello / GitHub Projects)

**Competentie: Professioneel & georganiseerd ontwerpen | Samen ontwerpen**

Ik heb bijgedragen aan de projectplanning door taken in te vullen in zowel Trello als GitHub Projects. Eerst maakte we gebruik van Trello aangezien de groep hier bekend mee is. Later zijn we overgestap naar GitHub Projects zodat de docenten hier ook bij kunnen onze progressie kunnen volgen *.

Ik heb mijn eigen taken aangemaakt en bijgehouden, en regelmatig de status bijgewerkt zodat het team een overzicht had. Het bord hielp om te zien waar we stonden als team en als individu. Ook tijdens de onofficele weekelijkse meeting werd dit ook gebruikt

**Bewijs:**
<br>
<img width="1616" height="669" alt="Schermafbeelding 2026-04-06 154126" src="https://github.com/user-attachments/assets/05c90cc4-5502-4052-b2f5-da5842b0b0d3" />
<img width="1437" height="625" alt="Schermafbeelding 2026-04-06 154147" src="https://github.com/user-attachments/assets/202c103e-cab7-4519-83d7-eea641552a27" />

---

### Taak 6 – ESLint opzet

**Competentie: Vakkundig & onderzoekend ontwerpen | Professioneel & georganiseerd ontwerpen**

Om de codekwaliteit te waarborgen heb ik samen met Charlotte ESLint opgezet in het project. ESLint controleert automatisch op mogelijke fouten in de code en helpt om consistente code te schrijven.

We hebben een `eslint.config.js` configuratiebestand aangemaakt volgens de config van ESLint. Hierin maken we gebruik van de standaard aanbevolen regels via de `@eslint/js` preset. Deze regels richten zich voornamelijk op het voorkomen van fouten, zoals ongebruikte variabelen en ongedefinieerde variabelen.

Daarnaast hebben we ingesteld dat ESLint uitgaat van een browseromgeving, zodat globale variabelen zoals `window` en `document` correct worden herkend.

**Configuratie-keuzes:**
- Gebruik van de `@eslint/js` recommended configuratie voor basis foutdetectie
- Toepassing op alle JavaScript-bestanden (.js, .mjs, .cjs)
- Browser globals ingeschakeld via de globals package
- Geen inline styling

---

## Eigen ontwikkeling

### Wat vond je lastig?

Het lastigste onderdeel was het opzetten van de request-flow met meldingen. Het bijhouden van de status in de database en dit op een nette manier doorgeven aan de EJS-templates via middleware kostte meer tijd en moeite dan ik had verwacht, met veel kleine aanpassingen om het precies goed te laten werken. Ik moest goed nadenken over wanneer data opgehaald wordt en hoe ik dubbele code vermijd.

Ook het leren werken met MongoDB was in het begin even wennen aangezien ik hier nog helemaal geen ervaring mee had en wel al met SQL
---

### Wat ging er goed?

Het opzetten van Express en EJS ging soepel. Ik had snel een werkende basisstructuur staan waarmee het team kon beginnen. De routing en template logica kloppen, en het was prettig om te merken dat mijn back-end keuzes goed aansloten op wat de front-end nodig had.

Ook de communicatie binnen het team verliep goed. Door actief vragen te stellen en mijn werk te delen, bleven we op 1 lijn.

---

### Wat kon er beter?

Ik had eerder kunnen beginnen met de documentatie en had meer kunnen halen uit de lessen, door bijvoorbeeld vragen te stellen. In het begin lag de focus te veel op de code zelf. Voor volgende projecten is het belangrijk om documentatie als onderdeel van het ontwikkelproces te zien, niet als afronding.

---

### Waar ben je trots op?

Ik ben trots op de request- en meldingenfunctionaliteit. Dit was technisch het meest uitdagende onderdeel, maar uiteindelijk werkt het goed en is de code overzichtelijk opgebouwd, al zeg ik het zelf. 

Ook ben ik trots op het opzetten van de routes en mappenstructuur, een kleine ingreep die het hele team helpt om consistente, nette code te schrijven.

---


## Zelfreflectie

Binnen het team heb ik me gericht op de back-end en geprobeerd een begrijpbare en duidelijke basis te leggen voor het hele project. Ik heb actief feedback gevraagd op mijn code en functionaliteit.

Een verbeterpunt is dat ik soms te lang niks van mezelf had laten horen waardoor andere niet wisten wat ik aan het doen was. Dit kan de volgende keer beter door korte updates te geven op het moment dat andere dit ook doen. 

Feedback die ik heb ontvangen:
Een fantastische collega om mee samen te werken! Altijd betrouwbaar en behulpzaam.
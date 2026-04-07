 

# Week 4 Voortgang na het maken van de groepjes en concept fase. 

Ik ben begonnen met het maken van een gebruikersprofiel in mijn eigen vsc bestand. Tot nu toe heb ik het inloggen simpel in elkaar gezet en ben ik nog bezig met de gegevens te wijzigen in de database. 

## Reflectie Week 5 

Ik kan de gegevens updaten, alleen ik ben niet blij met hoe de pagina's eruit zien dus ik heb compleet nieuwe pagina's gemaakt waarin ik multer ook toepas om een profielfoto te uploaden. Ik heb dit goed toegepast in mijn code, maar moet de storage nog fixen om het compleet werkend te maken. Ik ben ook begonnen met de css van het concept na te maken. Groep 1, Gegroepeerd object 

Ook had ik nog extra wijzigingen pagina's toegevoegd. Ik heb een profiel wijzigingen, persoonelijke gegevens wijzigingen en een prive gegevens wijzigingen pagina gemaakt. Alleen moet ik deze nog helemaal werkend maken 

 

Wat vond je lastig? Ik had problemen met het focussen op 1 onderwerp. Hierdoor ging alles een klein stukje elke keer vooruit en maakte ik niet de optimale voortgang. 

Wat ging er goed? Multer werkte bijna nu en ik had het voor elkaar gekregen om een backup afbeelding toe te voegen. De data werd ook opgeslagen en de wijzigingen werden in met 

 Wat kon er beter? Het toevoegen van Multer. Het werkte eerst perfect, maar had later in de website problemen mee waardoor ik het moest aanpassen later in het project. Ik had ook alvast met de huisstijl kunnen werken om al het lettertype en de knoppen goed te krijgen. 

Waar ben je trots op? Dat dit wel werkte. Dat de afbeelding naar de database werd geupload en dat ik nu wist hoe Multer werkt en de upload en storage variabelen ervan. Deze kunnen mij later goed helpen of bij mijn portfolio website die ik wil maken. 

Hoe heb je problemen opgelost? Ik heb de npm site voor Multer 20 keer door gelezen en het aan copilot Study & Learn gevraagd en veel daar doorgevraagd op de storage. Dit had mij geholpen en nu begrijp ik hoe ik dit moet toepassen. Het goed krijgen van de indeling heb ik ook nieuw moeten leren, want ik had nog nooit met grid gewerkt. Ik was er niet tijdens blok 2. Dit bleek makkelijk, maar frustrerend te zijn door overlappende classes of een grid die niet op zijn plek wilde staan. 

## Reflectie Week 6 

Wat ging er goed? Ik heb de originele website met VEEL moeite toegevoegd aan de echte matching website. Ik had het eerst gekopieerd van mijn originele code (css, js en ejs), maar dit flopte meteen. Ik heb dit uiteindelijk goed weten te coderen door classes aan te passen, classes die al bestonden te gebruiken voor de buttons en gekeken naar de backend Javascript die er al in stond om dit ook weer werkend te krijgen. Het was een stuk anders dan hoe ik het zelf had gedaan, maar ik kon me er goed op toepassen. 

 Wat kon er beter? Mijn originele code kon wel beter. Ik had te veel beginnersfouten erin zitten en zwakke code voor een groot project en een professionele website. Ik had mijn eigen inlog systeem ook anders gemaakt waardoor de dashboard code niet werkte. Ik had alleen userData = req.body gedaan, maar dit werkte veel beter met alles invidiueel uitgeschreven. 

 Waar ben je trots op? Dat ik het toch nog zoals het concept heb kunnen maken met de juiste layout en style gebruik. En dat de overstap naar rem goed verliep. Ik had zo veel moeten aanpassen dat ik bijna van scrap weer wilde starten. Het werkte, behalve de bijwerkingspagina. Deze ging ik die week daarna maken en volledig kloppend maken. 

Hoe heb je problemen opgelost? Gekeken naar de code die er al stond en dit vergeleken met mijn code om het zo compatibel te maken met mijn kant van de site. Ook heb ik aan copilot gevraagd waarom er bepaalde code werd gebruikt in plaats van mijn code en dit werd weer goed uitgelegd. 

## Reflectie Week 7 

Wat ging er goed? De bijwerkingspagina was bijna af aan het einde van de week. Ik had het voor elkaar gekregen om de gebruikersnaam en je biografie aan te passen. Dit was best simpel, maar de banner en profielfoto waren wat lastiger. Ik moest om dit goe te laten verlopen: 1. Dezelfde lay-out gebruiken als de dashboard pagina, 2. Geen lelijke knoppen tonen zoals [Upload file], 3. De gebruiker laten weten dat het klikbaar is een aan te passen. Ik had van de biografie uiteindelijk een textarea box gemaakt en ikzelf wist niet dat die er was tot nu en weet ook niet hoe ik dit nog niet wist. De thumbnail en de profielfoto koste wat tijd om eroverheen te zetten en heb ik uiteindelijk ook een hover style gegeven. 

Wat kon er beter? De code die ik had gemaakt voor het wijzigen van de afbeeldingen. Het werkte eerst perfect dus ik dacht als het werkt moet ik niks aanpassen. Toen heb ik later een class weggehaald waarvan ik dacht dat die niet nodig was. Dit was een grote fout en nu werkte het wijzigen helemaal niet meer, ook toen ik de class terugzette werkte het ineens niet meer. 

 Waar ben je trots op? De uiteindelijke layout van het dashboard en de bijwerkingspagina. Deze hadden flink wat tijd een frustraties gekost, maar waren het wel waard. En dit stukje code die de afbeeldingen uit de database pakte en een fallback afbeelding erin zette als je niks had.  

De code: <div class="profile-header"> 

 

<div class="dashboard-thumbnail"> 

<% if (user.thumbnail) { %> 

<img src="/uploads/<%= user.thumbnail %>" alt="Thumbnail" class="profile-thumbnail" /> 

<% } else { %> 

<img src="/images/default-thumbnail.png" alt="Default Thumbnail" class="profile-thumbnail placeholder-thumbnail" /> 

<% } %> 

</div> 

<div class="dashboard-avatar"> 

<% if (user.avatar) { %> 

<img src="/uploads/<%= user.avatar %>" alt="Avatar" class="profile-avatar" /> 

<% } else { %> 

<img src="/images/default-avatar.png" alt="Default Avatar" class="profile-avatar placeholder-avatar" /> 

<% } %> 

</div> 

</div> 

 

Hoe heb je problemen opgelost? Ik heb hulp gevraagd en met wat frontend js opgelost. Ik heb een ‘label for=’ om aan te geven dat de file input voor de profielfoto of thumbnail class is. Dit werkt nu en de hover werkt ook nog steeds. 

 

## Reflectie Week 8 

Wat ging er goed? Ik heb eindelijk de tags en de biografie werkent gekregen en een mooie vorm gegeven. Ik heb een extra JS bestand toegevoegd voor de tags. Hiermee maak ik de knoppen klikbaar en hier heb ik hun functies in gezet. Hierin wordt er per toegevoegde tag een nieuwe div aangemaakt met een class die een soort pill maakt om de tag mooi te laten zien. Hierin heb ik ook nog een remove tag gezet. De .tag-pill die het dichstbij de x zit wordt dan geselecteerd. Hierna wordt deze optie weer terug gezet tussen een van de opties die je kan kiezen voor de specifieke tag. 

De bio heb ik ook aangepast, zodat het niet lijkt alsof het altijd al bij die site hoorde. Het heeft nu zijn eigen box en een iets groter lettertype. Deze is nu ook beter aan te passen door een textarea. Hierdoor kan je veel meer schrijven en kan je hem ook uitrekken in het edit menu. 

Wat kon er beter? Hoe snel het in elkaar gezet is kon wel een heel stuk sneller, maar dit is mijn eerste keer met backend werken en alles was best nieuw. 

Waar ben je trots op? De tags. Ze werken nu perfect en je kan nu uit de voorgestelde tags kiezen of een nieuwe aanmaken. Hoe heb je problemen opgelost? Ik heb de code bekeken op fouten, door ai laten na kijken en fouten laten uitleggen om ze te voorkomen. Zoals met de tags toevoegen. Hij voegde eerst "playstyles" toe aan de database terwijl het "playstyle" is in de database. Hier kwam ik iets te laat achter en toen moest ik alles veranderen. 

### Before en after van week 8: 

 
<img width="1479" height="719" alt="Screenshot 2026-03-24 at 14 00 18" src="https://github.com/user-attachments/assets/0f7cd1e0-d7e2-4213-b8f0-02cb9abd29a4" />
<img width="872" height="499" alt="Screenshot 2026-03-31 at 12 55 48" src="https://github.com/user-attachments/assets/15d31317-0ce4-45a1-b313-f821368067b8" />


 

 

## Bronnen 

Copilot.com (voor hulp met het uitleggen van hoe de code werkt) 

Npmjs.com (voor refrenties van de code en uitleg voor de extenties) 

W3schools.com (Voor het opfrissen van mijn code kennis aan het begin van het blok) 
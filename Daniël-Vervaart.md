# Reflectie Project Matching Website

## Inleiding

Tijdens dit project heb ik gewerkt aan het ontwikkelen van het gebruikersdashboard voor onze matching website. Hierbij heb ik zowel frontend als backend geprogrammeerd. Het project begon vanuit een conceptfase waarna ik verschillende onderdelen van het dashboard ben gaan ontwerpen, programmeren en later ook weer verbeteren. Tijdens het project heb ik veel geleerd over databases, gebruikersprofielen in een database, backend JavaScript, CSS Grid, file uploads met Multer en samenwerken binnen een nieuw team.

Voor mij was dit project erg leerzaam, omdat ik nog weinig ervaring had met backend, ook niet heel veel ervaring had met frontend en met het delen van code over github. Hierdoor moest ik niet alleen nieuwe programmeertechnieken leren, maar ook leren omgaan met code van anderen en hun programmeerstandaarden. Ondanks de moeilijkheden heb ik veel vooruitgang gemaakt en technieken geleerd die ik later goed kan gebruiken tijdens mijn stage, toekomstige schoolprojecten en mijn eigen portfolio website.

---

## Ontwikkeling van het Dashboard
<img width="805" height="409" alt="Screenshot 2026-06-04 at 10 12 55" src="https://github.com/user-attachments/assets/e7c8416c-fdf8-4340-9dcb-6102d31dbaa4" />

Ik ben begonnen met het bouwen van het gebruikersprofiel. Eerst heb ik gewerkt aan een simpel inlogsysteem en daarna ben ik begonnen met het opslaan en aanpassen van gebruikersgegevens in de database. Tijdens dit proces merkte ik dat backend coderen lastiger was dan frontend. Bij frontend zie je vaak direct resultaat, terwijl backend veel testen, debuggen en controleren nodig heeft voordat iets goed werkt of je moet geluk hebben en dan werkt het in een keer.

Een groot onderdeel van mijn project was het ontwikkelen van verschillende dashboard pagina’s. Ik had het idee om meerdere wijzigingspagina’s te maken waarmee gebruikers hun gegevens konden aanpassen. Hieronder vielen:

* Een profiel wijzigingspagina
* Een pagina voor persoonlijke gegevens
* Een pagina voor privégegevens

Daarnaast heb ik gewerkt aan het maken van een dashboard layout die goed aansloot bij het concept van de website. Hiervoor heb ik veel inspiratie gehaald uit dashboards van game-gerelateerde platformen zoals Discord en Steam. Hierdoor kreeg ik een beter beeld van hoe een professioneel dashboard eruit hoort te zien en hoe gebruikers hiermee omgaan.

---

## Werken met Multer 

Een belangrijk onderdeel van het dashboard was het uploaden van een profielfoto en een banner. Hiervoor heb ik gewerkt met Multer. Dit was voor mij een nieuwe techniek en in het begin vond ik dit erg lastig toe te passen en te begrijpen.

Ik kreeg de upload functionaliteit grotendeels werkend, maar liep tegen problemen aan met de storage code en de koppeling met de database. Vooral het begrijpen van upload variabelen en opslaglocaties kostte veel tijd.

Om deze problemen op te lossen heb ik:

* De npm-documentatie van Multer meerdere keren gelezen
* GitHub Copilot Study & Learn gebruikt
* Veel getest met verschillende lijnen code voor de storage 
* Vragen gesteld over hoe Multer precies werkt

Door dit proces begon ik steeds beter te begrijpen hoe je files kan uploaden en deze in een werkende opslag kan krijgen in de backend omgeving. Uiteindelijk lukte het mij om afbeeldingen correct naar de database te uploaden en weer op de website te tonen. Door deze code die ik 5 keer verkeerd had getypt.
<img width="842" height="203" alt="Screenshot 2026-06-04 at 00 21 34" src="https://github.com/user-attachments/assets/897c34bd-e300-424a-9b54-e3417f792c81" />

Hierna had ik voor gebruikers zonder een profielfoto een fallback foto toegevoegd en een fallbackbanner. Deze werden geselecteerd als er geen profielfoto was verbonden aan het id van de gebruiker, dus toen ik nog druk bezig was met het debuggen wist ik wel dat er een foto kon komen door deze fallbacks.
<img width="900" height="288" alt="Screenshot 2026-06-04 at 00 25 09" src="https://github.com/user-attachments/assets/dd882718-f439-4d32-9208-59e39ba7e45c" />

Waar ik trots op ben, is toch dat ik ook een fallback systeem heb toegevoegd. Wanneer een gebruiker geen profielfoto of banner uploadt, wordt automatisch een standaard afbeelding weergegeven. Hierdoor blijft het dashboard er ook nog eens altijd netjes en compleet uitzien.

Ook heb ik ervoor gezorgd dat gebruikers niet de standaard lelijke uploadknoppen te zien kregen. In plaats daarvan kon de gebruiker direct op de afbeelding klikken om een nieuwe afbeelding te uploaden. Dit heb ik opgelost met:

```html
 <div class="hover-overlay"><label for="thumbnail">Change</label>
  <input id="thumbnail" type="file" name="thumbnail" accept="image/*">
  </div>
```

waardoor de hover effecten en de layout netjes bleven werken.

---

## Frontend, Styling en CSS Grid

Naast backend coderen heb ik veel gewerkt aan de styling van het dashboard. Ik wilde dat het ontwerp goed overeenkwam met het concept van de website. Hiervoor heb ik veel CSS aangepast en meerdere keren de css opnieuw geschreven voor het dashboard.

Een techniek die ik tijdens dit project ook nog moest leren was CSS Grid. Omdat ik tijdens een eerder blok afwezig was geweest had ik hier nog weinig ervaring mee. In het begin vond ik dit frustrerend. Vooral overlappende classes en grids die niet op de juiste plek wilde staan zorgden voor veel problemen.

Toch ben ik uiteindelijk blij dat ik hiermee heb leren werken. Door veel te oefenen begon ik beter te begrijpen hoe grids werken en hoe je hiermee professionele layouts kunt maken. 

Ook heb ik gewerkt aan:

* Responsive layouts
* Hover effecten
* Overgangen naar rem in plaats van pixels
* Nettere typografie
* Verbeterde textarea’s voor biografieën

Vooral de biografie heb ik flink verbeterd vergeleken met het eerste prototype van het dashboard. Eerst leek deze erg standaard, maar later gaf ik deze een eigen box, een groter lettertype en een textarea waarmee gebruikers meer tekst konden schrijven en het invoerveld konden vergroten. Hierdoor voelde het al veel professioneler aan.

<img width="872" height="499" alt="Screenshot 2026-03-31 at 12 55 48" src="https://github.com/user-attachments/assets/5d2e5ad0-c60e-47d8-81d9-0c721e54003f" />

---

## Problemen en Uitdagingen

Tijdens het project liep ik tegen meerdere problemen aan. Het grootste probleem was mijn focus. Ik werkte vaak aan meerdere onderdelen tegelijk, waardoor alles een klein beetje vooruitging, maar niets echt volledig afkwam. Achteraf gezien had ik beter eerst een onderdeel volledig kunnen afronden voordat ik aan iets nieuws begon.

Ook maakte ik nog veel beginnersfouten in mijn code. Sommige oplossingen waren niet geschikt voor een groot project of een professionele website. Een voorbeeld hiervan was mijn eerste manier van werken met gebruikersdata:

```js
userData = req.body
```

Later leerde ik dat het beter was om alles individueel uit te schrijven en gestructureerder op te bouwen voor meer duidelijkheid en betere communicatie met de database.

Een andere uitdaging was het koppelen van mijn eigen dashboard aan de bestaande website van het project. Mijn eerste poging was om mijn CSS, JavaScript en EJS bestanden te kopiëren en te plakken, maar dit werkte totaal niet doordat classes conflicteerden en functies stopten met werken.

Ik heb dit uiteindelijk opgelost door:

* Bestaande classes opnieuw te gebruiken
* Mijn code compatibel te maken met de bestaande structuur
* Backend code van het project goed te analyseren
* Mijn eigen code aan te passen aan de programmeerstijl van het team

Daarnaast maakte ik soms fouten door onderdelen te verwijderen waarvan ik dacht dat ze niet meer nodig waren. Een voorbeeld hiervan was een class die nodig bleek te zijn voor het uploaden van afbeeldingen. Nadat ik deze verwijderde werkte de hele upload functie ineens niet meer.

Ook de tags functionaliteit zorgde voor problemen. Eerst werd “playstyles” opgeslagen in de database terwijl de database “playstyle” verwachtte. Hierdoor moest ik later meerdere onderdelen aanpassen en kregen sommige test-users een lange lijst met attributen in de database.

Deze problemen heb ik opgelost door:

* Mijn code beter te controleren
* AI om uitleg te vragen
* Bestaande code te vergelijken
* Veel testen en debuggen

---

## Tags en Interactieve Functionaliteiten

Een onderdeel waar ik ook erg trots op ben, zijn de tags. Hiervoor heb ik een apart JavaScript bestand gemaakt waarmee gebruikers tags konden toevoegen en verwijderen.

Wanneer een gebruiker een tag toevoegde:

* Werd automatisch een nieuwe div aangemaakt
* Kreeg deze een “tag-pill” layout
* Verscheen een verwijderknop (een x)

Wanneer een tag verwijderd werd, kwam deze automatisch terug tussen de beschikbare opties.

Deze functionaliteit werkte uiteindelijk volledig en gaf het dashboard veel meer interactie. Ook kon de gebruiker kiezen uit bestaande tags of zelf nieuwe toevoegen.

Ik had graag nog een uitgebreider custom tag systeem willen maken waarbij gebruikers hun eigen tags konden maken en in de database konden opslaan met een nog professionelere vormgeving.

---

## Samenwerking binnen het Team

Tijdens dit project heb ik ook veel geleerd over samenwerken binnen een team met niemand die ik ken. In het begin vond ik dit lastig, omdat ik niet in mijn eerste keuze van groep terechtkwam. Hierdoor was ik in het begin minder aanwezig in gesprekken.

Later heb ik mij hier beter op aangepast. Ik stelde vragen wanneer dat nodig was, hielp teamgenoten wanneer zij hulp nodig hadden en leverde het werk op dat van mij verwacht werd.

Jay en Charlotte namen vaak de leiding binnen het project, maar Tess en ik konden ook goed meedenken over het eindproduct. We hebben weinig discussies gehad en overlegden regelmatig op school. Hierdoor bleef de samenwerking prettig en konden we elkaar helpen bij problemen.

Ik heb geleerd dat communicatie erg belangrijk is binnen een teamproject. Achteraf gezien had ik misschien iets vaker actief kunnen meepraten en meer ideeën kunnen delen.

---

## Wat ik Heb Geleerd

Als ik terugkijk op dit project heb ik enorm veel geleerd. Vooral in backend, databases, file uploads en het werken met het delen van code op github.

Ik heb geleerd:

* Hoe databases gekoppeld worden aan formulieren
* Hoe file uploads werken met Multer
* Hoe CSS Grid gebruikt wordt
* Hoe je code compatibel maakt met bestaande projecten
* Hoe je problemen stap voor stap oplost
* Hoe belangrijk structuur en nette code zijn

Ook heb ik geleerd om beter om te gaan met frustratie tijdens programmeren. Sommige problemen kostten uren of zelfs dagen om op te lossen, maar uiteindelijk lukte het vaak toch door door te blijven testen en analyseren.

Daarnaast heeft dit project mij meer vertrouwen gegeven in mijn programmeervaardigheden. Ik begrijp mijn code nu beter en weet beter waarom bepaalde technieken gebruikt worden. Hierdoor voel ik mij beter voorbereid op mijn stage en toekomstige projecten.

Mijn broer heeft het project uiteindelijk getest en vond het prototypewaardig. Hij ontdekte nog een bug waarbij het formulier automatisch submitte wanneer je op Enter drukte. Dit had ik eerder moeten testen, maar de functie voor favoriete games was pas laat toegevoegd waardoor ik hier weinig tijd meer voor had.

Ondanks alle frustraties ben ik tevreden met mijn ontwikkeling tijdens dit project. Ik heb veel nieuwe technieken geleerd, ben beter geworden in backend development en heb meer inzicht gekregen in professioneel programmeren binnen een teamproject.

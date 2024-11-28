## Barchart
Op aanraden van Laura heb ik de barChart via Svelte gemaakt. Ik heb gekeken op ed site van Svelte, waarbij ik gebruik heb gemaakt van een aantal voorbeelden:
https://svelte.dev/playground/bar-chart?version=5.2.10
https://svelte.dev/playground/cf5d084195da4f2bbd428dab2e789150?version=4.2.0

Na mijn eerste poging kwam het er zo uit, dus daar ging ik nog verder mee aan de slag.
![Schermafbeelding 2024-11-27 om 22 40 06](https://github.com/user-attachments/assets/1c8ab5f8-2674-4438-831f-f370deb43c72)

Na wat aanpassingen in de code, en een beetje spelen met de ruimte, hoogte en de ruimte tussen de staven, kwam het er als volgt uit. Voor nu  staat de tekst er gek onder, dus ik moet nog even uitzoeken hoe ik dit duidelijk kan maken voor de 198 landen. Ik had ondertussen ook wat simpele styling toegevoegd aan de pagina, zoals een ander font en backgroundcolor.


![Schermafbeelding 2024-11-28 om 19 13 57](https://github.com/user-attachments/assets/d1eebbf7-eebc-4428-ad1c-2a1a3bf75c2c)

## Huidige uitdagingen - Bar chart
### Beperkte zichtbaarheid van de staven
In de dataset staan er 198 landen, maar er worden nu slechts enkele staven getoond. Doordat het een groot aantal landen zijn die je moet laten zien wil ik de optie toevoegen dat de gebruiker kan scrollen, om zo de andere landen te zien. 

### Labels overlappen
De labels bij de staven staan te dicht op elkaar, waardoor het niet te lezen is. Een idee hiervoor zou zijn om de labels verticaal te maken zodat het wat overzichtelijker is.

### Geen schaal voor de levensverwachting
Aan de zijkant van de barchart ontbreekt een schaal of as die de gemiddelde levensverwachting weergeeft. Dit zorgt ervoor dat de gebruiker geen beeld krijgt over de leeftijd.


## Oplossing huidige uitdagingen - Bar chart
### Beperkte zichtbaarheid van de staven
Het probleem was dat de staven niet allemaal zichtbaar waren en dat de breedte van de grafiek te klein was voor de 198 staven. Om dit op te lossen heb ik de width van de SVG-container aangepast zodat de width nu automatisch wordt berekend op basis van het aantal staven. Hierdoor valt er niks buiten beeld en is het ook mogelijk om er helemaal door heen te scrollen. 
_let width = Math.max(700, (labels.length * 40));_. Doordat ik _overflow-x: auto;_ had ik al in de CSS staan, maar dat zorgt ervoor dat je kan scrollen zodra de breedte groter is dan de breedte van de container.


### Labels overlappen
Het volgende probleem was dat de namen horizontaal stonden en daardoor over elkaar heen vielen, dit maakte het erg moeilijk leesbaar. Ik wou graag de labels horizontaal hebben, dit leek me het meest handig doordat ze elkaar dan niet meer zouden overlappen. Hiervoor heb ik _transform: rotate(-90deg);_ gebruikt. Ook wou ik er zeker van zijn dat de labels onder de staven zouden blijven staan waar ze bij hoorde, hiervoor heb ik nog _transform-origin: left bottom;_ gebruikt.

### Geen schaal voor de levensverwachting
Er was eigenlijk geen optie om de leeftijd uit te lezen. Deze wou ik dan ook graag toevoegen. Ik heb hiervoor het voorbeeld gebruikt die ik hier boven aan al had toegevoegd, van de Svelte playground. Daarnaast heb ik ook het getal per staaf erboven gezet, omdat als je helemaal door scrolt de schaal wegvalt. Het kwam toen alleen als volgt er boven te staan: 77.43414634. Dit is natuurlijk veelste lang, hiervoor heb ik _Math.round()_ gebruikt in de years.forEach functie.

![Schermafbeelding 2024-11-28 om 19 58 27](https://github.com/user-attachments/assets/49468b0b-06fc-4cb6-866b-c3562da282b5)

De barchart was voor mijn gevoel wel af, dus besloot ik verder te gaan met de map. Ik was nog niet helemaal tevreden met de map. Er waren een aantal punten die ik nog niet voor elkaar kreeg maar nog is naar wil kijken:
- Soms zie je de data op de pagina en soms niet, ik wil dat dit consistent wordt.
- De filter werkt nog niet
- Zodra je op een land klikt zie je een popup, hiervoor moet de leeftijd ook afgerond zijn.

Voor de barchart had ik nog een puntje, namelijk zodra je de pagina opent staat de data niet in de map een geeft de slider '50' aan. Zodra je dan de slider beweegt worden de staven wel zichtbaar. Ik wil dit eigenlijk ook nog wat soepeler maken.

### Consistent data laten zien
Dit is nog steeds niet gelukt, en ik begrijp ook niet precies waardoor het komt. Het is erg vreemd, want zodra ik _npm run dev_ in de terminal uitvoer, verschijnt er geen data op de kaart. Pas wanneer ik iets wijzig in het mapcomponent, wordt de localhost automatisch herladen en zie ik de data wel verschijnen. Maar zodra ik de pagina handmatig refresh, is de data weer weg.

Ik heb het probleem op internet gezocht en gevraagd aan chatGPT en een aantal oplossingen geprobeerd:
- Een loading state toegevoegd
- Reactieve statements gebruikt
- Gecontroleerd of de HMR (Hot Module Replacement) correct werkt
ChatGPT suggereerde ook dat het probleem mogelijk opgelost kan zijn zodra ik de applicatie ga deployen, omdat de pagina dan volledig wordt herladen. Daar hoop ik nu op aangezien andere oplossingen tot nu toe niet werken.

### Filter voor de kaart
Door de onregelmatige manier waarop de data op de kaart verschijnt, is het me ook nog niet gelukt om de filter volledig werkend te krijgen. Ik weet niet of het probleem verholpen is wanneer de pagina eenmaal gedeployed is, maar dat moet ik dan nog even uitproberen.


### Popup verbeteren
Ervoor zorgen dat de leeftijd in de popup ook werd afgerond, was redelijk simpel. Hiervoor heb ik weer _Math.round()_ gebruikt en deze toegevoegd in de volgende code:_.bindPopup(`<b>${item.country}</b><br>Levensverwachting in ${selectedYear}: ${Math.round(lifeExpectancyYear)}`_

Voor nu laat ik het hierbij en ben ik alsnog erg tevreden met het eindresultaat, zeker met mijn ervaring. Ik ga de pagina nu deployen en dan hoop ik dat het nog wat problemen kan verhelpen.


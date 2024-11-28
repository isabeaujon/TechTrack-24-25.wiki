## Barchart
Op aanraden van Laura heb ik de barChart via Svelte gemaakt. Ik heb gekeken op ed site van Svelte, waarbij ik gebruik heb gemaakt van een aantal voorbeelden:
https://svelte.dev/playground/bar-chart?version=5.2.10
https://svelte.dev/playground/cf5d084195da4f2bbd428dab2e789150?version=4.2.0

Na mijn eerste poging kwam het er zo uit, dus daar ging ik nog verder mee aan de slag.
![Schermafbeelding 2024-11-27 om 22 40 06](https://github.com/user-attachments/assets/1c8ab5f8-2674-4438-831f-f370deb43c72)

Na wat aanpassingen in de code, en een beetje spelen met de ruimte, hoogte en de ruimte tussen de staven, kwam het er als volgt uit. Voor nu  staat de tekst er gek onder, dus ik moet nog even uitzoeken hoe ik dit duidelijk kan maken voor de 198 landen.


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



Dit was al een stuk beter maar toch waren er nog puntjes die anders konden:



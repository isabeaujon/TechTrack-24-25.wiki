## Barchart
Op aanraden van Laura heb ik de barChart via Svelte gemaakt. Ik heb gekeken op ed site van Svelte, waarbij ik gebruik heb gemaakt van een aantal voorbeelden:
https://svelte.dev/playground/bar-chart?version=5.2.10
https://svelte.dev/playground/cf5d084195da4f2bbd428dab2e789150?version=4.2.0

Na mijn eerste poging kwam het er zo uit, dus daar ging ik nog verder mee aan de slag.
![Schermafbeelding 2024-11-27 om 22 40 06](https://github.com/user-attachments/assets/1c8ab5f8-2674-4438-831f-f370deb43c72)

Na wat aanpassingen in de code, en een beetje spelen met de ruimte, hoogte en de ruimte tussen de staven, kwam het er als volgt uit. Voor nu  staat de tekst er gek onder, dus ik moet nog even uitzoeken hoe ik dit duidelijk kan maken voor de 198 landen.


![Schermafbeelding 2024-11-28 om 19 13 57](https://github.com/user-attachments/assets/d1eebbf7-eebc-4428-ad1c-2a1a3bf75c2c)

## Huidige uitdagingen:
### Beperkte zichtbaarheid van de staven
In de dataset staan er 198 landen, maar er worden nu slechts enkele staven getoond. Doordat het een groot aantal landen zijn die je moet laten zien wil ik de optie toevoegen dat de gebruiker kan scrollen, om zo de andere landen te zien. 

### Labels overlappen
De labels bij de staven staan te dicht op elkaar, waardoor het niet te lezen is. Een idee hiervoor zou zijn om de labels verticaal te maken zodat het wat overzichtelijker is.

### Geen schaal voor de levensverwachting
Aan de zijkant van de barchart ontbreekt een schaal of as die de gemiddelde levensverwachting weergeeft. Dit zorgt ervoor dat de gebruiker geen beeld krijgt over de leeftijd.


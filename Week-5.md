## Eerste problemen - Kaart
Deze week ben ik weer verder gegaan met het schrijven van de code en begonnen met het maken van de kaart. Ik vond het handig om tijdens het schrijven mee te kunnen kijken in de localhost. Maar ook kreeg ik vaak meldingen en lukte het niet om iets te bekijken. Het waren vaak lange teksten dus heb ik met behulp van chatGPT de meldingen ontcijfert. Ik heb toen dubbel gecheckt of de import goed gelinkt was op de pagina's. Daarna was dit gelukkig opgelost.
![Schermafbeelding 2024-11-27 om 14 35 45](https://github.com/user-attachments/assets/cee06d91-d073-4d68-abd6-132940a5fceb)


Toen stuitte ik op een nieuw probleem: de kaart werd op een vreemde manier geladen. Daarnaast vond ik het dropdownmenu onhandig, vooral omdat het te veel jaren omvat. Een slider leek me een betere oplossing. Mijn eerste prioriteit is om de kaart correct weer te geven, daarna ga ik verder met het implementeren van de slider.
![Schermafbeelding 2024-11-26 om 15 45 43](https://github.com/user-attachments/assets/4cc70140-e52a-4720-858d-2c6422192464)

### Huidige uitdagingen:

**Beweging op de kaart beperken:**

Het was mogelijk om helemaal over de kaart te navigeren en in- en uitzoomen. Dit ziet er vreemd uit, vooral bij maximaal uitzoomen, waar je meerdere wereldkaarten naast elkaar ziet. Ik wil dit beperken tot een logischer zoom- en het verplaatsen beperken.<br>

**Volledige kaart tonen:**

De kaart lijkt problemen te hebben bij het laden, alsof hij niet volledig wordt weergegeven. Ik zou verder moeten uitzoeken waardoor dit komt, alles lijkt wel goed gelinkt. <br>

**Data weergeven:**

De data verschijnt niet op de kaart. Ik moet uitzoeken waardoor dit komt voordat ik verder ga met andere functionaliteiten. 


## Oplossing huidige problemen


### Beweging op de kaart beperken:
Wat ik al eerder zei kon je over de kaart heen gaan zover je wou, en ook heel erg ver inzoomen. Ik vond dit niet nodig voor mijn visualisatie en de data die ik ga laten zien. Daarom heb ik een: _minZoom: 2 en maxZoom: 4_ toegevoegd. Daarnaast heb ik ook _dragging: false_ toegevoegd. Zodat de gebruiker niet de kaart steeds kan ronddraaien, maar het gewoon vast staat.


### Volledige kaart tonen:
In eerste instantie dacht ik dat het aan mijn internetverbinding lag. Daarom inspecteerde ik de pagina om te zien of er meldingen verschenen bij 'Network', maar dat bleek niet het geval te zijn. Vervolgens controleerde ik of alles correct was gelinkt en probeerde ik het in een andere browser. Uiteindelijk keek ik of ik het CSS-bestand van Leaflet wel had geïmporteerd, en dat bleek niet zo te zijn. Nadat ik dat had gedaan, werd de kaart volledig weergegeven!


### Data weergeven:
Hier ben ik wel even mee bezig geweest, omdat alles op het eerste oog er goed uitzag. Toen ben ik gaan kijken naar mijn CSV bestand en zag ik dat het ; gebruikt als scheidingstekens, en ik had aangegeven dat het moest werken met , als scheidingsteken. Dit heb ik aangepast en ik zag data in de kaart. Nog niet hoe ik het wil maar dit is een begin.
<img width="1171" alt="Schermafbeelding 2024-11-27 om 18 44 52" src="https://github.com/user-attachments/assets/f11d370c-23cc-420b-b277-8a01f0297a2c">




## Barchart
Op aanraden van Laura heb ik de barChart gewoon gemaakt met svelte. Ik heb gekeken op de site van Svelte, waarbij ik gebruik heb gemaakt van een aantal voorbeelden:
https://svelte.dev/playground/bar-chart?version=5.2.9
https://svelte.dev/playground/75f0f9ca5eef47a6981bfca7937c8071?version=5.2.9


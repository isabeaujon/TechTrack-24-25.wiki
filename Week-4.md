Ik was vorig jaar bij deze week gebleven, dus ik pak het nu weer op vanaf dat punt. 
Eerst had ik een gesprek met Laura om te bespreken hoe ik dit het beste kon aanpakken. Samen keken we naar wat ik al had en naar mijn voorstel voor de eindopdracht. Voor mijn eindopdracht had ik zowel een staafdiagram als een geografische tool nodig. Laura adviseerde me om Svelte te gebruiken voor het staafdiagram en Kepler voor de kaart.

Mijn installatie van Svelte zou al klaar moeten zijn, aangezien ik dat vorig jaar had gedaan. Toch moest ik mezelf weer even in die omgeving inwerken, aangezien ik vergeten was wat ik destijds precies had gedaan. Dus ben ik door de bestanden in de map gegaan om te kijken wat er allemaal stond.

Daarnaast begreep ik niet helemaal meer wat libraries, frameworks en bundlers precies waren. Voordat ik begon met het schrijven van mijn code, wilde ik eerst een goed overzicht hebben van alle mappen, de gebruikte software en hoe alles met elkaar samenwerkt. Dus ben ik gaan uitzoeken hoe de gekozen dingen met elkaar samenwerken.<br>
**Vite** = Basisgereedschap -> Heeft een svelte plugin. <br>
**Svelte** = Hier bouw je je dashboard mee, svelte componenten nodig om het interactief te maken. -> Binnenin een svelte component kan je kepler gebruiken om een kaart te maken. <br>
**Kepler** = Een library waarmee je interactieve kaarten kunt maken.

## Dataset
De dataset die ik vorig jaar had gevonden, was nog steeds beschikbaar. Ik heb deze gedownload en in Excel opgeschoond. Er waren twee kolommen: "indicator name" en "indicator code", die voor alle 250 landen hetzelfde waren. Ik heb besloten deze kolommen te verwijderen om het overzicht te behouden. In de dataset stond de gemiddelde leeftijd per land per jaar, van 1960 tot 2022. Sommige landen hadden niet bij alles leeftijdsgegevens, dus die heb ik ook verwijderd. <br>
![Schermafbeelding 2024-11-25 om 14 41 48](https://github.com/user-attachments/assets/16ca73da-f427-4145-8e12-458d91b8bdfd) 


Daarnaast bevatte de dataset geen coördinaten, terwijl deze wel nodig zijn om de data op een kaart te kunnen plaatsen. Hiervoor had ik de lengte- en breedtegraden per land nodig. De dataset die ik gebruik komt van de World Bank Group, dus ik heb eerst gekeken of er een optie of een andere dataset beschikbaar was met deze informatie, maar die heb ik niet kunnen vinden. Vervolgens heb ik via Google gezocht naar een geschikte dataset, maar ontdekte ik dat het het beste was om de coördinaten handmatig toe te voegen. Dit heb ik gedaan door via GeoNames de lengte- en breedtegraden per land op te zoeken en deze in het Excel-bestand toe te voegen.

![Schermafbeelding 2024-11-25 om 14 49 21](https://github.com/user-attachments/assets/b65b46e5-4dc8-4848-87d2-3cb480663bbc)

![Schermafbeelding 2024-11-25 om 14 51 52](https://github.com/user-attachments/assets/4ffff481-fba5-4b47-852e-eec14cfe01e6)


## Begonnen met de code
Nadat ik alles had ingesteld wou ik mijn project kunnen volgen in de localhost, zodat ik kon meekijken met wat ik deed. Alleen zodra ik npm run dev in de terminal typte kreeg ik allemaal errors en lukte het niet om te openen. Ik wist niet of het lag aan de installatie die ik had gedaan vorig jaar of door Kepler.gl wat ik los had geïnstalleerd. Maar na veel tijd te besteden aan het uitzoeken waardoor het kwam en het dubbel checken of alles goed stond, heb ik besloten het helemaal opnieuw te doen. Ook omdat dit de installatie is van vorig jaar en het zou kunnen dat daar iets fout is in gegaan.
<img width="593" alt="Schermafbeelding 2024-11-25 om 11 38 43" src="https://github.com/user-attachments/assets/2d573066-4f1d-4766-9b8c-9602ec45a343">
<img width="213" alt="Schermafbeelding 2024-11-25 om 11 41 22" src="https://github.com/user-attachments/assets/595db230-0c61-4905-8ded-73430777207e">

Ik besloot online op zoek te gaan naar informatie over Kepler.gl om me er beter in te verdiepen, in plaats van het simpelweg te installeren en maar te hopen op het beste. Al snel ontdekte ik dat Kepler.gl nauw samenwerkt met React, wat behoorlijk complex kan zijn. Ik dacht dat ik React goed had geïnstalleerd maar dat bleek niet het geval te zijn. Omdat ik al zo lang bezig was met het oplossen hiervan heb ik besloten om verder te zoeken naar een eenvoudiger alternatief voor het maken van kaarten.

## Alternatief voor Kepler.gl zoeken
Tijdens mijn zoektocht stuitte ik op Deck.gl en Leaflet, die beide goed geïntegreerd kunnen worden in SvelteKit. Dit maakte de installatie een stuk eenvoudiger. Vervolgens onderzocht ik welke oplossing het beste bij mijn project zou passen. Ik las dat [Deck.gl](http://deck.gl/) vooral geschikt is voor geavanceerde visualisaties en 3D-weergaven, iets wat ik niet nodig heb. Voor mijn doel, een eenvoudige kaart bleek [Leaflet](https://leafletjs.com) de beste keuze te zijn.

Aangezien Kepler.gl en React niet meer nodig waren, besloot ik deze te verwijderen met het volgende commando:
npm uninstall [kepler.gl](http://kepler.gl/) react react-dom.

Nu dit staat wil ik beginnen met het maken van de kaart, ik denk dat ik hier het meeste tijd aan kwijt ben. Dus wil zorgen dat dat eerst in orde is.



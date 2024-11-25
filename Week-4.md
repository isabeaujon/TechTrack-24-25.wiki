Ik was vorig jaar bij deze week gebleven, dus ik pak het nu weer op vanaf dat punt. 
Eerst had ik een gesprek met Laura om te bespreken hoe ik dit het beste kon aanpakken. Samen keken we naar wat ik al had en naar mijn voorstel voor de eindopdracht. Voor mijn eindopdracht had ik zowel een staafdiagram als een geografische tool nodig. Laura adviseerde me om Svelte te gebruiken voor het staafdiagram en Kepler voor de kaart.

Mijn installatie van Svelte zou al klaar moeten zijn, aangezien ik dat vorig jaar had gedaan. Toch moest ik mezelf weer even in die omgeving inwerken, aangezien ik vergeten was wat ik destijds precies had gedaan. Dus ben ik door de bestanden in de map gegaan om te kijken wat er allemaal stond.

Daarnaast begreep ik niet helemaal meer wat libraries, frameworks en bundlers precies waren. Voordat ik begon met het schrijven van mijn code, wilde ik eerst een goed overzicht hebben van alle mappen, de gebruikte software en hoe alles met elkaar samenwerkt.
Vite = Je basisgereedschap -> Heeft een svelte plugin
Svelte = Hier bouw je je dashboard mee, svelte componenten nodig om het interactief te maken. -> Binnenin een svelte component kan je kepler gebruiken om een kaart te maken.
Kepler = Een library waarmee je interactieve kaarten kunt maken.

### Dataset
De dataset die ik vorig jaar had gevonden, was nog steeds beschikbaar. Ik heb deze gedownload en in Excel opgeschoond. Er waren twee kolommen: "indicator name" en "indicator code", die voor alle 250 landen hetzelfde waren. Ik heb besloten deze kolommen te verwijderen om het overzicht te behouden. In de dataset stond de gemiddelde leeftijd per land per jaar, van 1960 tot 2022. Sommige landen hadden geen leeftijdsgegevens, dus die heb ik ook verwijderd. <br>
![Schermafbeelding 2024-11-25 om 14 41 48](https://github.com/user-attachments/assets/16ca73da-f427-4145-8e12-458d91b8bdfd) 


Daarnaast bevatte de dataset geen coördinaten, terwijl deze wel nodig zijn om de data op een kaart te kunnen plaatsen. Hiervoor had ik de lengte- en breedtegraden per land nodig. De dataset die ik gebruik komt van de World Bank Group, dus ik heb eerst gekeken of er een optie of een andere dataset beschikbaar was met deze informatie, maar die heb ik niet kunnen vinden. Vervolgens heb ik via Google gezocht naar een geschikte dataset, maar ontdekte ik dat het het beste was om de coördinaten handmatig toe te voegen. Dit heb ik gedaan door via GeoNames de lengte- en breedtegraden per land op te zoeken en deze in het Excel-bestand toe te voegen.

![Schermafbeelding 2024-11-25 om 14 49 21](https://github.com/user-attachments/assets/b65b46e5-4dc8-4848-87d2-3cb480663bbc)

![Schermafbeelding 2024-11-25 om 14 51 52](https://github.com/user-attachments/assets/4ffff481-fba5-4b47-852e-eec14cfe01e6)

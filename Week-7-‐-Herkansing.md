Omdat het me niet was gelukt om de data zichtbaar te krijgen op de kaart, moest ik nog een aantal dingen aanpassen. Zo moest er extra interactie aan de barchart worden toegevoegd. Op aanraden van Laura heb ik de barchart gehighlight. Hiervoor had ik al code geschreven voor de data op de kaart, dus ik kon dat hergebruiken.

## Barchart highlighten:
De functie _getColorForLifeExpectancy_ had ik al geïmplementeerd in het component voor de wereldkaart. Deze heb ik gekopieerd en toegevoegd aan het barchart component. De kleuren heb ik aangepast, omdat de landnamen oorspronkelijk wit waren en het contrast anders te laag zou zijn.
Om nog extra duidelijkheid te geven heb ik een simpele legenda toegevoegd, ik heb hiervoor een div toegevoegd met de drie verschillende kleuren, > 80, 70-80 <70.


## Data zichtbaar krijgen in de kaart:
Ik heb hier erg lang aan gewerkt, maar uiteindelijk ontdekte ik wanneer het wel werkte en wanneer niet. Het probleem is dat de data in de barchart en op de kaart niet behouden blijft na het verversen van de pagina. Als ik iets wijzig in het worldma of barchart component en opsla, verschijnt de data wel opnieuw. Bij het deployen is de data zichtbaar zodra de pagina volledig geladen is, maar niet wanneer de pagina al eerder is geladen. 

Laura had tijdens de mondelinge sessie al naar mijn code gekeken, maar kon niet achterhalen wat de oorzaak was. Met behulp van ChatGPT heb ik vervolgens nog wat aanpassingen in mijn code gedaan en de applicatie opnieuw gedeployd. Hierdoor werd de data wel zichtbaar zodra de pagina volledig was geladen, wat eerst niet het geval was.

Als de link voor het eerst wordt geopend is dit zichtbaar:
![Schermafbeelding 2024-12-16 om 15 36 39](https://github.com/user-attachments/assets/ab699510-13a6-47da-a072-24875ade3d4d)

![Schermafbeelding 2024-12-16 om 15 36 54](https://github.com/user-attachments/assets/d9e3b615-5ffe-4d33-82a9-dc733dc3e0e4)

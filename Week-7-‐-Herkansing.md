Omdat het me niet was gelukt om de data zichtbaar te krijgen op de kaart, moest ik nog een aantal dingen aanpassen. Zo moest er extra interactie aan de barchart worden toegevoegd. Op aanraden van Laura heb ik de barchart gehighlight. Hiervoor had ik al code geschreven voor de data op de kaart, dus ik kon dat hergebruiken.

## Barchart highlighten:
De functie _getColorForLifeExpectancy_ had ik al geïmplementeerd in het component voor de wereldkaart. Deze heb ik gekopieerd en toegevoegd aan het barchart component. De kleuren heb ik aangepast, omdat de landnamen oorspronkelijk wit waren en het contrast anders te laag zou zijn.
Om nog extra duidelijkheid te geven heb ik een simpele legenda toegevoegd, ik heb hiervoor een div toegevoegd met de drie verschillende kleuren, > 80, 70-80 <70.


## Data zichtbaar krijgen in de kaart:
Ik heb hier erg lang aan gewerkt, maar uiteindelijk ontdekte ik wanneer het wel werkte en wanneer niet. Het probleem is dat de data in de barchart en op de kaart niet behouden blijft na het verversen van de pagina. Als ik iets wijzig in het worldma of barchart component en opsla, verschijnt de data wel opnieuw. Bij het deployen is de data zichtbaar zodra de pagina volledig geladen is, maar niet wanneer de pagina al eerder is geladen. 

Laura had tijdens de mondelinge sessie al naar mijn code gekeken, maar kon niet achterhalen wat de oorzaak was. Met behulp van ChatGPT heb ik vervolgens nog wat aanpassingen in mijn code gedaan en de applicatie opnieuw gedeployd. Hierdoor werd de data wel zichtbaar zodra de pagina volledig was geladen, wat eerst niet het geval was.

Ook werd er in de feedback aangegeven dat de data in de barchart niet overeen kwam met de wereldkaart. Dit probleem kwam doordat de eerste staaf wel een waarde had maar geen land, waardoor alles 1 land achterliep. Zo had de eerste staaf de waarde van het land Afghanistan, maar stond het label Afghanistan in de tweede staaf, wat weer de waarde had van een ander land. 




<img width="530" alt="Schermafbeelding 2025-01-12 om 01 03 13" src="https://github.com/user-attachments/assets/bd3334cf-34f6-4e93-ba88-097f76b4c85e" />

Ik heb eerst doormiddel van console.log gekeken of alles wel goed gelabeld was, dat bleek wel het geval. Doordat alles goed gelabeld was wist ik dat het niet een fout was in de data, dus ben ik gaan kijken naar de styling. De label-container stond op left: 40px;. Deze heb ik op left: 12px; gezet om het label beter uit te lijnen, en het probleem dat de eerste staaf leeg was was opgelost.


<img width="584" alt="Schermafbeelding 2025-01-12 om 16 37 28" src="https://github.com/user-attachments/assets/83529733-4b25-47f3-b6a9-6a397e3510aa" />

Kaartweergave aanpassen en dropdown-menu weghalen

De kaart werkte niet goed en laadde steeds onregelmatig. Daardoor werkte het dropdown-menu ook niet goed, ik was hier al veel tijd aan kwijt en kwam er ook niet uit hoe ik het moest oplossen. Daarom is er besloten het dropdown-menu weg te halen en de kaart vast te zetten op het jaar 2022.

Eerst heb ik de code voor het dropdown-menu verwijderd. De variabele voor het jaar stond al op 2022, dus dat hoefde ik niet aan te passen. In de tekst op de pagina heb ik ‘Geselecteerd jaar:’ veranderd naar ‘Levensverwachting in het jaar 2022’. En de intro van de pagina ook aangepast.

Daarna heb ik de code nog bekeken om te zien of er onnodige dingen, zoals overbodige styling of variabelen en die weggehaald. 



Als de link voor het eerst wordt geopend is dit zichtbaar:
![Schermafbeelding 2024-12-16 om 15 36 39](https://github.com/user-attachments/assets/ab699510-13a6-47da-a072-24875ade3d4d)

<img width="1421" alt="Schermafbeelding 2025-01-12 om 16 38 28" src="https://github.com/user-attachments/assets/0e611eee-b026-4924-9971-30c756cb1047" />




Voor het onderzoek is het verstandig en noodzakelijk om onderzoeksvragen op te stellen, zodat ik mijn vraagstuk kan uitbreiden en interessante vragen kan stellen hier naar.
___

Ik heb met mijn Support Group een mindmap gemaakt om erachter te komen wat er bij het thema komt kijken.
![mindmap-1](img/mindmap-1.jpg)
Verder hebben we ook een mindmap gemaakt over welke stakeholders er zijn. Nice.
![mindmap-2](img/mindmap-2.jpg)
[Bron Mindmap](https://miro.com/app/board/o9J_khFm3KE=/)

### Onderzoeksvragen
1. Hoe is het parkeren voor elektrische auto's in de stad met betrekking tot avondtijden (en de misschien komende 'avondklok' #corona)? / Wat is de ideale plek in de stad om te wonen als bestuurder van een elektrische auto? / Hoe ziet de parkeermogelijkheid voor elek. autos in Nl eruit.

2. Welke pekken kan je het best je dure auto zetten als we kijken naar de criminaliteitscijfers?
3. Is deze parkeerplaats toegankelijk voor mensen met rolstoel en moeten zij dan meer of minder betalen?

**gekozen onderzoeksvragen**
## Assumpties bij onderzoeksvragen
1. Ik denk dat het voor bestuurders van elektrische auto's in de stad het erg moeilijk wordt gemaakt. Ik denk dat als je meer in het centrum woont, dat je dan meer parkeergebieden hebt met oplaadpunten dan dat je verder van het centrum vandaan woont.

In de avond zal het drukker op de parkeergebieden **voor elektrische bestuurders** zijn, omdat dan iedereen zijn auto wil opladen.

### Feedback van [Laurens](https://github.com/Razpudding) op de onderzoeksvragen:
Goede vragen! "Welke pekken kan je het best je dure auto zetten als we kijken naar de criminaliteitscijfers?" is wel tricky hoor. Paar punten: 1. Misschien worden dure auto's sowieso meer gejat dus als je die bij elkaar zet... 2. Dure auto's zijn vaker tegen diefstal verzekerd dan goedkope dus vooral mensen met goedkope auto's zijn bang dat ie gestolen wordt. 3. In wijken waar dure auto's staan is de criminaliteit vaak lager door allerlei socio-economische effecten (bijv. als je rijk genoeg bent om een dure auto te rijden hoef je wss niet te stelen om aan geld voor eten te komen)

### Deelvragen bij onderzoeksvraag 1
- Is het druk in de parkeergebieden?
- Is het 's avonds drukker dan overdag in de parkeergebieden?
- Is het mogelijk om een parkeerplek te reserveren?
- Is er een maximum tijd dat je op een parkeerplek mag staan (parkeertijden)?
- Waarom zijn er niet meer elektrische oplaadpunten bij parkeerplaatsen (buiten het centrum)?
- Hoezo mogen er op zo'n parkeerterrein alleen elektrische auto's staan?
- Moeten elektrische bestuurders een hele rit rijden om hun auto te parkeren en tegelijkertijd ook op te laden?
- Hoe duur is het voor elektrische bestuurders?
- Waar is het 'ideaal' om als elektrische bestuurder te wonen? (werk/Zuid-as, centrum, inbraken, criminaliteit)

### assumpties bij deelvragen

## Data
Hier staan welke data(variabelen) uit welke datasets ik ga gebruiken en waarom.

AreaId is toch de beste unieke variabele die ik kan gebruiken voor koppeling tussen verschillende datasets

### [GEBIED](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIED/adw6-9hsg) (8310 entries=BETER)
- `AreaDesc` - Dit zijn de benamingen van de parkeergebieden. Dit heb ik nodig voor de locatie benaming. 
- `AreaId` - Dit zijn de locatie 'identificatiecodes'. Dit heb ik nodig voor het koppelen aan GPS coördinaten.
_____
### [GEO Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34) 
- `Location` - Dit zijn de longitudinale en latitudinale afstanden van de parkeergebieden. Dit heb ik nodig voor de locatieaanduiding (GEO).  
- `AreaDesc` - Dit zijn de benamingen van de parkeergebieden. Dit heb ik nodig voor de locatie benaming. 
_____
### [GEOMETRIE GEBIED](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7) (Stan)

Voor locatie van parkeergarages die je wil vinden, AreaId is dan je beste vriend. Stan heeft hiervoor code geschreven om de locatie van de parkeergebieden te krijgen.


- `areageometryastext` - [Socrata](https://dev.socrata.com/foundry/opendata.rdw.nl/nsk3-v9n7) Dit is de omschrijving van het parkeergebied mbv geometrische elementen. Dit heb ik nodig voor de locatieaanduiding.  
- `GeoDataAsText` - (RDW) Dit is de omschrijving van de geo-coördinaten van de locatie van de parkeergebieden. Maar Stan Bankras heeft een functie geschreven dat de POINT en POLYGON waardes converteert naar geojson formaat.
_____
### [SPECIFICATIES-PARKEERGEBIED](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s)
- `ChargingPointCapacity` - Dit geeft het aantal plaatsen binnen een parkeergebied aan dat is voorzien van een oplaadpunt voor elektrische voertuigen. Dit heb ik nodig om erachter te komen welke parkeergebieden de meeste hebben.  

____
Data die ik nodig heb en nog moet opzoeken in de datasets:
- Open en sluittijden parkeergebied.
- Wat kost het per uur/dag/week/maand/jaar?
- Abonnement?
- Tijdperiode reserveren?
____

## Schets
Hier komt de schets van hoe ik mijn visualisatie wil weergeven.
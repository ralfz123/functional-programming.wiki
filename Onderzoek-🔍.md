Voor het onderzoek is het verstandig en noodzakelijk om onderzoeksvragen op te stellen, zodat ik mijn vraagstuk kan uitbreiden en interessante vragen kan stellen hier naar.
___

### Onderzoeksvragen
1. Hoe is het parkeren voor elektrische auto's in de stad met betrekking tot vergelijking met avondtijden (en de misschien komende 'avondklok' #corona)? / Wat is de ideale plek in de stad om te wonen als bestuurder van een elektrische auto?

2. Welke pekken kan je het best je dure auto zetten als we kijken naar de criminaliteitscijfers?
3. Is deze parkeerplaats toegankelijk voor mensen met rolstoel en moeten zij dan meer of minder betalen?

### Feedback van [Laurens](https://github.com/Razpudding) op de onderzoeksvragen:
Goede vragen! "Welke pekken kan je het best je dure auto zetten als we kijken naar de criminaliteitscijfers?" is wel tricky hoor. Paar punten: 1. Misschien worden dure auto's sowieso meer gejat dus als je die bij elkaar zet... 2. Dure auto's zijn vaker tegen diefstal verzekerd dan goedkope dus vooral mensen met goedkope auto's zijn bang dat ie gestolen wordt. 3. In wijken waar dure auto's staan is de criminaliteit vaak lager door allerlei socio-economische effecten (bijv. als je rijk genoeg bent om een dure auto te rijden hoef je wss niet te stelen om aan geld voor eten te komen)

### Deelvragen bij onderzoeksvraag 1
- Is het druk?
- Is het 's avonds drukker dan overdag?
- Kan je een parkeerplek reserveren?
- Is er een maximum tijd dat je op een parkeerplek mag staan (parkeertijden)?
- Waarom zijn er niet meer elektrische oplaadpunten bij parkeerplaatsen (buiten het centrum)?
- Hoezo mogen er op zo'n parkeerterrein alleen elektrische auto's staan?
- Moeten elektrische bestuurders een hele rit rijden om hun auto te parkeren en tegelijkertijd ook op te laden?
- Hoe duur is het voor elektrische bestuurders?
- Waar is het 'ideaal' om als elektrische bestuurder te wonen? (werk/Zuid-as, centrum, inbraken, criminaliteit)


## Data
Hier staan welke data(variabelen) uit welke datasets ik ga gebruiken en waarom.
### [GEBIED](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIED/adw6-9hsg/data) (8310 entries=BETER)
- `AreaDesc` - Dit zijn de benamingen van de parkeergebieden. Dit heb ik nodig voor de locatie benaming. 
- `AreaId` - Dit zijn de locatie 'identificatiecodes'. Dit heb ik nodig voor het koppelen aan GPS coördinaten.
_____
### [GEO Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34) 
- `Location` - Dit zijn de longitudinale en latitudinale afstanden van de parkeergebieden. Dit heb ik nodig voor de locatieaanduiding (GEO).  
- `AreaDesc` - Dit zijn de benamingen van de parkeergebieden. Dit heb ik nodig voor de locatie benaming. 
_____
### [GEOMETRIE GEBIED](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7)

Voor locatie van parkeergarages die je wilt linken via areaid kun je deze gebruiken


- `areageometryastext` - Dit is de omschrijving van het parkeergebied mbv geometrische elementen. Dit heb ik nodig voor de locatieaanduiding.  
_____
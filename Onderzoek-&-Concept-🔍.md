Ik heb met mijn Support Group een mindmap gemaakt om erachter te komen wat er bij het thema 'Auto in de stad' komt kijken.  
<img src="img/mindmap-1.jpg" alt="mindmap-1" width="1000px">
<br />
Verder hebben we ook een mindmap gemaakt over welke stakeholders er zijn.  

<img src="img/mindmap-2.jpg" alt="mindmap-2" width="600px">

[_Bron Mindmap_](https://miro.com/app/board/o9J_khFm3KE=/)


## Onderzoeksvragen
1. Wat is de ideale plek in de stad om te wonen als bestuurder van een elektrische auto? 

2. Welke plekken kan je het best je dure auto zetten als we kijken naar de criminaliteitscijfers?

3. Is deze parkeerplaats toegankelijk voor mensen met rolstoel en moeten zij dan meer of minder betalen?

### Keuze onderzoeksvraag
_Wat is de ideale plek in de stad om te wonen als bestuurder van een elektrische auto?_  
of
**_Waar en wanneer kun je het best je auto laden?_**

Ik ben er zeker van dat mijn keuze uitgaat naar onderzoeksvraag nummer 1. Waarom? Omdat ik de ontwikkeling van elektrische auto's erg interessant vindt en ik zie dat het best lastig is om elektrische auto's in de samenleving te wrijven. Hoewel deze auto's alleen maar beter zijn voor het milieu omdat ze geen emissiegassen vrijlaten, worden er toch nog steeds niet veel elektrische auto's verkocht. Daarbij vind ik het ook erg interessant hoe de samenleving en gemeentes omgaan met 'ruimte maken' voor de elektrische bestuurders. Is er wel plek voor elektrische bestuurders en kunnen zij dan wel hun auto opladen in zo'n drukke stad en waar dan? Je merkt dat dit onderwerp veel vragen bij mij oplevert. Daarom weet ik dat dit een goede keuze is om mee door te gaan.

### Mijn assumpties bij de onderzoeksvraag
Ik denk dat het voor bestuurders van elektrische auto's in de stad het erg moeilijk wordt gemaakt. Ik denk als je meer in het centrum woont, dat je dan meer parkeergebieden hebt met oplaadpunten dan dat je verder van het centrum vandaan woont.

___
## Deelvragen bij onderzoeksvraag 1
1. Wanneer is het druk in de parkeergebieden (op parkeerterreinen/in parkeergarages)?
    _Mijn assumptie is dat het erg druk kan zijn, vooral op feestdagen en weekenden._
2. Is het 's avonds drukker dan overdag in de parkeergebieden?  
    _Mijn assumptie is dat er een bepaald balans qua drukte is tussen overdag en 's avonds. Overdag werken er mensen (nu vooral thuis #corona) en 's avonds zijn de meeste mensen thuis._
3. Is het mogelijk om een parkeerplek te reserveren?  
    _Mijn assumptie is dat er abonnementen bestaan op parkeergebieden en dat je daardoor wel voorrang hebt om ergens te parkeren._
4. Is er een maximum tijd dat je op een parkeerplek mag staan (parkeertijden i.v.m. auto opgeladen)?  
    _Mijn assumptie is dat je oneindig lang in een parkeergebied mag staan, maar dat er wel openings- en sluitingstijden zijn van een parkeergebied._
5. Waarom zijn er niet meerdere elektrische oplaadpunten bij parkeerplaatsen (buiten het centrum)?  
    _Mijn assumptie is dat er daar te weinig animo voor is (omdat nog niet veel mensen een elektrische auto hebben)._
6. Hoezo mogen er op zo'n parkeerterrein alleen elektrische auto's staan?  
    _Mijn assumptie is dat er parkeergebieden bestaan die alleen bestemd zijn voor elektrische auto's._
7. Hoe duur is het voor elektrische auto's om te parkeren?  
    _Mijn assumptie is dat het even duur parkeren is voor zowel elektrische auto's als voor normale auto's. Dit ligt er trouwens wel aan waar je parkeert._
_____

## Data
Hier staan welke data(variabelen) uit welke datasets ik ga gebruiken en waarom.

`AreaId` is de meest voorkomende variabele in de datasets, dus ik zie deze variabele als primary key om te gebruiken als koppeling van de datasets die ik ga gebruiken.

### [GEBIED](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIED/adw6-9hsg) (8310 entries=BETER)
- `AreaDesc` - Dit zijn de benamingen van de parkeergebieden. Dit heb ik nodig voor de locatie benaming. 
- `AreaId` - Dit zijn de locatie 'identificatiecodes'. Dit heb ik nodig voor het koppelen aan GPS-coördinaten.
_____
### [GEO Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34) 
- `Location` - Dit zijn de longitudinale en latitudinale afstanden van de parkeergebieden. Dit heb ik nodig voor de locatieaanduiding (GEO).  
- `AreaDesc` - Dit zijn de benamingen van de parkeergebieden. Dit heb ik nodig voor de locatie benaming. 
_____
### [GEOMETRIE GEBIED](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7) ([Stan](https://github.com/StanBankras/functional-programming))

Voor locatie van parkeergarages die je wil vinden, AreaId is dan je beste vriend.


- `areageometryastext` - [Socrata](https://dev.socrata.com/foundry/opendata.rdw.nl/nsk3-v9n7) Dit is de omschrijving van het parkeergebied m.b.v. geometrische elementen. Dit heb ik nodig voor de locatieaanduiding.  
- `GeoDataAsText` - (RDW) Dit is de omschrijving van de geo-coördinaten van de locatie van de parkeergebieden. Maar [Stan Bankras](https://github.com/StanBankras/functional-programming) heeft een functie geschreven dat de POINT en POLYGON waardes converteert naar geojson formaat.
_____
### [SPECIFICATIES-PARKEERGEBIED](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s)
- `ChargingPointCapacity` - Dit geeft het aantal plaatsen binnen een parkeergebied aan dat is voorzien van een oplaadpunt voor elektrische voertuigen. Dit heb ik nodig om erachter te komen welke parkeergebieden de meeste hebben.  

____
#### Oplaadpalen.nl Data
De data van Oplaadpalen.nl heb ik getracked, 12 keer per dag, 1 keer per uur, vanaf 08:00uur tot en met 20:00u. Op die manier kan ik erachter komen of er een patroon zit in de beschikbaarheid van laadpalen tussen dag en avond.
Deze data weergeeft het aantal laadpalen op een parkeergebied **dat nog beschikbaar/vrij is** (=`available`) en hoeveel er **aan het laden zijn** (=`charging`). De waardes van die twee variabelen opgeteld samen zijn het totale aantal laadpalen per parkeergebied.

_Data die ik nodig heb en nog moet opzoeken in de datasets:_
- Inwoners aantal.
- Open en sluittijden parkeergebied.

_Datasets die misschien nog handig zijn:_
* [PARKEERADRES](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKEERADRES/ygq4-hh5q/data)

_Interessante datavariabelen:_
- Wat kost het per uur/dag/week/maand/jaar?
- Abonnement?
- Tijdperiode reserveren?
____

## Schetsen/ideeën
#### Schets 1
Dit is een eerste schets van hoe ik het ongeveer wil hebben. Het is een soort kaart van Amsterdam met daarin allerlei interactieve datavisualisaties. Misschien komen er ook nog [Symbol Maps](https://academy.datawrapper.de/article/114-how-to-create-a-symbol-map-in-datawrapper) in, zodat je bepaalde verhoudingen ziet van laadpalen in de stad.

<img src="img/sketch_v1.jpg" width="400px">

#### Schets 2
##### Bubble plot map
Interessant om te zien waar alle laadpalen zich bevinden.  

<img src="img/sketch_v2.jpg" width="400px">


#### Schets/idee 3
##### Isoline map
Interessant om te zien welke regio's/gebieden laadpalen bevatten. Zo kun je de _dichtheid_ van de regio's bepalen.
<img src="img/sketch_v4.jpg" width="400px">


[_Bron idee_](https://legacy.lib.utexas.edu/maps/europe/netherlands_pop_1970.jpg)

### Visualisatie vormen:
- Map
- Bubble plot (gaat mijn voorkeur zeer erg naar uit)

### Bronnen waar ik wat aan kan hebben:
- https://bl.ocks.org/
- https://www.d3indepth.com/
- https://www.d3-graph-gallery.com/index.html
- https://datavizproject.com/
- https://datavizcatalogue.com/

<!-- ### Feedback van [Laurens](https://github.com/Razpudding) op de onderzoeksvragen:
Goede vragen! "Welke pekken kan je het best je dure auto zetten als we kijken naar de criminaliteitscijfers?" is wel tricky hoor. Paar punten: 1. Misschien worden dure auto's sowieso meer gejat dus als je die bij elkaar zet... 2. Dure auto's zijn vaker tegen diefstal verzekerd dan goedkope dus vooral mensen met goedkope auto's zijn bang dat ie gestolen wordt. 3. In wijken waar dure auto's staan is de criminaliteit vaak lager door allerlei socio-economische effecten (bijv. als je rijk genoeg bent om een dure auto te rijden hoef je wss niet te stelen om aan geld voor eten te komen) -->




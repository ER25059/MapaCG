# GIS analiza obnovljivih izvora energije i punjača za električna vozila u Crnoj Gori

Grupni projekat iz predmeta **GIS**, Fakultet za informacione sisteme i tehnologije (FIST), novembar 2026.

**Autori:** Emil Rizvanović (25/059) i Luka Tomašević (25/061)

Projekat pomoću GIS-a pokazuje gdje se u Crnoj Gori nalaze punjači za električna vozila, koji djelovi zemlje i glavnih puteva nemaju punjač u blizini i gdje postoji potencijal za obnovljive izvore energije (sunce, vjetar, voda). Na kraju predlaže 10 lokacija za solarne punjače i procjenjuje koliko bi struje proizvodili.

## Glavni rezultati

| Rezultat | Vrijednost |
| --- | --- |
| Lokacije punjača (OpenStreetMap + Open Charge Map) | 46 |
| Teritorija na manje od 10 km od punjača | 35,8% |
| Glavni putevi bez punjača u krugu od 10 km | 496 km (43%) |
| Opštine bez punjača | 7 od 25 |
| Teritorija visoko pogodna za solarne elektrane | 1.382 km² (10,1%) |
| Teritorija visoko pogodna za vjetroelektrane | 3.683 km² (26,8%) |
| Dionice rijeka sa padom ≥ 15 m/km | 195 od 787 |
| Proizvodnja 10 predloženih solarnih punjača (20 kWp) | oko 277 MWh godišnje |

## Analize

1. **Pokrivenost punjačima:** Buffer od 10 km oko punjača, Difference za puteve van zone, Spatial join za broj punjača po opštini.
2. **Postojeće elektrane:** solarne, vjetro, hidro i fosilne elektrane iz OpenStreetMap-a, i broj elektrana na obnovljive izvore po opštini.
3. **Solarna pogodnost (weighted overlay):** 0,45 × sunčevo zračenje + 0,20 × nagib + 0,20 × ekspozicija + 0,15 × blizina puta. Isključena su zaštićena područja i nagib veći od 15°.
4. **Vjetro pogodnost:** 0,60 × gustina snage vjetra + 0,20 × nagib + 0,20 × blizina puta. Isključena su zaštićena područja i nagib veći od 25°.
5. **Hidro potencijal:** pad rijeka u m/km iz modela terena, po dionicama od oko 2 km.
6. **Predlog solarnih punjača:** najpogodnije lokacije uz puteve bez punjača, međusobno udaljene najmanje 20 km, sa procjenom proizvodnje iz PVGIS-a.

## Struktura repozitorijuma

```
├── Dokumentacija.pdf                  # kompletna dokumentacija projekta
├── punjaci_cg.qgz                     # QGIS projekat
├── punjaci_cg.gpkg                    # svi vektorski slojevi (GeoPackage)
├── rasteri/
│   ├── solar_pogodnost.tif            # solarna pogodnost 0–100, mreža 100 m
│   └── vjetar_pogodnost.tif           # vjetro pogodnost 0–100, mreža 100 m
├── web_portal/index.html              # Mini Web GIS portal (QGIS2Web, Leaflet)
├── web_mapa_najblizi_punjac.html      # Leaflet mapa: klik prikazuje najbliži punjač
└── skripte/
    ├── analiza_punjaca.py             # analiza pokrivenosti punjačima
    └── energija.py                    # analiza obnovljivih izvora energije
```

Slojevi u `punjaci_cg.gpkg`: `punjaci`, `putevi`, `putevi_bez_punjaca`, `zona_10km`, `opstine_punjaci`, `elektrane_postojece`, `zasticena_podrucja`, `hidro_potencijal`, `predlog_solarni_punjaci`.

## Kako pokrenuti

**QGIS projekat:** otvorite `punjaci_cg.qgz` u QGIS-u 3.x. Fajl `punjaci_cg.gpkg` i folder `rasteri` moraju biti u istom folderu kao projekat.

**Web mape:** otvorite `web_portal/index.html` ili `web_mapa_najblizi_punjac.html` u browseru. Za pozadinsku kartu potreban je internet.

**Ponovno pokretanje analize:**
1. Skripte očekuju folder `Documents/GIS_punjaci` u korisničkom folderu. Ako radite na drugom mjestu, promijenite promjenljivu `OUT` na početku skripte.
2. U QGIS-u otvorite **Plugins → Python Console** i pokrenite:
   ```python
   exec(open(r'C:\Users\<korisnik>\Documents\GIS_punjaci\analiza_punjaca.py', encoding='utf-8').read())
   exec(open(r'C:\Users\<korisnik>\Documents\GIS_punjaci\energija.py', encoding='utf-8').read())
   ```
3. Skripte same preuzimaju podatke, ako već nisu preuzeti, i rade analizu. Na kraju snimaju slojeve, projekat i karte.

## Izvori podataka

| Izvor | Šta je korišćeno | Licenca |
| --- | --- | --- |
| [OpenStreetMap](https://www.openstreetmap.org) (Overpass API) | punjači, putevi, opštine, postojeće elektrane | ODbL 1.0 |
| [Open Charge Map](https://openchargemap.org) | dodatni punjači | CC BY 4.0 |
| [Geofabrik](https://download.geofabrik.de/europe/montenegro.html) (OSM izvod) | rijeke, zaštićena područja | ODbL 1.0 |
| [Copernicus DEM GLO-90](https://registry.opendata.aws/copernicus-dem/) | model terena: nagib, ekspozicija, pad rijeka | Copernicus DEM licenca |
| [Global Solar Atlas 2.0](https://globalsolaratlas.info) | sunčevo zračenje (GHI) | CC BY 4.0 |
| [Global Wind Atlas](https://globalwindatlas.info) | gustina snage vjetra na 100 m | CC BY 4.0 |
| [PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/en/) (EU JRC) | proizvodnja solarnih panela | slobodno uz navođenje izvora |
| Esri World Street Map | pozadinska karta | © Esri |

© OpenStreetMap contributors · © Solargis / World Bank · Copernicus DEM © DLR e.V. 2010–2014 i © Airbus Defence and Space GmbH 2014–2018, Copernicus program

## Alati

QGIS 3.44 · PyQGIS · GDAL · QGIS2Web · Leaflet.js 1.9.4

## Ograničenja

- OpenStreetMap i Open Charge Map ne sadrže baš sve punjače, pa su stvarne praznine u mreži vjerovatno manje.
- Podaci Global Solar Atlas-a za Crnu Goru pokrivaju period do 2018.
- Model terena od 90 m daje grub nagib u kanjonima.
- Analize vjetra i vode pokazuju tehnički potencijal, bez ekonomske i ekološke procjene.

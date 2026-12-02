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
7. **Kategorije punjača:** AC spori (do 22 kW), DC brzi (50–150 kW), HPC ultrabrzi (150+ kW) i nepoznata snaga, iz OSM tagova i Open Charge Map-a; dostupnost javni / privatni (hotel, restoran). Posebno se računa pokrivenost magistrala brzim tranzitnim punjačima: samo 7,2% teritorije je do 10 km od brzog punjača, a M-6 nema nijedan na 126 km.
8. **Realističnije rutiranje:** nagib iz Copernicus DEM-a usporava vožnju i troši energiju (uspon/pad u oba smjera), ljeti je brzina na primorju i tranzitnim pravcima podijeljena sa 1,4, a mrežne izohrone 10/15/20 min zamjenjuju prosti bafer (posebno za sve i za brze punjače).
9. **Izvodljivost:** blizina elektro mreže (dalekovodi i trafostanice iz OSM) je novi kriterijum solarne pogodnosti, a izbor 10 lokacija favorizuje blizinu pumpi, restorana, kafića, marketa i odmorišta. U QGIS panelu tab „Investicija“ daje bateriju i povrat investicije za 20 kWp + 50 kW DC punjač.
10. **Objedinjeni sistem – vrijeme vožnje do punjača:** klik na bilo koji put (u QGIS-u i na web sajtu) daje minute i kilometre do najbližeg punjača kroz mrežu puteva, uz ograničenja brzine iz OSM-a ili zakonska po klasi puta. Isti klik prikazuje solarnu i vjetro pogodnost, GHI, visinu, zaštićena područja, najbližu elektranu i rijeku, podatke o opštini i zaključak da li je mjesto kandidat za novi solarni punjač. Sa 46 postojećih punjača 48,5% mreže je dalje od 20 min do punjača; sa 10 predloženih solarnih punjača 39,7%.

## Struktura repozitorijuma

```
├── Dokumentacija.pdf                  # kompletna dokumentacija projekta
├── punjaci_cg.qgz                     # QGIS projekat
├── punjaci_cg.gpkg                    # svi vektorski slojevi (GeoPackage)
├── rasteri/
│   ├── solar_pogodnost.tif            # solarna pogodnost 0–100, mreža 100 m
│   └── vjetar_pogodnost.tif           # vjetro pogodnost 0–100, mreža 100 m
├── alat_lokacija.py                   # QGIS panel „Analiza lokacije“ (klik na put, domet, investicija)
├── integracija/                       # graf puteva (8 scenarija) i rasteri za alat u QGIS-u
├── web_integrisana/index.html         # objedinjeni web sajt (klik na put → vrijeme do punjača)
├── web_portal/index.html              # Mini Web GIS portal (QGIS2Web, Leaflet)
└── skripte/
    ├── analiza_punjaca.py             # 1. punjači, kategorije snage, dostupnost, magistrale
    ├── energija.py                    # 2. obnovljivi izvori, elektro mreža, POI, predlog lokacija
    ├── ekonomija.py                   #    baterija i povrat investicije (koriste 2. i alat)
    ├── izvoz_integracija.py           # 3. izvoz mreže puteva i slojeva
    ├── mreza_dijkstra.py              # 4. graf, nagib iz DEM-a, sezona, Dijkstra (8 scenarija)
    ├── vrijeme_izvoz.py               # 5. vrijeme do punjača i mrežne izohrone
    └── ugradnja_qgis.py               # 6. objedinjavanje QGIS projekta i pokretanje alata
```

Slojevi u `punjaci_cg.gpkg`: `punjaci`, `putevi`, `putevi_bez_punjaca`, `zona_10km`, `opstine_punjaci`, `elektrane_postojece`, `zasticena_podrucja`, `hidro_potencijal`, `predlog_solarni_punjaci`, `vrijeme_do_punjaca`, `izohrone`, `magistrale_brzi`, `zona_10km_brzi`, `putevi_bez_brzih`, `elektro_mreza`, `trafostanice`, `poi_sadrzaji`.

## Kako pokrenuti

**QGIS projekat:** otvorite `punjaci_cg.qgz` u QGIS-u 3.x. Fajl `punjaci_cg.gpkg` i folderi `rasteri` i `integracija` moraju biti u istom folderu kao projekat. Ako QGIS pita za makroe, izaberite „Enable macros“ i panel „Analiza lokacije“ se otvara sam. Inače u Python konzoli pokrenite `alat_lokacija.py` (Run Script) i kliknite na put.

**Web sajt:** otvorite `web_integrisana/index.html` u browseru i kliknite na put. Za pozadinsku kartu potreban je internet. `web_portal/index.html` je jednostavniji QGIS2Web portal.

**Ponovno pokretanje analize:** skripte same nalaze folder projekta (nema fiksnih putanja). U QGIS-u otvorite **Plugins → Python Console**, otvorite skriptu u editoru konzole i kliknite **Run Script**, redom:
`analiza_punjaca.py` → `energija.py` → `izvoz_integracija.py` → `mreza_dijkstra.py` → `vrijeme_izvoz.py` → `ugradnja_qgis.py`.
Za Open Charge Map je potreban besplatan API ključ (promjenljiva okruženja `OCM_API_KEY` ili fajl `izvorni_podaci/ocm_kljuc.txt`, koji se ne objavljuje). Ako Overpass, Open Charge Map ili PVGIS nisu dostupni, skripte koriste ranije sačuvane podatke.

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

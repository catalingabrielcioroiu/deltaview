# DeltaView: notebook-urile și fișierele proiectului

**Pe scurt.** DeltaView urmărește zilnic, din satelit, clorofila-a și turbiditatea apei pe coasta românească (Sulina – Vama Veche) și le verifică cu probe de laborator și cu balizele EUXINUS. Proiect ROSPIN, echipa Andromeda.

Acest depozit conține **codul**: notebook-urile, pe etape, și scripturile din `unelte/`. **Datele nu sunt incluse** (`date/` are ~7,5 GB). Mai jos scrie de unde se obțin și ce produce fiecare notebook.

Pagina web a proiectului (hărțile zilnice, validarea, campaniile, furtuna din 2020, balizele de coastă) e făcută din exportul din `11_interfata_web/`.

Ultima actualizare: 8.12.2026.

---

## 1. Cum începi

1. **Mediul Python.** Conda, mediul `cubeenv`, Python 3.11: `xarray`, `zarr`, `dask`, `pandas`, `numpy`, `scipy`, `matplotlib`, `pillow`, `geopandas`, `shapely`, `pyproj`, `fsspec`, `requests`, `copernicusmarine`, `earthaccess`, `pystac-client`, `planetary-computer`, `odc-stac`. Pentru `11_interfata_web`: `nbformat`, `nbconvert`.
2. **Folderul.** Notebook-urile și scripturile caută proiectul în `~/Desktop/coasta_ro_2024/deltaview/` (variabila `LUCRU`, `DATE` sau `B` din prima celulă de cod, construită cu `Path.home()`). Clonează depozitul acolo sau schimbă calea în prima celulă. `DeltaView_v2` merge și în Colab, cu proiectul pe Google Drive.
3. **Conturile (gratuite).** Niciun notebook nu conține parole. Se citesc din Colab Secrets, din variabilele de mediu sau se cer la rulare (`getpass`):
   - **Copernicus Marine:** o singură dată, în terminal, `copernicusmarine login`;
   - **Copernicus Data Space (CDSE):** `CDSE_USERNAME`, `CDSE_PASSWORD`;
   - **NASA Earthdata:** `EARTHDATA_USERNAME`, `EARTHDATA_PASSWORD`.
4. **Datele.** Arhiva zilnică se reface cu `unelte/arhiva_cmems.py` (descarcă din Copernicus Marine, lună cu lună, ~ore). Probele de teren se cer separat (secțiunea 6).

**Nu pune pe GitHub:** `date/`, `tmp/`, `web_export/`, `_de_sters/`, `unelte/acolite/`, `unelte/polymer*`, fișierele `.env` și `credentials.txt`. Sunt toate în `.gitignore`.

---

## 2. Notebook-urile, pe etape

Fiecare notebook începe cu o fișă „Pe scurt”: ce face, intrări, ieșiri, rezultatul și ce trebuie știut. Celulele se rulează în ordine, cu Shift+Enter.

| Folder | Notebook | Ce face |
|---|---|---|
| `00_probe_teren/` | `DeltaView_probe_teren.ipynb` | **Referința de laborator:** tabelul unic cu cele 100 de probe (GEM 2021 cu `Chla` Lorenzen, GEM 2022, ASTRA 2025, EMODnet) și steagurile de calitate. Aici intră datele noi (INCDM, campanii noi), din `date/probe_noi/`. Toate notebook-urile de validare citesc tabelul de aici |
| `01_procesare_satelit/` | `DeltaView_v1_test_sateliti.ipynb` | Primul test al sateliților (Sentinel-2, Landsat, Sentinel-3, MODIS) |
| | `DeltaView_v2.ipynb` | Lanțul principal: setări, conexiuni, grila comună de 300 m, ESA, NASA, POLYMER, ACOLITE (Etapa 1). Merge local și în Colab. Alte notebook-uri și `unelte/ruleaza_test_br.py` îi citesc celulele 0–8 |
| `02_validare_GEM/` | `DeltaView_validare.ipynb` | Etapa 2: hărțile din zilele GEM 2021–2022 și perechile cu laboratorul |
| `03_ASTRA_Copernicus/` | `DeltaView_SeaDataNet_CMEMS.ipynb` | Etapa 3: ASTRA 2025 din SeaDataNet și produsul regional Copernicus |
| `04_balize_EUXINUS/` | `DeltaView_balize.ipynb` | Etapa 4: balizele de larg, controlul de calitate al fluorescenței, corecția cu turbiditate și salinitate |
| `05_06_EMODnet_corectie_coasta/` | `DeltaView_corectie_coasta.ipynb` | Etapa 6: testul corecției de coastă (niciuna nu ajută). Etapa 5 (EMODnet) nu are notebook propriu |
| `07_POLYMER_raport_regional/` | `DeltaView_test_raport_benzi.ipynb` | Etapa 7: POLYMER/ESA + formula regională de raport de benzi (scenele se fac în terminal cu `unelte/ruleaza_test_br.py`) |
| `08_arhiva_turbiditate/` | `DeltaView_arhiva.ipynb` | Arhiva zilnică de clorofilă și transparență, 2016–azi |
| | `DeltaView_turbiditate.ipynb` | Turbiditatea și materia în suspensie din arhivă, comparate cu balizele, EMODnet și ASTRA |
| | `DeltaView_test_compozit.ipynb` | Testul compozitelor pe 3/5 zile și al filtrelor (rezultat: nu ajută) |
| `09_harti_ROSPIN/` | `DeltaView_harti_proba.ipynb` | Hărțile de probă: ultima zi senină, ultima valoare pe 7 zile, mediana verii, indicatorul D5 |
| | `DeltaView_saptamana2.ipynb` | Actualizarea zilnică (NRT + MY), harta ROSPIN, programarea zilnică |
| | `DeltaView_calibrare_teren.ipynb` | Calibrarea hărților pe probele de teren (un singur factor, testat pe surse lăsate deoparte) |
| | `DeltaView_harta_teren.ipynb` | Harta satelitului din ziua probelor, cu probele deasupra |
| `10_sentinel2/` | `DeltaView_sentinel2.ipynb` | Sentinel-2 la 100 m (Copernicus HR): validare pe teren și comparație cu OLCI |
| `11_interfata_web/` | `DeltaView_export_web.ipynb` | Exportul pentru pagina web: ultimele 7 zile, compozitul, zilele campaniilor GEM 2021, GEM 2022, ASTRA 2025 (cu verificarea probelor), furtuna din 6–8.02.2020, balizele |

Notebook-urile din etapele 2 și 3 au nevoie de conturile CDSE și Earthdata (rulează întâi celulele 0–8 din `DeltaView_v2`), de aceea sunt salvate nerulate.

---

## 3. Scripturile din `unelte/`

| Fișier | Ce face |
|---|---|
| `arhiva_cmems.py` | Umple arhiva zilnică din Copernicus Marine, lună cu lună, fără fișiere brute. Se poate opri și reporni. Completează și variabilele noi (`tur`, `spm`) pe zilele existente |
| `actualizare_zilnica.py` | Actualizarea zilnică: zilele definitive noi (MY), înlocuirea zilelor provizorii (NRT), zilele cele mai noi din NRT, harta ROSPIN. Un singur proces odată (`date/jurnale/actualizare.lock`) |
| `harta_rospin.py` | Harta ROSPIN: ultima valoare fără nori din ultimele 7 zile, pentru clorofilă și turbiditate, cu factorii din `date/validare/calibrare_teren.json` |
| `corectie_campanii.py` | ACOLITE și POLYMER pe zilele campaniilor GEM |
| `test_raport_benzi.py`, `ruleaza_test_br.py` | Raportul de benzi 490/560 din ESA și POLYMER (Etapa 7) |

**Programarea zilnică:** temporizatorul `systemd` al utilizatorului `deltaview-actualizare.timer` rulează `actualizare_zilnica.py` la 12:00. Ca să meargă și fără utilizator logat: `loginctl enable-linger $USER`. Oprirea: `systemctl --user disable --now deltaview-actualizare.timer`.

**ACOLITE și POLYMER** nu sunt în depozit (cod extern, ~2 GB cu tabelele). Se instalează după instrucțiunile lor, în `unelte/acolite/` și `unelte/polymer/`.

---

## 4. Convenții comune

| Ce | Valoare |
|---|---|
| Zona de lucru | 28,4–31,5°E, 43,6–45,4°N (Sulina – Vama Veche plus larg) |
| Grila | ~300 m, lat/lon (WGS84, EPSG:4326); arhiva are 667 × 826 pixeli |
| Masca de mare | `config/mare.geojson`: oceanul Natural Earth 10 m, fără lagunele Razim–Sinoe și lacurile de pe litoral |
| Timp | UTC, cu excepția datelor balizelor de coastă (ora din rapoartele EUXINUS, neconfirmată) |
| Unități | clorofilă în mg/m³ (= µg/L); turbiditate în FNU/NTU; materie în suspensie în mg/L; Kd490 în m⁻¹; temperatură în °C; salinitate în PSU |
| Perechi satelit – probă | mediana pe 3 × 3 pixeli în jurul stației, în aceeași zi, cu cel puțin 3 pixeli fără nori (unele notebook-uri mai vechi cer 5 și acceptă ±1 zi; scrie în fișa lor) |
| Statistici | raport = 10^(media log10(sat/lab)), ×1 = perfect; eroare tipică = 10^RMSE_log; `r_log` = corelația în log10; RMSE și R² liniare doar unde scrie |

### Numele algoritmilor din coloane

| Coloană | Ce e |
|---|---|
| `chl_cmems` | Produsul regional Copernicus Marine pentru Marea Neagră, OLCI 300 m (folosit pe hartă) |
| `chl_oc4me` | ESA OLCI L2 WFR, formula globală OC4Me |
| `chl_nn` | ESA OLCI L2 WFR, rețeaua neuronală C2RCC |
| `chl_nasa` | NASA l2gen pe OLCI, formula OCx/OCI |
| `chl_polymer` | Corecția POLYMER + formula ei globală |
| `chl_acolite_oc2`, `_oc3`, `_gons` | ACOLITE pe Sentinel-2 |
| `x_esa`, `x_poly`, `chl_br_esa`, `chl_br_poly` | Raportul de benzi log10(R490/R560) și clorofila din el cu formula regională Zibordi et al. (2015) |
| `chl_lab`, `chl_insitu` | Clorofila de laborator (referința) |

---

## 5. Rezultatele principale (pe scurt)

Detaliile, cu metodele și bibliografia, sunt în documentul „DeltaView — jurnal de cercetare” și pe pagina web.

- **Produsul regional Copernicus față de laborator, aceeași zi:** în limita unui factor de ~1,3 la GEM 2022 și EMODnet. GEM 2021 iese de ~2,7 ori peste laborator; cauza e încă investigată.
- **Algoritmii globali** (OC4Me, POLYMER global) dau de 2,5–3 ori prea mult în Marea Neagră. Formula regională repară asta, indiferent de corecția atmosferică.
- **Corecțiile de coastă și compozitele** nu micșorează eroarea. Hărțile rămân zilnice, iar clorofila nu e calibrată (factor 1). Turbiditatea are factorul ×1,067.
- **Turbiditatea** față de EMODnet: ×0,94, eroare tipică ×1,6, r 0,76 (17 probe). Peste ~5 FNU nu e încă verificată.
- **Balizele de coastă CB01–CB03 (2024):** clorofila din fluorescență, după controlul de calitate, are în medie același nivel ca satelitul la CB02 și CB03 (×0,93 și ×0,97), dar nu și aceleași variații de la o zi la alta (R² sub 0,05 pe scară log). Turbiditatea și salinitatea lor nu sunt utilizabile (senzori murdăriți sau decalibrați).

---

## 6. Datele (`date/`, nu sunt în depozit)

### Surse

| Ce | De unde |
|---|---|
| Arhiva satelit | Copernicus Marine, `OCEANCOLOUR_BLK_BGC_L3_MY_009_153` și `..._NRT_009_151` (OLCI 300 m), cu `unelte/arhiva_cmems.py` |
| Probe GEM 2021, 2022 | Laboratorul GeoEcoMar (fișierele Excel `Hydrohemistry_GEM`) |
| Probe ASTRA 2025 | SeaDataNet, comanda 78767 (se citează SeaDataNet) |
| Probe EMODnet | EMODnet Chemistry, Eutrophication Black Sea 2025 (unrestricted) |
| Balize de larg | Copernicus Marine In Situ, `INSITU_BLK_PHYBGCWAV_DISCRETE_MYNRT_013_034` (index public) |
| Balize de coastă CB01–CB03 | Rapoartele EUXINUS (`.xls`, la 15 minute) |
| Natural Earth | Uscatul și oceanul la 10 m |

### Fișierele, așa cum stau acum

| Unde | Ce conține | Produs de |
|---|---|---|
| `satelit/arhiva_cmems_olci300.zarr` | **Arhiva zilnică** din 26.04.2016: `chl`, `kd490`, `tur`, `spm`, `mare` (masca), `sursa` (1 = definitiv MY, 2 = provizoriu NRT). Se actualizează zilnic | `arhiva_cmems.py`, `actualizare_zilnica.py` |
| `insitu_suprafata_GEM_2021_2022.csv` | Probele GEM: `chl_insitu` (2021: Lorenzen; 2022: CHL-a), `chl_tricromatic` (doar 2021, **greșit**, nu se folosește), temperatură, salinitate | din Excel |
| `insitu_suprafata_SeaDataNet.csv` | ASTRA 2025: clorofilă spectrofotometrică, fluorescență, turbiditate, Secchi | `03_ASTRA` |
| `insitu_suprafata_EMODnet.csv` | 55 de probe EMODnet ≤ 3 m, din 2016 | Etapa 5 (fără notebook) |
| `corectie_coasta_tabel_antrenare.csv` | **Tabelul de referință:** 100 de probe cu `chl_lab`, `chl_cmems`, salinitate, distanțe, steaguri de calitate, `metoda_lab` | `00_probe_teren` |
| `probe_noi/` | Aici se pun probele noi (CSV cu `sursa`, `statie`, `data_ora`, `lat`, `lon`, `chl_lab`, `metoda_lab`) | — |
| `matchup_*.csv`, `validare_*.csv`, `test_raport_benzi_*` | Perechile satelit – laborator și statisticile Etapelor 2, 3, 5 și 7. **Atenție:** cele făcute înainte de 4.12.2026 au GEM 2021 cu valorile tricromatice | etapele 2–7 |
| `validare/` | Turbiditatea, testul compozitelor, calibrarea (`calibrare_teren.json`: clorofilă factor 1, turbiditate 1,067), perechile din aceeași zi, Sentinel-2 HR | `08`, `09`, `10` |
| `balize_*.csv`, `cmems_chl_la_balize.csv`, `matchup_balize_CMEMS.csv` | Balizele de larg: serii orare și zilnice, controlul de calitate, corecția fluorescenței. `balize_chl_corectat.csv` e ancorat pe satelit: bun pentru antrenarea modelului de prognoză, **nu** pentru validarea satelitului | `04_balize` |
| `balize_coasta.csv` | Pozițiile balizelor de coastă CB01–CB03 (din GPS-ul balizelor, 03.12.2026) | manual |
| `balize_CB/` | Balizele de coastă, mai–decembrie 2024, după controlul de calitate: valorile zilnice și perechile cu satelitul. Fișierele complete (`balize_CB_2024_15min_qc.csv`, `..._zilnic_qc.csv`, `..._vs_satelit.csv`, `..._clorofila_RMSE_R2.csv`) se pun tot aici | analiza din 4–5.12.2026 |
| `insitu_cmems/` | NetCDF Copernicus In Situ, pe tip de platformă (`MO` = balize, `CT` = CTD, `BO` = butelii, `PF` = Argo, `GL` = glider) | brut |
| `seadatanet/`, `emodnet/`, `ne_10m_land.zip` | Descărcările originale | brut |
| `zilnic/` | Hărțile zilelor GEM și ASTRA pe grila de 300 m (`sat_<zi>.nc`) și scenele ACOLITE/POLYMER/raport de benzi | `02`, `03`, `07` |
| `comparatie_2025-07-1x.nc/.csv`, `cub_deltaview.zarr` | Etapa 1: toate lanțurile OLCI pe aceeași zi; cubul de test | `DeltaView_v2` |
| `rospin/`, `harti_proba/`, `harti_teren/` | Hărțile ROSPIN zilnice și `stare_sistem.json`; hărțile de probă; satelit și teren în aceeași zi | `09` |
| `jurnale/` | Logurile, lacătul actualizării, copiile de siguranță de dinainte de corecturi (`inainte_20261204/`, tabelul cu valorile tricromatice) | — |

**Nu se refac automat** (au fost făcute direct în kernel): `insitu_suprafata_EMODnet.csv`, `validare_CMEMS_toate_referintele.csv`. Păstrează-le o copie.

---

## 7. Exportul pentru pagina web (`11_interfata_web/`)

Celula E1 scrie în `web_export/`:
- hărțile PNG codate pe 8 biți (0 = nor sau fără date, 1–254 = scară logaritmică: clorofilă 0,05–50 mg/m³, turbiditate 0,1–100 FNU);
- `meta.json`, cu grila, zilele, campaniile cu probele și valoarea satelitului la fiecare stație, furtuna, balizele;
- `pachet_deltaview.json`, care conține totul într-un singur fișier.

Pachetul se încarcă din pagină, la „Actualizarea hărților” (doar pentru editori). O furtună nouă se adaugă în lista `FURTUNI` din Celula E1.

---

## 8. Reguli de lucru

- **Parolele** nu se scriu niciodată în cod: doar Colab Secrets, variabile de mediu sau `getpass`.
- **Fișier nou:** se pune în `date/` (sau în subfolderul temei) și se adaugă un rând în secțiunea 6.
- **Procesările lungi** (POLYMER, ACOLITE, descărcări) rulează ca scripturi în `tmux`. JupyterLab rămâne pentru analiză și grafice.
- **Nu se șterge nimic:** fișierele de care nu mai e nevoie se mută în `_de_sters/`.
- **Ce se păstrează:** procesatele și rezultatele. Descărcările brute se pot șterge dacă se pot descărca din nou.

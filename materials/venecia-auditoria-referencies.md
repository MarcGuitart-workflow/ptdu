# Auditoria de referències: CSV de Scopus i bibliografia de Venècia

**Data:** 6 de novembre de 2026  
**Fitxers revisats:**

- `export_01f5c751-b7e9-4015-8a1a-00c5633b7038_2026-11-06T153925.638992121.csv` (Scopus, 265 registres)
- `materials/Literatura del Caso de Venecia.pdf` (24 referències)

**Mètode:** parseig del CSV; consulta a Crossref per als 244 DOIs únics; comprovació de resolució a `doi.org`; OpenAlex i cerca web per als casos no indexats; creuament de títols, autors, any i revista.

## Resum

- El CSV té **265 registres** i **244 DOIs únics**. **19 registres no tenen DOI**.
- **4 DOIs són morts** (no resolen ni a Crossref ni a `doi.org`).
- **9 DOIs no són a Crossref** però sí que resolen a `doi.org`: són vàlids, registrats amb una altra agència.
- Hi ha **2 incidències de duplicació**: un duplicat exacte i un DOI compartit per dos registres diferents.
- He trobat **3 DOIs que apunten a un capítol o llibre equivocat** i **1 DOI d'un article original substituït pel DOI d'una reimpressió**.
- La bibliografia del PDF té **24 referències**: **16 són al CSV** i **8 no hi són**. Les absents són, sobretot, obres ambientals, capítols no indexats o una tesi.
- El CSV **no és una revisió sistemàtica**: és un export ampli de Scopus amb soroll de cerca (sismologia, inundacions, soroll de maletes, microplàstics, etc.).

## 1. Cobertura i composició

| Concepte | Valor |
|---|---:|
| Registres | 265 |
| Amb DOI | 246 ocurrències / 244 únics |
| Sense DOI | 19 |
| Any mínim | 2015 |
| Any màxim | 2027 (2 registres) |
| Articles | 159 |
| Capítols de llibre | 59 |
| Ponències | 29 |
| Llibres | 7 |
| Ressenyes | 9 |

No hi ha cap registre de **2014**. Si el filtre de Scopus era «2014 en endavant», el resultat és coherent: no hi havia documents de 2014 o Scopus els va assignar un altre any. Si volies concretament 2014, cal revisar el filtre.

## 2. Duplicats i DOIs compartits

| Tipus | DOI / títol | Registres | Observació |
|---|---|---|---|
| Duplicat exacte | `10.1515/9783110607369-010` | «Venice: capacity and tourism» (2 EIDs) | Mateix treball; eliminar-ne un. |
| DOI compartit | `10.4324/9781315719306` | «The No Grandi Navi campaign…» i «Protest and resistance in the tourist city» | El DOI és del llibre, no del capítol. |
| Títol duplicat | «Venice: capacity and tourism» | 2 registres | Conseqüència del duplicat exacte. |

## 3. DOIs morts

Aquests quatre DOIs no resolen ni a Crossref ni a `doi.org`:

| DOI | Article | Any | Font |
|---|---|---|---|
| `10.34625/issn.2183-2705(40.1)2026.ic-15` | The Tourist Tax as an Instrument of Environmental Sustainability… | 2026 | Revista Juridica Portucalense |
| `10.4324/9781003357704-12` | The Impact of the 1972 World Heritage Convention… The Venice Case | 2023 | Cultural Heritage, Sustainable Development and Human Rights |
| `10.4324/9781315239248-38` | Tourism in european heritage cities | 2017 | The Heritage Tourist Experience |
| `10.4324/9781315691350-21` | One nation, one myth and two museums… | 2016 | Representing the Nation |

Per a «Tourism in european heritage cities», l'article original és:

> van der Borg, J., Costa, P., & Gotti, G. (1996). Tourism in European heritage cities. *Annals of Tourism Research, 23*(2), 306-321. https://doi.org/10.1016/0160-7383(95)00065-8

El registre del CSV sembla una reimpressió en un llibre de 2017; si es cita la reimpressió, cal el DOI del capítol, que no he localitzat.

## 4. DOIs que apunten a un lloc equivocat

| Registre | DOI al CSV | DOI correcte | Problema |
|---|---|---|---|
| Key themes for tourism development management: Lessons from Venice (De Marchi & Manente, 2019) | `10.4324/9780429197987-10` | `10.4324/9780429197987-9` | El DOI del CSV és un altre capítol: «Between seasonality and overtourism in seaside destinations». |
| Beyond the comune: The Italian city-state and the problem of definition (Ascheri, 2018) | `10.4324/9781315102511` | `10.4324/9781315102511-32` | El DOI del CSV és el del llibre «The Medieval World», no el del capítol. |
| The No Grandi Navi campaign: Protests against cruise tourism in Venice (Vianello, 2016) | `10.4324/9781315719306` | `10.4324/9781315719306-16` | El DOI del CSV és el del llibre «Protest and Resistance in the Tourist City». |

Aquests tres casos són errors de citació reals: si s'importa el CSV a un gestor bibliogràfic, la referència queda associada a un altre text.

## 5. DOIs no registrats a Crossref però vàlids

Aquests nou DOIs donen 404 a Crossref, però resolen correctament a `doi.org`. Són habituals en revistes italianes, portugueses o amb agències nacionals:

| DOI | Article | Any |
|---|---|---|
| `10.1285/i20356609v13i2p1190` | Policing the ‘anti-social' tourist | 2020 |
| `10.1400/281757` | Celestia | 2019 |
| `10.1400/281762` | Reading the Bodies of Venice | 2019 |
| `10.14647/116933` | Objects and Images of Venice for the Foreigners | 2025 |
| `10.14673/IJA2019121045` | New York's Little Italy | 2019 |
| `10.57644/Vesper013_014` | The Walkway and the Faraway Sea | 2025 |
| `10.6092/issn.2612-0496/10129` | Recognizing the Scenic Value of the City | 2020 |
| `10.6092/issn.2612-0496/20008` | The Traveling Scholar and Harbors of Urban Aesthetics | 2023 |
| `10.6093/2499-1422/12890` | Italian cities and the government of tourism in the early 50s | 2025 |

No són errors: simplement no es poden verificar amb Crossref.

## 6. Registres sense DOI

Els 19 registres sense DOI inclouen:

- ponències i actes de congrés (Docomomo, MedGU, CST);
- articles de revistes no indexades o sense DOI;
- una tesi de màster;
- algun registre clarament fora d'abast (soroll de maletes, pont de Dicle, modelatge de tempestes).

He pogut recuperar almenys un DOI:

> «Networks and trust in Venice: The port as social agent» → `10.4324/9781315242989-15`

La resta requereix revisió manual. No he fet una cerca exhaustiva per evitar bloquejos de Crossref.

## 7. Anys: Scopus vs Crossref

Hi ha 35 registres amb un any de Scopus diferent de l'any `issued` de Crossref. En la majoria no és un error: Scopus assigna l'any del volum o del número imprès, mentre que Crossref dona la data de publicació en línia.

| Article | Any Scopus | Any Crossref | Comentari |
|---|---:|---:|---|
| Baldin et al., *Tourism Economics* | 2025 | 2024 | Online 2024; número 31(5) de 2025. |
| Bonato et al., *Risk Analysis* | 2022 | 2021 | Online 2021; número 42(5) de 2022. |
| Choi et al., *JHTC* | 2025 | 2024 | Online 2024; número 13(3) de 2025. |
| Ganzaroli et al., *CIT* | 2021 | 2020 | Online 2020; número 24(14) de 2021. |
| Standish, *A Research Agenda for Overtourism* | 2025 | 2026 | Cal confirmar l'any de publicació. |

Recomanació: triar un criteri i aplicar-lo sempre. Per a ciències socials, és habitual citar l'any del número imprès; si es cita la versió online-first, cal indicar-ho.

## 8. Creuament amb la bibliografia del PDF

De les 24 referències del PDF, **16 són al CSV** i **8 no hi són**.

### 8.1. Referències del PDF absents al CSV

| Referència | DOI verificat | Motiu probable |
|---|---|---|
| Braga et al. (2020), water transparency | `10.1016/j.scitotenv.2020.139612` | Tema ambiental, no turístic. |
| Candia & Pirlone (2021), tourism environmental impacts | `10.3390/su14010018` | Hauria de ser-hi; possible llacuna de la consulta. |
| Cosatti (2025), managing overtourism | Sense DOI | Tesi de màster, no indexada a Scopus. |
| Del Chiappa et al. (2021), residents' perceptions | `10.23912/9781911635765-4834` | Capítol de llibre; Scopus no sempre indexa capítols. |
| Espitia et al. (2022), pedestrian modeling | `10.1177/03611981221088224` | Tema de mobilitat; possible llacuna. |
| Mel et al. (2021), Mo.S.E. system | `10.1016/j.ecss.2021.107547` | Tema d'enginyeria, no turístic. |
| Russo & Salerno (2023), graduate students | `10.1111/tesg.12583` | Hauria de ser-hi; possible llacuna. |
| Visentin & Bertocchi (2019), overtourism icon | `10.1079/9781786399823.0018` | Capítol de llibre; possible llacuna. |

Conclusió: el CSV és una foto parcial. No substitueix una bibliografia feta a mà ni una cerca sistemàtica.

### 8.2. Estat de les 24 referències del PDF

| Referència | DOI | Estat | Observació |
|---|---|---|---|
| Baldin, Bertocchi & Camatti (2025) | `10.1177/13548166241233773` | Verificada | Online 2024; número 2025. |
| Bertocchi, Camatti, Giove & van der Borg (2020) | `10.3390/su12020512` | Verificada | Correcta. |
| Bertocchi & Visentin (2019) | `10.3390/su11246937` | Verificada | Correcta. |
| Bonato et al. (2022) | `10.1111/risa.13823` | Verificada | Online 2021; número 2022. |
| Braga et al. (2020) | `10.1016/j.scitotenv.2020.139612` | Verificada | Correcta. |
| Candia & Pirlone (2021) | `10.3390/su14010018` | Verificada | Online 2021; número 14(1) de 2022. |
| Choi, Jeon & Asperin (2025) | `10.1177/21649987241281375` | Verificada | Online 2024; número 2025. |
| Cosatti (2025) | Sense DOI | Verificada com a tesi | Tesi de màster, Università di Padova, 2024/2025. |
| Cristiano & Gonella (2020) | `10.1057/s41599-020-00640-6` | Verificada | Correcta. |
| Del Chiappa, Checchinato & Atzeni (2021) | `10.23912/9781911635765-4834` | Verificada | Afegir DOI i pàgines si es pot. |
| Dlabaja (2026) | `10.1111/1468-2427.70057` | Verificada | Afegir vol. 50(4), 1053-1064. |
| Espitia et al. (2022) | `10.1177/03611981221088224` | Verificada | Millor vol. 2678(12), 59-71 que el número d'article. |
| Ganzaroli, De Noni & Bonera (2021) | `10.1080/13683500.2020.1806791` | Verificada | Online 2020; número 2021. |
| Goodwin (2021) | `10.1108/IJTC-02-2021-0024` | Verificada | Correcta. |
| Ignaccolo, Zheng & Williams (2023) | `10.1016/j.cities.2023.104369` | Verificada | Correcta. |
| López (2023) | `10.1079/9781800621534.0007` | Verificada | Correcta. |
| Mel et al. (2021) | `10.1016/j.ecss.2021.107547` | Verificada | Correcta. |
| Salerno & Russo (2022) | `10.1080/09669582.2020.1860068` | Verificada | No confondre amb el capítol de llibre `10.4324/9781003230618-6`. |
| Seraphin, Sheeran & Pilato (2018) | `10.1016/j.jdmm.2018.01.011` | Verificada | Correcta. |
| Scarpi, Confente & Russo (2022) | `10.1016/j.annals.2022.103472` | Verificada | Correcta. |
| Standish (2025) | `10.4337/9781035355341.00019` | Verificada | Crossref dona 2026; confirmar any. |
| Rosin & Gombault (2021) | Sense DOI | Verificada per fonts | IJAM 23(2), 75-88; alguna font dona 75-89. |
| Russo & Salerno (2023) | `10.1111/tesg.12583` | Verificada | Afegir vol. 114(5), 446-462. |
| Visentin & Bertocchi (2019) | `10.1079/9781786399823.0018` | Verificada | Correcta. |

## 9. Soroll de la consulta

El CSV conté registres que no són sobre turisme urbà o overtourism, tot i esmentar Venècia. Exemples:

- «Survey methods for seismic vulnerability assessment of historical masonry buildings» (2017)
- «3D survey and 3D modelling for seismic vulnerability assessment…» (2018)
- «Can California coastal managers plan for sea-level rise…» (2016)
- «Calculation approaches for rolling case noise» (2019)
- «Microplastics in Sand: Green Protocol…» (2025)
- «Safeguarding of the Dicle (Ten Eyed) Bridge…» (2021)
- «Improvements of storm surge modelling in the gulf of venice…» (2016)
- «Hidden Champions of Albania» (2026)

No són errors del CSV, però inflen el recompte. Si el CSV s'ha d'usar per a una revisió de literatura, cal filtrar per paraules clau o revisar títol i resum.

## 10. Recomanacions

1. **Deduplicar** abans de qualsevol recompte: dos registres són el mateix treball.
2. **Corregir els tres DOIs equivocats** i decidir què fer amb els quatre de morts.
3. **No usar el CSV com a bibliografia completa**: és un export de Scopus, no una revisió sistemàtica.
4. **Separar dues consultes** si cal: «Venècia i turisme» i «Venècia i medi ambient / enginyeria». La segona explica les referències de Braga o Mel.
5. **Documentar la consulta**: data, base de dades, equació de cerca, filtres i nombre de resultats.
6. **Importar a Zotero o similar** i revisar manualment els 19 registres sense DOI i els 9 DOIs no Crossref.

## 11. Límits d'aquesta auditoria

- Un 404 a Crossref no vol dir que el DOI sigui invàlid; per això s'ha comprovat `doi.org`.
- No he consultat Scopus directament: treballo amb el CSV exportat.
- No he revisat pàgina per pàgina tots els articles; he contrastat metadades bibliogràfiques.
- La cerca de DOIs per a registres sense DOI no és exhaustiva: Crossref va limitar algunes consultes.
- Els anys poden variar segons si es compta la versió online o el número imprès.

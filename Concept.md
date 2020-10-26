# De auto in de stad

> The car in the city

## Creating a Concept

> Visualise intresting insights about how The Netherlands deals with cars in different regions. Find these insignts by exploring the datasets provided by [opendata.rdw.nl](https://opendata.rdw.nl).

## Research

### Mindmaps
<details align="left">
  <summary><strong>Stakeholders</strong></summary>
    <img src="assets/stakeholders.jpg">
</details>

<details align="right">
  <summary><strong>Auto's in de Stad</strong></summary>
    <img src="assets/mindmap.jpg">
</details>


### Research questions

- Parkeeren
  - Garages
    - Moderner geworden?
    - Wat is de vooruitgang?
    - Verschil in steden/dorpen?
  - Parkeerkosten

- Millieu(zone?)
  - Uitstoot
    - Waar heeft uitstoot invloed op?
    - Verschil door corona
    - Vermindering door millieu zones?
    - ten opzichte van parkeer kosten? (Vermindering?)
  - Aanschaf kosten door milleuzone. 

### Analising opendata.rdw.nl


[Registraties vanaf 2010](https://dev.socrata.com/foundry/opendata.rdw.nl/3qi2-dn94)

<details>
  <summary><strong>Fields</strong></summary>
- voertuigsoort
- merk
- zuinigheidslabel
- catalogusprijs
- openstaande_terugroepactie_indicator
- aantal_rolstoelplaatsen
</details>


[GEO Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34)
GEO Data laag met Parkeer Garage locaties.

Fields
  AreaManagerId   
  AreaId   
  Location
  AreaDesc   
  StartDataArea   
  EndDataArea   
  UsageId  

[Geo Carpool](https://opendata.rdw.nl/Parkeren/GEO-Carpool/9c54-cmfx)
GEO Data laag met Carpool locaties.

  [GEO PenR](https://opendata.rdw.nl/Parkeren/GEO-PenR/6wzd-evwu)
GEO Data laag met Park en Ride locaties.


[Open Data Parkeren: GEBIED REGELING](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIED-REGELING/qtex-qwd8)
Regeling of regelingen die op een gebied van toepassing zijn. Op een bepaald moment is op één gebied maar één regeling van toepassing, maar de regeling die van toepassing is op een gebied, kan periodiek veranderen

Fields
AreaManagerId   
AreaId   
StartDateAreaRegulation   
RegulationId   
EndDateAreaRegulation

[Open Data Parkeren: GEBRUIKSDOEL](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBRUIKSDOEL/qidm-7mkf)
Een voertuiggerelateerde gereguleerde bestemming van een gebied. Voorbeelden: betaald parkeren, vergunning, blauwe zone, etc.


AreaManagerId   
UsageId   
UsageIdDesc   
StartDateUsageId   
EndDateUsageId   
SpecificationIndicator   
SuperiorAreaManagerId   
SuperiorUsageId  


[Open Data Parkeren: TARIEFBEREKENING](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFBEREKENING/nfzq-8g7y)

De berekeningswijze waarmee het bedrag van een recht wordt bepaald. Elke gebiedsbeheerder kan zijn eigen voorgedefinieerde tarieven aanleggen.
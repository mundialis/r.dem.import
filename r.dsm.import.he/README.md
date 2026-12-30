<!-- markdownlint-disable MD041 -->
## DESCRIPTION

*r.dsm.import.he* downloads and imports [digital surface model (DSM, in German DOM)](https://hvbg.hessen.de/landesvermessung/geotopographie/3d-daten/digitale-oberflaechenmodelle) for Hesse (HE) and area of interest.  
The data can be used when referencing the source:  
id: dl-by-de/2.0,  
name: Datenlizenz Deutschland Namensnennung 2.0,  
url: [https://www.govdata.de/dl-de/by-2-0](https://www.govdata.de/dl-de/by-2-0),  
source: (c) Hessische Verwaltung für Bodenmanagement und Geoinformation ([HVBG](https://hvbg.hessen.de/))

## EXAMPLE

### Hessen example

Download and import DSM with native resolution:

```sh
r.dsm.import.he aoi=aoi output=dsm -r
```

## AUTHORS

Veronica Koess, [mundialis GmbH & Co. KG](https://www.mundialis.de/)  
Anika Weinmann, [mundialis GmbH & Co. KG](https://www.mundialis.de/)  
Leon Louwarts, [mundialis GmbH & Co. KG](https://www.mundialis.de/)  
Kim Kaiser, [mundialis GmbH & Co. KG](https://www.mundialis.de/)

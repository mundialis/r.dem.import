<!-- markdownlint-disable MD041 -->
## DESCRIPTION

*r.idsm.import.sl* downloads and imports [image based digital surface model(iDSM, in German bDOM)](https://www.shop.lvgl.saarland.de/cloud/index.php/s/NK8ndP55qAqGEZD?dir=/OD_BDOM20_2025_tif_LK) for Saarland (SL) and area of interest.  
The data can be used when referencing the source:  
id: dl-by-de/2.0,  
name: Datenlizenz Deutschland Namensnennung 2.0,  
url: [https://www.govdata.de/dl-de/by-2-0](https://www.govdata.de/dl-de/by-2-0),  
source: © GeoBasis DE/LVGL-SL ([GeoPortal Saarland](https://geoportal.saarland.de/))

## EXAMPLE

### Saarland example

Download and import iDSM with native resolution:

```sh
r.idsm.import.sl aoi=aoi output=idsm -r
```

## AUTHORS

Anika Weinmann, [mundialis GmbH & Co. KG](https://www.mundialis.de/)  
Kim Kaiser, [mundialis GmbH & Co. KG](https://www.mundialis.de/)

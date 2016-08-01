# Spazializzare rotte e fermate

## Fermate

Sono già dati spazializzati.

Basta creare un file di testo in formato [virtual format](http://www.gdal.org/drv_vrt.html), denominarlo ad esempio fermate.vrt e salvarlo nella stessa cartella in cui è stato estratto il file GTFS.

**Nota bene**: è necessario creare una copia di `stops.txt` e cambiargli formato in csv (`stops.csv`).

Ecco il virtual file:

```XML
<OGRVRTDataSource>
    <OGRVRTLayer name="stops">
        <SrcDataSource>stops.csv</SrcDataSource>
        <GeometryType>wkbPoint</GeometryType>
        <LayerSRS>WGS84</LayerSRS>
        <GeometryField encoding="PointFromColumns" x="stop_lon" y="stop_lat"/>
    </OGRVRTLayer>
</OGRVRTDataSource>
```

Se trascinato in QGIS verrà visto come file spaziale.
# Spazializzare rotte e fermate

## Fermate
Il file di partenza è `stops.txt` che è di base già un file spaziale.

Basta creare un file di testo in formato [virtual format](http://www.gdal.org/drv_vrt.html), denominarlo ad esempio fermate.vrt e salvarlo nella stessa cartella in cui è stato estratto il file GTFS.

**Nota bene**: è necessario creare una copia di `stops.txt` e cambiargli formato in csv (`stops.csv`).

Ecco il virtual file:

```XML
<OGRVRTDataSource>
    <OGRVRTLayer name="stops">
        <SrcDataSource relativeToVRT="1">stops.csv</SrcDataSource>
        <GeometryType>wkbPoint</GeometryType>
        <LayerSRS>WGS84</LayerSRS>
        <GeometryField encoding="PointFromColumns" x="stop_lon" y="stop_lat"/>
    </OGRVRTLayer>
</OGRVRTDataSource>
```

Se trascinato in QGIS verrà visto come file spaziale.

## Rotte

Il file di partenza è `shapes.txt` che è di base già un file spaziale.

Con `ogr2ogr` si converte in un GeoJSON (o in mille altri formati spaziali) con il comando di sotto.

**Nota bene**: è necessario creare una copia di `shapes.txt` e cambiargli formato in csv (`shapes.csv`).

    ogr2ogr -f geojson shapes.geojson shapes.csv -dialect SQLite -sql "SELECT shape_id, MakeLine(MakePoint(CAST(shape_pt_lon AS float),CAST(shape_pt_lat AS float))) FROM shapes GROUP BY shape_id"
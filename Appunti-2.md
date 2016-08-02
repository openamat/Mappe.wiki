## Spazializzare le fermate (utilizzando DB spatialite)

<img src = "https://pigrecoinfinito.files.wordpress.com/2016/06/immagine-83.jpg" width =300>

ho notato nel field `stop_id`: 9000<=`stop_id`<=10000 sono solo fermate TRAM
il complementare saranno solo fermate bus

## script sql - fermate TRAM

```sql
select *,MakePoint(CAST(stop_lon AS float),CAST(stop_lat AS float)) AS geom
from stops
where stop_id >=9000 and stop_id <=10000 
order by PK_UID
```
NB: durante l'importazione dei dati GTFS nel DB spatialite (spatialite_gui - load file csv/txt) viene creata una chiave primaria `PK_UID` molto utile!!!


## script sql - fermate BUS

```sql
select *,MakePoint(CAST(stop_lon AS float),CAST(stop_lat AS float)) AS geom
from stops
where not stop_id >=9000 and stop_id <=10000 
order by PK_UID
```
`not` operatore booleano che nega la condizione `where` quindi prende i dati complementari.
 
NB: durante l'importazione nel DB spatialite viene creata una chiave primaria `PK_UID` molto utile!!!

entrambe le query possono essere utilizzare nel DBmanager di QGIS (occorre aver realizzato il collegamento ad DB spatialite)

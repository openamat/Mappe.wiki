A seguire una serie di query per creare un report automatico.

## Numero di rotte per tipo

**Dati richiesti**: GTFS

**Tabelle utilizzate**: routes, route_type  

**Discussione**: Questa query mette in correlazione per tipo, la tabella delle rotte e quella del tipo di rotte. L'output restituisce il conteggio per tipo.

**SQL**:	


```SQL
SELECT "t"."route_type_name", "t"."route_type_desc", count(*) AS numeroLinee
FROM routes AS "r" 
JOIN route_type AS "t" 
ON r.route_type = (t.ROWID - 1)
GROUP BY t.route_type_desc;
```

## Sistema di transito in km
**Dati richiesti**: GTFS

**Tabelle utilizzate**: routes, route_type  

**Discussione**: Questa query mette in correlazione per tipo, la tabella delle rotte e quella del tipo di rotte. L'output restituisce il conteggio per tipo.

```SQL
SELECT "t"."route_type_name", "t"."route_type_desc", count(*) AS numeroLinee, 
SUM(GeodesicLength(r.geometry))/1000 AS lunghezzaKm
FROM routes AS "r" 
JOIN route_type AS "t" 
ON r.route_type = (t.ROWID - 1)
GROUP BY t.route_type_desc; 
```
Welcome to the shortest_line wiki!

## Come calcolare la distanza minima tra un layer puntuale e una linea usando SOLO il calcolatore di campi di QGIS.

STEP 1: richiamare un altro layer
```
get_feature(layer, attribute, value)

layer : 'nome layer lineare'

attribute : 'nome del campo'

value : 'un valore contenuto in attribute'
```

STEP 2: ottenere la geometria

```
geometry( get_feature( 'linea_1','id','1'))
```

STEP 3: calcolare la linea di minor distanza
```
shortest_line( $geometry ,  geometry( get_feature( 'linea_1','id','1')))
```

STEP 4: trasformare in WKT
```
geom_to_wkt( shortest_line( $geometry ,  geometry( get_feature( 'linea_1','id','1'))))
```

STEP 5: creare un nuovo campo (wkt_short) testo (255) e popolarlo con lo STEP 4

|id|wkt_short|
|---|---|
|1|LineString (2374721.34451647 4221173.95495503, 2374747.12450154 4221073.54869737)|
|2|LineString (2375057.90261554 4220845.93893969, 2374983.85597884 4221134.3311037)|
|3|LineString (2375216.78537297 4221255.95895887, 2375105.47321592 4221305.36488953)|
|4|LineString (2375466.21421797 4221809.48598475, 2375657.31309225 4221534.57181474)|
|5|LineString (2375734.43564718 4221049.24053253, 2375575.50287336 4221477.70373576)|

***

## come tracciare le linee di minor distanza

STEP 6: esportare il layer punti in formato CSV;

STEP 7: importare il file CSV (step 6) con *'aggiungi layer testo delimitato'* e selezionare geometria WKT

***

##per calcolare direttamente la distanza:
```
distance( $geometry ,  geometry( get_feature( 'linea_1','id','1')))
```
ecco la tabella attributo:

|id|lungh|
|---|---|
|1|103.66|
|2|297.75|
|3|121.78|
|4|334.81|
|5|456.99|


***
## oppure creare direttamente l'etichetta:

<img src ="https://github.com/pigreco/shortest_line/blob/master/label_distance.jpg">
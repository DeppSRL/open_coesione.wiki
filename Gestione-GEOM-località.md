## Nota bene
Queste istruzioni sono vecchie, fare riferimento alla documentazione (`docs/operations.rst`), contenuta nel codice sorgente.


***


In almeno un caso (Gravedona ed Uniti), è stato necessario rimuovere dei comuni, che si sono uniti in un unica entità.

Questo comporta la definizione di un nuovo record in Territori, con la definizione del campo ``geom``, che contiene il ``MultiPolygon`` che ne descrive l'areale.

Descrivo la procedura qui, che può essere utile in futuro.

* creare un nuovo territorio **Gravedona ed Uniti** con::
```
    cod_reg = 3
    cod_prov = 13
    cod_com = 013249
```

* definire i nuovi confini (geom) a partire dall'*unione* dei vecchi::
```
    from django.conrtib.gis.geos.collections import MultiPolygon
    geu  = Territorio.objects.get(denominazione="Gravedona ed Uniti")
    grav = Territorio.objects.get(denominazione="Gravedona")
    rumo = Territorio.objects.get(denominazione="Consiglio di Rumo")
    germ = Territorio.objects.get(denominazione="Germasino")
    geu.geom = MultiPolygon(grav.geom.union(rumo.geom).union(germ.geom))
    geu.save()
```
* spostare i soggetti::
```
    s_grav = Soggetto.objects.filter(territorio=grav)
    s_grav.update(territorio=geu)
    s_germ = Soggetto.objects.filter(territorio=germ)
    s_germ.update(territorio=geu)
    s_rumo = Soggetto.objects.filter(territorio=rumo)
    s_rumo.update(territorio=geu)
```
* rimuovere i territori vecchi::
```
    grav.delete()
    rumo.delete()
    germ.delete()
```

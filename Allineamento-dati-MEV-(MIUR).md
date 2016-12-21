### Procedura ETL
Dopo aver cariato i nuovi dati, occorre allineare il DB `opencoesione_mev`, usando la procedura etl.
A tal fine basta loggarsi nel server, impersonare l'utenza `etl` ed eseguire lo script kitchen, che lancia il job `opencoesione_globale` del repository `etl_repo`.

```
  su - etl
  /opt/pdi-ce-5.3.0.0-213/data-integration/kitchen.sh \
    -rep:etl_repo -job:opencoesione_globale \
    -user:admin -pass:admin -level:basic
```

### Generazione CSV opendata dati scuola
I dati sono inviati da loro. 
Da vedere se dobbiamo rigenerarli.

In caso, la procedura è questa (da non usare ora).
A questo punto occorre generare i CSV compressi scaricabili, contenenti
tutti i dati degli interventi, integrati con i dati dei progetti. Questo deve essere fatto nel virtualenv `oc-ext-miur`, lanciando il task:

```
  workon oc-ext-miur
  python manage.py export_opendata -v3 \
    --progetti-zip-path=/home/open_coesione/media/open_data/progetti_OC_20160630.zip
```


### Popolamento flag scuola_flag su open_coesione
Per l'indicizzazione corretta nel motore di ricerca Solr, occorre valorizzare il campo `scuola_flag`, nel modello `Progetto`. Per questo esiste il task `updateflagscuolaprogetti`, da lanciare nel virtualenv `open_coesione`:

```
  workon open_coesione
  python manage.py updateflagscuolaprogetti -v3 \
    --progetti-zip-path=/home/oc-ext-miur/media/open-data/interventi_scuole_tot.zip
```
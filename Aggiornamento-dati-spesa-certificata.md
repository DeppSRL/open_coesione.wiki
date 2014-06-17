I dati della spesa certificata, quando vengono inviati, vanno pubblicati nella sezione ``open_data`` del sito.
Si tratta dei due file: ``Dotazioni_Certificazioni_20140531.xlsx`` e ``Target_Risultati_20140531.xlsx``.

Dal file Excel dei Target, si può produrre il CSV, usando il comando::

    in2csv media/open_data/Target_Risultati_20140531.xlsx > dati/spesa_certificata/Target_Risultati_20140531.csv

Poi occorre lanciare questo task::

    python manage.py spesacertificata \
        --csv-file=dati/spesa_certificata/Target_Risultati_20140531.csv  \
        --verbosity=3 --dest-path=open_coesione/static/csv/spesa_certificata/

L'immagine del grafico (jpg) nella pagina della spesa certificata va messa sotto ``open_coesione/static/img/``.

Bisogna syncare le directory ``media/open_data`` e ``open_coesione/static``, fare un aggiornamento del codice (sono cambiate le viste e i template con le date nuove) e portare le modifiche sia in staging che in produzione.

In produzione e staging, poi, basta fare un ``collectstatic`` e un restart di Varnish::

    python manage collectstatic --noinput
    /etc/init.d/varnish restart



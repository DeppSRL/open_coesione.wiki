I dati sono [qui](http://www.dps.tesoro.it/qsn/Spesa_certificata/spesa_certificata.asp) e occorre scaricare il file Excel: ``2_Target_Risultati_20130531.xls``.

Dal file Excel, va prodotto il file CSV, per il foglio ``Target risultati spesa certific``.
Il file va prodotto con Libre Office, per via dei delimitatori di linea. I delimitatori di campo sono le virgole e non i punti e virgola.

Tipicamente il file è messo sotto ``dati/spesa_certificata``.

Poi occorre lanciare questo task::

    python manage.py spesacertificata \
        --csv-file=dati/spesa_certificata/2_Target_Risultati_20130531.csv  \
        --verbosity=3 --dest-path=open_coesione/static/csv/spesa_certificata/


In produzione, basta fare un ``collectstatic`` e un restart di Varnish::

    python manage collectstatic --noinput
    /etc/init.d/varnish restart



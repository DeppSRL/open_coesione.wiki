I dati della spesa certificata, quando vengono inviati, vanno pubblicati nella sezione ``open_data`` del sito.
Si tratta dei due file: ``Dotazioni_Certificazioni_20140531.xlsx`` e ``Target_Risultati_20140531.xlsx``.
Vanno copiati in ``media/open_data/`` e linkati come ``_latest``.

Dal file Excel dei Target, si può produrre il CSV, usando il comando::

    in2csv media/open_data/Target_Risultati_latest.xlsx > dati/spesa_certificata/Target_Risultati_latest.csv

Poi occorre lanciare questo task::

    python manage.py spesacertificata \
        --csv-file=dati/spesa_certificata/Target_Risultati_latest.csv  \
        --verbosity=3 --dest-path=open_coesione/static/csv/spesa_certificata/

L'immagine del grafico (jpg) nella pagina della spesa certificata va messa sotto ``open_coesione/static/img/``.

Bisogna syncare le directory ``media/open_data`` e ``open_coesione/static``, fare un aggiornamento del codice (sono cambiate le viste e i template con le date nuove) e portare le modifiche sia in staging che in produzione.

In produzione e staging, poi, basta fare un ``collectstatic`` e un restart di Varnish::

    python manage collectstatic --noinput
    /etc/init.d/varnish restart


Per cambiare i valori nei box in alto a destra delle pagine dei programmi, occorre trasformare 
il file Dotazioni_Certificazioni_latest.xlsx in formato csv e poi lanciare un management task::

    pushd media/open_data
    in2csv Dotazioni_Certificazioni_latest.xlsx | sed -e 's/,/;/g' > Dotazioni_Certificazioni_latest.csv 
    popd

    python manage.py csvimport --type=prog --csv-file=media/open_data/Dotazioni_Certificazioni_latest.csv -v3

Purtroppo, ``in2csv`` funziona bene solamente sul portatile (questioni di librerie usate, probabilmente),
quindi l'operazione di conversione va realizzata sul portatile, poi occorre copiare il csv generato in staging e produzione.

Questa attività sarebbe assai facilitata dal componente storage.

Occorre lavorare nel virtualenv ``open_coesione27``, perché altrimenti pandas non viene importato correttamente.

La procedura prevede la cancellazione di progetti e soggetti, prima dell'import.
Per rimuovere i progetti è bene lavorare in psql, usando `truncate`::

    truncate soggetti_soggetto;

    truncate progetti_localizzazione;
    truncate progetti_pagamentoprogetto;
    truncate progetti_progetto_has_fonte;
    truncate progetti_progetto_overlapping_projects;
    truncate progetti_cup;
    truncate progetti_progettodeliberacipe;
    delete from progetti_progetto where cod_locale_progetto =any(array(select cod_locale_progetto from progetti_progetto limit 100000));

La rimozione dei progetti è problematica e per ora deve essere fatta con la sequenza di operazioni indicate, 
usando il delete limitato per avere feedback più immediato (in genere quindici sec. per cancellare 100k records).

Questo può essere dovuto a problemi sui constraints per ``progetti_progetto`` o al fatto che a quella tabella sono associate delle viste.


* trasportare i dati da DROPBOX in Amazon S3 (http://app.otixo.com)
* spostare i dati su server di sviluppo e staging::

    s3cmd --recursive get s3://open_coesione/oc_rilasci/YYYY-MM-DD/ /home/oc_rilasci/YYYY-MM-DD/

* assicurarsi che nei settings ``DEBUG=False``

* importare nuovi dati:: 

    # refresh del link simbolico all'ultimo dataset
    rm dati/dataset_latest
    ln -s /home/oc_rilasci/YYYY-MM-DD dati/dataset_latest

    pushd dati/dataset_latest/totale
    
    # rinominare i files, eliminando la data, che rimane nel nome del path    
    VALIDITY_DATE=20140430
    for FILE in progetti soggetti pagamenti localizzazioni 
    do 
        for FONTE in FS0713 FSC0713 PAC
        do
            unzip ${FILE}_${FONTE}_${VALIDITY_DATE}.zip
            # unrar x ${FILE}_${FONTE}_${VALIDITY_DATE}.zip
            rm ${FILE}_${FONTE}_${VALIDITY_DATE}.zip
            chmod a+r ${FILE}_${FONTE}_${VALIDITY_DATE}.csv
            chmod u+w ${FILE}_${FONTE}_${VALIDITY_DATE}.csv
        done
    done
    
    # rimozione del BOM a inizio file, per tutti i CSV
    # è una procedura che conviene fare a mano
    # la procedura sotto si avvicina, ma non funziona benissimo
    # find . -type f -name "*.csv" | xargs vi +"argdo se nobomb | wq" 

    # aprire il file con vi, poi ":set nobomb" e ":wq"

    popd
    
    python manage.py csvimport_new --csv-file=dati/dataset_latest/progetti_FS0713_${VALIDITY_DATE}.csv --verbosity=2 --type=proj
    python manage.py csvimport_new --csv-file=dati/dataset_latest/soggetti_FS0713_${VALIDITY_DATE}.csv --verbosity=2 --type=rec


    python manage.py csvimport --csv-file=dati/dataset_latest/localizzazioni_FS0713_${VALIDITY_DATE}.csv --verbosity=2 --type=loc
    python manage.py csvimport --csv-file=dati/dataset_latest/pagamenti_FS0713_${VALIDITY_DATE}.csv --verbosity=2 --type=pay

    ## lanciare i pagamenti anche pre N = 4,5
    python manage.py csvimport --csv-file=dati/dataset_latest/pagamenti_FS0713_${VALIDITY_DATE}_4.csv --verbosity=2 --type=pay
    python manage.py csvimport --csv-file=dati/dataset_latest/pagamenti_FS0713_${VALIDITY_DATE}_5.csv --verbosity=2 --type=pay

    # da lanciare su una sola shell
    python manage.py csvimport --csv-file=dati/dataset_latest/progetti_FSC0713_${VALIDITY_DATE}.csv --verbosity=2 --type=proj
    python manage.py csvimport --csv-file=dati/dataset_latest/soggetti_FSC0713_${VALIDITY_DATE}.csv --verbosity=2 --type=rec
    python manage.py csvimport --csv-file=dati/dataset_latest/localizzazioni_FSC0713_${VALIDITY_DATE}.csv --verbosity=2 --type=loc
    python manage.py csvimport --csv-file=dati/dataset_latest/pagamenti_FSC0713_${VALIDITY_DATE}.csv --verbosity=2 --type=pay

    python manage.py csvimport --csv-file=dati/dataset_latest/progetti_PAC_${VALIDITY_DATE}.csv --verbosity=2 --type=proj
    python manage.py csvimport --csv-file=dati/dataset_latest/soggetti_PAC_${VALIDITY_DATE}.csv --verbosity=2 --type=rec
    python manage.py csvimport --csv-file=dati/dataset_latest/localizzazioni_PAC_${VALIDITY_DATE}.csv --verbosity=2 --type=loc
    python manage.py csvimport --csv-file=dati/dataset_latest/pagamenti_PAC_${VALIDITY_DATE}.csv --verbosity=2 --type=pay



* re-inserimento dati CIPE (vedere https://github.com/DeppSRL/open_coesione/wiki/Import-dati-CIPE)

* i progetti CIPE che entrano nel monitoraggio devono essere *sostituiti*::

    python manage.py sostituzioni --csv-file=dati/dataset_latest/sostituzioni.csv -v2 [--dry-run]

* scaricare e importare le descrizioni PONREC (verificare che il campo Sintesi sia il numero 25)::

    wget http://www.ponrec.it/opendata/ponrec_opendata.csv

    # rimozione BOM
    vi +"argdo se nobomb | wq" ponrec_opendata.csv 

    csvcut -c4,25 ponrec_opendata.csv | head -n 1 | sort > ponrec_opendata_reduced.csv
    csvcut -c4,25 ponrec_opendata.csv | tail -n +2 | sort | awk 'BEGIN {FS=","} $2!=" " {print}' >> ponrec_opendata_reduced.csv
    python manage.py csvimport --csv-file=ponrec_opendata_reduced.csv --verbosity=3 --type=ponrec --encoding="utf8"

* scaricare e importare le descrizioni PONGAT::

    # scaricare il CSV dal sito del dps
    # http://www.dps.tesoro.it/qsn/pon_governance/qsn_pongovernance_elencobeneficiari.asp
    # mi pare che i dati siano fermi ad agosto 2013
    wget http://www.dps.tesoro.it/documentazione/QSN/docs/PO/Elenco_Beneficiari_PON_GAT_dati_31_AGOSTO_2013.csv -O pongat_20130831.csv
    python manage.py csvimport --csv-file=pongat_YYYYMMDD.csv --verbosity=3 --type=pongat 

* slugify dei dati::

    python manage.py slugify --type=proj --verbosity=2
    python manage.py slugify --type=rec --verbosity=2
    python manage.py slugify --type=nature --file=dati/nature_mapping.csv
    python manage.py slugify --type=topic --file=dati/topic_mapping.csv


* nell'interfaccia di admin, modificare la short label per la Natura Lavori Pubblici in Infrastrutture

* verificare http://oc2.staging.deppsviluppo.org/fonti-di-finanziamento/#fondi-nazionali (tabella delibere CIPE)

* rimozione soggetto con slug vuoti::

    s = Soggetto.objects.filter(slug='')
    s.delete()


* azzeramento della cache redis::

    redis-cli -n 1
    flushdb
   
* verifica e rimozione soggetti multipli per slug unico::

    ## identificazione soggetti multipli per singolo slug
    double_s = [
        (s['slug'], s['n'])\
        for s in Soggetto.objects.all().values('slug').annotate(
            n=Count('slug')
        ).filter(n__gt=1).order_by('-n')
    ] 

    ## copia dati in un unico soggetto, rimozione degli altri
    for i in range(len(double_s)):
        ss = [s for s in Soggetto.objects.filter(slug=double_s[i][0])]
        for soggetto in ss[:-1]:
            for r in soggetto.ruoli:
                dummy, created = Ruolo.objects.get_or_create(
                    soggetto=ss[-1],
                    progetto=r.progetto,
                    ruolo=r.ruolo
                )
            soggetto.delete()
        del ss

* aggiornamento della data di pubblicazione in home (``templates/homepage.html``).

* ri-generazione completa delle cache::

    # generazione cache pagine aggregate
    # se clear-cache non è usato, gli oggetti in cache non sono generati
    # genera le context-cache dei template, degli xml mapnik e dei json leaflet
    python manage.py generatecache --type=home --verbosity=2 --clear-cache;\
    python manage.py generatecache --type=regioni --verbosity=2 --clear-cache

    python manage.py generatecache --type=temi --verbosity=2 --clear-cache;\
    python manage.py generatecache --type=estero --verbosity=2 --clear-cache;\
    python manage.py generatecache --type=programmi --verbosity=2 --clear-cache

    # cache per nature, province e
    # soggetti con più di 200 progetti
    python manage.py generatecache --type=nature --verbosity=2 --clear-cache;\
    python manage.py generatecache --type=province --verbosity=2 --clear-cache;\
    python manage.py generatecache --type=recipients --big-recipients-treshold=200  --verbosity=2 --clear-cache


* ricostruzione dell'indice SOLR::

    # ricostruzione completa (utile quando cambia lo schema o lastruttura dei dati)    
    django-admin.py rebuild_index --verbosity=3 --noinput --batch-size=500
    
    # update (se ci sono cambi dei valori)
    django-admin.py update_index --verbosity=3 --batch-size=500 [progetti|soggetti]

* blocco server pubblico (varnish manutenzione) su entrambe le macchine

* allineare dati da altra macchina (dumpdata + loaddata)::

    python manage.py dumpdata --indent=4 blog.Entry > entries.json
    python manage.py dumpdata --indent=4 open_coesione  > contact_press_pillole.json
    python manage.py dumpdata --indent=4 progetti.SegnalazioneProgetto > segnalazioni.json
    python manage.py dumpdata --indent=4 auth.User > utenti.json
    python manage.py dumpdata --indent=4 rubrica > rubrica.json

    python manage.py loaddata entries.json 
    python manage.py loaddata contact_press_pillole.json 
    python manage.py loaddata segnalazioni.json 
    python manage.py loaddata utenti.json
    python manage.py loaddata rubrica.json

    python manage.py slugify --type=blog
    python manage.py slugify --type=pillola


* sync delle cartelle con documenti e dati
  i file sono portati da ``ovhd1`` in locale, poi spostati su ``ovhd2``,
  ``ovhd1`` punta sempre al server in produzione (IP: 20), 
  mentre ``ovhd2`` sempre al server di staging (IP: 30)::

    rsync -rtvuzp root@ovhd1:/home/open_coesione/media/ media/ 
    rsync -rtvuzp media/ root@ovhd2:/home/open_coesione/media/ 


* re-start uwsgi (fa ripartire tilestache, con i mapnik XML aggiornati) 
* re-start varnish
* clean ``/home/tilestache/cache/*``


Messa in produzione definitiva
==============================

* swap degli IP su OVH (pannello ovh degli IP failover)
* ri-ordinamento degli IP sui virtual server (pannello ovh del rack virtuale)
* rimozione blocco server pubblico (varnish manutenzione) su entrambe le macchine

Puntamento della URL per i Tilestache, in ``open_coesione/settings_local.py``

* nella macchina di produzione:

  * ``TILESTACHE_URL = "http://tiles.deppsviluppo.org"``
  * set del nome di dominio del sito in admin: ``opencoesione.gov.it``
  * modificare ``/home/tilestache/application.py``, attivando la riga di produzione

* nella macchina di staging: 

  * ``TILESTACHE_URL = "http://tiles.staging.deppsviluppo.org"``
  * set del nome di dominio del sito in admin: ``oc2.staging.deppsviluppo.org``
  * modificare ``/home/tilestache/application.py``, attivando la riga di produzione

Attivazione/Disattivazione script di backup

* nella macchina di produzione: in ``/etc/cron.daily``, linkare ``/home/backup.sh``, come ``oc_backup``
* nella macchina di staging: rimuovere i link ``oc_backup`` da ``/etc/cron.daily``
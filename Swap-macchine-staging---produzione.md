Swap definitivo
===============

* shutdown staging
* snapshot staging
* resize staging (16GB -> 4GB)
* power on staging
* riattivazione uwsgi
* swap degli IP sul pannello digital

Puntamento della URL per i Tilestache, in ``open_coesione/settings_local.py``

* nella macchina di produzione:

  * ``TILESTACHE_URL = "http://tiles.opencoesione.gov.it"``
  * set del nome di dominio del sito in admin: ``opencoesione.gov.it``
  * modificare ``/home/tilestache/application.py``, attivando la riga di produzione
  * rimuovere la cache redis dei files json, con ``redis-cli -n 1 keys :1:context/territori/leaflet/* | awk {'print $1'} | xargs redis-cli -n 1 del``

Attivazione cronjobs

* attivare i link ``oc_backup`` da ``/etc/cron.daily``
* in ``/etc/crontab``, scommentare l'invocazione di ``cron_istatupdate.sh``.

Allineare i branch di git

* in ocstaging.deppsviluppo.org::

    # allineare dev, merge dev in master e push del master
    git checkout dev
    git pull origin dev
    git checkout master
    git merge dev
    git push origin master

* in ocproduction.deppsviluppo.org::

    git checkout master
    git pull origin master
    service uwsgi restart  


Ricreare ambiente di staging (il giorno dopo)

* ri-creazione nuovo droplet a partire dallo snapshot dell'ex-staging
  no backups, naming: oc[12].do.depp.it
* puntamento dns oc[12].do.depp.it al nuovo IP assegnato al droplet
* puntamento del floating IP al nuovo droplet
* modifiche settings:

  * ``TILESTACHE_URL = "http://tiles.staging.opencoesione.gov.it"``
  * set del nome di dominio del sito in admin: ``staging.opencoesione.gov.it``
  * modificare ``/home/tilestache/application.py``, attivando la riga di staging
  * rimuovere la cache redis dei files json, con ``redis-cli -n 1 keys :1:context/territori/leaflet/* | awk {'print $1'} | xargs redis-cli -n 1 del``

* disattivare i link ``oc_backup`` da ``/etc/cron.daily``
* in ``/etc/crontab``, commentare l'invocazione di ``cron_istatupdate.sh``.

Destroy del droplet di ex-produzione (4GB)

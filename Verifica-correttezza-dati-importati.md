E' descritta la procedura di verifica della correttezza dell'import.

Dopo l'import e la disattivazione dei progetti non più attivi,
i Codici Locale Progetto (``CLP``) per i progetti attivi non CIPE,
sono confrontati con quelli del dataset da importare.

I CLP da controllare (clp_check.csv) non sono stati importati correttamente::

    # Generazione elenco tutti i CLP di progetti attivi, non CIPE::
    psql -Uguglielmo open_coesione   \
        -c"select '\"' || cod_locale_progetto || '\"' from progetti_progetto where active_flag=true and cipe_flag=false" | \
        tail -n+3 | sed 's/^[ \t]*//' | sort > clp_db_non_cipe.csv

    # estrazione codici locali di tutti i progetti dell'ultimo import (quelli validi)
    # è già eliminata l'intestazione
    cat dati/dataset_latest/progetti.csv | awk -F";" '{print $1}' | tail -n+2 | sort > clp_valid.csv

    # identificazione progetti da controllare (non sono stati importati)
    comm -13 clp_db_non_cipe.csv clp_valid.csv > clp_check.csv


E' possibile generare un elenco di progetti, soggetti, localizzazioni e pagamenti,
che corrisponda a ``clp_check.csv``::

    mkdir -p dati/dataset_latest/check
    pushd dati/dataset_latest/check
    for f in progetti soggetti localizzazioni pagamenti
    do
      head -n 1 ../${f}.csv  > ${f}.csv
      cat clp_check.csv | xargs -I {} grep -n {} ../${f}.csv >> ${f}.csv
    done
    popd

``CLP`` = Codici Locale Progetto

Generazione elenco tutti i CLP di progetti attivi, non CIPE::

    psql -Uguglielmo open_coesione   \
        -c"select '\"' || cod_locale_progetto || '\"' from progetti_progetto where active_flag=true and cipe_flag=false" | \
        tail -n+3 | sed 's/^[ \t]*//' | sort > clp_db_non_cipe.csv


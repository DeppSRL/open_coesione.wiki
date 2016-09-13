Dopo aver cariato i nuovi dati, occorre allineare il DB `opencoesione_mev`, usando la procedura etl.
A tal fine basta loggarsi nel server, impersonare l'utenza `etl` ed eseguire lo script kitchen, che lancia il job `opencoesione_globale` del repository `etl_repo`.

```
  su - etl
  /opt/pdi-ce-5.3.0.0-213/data-integration/kitchen.sh \
    -rep:etl_repo -job:opencoesione_globale \
    -user:admin -pass:admin -level:basic``
```
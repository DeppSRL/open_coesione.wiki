## Manutenzione evolutiva
Sono richieste le quotazioni per le attività di manutenzione evolutiva

### Pagine aggregate per le nuove voci del menu
Le nuove voci Programmi UE FSE/FSE del menu devono portare a una pagina aggregata come succede già per territori, temi e nature. Poi ci sarà sempre la possibilità di accedere all'elenco di tutti i progetti, 
attraverso un link.

### Pagine statiche da aggiornare: PAC (Piano Azione Coesione)
Sono da aggiornare i contenuti di questa pagina

### Progetti doppi (FAS/FSC e CIPE) e progetti inattivi
I progetti dei fondi FAS/FSC, che arriveranno e quelli CIPE, che già ci sono, 
possono essere _duplicati_ quando entrano nel monitoraggio.

Una volta entrati, vanno flaggati e non devono far parte delle aggregazioni.
Va fatto un supplemento di analisi per capire come evitare che nelle aggregazioni 
(finanziamenti, numero progetti, numero pro-capite, ...) siano contati 2 volte,
lasciandoli però, in qualche modo, visibili.

Questo è legato all'implementazione dei filtri per progetti _disattivati_,
che è anch'essa parte della quotazione richiesta per la manutenzione evolutiva.

Quando un progetto CIP o FAS/FSC passa ad essere _monitorato_ diventa disattivo.

Rimane la pagina di dettaglio del progetto, perché è legata alla URL che può essere linkata sul web, 
con la segnalazione **evidente** che è inattivo.

La scheda del progetto monitorato, segnala che il progetto deriva da un progetto CIPE o FAS/FSC 
e rimanda alla scheda originale del progetto oramai disattivato.

Ricerche testuali a faccette (esempio CIPE):
 * visualizza tutti i progetti inattivi (faccette)
 * tutti i progetti che hanno ricevuto assegnazioni CIPE (monitorati o no)
 * tutti i progetti che derivano dall'assegnazione di una delibera


### Resa dinamica delle fonti di finanziamento.
Ora sono costruiti da CSV passati dal DPS, 
Occorre vedere se si possono estrarre direttamente dal DB di opencoesione (DPS)

### Spesa certificata
Anche per questa sezione occorre vedere se è possibile l'aggiornamento dinamico da DB (DPS). Aspettiamo cmq i nuovi dati per aggiornare i grafici.

### API
Quotare l'analisi per progettare e realizzare le API. Le API sono il motore per diffondere i dati alle altre applicazioni
e per alimentare dei widget dinamici OpenCoesione (HTML + Javascript) da aggiungere su
siti web attraverso copia/incolla di codice HTML.

Le API sono in sola lettura e ad accesso pubblico, limitato attraverso throttling (limite al numero di richieste provenienti da uno stesso IP nell'unità di tempo).

Per aumentare le soglie del throttling, occorre accedere attraverso autenticazione. Questo in modo da identificare i generatori di traffico e concordare politiche di caching.


### I sopralluoghi (esiti)
I dati riguardano ispezioni, verifiche e controlli, e sono CSV aggregati dal DPS.
Vanno legati ai progetti singoli, estendendo il set di campi. (1to1)
Poiché i progetti con sopralluoghi sono molto pochi, si può immaginare una sezione (box in home),
con gli ultimi sopralluoghi. Vedi tutti porta alla ricerca, che però non è standard.


### Gestione newsletter
Ci sono N contatti raccolti in vari modi, si vorrebbe poter mandare le mail a diversi gruppi (MailUp, MailChimp).
C'è bisogno di raccogliere sul rito opencoesione le email di soggetti interessati,
con un minimo di categorizzazione (sono un cittadino, un public servant, …),
e aggiungerli periodicamente all'elenco dei contatti per la spedizione.

### Nuovo set di dati sulla scuola
Un accenno ad un'estensione delle schede progetto, con campi che riguardano classificazioni e descrizioni
aggiunte e curate dal MIUR, per dati che riguardano i finanziamenti sulla scuola.
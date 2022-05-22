## Sezione introduttiva

### Team members:

1. Mirco Bisoffi, 209683, mircoloo; 

1. Samuele Trainotti, 209397, SamueleTrainotti; 

1. Michele Zucchelli, 208977, michelezucchelli;

### Project idea:

L’idea del progetto è quella di offrire un servizio online di prenotazione degli appuntamenti di manutenzione della propria bicicletta presso un’officina specializzata. 

### Link:

* Apiary: 

* Heroku: da definire


## Sezione generale:

### Organizzazione Repository:
La repository è divisa in varie cartelle
* server.js (file): Il file principale dove il server gestisce le richieste e le delega alle varie routes
* Routes (directory): Contiene tutti i file node per la gestione delle richieste 
* Views (directory): contiene i file ejs (html) in risposta agli utenti
* .gitignore (file): Il file che consente di non caricare alcuni file e cartelle durante i push su git (.env, node_modules)
* .env (file): file in cui vengono conservate le variabili d’ambiente utili allo sviluppo dell’applicazione
* package-json (file): contiene in formato json le informazioni dei moduli installati tramite il gestore di pacchetti npm


### Strategia di branching:
Il repository è suddiviso in 7 branch: il branch main/master, nel quale verranno pushate le release funzionanti e principali del progetto una volta testate, e gli altri 6 relativi alle user story. 
1. Autenticazione (mircoloo): codice relativo la gestione dell’accesso al sito, comprende il login e la registrazione di un nuovo utente (User story 1 e 2);
1. Calendario utente (michelezucchelli): codice relativo la pagina di visualizzazione del calendario per gli utenti e la creazione di una nuova prenotazione (User story 3);
1. Calendario meccanico (SamueleTrainotti): codice relativo la pagina di visualizzazione del calendario per il gestore dell’officina (User story 4);
1. Profilo officina (mircoloo): codice relativo la pagina di visualizzazione del profilo dell’officina (User story 5);
1. Profilo utente (SamueleTrainotti): codice relativo la pagina di visualizzazione del profilo dell’utente (User story 6);
1. Storico prenotazioni (michelezucchelli):  codice relativo la pagina di visualizzazione dello storico delle prenotazioni del singolo utente (User story 7)



## Sezione Sprint #1:
# Progetto Reti Di Calcolatori - Filmaniac

### Introduzione
Filmaniac è una semplice applicazione che permette di consultare e aggiornare due liste, una di film visti e una di film da vedere.

Il comando `npm start` avvierà il server e il consumer di rabbitMQ.
***

## API REST Fornite
* ### GET / 
Fornisce la homepage, che presenta i film contenuti nella lista di film da vedere
* ### GET /login
Fornisce la pagina di login
* ### GET /search
Fornisce la pagina di ricerca di film
* ### GET /visti
Fornisce la pagina che presenta i film contenuti nella lista di film visti
* ### POST /visti
Aggiunge (in testa) il film appena cercato alla lista di film visti
* ### POST /addfilm
Aggiunge (in testa) il film appena cercato alla lista di film da vedere
* ### GET /auth/google
Fornisce la possibilità di login tramite google oAuth2

***

## Servizi REST Esterni Sfruttati
1. Google Sign-in: Per consentire all'utente di loggare utilizzando l'account google
2. OMDb: Per la ricerca di film

***

## Funzionalità asincrona (AMQP)
L'applicazione logga tutte le ricerche effettuate in modo asincrono tramite il broker di rabbitMQ hostato su api.cloudamqp.com
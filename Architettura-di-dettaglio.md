Il sito web sarà composto da tre principali database.

Il primo è quello di ****Registrazione**** che sarà composto da una tabella di nome ****Entry**** che avrà i seguenti attributi:
* Id (Primary Key, Auto - Increment, NOT NULL, di tipo INT.)
* Username (di tipo varchar.)
* Password (di tipo varchar.)
* ConfermaPassword (di tipo varchar.)
* Email (di tipo varchar.)

Il secondo è quello di ****Login**** che dovrà avere una tabella di nome ****Entry**** con i seguenti attributi:
* Id(Primary Key, NOT NULL, di tipo INT.)
* Username (di tipo varchar, dovrà essere lo stesso che siamo andati ad inserire nel database di registrazione se vogliamo loggare con successo.)
* Password (di tipo varchar, dovrà essere la stesso che siamo andati ad inserire nel database di registrazione se vogliamo loggare con successo.)

Il terzo è quello dei ****Commenti**** che dovrà avere una tabella di nome ***Comments*** con i seguenti attributi:
* Id(Primary Key, Auto - Increment, NOT NULL, di tipo INT.)
* Username (di tipo varchar, dovrà essere passato al momento del Login.)
* Commento(di tipo text, servirà per inserire il testo che si vuole commentare.)
Il sito web sarà composto da tre principali database.

Il primo è quello di ****Registrazione**** che sarà composto da una tabella di nome ****Entry**** che avrà i seguenti attributi:
* Id (Primary Key, Auto - Increment, NOT NULL, di tipo INT.)
* Username (di tipo varchar.)
* Password (di tipo varchar.)
* ConfermaPassword (di tipo varchar.)
* Email (di tipo varchar.)

Questo database si interfaccierà con il file Registrazione.php, che contiene un form dove bisogna inserire:
* L'username 
* Password 
* ConfermaPassword 
* Email

Una volta che viene effettuata la registrazione sarete indirizzati alla pagina di Login.

Il secondo è quello di ****Login**** che dovrà avere una tabella di nome ****Entry**** con i seguenti attributi:
* Id(Primary Key, NOT NULL, di tipo INT.)
* Username (di tipo varchar, dovrà essere lo stesso che siamo andati ad inserire nel database di registrazione se vogliamo loggare con successo.)
* Password (di tipo varchar, dovrà essere la stesso che siamo andati ad inserire nel database di registrazione se vogliamo loggare con successo.)

Questo database si interfaccierà con il file Login.php, che contiene un form dove bisogna inserire:
* L'username 
* Password 

Se il Login è avvenuto correttamente sarete riportati alla pagina principale index.php.

Il terzo è quello dei ****Commenti**** che dovrà avere una tabella di nome ***Comments*** con i seguenti attributi:
* Id(Primary Key, Auto - Increment, NOT NULL, di tipo INT.)
* Username (di tipo varchar, dovrà essere passato al momento del Login.)
* Commento(di tipo text, servirà per inserire il testo che si vuole commentare.)

Questo database si interfaccerà in tutte le pagine contenenti articoli video che potranno grazie ad un form contenente ****l'username**** e il ****commento**** di essere appunto commentati.
----------------------------------------------------------------

# Api Gateway -> Postman:
* Daniela
* Laura
* Tiziano
# Lambda FriendsManager:
* Valle
* Nina
* Fabio
# Lambda UserManager:
* Ignazio
* Alfredo
* Fabio
# DB :
* Antonello
* Francesca
# Bucket s3:
_Anyone_


User: Chi è? 3 utenti.
- ID
- Nome
- Cognome
- Sesso
- Eta (per il buon Ugo)
- Citta (per il buon Ugo)
- Films
- Linguaggi di programmazione
- Cibo
- Musica
- Sport

Ogni compatibilità è una tabella in cui andiamo a segnare, in base ai film, gli id degli utenti.

Friendship rate:
- match 
Prorietà in comune.
Rate di compatibilità in percentuale in base a quanti cose hanno in comune più utenti.

Chiamate api:
getUser
delUser
upUser
getListUser
setUser
getFriendship:
- Inserimento di due ID
- Restituisce una percentuale.


--------------------------
TABELLE:

User (ID, NOME, COGNOME, SESSO, ETA, CITTA, IDFILM, IDLINGUAGGIO, IDCIBO, IDMUSICA, IDSPORT)

Film (ID, NOME_FILM)
Citta(ID, NOME_CITTA)
LINGUAGGIO  (ID, NOME_LING)
CIBI (ID, CIBO)
MUSICA (ID, MUSICA)
SPORT (ID, SPORT)

![academy_project-bitbestfriends drawio](https://user-images.githubusercontent.com/106405594/181717985-016fb229-a74d-4d69-a1e1-e60021e21064.png)


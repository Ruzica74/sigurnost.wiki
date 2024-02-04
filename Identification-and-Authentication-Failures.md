# Identification and Authentication Failures
### Šta su identifikacioni i autentifikacioni otkazi?
***
Identifikacija i autentifikacija predstavljaju dva najvažnija procesa prilikom prijavljivanja korisnika na svoj nalog u okviru određene aplikacije. Identifikacija podrazumijeva da aplikacija treba da prepozna korisnika i ta radnja se prva odvija. Nakon toga aplikacija treba da utvrdi da li korisnik taj za koga tvrdi da jeste, tj. da izvrši autentifikaciju. Identifikacioni otkazi ukazuju na nemogućnost aplikacije da ispravno identifikuje korisnika, dok autentifikacioni otkazi označavaju nedostatak sposobnosti aplikacije da potvrdi identitet korisnika za onog za koga se izdaje da jeste. 

Primjeri identifikacionih i autentifikacionih otkaza jesu ako aplikacija dozvoli sljedeće: automatizovane napade punjenjem pristupnih kredencijala, brut force napade na kredencijale, korištenje dobro poznatih ili slabih šifri od strane korisnika itd. Aplikacije mogu imati identifikacione i autentifikacione otkaze u slučaju da: prikazuju ID sesiju u URL-u, više puta koriste jedan ID za praćenje sesije, ne stavlja ID sesije u neaktivno stanje na adekvatan način, čuva lozinku u izvornom obliku ili koristi slabe hash funkcije za čuvanje lozinke itd. 


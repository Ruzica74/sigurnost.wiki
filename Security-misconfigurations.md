# Security misconfigurations
### Šta su bezbjednosne greške u konfiguraciji?
***
Prilikom konfigurisanja sistema mogu se javiti razne greške ili previdi i to na različitim nivoima, uključujući baze podataka, web servere, operativni sistem, kod i radne okvire aplikacija. Napadači mogu da eksploatišu načinjene greške i ugroze povjerljivost i integritet sistema, te mogu uticati na dostupnost usluga i podataka. 

Najčešće greške u konfiguraciji sistema su korištenje software sa poznatim ranjivostima, ostavljanje defaultnih podešavanja, ostavljanje nepotrebnih servisa i portova da rade, slabe lozinke, neispravna CORS podešavanja itd. Software sa poznatim ranjivostima, koje nisu još popravljene u vidu ažuriranja ili patch-a, ostavljaju prostor malicioznom korisniku da iskoristi te nedostatke. Ukoliko se ostave servisi i portovi koji u suštini nisu potrebni za funkcionisanje sistema, to daje dodatni prostor napadaču da izvrši napad. Moguće je da su se ti servisi ili portovi koristili u prošlosti ili koristili za potrebe razvoja, njihovim neutralisanjem smanjuje se potencijal za ekspoataciju. Neispravna CORS (Cross-Origin Resource Sharing) podešavanja mogu dovesti aplikaciju u opasnost od XSS (Cross-Site Scripting) napada tako što dozvoljavaju neplanske zahtjeve sa više izvora.

***

### Opis problema (Ostavljanje defaultnih podešavanja)

Unutar aplikacije DocumentSystem postoji više vrsta korisnika: administrator sistema, administrator dokumenata i klijent. Najveće privilegije u radu sa dokumentima posjeduje aministrator dokumenata. Kao i većina sistema i ovaj sistem ima administratorski nalog. Prilikom razvoja aplikacije česta je praksa da se za administratorske naloge dodijele kredencijali koji se lako pamte, kao što je "admin" u svrhe korisničkog imena i lozinke.  


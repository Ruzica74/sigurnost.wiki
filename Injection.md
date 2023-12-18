# Injection
### Šta je injection?
***
Injection predstavlja vrstu ranjivosti u kojoj se ubacuju u sisetem nepovjerljivi podaci ili komande, koje mogu da dovedu do neuobičajenog ponašanja aplikacije, sa malicioznim posljedicama. Nastaju u situacijama kada maliciozni korisnik šalje podatke putem aplikacije ka pozadinskom sistemu (relaciona baza, NoSQL, ORM... ) koji mijenjaju semantiku originalne komande. Cilj je da pozadinski sistem izvrši izmjenjeni upit ili komandu. Problem nastataje ako sistem manipulativni ulaz tretira kao kod, te ga izvršava. Iz ove vrste napada najpoznatiji je SQL Injection, gdje se maliciozni SQL kod ubacuje preko ulaznih polja u web aplikaciji koja imaju interakciju sa bazom podataka. 

Od 2021. godine u ovu vrstu napada spada i Cross-site Scripting (XSS) napad, koji za cilj ima umetanje maliciozne skripte u web stranice koje će se dalje prikazivati drugim korisnicima. Skripte mogu dovesti do krađe korisničkih informacija, manipulacije web sadržaja ili izvršavanja aktivnosti u ime korisnika bez njihovog odobrenja.

***

### Opis problema ()


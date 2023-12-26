# Injection
### Šta je injection?
***
Injection predstavlja vrstu ranjivosti u kojoj se ubacuju u sisetem nepovjerljivi podaci ili komande, koje mogu da dovedu do neuobičajenog ponašanja aplikacije, sa malicioznim posljedicama. Nastaju u situacijama kada maliciozni korisnik šalje podatke putem aplikacije ka pozadinskom sistemu (relaciona baza, NoSQL, ORM... ) koji mijenjaju semantiku originalne komande. Cilj je da pozadinski sistem izvrši izmjenjeni upit ili komandu. Problem nastataje ako sistem manipulativni ulaz tretira kao kod, te ga izvršava. Iz ove vrste napada najpoznatiji je SQL Injection, gdje se maliciozni SQL kod ubacuje preko ulaznih polja u web aplikaciji koja imaju interakciju sa bazom podataka. 

Od 2021. godine u ovu vrstu napada spada i Cross-site Scripting (XSS) napad, koji za cilj ima umetanje maliciozne skripte u web stranice koje će se dalje prikazivati drugim korisnicima. Skripte mogu dovesti do krađe korisničkih informacija, manipulacije web sadržaja ili izvršavanja aktivnosti u ime korisnika bez njihovog odobrenja.

***

### Opis mogućih problema (Error-based SQL Injection and Time-based Blind SQL Injection)

SQL je standardizovani jezik za pristupanje i upravljanje bazom podataka, te SQL upiti služe za izvršavanje komandi, kao što su dobijanje, ažuriranje, dodavanje i brisanje podataka. SQL (Structured Query Language) injection je tip napada kada napadač uspijeva da manipuliše ili ubacuje maliciozni SQL kod u upite baze podataka. SQLi napadi se uglavnom klasifikuju u tri vrste: In-band SQLi (klasični), Inferential SQLi (Blind) i Out-of-band SQLi. 

Klasični SQL napadi podrazumijevaju da napadač koristi isti komunikacioni kanal da izvrši napad i da dobije rezultate napda. Ova vrsta SQLi napada najzastupljenjija i dijeli se na dvije potkategorije Error-based SQLi i Union-based SQLi. Union-based SQLi iskorištava SQL operator UNION, koji spaja više naredbi za odabir (SELECT) tako da se generiše jedinstven odgovor baze podataka. Namjera je da pored podataka koji trebaju da se dostave, odgovor sadrži i podatke koje napadač može da iskoristi. U Error-based SQLi napadu napadač pokušava da izazove grešku u bazi podataka, te da mu se ispiše poruka o toj grešci koju proizvodi baza podataka. Iz dobijene poruke može potencijalno da steče znanje o strukturi baze podataka koja se koristi. Takav jedan napad izvršen je na aplikaciju Korisnici, koja se nalazi u sklopu DocumentSystem-a. Na Slici 1. je prikazan POST zahtjev za logovanje korisnika, koji kao korisničko ime šalje sledeće __"admin' AND 1=CONVERT(int, (SELECT @@version));"__. Input za korisničko ime je iskorišten za napad. Napadom se pokušalo doći do informacije koju verziju sistema za baze podataka koristi aplikacija. __(SELECT @@version)__ upit koji vraća informaciju o verziji baze podataka. __"CONVERT(datatype, expression)"__ dio payload-a je funkcija koja treba da promijeni tip podatka expression u tip datatype, a pošto u primjeru informacija o verziji baze podataka pokušava da se konvertuje doći će do greške i generisaće se poruka o tome. __"1=CONVERT(int, ...)"__ je logički uslov koji osigurava da će se dio upita, koji stvara grešku, uvijek izvršiti. Da je napad uspješno izvršen ispisala bi se poruka o grešci kao što je prikazana na Slici 2. Međutim, napad nije bio uspješan i vraćena poruka o grešci ne otkriva nikakve podatke o bazi podataka, kao što je prikazano na Slici 1. u tijelu odgovora.

<img width="850" alt="Screenshot 2023-12-26 221118" src="https://github.com/Ruzica74/sigurnost/assets/84454813/c4b61536-2735-415b-93c0-02bd086d5db6">

Slika 1.

<img width="650" alt="Screenshot 2023-12-27 004127" src="https://github.com/Ruzica74/sigurnost/assets/84454813/845a3fab-409f-4f77-a52b-1e410aa8ae21">

Slika 2.

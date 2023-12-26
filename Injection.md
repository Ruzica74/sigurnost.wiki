# Injection
### Šta je injection?
***
Injection predstavlja vrstu ranjivosti u kojoj se ubacuju u sisetem nepovjerljivi podaci ili komande, koje mogu da dovedu do neuobičajenog ponašanja aplikacije, sa malicioznim posljedicama. Nastaju u situacijama kada maliciozni korisnik šalje podatke putem aplikacije ka pozadinskom sistemu (relaciona baza, NoSQL, ORM... ) koji mijenjaju semantiku originalne komande. Cilj je da pozadinski sistem izvrši izmjenjeni upit ili komandu. Problem nastataje ako sistem manipulativni ulaz tretira kao kod, te ga izvršava. Iz ove vrste napada najpoznatiji je SQL Injection, gdje se maliciozni SQL kod ubacuje preko ulaznih polja u web aplikaciji koja imaju interakciju sa bazom podataka. 

Od 2021. godine u ovu vrstu napada spada i Cross-site Scripting (XSS) napad, koji za cilj ima umetanje maliciozne skripte u web stranice koje će se dalje prikazivati drugim korisnicima. Skripte mogu dovesti do krađe korisničkih informacija, manipulacije web sadržaja ili izvršavanja aktivnosti u ime korisnika bez njihovog odobrenja.

***

### Opis mogućih problema (Error-based SQL Injection and Time-based Blind SQL Injection)

SQL je standardizovani jezik za pristupanje i upravljanje bazom podataka, te SQL upiti služe za izvršavanje komandi, kao što su dobijanje, ažuriranje, dodavanje i brisanje podataka. SQL (Structured Query Language) injection je tip napada kada napadač uspijeva da manipuliše ili ubacuje maliciozni SQL kod u upite baze podataka. SQLi napadi se uglavnom klasifikuju u tri vrste: In-band SQLi (klasični), Inferential SQLi (Blind) i Out-of-band SQLi. 

Klasični SQL napadi podrazumijevaju da napadač koristi isti komunikacioni kanal da izvrši napad i da dobije rezultate napda. Ova vrsta SQLi napada najzastupljenjija i dijeli se na dvije potkategorije Error-based SQLi i Union-based SQLi. Union-based SQLi iskorištava SQL operator UNION, koji spaja više naredbi za odabir (SELECT) tako da se generiše jedinstven odgovor baze podataka. Namjera je da pored podataka koji trebaju da se dostave, odgovor sadrži i podatke koje napadač može da iskoristi. U Error-based SQLi napadu napadač pokušava da izazove grešku u bazi podataka, te da mu se ispiše poruka o toj grešci koju proizvodi baza podataka. Iz dobijene poruke može potencijalno da steče znanje o strukturi baze podataka koja se koristi. Takav jedan napad izvršen je na aplikaciju Korisnici, koja je u sklopu DocumentSystem-a. Na Slici 1. je prikazan POST zahtjev za logovanje korisnika, koji kao korisničko ime šalje sledeće __"admin' AND 1=CONVERT(int, (SELECT @@version));"__.

<img width="850" alt="Screenshot 2023-12-26 221118" src="https://github.com/Ruzica74/sigurnost/assets/84454813/c4b61536-2735-415b-93c0-02bd086d5db6">

# Software and Data Integrity Failures
### Šta su greške u integritetu softvera i integritetu podataka?
***
Greške u integritetu softvera i integritetu podataka se odnose na kompromitaciju integriteta softverskog sistema ili podataka kojima upravlja sistem. Primjeri ovih grešaka su kada aplikacije koriste dodatke, biblioteke ili module iz nepouzdanih izvora. Takođe, kršenje integriteta može nastati uslijed softverskih bug-ova, programerskih greška, hardverski otkaza, kršenja bezbjednosti ili malicioznih aktivnosti. Često aplikacije koriste automatska ažuriranja, pri čemu se može desiti da ažuriranja dozvoljavaju kompromitovanje integriteta i dodaju se na prethodno sigurnu aplikaciju. Nesigurna deserijalizacija, takođe, može da dovede do problema. Ako su objekti ili podaci enkodovani ili serijalizovani u strukture kojima može da pristupi napadač, on može i da ih potencijalno izmjeni.

***

### Opis problema (Nebezbjedno otpremanje datoteka)

Nebezbjedno otpremanje datoteka dešava se kada web server dopušta da korisnici otpremaju datoteke bez dovoljno dobre provjere prije toga. Provjere mogu da se odnose na tip datoteke, ime, sadržaj ili veličinu. Neadekvatna obrada otpremanja datoteka može jednu osnovnu funkcionalnost da pretvori u izvor sigurnosnih problema. U tom slučaju  korisnicaima se ostavlja stepen slobode u sadržaju koji hoće da otpreme, a tu se mogu naći na primjer skripte za izvršavanje na serverskoj strani ili datoteke koje premašuju predviđenu veličinu dokumenta.

U aplikaciji DocumentSystem, koja se bavi upravljanjem datoteka i direktorijuma, postoji polje za unos tekstualnih datoteka. Naziv datoteka se čuva unutar baze podata, a sadržaj datoteke kao statički resurs na back-end-u. Izvršeno je više više pokušaja napada putem otpremanja datoteka. Na Slici 1. je prikazan pokušaj otpremanja datoteke sa .jsp ekstenzijom. Takva vrsta datoteke sadrži kod koji može da se izvrši na serverskoj strani i potencijalno efektivno preuzme kontrolu nad serverom. JSP (Java Server Page) je tehnologija serverske strane koja služi za keiranje dinamičkog web sadržaja. Pomoću HTML tagova i JSP tagova za ubacivanje Java koda u HTML stranice, kreiraju se web aplikacije. Imajući ovo u vidu jasno je zašto je potrebno spriječiti .jsp datoteke da se ubace na serversku strani aplikacije. Na Slici 1. prikazano je da je otpremanje .jsp datoteke bilo neuspješno, server j evratio grešku Unsupported Media Type.

<img width="800" alt="Screenshot 2024-02-25 174951" src="https://github.com/Ruzica74/sigurnost/assets/84454813/4bb31fb1-f44b-4bb2-a80c-c1e98b3d9e29">

Slika 1.




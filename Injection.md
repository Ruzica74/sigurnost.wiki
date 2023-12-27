# Injection
### Šta je injection?
***
Injection predstavlja vrstu ranjivosti u kojoj se ubacuju u sistem nepovjerljivi podaci ili komande, koje mogu da dovedu do neuobičajenog ponašanja aplikacije, sa malicioznim posljedicama. Nastaju u situacijama kada maliciozni korisnik šalje podatke putem aplikacije ka pozadinskom sistemu (relaciona baza, NoSQL, ORM... ) koji mijenjaju semantiku originalne komande. Cilj je da pozadinski sistem izvrši izmjenjeni upit ili komandu. Problem nastaje ako sistem manipulativni ulaz tretira kao kod, te ga izvršava. Iz ove vrste napada najpoznatiji je SQL Injection, gdje se maliciozni SQL kod ubacuje preko ulaznih polja u web aplikaciji koja imaju interakciju sa bazom podataka. 

Od 2021. godine u ovu vrstu napada spada i Cross-site Scripting (XSS) napad, koji za cilj ima umetanje maliciozne skripte u web stranice koje će se dalje prikazivati drugim korisnicima. Skripte mogu dovesti do krađe korisničkih informacija, manipulacije web sadržaja ili izvršavanja aktivnosti u ime korisnika bez njihovog odobrenja.

***

### Opis mogućih problema (Error-based SQL Injection and Time-based Blind SQL Injection)

SQL je standardizovani jezik za pristupanje i upravljanje bazom podataka. SQL upiti služe za izvršavanje komandi kao što su dobijanje, ažuriranje, dodavanje i brisanje podataka. SQL (Structured Query Language) injection je tip napada kada napadač uspijeva da manipuliše ili ubacuje maliciozni SQL kod u upite baze podataka. SQLi napadi se uglavnom klasifikuju u tri vrste: In-band SQLi (klasični), Inferential SQLi (Blind) i Out-of-band SQLi. 

Klasični SQL napadi podrazumijevaju da napadač koristi isti komunikacioni kanal da izvrši napad i da dobije rezultate napada. Ova vrsta SQLi napada  je najzastupljenjija i dijeli se na dvije potkategorije: Error-based SQLi i Union-based SQLi. Union-based SQLi iskorištava SQL operator UNION, koji spaja više naredbi za odabir (SELECT) tako da se generiše jedinstven odgovor baze podataka. Namjera je da pored podataka koji trebaju da se dostave, odgovor sadrži i podatke koje napadač može da iskoristi. U Error-based SQLi napadu napadač pokušava da izazove grešku u bazi podataka, te da mu se ispiše poruka o toj grešci koju proizvodi baza podataka. Iz dobijene poruke može potencijalno da stekne znanje o strukturi baze podataka koja se koristi. 

Takav jedan napad izvršen je na aplikaciju Korisnici, koja se nalazi u sklopu DocumentSystem-a. Na Slici 1. je prikazan POST zahtjev za logovanje korisnika, koji kao korisničko ime šalje sledeće __"admin' AND 1=CONVERT(int, (SELECT @@version));"__. Input za korisničko ime je iskorišten za napad. Napadom se pokušalo doći do informacije koju verziju sistema za baze podataka koristi aplikacija. Pretpostavljeno je da postoji nalog sa korisničkim imenom admin. __"(SELECT @@version)"__ je upit koji vraća informaciju o verziji baze podataka. __"CONVERT(datatype, expression)"__ dio payload-a je funkcija koja treba da promijeni tip podatka expression u tip datatype, a pošto u primjeru informacija o verziji baze podataka pokušava da se konvertuje u int doći će do greške i generisaće se poruka o tome. __"1=CONVERT(int, ...)"__ je logički uslov koji osigurava da će se dio upita, koji stvara grešku, uvijek izvršiti jer će uslov biti uvijek ispunjen. Da je napad uspješno izvršen ispisala bi se poruka o grešci kao što je prikazana na Slici 2. Međutim, napad nije bio uspješan i vraćena poruka o grešci ne otkriva nikakve podatke o bazi podataka u tijelu odgovora, kao što je prikazano na Slici 1.

<img width="950" alt="Screenshot 2023-12-26 221118" src="https://github.com/Ruzica74/sigurnost/assets/84454813/c4b61536-2735-415b-93c0-02bd086d5db6">

Slika 1.

<img width="650" alt="Screenshot 2023-12-27 004127" src="https://github.com/Ruzica74/sigurnost/assets/84454813/845a3fab-409f-4f77-a52b-1e410aa8ae21">

Slika 2.

Blind SQLi napadi funkcionišu tako što napadač šalje različite payloade serveru i na osnovu njegovog odgovora i ponašanja pokušava da zadobije što više informacija o strukturi servera. Ova vrsta napada je spora, ali može biti veoma opasna. Napadač se oslanja na odgovor i obrasce ponašanja servera. Postoje dvije vrste napada: Boolean i Time-based. Prilikom Boolean napada napadač šalje SQL upit bazi podataka sa namjerom da aplikacija vrati rezultat. Rezultat će varirati od toga da li je upit tačan ili ne, te  će na osnovu toga informacije u HTTP odgovoru biti izmjenjene ili ostati iste. Napadač onda može da utvrdi da li je poruka generisala tačan ili netačan rezultat. Prilikom Time-based napada šalju se takvi upiti bazi da se izazivaju čekanje prije bilo kakvog odgovora. Napadač će na osnovu vremena koje je potrebno bazi da odgovori procijeniti da li je upit koji je poslat tačan ili ne, tj. da li je HTTP odgovor došao odmah nakon slanja zahtjeva ili je bilo potrebno neko vrijeme. Napadač je time došao do odgovora bez potrebe da izvuče konkretne podatke iz baze. Ovi napadi se zato i zovu "slijepi" jer se konkretni podaci ne prenose iz baze do napadača. 

Time-based napad je prikazan na Slici 3. Na aplikaciju Korisnici je pokušan napad koji u korisničkom imenu šalje __"' OR IF(1=1, SLEEP(5), 0); --"__, umjesto unošenja validne vrijednosti korisničkog imena. Dvije crtice na kraju upita služe da se ostatak upita, ako postoji, zakomentariše. Sa ovim upitom smo dobili da ako je navedeni uslov tačan __"(1=1)"__ desiće se kašnjenje u odgovoru za 5 sekundi. Na osnovu kašnjenja napadač će moći zaključiti da je uslov ispunjen. Kao i u prethodnom slučaju napad nije bio uspješno izvršen, te se kašnjenje nije desilo iako je uslov bio ispunjen.

<img width="950" alt="Screenshot 2023-12-26 194626" src="https://github.com/Ruzica74/sigurnost/assets/84454813/c1c32332-3fcb-4cd4-92fc-77d957c9b452">

Slika 3.

Treća vrsta SQLi napada je Out-of-band i koristi se kada napadač ne može da koristi isti komunikacioni kanal da izvrši napad i prikupi podatke proizvedene napadom. Ova tehnika se oslanja na mogućnost servera da kreira DNS ili HTTP zahtjeve da prenese podatke do napadača. Napadači je koriste u slučajevima kada prethodne dvije vrste napada nije moguće sprovesti. Da bi se upošte izveli Out-of-band napadi server baze podataka treba imati omogućena određena podešavanja.

### Posljedice mogućih problema

Error-based i Time-Based SQL napadi mogu imati razne posljedice po sistem, ali koliki je njihov doseg zavisi od cjelokupnog nivoa sigurnosti aplikacije i baze podataka, namjera napadača. 

Neki od potencijalnih efekata Error-based napada su otkrivanje informacija, identifikovanje verzije baze podataka, otkrivanje tabela i kolona, uticaj na rad aplikacije, DoS itd. Često se ovaj napad koristi da bi se saznalo više o strukturi baze podataka i šemi. Poruke o greškama, koje generiše baza podataka, mogu da otkrivaju informacije na osnovu kojih će napadač bolje da razumije dizajn baze podataka. Među informacijama koje se nalaze u porukama o grešci moguće je da se pojavi podatak o verziji baze podataka, te da olakša stvari napadaču tako što će da prilagodi svoje upite za tačno određenu verziju. Vrlo je moguće da za neke verzije baze podataka već postoje specifične ranjivosti, te i to može da iskoriti pri sledećem napadu. Podaci o nazivima kolona i tabela baze podataka, takođe, mogu da se otkriju iz poruka o greškama. To su ključni podaci za formulisanje upita koji ciljano izvlače ili manipulišu podacima. Uslijed velike količine upita, koji stvaraju greške, performanse aplikacije mogu se pogoršati. U nekim slučajevima slanjem ogromnog broja upita, koji će stvoriti grešku, može doći i do Denial of Service-a, tj. onemogućivanja usluge.

Efekti Time-based SQLi su slični kao kod Error-based napada, samo još treba pomenuti eskalaciju privilegija korisnika. Eksploatisanjem vremenskog kašnjenja u odgovoru napadač može saznati strukturu baze podataka, imena kolona, tabela i čak osjetljive podatke. Postepeno na osnovu uslova i vremenskog kašnjenja karakter po karakter napadač može rekonstruisati podatke osjetljive prirode. Ako je aplikacija povezana na bazu podataka sa nalogom koji ima veće korisničke privilegije, napadač tada ima mogućnost da dođe do neautorizovanih podataka ili da pokuša izvesti funkcionalnosti u nadležnosti administratora. Administratorski nalozi povezani na bazu podataka mogu ostvariti interakciju i sa OS-om, pod ograničenjima i privilegijama koje ima taj administratorski nalog. Postoje dva načina interakcije: čitanje i pisanje u sistemske datoteke na disku i direktno izvršavanje komandi. Time-based SQLi je pogodan da iskoristi opciju čitanja sistemskih datoteka, te tako pokuša saznati osjetljive podatke. Takođe, ovaj napad može utvrditi i verziju baze podataka, koja se koristi. Performanse aplikacije opadaju usljed vremenskih kašnjenja, a u ekstremnim slučajevima ako su kašnjenja značajna može doći i do Denial of Service-a. 

### Prevencija problema

Aplikacija Korisnici je na dobar način uradila prevenciju SQL injection napada. Preporučuje se izbjegavanje spajanja podataka iz korisničkog unosa sa ostatkom upita za bazu podataka. Važno je obratiti pažnju da se parametrizuju podaci, koji se koriste u upitima, i da se koriste pripremljene izjave. Upotrebom Spring Data repozitorijuma i metoda za upite izbjegava se i samo pisanje metoda. Spring Data automatski upravlja kreiranjem sigurnih upita na osnovu imena metoda i time se smanjuje rizik od SQL injection-a. Na Slici 4. se nalazi primjer metoda za upite koje su korištene u radu sa korisnicima aplikacije. Npr. __findByKorisnickoImeAndStatus__ metoda se koristi da se pronađu svi korisnici da proslijeđenim korisničkim imenom i statusom aktivnosti naloga.
  
<img width="650" alt="image" src="https://github.com/Ruzica74/sigurnost/assets/84454813/1c3697d2-1697-4a71-90e7-dad6681522f2">

Slika 4.

Takođe je poželjno da se vrši validacija korisničkog input-a prije nego što se upotrijebi u upitu. Na Slici 5. je prikazano da se koristi anotacija kojom se poručuje da sadržaj korisničkog imena i lozinke ne bi trebao biti prazan. Na Slici 6. se nalazi metoda iz kontrolera koja obrađuje podatke za prijavu korisnika u aplikaciju Korisnici, te se može vidjeti anotacija __@Valid__ koja će uticati na to da se provjeri validnost podataka koje prima funkcija kao argumente u odnosu na anotacije iz Slike 5.

<img width="350" alt="Screenshot 2023-12-27 022929" src="https://github.com/Ruzica74/sigurnost/assets/84454813/f34884dd-9bee-44d2-b092-e38ca121fcc6">

Slika 5.

<img width="650" alt="Screenshot 2023-12-27 023007" src="https://github.com/Ruzica74/sigurnost/assets/84454813/5defca32-941f-43c2-b5d3-f4ae5d25e8ee">

Slika 6.

U aplikaciji bi se trebalo popraviti prikazivanje stack trace-a u odgovoru sa greškom. Iako nisu bili sadržani podaci o bazi podataka, napadač potencijalno može da iskoristi te informacije za neke druge maliciozne radnje. Što manje podataka dostavimo napadaču, to će imati manje izvora da vrši eksploatacije. 

# Broken Access Control
### Šta je pokvarena kontrola pristupa?
***
Kontrola pristupa treba da obezbijedi da korisnici mogu da djeluju samo u okviru predviđenih aktivnosti, za koje su im prethodno dodijeljene dozvole. U slučaju da dođe do greške neovlašteni korisnik može da dođe u posjed osjetljivih informacija ili da vrši modifikovanje, brisanje ili dodavanje podataka. Pokvarena kontrola pristupa omogućava korisnicima sa nižim nivoom privilegija, ili bez ikakvih privilegija, da djeluju kao korisnici sa višim nivoima privilegija.

***

## 1. problem (Greške u implementaciji rola)

### Opis problema

U aplikaciji DocumentSystem postoje tri vrste korisnika klijent, administrator sistema i administrator dokumenata. Vrste korisnika predstavljaju njihove uloge (tj. role) unutar sistema (Slika 1). Na osnovu uloga korisnicima se dodijeljuju dozvole za aktivnosti, koje mogu da se vrše unutar aplikacije. Privilegije klijenta u okviru direktorijuma, što je trenutno od važnosti, jesu samo pregled, dok administrator dokumenata ima pravo da pregleda, briše, mijenja sadržaj i dodaje nove direktorijume. Na slikama ispod ovog pasusa ilustrovane su privilegije klijenata (Slika 2) i administratora dokumenata (Slika 3).

<img width="102" alt="Screenshot 2023-11-16 005358" src="https://github.com/Ruzica74/sigurnost/assets/84454813/f8e85299-ed0b-4754-b260-3bd493e5497a">

(Slika 1.)

<img width="959" alt="korisnik" src="https://github.com/Ruzica74/sigurnost/assets/84454813/fc1486ec-9a5b-4de7-88d8-0afcac0227af">

(Slika 2.)

<img width="960" alt="Screenshot 2023-11-15 233544" src="https://github.com/Ruzica74/sigurnost/assets/84454813/3560d822-1d52-4570-a608-14597ffa89dc">

(Slika 3.)

Ukoliko se maliciozni korisnik uloguje pod nalogom sa privilegijama klijenta i vidi prethodno korišteni URL, koji je koristio administrator dokumenata, može pokušati da pristupi toj stranici. Propust koji dozvoljava uspješno pristupanje stranici za dodavanje direktorijuma, namjenjenoj administratoru dokumenata, predstavlja olakšavajuću okolnost za malicioznog korisnika (Slika 4). Prije nego što se stranica prikazala na front-end strani aplikacije, nije urađena provjera role korisnika unutar sistema i time je omogućeno da svaki prethodno autorizovani korisnik ima pristup interfejsu za dodavanje direktorijuma.

<img width="957" alt="Screenshot 2023-11-15 231816" src="https://github.com/Ruzica74/sigurnost/assets/84454813/58470faa-8afb-43e6-bf04-a276c59fe912">

(Slika 4.)

Zatim, korisnik može pokušati da doda novi direktorijum. Uspješno dodavanje novog direktorijuma je prava opasnost, jer je maliciozni korisnik imao interakciju sa podacima, koji nisu u njegovoj nadležnosti. Kao što je prikazano na Slici 2 direktorijum folderKlijent1 je dodat u sistem, kao i direktorijumi, koji su nastali regularnim putem. Greška na back-end strani aplikacije omogućuje ovakvo ponašanje aplikacije. 

Prilikom startovanja aplikacije definišu se pravila funkcionisanja aplikacije, među njima se nalaze i pravila za pristupanja servisima aplikacije. To se vrši unutar configure funkcije, koja je prikazana na Slici 5. Može se vidjeti da se prvo kreiraju autoraziciona pravila. Autorizacija je proces kojim se utvrđuje da li autentifikovani korisnik ima pravo da izvrši neku aktivnost ili pristupi određenim podacima. Na Slici 6. pokazano je da se pravila preuzimaju iz JSON datoteke. U JSON datoteci je za svaki od endpoint-a naznačeno koja uloga ima pravo da pristupi tom endpointu. Na Slici 7. je prikazano da je dodavanje direktorijuma omogućeno rolama ADMIND i KLIJENT. Nepažnjom programera je i  klijentu data dozvola za dodavanje direktorijuma. 

<img width="537" alt="Screenshot 2023-11-27 010514" src="https://github.com/Ruzica74/sigurnost/assets/84454813/ef21e4ad-f803-45d6-a73f-974098832567">

(Slika 5.)

<img width="639" alt="Screenshot 2023-11-27 010557" src="https://github.com/Ruzica74/sigurnost/assets/84454813/4a3b667f-3ca2-44fa-8d7a-46ff900001e3">

(Slika 6.)

<img width="132" alt="Screenshot 2023-11-15 232441" src="https://github.com/Ruzica74/sigurnost/assets/84454813/828120f7-e461-4cec-965f-6ee4fbb377e3">

(Slika 7.)

### Posljedice problema

Posljedice greške u implementaciji po DocumentSystem jesu da korisnik, koji ima ulogu klijenta, i treba da može samo da pregleda direktorijume može i da kreira nove direktorijume, što je privilegija administratora dokumenata. Dolazi do direktne izmjene baze podataka i nema načina da se sazna ko je kreirao direktorijum, pošto ta informacija nije sačuvana. Na Slici 8. se može vidjeti kako izgleda ispis svih direktorijuma u bazi podataka i da nema načina da se utvrdi da li je direktorijum nastao nedozvoljenim radnjama klijenta ili na pravilan način od strane administratora dokumenata.

<img width="352" alt="Screenshot 2023-11-16 010150" src="https://github.com/Ruzica74/sigurnost/assets/84454813/44455ae7-7f59-4f73-9d00-8e9752bdca5e">

(Slika 8.)

### Rješenje problema

Da bi se spriječilo ovakvo ponašanje aplikacije na back-end strani rolama moraju se dodijeliti permisije na ispravan način. Dozvole za vršenje određenih GET, POST, PUT i DELETE zahtjeva ne smije imati niko drugi osim role, koja bi trebala da ih izvršava. 
Naravno, poželjno je da i na front-end strani konfiguracija bude ispravna, da bi se što manje olakšao zadatak malicioznim korisnicima. U ovom slučaju to je dozvola pristupa stranicama samo rolama za koje je namijenjena određena stranica.

## 2. problem (Korištenje JWT tokena nakon odjave korisnika)

### Opis problema

U aplikaciji DocumentSystem je za praćenje sesije korisnika korišten JWT token. JWT token je često korištena metoda u autentifikaciji i autorizaciji između web aplikacija i API-ja. JSON Web Token se sastoji od tri dijela: zaglavlja, tijela i potpisa. Zaglavlje se obično sastoji od dva dijela, gdje je rečeno koji algoritam je korišten za potpis i koja vrsta tokena je u pitanju. U tijelu se nalaze tvrdnje, obično o korisniku. Neke bitne informacije kao što su korisničko ime, koju ulogu u sistemu ima u datom sistemu i šta god je još potrebno za aplikaciju. U ovom konkretnom slučaju se nalaze informacije o ID-ju korisnika, korisničko ime korisnika, rola korisnika i vrijeme isticanja tokena. Nakon toga se nalazi potpis, koji se pravi tako što se enkodovana prethodna dva segmenta (zaglavlje i tijelo) potpisuju sa ključem od strane algoritma navedenog u zaglavlju. Obično se za potpisivanje koriste neki od ova dva algoritma HMAC SHA256 ili RSA. HMAC (Hash-Based Message Authentication Codes) algoritmi predstavljaju grupu simetričnih algoritama, koji koriste kriptografske hash funkcije kao što je SHA256 ili SHA512. Jačina algoritma zavisi od jačine hash algoritma koji se koristi, a u slučaju ove aplikacije to je SHA512. Ako je potrebna još veća zaštita onda se mogu koristiti asimetrični algoritmi u sklopu JWT, kao što je RSA. 
Nakon autentifikacije korisnikanjegov JWT token za praćene sesije se čuva i na korisničkoj strani. Na osnovu njega može da se predstavi serverskoj strani i pristupa određenim servisima. Svaki token ima predodređeno vrijeme trajanja, tj. koliko dugo može korisnik da pristupa serverskoj strani bez potrebe za ponovnom autentifikacijom. Ako se korisnik izloguje iz aplikacije, a njegov token je jos neko vrijeme validan to ostavlja mogućnost korištenja, tj. da napadač vrši akcije koje su bile dostupne tom korisniku. Napadač ako dođe u posjed tokena dok je još uvijek validan, da li time što se token skladišten na neadekvatan način kao što je local storage, koji je dostupan JavaScript kodu, ili neki drugi, može da iskoristi taj token i predstavlja se kao taj korisnik a da nije morao da sazna ni korisničko ime i lozinku.

### Posljedice problema

Napadač, koji nije uopšte ni autentifikovan na aplikaciji ni autorizovan ni za jednu aktivnost, može da vrši nedozvoljene radnje unutar aplikacije, te da dođe do određenih informacija, piše, briše ili mijenja podatke u bazi podataka. Ograničenja napadača unutar aplikacije su jednaka ograničenjima koja ima korisnik čiji token je uzeo napadač. Još jedan ograničavajući faktor predstavlja vrijeme trajanja tokena. Ono može da zavisi i da da napadaču nekoliko minuta do nekoliko sati. Ne preporučuje se da token bude validan duže od tog perioda. 
Na Slici 9. prikazan je token korinika koji se ulogovao u aplikaciju i zatim izlogovao. Njegov token je bio validan još neko vrijeme i može se zloupotrijebiti. Na Slici 10. je prikazan uspješan get zahtjev kreiran u Postmanu u ka back-endu aplikacije DocumentSystem sa tokenom korisnika, koji se izlogovao iz aplikacije.

<img width="953" alt="Screenshot 2023-11-28 011307" src="https://github.com/Ruzica74/sigurnost/assets/84454813/f1b87730-a198-4937-9302-58fcf3cf03d1">

(Slika 9.)

<img width="386" alt="Screenshot 2023-11-28 011542" src="https://github.com/Ruzica74/sigurnost/assets/84454813/0a3c47bb-d767-4c5d-80ed-c4ea036b8406">

(Slika 10.)

### Rješenja problema

Postoji više načina da se smanji vjerovatnoća dešavanja ovog problema ili da se riješi u potpunosti, ali sa nekim drugim sigurnosnim izazovima. Prvi metod jeste da se odredi relativno kratko vrijeme trajanja JWT tokena. Tada napadač ne raspolaže velikim vremenskim periodom i time se smanjuje šteta koju može da nanese ili se eliminiše uopšte mogućnost napada. Drugi metod je pravljenje crnih lista za tokene. Ideja je da kada se korisnik izloguje iz aplikacije da se njegov token stavlja na crnu listu. Crna lista se čuva na serverskoj strani i svaki put kada server dobija token od korisnika provjerava se da li je taj token na crnoj listi ili ne. Ako je token na crnoj listi, komunikacija između klijenta i servera se neće odvijati uspješno. Ovaj metod je pogodan za manje do srednje aplikacije, jer treba voditi računa o čuvanju crne liste i uklanjanju tokena nakon što im prođe rok trajanja. Treće rješenje jeste mehanizam osvježavanja tokena. Kada se korisnik inicijalno uloguje u aplikaciju pored tokena za autentifikaciju, sada dobija i token za osvježavanje koji ima duži rok trajanja od autentifikacionog tokena. Na taj način kada istekne rok trajanja autentifikacionog tokena, korisnik ne mora opet da se predstavi aplikaciji i potvrdi svoj identitet već se novi token dobavlja prije nego što istekne stari token, na osnovu tokena za osvježavanje. Kada server potvrdi da je token za osvježavanje validan izdaje se novi token korisniku i ovaj proces može da se ponavlja sve dok važi token za osvježavanje. Ovaj pristup ima i svoje mane kao što su potreba za čuvanje dva tokena i ako napadač dođe u posjed tokena za osvježavanje posljedice mogu biti gore. Napadaču je time omogućeno da izdaje autentifikacione tokene na duži vremenski period, kao što je nekoliko dana.

## 3. problem (Greška u implementaciji endpointa)

### Opis problema

Jedna od funkcionalnosti DocumentSystema jeste da bilježi kada se u sistemu obriše direktorijum ili datoteka. Brisanje direktorijuma može da vrši administrator dokumenata, dok brisanje datoteka mogu da vrše i administrator dokumenata i klijent. Administrator sistema je jedini koji ima uvid u logove i vrši kontrolu aktivnosti, koje se dešavaju unutar aplikacije. U slučaju ove aplikacije brisanje datoteke ili direktorijuma i bilježenje tih aktivnosti je posmatrano kao dvije operacije i napravljeni su odvojeni endpointi za svaku od njih. Problem nastaje u tome što je kreiran nepotreban ulaz u aplikaciju, tj. endpoint za dodavanje logova, i omogućeno je da se on zloupotrijebi. Rećemo da je korisnik obrisao datoteku, redoslijed događaja je sleći: šalje se DELETE zahtjev ka back-end strani, nakon toga na klijentskoj strani se provjerava da li je uspješno izvršeno brisanje i ako jeste, klijentska strana šalje POST zahtjev za dodavanje novog loga. Što znači da je kreiran endpoint za dodavanje logova kojem mogu da pristupe administrator dokumenata i klijent. Kontroler u kojem se vrši obrada zahtjeva za dodavanje logova je prikazan na Slici 11, a pravilo na osnovu kojeg se dozvoljavaju pristupi određenim rolama sistema je prikazano na Slici 12. 


<img width="530" alt="Screenshot 2023-11-30 013917" src="https://github.com/Ruzica74/sigurnost/assets/84454813/ade57dd2-cfcc-42e5-85a7-787bf3809559">

(Slika 11.)

<img width="272" alt="Screenshot 2023-11-30 004849" src="https://github.com/Ruzica74/sigurnost/assets/84454813/271eb8df-6fbf-4e59-952a-ae4729ee4b61">

(Slika 12.)

## Posljedice problema

Posljedica kod kreiranja ovakvog načina unošenja logova jeste što autentifikovan korisnik, koji ima rolu korisnika ili administratora dokumenata, može bez ikakvih problema da kreira logove brisanja datoteka ili direktorijuma, koji se upošte nisu desili, i da stavi da je to uradio bilo koji korisnik sistema. Potencijalni ulogovani maliciozni korisnik sistema sve potrebne informacije može da pronađe čak i na alatu za razvoj unutar pregledača i da pošalje zahtjev direktno na back-end. Na Slici 13. je prikazan POST zahtjev, koji je poslat sa JWT tokenom prethodno regularno ulogovanog klijenta, za brisanje datoteke, koje se nikad nije desilo. Podaci su izmjijenjeni u bazi podataka od strane malicioznog korisnika, zbog pogrešne implementacije. Na Slici 14. se može vidjeti upisana zabilješka brisanja datoteke, koja je napravljena zahtjevom iz Slike 13. Dodavanje logova je aktivnost koja je trebala da se vrši automatski i za koju ni jedan korisnik ne bi trebao da ima autorizaciju. 

<img width="650" alt="Screenshot 2023-11-30 181508" src="https://github.com/Ruzica74/sigurnost/assets/84454813/5db50c92-ea5a-49cf-8703-85caf67d4ed2">

(Slika 13.)

<img width="370" alt="Screenshot 2023-11-30 181533" src="https://github.com/Ruzica74/sigurnost/assets/84454813/6292bfe5-fce3-4abf-8e4d-ee4e48a20fb1">

(Slika 14.)

## Rješenje problema

Ispravan način da se izvrši bilježenje brisanja datoteka ili direktorijuma jeste iz samog kontrolera, koji obrađuje zahtjev za brisanje datoteke ili direktorijuma. Automatizovanje ove radnje bi riješilo konkretno problem u aplikaciji. Izvršavanje kreiranja logova bi ostalo na back-end strani i ni jedan korisnik ne bi imao uopšte način da napravi log. Aplikacija bi trebala da ima minimalan broj endpointa, koji obezbjeđuju njeno normalno funkcionisanje. Svaki endpoint je jedan vise ulaz u aplikaciju o čijoj bezbjednosti i održavanju treba voditi računa. Posebno treba obratiti pažnju da se ne daju dozvole korisnicima za radnje, koje oni direktno i ne bi trebalo da izvršavaju. Ako je korisnik maliciozan i postane svjestan skrivenih aktivnosti koje može da izvrši, ništa ga ne sprječava da zloupotrijebi te funkcionalnosti. To dovodi do zaključka da korisniku treba dati minimalne privilegije u okviru aplikacije, tako da može da izvrši samo ono što je neophodno i ništa više.


# Broken Access Control
### Šta je pokvarena kontrola pristupa?
***
Kontrola pristupa treba da obezbijedi da korisnici mogu da djeluju samo u okviru predviđenih aktivnosti, za koje su im prethodno dodijeljene dozvole. U slučaju da dođe do greške neovlašteni korisnik može da dođe u posjed osjetljivih informacija ili da vrši modifikovanje, brisanje ili dodavanje podataka. Pokvarena kontrola pristupa omogućava korisnicima sa nižim nivoom privilegija, ili bez ikakvih privilegija, da djeluju kao korisnici sa višim nivoima privilegija.
### Opis problema

***
U aplikaciji DocumentSystem postoje tri vrste korisnika klijent, administrator sistema i administrator dokumenata. Vrste korisnika predstavljaju njihove uloge (tj. role) unutar sistema. Privilegije klijenta u okviru aktivnosti na temu direktorijuma, što je trenutno od važnosti, jesu samo pregled, dok administrator dokumentata ima pravo da pregleda, briše, mijenja sadržaj i dodaje nove direktorijume. Na slikama ispod ovog pasusa ilustrovane su privilegije klijenata (Slika 1) i administratora dokumenata (Slika 2).

<img width="959" alt="korisnik" src="https://github.com/Ruzica74/sigurnost/assets/84454813/fc1486ec-9a5b-4de7-88d8-0afcac0227af">

(Slika 1.)

<img width="960" alt="Screenshot 2023-11-15 233544" src="https://github.com/Ruzica74/sigurnost/assets/84454813/3560d822-1d52-4570-a608-14597ffa89dc">

(Slika 2.)

Ukoliko se korisnik uloguje pod nalogom sa privilegijama klijenta i vidi prethodno korištenini URL, koji je koristio administrator dokumenata, može pokušati da pristupi toj stranici. Uspješno pristupanje stranici za dodavanje direktorijuma namjenjenoj administratoru dokumenata predstavlja prvi dio problema (Slika 3). 

<img width="957" alt="Screenshot 2023-11-15 231816" src="https://github.com/Ruzica74/sigurnost/assets/84454813/58470faa-8afb-43e6-bf04-a276c59fe912">

(Slika 3.)

Propust, koji je dozvolio ovakvo ponašanje aplikacije, nalazi se na frontend-u. Prije nego što se stranica prikazala, nije urađena provjera role korisnika unutar sistema i time je omogućeno da svako ima pristup interfejsu za dodavanje direktorijuma. 
Zatim, korisnik može pokušati da doda novi direktorijum. Uspješno dodavanje novog direktorijuma predstavlja drugi dio problema, koji je daleko opasniji, jer je korisnik imao interakciju sa podacima, koji nisu u njegovoj nadležnosti. Kao što je prikazano na Slici 1 direktorijum folderKlijent1 je dodat u sistem, kao i direktorijumi koji su nastali regularnim putem. Greška na backend strani aplikacije omogućuje ovakvo ponašanje aplikacije. Ukoliko uzmemo u obzir da su implementirane role (Slika 4), to znači da je nepažnjom i  klijentu data dozvola za dodavanje direktorijuma (Slika 5). 

<img width="102" alt="Screenshot 2023-11-16 005358" src="https://github.com/Ruzica74/sigurnost/assets/84454813/f8e85299-ed0b-4754-b260-3bd493e5497a">

(Slika 4.)

<img width="132" alt="Screenshot 2023-11-15 232441" src="https://github.com/Ruzica74/sigurnost/assets/84454813/828120f7-e461-4cec-965f-6ee4fbb377e3">

(Slika 5.)

Dva propusta su dovela do konkretnih nedozvoljenih djelovanja korisnika, koja su mogla biti spriječena u slučaju da bar jedna od grešaka u implementaciji nije napravljena.

### Posljedice problema

***

 Posljedice grešaka u implementaciji po DocumentSystem jesu da korisnik, koji ima ulogu klijenta, i treba da može samo da pregleda direktorijume može i da kreira nove direktorijume, što je privilegija administratora dokumenata. Dolazi do direktne izmjene baze podataka i nema načina da se sazna ko je kreirao direktorijum, pošto ta informacija nije sačuvana. Na Slici 6. se može vidjeti kako izgleda ispis svih direktorijuma u bazi podataka i da nema načina da se utvrdi da li je direktorijum nastao nedozvoljenim radnjama klijenta ili na pravilan način od strane administratora dokumenata.

<img width="352" alt="Screenshot 2023-11-16 010150" src="https://github.com/Ruzica74/sigurnost/assets/84454813/44455ae7-7f59-4f73-9d00-8e9752bdca5e">

(Slika 6.)

### Rješenje problema

***

Da bi se spriječila pokvarena kontrola pristupa postoji više koraka. Potrebno je prvo na fontend-u onemogućiti pristup stranici za dodavanje direktorijuma svim korisnicima aplikacije. Pristup bi trebao da se ograniči samo na administratore dokumenata. Ovo bi trebalo da vrijedi i za sve ostale stranice, kojima bi trebalo da imaju pristup samo određena grupa korisnika. Nakon toga, na backend strani permisije rolama moraju se dodijeliti na ispravan način. Dozvole za vršenje određenih GET, POST, PUT i DELETE zahtjeva ne smije imati niko drugi osim role, koja bi trebala da ih izvršava.
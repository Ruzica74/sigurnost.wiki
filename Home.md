# Broken Access Control
### Šta je pokvarena kontrola pristupa?
***
Kontrola pristupa treba da obezbijedi da korisnici mogu da djeluju samo u okviru predviđenih aktivnosti, za koje su im prethodno dodijeljene dozvole. U slučaju da dođe do greške neovlašteni korisnik može da dođe u posjed osjetljivih informacija ili da vrši modifikovanje, brisanje ili dodavanje podataka. Pokvarena kontrola pristupa omogućava korisnicima sa nižim nivoom privilegija, ili bez ikakvih privilegija, da djeluju kao korisnici sa višim nivoima privilegija.
### Opis problema

***
U aplikaciji DocumentSystem postoje tri vrste korisnika klijent, administrator sistema i administrator dokumenata. Vrste korisnika predstavljaju njihove uloge (tj. role) unutar sistema (Slika 1). Na osnovu uloga korisnicima se dodijeljuju dozvole za aktivnosti, koje mogu da se vrše unutar aplikacije. Privilegije klijenta u okviru aktivnosti na temu direktorijuma, što je trenutno od važnosti, jesu samo pregled, dok administrator dokumentata ima pravo da pregleda, briše, mijenja sadržaj i dodaje nove direktorijume. Na slikama ispod ovog pasusa ilustrovane su privilegije klijenata (Slika 2) i administratora dokumenata (Slika 3).

<img width="102" alt="Screenshot 2023-11-16 005358" src="https://github.com/Ruzica74/sigurnost/assets/84454813/f8e85299-ed0b-4754-b260-3bd493e5497a">

(Slika 1.)

<img width="959" alt="korisnik" src="https://github.com/Ruzica74/sigurnost/assets/84454813/fc1486ec-9a5b-4de7-88d8-0afcac0227af">

(Slika 2.)

<img width="960" alt="Screenshot 2023-11-15 233544" src="https://github.com/Ruzica74/sigurnost/assets/84454813/3560d822-1d52-4570-a608-14597ffa89dc">

(Slika 3.)

Ukoliko se maliciozni korisnik uloguje pod nalogom sa privilegijama klijenta i vidi prethodno korišteni URL, koji je koristio administrator dokumenata, može pokušati da pristupi toj stranici. Propust koji dozvoljava uspješno pristupanje stranici za dodavanje direktorijuma, namjenjenoj administratoru dokumenata, predstavlja olakšavajuću okolnost za malicioznog korisnika (Slika 4). Prije nego što se stranica prikazala na front-end strani aplikacije, nije urađena provjera role korisnika unutar sistema i time je omogućeno da svaki prethodno autorizovani korisnik ima pristup interfejsu za dodavanje direktorijuma.

<img width="957" alt="Screenshot 2023-11-15 231816" src="https://github.com/Ruzica74/sigurnost/assets/84454813/58470faa-8afb-43e6-bf04-a276c59fe912">

(Slika 4.)

Zatim, korisnik može pokušati da doda novi direktorijum. Uspješno dodavanje novog direktorijuma je prava opasnost, jer je maliciozni korisnik imao interakciju sa podacima, koji nisu u njegovoj nadležnosti. Kao što je prikazano na Slici 2 direktorijum folderKlijent1 je dodat u sistem, kao i direktorijumi koji su nastali regularnim putem. Greška na back-end strani aplikacije omogućuje ovakvo ponašanje aplikacije. 

Prilikom startovanja aplikacije definišu se pravila funkcionisanja aplikacije, među njima se nalaze i pravila za pristupanja servisima aplikacije. To se vrši unutar configure funkcije, koja je prikazana na Slici 5. Može se vidjeti da se prvo kreiraju autoraziciona pravila. Autorizacija je proces kojim se utvrđuje da li autentifikovani korisnik ima pravo da izvrši neku aktivnost ili pristupi određenim podacima. Na Slici 6. pokazano je da se pravila preuzimaju iz JSON datoteke. U JSON datoteci je za svaki od endpoint-a naznačeno koja uloga ima pravo da pristupi tom endpointu. Na Slici 7. je prikazano da je dodavanje direktorijuma omogućeno rolama ADMIND i KLIJENT. Nepažnjom programera je i  klijentu data dozvola za dodavanje direktorijuma. 

<img width="537" alt="Screenshot 2023-11-27 010514" src="https://github.com/Ruzica74/sigurnost/assets/84454813/ef21e4ad-f803-45d6-a73f-974098832567">

(Slika 5.)

<img width="639" alt="Screenshot 2023-11-27 010557" src="https://github.com/Ruzica74/sigurnost/assets/84454813/4a3b667f-3ca2-44fa-8d7a-46ff900001e3">

(Slika 6.)

<img width="132" alt="Screenshot 2023-11-15 232441" src="https://github.com/Ruzica74/sigurnost/assets/84454813/828120f7-e461-4cec-965f-6ee4fbb377e3">

(Slika 7.)

### Posljedice problema

***

Posljedice grešaka u implementaciji po DocumentSystem jesu da korisnik, koji ima ulogu klijenta, i treba da može samo da pregleda direktorijume može i da kreira nove direktorijume, što je privilegija administratora dokumenata. Dolazi do direktne izmjene baze podataka i nema načina da se sazna ko je kreirao direktorijum, pošto ta informacija nije sačuvana. Na Slici 8. se može vidjeti kako izgleda ispis svih direktorijuma u bazi podataka i da nema načina da se utvrdi da li je direktorijum nastao nedozvoljenim radnjama klijenta ili na pravilan način od strane administratora dokumenata.

<img width="352" alt="Screenshot 2023-11-16 010150" src="https://github.com/Ruzica74/sigurnost/assets/84454813/44455ae7-7f59-4f73-9d00-8e9752bdca5e">

(Slika 8.)

### Rješenje problema

***

Da bi se spriječilo ovakvo ponašanje aplikacije na back-end strani rolama moraju se dodijeliti permisije na ispravan način. Dozvole za vršenje određenih GET, POST, PUT i DELETE zahtjeva ne smije imati niko drugi osim role, koja bi trebala da ih izvršava. Popravak ovakve greške zahtjeva sitnu promjenu. Naravno, poželjno je da i na front-end strani konfiguracija bude ispravna, da bi se što manje olakšao zadatak malicioznim korisnicima. U ovom slučaju to je dozvola pristupa stranicama samo rolama za koje je namijenjena određena stranica.
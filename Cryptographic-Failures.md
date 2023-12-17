# Cryptographic Failures
### Šta su kriptografski otkazi?
***
Kriptografija je tehnika koja proučava principe i metode šifrovanja podataka. Koristi za zaštitu osjetljivih informacija, kao i za osiguravanje integriteta, autentičnosti i povjerljivosti podataka. Ima ključnu ulogu u  zaštiti od raznih sigurnosnih rizika i potencijalnih zloupotreba. Kriptografski otkazi odnose se na slabosti ili ranjivosti u kriptografskim sistema, algoritmima ili implementacijama koje mogu ugroziti sigurnost šifrovanih podataka. 

Neki od najvećih problema koji dovode do kriptografskih otkaza su slabo upravljanje ključevima, korištenje slabih algoritama, greške u implementaciji, problemi sa generisanjem slučajnih brojeva, napadi na osnovu informacija dobijenih iz na osnovu fizičke implementacije kriptografskog sistema itd.

***

### Opis problema (Slabo upravljanje ključevima)

Kao što je rečeno već u prethodnoj stranici aplikacija DocumentSystem koristi JWT token da bi se vodila sesija sa korisnikom. Na Slici 1. je prikazano kako korisnik dobija token prilikom prijavljivanja na aplikaciju. Korisnik kada se prijavljuje u aplikaciju šalje korisničko ime i šifru, kada se potvrdi njegov identitek, korisnik je dobija pristup resursima aplikacije i dodjeljuje mu se token. On dalje sa tim tokenom može da korisi aplikaciju u okviru svojih prava. Svaki put kada se šalje zahtjev za određeni resurs ili vršenje akcije brisanja, dodavanja ili mijenjanja resursa prosljeđuje se token zajedno sa tim zahtjevom. Token je zaslužan za obezbjeđivanje autentifikacije i autorizacije aktivnosti. U slučaju aplikacije DocumentSystem postoji jedadn server i funkcionalnosti autorizacije i resursa su objedinjene na jednom mjestu.

<img width="600" alt="Screenshot 2023-12-16 225704" src="https://github.com/Ruzica74/sigurnost/assets/84454813/ea05988f-a28d-46f9-a77a-2d06a6b8024d">

Slika 1.

Zašto je uopšte JWT token zanimljiv kada se govori o kriptografskim otkazima, jeste zato što koristi određeni simetrični ili asimetrični algoritam za potpis svog sadržaja. Izgled jednog JWT tokena se može vidjeti na Slici 2. Prvi dio je zaglavlje koje ima dva dijela obično: koji je tip tokena, u ovom slučaju JWT i koji je algoritam korišten. U aplikaciji je korišten HMAC SHA512. Taj dio je enkodovan sa Base64Url 

![jwt-anatomy](https://github.com/Ruzica74/sigurnost/assets/84454813/e51030f4-7552-4da8-8c51-1d987b4a08e8)

Slika 2.


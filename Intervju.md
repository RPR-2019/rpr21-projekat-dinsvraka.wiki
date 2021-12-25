1. Da li korisnik treba da vidi koji su filmovi u ponudi i termine njihovog emitovanja?
2. Da li korisnik treba da ima mogucnost da izabere film i termin, a nakon toga da izabere sjediste u sali?
3. Da li kino mora imati vise dvorana, ili moze biti kino sa jednom dvoranom?
4. Da li korisnik nakon odabira sjedista u dvorani moze imati mogucnost da online kupi i kokice, hranu i slicno?
5. Da li mogu napraviti da je moguce samo izvrsiti samo rezervaciju svega sto sam nabrojao iznad, a da se placanje vrsi u kinu? Odnosno, da li moja aplikacija moze vrsiti samo rezervaciju sjedista, karata, hrane i pica? Ako je odgovor odrican, malo mi je onda nejasno kako da implementiram da mora odmah i da plati? U vezi s ovim pitanjem i je i sljedece.
6. Da li aplikacija mozda treba da bude za prodavaca na kasi u kinu, a ne za gosta kina, jer u tom slucaju je moguce napraviti i da se odmah placa a da se prodavacu ispise i koliki kusur treba vratiti nakon sto mu gost plati?
7. Da li treba napraviti sistem za obradu cijena kino ulaznica na način da se npr za projekcije koje traju preko 120min naplacuje +1KM ili da projekcije koje pocinju nakon 18:00 +2KM?
8. Da li kino sala treba imati pored obicnih sjedista i VIP sjedista, ljubavna sjedista, loze, krevete i sl. ili ne moram ulaziti u te sitnice?
9. Da li trebam implementirati i neke detalje poput popusta na vise od 4 ulaznice, skolske prijekcije, penzionere, studente itd?
10. Koje podatke korisnik mora unijeti pri koristenju aplikacije za kino?
11. Da li imate još neke posebne zahtjeve koje bi aplikacija morala da realizuje?

### Odgovori:
1. Da.
2. Da.
3. Kino mora imati bar 3 dvorane.
4. Da. - samo kokice i kolu.
5. Da. Ne treba implementirati placanje samo rezervisanje, placanje ce se vrstiti na licu mjesta (u kinu).
6. Aplikacija je za gosta kina.
7. Da. Također bi trebala aplikacija da računa popust od 30% ukoliko je kupac student.
8. Samo obicna sjedista su dovoljna.
9. Da, penzionere i studente 30%, i 20% na sve ulaznice ako je kupovina preko 4 ulaznice.
10. Korisnik mora imati svoj profil na kojem može editovati ime, prezime, email, datum rodjenja (zbog popusta), student(DA/NE takodjer zbog popusta), username i password.
11. Aplikacija mora imati početni prozor za Log in sa 2 input polja za username i password.
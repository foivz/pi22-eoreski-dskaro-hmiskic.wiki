# SADRŽAJ


# 1. SPECIFIKACIJA ZAHTJEVA

## 1.1 UVOD
Aplikacija PharmaTech osmišljena je kako bi pružila potporu poduzećima u farmaceutskoj industriji, specifičnije ljekarnama. Također, osmišljene su osnovne funkcije kao prijava i autentifikacija korisnika te funkcije od pregleda i ispisa lijekova iz baze podataka do njihovog naručivanja i zaprimanja u bazu podataka. Mogu se istaknuti i funkcije kao što je izrada izvješća te upravljanje korisničkim računima. Korisnici ove aplikacije bili bi zaposlenici ljekarne kao obični korisnici i voditelj kao administrator određene jedinice. U poglavlju tehničke dokumentacije jasnije će biti opisan funkcionalni i nefunkcionalni korisnički zahtjevi te svrha i opseg dokumenta.

### 1.1.1 SVRHA
Svrha specifikacije korisničkih zahtjeva je opis onoga što će softver raditi i kako se očekuje da će raditi. Tehnička dokumentacija opisuje funkcionalnosti aplikacije te uloge i specifikaciju dizajna, odnosno izgled i upotrebljivost softvera. Također opisuje funkcionalnost koju proizvod treba da ispuni potrebe korisnika, ali i naručitelja. Ovaj bi dokument trebao prikazati potpunu sliku cijelog projekta. Definiranjem ciljeva projekta zajedno sa specifikacijama korisničkih zahtjeva lakše je popločiti put za završetak samog projekta, a zato je potrebno da ovaj dokument razumiju i čitaju članovi projektnog tima koji su odgovorni za izradu projekta i dokumentacije, ali i sami naručitelji aplikacije.

### 1.1.2 OPSEG
Aplikacija PharmaTech potpuno je novo softversko rješenje osmišljeno i usmjereno na pružanje potpore ljekarnama, a pridodalo bi mnogobrojne funkcionalnosti te bi korisnicima olakšalo pregled i pretraživanje lijekova. Također bi ubrzalo proces provođenja inventure, naručivanja lijekova te njihovog zaprimanja pomoću baze podataka za koju postoji mogućnost kreiranja, čitanja, ažuriranja i brisanja lijekova. Aplikacija PharmaTech koristila bi se u svrhe naručivanja i zaprimanja lijekova, kreiranja izvješća, odnosno statistike vezane za lijekove. Ovu aplikaciju neće koristiti kupci lijekova u trgovini, nego zaposlenici ljekarne koji ne bi imali potrebu telefonskim putem zvati dobavljača lijekova i dogovaranja sastanaka. Korištenjem aplikacije PharmaTech efikasnije bi se izvršavale svakodnevne aktivnosti u poslovanju ljekarne kao i njeno vođenje i upravljanje.

### 1.1.3 DEFINICIJE, AKRONIMI, SKRAĆENICE
U ovom će poglavlju biti definirani osnovni pojmovi, akronimi i skraćenice koji se koriste u specifikaciji, a koji su potrebni da bi se moglo ispravno razumjeti dokument specifikacije korisničkih zahtjeva.
-	PharmaTech – naziv softverskog rješenja
-	Korisnik – krajnji korisnik aplikacije koji nema potpune ovlasti nad aplikacijom, odnosno zaposlenik ljekarne
-	Administrator – također krajnji korisnik aplikacije, ali ima potpune ovlasti nad aplikacijom

### 1.1.4 STRUKTURA DOKUMENTA
Nastavak dokumenta sadržava poglavlja: perspektiva proizvoda, funkcije proizvoda i karakteristike korisnika te će biti opisan detaljan prikaz funkcionalnosti.

## 1.2 OPIS APLIKACIJE
### 1.2.1 PERSPEKTIVA PROIZVODA
Aplikacija PharmaTech ovisna je o bazi podataka u kojoj se nalaze podaci poput naziva lijekova, potrebnih recepata, cijena, količina na zalihi, roka trajanja proizvoda, nabavne cijene itd. Baza podataka je nužna za svakodnevan rad aplikacije. Aktivnosti na aplikaciji od krajnjeg korisnika dovode do ažuriranja baze podataka. Ukoliko krajnji korisnik odluči pregledati popis lijekova, iz baze podataka povući će informacije o zahtjevu. Sam rad aplikacije oslanja se na bazu podataka, stoga je potrebno da je baza podataka kvalitetno osmišljena i napravljena.

### 1.2.2 FUNKCIJE PROIZVODA
Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01 |Prijava  | Za pristup aplikaciji potrebno se autentificirati pomoću login funkcionalnosti. Korisnik se logira s podacima(korisničko ime i lozinka) koji su mu dodijeljeni od strane nadležne osobe. | Eva Oreški
F02 |Pregled lijekova  | Vidljiv ispis svih lijekova u bazi podataka, zalihe za svaki od njih, njihovo pretraživanje, sortiranje i filtriranje, pregled detaljnijeg opisa svakog lijeka... | Eva Oreški
F03 |Upravljanje lijekovima | Ova funkcionalnost omogućuje kreiranje, čitanje, ažurianje i brisanje lijekova iz baze podataka(CRUD operacije) | Eva Oreški
F04 |Inventura| Funkcionalnost koja omogućuje provedbu inventure, podatke o njenom izvršavanju- datum, vrijeme, odgovorna osoba, količina lijekova...| Hana Miškić
F05 |Narudžba lijekova  | Aplikacija će imati ugrađenu mogućnost naručivanja potrebnih lijekova koji nedostaju, to jest izrađivanje naružbenice popunjavanjem određenih podataka. | Hana Miškić
F06 |Zaprimanje  | Funkcionalnost zadužena za zaprimanje novih lijekova u bazu podataka, tj. novih zaliha lijekova. Pregled primki i kreiranje novih primki. |Hana Miškić
F07 |Kreiranje računa  |Pomoću ove funkcionalnosti možemo kreirati račun tako da dodajemo lijekove te određujemo količinu. Na kraju se izračunava ukupan iznos.| Dominik Škaro
F08 |Upravljanje zaposlenicima | Dodavanje novih zaposlenika/ ažuriranje podataka o zaposleniku.  | Dominik Škaro
F09 |Izvješća | Izvješća o zaradi i prodanim lijekovima, statistika o stanju na zalihi. Račun će također biti u obliku izvješća i bit će omogućeno generiranje PDF-a. | Dominik Škaro



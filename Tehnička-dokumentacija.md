

# 1. Specifikacija zahtjeva

## 1.1 Uvod
Aplikacija PharmaTech osmišljena je kako bi pružila potporu poduzećima u farmaceutskoj industriji, specifičnije ljekarnama. Također, osmišljene su osnovne funkcije kao prijava i autentifikacija korisnika te funkcije od pregleda i ispisa lijekova iz baze podataka do njihovog naručivanja i zaprimanja u bazu podataka. Mogu se istaknuti i funkcije kao što je izrada izvješća te upravljanje korisničkim računima. Korisnici ove aplikacije bili bi zaposlenici ljekarne kao obični korisnici i voditelj kao administrator određene jedinice. U poglavlju tehničke dokumentacije jasnije će biti opisan funkcionalni i nefunkcionalni korisnički zahtjevi te svrha i opseg dokumenta.

### 1.1.1 Svrha
Svrha specifikacije korisničkih zahtjeva je opis onoga što će softver raditi i kako se očekuje da će raditi. Tehnička dokumentacija opisuje funkcionalnosti aplikacije te uloge i specifikaciju dizajna, odnosno izgled i upotrebljivost softvera. Također opisuje funkcionalnost koju proizvod treba da ispuni potrebe korisnika, ali i naručitelja. Ovaj bi dokument trebao prikazati potpunu sliku cijelog projekta. Definiranjem ciljeva projekta zajedno sa specifikacijama korisničkih zahtjeva lakše je popločiti put za završetak samog projekta, a zato je potrebno da ovaj dokument razumiju i čitaju članovi projektnog tima koji su odgovorni za izradu projekta i dokumentacije, ali i sami naručitelji aplikacije.

### 1.1.2 Opseg
Aplikacija PharmaTech potpuno je novo softversko rješenje osmišljeno i usmjereno na pružanje potpore ljekarnama, a pridodalo bi mnogobrojne funkcionalnosti te bi korisnicima olakšalo pregled i pretraživanje lijekova. Također bi ubrzalo proces provođenja inventure, naručivanja lijekova te njihovog zaprimanja pomoću baze podataka za koju postoji mogućnost kreiranja, čitanja, ažuriranja i brisanja lijekova. Aplikacija PharmaTech koristila bi se u svrhe naručivanja i zaprimanja lijekova, kreiranja izvješća, odnosno statistike vezane za lijekove. Ovu aplikaciju neće koristiti kupci lijekova u trgovini, nego zaposlenici ljekarne koji ne bi imali potrebu telefonskim putem zvati dobavljača lijekova i dogovaranja sastanaka. Korištenjem aplikacije PharmaTech efikasnije bi se izvršavale svakodnevne aktivnosti u poslovanju ljekarne kao i njeno vođenje i upravljanje.

### 1.1.3 Definicije, akronimi, skraćenice
U ovom će poglavlju biti definirani osnovni pojmovi, akronimi i skraćenice koji se koriste u specifikaciji, a koji su potrebni da bi se moglo ispravno razumjeti dokument specifikacije korisničkih zahtjeva.
-	PharmaTech – naziv softverskog rješenja
-	Korisnik – krajnji korisnik aplikacije koji nema potpune ovlasti nad aplikacijom, odnosno zaposlenik ljekarne
-	Administrator – također krajnji korisnik aplikacije, ali ima potpune ovlasti nad aplikacijom

### 1.1.4 Struktura dokumenta
Nastavak dokumenta sadržava poglavlja: perspektiva proizvoda, funkcije proizvoda i karakteristike korisnika te će biti opisan detaljan prikaz funkcionalnosti.

## 1.2 Opis aplikacije
### 1.2.1 Perspektiva proizvoda
Aplikacija PharmaTech ovisna je o bazi podataka u kojoj se nalaze podaci poput naziva lijekova, potrebnih recepata, cijena, količina na zalihi, roka trajanja proizvoda, nabavne cijene itd. Baza podataka je nužna za svakodnevan rad aplikacije. Aktivnosti na aplikaciji od krajnjeg korisnika dovode do ažuriranja baze podataka. Ukoliko krajnji korisnik odluči pregledati popis lijekova, iz baze podataka povući će informacije o zahtjevu. Sam rad aplikacije oslanja se na bazu podataka, stoga je potrebno da je baza podataka kvalitetno osmišljena i napravljena.

### 1.2.2 Funkcije proizvoda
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

### 1.2.3 Karakteristike korisnika
U ovom su potpoglavlju opisane uloge za koje očekujemo da će koristiti aplikaciju PharmaTech, a to su zaposlenik ljekarne, u našem slučaju korisnik te voditelj ljekarne, odnosno administrator. Da bi mogli koristiti ostale funkcije aplikacije prvo se potrebno prijaviti u aplikaciju unosom korisničkog imena i lozinke. Autentifikacijom korisnika ili administratora otvara se mogućnost korištenja ostalih funkcionalnosti aplikacije, ovisno o ovlastima.
-	Administrator: uloga u aplikaciji koja ima najveće ovlasti, a važno je napomenuti da ima sve ovlasti uloge niže razine (korisnik). Za razliku od korisnika, administrator ima ovlasti kreiranja inventurnog lista i narudžbenice. Ima pristup funkciji upravljanja zaposlenicima gdje može dodati novog zaposlenika i dodijeliti mu određene atribute te može ažurirati postojeće (promjena korisničkog imena, lozinke, statusa)
-	Korisnik: uloga u aplikaciji čijim statusom upravlja administrator. Dok administrator može kreirati inventurni list i narudžbenicu, korisnik ih može samo čitati. Korisnik je zaposlenik ljekarne i mora biti iskusan i informatički pismen za upravljanjem aplikacije. Korisnik ima mogućnost prijave u aplikaciju, pregleda lijekova i njihova upravljanja (kreiranje, čitanje, ažuriranje i brisanje). Korisnik također ima mogućnost kreiranja primke u kojoj ručno uspoređuje artikle narudžbenice i primke. 

### 1.2.4 Potrebno znanje za korištenje aplikacije
Korištenje aplikacije PharmaTech od krajnjeg korisnika zahtijeva osnovna predznanja korištenja računala. Aplikacija i sam dizajn dovoljno su intuitivni i jednostavni za korištenje, a implementirana je i korisnička podrška, odnosno korisnička dokumentacija koja se smješta u sam programski proizvod i dostupna je tipkom F1, pri čemu se korisniku otvara ona dokumentacija koja se odnosi na kontekst u kojem je kliknut F1. Ukoliko krajnji korisnik i dalje ne može pronaći pomoć, pritiskom tipke F1 uz dokumentaciju prikazana je e-adresa korisničke službe putem koje se krajnji korisnik aplikacije može savjetovati o pomoći i daljnjem korištenju aplikacije.

## 1.3 Funkcionalni zahtjevi
Identifikator | F01
------------- | ---
Prijava i validacija korisnika | Funkcija zadužena za prijavu i validaciju korisnika u sustav. Prilikom pokretanja aplikacije potrebno se validirati. Validacija je moguća ukoliko se uneseno korisničko ime i lozinka poklapaju s onima u bazi podataka. Korisničko ime može se sastojati isključivo od slova, a lozinka se može sastojati od slova i brojeva. Ukoliko su uneseni krivi podaci, izbacuje se greška koja ukazuje na neuspješnost prijave, odnosno same validacije. 
Obrazloženje | Zahtjev je potreban kako bi se validiranom korisniku dala određena prava i ovlasti, bio on administrator ili korisnik.
Način provjere | Zahtjev je ispunjen ukoliko se nakon upisa korisničkog imena i lozinke klikom na gumb „Prijava“ otvori nova forma s izbornikom.
Prioritet [1-5] (1 najveći, 5 najmanji) | 1

Identifikator | F02
------------- | ---
Pregled lijekova | Funkcija zadužena za pregled lijekova i informacija o njima. Sustav će omogućiti ispis svih lijekova što podrazumijeva: naziv lijeka, je li za lijek potreban recept, cijena lijeka i količina na zalihi. Omogućeno je pretraživanje lijeka po imenu, sortiranje abecedno uzlazno i silazno po nazivu lijeka te filtriranje prema opciji je li za lijek potreban recept ili ne.
Obrazloženje | Zahtjev je potreban kako bi krajnji korisnik znao krucijalne informacije o lijekovima, kao što su naziv lijeka, njihova cijena, količina na zalihi i je li za određeni lijek potreban recept. 
Način provjere | Zahtjev je ispunjen ukoliko se na glavnom izborniku pritiskom na tipku „Pregled lijekova“ otvori forma s naslovom „Pregled lijekova“ u kojemu se nalaze podaci o određenim lijekovima.
Prioritet [1-5] (1 najveći, 5 najmanji) | 2

Identifikator | F03
------------- | ---
Upravljanje lijekovima | Funkcija zadužena za dodavanje, čitanje, ažuriranje i brisanje lijekova iz baze podataka. Korisnik bi prilikom dodavanja lijeka u bazu podataka unosio podatke o njegovom nazivu, jedinici mjere, roku trajanja, načinu primjene, potrebnom receptu, cijeni, nabavnoj cijeni i količini na zalihi. Ažuriranjem lijeka korisnik bi ažurirao gore navedene podatke, a čitanjem bi, uz dvostruki klik na lijek, vidio detaljnije podatke od onih koji se nalaze u formi „Pregled lijekova“. Klikom na „Izbriši lijek“ korisnik bi izbrisao taj lijek iz baze podataka.
Obrazloženje | Zahtjev je potreban kako bi krajnji korisnik znao detaljnije informacije o lijekovima, kako bi određene lijekove ažurirao te kako bi lijekove mogao brisati ili dodavati u bazu podataka. 
Način provjere | Zahtjev je ispunjen ukoliko se ispune svi navedeni uvjeti: 1. Dodavanje lijeka – dio je zadovoljavajući ukoliko se s forme „Pregled lijekova“ pritiskom na tipku „Dodaj lijek“ otvori forma „Dodaj lijek“ te ukoliko se s forme „Dodaj lijek“ ispunjavanjem navedenih tekstualnih polja i pritiskom na tipku „Dodaj“ ažurira popis lijekova na formi „Pregled lijekova“ s novo dodanim lijekom. 2. Čitanje lijeka – dio je zadovoljavajući ukoliko se dvostrukim klikom na određeni lijek u formi „Pregled lijekova“ pojavi nova forma „Detalji o lijeku“ s podacima o odabranom lijeku. 3. Ažuriranje lijeka – dio je zadovoljavajući ukoliko se s forme „Pregled lijekova“ pritiskom na tipku „Ažuriraj lijek“ otvori forma „Ažuriraj lijek“ te ukoliko se pritiskom na tipku „Ažuriraj“ unutar forme „Ažuriraj lijek“ ažuriraju podaci i informacije o lijeku iz forme „Detalji o lijeku“. 4. Brisanje lijeka - dio je zadovoljavajući ukoliko se na formi „Pregled lijekova“ iz popisa lijekova klikom miša odabere lijek te se on obriše iz iste tablice pritiskom na tipku „Izbriši lijek“.
Prioritet [1-5] (1 najveći, 5 najmanji) | 2

Identifikator | F04
------ | ---
Inventura | Funkcija zadužena za pregled inventura i kreiranje inventurnih listova. Iz glavnog izbornika klikom na gumb „Pregled inventura“ otvara se forma „Pregled inventura“ u kojoj je moguće vidjeti popis inventura, datum njihove provedbe i tko je inventuru proveo te stavke inventura ovisno o tome koja je trenutačno odabrana inventura. Omogućeno je kreiranje inventurnog lista pritiskom na tipku „Kreiraj inventurni list“ u koju bi se unosili podaci o tome tko provodi inventuru, stavke inventure i njihov naziv, količina te stvarna količina.
Obrazloženje | Zahtjev je potreban kako bi krajnji korisnik imao informacije o pregledu inventura i o tome tko ih je pregledavao te količine na skladištu na datum pregledavanja, ali i za kreiranje novog inventurnog lista.
Način provjere | Zahtjev je ispunjen ukoliko se na glavnom izborniku pritiskom na tipku „Pregled inventura“ otvori forma s naslovom „Pregled inventura“ u kojoj se nalaze podaci o provedenim inventurama te ukoliko se pritiskom na tipku „Kreiraj inventurni list“ otvori nova forma u kojoj je moguće dodavati stavke inventure na određeni datum i obrisati ju ili ažurirati.
Prioritet [1-5] (1 najveći, 5 najmanji) | 3

Identifikator | F05
------ | ---
Narudžba lijekova | Funkcija zadužena za naručivanje lijekova, odnosno pregled narudžbi i kreiranje novih narudžbenica. Sustav će omogućiti pregled narudžbi kojima bi bili prikazani: ID narudžbe, datum, naručitelj i dobavljač, ali i stavke narudžbe ovisno o tome koja je narudžba s popisa forme trenutno odabrana. Sustav također omogućava kreiranje novih narudžbenica koje bi se popunjavale podacima o naručitelju, datumu, dobavljaču te dodavanje stavki (lijekova), njihovih naziva, količina i cijena. Na kraju ispunjavanja korisnik ima mogućnost brisanja svih unesenih stavki  ili njezinih ažuriranja(nakon popunjavanje svake korisničke kontrole za unos stavki ili nakon što su se unijele sve stavke).
Obrazloženje | Zahtjev je potreban kako bi krajnji korisnik imao mogućnost pregleda izvršenih narudžbi te informacija o stavkama narudžbe, ali isto tako kreiranja nove narudžbenice preko koje bi naručivao lijekove.
Način provjere | Zahtjev je ispunjen ukoliko se na glavnom izborniku pritiskom na tipku „Pregled narudžbi“ otvori forma s naslovom „Pregled narudžbi“ u kojemu se nalaze podaci o određenim narudžbama te ukoliko se pritiskom na tipku „Kreiraj narudžbenicu“ otvori nova forma čijim se ispunjavanjem u popis narudžbi doda novo ispunjena narudžba s točnim podacima.
Prioritet [1-5] (1 najveći, 5 najmanji) | 3

Identifikator | F06
------ | ---
Narudžba lijekova | Funkcija zadužena za zaprimanje novih lijekova u bazu podataka(to jest novih zaliha lijekova), odnosno pregled primki i kreiranje novih primki. Sustav će omogućiti pregled primki kojima bi bili prikazani: ID, datum, zaprimatelj i dobavljač, ali i stavke primke ovisno o tome koja je primka s popisa forme trenutno odabrana. Sustav također omogućava pregled postojećih narudžbenica i stavki narudžbenica koje korisniku služe za usporedbu s dodanim stavkama primke. Ukoliko se stavke narudžbenice i stavke primke poklapaju lijekove je potrebno zaprimiti pritiskom na tipku „Zaprimi“.
Obrazloženje | Zahtjev je potreban kako bi krajnji korisnik imao mogućnost zaprimanja lijekova uspoređujući stavke postojeće narudžbenice i novo dodane stavke primke o nazivu lijeka s primljenom količinom.
Način provjere | Zahtjev je ispunjen ukoliko se na glavnom izborniku pritiskom na tipku „Pregled primki“ otvori forma s naslovom „Pregled primki“ u kojemu se nalaze podaci o određenim primkama te ukoliko se pritiskom na tipku „Kreiraj primku“ otvori nova forma čijim se ispunjavanjem u popis primki doda novo ispunjena primka s točnim podacima.
Prioritet [1-5] (1 najveći, 5 najmanji) | 3

Identifikator | F07
---------------- | --- 
Kreiranje računa | Funkcija zadužena za kreiranje računa. Sustav će omogućiti kreiranje računa u koji bi se dodavale stavke lijekova zajedno s njihovim nazivom, cijenom, količinom i iznosom, a na kraju bi pisao ukupan iznos računa u kunama. Pritiskom na tipku „Izdaj račun“ kreirat će se novi račun u bazi podataka, a u suprotnom klikom na tipku „Obriši lijek“ iz popisa lijekova obrisat će se trenutno odabrani lijek. Forma se zatvara pritiskom na tipku „Zatvori“.
Obrazloženje | Zahtjev je potreban kako bi krajnji korisnik aplikacije mogao izdati račun kupcu u poslovnici ljekarne.
Način provjere | Zahtjev je ispunjen ukoliko se na glavnom izborniku pritiskom na tipku „Kreiranje računa“ otvori forma s naslovom „Kreiraj račun“ čijim se popunjavanjem i pritiskom na tipku „Izdaj račun“  račun uspješno dodaje u bazu podataka( listu računa).
Prioritet [1-5] (1 najveći, 5 najmanji) | 3

Identifikator | F08
---------------- | --- 
Upravljanje zaposlenicima | Funkcija zadužena za dodavanje novih korisničkih računa zaposlenika ili ažuriranje postojećih. Funkcija dozvoljena ulozi administrator. Sustav će omogućiti pregled zaposlenika i njihovih podataka: ime i prezime, uloga, status, kontakt. Pritiskom na tipku „Dodaj zaposlenika“ otvara se nova forma u koju je moguće unijeti osnovne podatke o korisniku, ali i korisničko ime i lozinku koji će, ovisno o datoj ulozi, dati novom korisniku određene ovlasti u aplikaciji prilikom njihova korištenja u funkciji za prijavu i validaciju. Pritiskom na tipku „Ažuriraj korisnika“ moći će se mijenjati podaci o korisniku te uloga koja određuje ovlasti.
Obrazloženje | Zahtjev je potreban kako bi administrator mogao dodati novi korisnički račun za novog zaposlenika ili ažurirati postojeći račun te dati nekom korisniku određene ovlasti nad aplikacijom.
Način provjere | Zahtjev je ispunjen ukoliko se dodavanjem ili ažuriranjem zaposlenika ažurira i popis s podacima u formi „Pregled zaposlenika“.
Prioritet [1-5] (1 najveći, 5 najmanji) | 1

Identifikator | F09
---------------- | --- 
Izvješća| Funkcija zadužena za prikaz računa i izvješća o zaradi i prodanim lijekovima. Sustav će omogućiti pregled izdanih računa i ovisno o tome koji je račun trenutno odabran, sustav će omogućiti generiranje tog računa u PDF obliku. Sustav će omogućiti pregled statistike o mjesečnoj i tjednoj zaradi u kunama te pregled statistike o stanju na zalihama i najprodavanijim lijekovima prikazano grafički.
Obrazloženje | Zahtjev je potreban kako bi se omogućio pregled izdanih računa zajedno s određenim podacima te generirao račun u PDF obliku. Potreban je i da se vidi statistika prodanih lijekova te statistika o zaradi.
Način provjere | Zahtjev je ispunjen ukoliko se na glavnoj formi pritiskom na tipku „Izvješća“ otvori forma „Izvješća“ u kojoj je prikazan popis računa, a ovisno o tome koji je odabran, može generirati u obliku PDF-a na pritisak tipke „Generiranje PDF računa“.Također je vidljiv grafički prikaz, podaci o zaradi i stanju na zalihi.
Prioritet [1-5] (1 najveći, 5 najmanji) | 4

## 1.4 Nefunkcionalni zahtjevi

-	Performanse: Performanse aplikacije PharmaTech su mjerenja aplikacije prilikom odaziva u različitim situacijama, a cilj je da aplikacija u što kraćem vremenskom intervalu procesuira podatke i ima što kraće vrijeme odziva na radnje korisnika.
-	Sigurnost: Za korištenje aplikacije potrebno se validirati unosom ispravne kombinacije korisničkog imena i lozinke u svrhu zaštite korisničkih podataka i podataka aplikacije od neovlaštenog pristupa.
-	Dostupnost: Za korištenje aplikacije svaka funkcionalnost i usluge koje aplikacija pruža moraju biti dostupne u bilo kojem trenutku.
-	Dizajn: Korisničko sučelje treba biti prilagođeno potrebama korisnika, odnosno dizajn mora biti intuitivan i user-friendly kako bi se krajnji korisnik mogao što jednostavnije snaći. Korisnik u svakom trenutku korištenja aplikacije mora znati što će neka tipka ili napraviti.
-	Skalabilnost: Sustav mora biti sposoban podnijeti sve veću količinu posla dodavanjem resursa u sustav, odnosno pružiti tvrtkama potencijal rasta.

### 1.4.1 Izgled softvera

Za izgled aplikacije koristit ćemo formalan stil. Glavna boja koja će biti ukomponirana u dizajnu softvera će biti zelena boja. Izgled softvera će biti user-friendly odnosno neće biti teško razumijeti kako koristiti aplikaciju čak i pri prvom korištenju. Raspored elemenata će biti intuitivan te će se kroz cijelu aplikaciju voditi princip da je s lijeve strane gumb za zatvaranje forme na kojoj se obavlja funcionalnost, a s desne gumb za provođenje funkcionalnosti(npr. spremi, ažuriraj, dodaj…). Naslov aplikacije će biti vidljiv na formi za prijavu te na glavnoj formi aplikacije. Logo aplikacije, uz navedene forme na kojima se vidi naslov, je također prikazan na svim sekundarnim formama koje predstavljaju funkcionalnosti aplikacije PharmaTech.

# 2. Dizajn softverskog sustava

Svaki član tima odgovoran je za određeni dio dizajna softverskog sustava navedenog u README.md.
- Eva Oreški: Prijava, Pregled lijekova, Upravljanje lijekovima
- Hana Miškić: Inventura, Narudžba lijekova, Zaprimanje lijekova
- Dominik Škaro: Kreiranje računa, Upravljanje zaposlenicima, Izvješća


Slika ispod prikazuje ERA dijagram cijele aplikacije na kojoj se nalazi 15 tablica. Postoje različite vrste veza među tablicama koje će naknadno biti objašnjene.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/ERA_PharmaTech.png|alt=era-pharmatech]]

Slika ispod prikazuje Use Case dijagram koji prikazuje slučajeve korištenja za cijelu aplikaciju. Postoje dvije uloge: korisnik i administrator. Korisnik predstavlja običnog zaposlenika ljekarne, dok administrator predstavlja voditelja ljekarne. U daljnjem tekstu bit će detaljnije opisani slučajevi korištenja.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/UseCase_PharmaTech.png|alt=usecase-pharmatech]]

## 2.1 Prijava
U sljedećim će potpoglavljima detaljnije biti objašnjena funkcionalnost „Prijava“.
Prilikom pokretanja aplikacije prva forma koja se otvara je ona za prijavu korisnika u sustav. Ukoliko su upisani podaci ispravni, aplikacija preusmjerava korisnika na glavnu formu aplikacije na kojoj korisnik može birati dostupne funkcionalnosti.  S obzirom na unesene podatke(korisničko ime i lozinka) aplikacija određuje ulogu osobe koja se prijavila te se na temelju te uloge određuje koje funkcionalnosti su dostupne određenom korisniku. Ukoliko su upisani podaci neispravni, ispisuje se poruka koja obavještava korisnika o pogrešno unesenim podacima.

### 2.1.1 ERA dijagram
Funkcionalnost prijava koristi tri tablice – status, zaposlenik i uloga. Ove tablice su potrebne jer pri prijavljivanju aplikacija mora znati tko se prijavljuje odnosno koje funkcionalnosti su omogućene na temelju uloge korisnika. Tablice status i uloga su povezane s tablicom zaposlenik preko veze jedan naprema više.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/ERA_prijava.png|alt=era-prijava]]

### 2.1.2 Dijagram klasa
Dijagram klasa za funkcionalnost Prijava se sastoji od klasa Zaposlenik i Autentifikator te forma GlavnaForm i PrijavaForm. Prikazani su svi atributi i operacije koje će biti implementirane na istima.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/dijagram_klasa_prijava.png|alt=dijagram-klasa-prijava]]

### 2.1.3 Use Case dijagram 
Prikazan je Use Case dijagram za funkcionalnost prijava. Admin ima pristup svim funkcionalnostima kojima korisnik ima pristup.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/usecase_prijava.png|alt=usecase-prijava]]

### 2.1.4 Dijagram slijeda
Na dijagramu je prikazano međudjelovanje odnosno inetrakcija između sudionika (korisnika, klasa i baze podataka). Korisnik na početku unosi korisničko ime i lozinku te stišće na gumb Prijava. Zatim klasa Autentifikator vrši provjeru podataka koje je korisnik upisao tako da se šalje upit u bazu podataka koja vraća listu svih korisnika te njih uspoređuje s unesenim podacima iz forme za prijavu. Ukoliko klasa pronađe korisničko ime i lozinku koja se podudara s onima s forme, korisnika se proslijeđuje na glavnu formu aplikacije. U suprotnom se ispisuje poruka greške. 

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/Prijava_SD.png|alt=sd-prijava]]

### 2.1.5 Wireframes 
Osim dijagrama i ERA modela za jasno shvaćanje ove, a i svake druge funkcionalnosti, napravljeni su wireframe-ovi formi koje će biti implementirane. One prate sve do sada objašnjeno. Prva forma je ‘Prijava’, a druga je ‘Glavna forma’. Ispod su wireframe-ovi koji ih predstavljaju.

Forma za prijavu 

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_PrijavaForm.jpg|alt=wireframe-prijava]]

Forma Glavna forma

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_GlavnaForm.jpg|alt=wireframe-glavna]]

## 2.2 Pregled lijekova
U sljedećim će potpoglavljima detaljnije biti objašnjena funkcionalnost „Pregled lijekova“.
### 2.2.1 ERA dijagram
Funkcionalnost pregled lijekova koristi jednu tablicu – lijek. Tablica se sastoji od potrebnih atributa koji se uzimaju kako bi prikazali određene podatke o lijeku.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/ERA_pregled%20lijekova.png|alt=era-pregled-lijekova]]

### 2.2.2 Dijagram klasa
Dijagram klasa prikazuje klasu Lijek i formu PregledLijekovaForm. U klasama se nalaze atributi i operacije potrebne za realiziranje funkcionalnosti za pregled lijekova. Klase su povezane vezom asocijacije.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/dijagram_klasa_pregled_finalno.png|alt=dijagram-klasa-pregled-lijekova]]

### 2.2.3 UseCase dijagram
Prikazan je Use Case dijagram, dijagram slučajeva korištenja,  za pregled lijekova. Admin ima pristup svim funkcionalnostima kojima ima pristup i korisnik. Slučaj korištenja pregled lijekova je proširen ekstenzijama za pretragu lijekova, filtriranje lijekova i sortiranje lijekova.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/usecase_pregled_lijekova.png|alt=usecase-pregled-lijekova]]

### 2.2.4 Dijagram aktivnosti
Korisnik otvara formu za pregled lijekova nakon čega se dohvaća i prikazuje lista lijekova. Ova funkcionalnost obuhvaća mogućnost pretrage lijekova, njihovo sortiranje i filtriranje te opciju da se pregledaju detalji o lijeku koji nisu prikazani na početnom pregledu lijekova. Lijekovi se mogu sortirati uzlazno ili silazno po nazivu, a filtrirati se mogu na temelju toga je li potreban recept ili ne. Za detaljan pregled lijekova korisnik treba dva puta kliknuti na lijek u formi te se nakon toga otvara forma koja prikazuje detaljnije informacije o lijeku.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/Pregled_lijekova_AD.png|alt=ad-pregled-lijekova]]

### 2.2.5 Wireframes
Osim dijagrama i ERA modela za jasno shvaćanje ove, a i svake druge funkcionalnosti, napravljeni su wireframe-ovi formi koje će biti implementirane. One prate sve do sada objašnjeno. Prva forma je ‘Pregled lijekova’, a druga je ‘Detalji o lijeku’. Ispod su wireframe-ovi koji ih predstavljaju.

Forma Pregled lijekova

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_pregled_lijekova.jpg|alt=wireframe-pregled-lijekova]]

Forma Detalji o lijeku

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_detalji_o_lijeku.jpg|alt=wireframe-detalji-lijek]]

## 2.3 Upravljanje lijekovima
U sljedećim će potpoglavljima detaljnije biti objašnjena funkcionalnost „Upravljanje lijekovima“.

### 2.3.1 ERA dijagram
Funkcionalnost upravljanje lijekovima koristi tri tablice – lijek, lijeci i simptom. Tablice lijek i simptom su povezane preko tablice lijeci, koja se sastoji od dvokomponentnih primarnih ključeva id_lijek i id_simptom, kako bi se stvorila veza više naprema više. Nadalje, veze označavaju da jedan lijek može liječiti više simptoma te jedan simptom može liječiti više lijekova.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/ERA_pregled%20lijekova.png|alt=era-upravljanje-lijekovima]]

### 2.3.2 Dijagram klasa
Na dijagramu su prikazane klase Lijek, Lijeci i Simptom te klase formi PregledLijekovaForm, DodajLijekForm, DetaljiLijekaForm i AžurirajLijekForm. U svakoj klasi su prikazani atributi i operacije koje se koriste za realizaciju funkcionalnosti upravljanje lijekovima. Klase formi su povezane agregacijom dok su klase Lijek, Lijeci i Simptom povezane asoscijacijom (1 naprema više).

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/dijagram_klasa_lijekovi_finalno.png|alt=dijagram-klasa-upravljanje-lijekovima]]

### 2.3.3 Use Case dijagram
Prikazan je Use Case dijagram,to jest dijagram slučajeva korištenja, za upravljanje lijekovima. Admin ima pristup svim funkcionalnostima kao i korisnik. Korisnik komunicira s mogućim funkcionalnostima (dodavanje, ažuriranje i brisanje lijekova) preko gumbova za izvršavanje određenih funkcionalnosti, to jest slučajeva korištenja.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/usecase_upravljanje_lijekovima.png|alt=usecase-upravljanje-lijekovima]]

### 2.3.4 Dijagram aktivnosti
Korisniku je prikazana lista lijekova u bazi podataka. Korisnik može odabrati jednu od CRUD operacija-dodavanje novog lijeka, ažuriranje odabranog lijeka ili brisanje odabranog lijeka. Odabirom funkcionalnosti za dodavanje ili ažuriranje lijeka otvara se forma za željenu operaciju. Ukoliko korisnik odustane od odabrane funkcionalnosti, klikom gumba zatvara se forma te se podaci ne spremaju. Kako bi se kreirao novi lijek korisnik na određenoj formi treba kliknuti na gumb Dodaj dok za ažuriranje podataka o lijeku je potrebno na određenoj formi kliknuti na gumb Ažuriraj. Klikom na gumb Zatvori i na gumb Dodaj/Ažuriraj zatvara se novootvorena forma te se spremaju podaci ukoliko je tako naređeno.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/upravljanje_lijekovima_AD2.vpd.png|alt=ad-upravljanje-lijekovima]]

### 2.3.5 Wireframes
Osim dijagrama i ERA modela za jasno shvaćanje ove, a i svake druge funkcionalnosti, napravljeni su wireframe-ovi formi koje će biti implementirane. One prate sve do sada objašnjeno. Prva forma je ‘Pregled lijekova’, druga ‘Dodaj lijek’ i treća ‘Ažuriraj lijek’. Ispod su wireframe-ovi koji ih predstavljaju.

Forma Pregled lijekova

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_pregled_lijekova.jpg|alt=wireframe-pregled-lijekova]]

Forma Dodaj lijek

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_dodaj_lijek.jpg|alt=wireframe-dodaj-lijek]]

Forma Ažuriraj lijek

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_azuriraj_lijek.jpg|alt=wireframe-azuriraj-lijek]]

## 2.4 Inventura
U sljedećim će potpoglavljima detaljnije biti objašnjena funkcionalnost „Inventura“.
### 2.4.1 ERA dijagram
Na slici ispod vidljiv je ERA dijagram jednog dijela aplikacije. Označene tablice su dio dijagrama koji se koristi pri izvršavanju funkcionalnosti ‘Inventura’. To su tablice: inventura, stavka_inventure, zaposlenik i lijek. Svaka inventura može imati više lijekova te zato postoji tablica stavke_inventure. Veza od inventure prema stavki je 1:n. Stavka inventure je zapravo lijek i zato je povezana s tablicom lijek. Veza između njih 1:n. Također je potrebna tablica zaposlenik jer se mora znati tko provodi inventuru. Veza je 1:n jer jedan zaposlenik može provoditi više inventura, ali jednu inventuru provodi samo jedan zaposlenik.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/era_inventura.png|alt=Era invenutra]]

### 2.4.2 Dijagram klasa
Na sljedećoj slici prikazan je dijagram klasa koje se koriste pri obavljanju inventure. Za razliku od ERA dijagrama, osim klasa koje se i tamo spominju, na ovom dijagramu vidimo i klase koje će biti implementirane u samoj aplikaciji. Kao na primjer: klase koje su napravljene za forme ili za korisničke kontrole. Svaka klasa osim svog naslova, ima atribute koji će vjerno pratiti ono što se nalazi na formi, to jest atribute klasa (objekata) te metode koja svaka od klasa ima odnosno implementira.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/KlaseInventura.png|alt=Dijagram klasa invenutra]]

### 2.4.3 Use Case dijagram
Za daljni opis ove funkcionalnosti koristit ću Use Case dijagram za inventuru ili u ovom slučaju samo označeni dio ovog općenitijeg Use Case dijagrama. Na dijagramu je vidljivo da korisnik (“obični zaposlenik”) može pregledati sve inventure te kao ekstenziju toga sve stavke određene inventure. Ta dva slučaja korištenja su dostupna s forme za pregled inventura. Ako je trenutno ulogiran admin, u ovom slučaju voditelj ljekarne, on s te forme može otvoriti formu za kreiranje inventurnog lista. To će učiti tako da klikne na gumb ‘Kreiraj inventurni list’. Također još jedna ekstenzija koja je vidljiva na dijagramu je slučaj korištenja Ažuriranje stanja robe. Pri kreiranju i popunjavanju inventurnog lista, bit će implementirano da se stanja robe, to jest lijekova, također mijenjaju (stanje količine određenog lijeka na zalihi). 

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/usecase_inventura.png|alt=Use case invenutra]]

### 2.4.4 Dijagram aktivnosti 
U nastavku ću opisati jedan dijagram ponašanja, to jest dijagram aktivnosti. Na dijagramu postoje tri swimlane-a: admin, korisnik te sama aplikacija- PharmaTech. Ovdje je na detaljniji način prikazano koji sve koraci postoje pri izvršavanju funkcionlanosti inventure. Kao što je već prije navedeno, postoje dvije forme, prva koja se klikom na gumb otvara s glavne forme je forma za pregled. Druga koju samo admin može otvoriti s forme za pregled je forma za kreiranje inventurnog lista. U dva završna čvora, koja označavaju kraj dijagrama aktivnosti, ulaze samo aktivnosti ‘Zatvori formu’ . Jedan iz prve forme i drugi iz druge forme.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/dijagram_akt_inventura.png|alt=Dijagram aktivnosti invenutra]]

### 2.4.5 Dijagram slijeda
Nakon dijagrama aktivnosti, koji je predstavljao dijagram ponašanja, sljedeće ću opisati jedan dijagram međudjelovanja, to jest dijagram slijeda. Na dijagramu je prikazano kako klase ove funkcionlanosti međusobno komuniciraju. Korisnik će krenuti od glavne forme s koje dolazi do forme Pregled Inventura. Tamo osim što ima pregled svih završenih inventura može se kreirati i nova inventura, to jest inventurni list. Ono što se tu vidi,a nije se vidjelo na dijagramu aktivnosti je komunikacija s korisničkom kontrolom Inventura. Ona služi za dodavanje stavki invenuture. Također se vidi komunikacija aplikacije s bazom podataka. 

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/dijagram_slijeda_inventura.png|alt=Dijagram slijeda invenutra]]

### 2.4.6 Wireframes 
Osim dijagrama i ERA modela za jasno shvaćanje ove, a i svake druge funkcionalnosti, napravljeni su wireframe-ovi formi koje će biti implementirane. One prate sve do sada objašnjeno. Prva forma je ‘Pregled inventura’, a druga je ‘Inventurni list’. Ispod su wireframe-ovi koji ih predstavljaju.

Forma Pregled inventura

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_pregledinventure.jpg|alt=Wireframe pregled invenutra]]

Forma Inventurni list

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe-inventurni_list.jpg|alt=Wireframe invenutrni list]]

## 2.5 Narudžba lijekova
U sljedećim će potpoglavljima detaljnije biti objašnjena funkcionalnost „Narudžba lijekova“.

### 2.5.1 ERA dijagram

Kao i kod prošle funkcionalnosti, na slici ispod vidljiv je ERA dijagram jednog dijela aplikacije. Označene tablice su dio dijagrama koji se koristi pri izvršavanju funkcionalnosti ‘Narudžba lijekova’. To su tablice: narudžbenica, stavka_narudžbe, zaposlenik, dobavljac i lijek. Narudžbenica može imati više lijekova te zato postoji tablica stavke_narudžbe. Veza od narudžbenice prema stavki je 1:n. Stavka narudžbe je zapravo lijek i zato je povezana s tablicom lijek. Veza između njih 1:n. Također je potrebna tablica zaposlenik jer se mora znati tko je naručitelj. Veza je 1:n jer jedan zaposlenik može izraditi više narudžbenica, ali jednu narudžbenicu izrađuje samo jedan zaposlenik. Osim ovih veza i tablica koje strukturom podsjećaju na funkcionalnost inventure, ovdje se još nalazi i dodatna tablica dobavljač. Povezana je s narudžbenicom. To je i logično jer se mora znati od kojeg dobavljača se naručuje određeni lijek. Veza između njih je 1:n ( jedan dobavljač može biti na više narudžbenica, a na jednoj narudžebnici je samo jedan dobavljač).

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/era_naru%C4%8Divanje.png|alt=Era narudzba lijekova]]

### 2.5.2 Dijagram klasa

Na slici ispod prikazan je dijagram klasa koje se koriste pri implementaciji funkcionalnosti ‘Narudžbe lijekova’. Na ovom dijagramu vidimo klase koje su napravljene za implementaciju forme ili korisničke kontrole. Postoje klase, koje se podudaraju s ERA dijagramom: lijek, narudžbenica, stavka narudžbe, dobavljač i zaposlenik. Osim ovih klasa, vidimo forme: pregled narudžbi te narudžebnica, i korisničku kontrolu istog naziva- narudžebnica.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/KlaseNarudzbe.png|alt=Dijagram klasa narudzba lijekova]]

### 2.5.3. Use Case dijagram
Sljedeći dijagram koji ću koristiti kako bi pobliže opisala ovu funkcionalnost je dijagram slučajeva korištenja. Označen je dio koji prikazuje ovu funkcionalost, to jest njene slučajeve korištenja. Na dijagramu je vidljivo da korisnik(“obični zaposlenik”) može pregledati sve narudžbenice te kao ekstenziju toga sve stavke određene narudžbenice. Oba slučaja korištenja su dostupna s forme za pregled narudžbenice. Samo onaj s ulogom admina, to jest voditelja ljekarne ima pravo kreirati narudžebnicu, što također vidimo kao jedan slučaj korištenja na Use Case dijagramu.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/usecase_narud%C5%BEba.png|alt=Use case narudzba lijekova]]

### 2.5.4 Dijagram aktivnosti 
U nastavku ću opisati dijagram aktivnosti koji je napravljen za ovu funkcionalnost. Na dijagramu postoje tri swimlane-a: admin, korisnik te aplikacija- PharmaTech. Ovdje je na detaljniji način prikazano koje sve aktivnosti postoje pri obavljanju funkcionlanosti narudžbe lijekova. Kao što je već spomenuto, postoje dvije forme, prva koja se otvara s glavne forme je forma za pregled narudžbenica. Druga koju samo admin može otvoriti s forme za pregled je forma za kreiranje narudžbenice. U dva završna čvora, koja označavaju kraj dijagrama aktivnosti, ulaze samo aktivnosti ‘Zatvori formu’ . Jedan iz prve forme i drugi iz druge forme.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/dijagram_aktivnosti_narudzba_lijekova.png|alt=Dijagram aktivnosti narudzba lijekova]]

### 2.5.5 Wireframes 
Osim dijagrama i ERA modela za jasno shvaćanje ove, a i svake druge funkcionalnosti, napravljeni su wireframe-ovi formi koje će biti implementirane. One prate sve do sada objašnjeno. Prvi wireframe predstavlja formu ‘Pregled narudžbi’, a drgi formu ‘Narudžbenica’.	

Forma Pregled narudžbi

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_pregled_narudzbi.jpg|alt=Wireframe pregled narudzbenica]]

Forma Narudžbenica

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_narudzbenica.jpg|alt=Wireframe narudzbenica]]

## 2.6 Zaprimanje lijekova
U sljedećim će potpoglavljima detaljnije biti objašnjena funkcionalnost „Zaprimanje “.

### 2.6.1 ERA dijagram 
Označeni dio ERA dijagrama predstavlja ERA dijagram za ovu funkcionlanost . Označene tablice su dio dijagrama koji se koristi pri izvršavanju funkcionalnosti ‘Zaprimanje’. To su tablice: skladisna_primka, stavka_primke, narudzbenica, dobavljac, zaposlenik i lijek. Svaka primka može imati više lijekova te zato postoji tablica stavke_primke. Veza od skladišne primke prema stavki je 1:n. Stavka primke je zapravo lijek i zato je povezana s tablicom lijek. Veza između njih 1:n. Također je potrebna tablica zaposlenik jer se mora znati tko zaprima dostavu(sastavlja primku). Veza je 1:n jer jedan zaposlenik može sataviti više primki, ali jednu primku može sastaviti samo jedan zaposlenik. Tablica skladisna_primka povezana je s tablicom narudzbenica jer se one uspoređuju. Također je potrebna i tablica dobavljac jer se primka sastavlja na temelju dostave jednog dobavljača.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/era_zaprimanje.png |alt=Era zaprimanje]]

### 2.6.2 Dijagram klasa
Na slici ispod prikazan je dijagram klasa koje se koriste pri implementaciji funkcionalnosti ‘Zaprimanje’. Na ovom dijagramu vidimo klase koje su napravljene za implementaciju forme ili korisničke kontrole. Postoje klase, koje se podudaraju s ERA dijagramom: lijek, narudžbenica, primka, stavka primke, dobavljač i zaposlenik. Osim ovih klasa, vidimo forme: pregled primki te zaprimanje lijekova, i korisničku kontrolu istog naziva- primka.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/KlaseZaprimanje.png |alt=Dijagram klasa zaprimanje]]

### 2.6.3 Use Case dijagram
Sljedeći dijagram koji će biti opisan  je dijagram slučajeva korištenja za ovu funkcionalnost. Označen je dio koji se odnosi na zaprimanje lijekova. Na dijagramu je vidljivo da korisnik (“obični zaposlenik”) može pregledati sve primke te kao ekstenziju toga sve stavke određene primke. Oba slučaja korištenja su dostupna s forme za pregled primki. Također zaposlenik može i kreirati primku, što je također prikazano kao jedan slučaj korištenja. Onaj s ulogom admina, to jest voditelja ljekarne nasljeđuje sve ono što može i obični korisnik.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/usecase_zaprimanje.png |alt=Use case zaprimanje]]

### 2.6.4 Dijagram aktivnosti 
U nastavku će biti opisan dijagram aktivnosti koji je napravljen za ovu funkcionalnost. Na dijagramu postoje dva swimlane-a: korisnik te sama aplikacija- PharmaTech. Ovdje je prikazano koje sve aktivnosti postoje pri odrađivanju funkcionlanosti zaprimanja. Postoje dvije forme implementirane za ovu funkcionalnost, prva koja se otvara s glavne forme je forma za pregled primki. Druga je  forma za kreiranje primke koja se otvara s forme za pregled primki. U dva završna čvora, koja označavaju kraj dijagrama aktivnosti, ulaze samo aktivnosti ‘Zatvori formu’. Jedan iz prve forme te drugi iz druge forme.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/dijagram_aktivnsoti_zaprimanje.png |alt=Dijagram aktivnosti zaprimanje]]

### 2.6.5 Wireframes 
Osim dijagrama i ERA modela za jasno shvaćanje ove, a i svake druge funkcionalnosti, napravljeni su wireframe-ovi formi koje će biti implementirane. One prate sve do sada objašnjeno. Prvi wireframe predstavlja formu ‘Pregled primki’, a drugi formu ‘Zaprimanje lijekova’.	

Forma Pregled primki

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_pregled_primki.jpg |alt=Wireframe pregled primki]]

Forma Zaprimanje lijekova

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_zaprimanje.jpg |alt=Wireframe zaprimanje]]

## 2.7 Kreiranje računa
U sljedećim će potpoglavljima detaljnije biti objašnjena funkcionalnost „Kreiranje računa“.

### 2.7.1 ERA dijagram
Označeni dio ERA dijagrama predstavlja ERA dijagram za funkcionalnost „Kreiranje računa“, a označene tablice dio su dijagrama koji se koristi pri izvršavanju te funkcionalnosti. To su tablice: lijek, stavka_racuna, racun i zaposlenik. Tablice lijek i stavka_racuna povezane su vezom 1:n, jer jedan lijek može biti na više stavki računa.  Jedan račun može imati više stavki računa, stoga je tablica racun s tablicom staka_racuna povezana vezom 1:n. Svaki zaposlenik može kreirati više računa, ali jedan račun može kreirati samo jedan zaposlenik.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/ERA_SKARO_kreiranje_racun.png |alt=ERA kreiranje računa]]

### 2.7.2 Dijagram klasa
Slika ispod prikazuje dijagram klasa koje se koriste pri implementaciji funkcionalnosti „Kreiranje računa“. Na dijagramu su prikazane klase koje su napravljene za implementaciju funkcije i u kojima su prikazani svi atributi i operacije potrebne za realiziranje funkcionalnosti. Prikazane su klase: KreirajRacunForm koja je agregacijom spojena s formom Racun koja je asocijacijom spojena s klasom Zaposlenik te kompozicijom s klasom StavkaRacuna. Klasa StavkaRacuna asocijacijom je spojena s klasom Lijek.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/skaro_dijagram_kasa_racun.png |alt=Dijagram klasa kreiranje računa]]

### 2.7.3 Use Case dijagram
Slika ispod prikazuje dijagram slučajeva korištenja. Na dijagramu je vidljivo da korisnik (običan zaposlenik) može kreirati račun za kupca u ljekarni. Važno je napomenuti da tu funkciju može obaviti i administrator.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/usecase_ra%C4%8Dun.png |alt=Use Case kreiranje računa]]

### 2.7.4 Dijagram aktivnosti
Slika ispod prikazuje dijagram aktivnosti napravljen za funkcionalnost kreiranja računa. Na dijagramu postoje dva swimlane-a: korisnik te sama aplikacija PharmaTech. Za ovu aktivnost postoji implementirana jedna forma, a otvara se preko glavnog izbornika. Postoje dva završna čvora do kojih će aktivnost doći, a ostvaruju se: ukoliko korisnik odluči zatvoriti prozor forme preko aktivnosti zatvori formu te ukoliko korisnik odluči izdati račun preko aktivnosti izdaj račun.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/skaro_racunN_activity.vpd.png |alt=AD kreiranje računa]]

### 2.7.5 Wireframes
Osim dijagrama i ERA modela za jasno shvaćanje ove, a i svake druge funkcionalnosti, napravljen je wireframe forme koja će biti implementirana. Ona prati sve do sada objašnjeno. Naziv forme je ‘Kreiraj račun’. Ispod je wireframe koji ju predstavlja.

Forma Kreiraj račun

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_kreiraj_racun.jpg |alt=Wireframe kreiraj računa]]

## 2.8 Upravljanje zaposlenicima
U sljedećim će potpoglavljima detaljnije biti objašnjena funkcionalnost „Kreiranje računa“.

### 2.8.1 ERA dijagram
Funkcionalnost pregled zaposlenika koristi tri tablice – status, zaposlenik i uloga. Tablice su potrebne jer admin ima mogućnosti pregleda zaposlenika i dodavanja novog zaposlenika, ali i mogućnost ažuriranja postojećeg zaposlenika. Tablica status zaposelnika dodana je kako bi se održala temporalnost baze podataka. Ako neka osoba više nije zaposlenik ljekarne, umjesto da se obriše, što bi moglo napraviti probleme u bazi kod svi onih drugih tablica koje su povezane s zaposlenikom (narudžbenica, primka…), njezin status će se samo postaviti na bivši zaposlenik, umjesto aktivni.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/ERA_ZAPOSLENIK.png |alt=ERA upravljanje zaposlenicima]]

### 2.8.2 Dijagram klasa
Forma PregledZaposlenika koristi podatke iz klase zaposlenik te su one spojene asocijacijom. U njima su zapisani svi potrebni atributi i potrebne operacije za realiziranje funkcionalnosti. Također su prikazane klase formi DodajZaposlenikaForm i AžurirajZaposlenikaForm. One su spojene s primarnom formom za pregled zaposlenika vezom agregacije.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/preglde_zaposlenika_dijagram_klasa.png |alt=ERA upravljanje zaposlenicima]]

### 2.8.3 Use Case dijagram
Sljedeći dijagram koji ću koristiti za detaljniji opis ove funkcionalnosti je Use Case dijagram, to jest dijagram slučajeva korištenja. Kao što se vidi na dijagramu pristup slučajevima korištenja koji su implementirani za ovu funkcionalnost ima samo admin. On može pregledati popis svi zaposlenika zajedno s podacima o njima. Druga dva omogućena slučaja su: dodavanje zaposlenika i ažuriranje.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/usecase_upravljanje_zaposlenicima.png |alt=use Case upravljanje zaposlenicima]]

### 2.8.4 Dijagram slijeda
Na dijagramu je prikazana interakcija između sudionika, odnosno korisnika, klasa i baze podataka. Korisnik na početku otvara formu za pregled zaposlenika te se iz baze podataka preko SQL upita dohvaća lista zaposlenika. Koristeći klase formi za dodavanje i ažuriranje zaposlenika te klase Zaposlenik moguće je u bazu podataka SQL upitom u listu zaposlenika dodati novog zaposlenika ili ažurirati postojećeg, ovisno o slijedu kojeg krajnji korisnik odabere i koje forme koristi.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/Slijed_Skaro.png |alt=Dijagram slijeda upravljanje zaposlenicima]]

### 2.8.5 Dijagram aktivnosti
Kada admin otvori formu za upravljanje zaposlenicima dohvaćaju se podaci i ispisuje se lista zaposlenika. Admin zatim može dodati novog zaposlenika klikom na gumb Dodaj zaposlenika ili može ažurirati odabranog zaposlenika. U oba slučaja otvaraju se nove forme u koje admin upisuje/mijenja podatke nakon čega može spremiti promjene koje zatim djeluju na bazu podataka. Ako admin želi odustati od započete radnje klikom na gumb Odustani se zatvara forma te se podaci ne spremaju.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/pregled_zaposlenika_AD.png |alt=use Case upravljanje zaposlenicima]]

### 2.8.6 Wireframes
Osim dijagrama i ERA modela za jasno shvaćanje ove, a i svake druge funkcionalnosti, napravljeni su wireframe-ovi formi koje će biti implementirane. One prate sve do sada objašnjeno. Prva forma je ‘Pregled zaposlenika’, druga ‘Ažuriraj zaposlenika’, a treća ‘Dodaj zaposlenika’. Ispod su wireframe-ovi koji ih predstavljaju.

Forma pregled zaposlenika:

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_pregled_zaposlenika.jpg |alt=Forma pregled zaposlenika]]

Forma ažuriraj zaposlenika:

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_a%C5%BEuriraj_zaposlenika.jpg |alt=Forma ažuriraj zaposlenika]]

Forma Dodaj zaposlenika:

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_dodaj_zaposlenika.jpg |alt=Forma dodaj zaposlenika]]

## 2.9 Izvješća
U sljedećim će potpoglavljima detaljnije biti objašnjena funkcionalnost „Izvješća“.

### 2.9.1 ERA dijagram
Prikazano je šest tablica koje se koriste za realiziranje funkcionalnosti Izvješća. Podaci iz tablica se koriste za izračun tjednih i mjesečnih zarada, prikaz stanja na zalihama koje će se dohvaćati preko tablice lijek te prikaz najprodavanijih lijekova koji će se dohvaćati preko tablice račun. Podaci iz tablice račun se također koriste za generiranje PDF-a.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/ERA_SKARO_izvjesca.png |alt=ERA izvješće]]

### 2.9.2 Dijagram klasa
Na dijagramu se vide klase lijek i racun te klase forme IzvješćaForm. Klase se koriste za generiranje PDF-a računa te za prikaz izvješća, tj. statistike. U klasama su napisani atributi i operacije koje će se koristiti za isto. Klase su povezane vezom asocijacije.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/dijagramklasa_izvje%C5%A1%C4%87e.png |alt=Dijagram klasa izvješće]]

### 2.9.3 Use Case dijagram
Sljedeći dijagram koji je priložen je dijagram slučajeva korištenja. Služi za detaljniji opis ove funkcionalnosti. Kao što se vidi na dijagramu pristup slučajevima korištenja koji su implementirani za ovu funkcionalnost imaju i korisnik i admin. Mogu pregledati statistike o zaradi, najprodavanijim lijekovima te stanju na zalihi. To su tri slučaja korištenja. Također, ovdje je omogućen i pregled svih računa čija je ekstenzija slučaj korištenja generiranje PDF-a.

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/skaro_mali_izvjesca_usecase.png |alt=Use Case dijagram izvješće]]

### 2.9.4 Wireframes
Osim dijagrama i ERA modela za jasno shvaćanje ove, a i svake druge funkcionalnosti, napravljen je wireframe forme koja će biti implementirana. Ona prati sve do sada objašnjeno. Naziv forme je ‘Izvješća’. Ispod je wireframe koji ju predstavlja.

Forma izvješća:

[[https://github.com/foivz/pi22-eoreski-dskaro-hmiskic/blob/master/Documentation/wireframe_izvjesce.jpg |alt=Wireframes izvješće]]

## 2.10 Rad s bazom
Baza podataka za aplikaciju PharmTech je sastavljena od 15 entiteta koji su nastali analizom rada ljekarne te između entiteta postoje veze 1:N i M:N.   Potrebno je da je sama baza podataka minimalno u 3NF-u zbog manjka anomalija pri unosu, ažuriranju i brisanju te jamči očuvanje funkcionalne ovisnosti. Baza podataka je implementirana u Microsoft SQL Serveru i kako bi pristupili bazi podataka u samoj aplikaciji koristi se ORM alat ADO.NET Entity Framework. ORM alat omogućava apstrahiranje baze podataka, tako da će se raditi s konceptualnim modelom.














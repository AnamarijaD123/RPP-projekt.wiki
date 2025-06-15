U okviru Projekta 2 studenti, raspodijeljeni u iste timove, provode i dokumentiraju korake navedene u ovoj dokumentaciji. Sav programski kod, testovi i drugi razvojni artefakti koji nastanu bit će postavljeni u GitHub repozitorij projekta, isti kao i za Projekt 1. Analize i pojašnjenja provedenih koraka bit će objavljeni na Wiki stranici repozitorija na trenutnoj stranici - Projekt 2. U svakom poglavlju će biti potpoglavlje svake članice tima vezano uz njezine funkcionalnosti.

# 1. Ispravak pogrešaka i unaprjeđenje programskog koda
## 1.1 F01, F06, F07 (Nika Laštro)
### 1.1.1 Ispravak pogrešaka

***

* **F01_S01_C06 – Kamera ostaje aktivna nakon izlaska iz forme** <br>
Uočena je greška u scenariju kada korisnik prvo pokrene funkcionalnu kameru, a zatim odabere nefunkcionalnu i klikne gumb `Cancel`. U tom slučaju, aplikacija je pravilno zatvarala formu, ali kamera je ostajala aktivna u pozadini. <br>
Problem je nastajao jer se prethodna instanca kamere nije zaustavljala prije pokretanja nove. Dodavanjem poziva `await StopCameraAsync();` na početak metode `btnStart_Click`, osigurano je da se svaka prethodno aktivna kamera isključi prije nego se nova pokrene. Time se sprječava da bilo koja kamera ostane aktivna kada se forma zatvori. <br>
![image](https://github.com/user-attachments/assets/10f4a830-01fa-42f6-a8b4-75cfd967b2b0)
<br>

***

* **F06_S01_C07, F06_S02_C03, F06_S04_C01 – Neprikazivanje imena i prezimena zaposlenika** <br>

U postojećem DTO objektu `EmployeeDTO` već je postojalo svojstvo `FullName`. Sada je nadograđeno tako da kombinira `Firstname` i `Lastname`, čime se u padajućim izbornicima pravilno prikazuje puno ime zaposlenika.

Ova promjena omogućila je jasan prikaz zaposlenika u rasporedu, kako bi se korisnici lakše snalazili prilikom dodavanja i ažuriranja stavki. <br>
![image](https://github.com/user-attachments/assets/d8640a67-8be5-477d-a777-9be0fa4b3dd0) <br>

***

* **F06_S04_C03 – Neispravan prikaz datuma tjedna u rasporedu** <br>
Prije ispravke, u rasporedu se uvijek prikazivao isti statični datum, bez obzira koji je tjedan bio aktivan. Zbog toga je dodana metoda `SetDateRangeText(DateTime startDate)` koja prikazuje vremenski raspon od ponedjeljka do nedjelje, ovisno o odabranom tjednu. Ova metoda formatira i postavlja tekst datuma iznad rasporeda, čime se sada prikazuje ispravno razdoblje, a ne statični datum.

Metoda je pozvana unutar `LoadData()` kako bi se osvježavala svaki put kad se promijeni tjedan.
![image](https://github.com/user-attachments/assets/42099f83-4a56-4728-8c2b-f956f9dd939b)

### 1.1.2 Unaprjeđenje programskog koda


***

* **Metoda GetOrCreateDaysForWeekAsync()** <br>
U metodi `GetOrCreateDaysForWeekAsync` u BLL sloju provedeno je refaktoriranje radi smanjenja njene složenosti i poboljšanja čitljivosti. Na početku je cijela funkcionalnost bila implementirana unutar jedne metode, što je povećavalo njenu povezanost s ostalim dijelovima sustava i otežavalo održavanje.<br>


Refaktoriranjem su logički dijelovi metode izdvojeni u zasebne pomoćne metode: <br>


`GetOrCreateScheduleAsync` – zadužena za dohvat postojećeg ili stvaranje novog tjednog rasporeda, <br>
`CreateWeeklySchedule` – generira objekt rasporeda s pripadajućim danima na temelju početnog datuma, <br>
`ConvertDaysToDTO` – vrši mapiranje entiteta Day u DTO-objekte. <br>



![image](https://github.com/user-attachments/assets/c254b614-11bc-44ae-9705-04b16f2f177c) <br>
**Povezanost klasa** <br>
![image](https://github.com/user-attachments/assets/ec7a9dcb-8db3-4b0b-a52b-6983e0b633fc) <br>
Cilj je bio smanjiti vrijednost povezanosti klasa na <10 što je i postignuto.

***


* **Metoda LogIn()** <br>
U metodi `LogIn` provedeno je refaktoriranje kako bi se poboljšala čitljivost i smanjila složenost metode. Prvotna implementacija sadržavala je više funkcionalnosti u jednoj metodi – provjeru unosa, poziv servisne metode i rukovanje ishodom prijave. Time je metoda postala preopterećena i teško testabilna. <br>


Refaktoriranjem su te funkcionalnosti izdvojene u dvije pomoćne metode: <br>


`ClearAndValidate` provjerava ispravnost korisničkog unosa te vraća korisničko ime i lozinku kroz out parametre, a također odmah rukuje prikazom poruke o grešci ako su polja prazna. <br>
`HandleLoginResult` preuzima dobiveni rezultat prijave i prema tome otvara glavnu aplikaciju ili prikazuje poruku o netočnim podacima. <br>


![image](https://github.com/user-attachments/assets/72b37596-e6e6-4940-9086-4ad2c7e34270) <br>
Zahvaljujući ovom razdvajanju, glavna metoda LogIn postala je kraća i jasnija, a svaka pomoćna metoda odgovorna je za jednu logičku cjelinu. <br>
**Povezanost klasa** <br>


![image](https://github.com/user-attachments/assets/a614d5b1-bd61-46fc-a16e-69586b94c43f)
<br>


Vrijednost povezanosti funkcije je bila 11, a sada je smanjena na 6. <br>

***


* **Metoda HandleLoginAsync()** <br>
Metoda `HandleLoginAsync` je refaktorirana kako bi se smanjila njezina složenost i poboljšala čitljivost koda. Izvorno je sadržavala previše odgovornosti unutar jedne metode – autentifikaciju korisnika, upravljanje vremenom isteka, obradu rezultata i prikaz korisničkog sučelja – što je povećavalo povezanost i smanjivalo modularnost. <br>


U novoj verziji uvedene su tri pomoćne metode: <br>


`AuthenticateEmployeeWithTimeoutAsync` sada zasebno upravlja autentifikacijom i vremenom isteka; <br>
`HandleSuccessfulLoginAsync `odvaja obradu uspješne prijave; <br>
`OpenMainWindowAndHideCurrent` izolira prikaz glavnog prozora i sakrivanje trenutnog. <br>


Ova promjena omogućuje jasniju separaciju odgovornosti unutar metode i smanjuje međusobnu ovisnost između njezinih dijelova, što čini kod preglednijim, testabilnijim i lakšim za održavanje. <br>
![image](https://github.com/user-attachments/assets/3ccc80af-7ba7-4b5d-bff0-264ac87db3c2) <br>

**Povezanost klasa** <br>
![image](https://github.com/user-attachments/assets/a63dcd51-b2e0-494f-9789-e0d0e561cc7a) <br>
Vrijednost povezanosti klasa je bila 12, a sada je smanjena na 4.

***

* **Metoda LoadData()** <br>
Metoda `LoadData()` refaktorirana je kako bi se smanjila njezina ciklomatska složenost, koja je u izvornom obliku bila visoka zbog velikog broja ugniježđenih logičkih grana i iteracija unutar jedne funkcije. <br>
U izvornom obliku metoda je objedinjavala nekoliko odgovornosti: dohvat datuma, zaposlenika i rasporeda, filtriranje prema korisniku, dodavanje stavki u prikaz te upravljanje vidljivošću elemenata sučelja. <br>


U refaktoriranoj verziji implementirano je izdvajanje logike u četiri zasebne metode: <br>


`LoadScheduleForWeek()` upravlja dohvatom i prikazom dnevnih rasporeda, <br>
`GetFilteredSchedulesForDay()` filtrira podatke o rasporedu prema zaposleniku, <br>
`AddScheduleItem()` dodaje jednu stavku u raspored, <br>
`ToggleWeekButtons()` upravlja prikazom gumba za navigaciju između tjedana. <br>


Na ovaj način postignuta je bolja čitljivost, smanjena složenost i bolja modularnost koda. <br>
![image](https://github.com/user-attachments/assets/1061b356-4580-4250-96d5-c7bcde7296d6) <br>

**Ciklomatska složenost** <br>
![image](https://github.com/user-attachments/assets/b6ad542e-0a6a-4586-9eb9-bb2c0436c927) <br>
Vrijednost složenosti ove funkcije je smanjena s 13 na 5. <br>

***

* **Metoda GetTreatmentStatisticsByGroupAsync**
U prethodnoj verziji projekta, logika za dohvat statistike o učestalosti tretmana po grupama bila je smještena unutar metode u sloju za pristup podacima (DAL), gdje se izravno primjenjivao složen LINQ upit nad kontekstom baze podataka. Ova implementacija narušavala je načela slojevite arhitekture jer je DAL preuzimao odgovornost za poslovnu logiku obrade i prezentacije podataka. <br>

U novoj verziji, ta je logika uklonjena iz DAL-a, čime je sloj pojednostavljen i vraćen svojoj primarnoj funkciji — čuvanju i dohvaćanju podataka. U DAL sloju sada se nalaze samo metode za dohvat osnovnih entiteta: svih rezervacija, tretmana i grupa tretmana. Obrada i grupiranje podataka prebačeni su u poslovni sloj (BLL), čime je postignuto jasnije razgraničenje odgovornosti i bolja održivost koda. <br>


![image](https://github.com/user-attachments/assets/47ca1682-f659-4d51-b9bd-7933402d7806) <br>


**Povezanost klasa** <br>
![image](https://github.com/user-attachments/assets/a4dcfdfb-a892-4c74-ad74-b9cdff0ceb19) <br>
Funkcija je imala vrijednost 14, a sada je smanjena na 8.

***


## 1.2 F02, F04, F08 (Anamarija Dominiković)
### 1.2.1 Ispravak pogrešaka


* **F02_S01_C02 – Prikaz kartice zaposlenika samo prijavljenim administratorima** <br>
U funkcionalnosti je, prema scenariju za testiranje, zamišljeno da se modul "Employees" otvara samo prijavljenim administratorima. Test je u prvotnoj provjeri pao, no u ispravku grešaka se u konstruktor `ucSideBarMenu.xaml.cs` datoteke dodala provjera LoggedEmployee-a, gdje se u slučaju da uloga prijavljenog nije 1 (Administrator) vidljivost gumba Employees skriva.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/F02_S01_C02.png)


* **F02_S03_C02 – Brisanje podataka iz obveznog polja pri uređivanju zaposlenika** <br>
U funkcionalnosti je prema scenariju za testiranje zamišljeno da se nakon otvaranja modula pod nazivom "Employees" u slučaju uređivanja obveznih podataka ne dozvoli spremanje praznih unosa, no taj test je pao. U ispravljenoj verziji prije poziva servisa u metodi `btnSaveChanges_Click` kod `ucEditEmployeeDetails.xaml.cs` datoteke ubacila se validacija svih polja, tako da se u slučaju praznog unosa i pokušaja spremanja pojavi Message Box s obavijesti: "All fields must be filled".

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/F02_S03_C02.png)

* **F08_S02_C04 – Brisanje podataka iz obveznog polja pri uređivanju zaposlenika** <br>
Prilikom testiranja dodavanja nove darovne kartice, u testu je predviđeno da se ne smije dozvoliti spremanje kartice bez generiranog promo koda, što sustav inicijalno dozvoljava. Promjene u kodu sastojale su se od dodavanja nove validacije unutar `btnAddNewGiftCard_Click` metode koja bi provjeravala je li `txtPromoCode.Text` prazan ili samo sadržava razmake.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/F08_S02_C04.png)

* **F08_S03_C01 – Uređivanje iznosa na darovnoj kartici** <br>
U testu je zamišljeno da, u slučaju iskorištavanja određene darovne kartice, status bude promijenjen s `Active `na `Redeemed `te u polju `Value` uvijek piše početni iznos kartice, a u polju `Amount To Spend` da se unosi iznos koliki klijent želi trenutno potrošiti te da se, sukladno tome, automatski oduzima i postavlja dostupan iznos nakon spremanja. To se i popravilo u metodi `btnsaveChanges_Click` kod `ucEditGiftCardsSideBar.xaml.cs` datoteke tako da se su se prvo parsirale `Value `i `Amount to Spend` vrijednosti; `txtValue.Text` predstavlja originalnu postavljenu vrijednost poklon kartice te se parsira i sprema u `originalValue` te se ne ažurira nigdje dalje u kodu kako bi uvijek ostala ista. `txtAmountToSpend.Text` predstavlja iznos koji klijent može i želi potrošiti te se parsira u `spendAmount`, koji se kasnije koristi za validaciju i ažuriranje `ToSpend`. Ostavljena je validacija da se ne smije unijeti u `Amount To Spend` veći iznos nego što je sama vrijednost kartice. Nakon što se status kartice iz `Active `prenese u `Redeemed`, svaki put kad se klikne `Save Changes` i status je `Redeemed`, iz prethodnog `ToSpend` iznosa se oduzima novi iznos - `spendNow`, čime se `ToSpend` ažurira i postaje sve manji, što simulira potrošnju iznosa s kartice.` txtAmountToSpend.Text` se ispisuje kao `spendNow`, što znači da korisnik vidi unos koji je odabrao za trenutnu potrošnju, ali se on oduzima za buduće potrošnje.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/F08_S03_C01_1dio.png)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/F0_S03_C01_2dio.png)

* **F08_S03_C05 – Usklađenost datuma kod darovnih kartica** <br>
Kod uređivanja stavki darovne kartice potrebno je namjestiti da se `Redemption Date` (datum iskorištavanja kartice) postavi u periodu od `Activation datea` do `Expiration datea`, a prvotno su se dozvoljavali bilo koji datumi. U trenutnoj projektnoj fazi omogućilo se da se u `ucEditGiftCardsSideBar.xaml.cs` datoteci metode `btnsaveChanges_Click` lokalnim varijablama `activationDate, expirationDate i redemptionDate` provjeri dozvoljeni interval te izbaci greška ako je `redemptionDate` svojom vrijednošću izvan tog intervala.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/F08_S03_C05.png)

* **F08_S03_C06 – Usklađenost iznosa kod darovnih kartica** <br>
U istoj metodi i .xaml.cs datoteci kao u prethodnom testnom primjeru trebalo se onemogućiti unošenje iznosa za potrošnju koji je veći od ukupne kartične vrijendnosti, što se jednostavno implementiralo dodatnom validacijom gdje se uspoređuje `spendAmount` i `originalValue`:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/F08_S03_C06.png)

* **NFZ_05_C01 – Otvaranje priručnika za pomoć u korištenju aplikacije pritiskom na tipku F1** <br>
Jedan od rijetkih nefunkcionalnih zahtjeva koji je pao bio je da se pritiskom na tipku F1 otvori priručnik za pomoć u uporabi aplikacije, što se popravilo dodavanjem novog WPF prozora (HelpWindow.xaml) u kojem su se u Gridu minimalnim dizajnom dodale općenite upute za korištenje aplikacije:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/NFZ_05_C01_1dio.png)

Zatim se u `MainWindow` dodao i `KeyDown` handler te metoda `MainWindow_PreviewKeyDown` kako bi svi elementi mogli reagirati na F1, a `ShowDialog` blokira aplikaciju dok se help prozor ne zatvori.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/NFZ_05_C01_2dio.png)

***

### 1.2.2 Unaprjeđenje programskog koda

***

* **Metode u GiftCardRepository** <br>
Ciljane metode `GiftCardRepositoryja` koje su se ispravljale su imale povezanost klasa veću od 10 (`GetGiftCardsByPromoCodeAsync(), UpdateGiftCardAsync(), RedeemGiftCardAsync()`), stoga je cilj bio smanjiti tu povezanost ispod 10. Višestruko korištenje koda za postavljanje polja između dvaju objekata sada ide preko metode `CopyFields` koja služi za mapiranje podataka iz jednog objekta `GiftCard` u drugi (npr. `GiftCardDb`), čime se izbjegava duplicirani kod za pojedinačno kopiranje svakog svojstva ručno; servisni sloj sada nema potrebe znati kako se polja prenose, ni kako izgleda `GiftCard `entitet, te se time ostvarila enkapsulacija. Korištenje `items `umjesto `context.GiftCards` dodatno je smanjilo ovisnost o konkretnom `Entity Framework` kontekstu.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/giftcardrepo_povezanost_klasa1_dio.png)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/giftcardrepo_2dio.png)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/giftcardrepo_3_dio.png)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/giftcardrepo_4dio.png)

Time se povezanost klasa s prvotnih vrijednosti 11 i 12 smanjila na 10, 3 i 5:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/povezanost_klasa_giftcard_ispravljeno.png)

***

* **Metode u EmployeesRepository** <br>
Metode `EmployeesRepositoryja` koje su imale povezanost klasa 17 (`GetAllEmployeesAsync(), GetEmployeesByNameAsync(), GetEmployeesByLastNameAsync(), GetEmployeesByKeyPhraseAsync(), GetEmployeesByWorkPOsitionAsync() i GetEmployeesByRoleAsync()`) bile su primarne za smanjivanje povezanosti. Uveo se centralizirani upitni izraz GetBaseEmployeeQuery(), tako da se izbacilo ponavljanje join i select logike u svakoj metodi. Time se omogućilo da sve metode koje vrše pretragu zaposlenika koriste isti temeljni upit i dodaju Where() uvjet, čime se izbjegla duplikacija koda i smanjenje povezanosti jer logika upita nije raspršena. 

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/employeesrepository_1_dio.png)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/employeesrepository_2dio.png)

Time su se početne vrijednosti povezanosti klasa sa 17 spustile na 9:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/povezanost_klasa_EMPLYEESREPO_ispravljeno.png)

***


## 1.3 F03, F05, F09 (Katarina Uremović)
### 1.3.1 Ispravak pogrešaka

* **F03_S01_C06 - Spremaju se duplikati usluga, tj. tretmana.** <br>

Prilikom inicijalnog testiranja F03_S01_C06, test je pao jer aplikacija nije imala ugrađenu provjeru za postojanje usluge s istim nazivom u bazi podataka. To je omogućavalo višestruko dodavanje usluga s identičnim nazivom, čime se nepotrebno zatrpavala baza podataka duplikatima. Takvo ponašanje nije bilo u skladu s očekivanim funkcionalnim zahtjevima i predstavljalo je potencijalni problem za održavanje i integritet podataka.

Kako bi se spriječilo dodavanje duplikata, unutar klase `TreatmentRepository` dodana je nova metoda `TreatmentExistsAsync(string name)` koja asinkrono provjerava postoji li već usluga s proslijeđenim nazivom u bazi podataka. Implementacija metode izgleda ovako:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TreatmentExitsAsync.png?raw=true)
Ova metoda koristi AnyAsync kako bi efikasno provjerila postoji li barem jedan zapis koji zadovoljava uvjet.


Unutar servisnog sloja, točnije klase `TreatmentService`, implementacija metode `AddTreatmentAsync()` proširena je tako da poziva gore navedenu metodu iz repozitorija i u slučaju postojanja duplikata baca vlastitu domensku iznimku `DuplicateTreatmentException`. Dio koda koji provodi ovu logiku prikazan je u nastavku:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/AddTreatmentAsync().png?raw=true)

Na ovaj način osigurano je da se usluge s istim nazivom ne mogu višestruko dodavati, čime se sprječava duplikacija podataka i potencijalni problemi u radu aplikacije.

S obzirom na to da se iznimka može dogoditi prilikom unosa usluge, u sloju korisničkog sučelja (UserControl) koji je odgovoran za upravljanje uslugama dodana je obrada te iznimke unutar `try-catch` bloka. Osim provjere praznih polja pomoću vlastite iznimke `EmptyFieldsForTreatmentsException`, sada se dodatno hvata i iznimka `DuplicateTreatmentException`, čime se korisniku prikazuje jasna poruka u slučaju pokušaja unosa već postojeće usluge. Kod izgleda ovako:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/DuplicateTreatment_2.png?raw=true)

Na ovaj način aplikacija je dodatno robusnija i sigurnija jer sada korisniku pravovremeno javlja grešku pri pokušaju unosa već postojeće usluge. Također se osigurava dosljednost i čistoća podataka u bazi.

* **F03_S03_C02 - Kod ažuriranja, ukoliko se pokušaju obrisati obavezni podaci (naziv, cijena i trajanje) moguće je spremiti uslugu na taj način.** <br>

Kod funkcionalnosti ažuriranja usluge, uočen je propust koji je omogućavao spremanje izmjena čak i u slučaju kada su obavezni podaci poput naziva, cijene i trajanja obrisani ili ostavljeni prazni. Takvo ponašanje nije u skladu s pravilima unosa podataka jer omogućuje spremanje nepotpunih i potencijalno nevažećih zapisa u bazu podataka, čime se narušava integritet sustava i korisničko iskustvo.

Kako bi se spriječila pojava takvih nelogičnih unosa, uvedena je dodatna validacija unutar metode `SaveChangesAsync()`, koja se koristi prilikom spremanja izmjena usluge. Na početku metode implementirana je provjera koja osigurava da ključna polja – naziv, cijena i trajanje – ne budu prazna. U slučaju da jedno ili više tih polja nije popunjeno, baca se prilagođena iznimka `EmptyFieldsForTreatmentsException`, čime se korisniku jasno daje do znanja da je unos neispravan.

Relevantni dio metode izgleda ovako:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/SaveChanges.png?raw=true)

Kao i u prethodnim slučajevima, `try-catch` blok omogućava hvatanje iznimki i prikaz korisnički razumljive poruke u slučaju pogrešnog unosa.
Ova nadogradnja značajno povećava pouzdanost aplikacije jer onemogućava unos ili spremanje nepotpunih i nedovoljno definiranih usluga, osiguravajući time točnost i dosljednost podataka unutar sustava.

* **F09_S02_C02 - Kod pokušaja slanja maila bez unesenih podataka, aplikacija se ruši.** <br>

Kod slučaja F09_S02_C02, koji omogućuje slanje promotivnog e-maila korisnicima, uočen je kritičan problem – u slučaju kada korisnik pokuša poslati e-mail bez prethodno unesenih podataka, aplikacija se ruši. Uzrok problema bio je nedostatak validacije ulaznih podataka, što je omogućavalo izvršavanje logike slanja poruke i s null ili praznim vrijednostima, što je u konačnici rezultiralo neočekivanim prekidom rada aplikacije.

Kako bi se taj problem otklonio i osiguralo pravilno ponašanje korisničkog sučelja, dodana je eksplicitna provjera unosa svih obaveznih polja prije samog slanja poruke. U implementaciji je uveden if uvjet koji provjerava jesu li popunjena sva potrebna polja – naziv promocije, iznos, opis i datum završetka promocije. Ukoliko je neko od tih polja prazno, korisniku se prikazuje informativna poruka putem MessageBox-a, a proces slanja se prekida:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/ProvjeraPopunjenihPoljaKodPromotivnihMailova.png?raw=true)

Na taj način osigurano je da korisnik ne može inicirati proces slanja dok ne ispuni sva obavezna polja. Ova promjena učinkovito sprječava pad aplikacije i povećava stabilnost sustava te osigurava bolju korisničku podršku kroz jasne povratne informacije o pogreškama pri unosu.

Navedena provjera dio je šireg pristupa validaciji podataka u korisničkom sučelju, kojim se želi unaprijed otkriti i spriječiti nelogični ili nepotpuni unosi prije nego što dođe do poziva servisnih metoda ili komunikacije s vanjskim servisima poput SMTP klijenta za e-mail.

Ova nadogradnja predstavlja važan korak prema osiguravanju robusnosti aplikacije, sprečavanju nepredviđenih padova i unaprjeđenju korisničkog iskustva.

### 1.3.2 Unaprjeđenje programskog koda

* **Metode unutar `TreatmentRepository`** <br>

U sklopu refaktoringa sloja pristupa podacima, metoda `GetAllTreatmentsWithDetailsAsync()` koja se prethodno nalazila unutar klase `TreatmentRepository` preimenovana je u `GetAllTreatmentsAsync()` te pojednostavljena tako da sada koristi generičku metodu `GetAllAsync()` naslijeđenu iz klase `Repository<T>`. Ova metoda dohvaća sve entitete `Treatment` iz baze podataka bez dodatnih veza i vraća ih kao rezultat:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/GetAllTreatmentsAsync.png?raw=true)

Time je postignut ključni cilj refaktoringa – smanjena povezanost klasa. Dok je prethodna implementacija ovisila o više povezanih entiteta (grupe tretmana, radne pozicije), nova verzija metode sada ovisi isključivo o entitetu `Treatment`, čime je ukupna povezanost smanjena sa 18 na 3. Kako bi se zadržala funkcionalnost prikaza dodatnih informacija (nazivi grupa i pozicija), odgovornost za dohvat i mapiranje tih podataka prebačena je u servisni sloj, točnije u klasu `TreatmentService`. Unutar `TreatmentService` uvedene su metode koje koriste repozitorij za dohvat osnovnih podataka, a zatim samostalno dohvaćaju dodatne informacije i mapiraju ih u DTO modele:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/GetAllTreatmentsAsync_Service.png?raw=true)

i `MapToDTOAsync()` koja se koristi kako bi dohvatio grupe tretmana i radne pozicije vezane uz tretmane i pripremio `TreatmentDTO` za prikaz u grafičkom sučelju:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/MapToDTOAsync.png?raw=true)

Metode koje su ranije bile definirane unutar `TreatmentRepository` – `GetTreatmentsByGroupAsync()` i `GetTreatmentsByWorkPositionAsync()` – sada su premještene u servisni sloj, gdje se zadržava dosljedna obrada i mapiranje DTO objekata:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TreatmentsByGroupAndWorkPosition.png?raw=true)

Ovaj pristup znatno poboljšava održivost, testabilnost i čitljivost koda, te omogućava jednostavno proširivanje logike bez direktnog zadiranja u sloj za pristup podacima, na slici ispod mogu se vidjeti novi rezultati analize koda.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TreatmentRepository_ClassCoupling.png?raw=true)

* **Metoda `FetchReviewsFromEmailAsync()`** <br>

Metoda `FetchReviewsFromEmailAsync()` odgovorna je za dohvat korisničkih recenzija koje su poslane putem e-maila. Kako bi se poboljšala čitljivost, održivost i testabilnost koda, provedena je podjela metode u više specijaliziranih pomoćnih metoda. Time je značajno smanjena povezanost (class coupling) i omogućeno lakše upravljanje pojedinačnim funkcionalnostima.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/FetchReviewsFromEmailAsync.png?raw=true)

Refaktoring metode `FetchReviewsFromEmailAsync()` doveo je do veće čitljivosti, modularnosti i lakše održivosti koda. Podjelom na više pomoćnih metoda smanjena je povezanost između klasa i jasno su razdvojene tehničke i poslovne odgovornosti. Svaka metoda sada ima jasnu svrhu, što olakšava testiranje i buduće nadogradnje. Time je osiguran pouzdan i strukturiran dohvat korisničkih recenzija iz e-maila.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/FetchReviewsFromEmailAsync_2.png?raw=true)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/FetchReviewsFromEmailAsync_3.png?raw=true)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/FetchReviewsFromEmailAsync_4.png?raw=true)

Na slici ispod prikazani su konačni rezultati analize nakon refaktoriranja:
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/FetchReviewsFromEmailAsync_ClassCoupling.png?raw=true)

* **Metode unutar `ReviewRepository`** <br>

U prethodnoj verziji koda, poslovna logika za analizu recenzija bila je raspodijeljena kroz više specifičnih metoda unutar repozitorija, poput: `GetReviewDistributionAsync()`, `GetAverageRatingByEmployeeAsync()`, `GetReviewTrendOverTimeAsync()`, `GetReviewsByEmployeeIdAsync()`, `GetAverageRatingByTreatmentAsync()`.

Svaka od tih metoda imala je visoku razinu povezanosti jer su direktno upravljale podacima i sadržavale u sebi filtriranje, grupiranje i obradu podataka, što je otežavalo njihovo testiranje, održavanje i ponovno korištenje. Umjesto niza specifičnih i međusobno ovisnih metoda unutar repozitorija, uveden je jedinstveni pristup dohvaćanju podataka kroz dvije jednostavne metode:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/GetAllRatings_GetAllReviews.png?raw=true)

`GetAllRatingsAsync()` – dohvaća sve ocjene iz recenzija, 
`GetReviewsAsync()` – dohvaća sve recenzije iz baze

Sve ostale operacije (filtriranje, prosjeci, grupiranja, trendovi) prebačene su u servisni sloj, čime je repozitorij postao minimalan, specijaliziran i generički.

Refaktoriranjem sustava za rad s recenzijama postignuta je manja povezanost koda i jasnija podjela odgovornosti između repozitorija i servisnog sloja. Sve kompleksne operacije poput filtriranja, grupiranja i izračuna sada se obavljaju u servisu, dok repozitorij služi isključivo za dohvat sirovih podataka. Time je sustav postao jednostavniji za održavanje, fleksibilniji i lakše proširiv.

Na slici ispod prikazani su konačni rezultati analize repozitorija:

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/ReviewRepository_ClassCoupling.png?raw=true)

# 2. Jedinično testiranje
## 2.1 F01. F06, F07 (Nika Laštro)
Tijekom procesa jediničnog testiranja provedeni su testovi nad ključnim komponentama poslovne logike, fokusirajući se prvenstveno na klase `EmployeeService`, `ScheduleService` i `TreatmentService`. Za potrebe testiranja korišten je okvir xUnit u kombinaciji s bibliotekom FakeItEasy za izradu lažnih ovisnosti, čime je omogućeno izolirano testiranje pojedinih metoda. U `EmployeeService` klasi testirane su metode za prijavu korisnika putem korisničkog imena i lozinke te QR koda (`LogInWithCredentialsAsync` i `LogInWithQRCodeAsync`), uz dodatne testove za konverziju entiteta u DTO (`ConvertEmployeeToDTO`) i dekodiranje QR koda (`DecodeQRCode`). Provjereni su scenariji s valjanim i nevaljanim korisničkim podacima kako bi se osigurala robusnost u autentifikaciji. <br>


U klasi ScheduleService testirane su metode za dohvat rasporeda po danima (`GetSchedulesForDayAsync`), uključujući provjere valjanosti vremena i praznih rezultata, kao i metode za ažuriranje, dodavanje i brisanje dnevnih rasporeda (`UpdateDailyScheduleAsync`, `AddDailyScheduleAsync`, `DeleteDailyScheduleAsync`). Također je testirana metoda za dohvat tjednih rasporeda (`GetOrCreateDaysForWeekAsync`) u oba slučaja – kada raspored već postoji i kada se mora generirati novi. Dodatne validacije obuhvatile su scenarije s neispravnim podacima i očekivanim iznimkama.<br>



Za `TreatmentService` provedeno je testiranje metode `GetTreatmentStatisticsByGroupAsync`, koja generira statistike tretmana po grupama. Testirani su slučajevi s više podataka, praznim skupovima i null vrijednostima, čime je potvrđena ispravna agregacija i sortiranje rezultata. Time je osigurano da metoda pravilno mapira nazive grupa i tretmana te precizno računa broj izvršenja. <br>


**Jedinični testovi:** <br>


![image](https://github.com/user-attachments/assets/1d0974c8-24ab-458a-a4d5-c3584a20d88b)<br>
![image](https://github.com/user-attachments/assets/e7582960-ed59-4efa-a609-5de6c15ecc35) <br>



Svi testovi izvedeni su s ciljem postizanja visoke pokrivenosti koda, pri čemu je korišten alat Fine Code Coverage radi vizualizacije i potvrde pokrivenosti. 
Iako je pokrivenost koda u `ScheduleService` klasi 100%, u ostalim servisima (`EmployeeService` i `TreatmentService`) ona je niža jer metode koje nisu testirane ne pripadaju mojoj funkcionalnosti. Fokus testiranja bio je isključivo na poslovnoj logici povezanoj s mojim dijelom sustava, što uključuje autentifikaciju zaposlenika, upravljanje dnevnim rasporedima i prikaz statistika tretmana, a sve metode koje su vezane za taj dio su 100% pokrivene testom. <br>


![image](https://github.com/user-attachments/assets/11b03140-e6be-40e6-8b15-8dafb241d856) <br>
![image](https://github.com/user-attachments/assets/d2349998-53cf-4ee9-bbb8-94b1584231e5) <br>

## 2.2 F02, F04, F08 (Anamarija Dominiković)

Jedinično testiranje provelo se nad klasama poslovne logike s primarnim fokusom na `EmployeeService `i `GiftCardService`. Koristio se okvir xUnit u kombinaciji s bibliotekom FakeItEasy za izradu lažnih ovisnosti, čime se pomoću lažnih repozitorija omogućilo izolirano testiranje pojedinih metoda. Zbog izolacijske svrhe, a i lakšeg testiranja, određene metode su se po potrebi refaktorirale kako bi odgovarale testovima. U klasi `EmployeeService `testirale su se metode `AddNewEmployeeAsync(), DeleteEmployeeAsync(), GetAllEmployeesAsync(), GetEmployeesByKeyPhraseAsync(), GetEmployeesByLastNameAsync(), GetEmployeesByNameAsync(), GetEmployeesByRoleAsync(), GetEmployeesByWorkPositionAsync(), GetRolesAsync(), GetWorkPositionsAsync(), IsUsernameTakenAsync(), UpdateEmployeeAsync().` Kod svih metoda testirali su se rubni scenariji, što je bio primarni cilj, a naknadno su se dodali scenariji koji očekuju bacanje iznimki u slučaju neuspjelih unosai uređivanja zaposlenika. Kod metode AddNewEmployeeAsync() osam testova fokusiralo se na očekivanje raznih iznimki prilikom validacije polja unosa podataka o zaposlenicima - prazan email, prazno ime, prezime, prazna lozinka, broj telefona, PIN, sol, lozinka i korisničko ime, stoga su se očekivale iznimke poput `InvalidInputException, ArgumentNullException, InvalidEmployeeDataException, InvalidEmailException, InvalidPhoneNumberException, InvalidPINException`. Iste iznimke upotrijebile su se kod testiranja metode `UpdateEmployeeAsync`, uz obvezan uspješan scenarij uređivanja podataka. Ostale metode poput `GetEmployeesByKeyPhraseAsync(), GetEmployeesByLastNameAsync(), GetEmployeesBynameAsync(), GetEmployeesByRoleAsync(), GetEmployeesByWorkPositionAsync(), IsUsernameTakenAsync()` sadržavale su rubne slučajeve gdje se testiralo uspješno dohvaćanje zaposlenika po zadanim atributima te neuspješni scenarij kada zaposlenici nisu sadržavali element pretraživanja.
Klasa ukupno sadržava 37 testova koji uspješno prolaze po svim zadanim kriterijima, ukupno traju od 1,9 do 3,8 sekundi i analizom uz pomoć Fine Code Coveragea utvrdilo se da je pokrivenost koda testovima 100%, zajedno s kolegičinim udjelom u preostalim metodama.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/employees_service_unit_tests_1_dio.png)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/employees_service_unit_tests_2_dio.png)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/fcc_employeeservice.png)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/employeeservice_usernamaetakenexc.png)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/employeeservice_sve_iznimke.png)

U klasi `GiftCardService `testirale su se metode `AddNewGiftCardAsync(), DeleteGiftCardAsync(), GenerateGiftCardInPdf(), GenerateGiftCardInStringFormat(), GetAllGiftCardsAsync(), GetGiftCardsByPromoCodeAsync(), OpenReceiptPdfAsync(), RecoverGiftCardAsync(), RedeemGiftCardAsync(), UpdateGiftCardAsync()`, za čije se potrebe kod opet morao refaktorirati zbog korištenja FakeItEasy biblioteke za upotrebu lažnih resursa prilikom testiranja. Svi testovi su rubni slučajevi koji obuhvaćaju uspješne i neuspješne scenarije metoda, 18 testova izvodi se u varijabilnom trajanju oko 1,4 sekunde i analizom uz pomoć alata Fine Code Coverage utvrdilo se da je postotak pokrivenosti koda testovima 92.5%.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/giftcard_service_unit_tests.png)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/fcc_giftcardservice.png)

## 2.3 F03, F05, F09 (Katarina Uremović)

Testovi su bili fokusirani na poslovnu logiku aplikacije. Provjeravano je pravilno dohvaćanje podataka, validacija korisničkih unosa, ispravno rukovanje pogrešnim ili nepotpunim unosima, generiranje sadržaja e-mail poruka te korektno ponašanje metoda u raznim situacijama – uključujući i iznimne slučajeve poput pokušaja dodavanja duplikata, nedostajućih vrijednosti ili negativnih brojeva. Također su testirane metode za obradu i parsiranje podataka iz e-mail poruka, kao i izrada poveznica s parametrima. 

Za provođenje jediničnih testova korišten je xUnit, popularan testni okvir za .NET platformu koji omogućuje jednostavno pisanje i organizaciju testova. Kako bi se komponente testirale izolirano, bez ovisnosti o stvarnim bazama podataka ili vanjskim servisima, korištena je biblioteka FakeItEasy za kreiranje lažnih (mock/fake) objekata. Za analizu pokrivenosti koda korišten je dodatak Fine Code Coverage (FCC) u Visual Studiju, koji vizualno prikazuje koliko je koda i grana testirano. Samo izvođenje testova i upravljanje njima provedeno je pomoću Visual Studio Test Explorera.

Ukupno je napisano 55 jediničnih testova, a konkretno za svaku klasu: 

TreatmentService_Test - 17 (trajanje 5,1 sec)
ReviewService_Test -26 (trajanje 4,7 sec)
ReviewFormGmailService_Test -10 (trajanje 1,9 sec)
PromotionService_Test - 2 (trajanje 3,2 sec)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/PromotionServiceTests_ReviewFormGmailServiceTests.png?raw=true)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/ReviewServiceTest.png?raw=true)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TreatmentServiceTests.png?raw=true)

PromotionEmailService i TreatmentService imaju 100% pokrivenost koda jediničnim testovima, dok ReviewService ima nešto manju pokrivenost od 95%. Najmanju pokrivenost ima ReviewFormGmailService od 53%, razlog tomu je što većina njezinih metoda uključuju komunikaciju s vanjskim servisima, konkretno GmailIMAP poslužiteljem. Takve metode nisu najpogodnije za jedinično testiranje te su one testirane kroz integracijske testove. S druge strane metode koje sadrže čistu logiku su jedinično testiranje i ostvaraju 100 % pokrivenost unutar svog dijela koda. 

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/PokrivenostKoda_PromotionEmailService.png?raw=true)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/PokrivenostKoda_ReviewFormGmailService_ReviewService.png?raw=true)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/PokrivenostKoda_TreatmentService.png?raw=true)

# 3. Integracijsko testiranje
## 3.1 F01, F06, F07 (Nika Laštro)
Integracijski testovi su izrađeni koristeći **xUnit** okvir, kao i kod jediničnih testova. Testirano je više servisa: `TreatmentService`, `EmployeeService` i `ScheduleService`. <br> Svaki test priprema vlastite podatke, izvršava metodu servisa te provjerava očekivani ishod, a nakon izvršavanja čisti testne podatke. Testovi pokrivaju validne slučajeve, greške, izuzetke i ponašanja sustava u graničnim uvjetima. 


![image](https://github.com/user-attachments/assets/a327ef89-a465-428f-9c53-74a6ea34d1f0)

## 3.2 F02, F04, F08 (Anamarija Dominiković)
Cilj integracijskog testiranja bio je rad sa stvarnim ovisnostima - stvarnom bazom podataka, koja se čistila od testnih podataka prije i poslije svake interakcije uz pomoć naredbi iz `Database Helper `datoteke u sklopu xUnit testnog okvira. Testirali su se servisi `GiftCardService i EmployeesService`. Kod `EmployeeServicea `izradilo se 37 integracijskih testova koji su testirali primarno rubne slučajeve svih metoda, a onda su se kod unosa novih zaposlenika i uređivanja postojećih dodale validacije unosa da bi se testirale i iznimke koje se u tim slučajevima mogu pojaviti. Testovi traju otprilike 5 sekundi, no vrijeme trajanja je promjenjivo prilikom pokretanja svih testova. `GiftCardService `sadržava 15 integracijskih testova koji također testiraju rubne slučajeve i postavljene iznimke te je trajanje izvođenja testova također promjenjivo - otprilike 7,5 sekundi, što je značajno duže od jediničnih testova koji su se proveli nad istim servisima. U datoteci `DatabaseHelper `metode `DeleteTestGiftCards`() i `DeleteTestEmployees`() pomogle su u brisanju testnih podataka iz baze nakon provođenja integracijskih testova te se time uspješno baza vraćala u početno stanje prije izvođenja testova, i stvarni podatci su ostali netaknuti. Osim razlike u vremenskom izvođenju jedinični i integracijski testovi razlikuju se po tome što se kod jediničnih testova testirala samo logika metoda, izolirana od interakcije sa stvarnom bazom podataka, uz pomoć `FakeItEasy `okvira koji je lažirao stvarne ovisnosti; također se testiralo koristi li servis repozitorij koji mu je dodijeljen, ali nije se testirala stvarna baza ni stvarni podatci. Kod integracijskih testova testirala se upravo integracija slojeva; počevši od servisa, pa repozitoriji, EF Core i stvarna baza podataka te se kreirao stvarni `GlamOfficeDbContext `i pozivale su se stvarne metode koje rade nad pravim entitetima u bazi i prate se njihove promjene u bazi.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/dbHelper.png)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/dbHelper%20(2).png)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/employees_service_integration_tests_1_dio.png)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/employees_service_integration_tests_2_dio.png)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/giftcard_service_integration_tests.png)



## 3.3 F03, F05, F09 (Katarina Uremović)

Tijekom integracijskog testiranja cilj je bio provjeriti međusobnu ispravnost rada različitih komponenti sustava koristeći stvarne ovisnosti, poput testne baze podataka. Testovi su provedeni pomoću xUnit okvira, a operacije su izvršavane nad lokalnom instancom baze, čime je omogućeno realno testiranje spremanja, dohvaćanja i validacije podataka.

Testirane su funkcionalnosti dodavanja i dohvaćanja tretmana, povezivanje s grupama i radnim pozicijama, te validacija unosa. Također je testirana obrada korisničkih recenzija, uključujući unos u bazu, dohvat po kriterijima (korisnik, zaposlenik, tretman) i izračun prosječnih ocjena. Svi upiti i transformacije podataka pokazali su ispravnost i stabilnost.

Funkcionalnost slanja e-mailova za prikupljanje recenzija također je obuhvaćena, ali je zbog ovisnosti o vanjskom Gmail servisu slanje e-maila testirano korištenjem FakeItEasy biblioteke, kojom je simuliran poziv servisa. Time je potvrđena ispravna logika bez stvarne komunikacije s vanjskim sustavima.

Tijekom provedbe integracijskog testiranja korištene su pomoćne klase koje su olakšale pripremu, čišćenje i kontrolu testnog okruženja. Jedna od ključnih pomoćnih klasa bila je DatabaseHelper, koja sadrži metode za čišćenje podataka u testnoj bazi. Ova klasa korištena je u gotovo svim integracijskim testovima, posebno onima koji se odnose na TreatmentService, kako bi se osiguralo da baza podataka bude u poznatom i kontroliranom stanju prije i nakon svakog testa. Time je postignuta izoliranost testova i izbjegnuti su konflikti s prethodnim podacima, što je ključna praksa kod integracijskog testiranja s bazom podataka.

Testovi su uspješno prošli, a sustav je pokazao ispravnu suradnju između slojeva aplikacije. Ukupno je napisano 23 testa, a konkretno za svaku klasu:

GmailService - 1 (trajanje 39ms)
ReviewFormGmailService - 1 (trajanje 1,4 sec)
ReviewService - 11 (trajanje 9,8 sec)
TreatmentService - 10 (trajanje 11,3 sec)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/ReviewServiceTest_Integration.png?raw=true)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/GmailServiceTests_Integration.png?raw=true)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/ReviewFormGmailServiceTests_Integration.png?raw=true)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TreatmentServiceTests_Integration.png?raw=true)

# 4. Uspostavljanje CI/CD cjevovoda
## 4.1 Izgradnja i statička analiza (Nika Laštro)
U sklopu projekta izrađen je CI/CD cjevovod pod nazivom `Build and Static Analysis`. Cjevovod se automatski pokreće prilikom svake promjene na master grani (`push` ili `pull` request), ali se može pokrenuti i ručno putem `workflow_dispatch` mehanizma. Tijekom izvođenja, najprije se preuzima izvorni kôd, zatim se konfiguriraju alati **MSBuild** i **NuGet**, nakon čega se obavlja obnova svih **NuGet** paketa definiranih u rješenju. <br>


Nakon pripreme okruženja, cjevovod nastavlja s izgradnjom pojedinačnih slojeva aplikacije: `BusinessLogicLayer`,` DataAccessLayer`, `EntityLayer`, `PdfFactory` i `PresentationLayer`. Svaki od njih se gradi u Release konfiguraciji i s uključenom statičkom analizom koda (`RunCodeAnalysis=true`). Na taj način omogućeno je pravovremeno uočavanje potencijalnih grešaka u kodu, kao i održavanje konzistentnosti glavne grane. <br>


![image](https://github.com/user-attachments/assets/e3954e6b-4ee3-4292-9712-19aff41c5070)

## 4.2 Provjera ranjivosti NuGet paketa (Anamarija Dominiković)

Izrađeni cjevovod `CI - Vulnerable Packages Check` se automatski pokreće pri svakom `pushu`, `pull requestu` na master granu ili ručnim pokretanjem preko `GitHubActions `sučelja. Tijekom njegova izvršavanja se izvorni kod iz repozitorija preuzima, postavlja se .NET SDK (verzija 7.0) kako bi se omogućilo korištenje alata `dotnet `te se pomoću naredbe `nuget restore` obnavljaju svi NuGet paketi za rješenje. Pokretanjem naredbe `dotnet list package --vulnerable` analiziraju se svi korišteni NuGet paketi i ispisuje se postoji li neka poznata sigurnosna ranjivost. Cjevovod neće zaustaviti build ako se ranjivosti pronađu, nego ih samo prikazuje u logu, čime se timu i članovima ukazuje na potencijalne sigurnosne probleme u korištenim paketima.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/checkpackages.png)

## 4.3 Build and Release aplikacije (Katarina Uremović)


Za potrebe automatizacije izgradnje i distribucije aplikacije razvijen je CI/CD cjevovod pomoću GitHub Actions, nazvan "Build and Release". Pokreće se pri svakom pushu ili pull requestu na glavnu granu, kao i ručno. Cjevovod koristi `actions/checkout` za preuzimanje koda, postavlja .NET 8.0 okruženje i obnavlja NuGet pakete. Svi projektni slojevi, osim WPF-a, izgrađuju se naredbom `dotnet build`, dok se WPF aplikacija gradi pomoću MSBuild-a detektiranog kroz `vswhere.exe`.

Nakon uspješne izgradnje, binarni izlaz `PresentationLayer` projekta komprimira se u ZIP arhivu `GlamOffice_WPF_Release.zip` i prenosi na GitHub kao artefakt. Time se omogućuje jednostavno preuzimanje i dijeljenje aplikacije bez potrebe za lokalnim `buildanjem`.

Automatizirani proces osigurava pouzdanu, ponovljivu izgradnju aplikacije neovisno o razvojnim okruženjima članova tima, čime se ostvaruje osnovna razina DevOps prakse i profesionalna priprema za distribuciju softvera. Dodatno, pomoćne klase korištene u testiranju osigurale su stabilnost integracijskih testova i lakše upravljanje testnim podacima.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/BuildAndReleaseWorkflow.png?raw=true)
![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/BuildAndReleaseWorkflow_Artifacts.png?raw=true)

# 5. Razvoj vođen testiranjem (TDD)

## 5.2. Implementacija jednostavne funkcionalnosti TDD pristupom (Anamarija Dominiković)

U sklopu zadatka implementirale su se dvije nove funkcionalnosti koristeći TDD, a to su validacija PIN-a unutar `EmployeeService `klase i provjera postojanja promo koda u `GiftCardService` klasi.

### 5.2.1. Razvoj metode `IsValidPIN `- `EmployeeService`
Crvena faza: Najprije je napisan test `IsValidPIN_ValidPIN_ReturnsTrue`, koji je očekivano pao jer metoda `IsValidPIN `još nije bila implementirana.

TDD_1-DIO

Zelena faza: Sljedeće je implementirana minimalna verzija metode `IsValidPIN `koja u početku uspoređuje vrijednost s hardkodiranim stringom.

TDD_2_DIO

Test je nakon implementacije metode prošao zbog usporedbe hardkodiranog zapisa:

TDD_3_DIO

Refaktoriranje: Metoda je proširena tako da validira sve OIB-e koji imaju točno 11 znamenki i isključivo sadrže brojke:

TDD_4_DIO

Refaktoriranje: Osim postojeće metode, dodana je još jedna metoda `IsValidPIN_InvalidLength_ReturnsFalse` koja provjerava drugi rubni slučaj kad PIN nema točno 11 znamenki:

TDD_5_DIO

### 5.2.2. Razvoj metode `IsPromoCodeTaken`- `GiftCardService`

Crvena faza: Prvo se napisao test `IsPromoCodeTakenAsync_PromoCodeExists_ReturnsTrue `koji koristi `FakeItEasy `za simulaciju repozitorija te pada zbog nepostojanja implementirane metode:

TDD_6_DIO

Zelena faza: Implementirala se metoda `IsPromoCodeTaken `koja koristi repozitorij za pronalaženje kartice prema promo kodu i vraća true kada postoji:

TDD_7_DIO

Test je sada prošao:

TDD_8_DIO

Refaktoriranje: Metoda je poboljšana tako da baca iznimku ako je promo kod prazan ili null:

TDD_9_DIO


## 5.3. Implementacija jednostavne funkcionalnosti uz TDD razvoj (Katarina Uremović)

U sklopu ovog zadatka implementirala sam dvije nove metode unutar poslovne logike aplikacije koristeći pristup TDD razvoja. Funkcionalnosti koje su implementirane uključuju metodu `GetTreatmentsBelowAveragePriceAsync` u servisu za rad s tretmanima i `GetBelowAverageEmployeeRatingsAsync` u servisu za recenzije. Za obje metode korišten je `red-green-refactor` ciklus razvoja.

Za metodu `GetTreatmentsBelowAveragePriceAsync` najprije sam napisala jedinični test koji očekuje da metoda vrati samo one tretmane čija je cijena manja od prosječne. Budući da metoda tada još nije postojala, test se nije mogao izvršiti i ispravno je pao u fazi kompajliranja – što je i očekivano u prvoj, `crvenoj fazi`. 

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TDD_Katarina_1.png?raw=true)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TDD_Katarina_2.png?raw=true)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TDD_Katarina_3.png?raw=true)

U zelenoj fazi sam implementirala osnovnu verziju metode koja dohvaća sve tretmane iz baze, računa njihovu prosječnu cijenu i vraća one koji su jeftiniji od toga prosjeka. Nakon toga test je uspješno prošao jer je metoda ispravno filtrirala tretmane. 

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TDD_Katarina_ZelenaFaza.png?raw=true)

U `refaktor` fazi pojednostavila sam kod tako što sam zamijenila ručnu izgradnju rezultata korištenjem LINQ izraza i metoda `Select` te ponovno iskoristila postojeću metodu za mapiranje `Treatment` entiteta u `TreatmentDTO`.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TDD_Katarina_Refaktoriranje.png?raw=true)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TDD_Katarina_TestProlazi.png?raw=true)

Sličan pristup koristila sam i za drugu metodu – `GetBelowAverageEmployeeRatingsAsync`. Prvo sam napisala test koji očekuje da metoda vrati popis zaposlenika čiji je prosjek ocjena manji od ukupnog prosjeka svih zaposlenika. S obzirom da metoda nije postojala, test nije prošao. 

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TDD_Katarina_PadTesta_TreatmentService.png?raw=true)

Nakon toga sam u zelenoj fazi implementirala metodu koja dohvaća sve recenzije, računa prosječnu ocjenu po zaposleniku, zatim računa ukupni prosjek i filtrira one zaposlenike čije su ocjene ispod toga prosjeka. Test je prošao jer su rezultati bili očekivani. 

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TDD_Katarina_ZelenaFaza_TreatmentService.png?raw=true)

U `refaktor` fazi dodatno sam pojednostavila kod izdvajajući logiku mapiranja u pomoćne metode i primjenjujući grupiranje i agregaciju putem LINQ-a.

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TDD_Katarina_RefaktoriranjeFaza_TreatmentService.png?raw=true)

![image](https://github.com/foivz/tikpp25-adominiko22-nlastro22-kuremovic22/blob/master/Documentation/TDD_Katarina_ProlazakTesta_TreatmentService.png?raw=true)

Primjenom TDD pristupa osigurala sam da se funkcionalnost razvija s jasnim fokusom na zahtjeve, da je pokrivena testovima od početka te da je implementacija lako održiva i pregledna.

# 6. Recenzija programskog koda

## 6.2. Recenzija kodova (Anamarija Dominiković)

Metode koje su se implementirale TDD pristupom na zasebnoj feature grani su pushane na GitHub repozitorij i kreiran je pull request u kojem se opisalo koje promjene u kodu su se izvele kako bi ostale članice tima dobile uvid u postojeće promjene i time lakše vizualizirale promjene. Za ocjenjivače su se povukle obje kolegice koje su kod naposlijetku recenzirale i mergeale s master granom.

pull_request_Anamarija_Zahtjev

Isti postupak ponovile su i kolegice, tako da sam i ja bila recezent njihova koda. Kod kolegice Katarine, nakon prolaska koda CI/CD cjevovodima koji su se prethodno implementirali, klikom na tab Files Changed za sve promjene se utvrdilo da su validne, razlike su vidljive, ali sve je bilo prihvatljivo, stoga se samo napisao pozitivan komentar i prihvatio merge.

pull_request_katarina_sve

Isti postupak se dogodio i kod kolegice Nike, koja je implementirala veću količinu novog koda, stoga je trebalo riješiti postavljene konflikte, napisati komentar i mergeati granu s masterom.

pull_request_nika_sve

# 7. Upotreba umjetne inteligencije

## 7.2. Korištenje `GitHub Copilota u GiftCardServiceu` (Anamarija Dominiković)
Samostalnom procjenom utvrđeno je da u servisu za darovne kartice postoji još prostora za napredak i implementaciju novih metoda, stoga se GitHub Copilota zamolilo da mi implementira metodu koja će u već spomenutom servisu provjeravati je li darovna kartica istekla s obzirom na njezin datum:

copilot_1_dio

GitHUb Copilot dao je dosta preciznu metodu `IsGiftCardExpired `upotrebljujući isti stil pisanja kao ja, stoga se metoda samo zalijepila u servis.

Sljedeći korak podrazumijevao je zadavanje izrade jediničnih testova, zbog čega se upit Copilotu morao malo precizirati, uz naglašavanje korištenja Arrange-Act-Assert uzorka pisanja testa, kao i način nazivanja testnih metoda koji podrazumijeva oblik: nazivtestiranemetode_štotestradi_očekivaniishod. GitHub Copilot je iznenađujuće brzo, precizno i jednostavno izgenerirao čak tri jednostavne testne metode za slučaj kada je darovna kartica istekla (`IsGiftCardExpired_ExpirationDateInPast_ReturnsTrue`), kada je još aktivna (`IsGiftCardExpired_ExpirationDateInFuture_ReturnsFalse`) i kada datuma uopće nema (`IsGiftCardExpired_ExpirationDateNull_ReturnsFalse`). Testne metode su samo zalijepljene u kreiranu testnu klasu i testirane, te su sve tri uspješno prošle, čime se mogla potvrditi uspješnost izvođenja zadatka.

copilot_sve_slike

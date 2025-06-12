U okviru Projekta 2 studenti, raspodijeljeni u iste timove, provode i dokumentiraju korake navedene u ovoj dokumentaciji. Sav programski kod, testovi i drugi razvojni artefakti koji nastanu bit će postavljeni u GitHub repozitorij projekta, isti kao i za Projekt 1. Analize i pojašnjenja provedenih koraka bit će objavljeni na Wiki stranici repozitorija na trenutnoj stranici - Projekt 2. U svakom poglavlju će biti potpoglavlje svake članice tima vezano uz njezine funkcionalnosti.

# 1. Ispravak pogrešaka i unaprjeđenje programskog koda
## 1.1 F01, F06, F07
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


![image](https://github.com/user-attachments/assets/e69c099e-7621-41f4-81bd-55695ca585a8) <br>
Zahvaljujući ovom razdvajanju, glavna metoda LogIn postala je kraća i jasnija, a svaka pomoćna metoda odgovorna je za jednu logičku cjelinu. <br>
**Povezanost klasa** <br>


![image](https://github.com/user-attachments/assets/0ecff82c-a4ce-4592-a6d1-4d9f2881f4f7) <br>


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

## 1.2 F02, F04, F08
### 1.2.1 Ispravak pogrešaka


* **F02_S01_C02 – Prikaz kartice zaposlenika samo prijavljenim administratorima** <br>
U funkcionalnosti je, prema scenariju za testiranje, zamišljeno da se modul "Employees" otvara samo prijavljenim administratorima. Test je u prvotnoj provjeri pao, no u ispravku grešaka se u konstruktor `ucSideBarMenu.xaml.cs` datoteke dodala provjera LoggedEmployee-a, gdje se u slučaju da uloga prijavljenog nije 1 (Administrator) vidljivost gumba Employees skriva.

SLIKA FO2_S01_C02


* **F02_S03_C02 – Brisanje podataka iz obveznog polja pri uređivanju zaposlenika** <br>
U funkcionalnosti je prema scenariju za testiranje zamišljeno da se nakon otvaranja modula pod nazivom "Employees" u slučaju uređivanja obveznih podataka ne dozvoli spremanje praznih unosa, no taj test je pao. U ispravljenoj verziji prije poziva servisa u metodi `btnSaveChanges_Click` kod `ucEditEmployeeDetails.xaml.cs` datoteke ubacila se validacija svih polja, tako da se u slučaju praznog unosa i pokušaja spremanja pojavi Message Box s obavijesti: "All fields must be filled".

SLIKA F02_S03_C02

* **F08_S02_C04 – Brisanje podataka iz obveznog polja pri uređivanju zaposlenika** <br>
Prilikom testiranja dodavanja nove darovne kartice, u testu je predviđeno da se ne smije dozvoliti spremanje kartice bez generiranog promo koda, što sustav inicijalno dozvoljava. Promjene u kodu sastojale su se od dodavanja nove validacije unutar `btnAddNewGiftCard_Click` metode koja bi provjeravala je li `txtPromoCode.Text` prazan ili samo sadržava razmake.

SLIKA F08_S02_C04

* **F08_S03_C01 – Uređivanje iznosa na darovnoj kartici** <br>
U testu je zamišljeno da, u slučaju iskorištavanja određene darovne kartice, status bude promijenjen s `Active `na `Redeemed `te u polju `Value` uvijek piše početni iznos kartice, a u polju `Amount To Spend` da se unosi iznos koliki klijent želi trenutno potrošiti te da se, sukladno tome, automatski oduzima i postavlja dostupan iznos nakon spremanja. To se i popravilo u metodi `btnsaveChanges_Click` kod `ucEditGiftCardsSideBar.xaml.cs` datoteke tako da se su se prvo parsirale `Value `i `Amount to Spend` vrijednosti; `txtValue.Text` predstavlja originalnu postavljenu vrijednost poklon kartice te se parsira i sprema u `originalValue` te se ne ažurira nigdje dalje u kodu kako bi uvijek ostala ista. `txtAmountToSpend.Text` predstavlja iznos koji klijent može i želi potrošiti te se parsira u `spendAmount`, koji se kasnije koristi za validaciju i ažuriranje `ToSpend`. Ostavljena je validacija da se ne smije unijeti u `Amount To Spend` veći iznos nego što je sama vrijednost kartice. Nakon što se status kartice iz `Active `prenese u `Redeemed`, svaki put kad se klikne `Save Changes` i status je `Redeemed`, iz prethodnog `ToSpend` iznosa se oduzima novi iznos - `spendNow`, čime se `ToSpend` ažurira i postaje sve manji, što simulira potrošnju iznosa s kartice.` txtAmountToSpend.Text` se ispisuje kao `spendNow`, što znači da korisnik vidi unos koji je odabrao za trenutnu potrošnju, ali se on oduzima za buduće potrošnje.

SLIKE F08_S03_C01 1 I 2. DIO

* **F08_S03_C05 – Usklađenost datuma kod darovnih kartica** <br>
Kod uređivanja stavki darovne kartice potrebno je namjestiti da se `Redemption Date` (datum iskorištavanja kartice) postavi u periodu od `Activation datea` do `Expiration datea`, a prvotno su se dozvoljavali bilo koji datumi. U trenutnoj projektnoj fazi omogućilo se da se u `ucEditGiftCardsSideBar.xaml.cs` datoteci metode `btnsaveChanges_Click` lokalnim varijablama `activationDate, expirationDate i redemptionDate` provjeri dozvoljeni interval te izbaci greška ako je `redemptionDate` svojom vrijednošću izvan tog intervala.


SLIKA F08_S03_C05

* **F08_S03_C06 – Usklađenost iznosa kod darovnih kartica** <br>
U istoj metodi i .xaml.cs datoteci kao u prethodnom testnom primjeru trebalo se onemogućiti unošenje iznosa za potrošnju koji je veći od ukupne kartične vrijendnosti, što se jednostavno implementiralo dodatnom validacijom gdje se uspoređuje `spendAmount` i `originalValue`:

SLIKA F08_S03_C06

* **NFZ_05_C01 – Otvaranje priručnika za pomoć u korištenju aplikacije pritiskom na tipku F1** <br>
Jedan od rijetkih nefunkcionalnih zahtjeva koji je pao bio je da se pritiskom na tipku F1 otvori priručnik za pomoć u uporabi aplikacije, što se popravilo dodavanjem novog WPF prozora (HelpWindow.xaml) u kojem su se u Gridu minimalnim dizajnom dodale općenite upute za korištenje aplikacije:

SLIKA NFZ_05_C01_1dio

Zatim se u `MainWindow` dodao i `KeyDown` handler te metoda `MainWindow_PreviewKeyDown` kako bi svi elementi mogli reagirati na F1, a `ShowDialog` blokira aplikaciju dok se help prozor ne zatvori.

SLIKA NFZ_05_C01_2dio

***

### 1.2.2 Unaprjeđenje programskog koda

***

* **Metode u GiftCardRepository** <br>
Ciljane metode `GiftCardRepositoryja` koje su se ispravljale su imale povezanost klasa veću od 10 (`GetGiftCardsByPromoCodeAsync(), UpdateGiftCardAsync(), RedeemGiftCardAsync()`), stoga je cilj bio smanjiti tu povezanost ispod 10. Višestruko korištenje koda za postavljanje polja između dvaju objekata sada ide preko metode `CopyFields` koja služi za mapiranje podataka iz jednog objekta `GiftCard` u drugi (npr. `GiftCardDb`), čime se izbjegava duplicirani kod za pojedinačno kopiranje svakog svojstva ručno; servisni sloj sada nema potrebe znati kako se polja prenose, ni kako izgleda `GiftCard `entitet, te se time ostvarila enkapsulacija. Korištenje `items `umjesto `context.GiftCards` dodatno je smanjilo ovisnost o konkretnom `Entity Framework` kontekstu.

SLIKE U 4 DIJELA + ono ispravljeno

Time se povezanost klasa s prvotnih vrijednosti 11 i 12 smanjila na 10, 3 i 5:

ispravljeno

***

* **Metode u EmployeesRepository** <br>
Metode `EmployeesRepositoryja` koje su imale povezanost klasa 17 (`GetAllEmployeesAsync(), GetEmployeesByNameAsync(), GetEmployeesByLastNameAsync(), GetEmployeesByKeyPhraseAsync(), GetEmployeesByWorkPOsitionAsync() i GetEmployeesByRoleAsync()`) bile su primarne za smanjivanje povezanosti. Uveo se centralizirani upitni izraz GetBaseEmployeeQuery(), tako da se izbacilo ponavljanje join i select logike u svakoj metodi. Time se omogućilo da sve metode koje vrše pretragu zaposlenika koriste isti temeljni upit i dodaju Where() uvjet, čime se izbjegla duplikacija koda i smanjenje povezanosti jer logika upita nije raspršena. 

slike employeesrepository

Time su se početne vrijednosti povezanosti klasa sa 17 spustile na 9:

slike ispravljeno

# 2. Jedinično testiranje
# 3. Integracijsko testiranje
# 4. Uspostavljanje CI/CD cjevovoda
# 5. Razvoj vođen testiranjem (TDD)
# 6. Recenzija programskog koda
# 7. Upotreba umjetne inteligencije
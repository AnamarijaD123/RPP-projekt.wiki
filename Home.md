# 1. Sistemsko testiranje
## 1.1. Plan testiranja
### Uvod
 **Svrha** <br>
Svrha ovog dokumenta je definiranje i strukturiranje procesa testiranja desktop aplikacije GlamOffice razvijene u okviru kolegija Razvoj programskih proizvoda. Testni plan omogućava sustavan i organiziran pristup testiranju kako bi se osigurala stabilnost, sigurnost, funkcionalnost i učinkovitost aplikacije prije puštanja u stvarno korištenje.
Dokument sadrži okvirnu strukturu testiranja funkcionalnosti koje su određene članice tima, izuzev funkcionalnih zahtjeva pod šiframa F04, F08 i F10 iz Readme.md dokumenta kolegija Razvoj programskih proizvoda koje je razvijao kolega, implementirale u sklopu kolegija Razvoj programskih proizvoda, uključujući pristup, metodologije, obuhvat testiranja, odgovornosti tima i potrebne resurse.
Testni plan će se koristiti tijekom cijele faze testiranja kao glavni vodič za provođenje testova, praćenje grešaka i donošenje odluka temeljenih na rezultatima testiranja. Također služi kao referenca svim dionicima projekta radi praćenja napretka i kvalitete proizvoda.

 **Opseg** <br>
Testiranjem će biti obuhvaćeni sljedeći funkcionalni i nefunkcionalni aspekti aplikacije GlamOffice:

Funkcionalni zahtjevi koji će biti testirani:
   * Prijava korisnika putem QR koda ili korisničkih podataka (F01)
   * Administracija zaposlenicima i generiranje ID kartica (F02)
   * CRUD operacije nad uslugama (F03)
   * Rezervacija tretmana i slanje potvrda (F04)
   * Recenzije korisnika i prikaz ocjena (F05)
   * Upravljanje rasporedom zaposlenika (F06)
   * Statistički prikaz potražnje (F07)
   * Sustav darovnih kartica i PDF prikaz (F08)
   * Slanje promotivnih ponuda putem e-maila (F09)

Nefunkcionalni zahtjevi koji će biti testirani:
* Izgled i upotrebljivost korisničkog sučelja (NFZ-1 do NFZ-5)
* Performanse i odziv sustava pod opterećenjem (NFZ-6 do NFZ-10)
* Kompatibilnost s različitim Windows okruženjima i bazama podataka (NFZ-11 do NFZ-13)
* Sigurnost podataka i zaštita korisničkih informacija (NFZ-14 do NFZ-17)


 **Dionici** <br>
U procesu testiranja sudjeluju i/ili su zainteresirani sljedeći dionici:
* Razvojni tim (Anamarija Dominiković, Nika Laštro, Katarina Uremović) <br>
Odgovorni za implementaciju i otklanjanje prijavljenih grešaka te optimizaciju aplikacije.


### Pristup
 **Koraci provedbe** <br>

Korake provedbe definirane za testiranje GlamOffice programskog rješenja čine:
1. Planiranje testiranja, što podrazumijeva definiranje rasporeda testiranja i utvrđivanje ciljeva testiranja
2. Izvršavanje testnih scenarija
3. Bilježenje rezultata
4. Izvršavanje testova prihvatljivosti
5. Bilježenje rezultata
6. Izvršavanje procesa nefunkcionalnog testiranja
7. Bilježenje rezultata
8. Analiza programskog koda
9. Bilježenje rezultata
10. Izrada izvještaja

 **Raspored testiranja** <br>
* **Datum početka testiranja:** 4. travnja 2025. godine
* **Datum završetka testiranja:** 15. travnja 2025. godine
* **Kontrolne točke:** redoviti sastanci na tjednoj razini, provjeravanje napisane dokumentacije i dogovori oko pisanja budućih dijelova dokumentacije
* **Rokovi:** predviđen završetak testiranja jest do 10. travnja 2025. godine, no tolerira se odstupanje od maksimalno 5 dana u izradi izvještaja i završetku projekta

 **Testno okruženje** <br>
* **Hardver:** laptop
* **Softver:** sustav Windows 11
* **Konfiguracija:** računalo treba biti povezano s internetom zbog pristupa podatcima sa servera

 **Alati i tehnologije** <br>

Od alata i tehnologija upotrebljavat će se Visual Studio s instaliranim alatima poput ReqNRoll-a za upravljanje zahtjevima i dokumentaciju korisničkih scenarija, SonarQube-a za analizu kvalitete koda i otkrivanje potencijalnih grešaka, FlaUI-ja za automatizirano UI testiranje Windows aplikacija te Gherkina za pisanje testnih scenarija u razumljivom jeziku koji povezuje poslovne zahtjeve s automatiziranim testovima.

 **Metrike** <br>
* **Gustoća grešaka:** definira se broj grešaka na 1000 linija koda
* **Pokrivenost testovima:** svaka funkcionalnost treba imati minimalno 3 scenarija, a svaki scenarij minimalno 5 testnih slučajeva, osim ako kontekst i scenarij ne nalažu manje zbog jednostavnosti funkcionalnosti
* **Stopa prolaska/pada testova:** tolerirat će se do 40% palih testova

 **Izvještavanje** <br>
* **Način izvještavanja:** redoviti izvještaji na dnevnoj bazi koji se dodaju na Wiki stranicu u GitHub repozitoriju, instantno obavještavanje o identificiranim greškama i eventualnim promjenama u testiranju

 **Testni tim** <br>
* Anamarija Dominiković
* Nika Laštro
* Katarina Uremović

Sve članice tima su u ulogama developera, testnih inženjera i testnih analitičara.

 **Kriteriji uspjeha** <br>
* Bugovi niskog prioriteta mogu biti poznati, ali ne smiju utjecati na osnovnu funkcionalnost
* U trenutku puštanja programskog rješenja ne smije biti kritičnih i visokih grešaka koje se nisu riješile
* Svi testovi se moraju proći
* Prolazak nekritičnih testova mora biti preko 65%


### Testovi

***

* ### F01 - Prijava korisnika
**SCENARIJ 1**

| **NASLOV**                  | F01_S01  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti prijavu korisnika pomoću skeniranja QR koda uz kontrolu pristupa prema ulozi korisnika. |
| **PREDUVJETI**| Korisnik ima valjani račun u sustavu i funkcionalnu kameru. |

| **Identifikator** | F01_S01_C01 |
| ------- | ---------- |
| **Opis** | Neispravan QR kod |
| **Preduvjeti** | Korisnik se nalazi na formi za odabir načina prijave |
| **Popis testnih koraka** | 1. Korisnik odabire prijavu skeniranjem QR koda <br> 2. Korisnik odabire kameru <br> 3. Korisnik klikne na gumb "Start camera" <br> 4. Korisnik postavi neispravan QR kod ispred kamere i čeka da se skenira |
| **Očekivani rezultat** | Aplikacija ostaje na formi za prijavu i ispiše poruku o neispravnom QR kodu - "The QR code is invalid or does not contain correct data" |
| **Stvarni rezultat** | Aplikacija ostaje na formi za prijavu i ispiše poruku o neispravnom QR kodu - "The QR code is invalid or does not contain correct data" |
| **Status** | Prošao |

| **Identifikator** | F01_S01_C02 |
| ------- | ---------- |
| **Opis** | Ispravan QR kod |
| **Preduvjeti** | Korisnik se nalazi na formi za odabir načina prijave |
| **Popis testnih koraka** | 1. Korisnik odabire prijavu skeniranjem QR koda <br> 2. Korisnik odabire kameru <br> 3. Korisnik klikne na gumb "Start camera" <br> 4. Korisnik postavi ispravan QR kod ispred kamere i čeka da se skenira |
| **Očekivani rezultat** | Aplikacija gasi kameru i preusmjerava korisnika na početni ekran, na kojemu piše "Welcome <ime_korisnika> (Role: <broj_uloge>)" |
| **Stvarni rezultat** | Aplikacija gasi kameru i preusmjerava korisnika na početni ekran, na kojemu piše "Welcome <ime_korisnika> (Role: <broj_uloge>)" |
| **Status** | Prošao |


| **Identifikator** | F01_S01_C03 |
| ------- | ---------- |
| **Opis** | Klik na opciju "Scan QR Code" vodi korisnika na formu za prijavu skeniranjem QR koda |
| **Preduvjeti** | Korisnik se nalazi na formi za odabir načina prijave |
| **Popis testnih koraka** | 1. Korisnik odabire prijavu pomoću QR koda|
| **Očekivani rezultat** | Aplikacija preusmjeri korisnika na formu za prijavu skeniranjem QR koda |
| **Stvarni rezultat** |  Aplikacija preusmjeri korisnika na formu za prijavu skeniranjem QR koda |
| **Status** | Prošao |


| **Identifikator** | F01_S01_C04 |
| ------- | ---------- |
| **Opis** | Klik na gumb "Start camera" pali kameru |
| **Preduvjeti** | Korisnik se nalazi na formi za skeniranje QR koda |
| **Popis testnih koraka** | 1. Korisnik odabire kameru iz padajućeg izbornika <br> 2. Korisnik klikne gumb "Start camera" |
| **Očekivani rezultat** | Aplikacija pokrene kameru i prikaže sliku |
| **Stvarni rezultat** | Aplikacija pokrene kameru i prikaže sliku  |
| **Status** | Prošao |


| **Identifikator** | F01_S01_C05 |
| ------- | ---------- |
| **Opis** | Klik na gumb "Cancel" preusmjerava korisnika na ekran za biranje načina prijave. |
| **Preduvjeti** | Korisnik se nalazi na formi za skeniranje QR koda |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Cancel" |
| **Očekivani rezultat** | Aplikacija otvara ekran za biranje načina prijave. |
| **Stvarni rezultat** | Aplikacija otvara ekran za biranje načina prijave. |
| **Status** | Prošao |

| **Identifikator** | F01_S01_C06 |
| ------- | ---------- |
| **Opis** | Izlaskom iz forme za prijavu skeniranjem QR koda gasi kameru |
| **Preduvjeti** | Korisnik se nalazi na formi za skeniranje QR koda |
| **Popis testnih koraka** | 1. Korisnik odabere kameru iz padajućeg izbornika <br> 2. Korisnik klikne gumb "Start camera" <br> 3. Korisnik odabere drugu kameru koja nije funkcionalna iz padajućeg izbornika <br> 4. Korisnik klikne gumb "Start camera" <br> 5. Korisnik klikne gumb "Cancel" |
| **Očekivani rezultat** | Aplikacija ugasi kameru i odvede korisnika na ekran za biranje načina prijave. |
| **Stvarni rezultat** | Aplikacija ne ugasi kameru, ali odvede korisnika na ekran za biranje načina prijave.  |
| **Status** | Pao |

| **Identifikator** | F01_S01_C07 |
| ------- | ---------- |
| **Opis** | Ispravno učitavanje dostupnih kamera u padajućem izborniku |
| **Preduvjeti** | Korisnik se nalazi na formi za skeniranje QR koda |
| **Popis testnih koraka** | 1. Korisnik klikne na padajući izbornik. |
| **Očekivani rezultat** | Aplikacija prikazuje popis dostupnih kamera uređaja. |
| **Stvarni rezultat** | Aplikacija prikazuje popis dostupnih kamera uređaja. |
| **Status** | Prošao |

**SCENARIJ 2**
| **NASLOV**                  | F01_S02 |
|----------------------------|----------------|
| **SVRHA** | Omogućiti prijavu korisnika unosom korisničkog imena i lozinke uz kontrolu pristupa prema ulozi korisnika. |
| **PREDUVJETI**| Korisnik ima valjani račun u sustavu |

| **Identifikator** | F01_S02_C01 |
| ------- | ---------- |
| **Opis** | Neispravno korisničko ime |
| **Preduvjeti** | Korisnik se nalazi na formi za odabir načina prijave |
| **Popis testnih koraka** | 1. Korisnik odabire prijavu pomoću korisničkog imena i lozinke <br> 2. Korisnik upisuje "user"(nepostojeći korisnik) u polje za upis korisničkog imena <br> 3. Korisnik unosi lozinku "123" u polje za unos lozinke <br> 4. Korisnik klikne gumb "Log In"|
| **Očekivani rezultat** | Aplikacija ostaje na formi za prijavu i ispisuje poruku "Incorrect data" tj. poruku da su podaci neispravni. |
| **Stvarni rezultat** | Aplikacija ostaje na formi za prijavu i ispisuje poruku "Incorrect data" što je u skladu s očekivanim rezultatom |
| **Status** | Prošao |

| **Identifikator** | F01_S02_C02 |
| ------- | ---------- |
| **Opis** | Neispravna lozinka |
| **Preduvjeti** | Korisnik se nalazi na formi za odabir načina prijave |
| **Popis testnih koraka** | 1. Korisnik odabire prijavu pomoću korisničkog imena i lozinke <br> 2. Korisnik upisuje "nika" u polje za upis korisničkog imena <br> 3. Korisnik unosi lozinku "111"(neispravna lozinka) u polje za unos lozinke <br> 4. Korisnik klikne gumb "Log In"|
| **Očekivani rezultat** | Aplikacija ostaje na formi za prijavu i ispisuje poruku "Incorrect data" tj. poruku da su podaci neispravni. |
| **Stvarni rezultat** | Aplikacija ostaje na formi za prijavu i ispisuje poruku "Incorrect data" što je u skladu s očekivanim rezultatom |
| **Status** | Prošao |

| **Identifikator** | F01_S02_C03 |
| ------- | ---------- |
| **Opis** | Neispravni korisnički podaci |
| **Preduvjeti** | Korisnik se nalazi na formi za odabir načina prijave |
| **Popis testnih koraka** | 1. Korisnik odabire prijavu pomoću korisničkog imena i lozinke <br> 2. Korisnik upisuje "user"(nepostojeći korisnik) u polje za upis korisničkog imena <br> 3. Korisnik unosi lozinku "123" u polje za unos lozinke <br> 4. Korisnik klikne gumb "Log In"|
| **Očekivani rezultat** | Aplikacija ostaje na formi za prijavu i ispisuje poruku "Incorrect data" tj. poruku da su podaci neispravni. |
| **Stvarni rezultat** | Aplikacija ostaje na formi za prijavu i ispisuje poruku "Incorrect data" što je u skladu s očekivanim rezultatom |
| **Status** | Prošao |

| **Identifikator** | F01_S02_C04 |
| ------- | ---------- |
| **Opis** | Ispravno uneseni podaci administratora |
| **Preduvjeti** | Korisnik se nalazi na formi za odabir načina prijave |
| **Popis testnih koraka** | 1. Korisnik odabire prijavu pomoću korisničkog imena i lozinke <br> 2. Korisnik upisuje "admin"(postojeći administrator) u polje za upis korisničkog imena <br> 3. Korisnik unosi lozinku "rpp" u polje za unos lozinke <br> 4. Korisnik klikne gumb "Log In"|
| **Očekivani rezultat** | Aplikacija preusmjerava korisnika na početni ekran, na kojemu piše "Welcome admin (Role: 1)" |
| **Stvarni rezultat** | Aplikacija preusmjerava korisnika na početni ekran, na kojemu piše "Welcome admin (Role: 1)" |
| **Status** | Prošao |

| **Identifikator** | F01_S02_C05 |
| ------- | ---------- |
| **Opis** | Ispravno uneseni podaci zaposlenika |
| **Preduvjeti** | Korisnik se nalazi na formi za odabir načina prijave |
| **Popis testnih koraka** | 1. Korisnik odabire prijavu pomoću korisničkog imena i lozinke <br> 2. Korisnik upisuje "anda"(postojeći zaposlenik) u polje za upis korisničkog imena <br> 3. Korisnik unosi lozinku "9tAZZT6b" u polje za unos lozinke <br> 4. Korisnik klikne gumb "Log In"|
| **Očekivani rezultat** | Aplikacija preusmjerava korisnika na početni ekran, na kojemu piše "Welcome anda (Role: 2)" |
| **Stvarni rezultat** | Aplikacija preusmjerava korisnika na početni ekran, na kojemu piše "Welcome anda (Role: 2)" |
| **Status** | Prošao |

| **Identifikator** | F01_S02_C06 |
| ------- | ---------- |
| **Opis** | Prazna polja za unos korisničkih podataka |
| **Preduvjeti** | Korisnik se nalazi na formi za odabir načina prijave |
| **Popis testnih koraka** | 1. Korisnik odabire prijavu pomoću korisničkog imena i lozinke <br> 2. Korisnik klikne gumb "Log In"|
| **Očekivani rezultat** | Aplikacija ostaje na formi za prijavu i ispisuje poruku "Enter username and password" tj. poruku da su podaci nisu upisani |
| **Stvarni rezultat** | Aplikacija ostaje na formi za prijavu i ispisuje poruku "Enter username and password" tj. poruku da su podaci nisu upisani |
| **Status** | Prošao |

| **Identifikator** | F01_S02_C07 |
| ------- | ---------- |
| **Opis** | Klik na opciju "Enter username and password" vodi korisnika na formu za prijavu unosom korisničkih podataka |
| **Preduvjeti** | Korisnik se nalazi na formi za odabir načina prijave |
| **Popis testnih koraka** | 1. Korisnik odabire prijavu unosom korisničkih podataka |
| **Očekivani rezultat** | Aplikacija preusmjeri korisnika na formu za prijavu unosom korisničkih podataka |
| **Stvarni rezultat** | Aplikacija preusmjeri korisnika na formu za prijavu unosom korisničkih podataka |
| **Status** | Prošao |

| **Identifikator** | F01_S02_C08 |
| ------- | ---------- |
| **Opis** | Klik na gumb "Cancel" preusmjerava korisnika na ekran za biranje načina prijave. |
| **Preduvjeti** | Korisnik se nalazi na formi za prijavu unosom korisničkih podataka |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Cancel" |
| **Očekivani rezultat** | Aplikacija otvara ekran za biranje načina prijave. |
| **Stvarni rezultat** | Aplikacija otvara ekran za biranje načina prijave. |
| **Status** | Prošao |

**SCENARIJ 3**
| **NASLOV**                  | F01_S03 |
|----------------------------|----------------|
| **SVRHA** | Omogućiti odjavu korisnika |
| **PREDUVJETI**| Korisnik ima valjani račun u sustavu i funkcionalnu kameru. |

| **Identifikator** | F01_S03_C01 |
| ------- | ---------- |
| **Opis** | Klik na gumb "Yes" |
| **Preduvjeti** | Korisnik je prijavljen u sustav |
| **Popis testnih koraka** | 1. Korisnik odabire gumb za otvaranje izbornika s desne strane <br> 2. Korisnik klikne na gumb "Logout" <br> 3. Korisnik klikne na odabir "Yes" |
| **Očekivani rezultat** | Aplikacija preusmjerava na ekran za biranje načina prijave |
| **Stvarni rezultat** |  Aplikacija preusmjerava na ekran za biranje načina prijave  |
| **Status** | Prošao |

| **Identifikator** | F01_S03_C02 |
| ------- | ---------- |
| **Opis** | Klik na gumb "No" |
| **Preduvjeti** | Korisnik je prijavljen u sustav |
| **Popis testnih koraka** | 1. Korisnik odabire gumb za otvaranje izbornika s desne strane <br> 2. Korisnik klikne na gumb "Logout" <br> 3. Korisnik klikne na odabir "No" |
| **Očekivani rezultat** | Aplikacija zatvara pop up prozor i ne odjavljuje korisnika. |
| **Stvarni rezultat** |  Aplikacija zatvara pop up prozor i ne odjavljuje korisnika. |
| **Status** | Prošao |

| **Identifikator** | F01_S03_C03 |
| ------- | ---------- |
| **Opis** | Klik na gumb "x" |
| **Preduvjeti** | Korisnik je prijavljen u sustav |
| **Popis testnih koraka** | 1. Korisnik odabire gumb za otvaranje izbornika s desne strane <br> 2. Korisnik klikne na gumb "Logout" <br> 3. Korisnik klikne na odabir "x" |
| **Očekivani rezultat** | Aplikacija zatvara pop up prozor i ne odjavljuje korisnika. |
| **Stvarni rezultat** |  Aplikacija ne zatvara pop up prozor i ne odjavljuje korisnika. |
| **Status** | Pao |

***


* ### F02 - Administracija i upravljanje zaposlenicima
**SCENARIJ 1**

| **NASLOV**                  | F02_S01  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti administratorima ispravan pregled postojećih zaposlenika u sustavu.|
| **PREDUVJETI**| Korisnik je prijavljen u ulozi administratora. |

| **Identifikator** | F02_S01_C01 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu prijavljenim administratorima |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". |
| **Očekivani rezultat** | Aplikacija otvara modul te se prikazuje tablično popis svih zaposlenika i njihovih podataka (PIN, Firstname, Lastname, Email, Username, Password, Salt, Phone number, Role, Work Position). |
| **Stvarni rezultat** | Aplikacija otvara modul te se prikazuje tablično popis svih zaposlenika i njihovih podataka (PIN, Firstname, Lastname, Email, Username, Password, Salt, Phone number, Role, Work Position). |
| **Status** | Prošao |

| **Identifikator** | F02_S01_C02 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu samo prijavljenim administratorima |
| **Preduvjeti** | Korisnik se prijavio s ulogom regularnog korisnika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Employees". |
| **Očekivani rezultat** | Aplikacija ne otvara modul jer nije vidljiv regularnim korisnicima. |
| **Stvarni rezultat** | Aplikacija otvara modul te se prikazuje tablično popis svih zaposlenika i njihovih podataka (PIN, Firstname, Lastname, Email, Username, Password, Salt, Phone number, Role, Work Position). |
| **Status** | Pao|

| **Identifikator** | F02_S01_C03 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu sortiranih po imenu uzlazno |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire iz opcija sortiranja "Name ascending".|
| **Očekivani rezultat** | Aplikacija prikazuje korisnike sortirane uzlazno po imenu. |
| **Stvarni rezultat** | Aplikacija prikazuje korisnike sortirane uzlazno po imenu. |
| **Status** | Prošao |

| **Identifikator** | F02_S01_C04 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu sortiranih po imenu silazno|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire iz opcija sortiranja "Name descending".|
| **Očekivani rezultat** | Aplikacija prikazuje korisnike sortirane silazno po imenu. |
| **Stvarni rezultat** | Aplikacija prikazuje korisnike sortirane silazno po imenu. |
| **Status** | Prošao |

| **Identifikator** | F02_S01_C05 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu sortiranih po prezimenu silazno|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire iz opcija sortiranja "Surname descending".|
| **Očekivani rezultat** | Aplikacija prikazuje korisnike sortirane silazno po prezimenu. |
| **Stvarni rezultat** | Aplikacija prikazuje korisnike sortirane silazno po prezimenu. |
| **Status** | Prošao |

| **Identifikator** | F02_S01_C06 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu sortiranih po prezimenu uzlazno|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire iz opcija sortiranja "Surname ascending".|
| **Očekivani rezultat** | Aplikacija prikazuje korisnike sortirane uzlazno po prezimenu. |
| **Stvarni rezultat** | Aplikacija prikazuje korisnike sortirane uzlazno po prezimenu. |
| **Status** | Prošao |

| **Identifikator** | F02_S01_C07 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu filtriranih po upisanom imenu|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire iz opcija filtriranja "Name" <br> 3. Administrator upisuje ime nekog zaposlenika, npr. Ana.|
| **Očekivani rezultat** | Aplikacija prikazuje sve korisnike s imenom Ana. |
| **Stvarni rezultat** | Aplikacija prikazuje sve korisnike s imenom Ana. |
| **Status** | Prošao |

| **Identifikator** | F02_S01_C08 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu filtriranih po upisanom nepostojećem imenu|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire iz opcija filtriranja "Name" <br> 3. Administrator upisuje nepostojeće ime, npr. Jozo.|
| **Očekivani rezultat** | Aplikacija prikazuje praznu tablicu. |
| **Stvarni rezultat** | Aplikacija prikazuje praznu tablicu. |
| **Status** | Prošao |


| **Identifikator** | F02_S01_C09 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu filtriranih po upisanom prezimenu|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire iz opcija filtriranja "Surname" <br> 3. Administrator upisuje prezime nekog zaposlenika, npr. Dominikovic.|
| **Očekivani rezultat** | Aplikacija prikazuje sve korisnike s prezimenom Dominikovic. |
| **Stvarni rezultat** | Aplikacija prikazuje sve korisnike s prezimenom Dominikovic. |
| **Status** | Prošao |

| **Identifikator** | F02_S01_C10 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu filtriranih po upisanom nepostojećem prezimenu|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire iz opcija filtriranja "Surname" <br> 3. Administrator upisuje nepostojeće prezime, npr. Mikić.|
| **Očekivani rezultat** | Aplikacija prikazuje praznu tablicu. |
| **Stvarni rezultat** | Aplikacija prikazuje praznu tablicu. |
| **Status** | Prošao |

| **Identifikator** | F02_S01_C11 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu filtriranih po upisanoj ključnoj riječi|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire iz opcija filtriranja "Key word" <br> 3. Administrator upisuje bilo koju riječ iz atributa tablice ili skup slova, npr. "mil".|
| **Očekivani rezultat** | Aplikacija prikazuje sve korisnike koji u podatcima sadržavaju niz znakova "mil". |
| **Stvarni rezultat** | Aplikacija prikazuje sve korisnike koji u podatcima sadržavaju niz znakova "mil".  |
| **Status** | Prošao |

| **Identifikator** | F02_S01_C12 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu filtriranih po odabranoj radnoj poziciji|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire iz opcija filtriranja "Work position" <br> 3. Administrator odabire jednu od radnih pozicija koja mu se nudi u padajućem izborniku, npr. "Cosmetologist".|
| **Očekivani rezultat** | Aplikacija prikazuje sve korisnike kojima je radna pozicija Cosmetologist. |
| **Stvarni rezultat** | Aplikacija prikazuje sve korisnike kojima je radna pozicija Cosmetologist.  |
| **Status** | Prošao |

| **Identifikator** | F02_S01_C13 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih zaposlenika u sustavu filtriranih po odabranoj ulozi u sustavu |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire iz opcija filtriranja "Role" <br> 3. Korisnik odabire jednu od uloga koja mu se nudi u padajućem izborniku, npr. "Administrator".|
| **Očekivani rezultat** | Aplikacija prikazuje sve korisnike kojima je uloga u sustavu Administrator. |
| **Stvarni rezultat** | Aplikacija prikazuje sve korisnike kojima je uloga u sustavu Administrator.  |
| **Status** | Prošao |

| **Identifikator** | F02_S01_C14 |
| ------- | ---------- |
| **Opis** | Detaljni prikaz odabranog zaposlenika |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire jednog zaposlenika i klikne na gumb "Show".|
| **Očekivani rezultat** | Aplikacija prikazuje sve podatke o odabranom korisniku u desnoj bočnoj traci.|
| **Stvarni rezultat** | Aplikacija prikazuje sve podatke o odabranom korisniku u desnoj bočnoj traci. |
| **Status** | Prošao |

| **Identifikator** | F02_S01_C15 |
| ------- | ---------- |
| **Opis** | Detaljni prikaz zaposlenika |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator  klikne na gumb "Show".|
| **Očekivani rezultat** | Aplikacija otvara Message Box s upozorenjem "Please select an employee first".|
| **Stvarni rezultat** | Aplikacija otvara Message Box s upozorenjem "Please select an employee first". |
| **Status** | Prošao |

**SCENARIJ 2**

| **NASLOV**                  | F02_S02  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti dodavanje novih zaposlenika u sustav. |
| **PREDUVJETI**| Korisnik je prijavljen u sustav u ulozi administratora. |

| **Identifikator** | F02_S02_C01 |
| ------- | ---------- |
| **Opis** | Uspješno dodavanje novog zaposlenika |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator klikne na gumb "Add" 3. Administrator unosi sve podatke u predviđena polja (PIN/OIB zaposlenika, ime, prezime, e-mail, korisničko ime, broj telefona, ulogu, radnu poziciju) <br> 4. Administrator klikne gumb "Generate Salt and Password" za generiranje soli i random lozinke. <br> 5. Administrator nakon izgenerirane soli i lozinke klikne na gumb "Save". <br> 6. Administrator klikne na spremljenog korisnika i klikne na gumb "Show". <br> 7. Kod detaljnog prikaza korisnika administrator klikne na gumb "Generate QR Code". <br> 8. Nakon generiranja QR koda, administrator klikne na gumb "Download QR Code".|
| **Očekivani rezultat** | Aplikacija uspješno sprema novog korisnika i prikaz se osvježi, a QR kod se izgenerira i preuzme na Desktop u .pdf formatu. |
| **Stvarni rezultat** | Aplikacija uspješno sprema novog korisnika i prikaz se osvježi, a QR kod se izgenerira i preuzme na Desktop u .pdf formatu.  |
| **Status** | Prošao |

| **Identifikator** | F02_S02_C02 |
| ------- | ---------- |
| **Opis** | Pokušaj dodavanja novog zaposlenika s nedostajanjem obveznih podataka: uloge u sustavu i radnog mjesta|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator klikne na gumb "Add" 3. Administrator unosi sve podatke u predviđena polja (PIN/OIB zaposlenika, ime, prezime, e-mail, korisničko ime, broj telefona), ali izostavi Role i Work position <br> 4. Administrator klikne gumb "Generate Salt and Password" za generiranje soli i random lozinke. <br> 5. Administrator nakon izgenerirane soli i lozinke klikne na gumb "Save".|
| **Očekivani rezultat** | Aplikacija otvara Message Box s porukom "All fields must be filled". |
| **Stvarni rezultat** | Aplikacija otvara Message Box s porukom "All fields must be filled". |
| **Status** | Prošao |

| **Identifikator** | F02_S02_C03 |
| ------- | ---------- |
| **Opis** | Pokušaj dodavanja novog zaposlenika s nedostajanjem obveznih podataka: imena i prezimena|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator klikne na gumb "Add" 3. Administrator unosi sve podatke u predviđena polja (PIN/OIB zaposlenika, e-mail, korisničko ime, broj telefona, ulogu, radno mjesto), ali izostavi unos imena i prezimena <br> 4. Administrator klikne gumb "Generate Salt and Password" za generiranje soli i random lozinke. <br> 5. Administrator nakon izgenerirane soli i lozinke klikne na gumb "Save".|
| **Očekivani rezultat** | Aplikacija otvara Message Box s porukom "All fields must be filled". |
| **Stvarni rezultat** | Aplikacija otvara Message Box s porukom "All fields must be filled". |
| **Status** | Prošao |

| **Identifikator** | F02_S02_C04 |
| ------- | ---------- |
| **Opis** | Pokušaj dodavanja novog zaposlenika s nedostajanjem obveznih podataka: soli i lozinke|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator klikne na gumb "Add" 3. Administrator unosi sve podatke u predviđena polja (ime, prezime, PIN/OIB zaposlenika, e-mail, korisničko ime, broj telefona, ulogu, radno mjesto) <br> 4. Administrator klikne na gumb "Save".|
| **Očekivani rezultat** | Aplikacija otvara Message Box s porukom "All fields must be filled". |
| **Stvarni rezultat** | Aplikacija otvara Message Box s porukom "All fields must be filled". |
| **Status** | Prošao |

| **Identifikator** | F02_S02_C05 |
| ------- | ---------- |
| **Opis** | Pokušaj dodavanja novog zaposlenika s neispravnim unosom PIN-a/OIB-a|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator klikne na gumb "Add" 3. Administrator unosi sve podatke u predviđena polja ( e-mail, ime, prezime, korisničko ime, broj telefona, ulogu, radno mjesto), ali za OIB stavi samo 3 znaka: "123" <br> 4. Administrator klikne gumb "Generate Salt and Password" za generiranje soli i random lozinke. <br> 5. Administrator nakon izgenerirane soli i lozinke klikne na gumb "Save".|
| **Očekivani rezultat** | Aplikacija otvara Message Box s porukom "OIB must contain exactly 11 digits". |
| **Stvarni rezultat** | Aplikacija otvara Message Box s porukom "OIB must contain exactly 11 digits". |
| **Status** | Prošao |

| **Identifikator** | F02_S02_C06 |
| ------- | ---------- |
| **Opis** | Pokušaj dodavanja novog zaposlenika s neispravnim formatom e-pošte|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator klikne na gumb "Add" 3. Administrator unosi sve podatke u predviđena polja ( PIN/OIB zaposlenika, ime, prezime, korisničko ime, broj telefona, ulogu, radno mjesto), ali za adresu e-pošta stavi niz znakova: "xyz" <br> 4. Administrator klikne gumb "Generate Salt and Password" za generiranje soli i random lozinke. <br> 5. Administrator nakon izgenerirane soli i lozinke klikne na gumb "Save".|
| **Očekivani rezultat** | Aplikacija otvara Message Box s porukom "Invalid e-mail format. It must contain @ and a valid domain". |
| **Stvarni rezultat** | Aplikacija otvara Message Box s porukom "Invalid e-mail format. It must contain @ and a valid domain". |
| **Status** | Prošao |

| **Identifikator** | F02_S02_C07 |
| ------- | ---------- |
| **Opis** | Pokušaj dodavanja novog zaposlenika s već postojećim korisničkim imenom|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator klikne na gumb "Add" 3. Administrator unosi sve podatke u predviđena polja ( PIN/OIB zaposlenika, ime, prezime, broj telefona, ulogu, radno mjesto), ali za korisničko ime upotrijebi već u sustavu postojeće: "aanic" <br> 4. Administrator klikne gumb "Generate Salt and Password" za generiranje soli i random lozinke. <br> 5. Administrator nakon izgenerirane soli i lozinke klikne na gumb "Save".|
| **Očekivani rezultat** | Aplikacija otvara Message Box s porukom "This username is already taken. Please choose another one" |
| **Stvarni rezultat** | Aplikacija otvara Message Box s porukom "This username is already taken. Please choose another one". |
| **Status** | Prošao |

| **Identifikator** | F02_S02_C08 |
| ------- | ---------- |
| **Opis** | Pokušaj dodavanja novog zaposlenika i odustajanje|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator klikne na gumb "Add" <br> 3. Administrator unosi sve podatke u predviđena polja (PIN/OIB, korisničko ime, ime, prezime, broj telefona, ulogu, radno mjesto) <br> 4. Administrator klikne gumb "Generate Salt and Password" za generiranje soli i random lozinke. <br> 5. Administrator nakon izgenerirane soli i lozinke klikne na gumb "Cancel".|
| **Očekivani rezultat** | Aplikacija zatvara bočnu traku i opet se prikazuju svi zaposlenici. |
| **Stvarni rezultat** | Aplikacija zatvara bočnu traku i opet se prikazuju svi zaposlenici.|
| **Status** | Prošao |

**SCENARIJ 3**
| **NASLOV**                  | F02_S03 |
|----------------------------|----------------|
| **SVRHA** | Administratoru omogućiti izmjenu podataka zaposlenika u sustavu |
| **PREDUVJETI**| Korisnik je prijavljen u ulozi administratora. |

| **Identifikator** | F02_S03_C01 |
| ------- | ---------- |
| **Opis** | Uspješna izmjena podataka korisnika |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire jednog zaposlenika iz tabličnog prikaza i klikne na gumb "Show". <br> 3. Administrator klikne na gumb "Edit". <br> 4. Administrator izmijeni podatke u predviđenim poljima (npr. PIN/OIB, korisničko ime, ime, prezime, broj telefona, ulogu, radno mjesto) <br> 5. Administrator klikne na gumb "Save".|
| **Očekivani rezultat** | Aplikacija spremi podatke za određenog zaposlenika i osvježi prikaz u tablici. |
| **Stvarni rezultat** |  Aplikacija spremi podatke za određenog zaposlenika i osvježi prikaz u tablici. |
| **Status** | Prošao |

| **Identifikator** | F02_S03_C02 |
| ------- | ---------- |
| **Opis** | Pokušaj izmjene podataka korisnika uz brisanje podataka iz nekog obveznog polja |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire jednog zaposlenika iz tabličnog prikaza i klikne na gumb "Show". <br> 3. Administrator klikne na gumb "Edit". <br> 4. Administrator izmijeni podatke u predviđenim poljima (npr. PIN/OIB, korisničko ime, ime, prezime, broj telefona, ulogu, radno mjesto), ali izuzme neko od navedenih polja brišući njegov sadržaj, npr. izbriše ime zaposlenika <br> 5. Administrator klikne na gumb "Save".|
| **Očekivani rezultat** | Aplikacija otvara Message Box s porukom: "All fields must be filled". |
| **Stvarni rezultat** |  Aplikacija spremi podatke za određenog zaposlenika i osvježi prikaz u tablici. |
| **Status** | Pao|

| **Identifikator** | F02_S03_C03 |
| ------- | ---------- |
| **Opis** | Odustajanje od izmjene podataka korisnika |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire jednog zaposlenika iz tabličnog prikaza i klikne na gumb "Show". <br> 3. Administrator klikne na gumb "Edit". <br> 4. Administrator izmijeni podatke u predviđenim poljima (npr. PIN/OIB, korisničko ime, ime, prezime, broj telefona, ulogu, radno mjesto), ali klikne na gumb "Cancel"|
| **Očekivani rezultat** | Aplikacija zatvara bočnu traku i ne sprema promjene. |
| **Stvarni rezultat** | Aplikacija zatvara bočnu traku i ne sprema promjene. |
| **Status** | Prošao|

**SCENARIJ 4**
| **NASLOV**                  | F02_S04 |
|----------------------------|----------------|
| **SVRHA** | Administratoru omogućiti brisanje zaposlenika u sustavu |
| **PREDUVJETI**| Korisnik je prijavljen u ulozi administratora. |

| **Identifikator** | F02_S04_C01 |
| ------- | ---------- |
| **Opis** | Uspješno brisanje podataka korisnika |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire jednog zaposlenika iz tabličnog prikaza i klikne na gumb "Show". <br> 3. Administrator klikne na gumb "Delete". <br> 4. Administratoru se otvori dodatni prozor s porukom "Are you sure you want to delete (ime odabranog zaposlenika)?" <br> 5. Administrator klikne na gumb "Yes".|
| **Očekivani rezultat** | Aplikacija izbriše podatke za određenog zaposlenika i osvježi prikaz u tablici. |
| **Stvarni rezultat** |  Aplikacija izbriše podatke za određenog zaposlenika i osvježi prikaz u tablici. |
| **Status** | Prošao |

| **Identifikator** | F02_S04_C02 |
| ------- | ---------- |
| **Opis** | Odustajanje od brisanja podataka korisnika |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora i nalazi se na početnom ekranu nakon prijave |
| **Popis testnih koraka** | 1. Administrator otvara modul pod nazivom "Employees". <br> 2. Administrator odabire jednog zaposlenika iz tabličnog prikaza i klikne na gumb "Show". <br> 3. Administrator klikne na gumb "Delete". <br> 4. Administratoru se otvori dodatni prozor s porukom "Are you sure you want to delete (ime odabranog zaposlenika)?" <br> 5. Administrator klikne na gumb "No".|
| **Očekivani rezultat** | Aplikacija zatvori bočni panel. |
| **Stvarni rezultat** |  Aplikacija zatvori bočni panel.  |
| **Status** | Prošao |
***

* ### F03- Administracija usluga

**SCENARIJ 1**

| **NASLOV**                  | F03_S01  |
|----------------------------|----------------|
| **SVRHA**                  | Omogućiti ispravno dodavanje nove usluge u bazu podataka.  |
| **PREDUVJETI**| Korisnik mora biti prijavljen u aplikaciju. |

| **Identifikator** | F03_S01_C01|
| ------- | ---------- |
| **Opis** | Testiranje unosa nove usluge sa svim ispravnim podacima. |
| **Popis testnih koraka** | 1. Otvoriti modul za upravljanje uslugama <br> 2. Kliknuti na gumb "Add" <br> 3. Unijeti sva polja sa ispravnim podacima <br> 4. Kliknuti gumb "Save"  |
| **Očekivani rezultat** | Aplikacija sprema novu uslugu i prikazuje ju u popisu usluga. |
| **Stvarni rezultat** | Aplikacija sprema novu uslugu i u tablici prikazuje novu uslugu sa svim unešenim podacima. |
| **Status** | Prošao |


| **Identifikator** | F03_S01_C02|
| ------- | ---------- |
| **Opis** | Testiranje unosa nove usluge samo sa obaveznim podacima, što su naziv, cijena i trajanje. |
| **Popis testnih koraka** | 1. Otvoriti modul za upravljanje uslugama <br> 2. Kliknuti na gumb "Add" <br> 3. Unijeti podatke samo u polja Name, Price i Duration. <br> 4. Kliknuti gumb "Save"  |
| **Očekivani rezultat** | Aplikacija sprema novu uslugu i prikazuje novu uslugu s unešenim podacima. |
| **Stvarni rezultat** | Aplikacija sprema novu uslugu i u tablici prikazuje novu uslugu s unešenim podacima. |
| **Status** | Prošao |

| **Identifikator** | F03_S01_C03|
| ------- | ---------- |
| **Opis** | Testiranje unosa nove usluge bez obaveznog podatka, naziv. |
| **Popis testnih koraka** | 1. Otvoriti modul za upravljanje uslugama <br> 2. Kliknuti na gumb "Add" <br> 3. Unijeti podatke u sva polja osim u polje Name. <br> 4. Kliknuti gumb "Save"  |
| **Očekivani rezultat** |  Aplikacija otvara Message Box s porukom "Name, Price and Duration fields are required." |
| **Stvarni rezultat** | Aplikacija otvara Message Box s porukom "Name, Price and Duration fields are required." |
| **Status** | Prošao |

| **Identifikator** | F03_S01_C04|
| ------- | ---------- |
| **Opis** | Testiranje unosa nove usluge bez obaveznog podatka, cijena. |
| **Popis testnih koraka** | 1. Otvoriti modul za upravljanje uslugama <br> 2. Kliknuti na gumb "Add" <br> 3. Unijeti podatke u sva polja osim u polje Price. <br> 4. Kliknuti gumb "Save"  |
| **Očekivani rezultat** |  Aplikacija otvara Message Box s porukom "Name, Price and Duration fields are required." |
| **Stvarni rezultat** | Aplikacija otvara Message Box s porukom "Name, Price and Duration fields are required." |
| **Status** | Prošao |

| **Identifikator** | F03_S01_C05|
| ------- | ---------- |
| **Opis** | Testiranje unosa nove usluge bez obaveznog podatka, trajanje. |
| **Popis testnih koraka** | 1. Otvoriti modul za upravljanje uslugama <br> 2. Kliknuti na gumb "Add" <br> 3. Unijeti podatke u sva polja osim u polje Duration. <br> 4. Kliknuti gumb "Save"  |
| **Očekivani rezultat** |  Aplikacija otvara Message Box s porukom "Name, Price and Duration fields are required." |
| **Stvarni rezultat** | Aplikacija otvara Message Box s porukom "Name, Price and Duration fields are required." |
| **Status** | Prošao |


| **Identifikator** | F03_S01_C06|
| ------- | ---------- |
| **Opis** | Testiranje pokušaja dodavanja usluge koja već postoji u bazi. |
| **Popis testnih koraka** | 1. Otvoriti modul za upravljanje uslugama <br> 2. Kliknuti na gumb "Add" <br> 3. Unijeti podatke u sva polja. <br> 4. Kliknuti gumb "Save" <br> 5. Kliknuti na gumb "Add" <br> 6. Unijeti iste podatke. <br> 7. Kliknuti na gumb "Save"   |
| **Očekivani rezultat** | Aplikacije prikazuje poruku o pogrešci "Treatment with this name already exists." |
| **Stvarni rezultat** | Aplikacije sprema duplikat usluge. |
| **Status** | Pao |

| **Identifikator** | F03_S01_C07|
| ------- | ---------- |
| **Opis** | Testiranje gumba za odustajanje od unosa nove usluge. |
| **Popis testnih koraka** |  1. Otvoriti modul za upravljanje uslugama <br> 2. Kliknuti na gumb "Add" <br> 3. Kliknuti gumb "Cancel" |
| **Očekivani rezultat** | Aplikacije zatvara prozor za dodavanje nove usluge. |
| **Stvarni rezultat** | Aplikacije zatvara prozor za dodavanje nove usluge. |
| **Status** | Prošao |

**SCENARIJ 2**

| **NASLOV**                  | F03_S02 |
|----------------------------|----------------|
| **SVRHA**                  | Aplikacija treba omogućiti prikaz podataka pojedinog proizvoda.  |
| **PREDUVJETI**| Korisnik treba biti prijavljen u aplikaciju te postoji barem jedna usluga u sustavu. |

| **Identifikator** | F03_S02_CO1 |
| ------- | ---------- |
| **Opis** | Otvaranje detaljnih podataka o usluzi nakon odabira usluge. |
| **Popis testnih koraka** |  1. Kliknuti na postojeću uslugu. <br> 2. Kliknuti gumb "Show" |
| **Očekivani rezultat** | Aplikacija otvara podatke o usluzi. |
| **Stvarni rezultat** | Aplikacija otvara podatke o usluzi |
| **Status** | Prošao |

| **Identifikator** | F03_S02_C02 |
| ------- | ---------- |
| **Opis** | Otvaranje detaljnih podataka bez odabira željene usluge. |
| **Popis testnih koraka** |  1. Kliknuti gumb "Show" |
| **Očekivani rezultat** | Aplikacija otvara Message Box s porukom "No treatmen selected. Please select a treatment from the list.". |
| **Stvarni rezultat** |  Aplikacija otvara Message Box s porukom "No treatmen selected. Please select a treatment from the list.". |
| **Status** | Prošao |


**SCENARIJ 3**

| **NASLOV**                  | F03_S03  |
|----------------------------|----------------|
| **SVRHA**                  |  Aplikacija treba omogućiti izmjenu podataka o uslugama i pravilno spremiti promjene. |
| **PREDUVJETI**| Korisnik mora biti prijavljen u aplikaciju i postoji barem jedna usluga u sustavu. |

| **Identifikator** | F03_S03_C01 |
| ------- | ---------- |
| **Opis** | Promjena cijene postojeće usluge. |
| **Popis testnih koraka** | 1. Kliknuti na postojeću uslugu. <br> 2. Kliknuti gumb "Show" <br> 3. Kliknuti gumb "Edit" <br> 4. Unijeti novu cijenu proizvoda. <br> 5. Kliknuti gumb "Save" |
| **Očekivani rezultat** | Aplikacija ažurira podatke o usluzi. |
| **Stvarni rezultat** | Aplikacija ažurira podatke o usluzi. |
| **Status** | Prošao |

| **Identifikator** | F03_S03_C02 |
| ------- | ---------- |
| **Opis** | Brisanje obaveznih podataka i pokušaj spremanja. |
| **Popis testnih koraka** | 1. Kliknuti na postojeću uslugu. <br> 2. Kliknuti gumb "Show" <br> 3. Kliknuti gumb "Edit" <br> 4. Izbrisati naziv usluge. <br> 5. Kliknuti gumb "Save" |
| **Očekivani rezultat** | Aplikacija treba otvoriti Message Box sa porukom "Name, Price and Duration fields are required.". |
| **Stvarni rezultat** | Aplikacija ažurira podatke. |
| **Status** | Pao |

| **Identifikator** | F03_S03_C03|
| ------- | ---------- |
| **Opis** | Testiranje gumba za odustajanje od ažuriranja podataka usluge. |
| **Popis testnih koraka** |  1. Otvoriti modul za upravljanje uslugama <br> 2. Kliknuti na gumb "Add" <br> 3. Kliknuti gumb "Cancel" |
| **Očekivani rezultat** | Aplikacija zatvara prozor za dodavanje nove usluge. |
| **Stvarni rezultat** | Aplikacije zatvara prozor za dodavanje nove usluge. |
| **Status** | Prošao |

**SCENARIJ 4**

| **NASLOV**                  | F03_S04  |
|----------------------------|----------------|
| **SVRHA**                  |  Aplikacija treba omogućiti brisanje odabrane usluge iz aplikacije. |
| **PREDUVJETI**| Korisnik mora biti prijavljen u aplikaciju i postoji barem jedna usluga u sustavu. |

| **Identifikator** | F03_S04_C01 |
| ------- | ---------- |
| **Opis** | Brisanje odabrane usluge. |
| **Popis testnih koraka** | 1. Kliknuti na postojeću uslugu. <br> 2. Kliknuti gumb "Show" <br> 3. Kliknuti gumb "Delete" <br> 4. U Message Box-u odabrati opciju "Yes" |
| **Očekivani rezultat** | Aplikacija briše podatke o usluzi. |
| **Stvarni rezultat** | Aplikacija briše podatke o usluzi. |
| **Status** | Prošao |

| **Identifikator** | F03_S04_C02|
| ------- | ---------- |
| **Opis** | Testiranje gumba za odustajanje od brisanja podataka usluge. |
| **Popis testnih koraka** |  1. Otvoriti modul za upravljanje uslugama <br> 2. Kliknuti na gumb "Add" <br> 3. Kliknuti gumb "Delete" <br> U Message Box-u odbrati opciju "No" |
| **Očekivani rezultat** | Aplikacija ne briše podatke o usluzi. |
| **Stvarni rezultat** | Aplikacija ne briše podatke o usluzi. |
| **Status** | Prošao |

**SCENARIJ 5**

| **NASLOV**                  |  F03_S05  |
|----------------------------|----------------|
| **SVRHA**                  | Aplikacija treba omogućiti prikaz grupe tretmana. |
| **PREDUVJETI**| Korisnik mora biti prijavljen u aplikaciju. |

| **Identifikator** | F03_S05_C01 |
| ------- | ---------- |
| **Opis** | Testiranje prikaza grupa usluga u aplikaciju. |
| **Popis testnih koraka** | 1. Otvoriti upravljanje uslugama. <br> 2. Kliknuti gumb "Groups"  |
| **Očekivani rezultat** | Otvara se prikaz grupa tretmana. |
| **Stvarni rezultat** | Otvara se prikaz grupa tretmana. |
| **Status** | Prošao |


**SCENARIJ 6**

| **NASLOV**                  |  F03_S06  |
|----------------------------|----------------|
| **SVRHA**                  | Aplikacija treba omogućiti dodavanje grupe tretmana. |
| **PREDUVJETI**| Korisnik mora biti prijavljen u aplikaciju. |

| **Identifikator** | F03_S06_CO1 |
| ------- | ---------- |
| **Opis** | Testiranje dodavanja nove grupe usluge u aplikaciju. |
| **Popis testnih koraka** | 1. Otvoriti upravljanje uslugama. <br> 2. Kliknuti gumb "Groups <br> 3. Kliknuti gumb "Add Group" <br> 4. Unijeti naziv grupe. <br> 5. Kliknuti "Save"  |
| **Očekivani rezultat** | Aplikacija sprema novu grupu uslugu. |
| **Stvarni rezultat** | Aplikacija sprema novu grupu uslugu. |
| **Status** | Prošao |

| **Identifikator** | F03_S06_C02 |
| ------- | ---------- |
| **Opis** | Testiranje dodavanja nove grupe usluga u aplikaciju bez unosa naziva. |
| **Popis testnih koraka** | 1. Otvoriti upravljanje uslugama. <br> 2. Kliknuti gumb "Groups <br> 3. Kliknuti gumb "Add Group" <br> 4. Kliknuti "Save".  |
| **Očekivani rezultat** | Aplikacija otvara Message Box sa porukom "Group name cannot be empty." |
| **Stvarni rezultat** | Aplikacija otvara Message Box sa porukom "Group name cannot be empty." |
| **Status** | Prošao |


**SCENARIJ 7**

| **NASLOV**                  |  F03_S07  |
|----------------------------|----------------|
| **SVRHA**                  | Aplikacija treba omogućiti brisanje grupe tretmana. |
| **PREDUVJETI** | Korisnik mora biti prijavljen u aplikaciju. |

| **Identifikator** | F03_S07_C01 |
| ------- | ---------- |
| **Opis** | Testiranje brisanja grupe usluga u aplikaciju. |
| **Popis testnih koraka** | 1. Otvoriti upravljanje uslugama. <br> 2. Kliknuti gumb "Groups <br> 3. Odabrati željenu grupu usluge. <br> 5. Kliknuti "Delete"  |
| **Očekivani rezultat** | Aplikacija briše grupu uslugu. |
| **Stvarni rezultat** | Aplikacija briše grupu uslugu. |
| **Status** | Prošao |

| **Identifikator** | F03_S07_C02 |
| ------- | ---------- |
| **Opis** | Testiranje brisanja grupe usluga bez odabira grupe. |
| **Popis testnih koraka** | 1. Otvoriti upravljanje uslugama. <br> 2. Kliknuti gumb "Groups <br>  4. Kliknuti "Delete".  |
| **Očekivani rezultat** | Aplikacija otvara Message Box sa porukom "No group selected. Please select a group to delete." |
| **Stvarni rezultat** | Aplikacija otvara Message Box sa porukom "No group selected. Please select a group to delete." |
| **Status** | Prošao |

**SCENARIJ 8**

| **NASLOV**                  |  F03_S08  |
|----------------------------|----------------|
| **SVRHA**                  | Testiranje filtriranje tretmana preko različitih filtera. |
| **PREDUVJETI** | Korisnik je prijavljen u aplikaciju.  |


| **Identifikator** | F03_S08_C01 |
| ------- | ---------- |
| **Opis** | Testiranje funkcionalnosti filtiranja prema ključnoj riječi, nazivu. |
| **Popis testnih koraka** |  1. Odabrati karticu "Treatments" <br> 2. U padajućem izborniku "Filters" odabrati opciju "Search" <br> 3. Krenuti unositi naziv usluge koju pretražujemo, npr. gel nails  |
| **Očekivani rezultat** | Aplikacija filtrira usluge i prikazuje samo one koje sadrže "gel nails" u svom nazivu. |
| **Stvarni rezultat** |Aplikacija filtrira usluge i prikazuje samo one koje sadrže "gel nails" u svom nazivu. |
| **Status** | Prošao |



| **Identifikator** | F03_S08_C02 |
| ------- | ---------- |
| **Opis** | Testiranje funkcionalnosti filtiranja prema grupi tretmana. |
| **Popis testnih koraka** |  1. Odabrati karticu "Treatments" <br> 2. U padajućem izborniku "Filters" odabrati opciju "Treatment group" <br> 3. U padajućem izborniku "Search Treatments" odabrati jednu od ponuđenih grupa usluga.  |
| **Očekivani rezultat** | Aplikacija filtrira usluge i prikazuje samo one koje pripadaju odbranoj grupi tretmana. |
| **Stvarni rezultat** |  Aplikacija filtrira usluge i prikazuje samo one koje pripadaju odbranoj grupi tretmana. |
| **Status** | Prošao |



| **Identifikator** | F03_S08_C03 |
| ------- | ---------- |
| **Opis** | Testiranje funkcionalnosti filtiranja prema radnoj poziciji. |
| **Popis testnih koraka** |  1. Odabrati karticu "Treatments" <br> 2. U padajućem izborniku "Filters" odabrati opciju "Work Position" <br> 3. U padajućem izborniku "Search Treatments" odabrati jednu od ponuđenih radnih pozicija.  |
| **Očekivani rezultat** | Aplikacija filtrira usluge i prikazuje samo one koje odrađuje odabrana radna pozicija. |
| **Stvarni rezultat** |  Aplikacija filtrira usluge i prikazuje samo one koje odrađuje odabrana radna pozicija. |
| **Status** | Prošao |

**SCENARIJ 9**

| **NASLOV**                  |  F03_S09  |
|----------------------------|----------------|
| **SVRHA**                  | Testiranje sortiranja  tretmana preko različitih filtera. |
| **PREDUVJETI** | Korisnik je prijavljen u aplikaciju.  |


| **Identifikator** | F03_S09_C01 |
| ------- | ---------- |
| **Opis** | Testiranje funkcionalnosti sortiranja usluga prema nazivu uzlazno. |
| **Popis testnih koraka** |  1. Odabrati karticu "Treatments" <br> 2. U padajućem izborniku "Sorting" odabrati opciju "Name"  |
| **Očekivani rezultat** | Aplikacija sortira usluge prema nazivu uzlazno. |
| **Stvarni rezultat** | Aplikacija sortira usluge prema nazivu uzlazno. |
| **Status** | Prošao |



| **Identifikator** | F03_S09_C02 |
| ------- | ---------- |
| **Opis** |  Testiranje funkcionalnosti sortiranja usluga prema nazivu silazno. |
| **Popis testnih koraka** |  1. Odabrati karticu "Treatments" <br> 2. U padajućem izborniku "Sorting" odabrati opciju "Name" <br> 2. Kliknuti još jednom na "Name" |
| **Očekivani rezultat** | Aplikacija sortira usluge prema nazivu silazno. |
| **Stvarni rezultat** | Aplikacija sortira usluge prema nazivu silazno. |
| **Status** | Prošao |



| **Identifikator** | F03_S09_C03 |
| ------- | ---------- |
| **Opis** |  Testiranje funkcionalnosti sortiranja usluga prema cijeni uzlazno. |
| **Popis testnih koraka** |  1. Odabrati karticu "Treatments" <br> 2. U padajućem izborniku "Sorting" odabrati opciju "Price"  |
| **Očekivani rezultat** | Aplikacija sortira usluge prema cijeni uzlazno. |
| **Stvarni rezultat** | Aplikacija sortira usluge prema cijeni uzlazno. |
| **Status** | Prošao |

| **Identifikator** | F03_S09_C04 |
| ------- | ---------- |
| **Opis** |  Testiranje funkcionalnosti sortiranja usluga prema cijeni silazno. |
| **Popis testnih koraka** |  1. Odabrati karticu "Treatments" <br> 2. U padajućem izborniku "Sorting" odabrati opciju "Price" <br> 2. Kliknuti još jednom na "Price" |
| **Očekivani rezultat** | Aplikacija sortira usluge prema cijeni silazno. |
| **Stvarni rezultat** | Aplikacija sortira usluge prema cijeni silazno. |
| **Status** | Prošao |

| **Identifikator** | F03_S09_C05 |
| ------- | ---------- |
| **Opis** |  Testiranje funkcionalnosti sortiranja usluga prema trajanju uzlazno. |
| **Popis testnih koraka** |  1. Odabrati karticu "Treatments" <br> 2. U padajućem izborniku "Sorting" odabrati opciju "Duration"  |
| **Očekivani rezultat** | Aplikacija sortira usluge prema trajanju uzlazno. |
| **Stvarni rezultat** | Aplikacija sortira usluge prema trajanju uzlazno. |
| **Status** | Prošao |

| **Identifikator** | F03_S09_C06 |
| ------- | ---------- |
| **Opis** |  Testiranje funkcionalnosti sortiranja usluga prema trajanju silazno. |
| **Popis testnih koraka** |  1. Odabrati karticu "Treatments" <br> 2. U padajućem izborniku "Sorting" odabrati opciju "Duration" <br> 2. Kliknuti još jednom na "Duration" |
| **Očekivani rezultat** | Aplikacija sortira usluge prema trajanju silazno. |
| **Stvarni rezultat** | Aplikacija sortira usluge prema trajanju silazno. |
| **Status** | Prošao |

***

* ### F04 - Rezervacija termina tretmana
**SCENARIJ 1**

| **NASLOV**                  | F04_S01  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti zaposlenicima i administratorima ispravan pregled postojećih rezervacija u sustavu.|
| **PREDUVJETI**| Korisnik je prijavljen u ulozi administratora. |

| **Identifikator** | F04_S01_C01 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih rezervacija u sustavu |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". |
| **Očekivani rezultat** | Aplikacija otvara modul te se prikazuje tablično popis svih rezervacija i njihovih podataka (ID, Date, Start time, End time, Remark, Status, Total Treatment Amount, Gift card discount, Reward discount, Total price, Paid, Client, Day, Employee). |
| **Stvarni rezultat** |Aplikacija otvara modul te se prikazuje tablično popis svih rezervacija i njihovih podataka (ID, Date, Start time, End time, Remark, Status, Total Treatment Amount, Gift card discount, Reward discount, Total price, Paid, ID Client, ID Day, ID Employee). |
| **Status** | Prošao |

| **Identifikator** | F04_S01_C02 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih rezervacija u sustavu po datumu uzlazno|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik u padajućem izborniku odabire "Date ascending" za način prikaza rezervacija po datumu|
| **Očekivani rezultat** | Aplikacija otvara modul te se prikazuje tablično popis svih rezervacija i njihovih podataka po datumu uzlazno (ID, Date, Start time, End time, Remark, Status, Total Treatment Amount, Gift card discount, Reward discount, Total price, Paid, Client, Day, Employee). |
| **Stvarni rezultat** |Aplikacija otvara modul te se prikazuje tablično popis svih rezervacija i njihovih podataka uzlazno (ID, Date, Start time, End time, Remark, Status, Total Treatment Amount, Gift card discount, Reward discount, Total price, Paid, ID Client, ID Day, ID Employee) po datumu uzlazno. |
| **Status** | Prošao |

| **Identifikator** | F04_S01_C03 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih rezervacija u sustavu po datumu silazno|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik u padajućem izborniku odabire "Date descending" za način prikaza rezervacija po datumu|
| **Očekivani rezultat** | Aplikacija otvara modul te se prikazuje tablično popis svih rezervacija i njihovih podataka po datumu silazno (ID, Date, Start time, End time, Remark, Status, Total Treatment Amount, Gift card discount, Reward discount, Total price, Paid, Client, Day, Employee). |
| **Stvarni rezultat** |Aplikacija otvara modul te se prikazuje tablično popis svih rezervacija i njihovih podataka silazno (ID, Date, Start time, End time, Remark, Status, Total Treatment Amount, Gift card discount, Reward discount, Total price, Paid, ID Client, ID Day, ID Employee) po datumu uzlazno. |
| **Status** | Prošao |

| **Identifikator** | F04_S01_C04 |
| ------- | ---------- |
| **Opis** | Filtriranje postojećih rezervacija po statusu|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik u padajućem izborniku odabire neki od statusa (Confirmed, Voided, Completed) za način prikaza rezervacija po statusu|
| **Očekivani rezultat** | Aplikacija otvara modul te se prikazuje tablično popis svih rezervacija i njihovih podataka po statusu (ID, Date, Start time, End time, Remark, Status, Total Treatment Amount, Gift card discount, Reward discount, Total price, Paid, Client, Day, Employee). |
| **Stvarni rezultat** |Mogućnost nije implementirana, ne postoji padajući izbornik. |
| **Status** | Pao|

| **Identifikator** | F04_S01_C05 |
| ------- | ---------- |
| **Opis** | Pretraživanje postojećih rezervacija po ključnoj riječi|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik u prostoru za unos upisuje neki skup znakova za način prikaza rezervacija po ključnoj riječi|
| **Očekivani rezultat** | Aplikacija otvara modul te se prikazuje tablično popis svih rezervacija i njihovih podataka po traženim ključnim riječima ili skupovima znakova (ID, Date, Start time, End time, Remark, Status, Total Treatment Amount, Gift card discount, Reward discount, Total price, Paid, Client, Day, Employee). |
| **Stvarni rezultat** |Mogućnost nije implementirana, ne postoji prostor za unos ključnih riječi. |
| **Status** | Pao|

**SCENARIJ 2**

| **NASLOV**                  | F04_S02  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti zaposlenicima i administratorima unos novih rezervacija u sustavu.|
| **PREDUVJETI**| Korisnik je prijavljen u ulozi administratora ili zaposlenika. |

| **Identifikator** | F04_S02_C01 |
| ------- | ---------- |
| **Opis** | Uspješno dodavanje nove rezervacije |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik klikne na gumb "Add". <br> 3. Korisnik unosi sve potrebne podatke za rezervaciju (dan, klijenta, zaposlenika, dodatne napomene, vrijeme početka i trajanja tretmana, popis tretmana, unos koda s darovne kartice, promotivne akcije i kartice vjernosti za niži iznos). <br> 4. Korisnik klikne na gumb "Save". |
| **Očekivani rezultat** | Aplikacija bi sama trebala izračunati trajanje tretmana bez ručnog unosa završetka, umanjiti ukupni iznos rezervacije s obzirom na unesene kodove, prikazati sve zaposlenike koji su dostupni na uneseni datum i spremiti rezervaciju uz obavijest o uspješnom spremanju. Za iskorištavanje iznosa na darovnoj kartici bi se trebala prikazati poruka: "Gift Card has successfully redeemed!", a za trošenje bodova vjernosti se treba pojaviti Message Box: "Gift Card is successfully used!". |
| **Stvarni rezultat** |U aplikaciji se treba ručno upisati predviđeno vrijeme završetka rezervacije, potrebno je vrijeme upisati u točno određenom formatu u tekstualnom polju (HH:mm:ss), ne računa se ukupan broj tretmana pod Total Treatment Amount, već početna cijena i nema obavijesti o uspješno spremljenoj rezervaciji koja se šalje na adresu klijentove e-pošte. Za iskorištavanje iznosa na darovnoj kartici se prikaže poruka: "Gift Card has successfully redeemed!", a za trošenje bodova vjernosti se pojavljuje Message Box: "Gift Card is successfully used!"|
| **Status** | Pao|

| **Identifikator** | F04_S02_C02 |
| ------- | ---------- |
| **Opis** | Dodavanje nove rezervacije upisivanjem neispravnih promo kodova|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik klikne na gumb "Add". <br> 3. Korisnik unosi sve potrebne podatke za rezervaciju (dan, klijenta, zaposlenika, dodatne napomene, vrijeme početka i trajanja tretmana, popis tretmana, unos koda s darovne kartice, promotivne akcije i kartice vjernosti za niži iznos). <br> 4. Korisnik unese promo kod darovne kartice koja je već iskorištena. <br> 5. Korisnik klikne na gumb "Save". |
| **Očekivani rezultat** | Aplikacija otvara Message Box s porukom: "Gift card has already been redeemed." |
| **Stvarni rezultat** |Aplikacija otvara Message Box s porukom: "Gift card has already been redeemed." |
| **Status** | Prošao|

| **Identifikator** | F04_S02_C03 |
| ------- | ---------- |
| **Opis** | Dodavanje nove rezervacije upisivanjem neispravnog koda za lojalnost kupca|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik klikne na gumb "Add". <br> 3. Korisnik unosi sve potrebne podatke za rezervaciju (dan, klijenta, zaposlenika, dodatne napomene, vrijeme početka i trajanja tretmana, popis tretmana, unos koda s darovne kartice, promotivne akcije i kartice vjernosti za niži iznos). <br> 4. Korisnik unese pogrešan kod. <br> 5. Korisnik klikne na gumb "Save". |
| **Očekivani rezultat** | Aplikacija otvara Message Box s porukom: "Wrong code." |
| **Stvarni rezultat** |Aplikacija se sruši. |
| **Status** | Pao|

| **Identifikator** | F04_S02_C04 |
| ------- | ---------- |
| **Opis** | Dodavanje nove rezervacije upisivanjem ispravnog koda za vrijeme promotivnih akcija na cijeli asortiman|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik klikne na gumb "Add". <br> 3. Korisnik unosi sve potrebne podatke za rezervaciju (dan, klijenta, zaposlenika, dodatne napomene, vrijeme početka i trajanja tretmana, popis tretmana, unos koda s darovne kartice, promotivne akcije i kartice vjernosti za niži iznos). <br> 4. Korisnik unese kod u obliku: "-10" (npr. promotivni period gdje su svi tretmani 10 eura jeftiniji ako se upiše -10). <br> 5. Korisnik klikne na gumb "Save". |
| **Očekivani rezultat** | Aplikacija uspješno sprema rezervaciju i umanjuje ukupni iznos. |
| **Stvarni rezultat** |Aplikacija uspješno sprema rezervaciju i umanjuje ukupni iznos. |
| **Status** | Prošao|

| **Identifikator** | F04_S02_C05 |
| ------- | ---------- |
| **Opis** | Dodavanje nove rezervacije upisivanjem neispravnog formata vremena|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik klikne na gumb "Add". <br> 3. Korisnik unosi sve potrebne podatke za rezervaciju (dan, klijenta, zaposlenika, dodatne napomene, vrijeme početka i trajanja tretmana, popis tretmana, unos koda s darovne kartice, promotivne akcije i kartice vjernosti za niži iznos). <br> 4. Korisnik unese vrijeme u obliku: "HH:mm". <br> 5. Korisnik klikne na gumb "Save". |
| **Očekivani rezultat** | Aplikacija otvara Message Box s porukom: "Time format should be: HH:mm:ss". |
| **Stvarni rezultat** |Aplikacija se sruši. |
| **Status** | Pao|

**SCENARIJ 3**

| **NASLOV**                  | F04_S03  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti zaposlenicima i administratorima uređivanje postojećih rezervacija u sustavu.|
| **PREDUVJETI**| Korisnik je prijavljen u ulozi administratora ili zaposlenika. |

| **Identifikator** | F04_S03_C01 |
| ------- | ---------- |
| **Opis** | Uspješno uređivanje postojeće rezervacije |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br>2. Korisnik odabere jednu rezervaciju <br> 3. Korisnik klikne na gumb "Edit". <br> 4. Korisnik unosi sve podatke za rezervaciju (dan, klijenta, zaposlenika, dodatne napomene, vrijeme početka i trajanja tretmana, popis tretmana, unos koda s darovne kartice, promotivne akcije i kartice vjernosti za niži iznos). <br> 5. Korisnik klikne na gumb "Save". |
| **Očekivani rezultat** | Aplikacija bi sama trebala izračunati trajanje tretmana bez ručnog unosa završetka, umanjiti ukupni iznos rezervacije s obzirom na unesene kodove, prikazati sve zaposlenike koji su dostupni na uneseni datum i spremiti rezervaciju uz obavijest o uspješnom spremanju. Za iskorištavanje iznosa na darovnoj kartici bi se trebala prikazati poruka: "Gift Card has successfully redeemed!", a za trošenje bodova vjernosti se treba pojaviti Message Box: "Gift Card is successfully used!". |
| **Stvarni rezultat** |U aplikaciji nije implementirano uređivanje postojećih rezervacija.|
| **Status** | Pao|

| **Identifikator** | F04_S03_C02 |
| ------- | ---------- |
| **Opis** | Uređivanje postojeće rezervacije bez odabira ijedne |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik klikne na gumb "Edit".  |
| **Očekivani rezultat** | Aplikacija treba otvoriti Message Box sa sadržajem "Please choose a reservation to edit first" |
| **Stvarni rezultat** |U aplikaciji nije implementirano uređivanje postojećih rezervacija.|
| **Status** | Pao|

| **Identifikator** | F04_S03_C03 |
| ------- | ---------- |
| **Opis** | Uređivanje termina i datuma rezervacije u vrijeme kad je zaposlenik nedostupan |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik klikne na gumb "Edit". <br> 3. Korisnik promijeni vrijeme početka i završetka rezervacije te datum, bez provjere zaposlenikova rasporeda. <br> 4. Korisnik klikne gumb "Save". |
| **Očekivani rezultat** | Aplikacija treba otvoriti Message Box sa sadržajem "Please choose another date and time when an employee is available." |
| **Stvarni rezultat** |U aplikaciji nije implementirano uređivanje postojećih rezervacija.|
| **Status** | Pao|

| **Identifikator** | F04_S03_C04 |
| ------- | ---------- |
| **Opis** | Uređivanje termina i datuma rezervacije unosom novih kodova |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik klikne na gumb "Edit". <br> 3. Korisnik ponovno unese nove promotivne kodove te opet pokuša unijeti "-10" za smanjenje ukupnog iznosa. <br> 4. Korisnik klikne gumb "Save". |
| **Očekivani rezultat** | Aplikacija treba otvoriti Message Box sa sadržajem "Promo code can be written only once when the reservation is made." |
| **Stvarni rezultat** |U aplikaciji nije implementirano uređivanje postojećih rezervacija.|
| **Status** | Pao|

| **Identifikator** | F04_S03_C05 |
| ------- | ---------- |
| **Opis** | Uređivanje termina i datuma rezervacije uz promjenu zaposlenika |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br> 2. Korisnik klikne na gumb "Edit". <br> 3. Korisnik unese željeni datum, vrijeme početka i tretmane. <br> 4. Korisnik odabere jednog od dostupnih zaposlenika iz padajućeg izbornika. <br> 5. Korisnik klikne na gumb "Save". |
| **Očekivani rezultat** | Aplikacija treba u padajućem izborniku prikazati samo zaposlenike koji su dostupni i željenom vremenu i za željeni tretman. |
| **Stvarni rezultat** |Aplikacija u padajućem izborniku nudi sve zaposlenike bez obzira na vrijeme i tretmane.|
| **Status** | Pao|

**SCENARIJ 4**

| **NASLOV**                  | F04_S04  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti zaposlenicima i administratorima brisanje postojećih rezervacija u sustavu.|
| **PREDUVJETI**| Korisnik je prijavljen u ulozi administratora ili zaposlenika. |

| **Identifikator** | F04_S04_C01 |
| ------- | ---------- |
| **Opis** | Uspješno brisanje postojeće rezervacije |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br>2. Korisnik odabere jednu rezervaciju <br> 3. Korisnik klikne na gumb "Edit". <br> 4. Korisnik klikne na gumb "Delete". <br> 5. Korisnik u novom prozoru klikne na gumb "Yes" za brisanje odabrane rezervacije. |
| **Očekivani rezultat** | Aplikacija bi trebala omogućiti brisanje uz tekst u Message Boxu: "Reservation has been successfully deleted!" |
| **Stvarni rezultat** |U aplikaciji nije implementirano brisanje postojećih rezervacija.|
| **Status** | Pao|

| **Identifikator** | F04_S04_C02 |
| ------- | ---------- |
| **Opis** | Odustajanje od brisanja postojeće rezervacije |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Reservations". <br>2. Korisnik odabere jednu rezervaciju <br> 3. Korisnik klikne na gumb "Edit". <br> 4. Korisnik klikne na gumb "Delete". <br> 5. Korisnik u novom prozoru klikne na gumb "No" za odustajanje od brisanja postojeće rezervacije. |
| **Očekivani rezultat** | Aplikacija zatvara bočni klizač i prikazuje postojeće rezervacije sustava. |
| **Stvarni rezultat** |U aplikaciji nije implementirano odustajanje od brisanja postojećih rezervacija.|
| **Status** | Pao|


***
* ### F05 - Ostavljanje recenzija

**SCENARIJ 1**

| **NASLOV**                  |  F05_S01  |
|----------------------------|----------------|
| **SVRHA**                  | Testiranje funkcionalnosti dohvata recenzija unesenih putrem Google Forms-a i njihova pohrana u aplikaciju. |
| **PREDUVJETI** | Klijent je ispunio Google Forms s ocjenom i komentarom. Korisnik je prijavljne u aplikaciju.  |

| **Identifikator** | F05_S01_C01 |
| ------- | ---------- |
| **Opis** | Testirati ažuriraju li se grafovi nakon sinkoniracije e-mailova, tj. nakon dohvaćanja recenzija preko e-maila.. |
| **Popis testnih koraka** | 1. Otvoriti karticu "Reviews" <br> 2. Kliknuti gumb "Sync Review from Email"  |
| **Očekivani rezultat** | Aplikacija ažurira grafove prema novim podacima. |
| **Stvarni rezultat** |  Aplikacija ažurira grafove prema novim podacima. |
| **Status** |Prošao |



**SCENARIJ 2**

| **NASLOV**                  |  F05_S02  |
|----------------------------|----------------|
| **SVRHA**                  | Testirati funkcionalnost prikaza recenzija samo prijavljenog korisnika. |
| **PREDUVJETI** | Korisnik mora biti prijavljen u aplikaciju te postoje već recenzije za tog korisnika. |

| **Identifikator** | F05_S02_C01 |
| ------- | ---------- |
| **Opis** | Provjeriti da zaposlenik vidi samo recenzije koje se odnose na njega. |
| **Popis testnih koraka** | 1. Odabrati karticu "Reviews" <br> 2. Kliknuti na gumb "Show My Reviews" |
| **Očekivani rezultat** | Prikazuju se recenzije prijavljenog korisnika. |
| **Stvarni rezultat** | Prikazuju se recenzije prijavljeng korisnika. |
| **Status** | Prošao |

***

* ### F06 - Kreiranje i pregled rasporeda za zaposlenike (CRUD)
**SCENARIJ 1**
| **NASLOV**                  | F06_S01  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti administratorima kreiranje rasporeda za svakog zaposlenika. |
| **PREDUVJETI**| Administrator je prijavljen u aplikaciju |

| **Identifikator** | F06_S01_C01 |
| ------- | ---------- |
| **Opis** | Prazna i neodabrana polja za unos stavke rasporeda |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik klikne gumb "Save Schedule" |
| **Očekivani rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da moraju biti ispunjena polja. |
| **Stvarni rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da se moraju biti ispunjena polja.|
| **Status** | Prošao |

| **Identifikator** | F06_S01_C02 |
| ------- | ---------- |
| **Opis** | Nije odabran dan u tjednu |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik odabere zaposlenika iz padajućeg izbornika <br> 3. Korisnik upiše radno vrijeme. <br> 4. Korisnik klikne gumb "Save Schedule" |
| **Očekivani rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da moraju biti ispunjena polja. |
| **Stvarni rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da se moraju biti ispunjena polja.|
| **Status** | Prošao |

| **Identifikator** | F06_S01_C03 |
| ------- | ---------- |
| **Opis** | Nije odabran zaposlenik |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik odabere dan iz padajućeg izbornika <br> 3. Korisnik upiše radno vrijeme. <br> 4. Korisnik klikne gumb "Save Schedule" |
| **Očekivani rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da moraju biti ispunjena polja. |
| **Stvarni rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da se moraju biti ispunjena polja.|
| **Status** | Prošao |

| **Identifikator** | F06_S01_C04 |
| ------- | ---------- |
| **Opis** | Nije upisano radno vrijeme |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik odabere dan iz padajućeg izbornika <br> 3. Korisnik odabere zaposlenika iz padajućeg izbornika <br> 4. Korisnik klikne gumb "Save Schedule" |
| **Očekivani rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da moraju biti ispunjena polja. |
| **Stvarni rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da se moraju biti ispunjena polja.|
| **Status** | Prošao |

| **Identifikator** | F06_S01_C05 |
| ------- | ---------- |
| **Opis** | Neispravan format radnih sati |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik odabire dan u tjednu <br> 3. Korisnik odabire zaposlenika <br> 4. Korisnik ne upisuje format sati koji je u obliku HH:mm <br> 5. Korisnik klikne gumb "Save Schedule" |
| **Očekivani rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da je format vremena neispravan. |
| **Stvarni rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da je format vremena neispravan. |
| **Status** | Prošao |

| **Identifikator** | F06_S01_C06 |
| ------- | ---------- |
| **Opis** | Ispravan prikaz popisa dana padajućem izborniku. |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik odabire dan u tjednu iz padajućeg izbornika |
| **Očekivani rezultat** | Aplikacija prikazuje popis dana u tjednu|
| **Stvarni rezultat** | Aplikacija prikazuje popis dana u tjednu |
| **Status** | Prošao |

| **Identifikator** | F06_S01_C07 |
| ------- | ---------- |
| **Opis** | Ispravan prikaz popisa zaposlenika u padajućem izborniku. |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik odabire zaposlenika iz padajućeg izbornika <br> |
| **Očekivani rezultat** | Aplikacija prikazuje popis zaposlenika. |
| **Stvarni rezultat** | Aplikacija ne prikazuje imena i prezimena zaposlenika. |
| **Status** | Pao |

| **Identifikator** | F06_S01_C08 |
| ------- | ---------- |
| **Opis** | Uneseno vrijeme početka nije unutar radnog vremena |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik odabire dan u tjednu iz padajućeg izbornika <br> 3. Korisnik odabire zaposlenika iz padajućeg izbornika <br> 3. Korisnik upisuje vrijeme početka 03:00 <br> 4. Korisnik upisuje vrijeme završetka 12:00 <br> 5. Korisnik klikne gumb "Save Schedule" |
| **Očekivani rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da radno vrijeme mora biti između 07:00 - 20:00 |
| **Stvarni rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da radno vrijeme mora biti između 07:00 - 20:00 |
| **Status** | Prošao |

| **Identifikator** | F06_S01_C09 |
| ------- | ---------- |
| **Opis** | Uneseno vrijeme završetka nije unutar radnog vremena |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik odabire dan u tjednu iz padajućeg izbornika <br> 3. Korisnik odabire zaposlenika iz padajućeg izbornika <br> 3. Korisnik upisuje vrijeme početka 12:00 <br> 4. Korisnik upisuje vrijeme završetka 22:00 <br> 5. Korisnik klikne gumb "Save Schedule" |
| **Očekivani rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da radno vrijeme mora biti između 07:00 - 20:00 |
| **Stvarni rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da radno vrijeme mora biti između 07:00 - 20:00 |
| **Status** | Prošao |

| **Identifikator** | F06_S01_C10 |
| ------- | ---------- |
| **Opis** | Svi podaci su ispravno odabrani i uneseni |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik odabire dan u tjednu iz padajućeg izbornika <br> 3. Korisnik odabire zaposlenika iz padajućeg izbornika <br> 3. Korisnik upisuje vrijeme početka 08:00 <br> 4. Korisnik upisuje vrijeme završetka 12:00 <br> 5. Korisnik klikne gumb "Save Schedule" |
| **Očekivani rezultat** | Aplikacija dodaje stavku rasporeda na prikaz rasporeda u odgovarajući dan s ispravnim podacima |
| **Stvarni rezultat** | Aplikacija dodaje stavku rasporeda na prikaz rasporeda u odgovarajući dan s ispravnim podacima |
| **Status** | Prošao |


| **Identifikator** | F06_S01_C11 |
| ------- | ---------- |
| **Opis** | Vrijeme početka rada je kasnije od vremena završetka |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik odabire dan u tjednu iz padajućeg izbornika <br> 3. Korisnik odabire zaposlenika iz padajućeg izbornika <br> 3. Korisnik upisuje vrijeme početka 11:00 <br> 4. Korisnik upisuje vrijeme završetka 10:00 <br> 5. Korisnik klikne gumb "Save Schedule" |
| **Očekivani rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da vrijeme početka ne može biti veće od vremena završetka. |
| **Stvarni rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da vrijeme početka ne može biti veće od vremena završetka.  |
| **Status** | Prošao |


| **Identifikator** | F06_S01_C12 |
| ------- | ---------- |
| **Opis** | Ne dopušta se dodavanje zaposlenika na dan rasporeda za koji već postoji unos u rasporedu. |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik odabire dan u tjednu iz padajućeg izbornika <br> 3. Korisnik odabire zaposlenika iz padajućeg izbornika <br> 3. Korisnik upisuje vrijeme početka >= 7:00 <br> 4. Korisnik upisuje vrijeme završetka <= 20:00 <br> 5. Korisnik klikne gumb "Save Schedule" |
| **Očekivani rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku o grešci |
| **Stvarni rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku o grešci |
| **Status** | Prošao |


| **Identifikator** | F06_S01_C13 |
| ------- | ---------- |
| **Opis** | Gumb "Odustani" od bočnog panela za dodavanje stavke rasporeda zatvara taj panel. |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Add" <br> 2. Korisnik klikne gumb "Cancel" |
| **Očekivani rezultat** | Aplikacija zatvara bočni panel. |
| **Stvarni rezultat** |  Aplikacija zatvara bočni panel. |
| **Status** | Prošao |

**SCENARIJ 2**
| **NASLOV**                  | F06_S02  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti administratorima ažuriranje rasporeda svake stavke rasporeda |
| **PREDUVJETI**| Administrator je prijavljen u aplikaciju |

| **Identifikator** | F06_S02_C01 |
| ------- | ---------- |
| **Opis** | Uneseno vrijeme nije unutar radnog vremena |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne na neku stavku rasporeda <br> 2. Korisnik klikne na gumb "Edit" <br> 3. Korisnik mijenja početak radnog vremena u 04:00 <br> 4. Korisnik klikne gumb "Save Schedule" |
| **Očekivani rezultat** | Aplikacija ne ažurira stavku rasporeda na prikaz rasporeda i ispisuje poruku da radno vrijeme mora biti između 07:00 - 20:00 |
| **Stvarni rezultat** | Aplikacija ne ažurira stavku rasporeda na prikaz rasporeda i ispisuje poruku da radno vrijeme mora biti između 07:00 - 20:00 |
| **Status** | Prošao |

| **Identifikator** | F06_S02_C02 |
| ------- | ---------- |
| **Opis** | Ispravno prikazivanje podataka dana odabrane stavke rasporeda |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne na neku stavku rasporeda <br> 2. Korisnik klikne na gumb "Edit" |
| **Očekivani rezultat** | Aplikacija prikazuje ispravan dan, ali bez mogućnosti mijenjanja podatka. |
| **Stvarni rezultat** | Aplikacija prikazuje ispravan dan, ali bez mogućnosti mijenjanja podatka. |
| **Status** | Prošao |

| **Identifikator** | F06_S02_C03 |
| ------- | ---------- |
| **Opis** | Ispravno prikazivanje imena i prezimena zaposlenika odabrane stavke rasporeda |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne na neku stavku rasporeda <br> 2. Korisnik klikne na gumb "Edit" |
| **Očekivani rezultat** | Aplikacija prikazuje ime i prezime zaposlenika, ali bez mogućnosti mijenjanja zaposlenika. |
| **Stvarni rezultat** | Aplikacija ne prikazuje ime i prezime zaposlenika. |
| **Status** | Pao |


| **Identifikator** | F06_S02_C04 |
| ------- | ---------- |
| **Opis** | Ispravno prikazivanje radnog vremena odabrane stavke rasporeda |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne na neku stavku rasporeda <br> 2. Korisnik klikne na gumb "Edit" |
| **Očekivani rezultat** | Aplikacija prikazuje zaposlenika, ali bez mogućnosti mijenjanja zaposlenika. |
| **Stvarni rezultat** | Aplikacija prikazuje zaposlenika, ali bez mogućnosti mijenjanja zaposlenika. |
| **Status** | Prošao |


| **Identifikator** | F06_S02_C05 |
| ------- | ---------- |
| **Opis** | Ispravno uneseno radno vrijeme odabranog zaposlenika |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne na neku stavku rasporeda <br> 2. Korisnik klikne na gumb "Edit" <br> 3. Korisnik promijeni početak radnog dana u 07:00 <br> 4. Korisnik promijeni završetak radnog dana 11:00 |
| **Očekivani rezultat** | Aplikacija prikazuje poruku o uspješnoj izmjeni podataka zaposlenika i ažurira stavku na prikazu rasporeda. |
| **Stvarni rezultat** |Aplikacija prikazuje poruku o uspješnoj izmjeni podataka zaposlenika i ažurira stavku na prikazu rasporeda. |
| **Status** | Prošao |

| **Identifikator** | F06_S02_C06 |
| ------- | ---------- |
| **Opis** | Vrijeme početka rada je kasnije od vremena završetka |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne na neku stavku rasporeda <br> 2. Korisnik klikne na gumb "Edit" <br> 3. Korisnik promijeni početak radnog dana u 11:00 <br> 4. Korisnik promijeni završetak radnog dana 09:00 |
| **Očekivani rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da radno vrijeme mora biti između 07:00 - 20:00 |
| **Stvarni rezultat** | Aplikacija ne dodaje stavku rasporeda na prikaz rasporeda i ispisuje poruku da radno vrijeme mora biti između 07:00 - 20:00 |
| **Status** | Prošao |


**SCENARIJ 3**
| **NASLOV**                  | F06_S03  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti administratorima brisanje svake stavke rasporeda |
| **PREDUVJETI**| Administrator je prijavljen u aplikaciju |

| **Identifikator** | F06_S03_C01 |
| ------- | ---------- |
| **Opis** | Nije odabrana stavka rasporeda |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne na gumb "Delete" |
| **Očekivani rezultat** | Aplikacija ispisuje poruku da se mora odabrati stavka rasporeda za brisanje. |
| **Stvarni rezultat** | Aplikacija ispisuje poruku da se mora odabrati stavka rasporeda za brisanje. |
| **Status** | Prošao |

| **Identifikator** | F06_S03_C02 |
| ------- | ---------- |
| **Opis** | Odabrana je stavka rasporeda |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored za sljedeći tjedan |
| **Popis testnih koraka** | 1. Korisnik klikne na stavku rasporeda koju želi obrisati <br> 2. Korisnik klikne na gumb "Delete" <br> 3. Korisnik klikne na gumb "Yes" |
| **Očekivani rezultat** | Aplikacija ažurira prikaz i briše stavku koja je odabrana. |
| **Stvarni rezultat** |  Aplikacija ažurira prikaz i briše stavku koja je odabrana.|
| **Status** | Prošao |


**SCENARIJ 4**
| **NASLOV**                  | F06_S04  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti administratorima prikaz rasporeda pojedinačnih zaposlenika, kao i zajednički prikaz rasporeda svih zaposlenika. |
| **PREDUVJETI**| Administrator je prijavljen u aplikaciju |

| **Identifikator** | F06_S04_C01 |
| ------- | ---------- |
| **Opis** | Odabran je zaposlenik u padajućem izborniku za prikaz pojedinačnog rasporeda |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored |
| **Popis testnih koraka** | 1. Korisnik klikne na zaposlenika "Anđela Vuleta" <br> 2. Korisnik klikne gumb "Apply" |
| **Očekivani rezultat** | Aplikacija ažurira prikaz rasporeda za zaposlenika "Anđela Vuleta". |
| **Stvarni rezultat** | Aplikacija ne prikazuje imena i prezimena zaposlenika, zbog čega administrator ne može točno odabrati zaposlenika "Anđela Vuleta". |
| **Status** | Pao |


| **Identifikator** | F06_S04_C02 |
| ------- | ---------- |
| **Opis** | Nisu odabrani zaposlenici za prikaz pojedinačnog rasporeda |
| **Preduvjeti** | Korisnik se nalazi na formi za raspored |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Show next week" <br> 2. Korisnik klikne gumb "Show previous week" |
| **Očekivani rezultat** | Aplikacija ispravno prikazuje raspored za sve zaposlenike |
| **Stvarni rezultat** | Aplikacija ispravno prikazuje raspored za sve zaposlenike |
| **Status** | Prošao |


| **Identifikator** | F06_S04_C03 |
| ------- | ---------- |
| **Opis** | Ispravno prikazivanje datuma rasporeda za trenutni tjedan |
| **Preduvjeti** | Korisniku je prikazan izbornik |
| **Popis testnih koraka** | 1. Korisnik klikne na opciju izbornika "Schedule" <br>  |
| **Očekivani rezultat** | Aplikacija ispravno prikazuje datum za trenutni tjedan |
| **Stvarni rezultat** | Aplikacija ne prikazuje ispravno datum za trenutni tjedan |
| **Status** | Pao |


| **Identifikator** | F06_S04_C04 |
| ------- | ---------- |
| **Opis** | Ispravno prikazivanje datuma rasporeda za sljedeći tjedan |
| **Preduvjeti** | Korisniku je prikazan izbornik |
| **Popis testnih koraka** | 1. Korisnik klikne na opciju izbornika "Schedule" <br> 2. Korisnik klikne na gumb "Show next week" |
| **Očekivani rezultat** | Aplikacija ispravno prikazuje datum za sljedeći tjedan |
| **Stvarni rezultat** | Aplikacija ne prikazuje ispravno datum za sljedeći tjedan |
| **Status** | Pao |

**SCENARIJ 5**
| **NASLOV**                  | F06_S05  |
|----------------------------|----------------|
| **SVRHA** | Provjera funkcionalnosti prikaza rasporeda ovisno o prikazanom tjednu i ulozi korisnika. |
| **PREDUVJETI**| Korisnik je prijavljen u sustav |

| **Identifikator** | F06_S05_C01 |
| ------- | ---------- |
| **Opis** | Administrator se nalazi na ekranu za raspored sljedećeg tjedna i ima mogućnost CRUD operacija |
| **Preduvjeti** | Administrator se nalazi na formi za raspored |
| **Popis testnih koraka** | 1. Korisnik klikne gumb "Show next week" <br> |
| **Očekivani rezultat** | Aplikacija prikazuje raspored sa svim zaposlenicima za sljedeći tjedan i otkriva gumbe za CRUD operacije kao i padajuću listu zaposlenika koje može odabrati za pojedinačan prikaz rasporeda. |
| **Stvarni rezultat** | Aplikacija prikazuje raspored sa svim zaposlenicima za sljedeći tjedan i otkriva gumbe za CRUD operacije kao i padajuću listu zaposlenika koje može odabrati za pojedinačan prikaz rasporeda.  |
| **Status** | Prošao |

| **Identifikator** | F06_S05_C02 |
| ------- | ---------- |
| **Opis** | Administrator je na formi za raspored trenutnog tjedna.  |
| **Preduvjeti** | Administrator se nalazi na formi za raspored sljedećeg tjedna |
| **Popis testnih koraka** | 1. Korisnik klikne na gumb "Show previous week" |
| **Očekivani rezultat** | Aplikacija prikazuje raspored sa svim zaposlenicima za trenutni tjedan, te skriva gumbe za CRUD operacija i padajuću listu zaposlenika. |
| **Stvarni rezultat** | Aplikacija prikazuje raspored sa svim zaposlenicima za trenutni tjedan, te skriva gumbe za CRUD operacija i padajuću listu zaposlenika. |
| **Status** | Prošao |

| **Identifikator** | F06_S05_C03 |
| ------- | ---------- |
| **Opis** | Zaposlenik je na formi za raspored trenutnog tjedna.  |
| **Preduvjeti** | Zaposlenik se nalazi na formi za raspored sljedećeg tjedna |
| **Popis testnih koraka** | 1. Korisnik klikne na gumb "Show previous week" |
| **Očekivani rezultat** | Aplikacija prikazuje raspored zaposlenika za trenutni tjedan i skriva padajuću listu zaposlenika. |
| **Stvarni rezultat** | Aplikacija prikazuje raspored zaposlenika za trenutni tjedan i skriva padajuću listu zaposlenika.  |
| **Status** | Prošao |

| **Identifikator** | F06_S05_C04 |
| ------- | ---------- |
| **Opis** | Zaposlenik je na formi za raspored sljedećeg tjedna.  |
| **Preduvjeti** | Zaposlenik se nalazi na formi za raspored trenutnog tjedna |
| **Popis testnih koraka** | 1. Korisnik klikne na gumb "Show next week" |
| **Očekivani rezultat** | Aplikacija prikazuje raspored zaposlenika za trenutni tjedan, te skriva gumbe za CRUD operacija i padajuću listu zaposlenika. |
| **Stvarni rezultat** | Aplikacija prikazuje raspored zaposlenika za trenutni tjedan, te skriva gumbe za CRUD operacija i padajuću listu zaposlenika. |
| **Status** | Prošao |

***

* ### F07 - Statistički prikaz potražnje za kozmetičkim tretmanima
**SCENARIJ 1**
| **NASLOV**                  | F07_S01  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti svim korisnicima prikaz statistike tretmana |
| **PREDUVJETI**| Korisnik je prijavljen u sustav |

| **Identifikator** | F07_S01_C01 |
| ------- | ---------- |
| **Opis** | Prikaz statistike grupa tretmana je uspješan |
| **Preduvjeti** | Korisnik je kliknuo gumb za otvaranje izbornika |
| **Popis testnih koraka** | 1. Korisnik je kliknuo opciju izbornika "Treatment statistics" |
| **Očekivani rezultat** | Aplikacija vizualno prikazuje koliko je svaka grupa tretmana bila tražena u odnosu na ostale.|
| **Stvarni rezultat** | Aplikacija vizualno prikazuje koliko je svaka grupa tretmana bila tražena u odnosu na ostale. |
| **Status** | Prošao |

| **Identifikator** | F07_S01_C02 |
| ------- | ---------- |
| **Opis** | Prikaz statistike tretmana je uspješan |
| **Preduvjeti** | Korisnik je kliknuo gumb za otvaranje izbornika |
| **Popis testnih koraka** | 1. Korisnik je kliknuo opciju izbornika "Treatment statistics" |
| **Očekivani rezultat** | Aplikacija radi grafički prikaz tretmana unutar odgovarajuće grupe, s jasno označenim nazivom grupe i točnim brojem puta koliko je svaki tretman unutar te grupe bio zatražen. |
| **Stvarni rezultat** | Aplikacija radi grafički prikaz tretmana unutar odgovarajuće grupe, s jasno označenim nazivom grupe i točnim brojem puta koliko je svaki tretman unutar te grupe bio zatražen. |
| **Status** | Prošao |

***

* ### F08 - Sustav darovnih kartica
**SCENARIJ 1**

| **NASLOV**                  | F08_S01  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti zaposlenicima ispravan prikaz darovnih kartica.|
| **PREDUVJETI**| Korisnik je prijavljen u ulozi zaposlenika ili administratora. |

| **Identifikator** | F08_S01_C01 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih darovnih kartica u sustavu prijavljenim zaposlenicima ili administratorima|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". |
| **Očekivani rezultat** | Aplikacija otvara modul te se prikazuje tablično popis svih darovnih kartica i njihovih podataka (ID, Value, Status, To Spend, Activation Date, Expiration Date, Redemption Date, Description, Promo Code). |
| **Stvarni rezultat** | Aplikacija otvara modul te se prikazuje tablično popis svih darovnih kartica i njihovih podataka (ID, Value, Status, To Spend, Activation Date, Expiration Date, Redemption Date, Description, Promo Code). |
| **Status** | Prošao |

| **Identifikator** | F08_S01_C02 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih darovnih kartica u sustavu prijavljenim zaposlenicima ili administratorima prema upisanom promo kodu|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik u predviđeno polje upisuje promo kod po kojem želi pronaći određenu karticu. |
| **Očekivani rezultat** | Aplikacija u tabličnom prikazu prikaže darovnu karticu traženu prema upisanom promo kodu. |
| **Stvarni rezultat** | Aplikacija u tabličnom prikazu prikaže darovnu karticu traženu prema upisanom promo kodu. |
| **Status** | Prošao |

| **Identifikator** | F08_S01_C03 |
| ------- | ---------- |
| **Opis** | Prikaz svih postojećih darovnih kartica u sustavu prijavljenim zaposlenicima ili administratorima prema upisanom nepostojećem promo kodu|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik u predviđeno polje upisuje nepostojeći promo kod po kojem želi pronaći određenu karticu. |
| **Očekivani rezultat** | Aplikacija prikazuje praznu tablicu. |
| **Stvarni rezultat** | Aplikacija prikazuje praznu tablicu. |
| **Status** | Prošao |

| **Identifikator** | F08_S01_C04 |
| ------- | ---------- |
| **Opis** | Sortirani prikaz svih postojećih darovnih kartica u sustavu prijavljenim zaposlenicima ili administratorima prema upisanom datumu uzlazno|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik u predviđenom padajućem izborniku bira "Date ascending" za sortiranje po datumu uzlazno. |
| **Očekivani rezultat** | Aplikacija u tabličnom prikazu prikaže sve darovne kartice sortirane uzlazno po datumu. |
| **Stvarni rezultat** | Aplikacija u tabličnom prikazu prikaže sve darovne kartice sortirane uzlazno po datumu. |
| **Status** | Prošao |

| **Identifikator** | F08_S01_C05 |
| ------- | ---------- |
| **Opis** | Sortirani prikaz svih postojećih darovnih kartica u sustavu prijavljenim zaposlenicima ili administratorima prema upisanom datumu silazno|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik u predviđenom padajućem izborniku bira "Date descending" za sortiranje po datumu silazno. |
| **Očekivani rezultat** | Aplikacija u tabličnom prikazu prikaže sve darovne kartice sortirane silazno po datumu. |
| **Stvarni rezultat** | Aplikacija u tabličnom prikazu prikaže sve darovne kartice sortirane silazno po datumu. |
| **Status** | Prošao |

| **Identifikator** | F08_S01_C06 |
| ------- | ---------- |
| **Opis** | Detaljni prikaz odabrane darovne kartice i njezino generiranje u PDF formatu|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik odabire jednu od kartica iz tablice. <br> 3. Korisnik klikne na gumb "Show". <br> 4. Korisnik klikne na gumb "Save to PDF". |
| **Očekivani rezultat** | Aplikacija prikaže izgled darovne kartice u predviđenom PDF formatu te se ubrzo otvori i u nekom od programa koji podržavaju pregled PDF format dokumenata sa svim informacijama. |
| **Stvarni rezultat** | Aplikacija prikaže izgled darovne kartice u predviđenom PDF formatu te se ubrzo otvori i u nekom od programa koji podržavaju pregled PDF format dokumenata sa svim informacijama.  |
| **Status** | Prošao |

| **Identifikator** | F08_S01_C07 |
| ------- | ---------- |
| **Opis** | Pokušaj detaljnog prikaza darovne kartice, no bez ijedne odabrane|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards".  <br> 2. Korisnik klikne na gumb "Show".  |
| **Očekivani rezultat** | Aplikacija otvori Message Box sa tekstom "Please select a gift card to view its details." |
| **Stvarni rezultat** | Aplikacija otvori Message Box sa tekstom "Please select a gift card to view its details."  |
| **Status** | Prošao |

**SCENARIJ 2**

| **NASLOV**                  | F08_S02  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti zaposlenicima dodavanje novih darovnih kartica.|
| **PREDUVJETI**| Korisnik je prijavljen u ulozi zaposlenika ili administratora. |

| **Identifikator** | F08_S02_C01 |
| ------- | ---------- |
| **Opis** | Uspješno dodavanje nove darovne kartice u sustavu prijavljenih zaposlenika ili administratora|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik unosi vrijednost darovne kartice. <br> 3. Korisnik klikne na gumb "Generate Promo Code" <br> 4. Korisnik odabere datum aktivacije darovne kartice i datum njezina isteka, te po želji upiše dodatan opis darovne kartice. <br> 5. Korisnik klikne na gumb "Save". |
| **Očekivani rezultat** | Aplikacija sprema darovnu karticu s automatski postavljenim statusom na "Active", čime se ona aktivira i može potrošiti, a svi podatci su također vidljivi u tabličnom sustavu. Prikaz u tablici je automatski osvježen. |
| **Stvarni rezultat** | Aplikacija sprema darovnu karticu s automatski postavljenim statusom na "Active", čime se ona aktivira i može potrošiti, a svi podatci su također vidljivi u tabličnom sustavu. Prikaz u tablici je automatski osvježen. |
| **Status** | Prošao |

| **Identifikator** | F08_S02_C02 |
| ------- | ---------- |
| **Opis** | Dodavanje nove darovne kartice u sustavu s nepravilnim datumima|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik unosi vrijednost darovne kartice. <br> 3. Korisnik klikne na gumb "Generate Promo Code" <br> 4. Korisnik odabere datum aktivacije darovne kartice i datum njezina isteka, no datum isteka odabere da je ranije od datuma aktivacije te po želji upiše dodatan opis darovne kartice. <br> 5. Korisnik klikne na gumb "Save". |
| **Očekivani rezultat** | Aplikacija prikazuje Message Box s porukom: "Error date: Expiration date must be after Activation date."|
| **Stvarni rezultat** | Aplikacija prikazuje Message Box s porukom: "Error date: Expiration date must be after Activation date." |
| **Status** | Prošao |

| **Identifikator** | F08_S02_C03 |
| ------- | ---------- |
| **Opis** | Dodavanje darovne kartice s nepravilnim unosom njezinog iznosa|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik unosi vrijednost darovne kartice koja je <=0 (npr. 0). <br> 3. Korisnik klikne na gumb "Generate Promo Code" <br> 4. Korisnik odabere datum aktivacije darovne kartice i datum njezina isteka te po želji upiše dodatan opis darovne kartice. <br> 5. Korisnik klikne na gumb "Save". |
| **Očekivani rezultat** | Aplikacija prikazuje Message Box s porukom: "Input Error: Value input must be a number greater than 0."|
| **Stvarni rezultat** | Aplikacija prikazuje Message Box s porukom: "Input Error: Value input must be a number greater than 0."|
| **Status** | Prošao |

| **Identifikator** | F08_S02_C04 |
| ------- | ---------- |
| **Opis** | Dodavanje darovne kartice bez generiranog promo koda|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik unosi vrijednost darovne kartice. <br> 3. Korisnik odabere datum aktivacije darovne kartice i datum njezina isteka te po želji upiše dodatan opis darovne kartice. <br> 4. Korisnik klikne na gumb "Save". |
| **Očekivani rezultat** | Aplikacija prikazuje Message Box s porukom: "Promo code must be generated."|
| **Stvarni rezultat** | Aplikacija sprema darovnu karticu.|
| **Status** | Pao|

| **Identifikator** | F08_S02_C05 |
| ------- | ---------- |
| **Opis** | Odustajanje od kreiranja nove darovne kartice|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** |1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik unosi vrijednost darovne kartice. <br> 3. Korisnik klikne na gumb "Generate Promo Code" <br> 4. Korisnik odabere datum aktivacije darovne kartice i datum njezina isteka, te po želji upiše dodatan opis darovne kartice. <br> 5. Korisnik klikne na gumb "Cancel". |
| **Očekivani rezultat** | Aplikacija zatvara bočnu traku te se tablično prikazuju sve darovne kartice u sustavu.|
| **Stvarni rezultat** | Aplikacija zatvara bočnu traku te se tablično prikazuju sve darovne kartice u sustavu.|
| **Status** | Prošao|

**SCENARIJ 3**

| **NASLOV**                  | F08_S03  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti zaposlenicima uređivanje postojećih darovnih kartica.|
| **PREDUVJETI**| Korisnik je prijavljen u ulozi zaposlenika ili administratora. |

| **Identifikator** | F08_S03_C01 |
| ------- | ---------- |
| **Opis** | Uređivanje darovne kartice u sustavu prijavljenih zaposlenika ili administratora|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik odabire jednu darovnu karticu i klikne na gumb "Edit". <br> 3. Korisnik promijeni status kartice u "Redeemed" i Redemption Date na tadašnji, te Value umanji za iznos koji korisnik želi iskoristiti s kartice (u situaciji kada korisnik želi iskoristiti darovnu karticu). <br> 4. Korisnik klikne na gumb "Save".  |
| **Očekivani rezultat** | Aplikacija sprema nove podatke o darovnoj kartici i automatski mijenja "Amount to Spend" na iznos koji je preostao na kartici. Prikaz u tablici je automatski osvježen. |
| **Stvarni rezultat** | Aplikacija sprema nove podatke o darovnoj kartici i ne mijenja "Amount to Spend" na iznos koji je preostao na kartici. Prikaz u tablici je automatski osvježen.  |
| **Status** | Pao|

| **Identifikator** | F08_S03_C02 |
| ------- | ---------- |
| **Opis** | Uređivanje darovne kartice, no nijedna nije odabrana|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik  klikne na gumb "Edit".  |
| **Očekivani rezultat** | Aplikacija prikazuje Message Box s porukom "Please select a gift card to edit its details." |
| **Stvarni rezultat** | Aplikacija prikazuje Message Box s porukom "Please select a gift card to edit its details."  |
| **Status** | Prošao|

| **Identifikator** | F08_S03_C03 |
| ------- | ---------- |
| **Opis** | Dodjeljivanje novokreirane darovne kartice klijentu koji već ima aktiviranu darovnu karticu|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik  klikne na gumb "Edit". <br> 3. Korisnik klikne na gumb "Add Gift Card to Client" <br> 4. Korisnik u padajućem izborniku odabere klijenta kojem će dodijeliti kreiranu darovnu karticu, npr. Marija Juric. <br> 5. Korisnik klikne na gumb "Save".   |
| **Očekivani rezultat** | Aplikacija prikazuje Message Box s porukom "Chosen client already has a gift card assigned." |
| **Stvarni rezultat** | Aplikacija prikazuje Message Box s porukom "Chosen client already has a gift card assigned."  |
| **Status** | Prošao|

| **Identifikator** | F08_S03_C04|
| ------- | ---------- |
| **Opis** | Dodjeljivanje novokreirane darovne kartice klijentu koji nema aktiviranu darovnu karticu|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik  klikne na gumb "Edit". <br> 3. Korisnik klikne na gumb "Add Gift Card to Client" <br> 4. Korisnik u padajućem izborniku odabere klijenta kojem će dodijeliti kreiranu darovnu karticu, npr. Lucijana Martinovic. <br> 5. Korisnik klikne na gumb "Save".   |
| **Očekivani rezultat** | Aplikacija prikazuje Message Box s porukom "Gift card has successfully assigned!" |
| **Stvarni rezultat** | Aplikacija prikazuje Message Box s porukom "Gift card has successfully assigned!" |
| **Status** | Prošao|

| **Identifikator** | F08_S03_C05|
| ------- | ---------- |
| **Opis** | Uređivanje podataka darovne kartice, neusklađenost datuma|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik  klikne na gumb "Edit". <br> 3. Korisnik promijeni Redemption date na neki datum koji je prije Activation datea ili poslije Expiration datea <br> 4. Korisnik klikne na gumb "Save".   |
| **Očekivani rezultat** | Aplikacija prikazuje Message Box s porukom "Chosen dates are not coordinated" |
| **Stvarni rezultat** | Aplikacija spremi promjene i automatski osvježi prikaz u tablici. |
| **Status** | Pao|

| **Identifikator** | F08_S03_C06|
| ------- | ---------- |
| **Opis** | Uređivanje podataka darovne kartice, neusklađenost ukupne vrijednosti i preostalog iznosa kartice|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik  klikne na gumb "Edit". <br> 3. Korisnik promijeni Amount to Spend u iznos koji je veći nego ukupni iznos kartice <br> 4. Korisnik klikne na gumb "Save".   |
| **Očekivani rezultat** | Aplikacija prikazuje Message Box s porukom "Amount to Spend can't be greater that Gift Card Value!" |
| **Stvarni rezultat** | Aplikacija spremi promjene i automatski osvježi prikaz u tablici. |
| **Status** | Pao|

| **Identifikator** | F08_S03_C07|
| ------- | ---------- |
| **Opis** | Uređivanje promo koda darovne kartice|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik  klikne na gumb "Edit". <br> 3. Korisnik promijeni upisani promo kod <br> 4. Korisnik klikne na gumb "Save".   |
| **Očekivani rezultat** | Aplikacija spremi promjene i automatski osvježi prikaz u tablici.  |
| **Stvarni rezultat** | Aplikacija spremi promjene i automatski osvježi prikaz u tablici. |
| **Status** | Prošao|

| **Identifikator** | F08_S03_C08|
| ------- | ---------- |
| **Opis** | Odustajanje od uređivanja darovne kartice|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik  klikne na gumb "Edit". <br> 3. Korisnik promijeni upisani promo kod <br> 4. Korisnik klikne na gumb "Cancel".   |
| **Očekivani rezultat** | Aplikacija ne spremi promjene i zatvori bočnu traku.  |
| **Stvarni rezultat** | Aplikacija ne spremi promjene i zatvori bočnu traku.|
| **Status** | Prošao|


**SCENARIJ 4**

| **NASLOV**                  | F08_S04  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti zaposlenicima brisanje postojećih darovnih kartica.|
| **PREDUVJETI**| Korisnik je prijavljen u ulozi zaposlenika ili administratora. |

| **Identifikator** | F08_S04_C01 |
| ------- | ---------- |
| **Opis** | Brisanje darovne kartice u sustavu prijavljenih zaposlenika ili administratora|
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik odabire jednu darovnu karticu i klikne na gumb "Edit".  <br> 3. Korisnik klikne na gumb "Delete Gift Card". <br> 4. Korisnik na novootvorenom prozoru za potvrdu brisanja klikne "Yes".|
| **Očekivani rezultat** | Aplikacija briše podatke o odabranoj darovnoj kartici. Prikaz u tablici je automatski osvježen. |
| **Stvarni rezultat** |Aplikacija briše podatke o odabranoj darovnoj kartici. Prikaz u tablici je automatski osvježen.  |
| **Status** | Prošao|

| **Identifikator** | F08_S04_C02 |
| ------- | ---------- |
| **Opis** | Odustajanje od brisanja darovne kartice |
| **Preduvjeti** | Korisnik se prijavio s ulogom administratora ili zaposlenika i nalazi se na početnom ekranu nakon prijave. |
| **Popis testnih koraka** | 1. Korisnik otvara modul pod nazivom "Gift Cards". <br> 2. Korisnik odabire jednu darovnu karticu i klikne na gumb "Edit".  <br> 3. Korisnik klikne na gumb "Delete Gift Card". <br> 4. Korisnik na novootvorenom prozoru za potvrdu brisanja klikne "No".|
| **Očekivani rezultat** | Aplikacija zatvara bočnu traku i prikazuju se postojeće darovne kartice. |
| **Stvarni rezultat** |Aplikacija zatvara bočnu traku i prikazuju se postojeće darovne kartice.   |
| **Status** | Prošao|

***
* ### F09 - Slanje promotivnih mailova

**SCENARIJ 1**

| **NASLOV**                  |  F09_S01  |
|----------------------------|----------------|
| **SVRHA**                  | Provjeriti ispravno generiranje teksta e-mail na temelju unesenih podataka. |
| **PREDUVJETI** | Korisnik je prijavljen u aplikaciju.  |

| **Identifikator** | F09_S01_C01 |
| ------- | ---------- |
| **Opis** | Provjeriti prikazuje li se preview e-maila s ispravnim podacima, popunjena sva polja. |
| **Popis testnih koraka** |  1. Odabrati karticu "Promotion" <br> 2. Popuniti sva polja sa ispravnim podacima <br> 3. Kliknuti gumb "Generate Email" |
| **Očekivani rezultat** | Aplikacija prikazuje preview emaila sa ispravnim podacima. |
| **Stvarni rezultat** | Aplikacija prikazuje preview emaila sa ispravnim podacima. |
| **Status** | Prošao |

| **Identifikator** | F09_S01_C02 |
| ------- | ---------- |
| **Opis** | Provjeriti ponašanje aplikaije kada se klikne "Generate Email" bez unosa. |
| **Popis testnih koraka** |  1. Odabrati karticu "Promotion"  <br> 2. Kliknuti gumb "Generate Email"  |
| **Očekivani rezultat** | Aplikacija otvara Message Box sa porukom "Please fill in all fileds!" |
| **Stvarni rezultat** | Aplikacija otvara Message Box sa porukom "Please fill in all fileds!"  |
| **Status** | Prošao |


**SCENARIJ 2**

| **NASLOV**                  |  F09_S02  |
|----------------------------|----------------|
| **SVRHA**                  | Provjeriti ispravno slanje e-mail na temelju unesenih podataka. |
| **PREDUVJETI** | Korisnik je prijavljen u aplikaciju.  |


| **Identifikator** | F09_S02_C01 |
| ------- | ---------- |
| **Opis** | Provjeriti funkcionalnost alanja maila sa svim popunjenim poljima. |
| **Popis testnih koraka** |  1. Odabrati karticu "Promotion" <br> 2. Popuniti sva polja sa ispravnim podacima <br> 3. Kliknuti gumb "Send Email" <br> U Message Boxu odabrati opciju "Yes" |
| **Očekivani rezultat** | Aplikacija otvara Message Box s porukom "Emails sent successfully". |
| **Stvarni rezultat** | Aplikacija otvara Message Box s porukom "Emails sent successfully". |
| **Status** | Prošao |

| **Identifikator** | F09_S02_C02 |
| ------- | ---------- |
| **Opis** | Provjeriti funkcionalnost osudtajanja od sla. |
| **Popis testnih koraka** |  1. Odabrati karticu "Promotion" <br> 2. Popuniti sva polja sa ispravnim podacima <br> 3. Kliknuti gumb "Send Email" <br> U Message Boxu odabrati opciju "No" |
| **Očekivani rezultat** | Aplikacija ne šalje emailove. |
| **Stvarni rezultat** | Aplikacija ne šalje emailove. |
| **Status** | Prošao |


| **Identifikator** | F09_S02_C02 |
| ------- | ---------- |
| **Opis** | Provjeriti ponašanje aplikaije kada se klikne "Send Email" bez unosa. |
| **Popis testnih koraka** |  1. Odabrati karticu "Promotion"  <br> 2. Kliknuti gumb "Send Emails"  |
| **Očekivani rezultat** | Aplikacija otvara Message Box sa porukom "Please fill in all fileds!" |
| **Stvarni rezultat** | Aplikacija se ruši.  |
| **Status** | Pao|


***

## 1.2. Izvještaj o provedenom testiranju
### Uvod
* **Period provedbe** <br>
Testiranje je provedeno od 11.04. do 15.04.
* **Uključene osobe** <br>
Osobe uključene u testiranje:
   *   Anamarija Dominiković
   *   Katarina Uremović
   *   Nika Laštro
* **Referenca na dokument plana testiranja na temelju kojeg se testiranje
provodilo** <br>
Dokument plana testiranja se nalazi [ovdje](#plan-testiranja).
* **Opis tijeka testiranja** 
1.   Priprema za testiranje - određivanje odgovornosti unutar tima i definiranje strukture dokumenta i tablica radi ujednačavanja i standardizacije
2.   Kreiranje testnih slučajeva - svaka osoba je kreirala scenarije i testne slučajeve za svoju funkcionalnost
3.   Provedba testnih slučajeva - svaki testni slučaj je proveden i njegova uspješnost je dokumentirana
4.   Analiza rezultata provedenih testova - zajednička procjena svih rezultata testiranja
5.   Finalizacija dokumentacije - zajednički pregled čitave dokumentacije i ispravljanje grešaka
* **Obrazloženje eventualnih odstupanja od plana** <br>
Nije bilo odstupanja od prvobitnog plana.
### Rezultati testiranja
* ### F01 - Prijava korisnika

***


**F01_S01**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S01_C01 | Neispravan QR kod | Nika Laštro | Prošao |
| S01_C02 | Ispravan QR kod | Nika Laštro | Prošao |
| S01_C03 | Klik na opciju "Scan QR Code" vodi korisnika na formu za prijavu skeniranjem QR koda | Nika Laštro | Prošao |
| S01_C04 | Klik na gumb "Start camera" pali kameru | Nika Laštro | Prošao |
| S01_C05 | Klik na gumb "Cancel" preusmjerava korisnika na ekran za biranje načina prijave. | Nika Laštro | Prošao |
| S01_C06 | Izlaskom iz forme za prijavu skeniranjem QR koda gasi kameru | Nika Laštro | Pao |
| S01_C07 | Ispravno učitavanje dostupnih kamera u padajućem izborniku | Nika Laštro | Prošao |


**F01_S02**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S02_C01 | Neispravno korisničko ime | Nika Laštro | Prošao |
| S02_C02 | Neispravna lozinka | Nika Laštro | Prošao |
| S02_C03 | Neispravni korisnički podaci | Nika Laštro | Prošao  |
| S02_C04 | Ispravno uneseni podaci administratora | Nika Laštro | Prošao |
| S02_C05 | Ispravno uneseni podaci zaposlenika | Nika Laštro | Prošao |
| S02_C06 | Prazna polja za unos korisničkih podataka | Nika Laštro | Prošao |
| S02_C07 | Klik na opciju "Enter username and password" vodi korisnika na formu za prijavu unosom korisničkih podataka | Nika Laštro | Prošao |
| S02_C08 | Klik na gumb "Cancel" preusmjerava korisnika na ekran za biranje načina prijave. | Nika Laštro | Prošao |

**F01_S03**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S03_C01 | Klik na gumb "Yes" | Nika Laštro | Prošao |
| S03_C02 | Klik na gumb "No" | Nika Laštro | Prošao |
| S03_C03 | Klik na gumb "X" | Nika Laštro | Pao |


* ### F02 - Administracija i upravljanje zaposlenicima

***

**F02_S01**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S01_C01 | Prikaz svih postojećih zaposlenika u sustavu prijavljenim administratorima | Anamarija Dominiković | Prošao |
| S01_C02 | Prikaz svih postojećih zaposlenika u sustavu samo prijavljenim administratorima | Anamarija Dominiković | Pao|
| S01_C03 | Prikaz svih postojećih zaposlenika u sustavu sortiranih po imenu uzlazno | Anamarija Dominiković | Prošao |
| S01_C04 | Prikaz svih postojećih zaposlenika u sustavu sortiranih po imenu silazno| Anamarija Dominiković | Prošao |
| S01_C05 | Prikaz svih postojećih zaposlenika u sustavu sortiranih po prezimenu silazno| Anamarija Dominiković | Prošao |
| S01_C06 | Prikaz svih postojećih zaposlenika u sustavu sortiranih po prezimenu uzlazno| Anamarija Dominiković | Prošao |
| S01_C07 | Prikaz svih postojećih zaposlenika u sustavu filtriranih po upisanom imenu | Anamarija Dominiković | Prošao |
| S01_C08 | Prikaz svih postojećih zaposlenika u sustavu filtriranih po upisanom nepostojećem imenu | Anamarija Dominiković | Prošao |
| S01_C09 | Prikaz svih postojećih zaposlenika u sustavu filtriranih po upisanom prezimenu | Anamarija Dominiković | Prošao |
| S01_C10 | Prikaz svih postojećih zaposlenika u sustavu filtriranih po upisanom nepostojećem prezimenu | Anamarija Dominiković | Prošao |
| S01_C11 | Prikaz svih postojećih zaposlenika u sustavu filtriranih po upisanoj ključnoj riječi | Anamarija Dominiković | Prošao |
| S01_C12 | Prikaz svih postojećih zaposlenika u sustavu filtriranih po odabranoj radnoj poziciji | Anamarija Dominiković | Prošao |
| S01_C13 | Prikaz svih postojećih zaposlenika u sustavu filtriranih po odabranoj ulozi u sustavu | Anamarija Dominiković | Prošao |
| S01_C14 | Detaljni prikaz odabranog zaposlenika | Anamarija Dominiković | Prošao |
| S01_C15 | Detaljni prikaz zaposlenika | Anamarija Dominiković | Prošao |

**F02_S02**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S02_C01 | Uspješno dodavanje novog zaposlenika | Anamarija Dominiković | Prošao |
| S02_C02 | Pokušaj dodavanja novog zaposlenika s nedostajanjem obveznih podataka: uloge u sustavu i radnog mjesta | Anamarija Dominiković | Prošao |
| S02_C03 | Pokušaj dodavanja novog zaposlenika s nedostajanjem obveznih podataka: imena i prezimena | Anamarija Dominiković | Prošao |
| S02_C04 | Pokušaj dodavanja novog zaposlenika s nedostajanjem obveznih podataka: soli i lozinke| Anamarija Dominiković | Prošao |
| S02_C05 | Pokušaj dodavanja novog zaposlenika s neispravnim unosom PIN-a/OIB-a| Anamarija Dominiković | Prošao |
| S02_C06 | Pokušaj dodavanja novog zaposlenika s neispravnim formatom e-pošte| Anamarija Dominiković | Prošao |
| S02_C07 | Pokušaj dodavanja novog zaposlenika s već postojećim korisničkim imenom | Anamarija Dominiković | Prošao |
| S02_C08 | Pokušaj dodavanja novog zaposlenika i odustajanje | Anamarija Dominiković | Prošao |

**F02_S03**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S03_C01 | Uspješna izmjena podataka korisnika | Anamarija Dominiković | Prošao |
| S03_C02 | Pokušaj izmjene podataka korisnika uz brisanje podataka iz nekog obveznog polja | Anamarija Dominiković | Pao |
| S03_C03 | Odustajanje od izmjene podataka korisnika | Anamarija Dominiković | Prošao |

**F02_S04**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S04_C01 | Uspješno brisanje podataka korisnika | Anamarija Dominiković | Prošao |
| S04_C02 | Odustajanje od brisanja podataka korisnika| Anamarija Dominiković | Prošao|

* ### F03 - Administracija usluga
***

**F03_S01**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S01_C01 | Testiranje unosa nove usluge sa svim ispravnim podacima. | Katarina Uremović | Prošao |
| S01_C02 | Testiranje unosa nove usluge samo sa obaveznim podacima, što su naziv, cijena i trajanje. | Katarina Uremović | Prošao |
| S01_C03 | Testiranje unosa nove usluge bez obaveznog podatka, naziv. | Katarina Uremović | Prošao |
| S01_C04 | Testiranje unosa nove usluge bez obaveznog podatka, cijena. |  Katarina Uremović | Prošao |
| S01_C05 | Testiranje unosa nove usluge bez obaveznog podatka, trajanje. |  Katarina Uremović | Prošao |
| S01_C06 | Testiranje pokušaja dodavanja usluge koja već postoji u bazi. |  Katarina Uremović | Pao |
| S01_C07 | Testiranje gumba za odustajanje od unosa nove usluge. |  Katarina Uremović | Prošao |

**F03_S02**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S02_C01 | Otvaranje detaljnih podataka o usluzi nakon odabira usluge. | Katarina Uremović | Prošao |
| S02_C02 | Otvaranje detaljnih podataka bez odabira željene usluge. | Katarina Uremović | Prošao |


**F03_S03**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S03_C01 | Promjena cijene postojoće usluge. | Katarina Uremović | Prošao |
| S03_C02 | Brisanje obaveznih podataka i pokušaj spremanja.. | Katarina Uremović | Pao |
| S03_C03 | Testiranje gumba za odustajanje od ažuriranja podataka usluge. | Katarina Uremović | Prošao |



**F03_S04**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S04_C01 | Brisanje odabrane usluge. | Katarina Uremović | Prošao |
| S04_C02 | Testiranje gumba za odustajanje od brisanja podataka usluge. | Katarina Uremović | Prošao |


**F03_S05**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S05_C01 | Testiranje prikaza grupa usluga u aplikaciju. | Katarina Uremović | Prošao |


**F03_S06**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S06_C01 |Testiranje dodavanja nove grupe usluga u aplikaciju. | Katarina Uremović | Prošao |
| S06_C02 | Testiranje dodavanja nove grupe usluga u aplikaciju bez unosa naziva. | Katarina Uremović | Prošao |


**F03_S07**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S07_C01 | Testiranje brisanja grupe usluga u aplikaciju. | Katarina Uremović | Prošao |
| S07_C02 | Testiranje brisanja grupe usluga bez odabira grupe. | Katarina Uremović | Prošao |

**F03_S08**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S08_C01 | Testiranje funkcionalnosti filtiranja prema ključnoj riječi, nazivu. | Katarina Uremović | Prošao |
| S08_C02 | Testiranje funkcionalnosti filtiranja prema grupi tretmana. | Katarina Uremović | Prošao |
| S08_C03 | Testiranje funkcionalnosti filtiranja prema radnoj poziciji.  | Katarina Uremović | Prošao |


**F03_S09**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S09_C01 |  Testiranje funkcionalnosti sortiranja usluga prema nazivu uzlazno.  | Katarina Uremović | Prošao |
| S09_C02 | Testiranje funkcionalnosti sortiranja usluga prema nazivu silazno. | Katarina Uremović | Prošao |
| S09_C03 |  Testiranje funkcionalnosti sortiranja usluga prema cijeni uzlazno  | Katarina Uremović | Prošao |
| S09_C04 |  Testiranje funkcionalnosti sortiranja usluga prema cijeni silazno | Katarina Uremović | Prošao |
| S09_C05 |  Testiranje funkcionalnosti sortiranja usluga prema trajanju uzlazno. | Katarina Uremović | Prošao |
| S09_C06 | Testiranje funkcionalnosti sortiranja usluga prema trajanju silazno  | Katarina Uremović | Prošao |


* ### F04 - Rezervacija termina tretmana
***
**F04_S01**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S01_C01 | Prikaz svih postojećih rezervacija u sustavu  | Anamarija Dominiković | Prošao |
| S01_C02 | Prikaz svih postojećih rezervacija u sustavu sortiranih po datumu uzlazno | Anamarija Dominiković | Prošao |
| S01_C03 | Prikaz svih postojećih rezervacija u sustavu sortiranih po datumu silazno| Anamarija Dominiković | Prošao |
| S01_C04 | Filtriranje postojećih rezervacija po statusu| Anamarija Dominiković | Pao |
| S01_C05 | Pretraživanje postojećih rezervacija po ključnoj riječi| Anamarija Dominiković | Pao |

**F04_S02**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S02_C01 | Uspješno dodavanje nove rezervacije | Anamarija Dominiković | Pao |
| S02_C02 | Dodavanje nove rezervacije upisivanjem neispravnih promo kodova | Anamarija Dominiković | Prošao |
| S02_C03 | Dodavanje nove rezervacije upisivanjem neispravnog koda za lojalnost kupca| Anamarija Dominiković | Pao |
| S02_C04 | Dodavanje nove rezervacije upisivanjem ispravnog koda za vrijeme promotivnih akcija na cijeli asortiman | Anamarija Dominiković | Prošao |
| S02_C05 | Dodavanje nove rezervacije upisivanjem neispravnog formata vremena | Anamarija Dominiković | Pao |

**F04_S03**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S03_C01 | Uspješno uređivanje postojeće rezervacije | Anamarija Dominiković | Pao |
| S03_C02 | Uređivanje postojeće rezervacije bez odabira ijedne | Anamarija Dominiković | Pao |
| S03_C03 | Uređivanje termina i datuma rezervacije u vrijeme kad je zaposlenik nedostupan| Anamarija Dominiković | Pao |
| S03_C04 | Uređivanje termina i datuma rezervacije unosom novih promotivnih kodova |Anamarija Dominiković | Pao |
| S03_C05 | Uređivanje termina i datuma rezervacije uz promjenu zaposlenika | Anamarija Dominiković | Pao |

**F04_S04**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S04_C01 | Uspješno brisanje postojeće rezervacije | Anamarija Dominiković | Pao|
| S04_C02 | Odustajanje od brisanja postojeće rezervacije| Anamarija Dominiković | Pao|

***
* ### F05 - Ostavljanje recenzija
**F05_S01**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S01_C01 | Testirati ažuriraju li se grafovi nakon sinkoniracije e-mailova, tj. nakon dohvaćanja recenzija preko e-maila. | Katarina Uremović | Prošao |


**F05_S02**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S02_C01 | Provjeriti da zaposlenik vidi samo recenzije koje se odnose na njega. | Katarina Uremović | Prošao |


* ### F06 - Kreiranje i pregled rasporeda za zaposlenike (CRUD)


**F06_S01**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S01_C01 | Prazna i neodabrana polja za unos stavke za sljedeći tjedan. | Nika Laštro | Prošao |
| S01_C02 | Nije odabran dan u tjednu | Nika Laštro | Prošao |
| S01_C03 | Nije odabran zaposlenik | Nika Laštro | Prošao |
| S01_C04 | Nije upisano radno vrijeme | Nika Laštro | Prošao |
| S01_C05 | Neispravan format radnih sati | Nika Laštro | Prošao |
| S01_C06 | Ispravan prikaz popisa dana u padajućem izborniku | Nika Laštro | Prošao |
| S01_C07 | Ispravan prikaz popisa zaposlenika u padajućem izborniku | Nika Laštro | Pao |
| S01_C08 | Uneseno vrijeme početka nije unutar radnog vremena | Nika Laštro | Prošao |
| S01_C09 | Uneseno vrijeme završetka nije unutar radnog vremena | Nika Laštro | Prošao |
| S01_C10 | Svi podaci su ispravno odabrani i uneseni | Nika Laštro | Prošao |
| S01_C11 | Vrijeme početka rada je kasnije od vremena završetka | Nika Laštro | Prošao |
| S01_C12 | Ne dopušta se dodavanje zaposlenika na dan rasporeda za koji već postoji unos u rasporedu | Nika Laštro | Prošao |
| S01_C13  | Gumb "Odustani" od bočnog panela za dodavanje stavke rasporeda zatvara taj panel | Nika Laštro | Prošao |

**F06_S02**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S02_C01 | Uneseno vrijeme nije unutar radnog vremena | Nika Laštro | Prošao |
| S02_C02 | Ispravno prikazivanje podataka dana odabrane stavke rasporeda | Nika Laštro | Prošao |
| S02_C03 | Ispravno prikazivanje imena i prezimena zaposlenika odabrane stavke rasporeda | Nika Laštro | Pao |
| S02_C04 | Ispravno prikazivanje radnog vremena odabrane stavke rasporeda | Nika Laštro | Prošao |
| S02_C05 | Ispravno uneseno radno vrijeme odabranog zaposlenika | Nika Laštro | Prošao |
| S02_C06 | Vrijeme početka rada je kasnije od vremena završetka | Nika Laštro | Prošao | 


**F06_S03**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S03_C01 | Nije odabrana stavka rasporeda | Nika Laštro | Prošao |
| S03_C02 | Odabrana je stavka rasporeda | Nika Laštro | Prošao |


**F06_S04**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S04_C01 | Odabran je zaposlenik u padajućem izborniku za prikaz pojedinačnog rasporeda | Nika Laštro | Pao |
| S04_C02 | Nisu odabrani zaposlenici za prikaz pojedinačnog rasporeda | Nika Laštro | Prošao | 
| S04_C03 | Ispravno prikazivanje datuma rasporeda za trenutni tjedan | Nika Laštro | Pao |
| S04_C04 | Ispravno prikazivanje datuma rasporeda za sljedeći tjedan | Nika Laštro | Pao |


**F06_S05**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S05_C01 | Administrator se nalazi na ekranu za raspored sljedećeg tjedna i ima mogućnost CRUD operacija | Nika Laštro | Prošao |
| S05_C02 | Administrator je na formi za raspored trenutnog tjedna | Nika Laštro | Prošao |
| S05_C03 | Zaposlenik je na formi za raspored trenutnog tjedna | Nika Laštro | Prošao |
| S05_C04 | Zaposlenik je na formi za raspored sljedećeg tjedna | Nika Laštro | Prošao |

* ### F07 - Statistički prikaz potražnje za kozmetičkim tretmanima

**F07_S01**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S01_C01 | Prikaz statistike grupa tretmana je uspješan | Nika Laštro | Prošao |
| S01_C02 | Prikaz statistike tretmana je uspješan | Nika Laštro | Prošao |


* ### F08 - Sustav darovnih kartica

***

**F08_S01**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S01_C01 | Prikaz svih postojećih darovnih kartica u sustavu prijavljenim zaposlenicima ili administratorima  | Anamarija Dominiković | Prošao |
| S01_C02 | Prikaz svih postojećih darovnih kartica u sustavu prijavljenim zaposlenicima ili administratorima prema upisanom promo kodu | Anamarija Dominiković | Prošao |
| S01_C03 | Prikaz svih postojećih darovnih kartica u sustavu prijavljenim zaposlenicima ili administratorima prema upisanom  nepostojećem promo kodu| Anamarija Dominiković | Prošao |
| S01_C04 | Sortirani prikaz svih postojećih darovnih kartica u sustavu prijavljenim zaposlenicima ili administratorima sortiranih prema upisanom datumu uzlazno| Anamarija Dominiković | Prošao |
| S01_C05 | Sortirani prikaz svih postojećih darovnih kartica u sustavu prijavljenim zaposlenicima ili administratorima sortiranih prema upisanom datumu silazno | Anamarija Dominiković | Prošao |
| S01_C06 | Detaljni prikaz odabrane kartice i njezino generiranje u PDF formatu| Anamarija Dominiković | Prošao |
| S01_C07 | Pokušaj detaljnog prikaza darovne kartice, no bez ijedne odabrane| Anamarija Dominiković | Prošao |

**F08_S02**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S02_C01 | Uspješno dodavanje nove kartice u sustavu prijavljenih zaposlenika ili administratora | Anamarija Dominiković | Prošao |
| S02_C02 | Dodavanje nove kartice u sustavu s nepravilnim datumima | Anamarija Dominiković | Prošao |
| S02_C03 | Dodavanje darovne kartice s nepravilnim unosom njezina iznosa |Anamarija Dominiković | Prošao |
| S02_C04 | Dodavanje darovne kartice bez generiranog promo koda | Anamarija Dominiković | Pao|
| S02_C05 | Odustajanje od kreiranja nove darovne kartice | Anamarija Dominiković | Prošao |

**F08_S03**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S03_C01 | Uređivanje darovne kartice u sustavu prijavljenih zaposlenika ili administratora | Anamarija Dominiković | Pao|
| S03_C02 | Uređivanje darovne kartice, no nijedna nije odabrana | Anamarija Dominiković | Prošao |
| S03_C03 | Dodjeljivanje novokreirane darovne kartice klijentu koji već ima aktiviranu darovnu karticu |Anamarija Dominiković | Prošao |
| S03_C04 | Dodjeljivanje novokreirane darovne kartice klijentu koji nema aktiviranu darovnu karticu | Anamarija Dominiković | Prošao|
| S03_C05 | Uređivanje podataka darovne kartice, neusklađenost datuma | Anamarija Dominiković | Pao|
| S03_C06 | Uređivanje podataka darovne kartice, neusklađenost ukupne vrijednosti i preostalog iznosa kartice | Anamarija Dominiković | Pao|
| S03_C07 | Uređivanje promo koda darovne kartice | Anamarija Dominiković | Prošao |
| S03_C08 | Odustajanje od uređivanja darovne kartice | Anamarija Dominiković | Prošao |

**F08_S04**


| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S04_C01 | Brisanje darovne kartice u sustavu prijavljenih zaposlenika ili administratora | Anamarija Dominiković | Prošao |
| S04_C02 | Odustajanje od brisanja darovne kartice | Anamarija Dominiković | Prošao |


* ### F09 - Slanje promotivnih mailova
***

**F09_S01**

| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S01_C01 | Provjeriti prikazuje li se preview e-maila s ispravnim podacima, popunjena sva polja. | Katarina Uremović | Prošao |
| S01_C02 | Provjeriti ponašanje aplikacije kada se klikne "Generate Email" bez unosa. | Katarina Uremović | Prošao |


**F09_S02**

| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| S02_C01 | Provjeriti funkcionalnost slanja maila sa svim popunjenim poljima. | Katarina Uremović | Prošao |
| S02_C02 | Provjeriti funkcionalnost odustajanja od slanja emil-a. | Katarina Uremović | Prošao |
| S02_C03 | Provjeriti ponašanje aplikacije kada se klikne "Send Email" bez unosa. | Katarina Uremović | Pao |


### Pronađeni nedostatci

| **ID** | **ID testnog slučaja** | **Opis** | **Koraci za reprodukciju** | **Ozbiljnost** | **Prioritet** |
|--- | --- | --- | --- | --- | --- |
| #1 | F01_S01_C06 | Prilikom napuštanja ekrana za skeniranje QR koda, kamera se treba automatski isključiti budući da više nije potrebna za skeniranje, ali ona se u određenim slučajevima ne ugasi. | 1. Otvori formu za biranje opcije prijave <br> 2. Odaberi opciju prijave skeniranjem QR koda <br> 3. Odaberi kameru koja funkcionira <br> 4. Klikni gumb "Start camera" <br> 5. Odaberi kameru koja ne radi <br> 6. Klikni gumb "Start camera" <br> 7. Klikni gumb "Cancel" | Srednja | Srednji |
| #2 | F01_S03_C03 | Kada se klikne na gumb 'X' za zatvaranje prozora za odjavu, prozor bi se trebao zatvoriti, no to se ne događa | 1. Prijaviti se u sustav <br> 2. U lijevom izborniku odabrati opciju "Logout" <br> 3. Kliknuti na gumb "X" | Nika Laštro | Niska | Nizak |
| #3 | F02_S01_C02 | Prilikom prijave u ulozi običnog zaposlenika, vidljiv je modul "Employees" iako bi taj modul trebao biti vidljiv samo administratorima sustava | 1. Prijaviti se u sustav kao regularni korisnik <br> 2. U izborniku odabrati modul "Employees" <br> 3. Modul ne bi trebao biti vidljiv | Visoka | Visoka |
| #4 | F02_S03_C02 | Prilikom prijave u ulozi administratora i pokušaja izmjene podataka korisnika brišući neki od obveznih podataka, trebalo bi se spriječiti pohranjivanje promjena zbog nedostatka obveznih podataka. | 1. Prijaviti se u sustav kao administrator <br> 2. U izborniku odabrati modul "Employees" <br> 3. Odabrati jednog zaposlenika i kliknuti na gumb "Edit". <br> 4. Izbrisati neki obvezni podatak. <br> 5. Kliknuti na gumb "Save". <br> 6. Aplikacija bi trebala otvoriti Message Box s porukom: "All fields must be filled!"| Visoka| Visoka |
| #5 | F03_S01_C02 | Prilikom dodavanja novih usluga u aplikaciju moguće je dodati duplikate usluga što može biti zbunjujuće za zaposlenike. | 1. Otvoriti modul za upravljanje uslugama <br> 2. Kliknuti na gumb "Add" <br> 3. Unijeti podatke u sva polja. <br> 4. Kliknuti gumb "Save" <br> 5. Kliknuti na gumb "Add" <br> 6. Unijeti iste podatke. <br> 7. Kliknuti na gumb "Save" <br> 7. Aplikacija bi trebala otvoriti Message Box s porukom "Treatment with this name already exists."| Srednja | Srednji |
| #6 | F03_S03_C02 | Prilikom uređivanja detalja o usluzi moguće je obrisati neki od obaveznih podataka, naziv, cijena i trajanje i na taj način spremiti uslugu, što ne bi trebalo biti moguće. | 1. Kliknuti na postojeću uslugu. <br> 2. Kliknuti gumb "Show" <br> 3. Kliknuti gumb "Edit" <br> 4. Izbrisati naziv usluge. <br> 5. Kliknuti gumb "Save" <br> 6.  Aplikacija bi trebala otvoriti Message Box s porukom "Name, Price and Duration fields are required." | Srednja | Srednji |
| #7 | F04_S01_C04 | Prilikom korištenja modula "Reservations" postojeće rezervacije bi se trebale moći filtrirati po statusu | 1. Prijaviti se u sustav kao regularni korisnik ili administrator <br> 2. U izborniku odabrati modul "Reservations" <br> 3. U padajućem izborniku odabrati neki od statusa za filtriranje rezervacija (Confirmed, Voided, Completed) <br> 4. Aplikacija bi u tabličnom prikazu trebala sadržavati rezervacije samo s odabranim statusom | Niska | Srednji|
| #8 | F04_S01_C05 | Prilikom korištenja modula "Reservations" postojeće rezervacije bi se trebale moći pretraživati po ključnoj riječi  | 1. Prijaviti se u sustav kao regularni korisnik ili administrator <br> 2. U izborniku odabrati modul "Reservations" <br> 3. U prostoru za upis teksta trebao bi se moći upisati neki skup znakova <br> 4. Aplikacija bi u tabličnom prikazu trebala sadržavati rezervacije samo s odabranim skupom znakova| Niska| Niski|
| #9 | F04_S02_C01 | Prilikom korištenja modula "Reservations" trebalo bi se omogućiti dodavanje novih rezervacija  | 1. Prijaviti se u sustav kao regularni korisnik ili administrator <br> 2. U izborniku odabrati modul "Reservations" <br> 3. Kliknuti na gumb "Add" 4. Odabrati datum željenog tretmana <br> 5. Odabrati slobodno vrijeme tog datuma <br> 6. Odabrati tretmane za taj datum <br> 7. Odabrati dostupnog zaposlenika taj datum u tom vremenu i za odabrane tretmane <br> 8. Unijeti promotivne kodove, kodove za vjernost, kodove za promotivne periode <br> 9. Opcionalno unijeti određene napomene <br> 10. Kliknuti na gumb "Save" <br> 11. Aplikacija bi trebala obavijestiti korisnika o uspješno spremljenoj rezervaciji.| Visoka| Visoki|
| #10 | F04_S02_C03 | Prilikom upisa neispravnog koda za lojalnost kupca aplikacija bi trebala prikazati obavijest o neuspješnom iskorištavanju koda, umjesto da se sruši  | 1. Prijaviti se u sustav kao regularni korisnik ili administrator <br> 2. U izborniku odabrati modul "Reservations" <br> 3. Kliknuti na gumb "Add" 4. Odabrati datum željenog tretmana <br> 5. Odabrati slobodno vrijeme tog datuma <br> 6. Odabrati tretmane za taj datum <br> 7. Odabrati dostupnog zaposlenika taj datum u tom vremenu i za odabrane tretmane <br> 8. Unijeti pogrešne promotivne kodove, kodove za vjernost, kodove za promotivne periode <br> 9. Kliknuti na gumb "Save". <br> 10. Aplikacija bi trebala obavijestiti korisnika Message Box porukom: "Wrong code!"| Visoka| Visoki|
| #11 | F04_S02_C05 | Prilikom korištenja modula "Reservations" trebalo bi se omogućiti unošenje ispravnog vremenskog formata uz pomoć Time pickera, a ne ručnim upisom  | 1. Prijaviti se u sustav kao regularni korisnik ili administrator <br> 2. U izborniku odabrati modul "Reservations" <br> 3. Kliknuti na gumb "Add" 4. Odabrati datum željenog tretmana <br> 5. Aplikacija bi trebala ponuditi Time picker u formatu HH:mm:ss da se odabere vrijeme početka tretmana. <br> 6. Odabirom određenih tretmana vrijeme završetka termina bi se trebalo samo izračunati prema trajanju odabranih tretmana, bez korisnikova ručnog unosa u sustav u formatu HH:mm:ss. | Visoka| Visoki|
| #12 | F04_S03_C01 | Prilikom korištenja modula "Reservations" trebalo bi se omogućiti uređivanje postojećih rezervacija | 1. Prijaviti se u sustav kao regularni korisnik ili administrator <br> 2. U izborniku odabrati modul "Reservations" <br> 3. Odabrati određenu rezervaciju <br>. 4. Kliknuti na gumb "Edit". <br> 5. Promijeniti neki parametar, npr. napomenu. <br> 6. Kliknuti na gumb "Save". <br> 7. Aplikacija bi trebala obavijestiti korisnika o uspješno spremljenoj promjeni unutar rezervacije.  | Visoka| Visoki|
| #13 | F04_S03_C02 | Prilikom korištenja modula "Reservations" trebalo bi se omogućiti uređivanje odabranih rezervacija, u suprotnom napomenuti da se za uređivanje jedna rezervacija mora odabrati | 1. Prijaviti se u sustav kao regularni korisnik ili administrator <br> 2. U izborniku odabrati modul "Reservations" <br> 3. Kliknuti na gumb "Edit". <br> 4. Aplikacija bi trebala obavijestiti korisnika s porukom: "Please choose a reservation to edit first."  | Visoka| Visoki|
| #14 | F04_S03_C03 | Prilikom uređivanja vremena i datuma postojećih rezervacija trebalo bi se prikazivati samo dostupne zaposlenike | 1. Prijaviti se u sustav kao regularni korisnik ili administrator <br> 2. U izborniku odabrati modul "Reservations" <br> 3. Odabrati određenu rezervaciju <br>. 4. Kliknuti na gumb "Edit". <br> 5. Promijeniti parametre vremena, datuma i tretmana bez provjere dostupnosti zaposlenika. <br> 6. Kliknuti na gumb "Save". <br> 7. Aplikacija bi trebala obavijestiti korisnika o neuspješno spremljenoj promjeni unutar rezervacije, Message Box s tekstom: "Please choose another date and time when an employee is available."  | Visoka| Visoki|
| #15 | F04_S03_C04 | Prilikom uređivanja postojećih rezervacija trebalo bi se onemogućiti ponovno unošenje kodova | 1. Prijaviti se u sustav kao regularni korisnik ili administrator <br> 2. U izborniku odabrati modul "Reservations" <br> 3. Odabrati određenu rezervaciju <br>. 4. Kliknuti na gumb "Edit". <br> 5. Ponovno unijeti promotivne kodove. <br> 6. Kliknuti na gumb "Save". <br> 7. Aplikacija bi trebala obavijestiti korisnika o neuspješno spremljenoj promjeni unutar rezervacije, Message Box s tekstom: "Promo code can be written only once when reservation is made."  | Visoka| Visoki|
| #16 | F04_S03_C05 | Prilikom uređivanja postojećih rezervacija trebalo bi se prikazati zaposlenike dostupne u odabranom vremenu | 1. Prijaviti se u sustav kao regularni korisnik ili administrator <br> 2. U izborniku odabrati modul "Reservations" <br> 3. Odabrati određenu rezervaciju <br>. 4. Kliknuti na gumb "Edit". <br> 5. Ponovno unijeti datum, vrijeme i željene tretmane. <br> 6. Aplikacija bi u padajućem izborniku trebala prikazati zaposlenike dostupne samo taj dan. | Visoka| Visoki|
| #17 | F04_S04_C01 | Rezervacije bi se trebale moći uspješno brisati | 1. Prijaviti se u sustav kao regularni korisnik ili administrator <br> 2. U izborniku odabrati modul "Reservations" <br> 3. Odabrati određenu rezervaciju <br>. 4. Kliknuti na gumb "Edit". <br> 5. Kliknuti na gumb "Delete". <br> 6. U novom prozoru potvrditi brisanje. <br> 7. Aplikacija bi trebala osvježiti prikaz rezervacija i obavijestiti korisnika s porukom: "Reservation has been successfully deleted!" | Visoka| Visoki|
| #18 | F04_S04_C02 | Odustajanje od brisanja rezervacija bi trebalo biti omogućeno | 1. Prijaviti se u sustav kao regularni korisnik ili administrator <br> 2. U izborniku odabrati modul "Reservations" <br> 3. Odabrati određenu rezervaciju <br>. 4. Kliknuti na gumb "Edit". <br> 5. Kliknuti na gumb "Delete". <br> 6. U novom prozoru odustati od brisanja. <br> 7. Aplikacija bi trebala zatvoriti bočni klizač. | Srednja | Niski |
| #19 | F06_S01_C07 | Prilikom dodavanja zaposlenika, padajući izbornik ne prikazuje imena i prezimena zaposlenika, iako je moguće odabrati zaposlenika iz liste. | 1. Prijaviti se u sustav kao administrator <br> 2. U izborniku odabrati opciju "Schedule" <br> 3. Kliknuti gumb "Show next week" <br> 4. Kliknuti gumb "Add" <br> 5. Kliknuti padajući izbornik za zaposlenike | Srednja | Visok | 
| #20 | F06_S02_C03 | Pri ažuriranju stavke rasporeda, u formi za ažuriranje trebaju biti prikazani ime i prezime zaposlenika koji je povezan s odabranom stavkom. Međutim, polje za ime i prezime je prazno. | 1. Prijaviti se u sustav kao administrator <br> 2. U izborniku odabrati opciju "Schedule" <br> 3. Kliknuti gumb "Show next week" <br> 4. Odabrati stavku rasporeda <br> 5. Kliknuti gumb "Edit" | Niska | Nizak |
| #21 | F06_S04_C01 | U padajućem izborniku za odabir zaposlenika trebala bi se prikazivati imena i prezimena zaposlenika, kako bi admin mogao odabrati specifičnog zaposlenika, no imena i prezimena nisu vidljiva. | 1. Prijaviti se u sustav kao administrator <br> 2. U izborniku odabrati opciju "Schedule" <br> 3. Kliknuti padajući izbornik | Niska | Srednji |
| #22 | F06_S04_C03 | Kod pregleda rasporeda za trenutni tjedan, datum iznad rasporeda bi trebao biti trenutni datum od ponedjeljka do nedjelje, no prikazuje se uvijek isti datum bez obzira koji je tjedan | 1. Prijaviti se u sustav <br> 2. U izborniku odabrati opciju "Schedule" | Srednja | Srednji |
| #23 | F06_S04_C04 |  Kod pregleda rasporeda za sljedeći tjedan, datum iznad rasporeda bi trebao biti trenutni datum od ponedjeljka do nedjelje, no prikazuje se uvijek isti datum bez obzira koji je tjedan | 1. Prijaviti se u sustav <br> 2. U izborniku odabrati opciju "Schedule" <br> 3. Kliknuti gumb "Show next week" | Srednja | Srednji | 
| #24 | F08_S02_C04 |  Kod kreiranja nove darovne kartice ne bi se smjela dozvoljavati pohrana bez generiranog promotivnog koda | 1. Prijaviti se u sustav <br> 2. U izborniku odabrati modul "Gift Cards" <br> 3. Unijeti vrijednost darovne kartice i datum njezina isteka te po želji upisati dodatan opis darovne kartice. <br> 4. Kliknuti na gumb "Save" <br> 5. Aplikacija bi trebala prikazati Message Box s porukom "Promo code must be generated." <br> 6. Klik na gumb "Generate Promo Code" <br> 7. Nakon izgeneriranog koda klikne se na gumb "Save" <br> 8. Aplikacija bi trebala osvježiti prikaz darovnih kartica i pohraniti novu. | Srednja| Srednji | 
| #25 | F08_S03_C01 |  Kod uređivanja postojeće darovne kartice u slučaju njezina iskorištavanja trebala bi se automatski izmijeniti "Amount to Spend" na iznos koji je preostao na kartici | 1. Prijaviti se u sustav <br> 2. U izborniku odabrati modul "Gift Cards" <br> 3. Odabrati traženu darovnu karticu. <br> 4. Kliknuti na gumb "Edit". <br> 5. Promijeniti Value kartice na novi broj, umanjen za iznos koji se želi s kartice potrošiti. <br> 6. Aplikacija bi automatski trebala promijeniti "Amount to Spend" na isti taj iznos.| Srednja| Srednji | 
| #26 | F08_S03_C05 |  Kod uređivanja postojeće darovne kartice u slučaju promjene datuma treba se evidentirati ukoliko je datum isteka kartice postavljen prije datuma njezine aktivacije ili je datum iskorištavanja kartice postavljen prije aktivacijskog datuma ili krajnjeg roka| 1. Prijaviti se u sustav <br> 2. U izborniku odabrati modul "Gift Cards" <br> 3. Odabrati traženu darovnu karticu. <br> 4. Kliknuti na gumb "Edit". <br> 5. Promijeniti Redemption date na neki datum koji je prije Activation datea ili poslije Expiration datea. <br> 6. Kliknuti na gumb "Save". <br> 7. Aplikacija bi trebala prikazati Message Box s porukom: "Chosen dates are not coordinated" i spriječiti spremanje nastalih promjena. | Visoka| Visoki| 
| #27 | F08_S03_C06 |  Kod uređivanja postojeće darovne kartice u slučaju upisa količine za potrošiti čiji je iznos veći od ukupnog iznosa na kartici treba se spriječiti upis i upozoriti korisnika| 1. Prijaviti se u sustav <br> 2. U izborniku odabrati modul "Gift Cards" <br> 3. Odabrati traženu darovnu karticu. <br> 4. Kliknuti na gumb "Edit". <br> 5. Promijeniti Amount to Spend u neki broj koji je veći od Value iznosa darovne kartice. <br> 6. Kliknuti na gumb "Save". <br> 7. Aplikacija bi trebala prikazati Message Box s porukom: "Amount to Spend can't be greater than Gift Card Value" i spriječiti spremanje nastalih promjena. | Visoka| Visoki| 
| #28 | F09_S02_C062 |  Kod slanja promotivnih mailova, ukoliko se pokuša poslati mail bez svih potrebnih podataka, ruši se aplikacija. |  1. Odabrati karticu "Promotion"  <br> 2. Kliknuti gumb "Send Emails" <br> 3. Aplikacija otvara Message Box sa porukom "Please fill in all fileds!" | Visoka| Visoki| 

### Zaključak

S obzirom na zadane kriterije, naša aplikacija GlamOffice pala je na testiranju. Kriterij vezan uz dozvoljenih 40% palih testova se prošao jer je ukupni postotak palih testova 18.5%, tj. od ukupno 151 testa, njih 28 je palo. Međutim, u palim testovima njih 14 je visokog stupnja prioriteta i rizika, a prema kriteriju bi se takvi trebali riješiti prije puštanja aplikacije, tako da je aplikacija po tom kriteriju pala. Također se nije zadovoljio kriterij prolaska svih testova, stoga se i u tom pogledu aplikacija treba doraditi. Provelo se opsežno i temeljito testiranje te se naposljetku zaključilo da prepoznate greške neće iziskivati previše promjena u aplikaciji.

# 2. Testiranje prihvatljivosti 
# 3. Nefunkcionalno testiranje
## 3.1. Plan testiranja
### Uvod
### Pristup


**Koraci provedbe** <br>

Korake provedbe definirane za testiranje nefunkcionalnih zahtjeva GlamOffice programskog rješenja čine:
1. Planiranje testiranja, što podrazumijeva definiranje rasporeda nefunkcionalnog testiranja i utvrđivanje ciljeva testiranja
2. Izvršavanje testnih scenarija nefunkcionalnih zahtjeva
3. Bilježenje rezultata
4. Analiza rezultata
5. Izrada izvještaja

 **Raspored testiranja** <br>
* **Datum početka testiranja:** 11. travnja 2025. godine
* **Datum završetka testiranja:** 13. travnja 2025. godine
* **Kontrolne točke:** redoviti sastanci na dnevnoj razini, provjeravanje napisane dokumentacije i dogovori oko pisanja budućih dijelova dokumentacije
* **Rokovi:** predviđen završetak testiranja jest 13. travnja 2025. godine, no tolerira se odstupanje od maksimalno dva dana u izradi izvještaja i završetku projekta

 **Testno okruženje** <br>
* **Hardver:** laptop
* **Softver:** sustav Windows 11
* **Konfiguracija:** računalo treba biti povezano s internetom zbog pristupa podatcima sa servera

 **Alati i tehnologije** <br>

Od alata i tehnologija upotrebljavat će se 

 **Metrike** <br>
* **Gustoća grešaka:** broj palih testova
* **Pokrivenost testovima:** svaki definirani nefunkcionalni zahtjev mora imati minimalno jedan testni slučaj
* **Stopa prolaska/pada testova:** tolerirat će se do 40% palih testova

 **Izvještavanje** <br>
* **Način izvještavanja:** redoviti izvještaji na dnevnoj bazi koji se dodaju na Wiki stranicu u GitHub repozitoriju, instantno obavještavanje o identificiranim greškama i eventualnim promjenama u testiranju

 **Testni tim** <br>
* Anamarija Dominiković
* Nika Laštro
* Katarina Uremović

Sve članice tima su u ulogama developera, testnih inženjera i testnih analitičara.

 **Kriteriji uspjeha** <br>
* Bugovi niskog prioriteta mogu biti poznati, ali ne smiju utjecati na osnovne funkcionalnosti
* U trenutku puštanja programskog rješenja ne smije biti kritičnih i visokih grešaka koje se nisu riješile
* Svi testovi se moraju proći
* Prolazak nekritičnih testova mora biti preko 65%


### Testovi
 
***
* ### NFZ-01 - Izgled sučelja


| **NASLOV**                  | NFZ-01 - Izgled sučelja  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti intuitivno i moderno korisničko sučelje prilagođeno ciljnim korisnicima, utvrditi korisničko iskustvo s obzirom na razumljivost, responzivnost,  preglednost i vidljivost podataka na različitim uređajima i dimenzijama. |
| **PREDUVJETI**| Sustav ispunjava sve preduvjete za izvođenje softvera koji je instaliran na računalo. |

| **Identifikator** | NFZ-01_C01 |
| ------- | ---------- |
| **Opis** | Aplikacija će biti s korisnicima u interakciji preko grafičkog sučelja |
| **Preduvjeti** | Aplikacija je pokrenuta i korisnik je prijavljen u ulozi administratora ili zaposlenika. |
| **Testni koraci** | 1. Obaviti pregled, unos, spremanje nove rezervacije. <br> 2. Obaviti pregled statističkih podataka. <br> 3. Pregledati sve dostupne funkcionalnosti u svim modulima. |
| **Očekivani rezultat** | Svi zadatci i sve funkcionalnosti bi trebale biti dostupne i implementirane preko grafičkog sučelja aplikacije. |

| **Identifikator** | NFZ-01_C02 |
| ------- | ---------- |
| **Opis** | Aplikacija će biti jasna i razumljiva svim korisnicima bez prethodne obuke zahvaljujući jasnim ikonama i bojama te grafičkim prikazima za navigaciju |
| **Preduvjeti** | Aplikacija je pokrenuta i otvoren je početni ekran za prijavu korisnika. |
| **Testni koraci** | 1. Korisnik se prijavljuje očitavanjem QR koda kamerom ili unosom korisničkog imena i lozinke. <br> 2. Korisnik navigira aplikacijom, testira ulazak u sve module nakon pronalaska bočne trake. <br> 3. Korisnik isprobava neke od funkcionalnosti bez dodatnih uputa. |
| **Očekivani rezultat** | Svi zadatci i sve funkcionalnosti bi trebale biti jasne, razumljive i lako rješive zbog intuitivnosti i jasno upotrijebljenih ikona. |

* ### NFZ-02 - Responzivnost sučelja


| **NASLOV**                  | NFZ-02 - Responzivnost sučelja  |
|----------------------------|----------------|
| **SVRHA** | Omogućiti responzivan dizajn za optimalno prikazivanje na ekranima različitih dimenzija. |
| **PREDUVJETI**| Sustav ispunjava sve preduvjete za izvođenje softvera koji je instaliran na računalo. Korisnik je prijavljen u ulozi administratora ili regularnog zaposlenika. |

| **Identifikator** | NFZ-02_C01 |
| ------- | ---------- |
| **Opis** | Aplikacija će biti responzivna na maksimalno proširenim dimenzijama ekrana. |
| **Preduvjeti** | Aplikacija je pokrenuta i korisnik je prijavljen u ulozi administratora ili zaposlenika. |
| **Testni koraci** | 1. Obaviti pregled, unos, spremanje nove rezervacije. <br> 2. Obaviti pregled statističkih podataka. <br> 3. Pregledati sve dostupne funkcionalnosti u svim modulima. <br> 4. Obaviti korake 1-3, ali u Full-screen modeu.  |
| **Očekivani rezultat** | Svi zadatci i sve funkcionalnosti bi trebale biti jasno vidljive, elementi se ne bi smjeli preklapati i bočni panel bi trebao biti fiksne veličine na svim dimenzijama. |

| **Identifikator** | NFZ-02_C02 |
| ------- | ---------- |
| **Opis** | Aplikacija će biti responzivna na minimalno proširenim dimenzijama ekrana. |
| **Preduvjeti** | Aplikacija je pokrenuta i korisnik je prijavljen u ulozi administratora ili zaposlenika. |
| **Testni koraci** | 1. Obaviti pregled, unos, spremanje nove rezervacije. <br> 2. Obaviti pregled statističkih podataka. <br> 3. Pregledati sve dostupne funkcionalnosti u svim modulima. <br> 4. Obaviti korake 1-3, ali ručno smanjiti dimenzije i vanjske okvire aplikacije.  |
| **Očekivani rezultat** | Svi zadatci i sve funkcionalnosti bi trebale biti jasno vidljive, elementi se ne bi smjeli preklapati i bočni panel bi trebao biti fiksne veličine na svim dimenzijama. |

* ### NFZ-03 - Jednostavnost softvera za korištenje 

| **NASLOV**                  | NFZ-03 - Jednostavnost softvera za korištenje |
|----------------------------|----------------|
| **SVRHA** | Omogućiti upotrebu softvera s minimalnim brojem koraka potrebnih za izvršenje osnovnih funkcionalnosti |
| **PREDUVJETI**| Sustav ispunjava sve preduvjete za izvođenje softvera koji je instaliran na računalo. Korisnik je prijavljen u ulozi administratora ili regularnog zaposlenika. |

| **Identifikator** | NFZ-03_C01 |
| ------- | ---------- |
| **Opis** | Aplikacija će sadržavati minimalan broj koraka od trenutka prijave do završetka funkcionalnosti. |
| **Preduvjeti** | Aplikacija je pokrenuta i korisnik je prijavljen u ulozi administratora ili zaposlenika. |
| **Testni koraci** | 1. Otvoriti bočnu traku. <br> 2. Odabrati jedan od modula. <br> 3. Unijeti sve potrebne informacije za npr. novu rezervaciju tretmana, grupu tretmana ili zaposlenika i korisnika. <br> 4. Kliknuti na gub "Save".  |
| **Očekivani rezultat** | Od trenutka prijave do klika na gumb "Save" treba se odviti maksimalno 5 klikova po ekranu aplikacije. |

* ### NFZ-04 - Jednostavnost softvera za nove korisnike

| **NASLOV**                  | NFZ-04- Jednostavnost softvera za nove korisnike|
|----------------------------|----------------|
| **SVRHA** | Omogućiti što jednostavniju upotrebu softvera za nove korisnike, tako da svaki novi korisnik može svladati aplikaciju unutar 15 minuta. |
| **PREDUVJETI**| Sustav ispunjava sve preduvjete za izvođenje softvera koji je instaliran na računalo. Korisnik je prijavljen u ulozi administratora ili regularnog zaposlenika. |

| **Identifikator** | NFZ-04_C01 |
| ------- | ---------- |
| **Opis** | Aplikacija će svojom intuitivnošću korisnicima u administratorskoj ulozi biti poznata unutar 15 minuta njezina korištenja. |
| **Preduvjeti** | Aplikacija je pokrenuta i korisnik je prijavljen u ulozi administratora ili zaposlenika. |
| **Testni koraci** | 1. Otvoriti bočnu traku. <br> 2. Odabrati jedan od modula. <br> 3. Unijeti sve potrebne informacije za npr. novu rezervaciju tretmana, grupu tretmana ili zaposlenika i korisnika. <br> 4. Kliknuti na gub "Save". <br> 5. Isprobati jednu administratorsku funkcionalnost, npr. unos novog zaposlenika. <br> 6. Isprobati slanje promotivnih e-mailova. 7. Isprobati prikaz statističkih podataka.  |
| **Očekivani rezultat** | Korisnik u administratorskoj ulozi treba proći sve funkcionalnosti unutar 15 minuta bez uputa. |

| **Identifikator** | NFZ-04_C02 |
| ------- | ---------- |
| **Opis** | Aplikacija će svojom intuitivnošću korisnicima u ulozi regularnog korisnika biti poznata unutar 10 minuta njezina korištenja. |
| **Preduvjeti** | Aplikacija je pokrenuta i korisnik je prijavljen u ulozi administratora ili zaposlenika. |
| **Testni koraci** | 1. Otvoriti bočnu traku. <br> 2. Odabrati jedan od modula. <br> 3. Unijeti sve potrebne informacije za npr. novu rezervaciju. <br> 4. Kliknuti na gub "Save". <br> 5. Isprobati slanje promotivnih e-mailova. 6. Isprobati prikaz statističkih podataka.  |
| **Očekivani rezultat** | Korisnik u ulozi regularnog korisnika treba proći sve funkcionalnosti unutar 10 minuta bez uputa. |

* ### NFZ-05 - Dostupnost korisničkog priručnika

| **NASLOV**                  | NFZ-05- Dostupnost korisničkog priručnika|
|----------------------------|----------------|
| **SVRHA** | Omogućiti što jednostavniju upotrebu softvera za nove korisnike uz pomoć korisničkog priručnika pritiskom na tipku F1. |
| **PREDUVJETI**| Sustav ispunjava sve preduvjete za izvođenje softvera koji je instaliran na računalo. Korisnik je prijavljen u ulozi administratora ili regularnog zaposlenika. |

| **Identifikator** | NFZ-05_C01 |
| ------- | ---------- |
| **Opis** | Aplikacija će imati implementiran priručnik pritiskom na tipku F1. |
| **Preduvjeti** | Aplikacija je pokrenuta i korisnik je prijavljen u ulozi administratora ili zaposlenika. |
| **Testni koraci** | 1. Kliknuti na tipku F1. |
| **Očekivani rezultat** | Aplikacija treba otvoriti PDF dokument u zadanom PDF pregledniku s uputama za korištenje. |


## 3.2. Izvještaj o provedenom testiranju
### Uvod
### Rezultati testiranja

* ### NFZ-01 - Izgled sučelja

***

| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| NFZ-01_C01 | Aplikacija će biti s korisnicima u interakciji preko grafičkog sučelja. | Anamarija Dominiković | Prošao |
| NFZ-01_C02 | Aplikacija će biti jasna i razumljiva svim korisnicima bez prethodne obuke zahvaljujući jasnim ikonama i bojama te grafičkim prikazima za navigaciju. | Anamarija Dominiković | Prošao |

* ### NFZ-02 - Responzivnost sučelja

***

| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| NFZ-02_C01 | Aplikacija će biti responzivna na maksimalno proširenim dimenzijama ekrana.  | Anamarija Dominiković | Prošao |
| NFZ-02_C02 | Aplikacija će biti responzivna na minimalno proširenim dimenzijama ekrana. | Anamarija Dominiković | Prošao |

* ### NFZ-03 - Jednostavnost softvera za korištenje

***

| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| NFZ-03_C01 | Aplikacija će sadržavati minimalan broj koraka od trenutka prijave do završetka funkcionalnosti.  | Anamarija Dominiković | Prošao |

* ### NFZ-04 - Jednostavnost softvera za nove korisnike

***

| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| NFZ-04_C01 | Aplikacija će svojom intuitivnošću korisnicima u administratorskoj ulozi biti poznata unutar 15 minuta njezina korištenja.  | Anamarija Dominiković | Prošao |
| NFZ-04_C02 | Aplikacija će svojom intuitivnošću korisnicima u ulozi regularnog korisnika biti poznata unutar 10 minuta njezina korištenja.| Anamarija Dominiković | Prošao |

* ### NFZ05 - Dostupnost korisničkog priručnika

***

| Identifikator | Opis | Testirala | Status |
| ----- | ---- | ----- | ------ |
| NFZ-05_C01 | Aplikacija će imati implementiran priručnik s uputama za korištenje pritiskom na tipku F1.  | Anamarija Dominiković | Pao|

### Pronađeni nedostatci

| **ID** | **ID testnog slučaja** | **Opis** | **Koraci za reprodukciju** | **Ozbiljnost** | **Prioritet** |
|--- | --- | --- | --- | --- | --- |
| #1 | NFZ-05_C01| Aplikacija bi trebala sadržavati implementirani priručnik s uputama za korištenje aplikacije pritiskom na tipku F1. | 1. Prijaviti se u aplikaciju u administratorskoj ulozi ili ulozi regularnog korisnika. <br> 2. Pritisnuti tipku F1. <br> 3. Aplikacija bi trebala imati implementiran priručnik koji se otvara u PDF formatu u zadanom pregledniku. | Srednja | Srednji |

### Zaključak
# 4. Analiza programskog kôda 
## 4.1. Izračun metrika programskog koda

**Indeks održavljivosti**

Prema priloženim fotografijama vidljivo je da je kod lako održiv jer sve metode imaju jako visok Maintability index, a dosežu čak i 100. Metode s najnižim indeksom su UpdateEmployeeAsync(Employee):Task sa indeksom 57 u Data Access Layeru i RedeemGiftCardAsync(string) : Task<bool> sa indeksom 60 u Data Access Layeru.

**Ciklomatska složenost**

Nijedan dio koda prema analiziranom ne izlazi iz referentnih vrijednosti, za većinu funkcija je Cyclomatic Complexity 1, 2 ili 3, dok metoda GetEmployeesByKeyPhraseAsync(string):Task<Employee> ima najviši iznos ciklomatske složenosti, to jest 7. Međutim, nijedna funkcija ne prelazi razinu kompleksnosti 10 za jednostavan i lako razumljiv kod. 

**Dubina nasljeđivanja**

Prema priloženim fotografijama vidljivo je da dubina nasljeđivanja, odnosno Depth Inheritance navedenih funkcionalnosti ne prelazi interval optimalne dubine nasljeđivanja.

**Povezanost klasa**

Većina metoda je unutar intervala niske razine povezanosti (Class Coupling iznosi od 0 do 5), no u određenim slojevima ima odstupanja koja ukazuju na preporučeno i obvezno popravljanje programskog koda. U BusinessLogicLayeru metode `RecoverGiftCardAsync(int, decimal) : Task` ima vrijednost povezanosti 8, metoda `GenerateGiftCardInPdf(GiftCard):Task` ima vrijednost 6, `OpenReceiptPdfAsync(GiftCard, byte []) : Task` ima vrijednost 10. U Data Access Layeru metode `GetEmployeesByUsernameAsync(string):Task<Employee>` i `GetEmployeesByUsernameAndPasswordAsync(string, string):Task<Employee>` imaju vrijednost 7, metode `GetAllEmployeesAsync():Task<IEnumerable<EmployeeDTO>>`, `GetEmployeesByNameAsync(string):Task<IEnumerable<EmployeeDTO>>, GetEmployeesByLastNameAsync(string):Task<IEnumerable<EmployeeDTO>>, GetEmployeesByKeyPhraseAsync(string):Task<IEnumerable<EmployeeDTO>>, GetEmployeesByWorkPositionAsync(string):Task<IEnumerable<EmployeeDTO>>, GetEmployeesByRoleAsync(string):Task<IEnumerable<EmployeeDTO>>` imaju vrijednost 17. Nadalje, metoda `UpdateEmployeeAsync(Employee):Task` ima vrijednost 9, metode `GetGiftCardsByPromoCodeAsync(string) : Task<IEnumerable<GiftCard>> UpdateGiftCardAsync(GiftCard):Task` imaju vrijednost 11, metode `RedeemGiftCardAsync(string):Task<bool>` ima vrijednost 12, metode `GetAllGiftCardsAsync():Task<IEnumerable<GiftCard>> i GetOneGiftCardByPromoCodeAsync(string):Task<GiftCard>` ima 8, metoda D`eleteGiftCardAsync(int):Task `ima vrijednost 9, metoda `GetByIdAsync(int):Task<Reservation>` vrijednost 13, metode `UpdateReservationAsync(Reservation):Task` i `GetAllReservationsAsync():Task<IEnumerable<Reservation>>` imaju vrijednost 8, dok metoda `GetLastResevationAsync():Task<Reservation>` ima vrijednost Class Coupling 10. S obzirom na postavljene intervale i preporuke, sve metode čije su vrijednosti povezanosti klasa iznad 10 bi se definitivno trebale smanjiti i popraviti, dok se za metode čije su vrijednosti od 5 do 10 popravljanje preporučuje.



**Broj linija izvornog koda i broj linija izvršnog koda**

Broj linija izvornog koda kod većine metoda ne prelazi gornju granicu prihvatljivosti od 25 linija; većina ih se kreće u granicama od 5 do 15 linija, s ponekim odstupanjem do 25 linija koda. Jedina metoda koja u izvornom kodu prelazi broj linija s 29 jest metoda u DataAccessLayeru `GetEmployeesByKeyPhraseAsync(string):Task<IEnumerable<EmployeeDTO>>`. 

Kod prezentacijskog sloja određene metode unutar User Controla prelaze zadane metrike i intervale, no to su metode u kojima se odvija dodavanje, uređivanje, pretraživanje, filtriranje i sortiranje, te je za njih potrebno provesti dodatne evaluacije prije nego se promjene spreme u bazu podataka (npr. format unosa, dopušteni prazni unosi i sl.). To su metode: `btnAddNewGiftCard_Click(object, RoutedEventArgs) : void` s 55 linija,  `btnAddNewEmployee_Click(object, RoutedEventArgs) : void` - 88 linija, `btnSaveChanges_Click(object, RoutedEventArgs) : void` 40 linija (uređivanje detalja zaposlenika), `btnsaveChanges_Click(object, RoutedEventArgs) : void` - 39 linija (uređivanje detalja darovne kartice), `SearchEmployeesAsync() : Task` - 63 linije, `LoadRolesAndPositions() : void` - 29 linija, `GeneratePDFWithQRCode() : string` - 47 linija.



**Zaključak**

U DataAccessLayeru određene klase i metode zahtijevaju refaktoriranje jer imaju veliku povezanost klasa u navedenim metodama zbog višestruke povezanosti raznih entiteta i ovisnosti o Entity Frameworku, što bi se moglo riješiti izdvajanjem mapiranja entiteta i pojednostavljivanjem upita jer se većinom radi o takvim situacijama gdje je povezanost klasa velika. Ostale metrike su relativno zadovoljavajuće i s minimalnim korekcijama.

## 4.2. Automatizirana recenzija programskog koda

Slike zaslona za funkcionalnosti F02, F04, F08

***

Rezultati za Data Access Layer


# Politika zasebnosti — Motion recorder

*Zadnja posodobitev: 11. december 2026*

Motion recorder je testna aplikacija za razvoj samodejnega štetja golf udarcev. Ta stran pojasni, katere podatke aplikacija zbira, zakaj, in kako jih lahko dobiš izbrisane.

## Kdo je odgovoren za podatke

Nace Bertoncelj  
Kontakt: nace.bertoncelj@gmail.com

## Katere podatke zbiramo

Podatke zbiramo samo med snemanjem, ki ga sam začneš z gumbom ZAČNI SNEMANJE in končaš z USTAVI SNEMANJE.

| Podatek | Kaj točno | Zakaj |
| --- | --- | --- |
| Natančna lokacija | GPS položaj, hitrost in smer med rundo | Ugotoviti, kje na igrišču si bil, in iz tega razločiti udarce od hoje |
| Zvok | Zvok z mikrofona med rundo (tudi skozi žep ali torbo) | Prepoznati zvok udarca žogice |
| Gibanje | Pospeškomer, žiroskop, kompas in usmerjenost telefona | Prepoznati zamah in korake |
| Igrišče | Igrišče, ki ga izbereš pred snemanjem | Povezati posnetek z igriščem |
| Roka | Ali igraš kot levičar ali desničar | Pravilno razložiti gibanje med udarcem |
| Mesto telefona | Kje je bil telefon med snemanjem (žep, torba ...), kot odgovoriš pred snemanjem in po njem | Razumeti, kako mesto telefona vpliva na posnetek |
| Ime | Ime, ki ga vpišeš ob prvem zagonu | Da vemo, čigav je posnetek |
| Anonimni ID | Naključen ID, ki ga ustvari Firebase Authentication | Da lahko telefon naloži posnetke v svojo mapo |
| Podatki o napravi | Model telefona, verzija iOS in verzija aplikacije | Razumeti razlike med telefoni |

Ne zbiramo e-pošte, telefonske številke, stikov, fotografij ali drugih podatkov. Ne uporabljamo oglaševalskih ID-jev in te ne spremljamo med drugimi aplikacijami ali spletnimi stranmi.

## Kako uporabljamo podatke

Podatke uporabljamo izključno za razvoj in testiranje algoritma, ki samodejno šteje golf udarce. Posnetkov ne prodajamo, ne delimo z oglaševalci in jih ne uporabljamo za trženje.

## Kam se podatki shranijo

Po koncu snemanja se posnetek samodejno naloži v shrambo Google Firebase (Cloud Storage in Firestore), ki jo upravljamo mi. Do posnetkov imamo dostop samo mi. Drugi uporabniki aplikacije do njih ne morejo. Google deluje kot naš obdelovalec podatkov.

Posnetki ostanejo tudi na tvojem telefonu, dokler ne odstraniš aplikacije.

## Kako dolgo hranimo podatke

Posnetke hranimo, dokler traja razvoj in testiranje aplikacije, najdlje 24 mesecev po zadnjem posnetku. Nato jih izbrišemo ali nepovratno anonimiziramo.

## Tvoje pravice

Kadar koli lahko zahtevaš vpogled, popravek ali izbris svojih podatkov, ali umik soglasja. Piši na nace.bertoncelj@gmail.com in navedi ime, ki si ga vpisal v aplikacijo, in datum posnetkov. Izbris opravimo v 30 dneh. Pravico do pritožbe imaš tudi pri Informacijskem pooblaščencu Republike Slovenije (www.ip-rs.si).

Soglasje za lokacijo, mikrofon in gibanje lahko kadar koli umakneš v Nastavitve → Motion recorder. Aplikacija brez njih ne more snemati.

## Otroci

Aplikacija ni namenjena otrokom, mlajšim od 16 let.

## Spremembe

Če politiko spremenimo, to objavimo na tej strani z novim datumom.

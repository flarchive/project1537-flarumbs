# Rječnik i stil prijevoda

Ovaj dokument opisuje kako paket prevodi Flarum, da novi prijevodi zvuče isto kao postojeći. Paket je nastao za MEDRESA.NET, edukativnu platformu srednjoškolskih ustanova Islamske zajednice u Bosni i Hercegovini, i ovaj dokument je obavezujući za svaki prijevod u njemu, bez obzira na to ko ga piše: čovjek ili AI alat. Kad dodajete ili ispravljate prijevod, držite se termina ispod. Ako vam neki termin ne odgovara, otvorite [Issue](https://github.com/project1537/flarumbs/issues) i predložite izmjenu za cijeli paket. Ne mijenjajte ga samo u jednoj datoteci.

Termini iz kolone „Ne koristiti“, kao i pravila o „vi/vaš“ i tri tačke, provjeravaju se automatski: provjera na svakom pull requestu prikazuje upozorenje na liniji gdje se pojave. Izuzetak su „post“ i „tag“, jer se te riječi javljaju i u varijablama i tehničkim nazivima, te „rasporediti“, koje je ispravno u značenju „arrange“ („rasporedite kolone“), a pogrešno samo kao prijevod za „assign“. Njih treba paziti ručno.

## Osnovni termini

| Engleski | Bosanski | Ne koristiti |
| --- | --- | --- |
| forum (naziv sajta) | platforma, edukativna platforma | |
| discussion | tema | diskusija |
| post | objava | post |
| reply | odgovor | |
| tag | oznaka | tag |
| user | korisnik | |
| account | korisnički račun, račun | nalog |
| member | član | |
| nickname, display name | prikazano ime | nadimak |
| username | korisničko ime | |
| avatar | profilna slika | |
| sign up | registracija, registrirati se | registrovati, registrujte |
| log in | prijava, prijaviti se | login |
| log out | odjava, odjaviti se | |
| password | šifra | lozinka |
| flag (a post) | prijava, prijaviti objavu | |
| suspend | blokirati, blokada | suspendovati, suspendujte, suspenzija |
| approve | odobriti | |
| hide | sakriti | |
| delete | obrisati, obrisan | izbrisati, izbrisan |
| edit | urediti | |
| save | sačuvati | spremiti |
| cancel (zatvara prozor bez radnje) | Odustani | |
| cancel (prekida proces, pretplatu ili zahtjev) | Otkaži | |
| settings | postavke | |
| menu | meni | izbornik |
| optional | neobavezno | opcionalno |
| permission | dozvola | ovlaštenje (pridjev „ovlašten“ je u redu) |
| notification | obavještenje | notifikacija, obavijest (imenica; glagol „obavijestiti“ je ispravan) |
| email | e-mail | e-pošta, mejl |
| file | datoteka | fajl |
| upload | učitati, učitavanje | otpremiti, otpremanje |
| encrypt | šifrovati, šifrovanje | šifrirati |
| generate | generisati, generisanje | generirati |
| link | link | poveznica |
| browser | preglednik | |
| search | pretraga, pretražiti | |
| week | sedmica | tjedan |
| extension | ekstenzija | |
| private message | privatna poruka | |
| private discussion (Byobu) | privatna tema | |
| audit log | dnevnik aktivnosti | |
| badge (fof/badges) | značka | |
| assign | dodijeliti | rasporediti |
| revoke | opozvati | |
| holder (značke) | nosilac | nositelj |
| trigger (značke) | uvjet dodjele | |
| threshold | prag | |
| score (spam) | ocjena | |
| allowlist | lista dozvoljenih | |
| chunk | blok | |
| rarity | rijetkost | |
| earned | zasluženo, osvojeno | |
| typing | kucanje | |
| spam, spammer | spam, spamer | |
| AI (provjera, model) | AI, AI provjera (ženski rod: „AI je procijenila“) | |
| scheduler | planer zadataka | |
| developer token | token za programere | |
| course (Syllabus) | kurs | |
| lesson (Syllabus) | lekcija | |
| student (Syllabus) | polaznik | |
| certificate (Syllabus) | certifikat | |
| skill (Syllabus) | vještina | |
| page (fof/pages) | stranica | |

Paket je pisan za obrazovne platforme, pa na nekim mjestima, uglavnom u e-mailovima i porukama jezgre, kaže „edukativna platforma“. To je namjerno i tako ostaje. Na ostalim mjestima stoji „platforma“.

Kad engleski kaže „forum“ u smislu softvera ili kategorije sajtova (npr. „drugi forumi koji koriste StopForumSpam“), prevodi se kao „forum“.

## Stil

- **Bosanska leksika**: bez kroatizama i srbizama (*dodijeliti*, ne *rasporediti*; *nosilac*, ne *nositelj*).
- **Veliko slovo**: prema bosanskom pravopisu, ne engleski Title Case („Postavke profila“, ne „Postavke Profila“).
- **Bez kalkova**: prevodi se značenje, ne riječ po riječ. Duga engleska rečenica smije postati dvije bosanske.
- **Ijekavica**: mjesec, vrijeme, obavještenje, promijeniti.
- **Navodnici**: „ovako“. Ravne navodnike `"` koristite samo u kodu i primjerima unosa.
- **Crtica**: za umetnute dijelove rečenice koristite crticu s razmacima ( – ), ne minus.
- **Obraćanje korisniku**: u drugom licu množine, bez glagola u rodu („Jeste li sigurni…“, „Prijavite se…“).
- **Vi, vaš**: u sučelju malim slovom („vaš korisnički račun“), u e-mailovima velikim („Vaš korisnički račun“), a na početku rečenice uvijek velikim. E-mailovi su poruke u imenskom prostoru `<ekstenzija>.email.*`.
- **Tri tačke**: znak „…“, ne tri odvojene tačke („Učitavanje…“).
- **Glagoli stranog porijekla**: oba oblika (*-irati* i *-ovati/-isati*) su u bosanskom standardu, ali paket za svaki glagol koristi samo jedan. Pogledajte tabelu iznad; za glagol kojeg nema u tabeli uzmite oblik koji se već koristi u paketu.
- **Bez roda za osobu iz varijable**: Flarum ne zna spol korisnika, pa ne pišite „{username} je poslao“. Napišite rečenicu drugačije, npr. „Nova poruka od korisnika {username}“. Opšti muški rod uz imenicu je ispravan („korisnik je učitao“, „administrator je potvrdio“).
- **Dugmad i naslovi**: kratko, glagol u imperativu za dugmad („Sačuvaj promjene“, „Obriši“), imenica za naslove i dozvole („Brisanje objava“).

## Tehnička pravila

Ova pravila provjerava automatska provjera. Kršenje je greška i pull request ne može proći:

- **Varijable** u vitičastim zagradama (`{username}`, `{count}`) i **oznake** (`<a>`, `<strong>`) moraju ostati iste kao u engleskom. Smiju promijeniti mjesto u rečenici.
- **Množina** u bosanskom ima tri oblika: `one` (1, 21, 31…), `few` (2–4, 22–24…) i `other` (ostalo). Primjer:
  `{count, plural, one {# objava} few {# objave} other {# objava}}`.
  Grana `other` je obavezna.
- **Reference** oblika `=> core.ref.save_changes` moraju voditi na ključ koji postoji.
- **Ključevi** se ne smiju ponavljati unutar iste datoteke.

## Postupak prevođenja

1. Uzmite izvorni `en.yml` ekstenzije, onu verziju koja radi na platformi.
2. Za svaki pojam pogledajte tabelu iznad. Ako ga nema, pogledajte kako ga paket već prevodi (`grep` po `locale/`).
3. Ako ga nema ni u paketu, prevedite ga po analogiji s postojećom leksikom, koristite ga dosljedno i dopišite ga u tabelu u istom pull requestu.
4. Ključevi, njihov redoslijed i struktura ostaju kao u izvorniku. Prevodi se samo vrijednost.
5. Prije objave pokrenite `python .github/scripts/check-locale.py`. Mora završiti sa 0 grešaka i 0 upozorenja.
6. Na serveru nakon ažuriranja: `php flarum cache:clear`, zatim pregled platforme i administracije u svijetloj i tamnoj temi.

MEDRESA.NET nema staging server, pa se svaka izmjena prvi put vidi na produkciji. Zato provjera iz tačke 5 nije opcionalna.

AI alat koji prevodi ne staje zbog pojedinačnog novog pojma: prevodi ga po tački 3. Pita samo kada je nejasno značenje izvornog teksta ili kada bi prijevod tražio promjenu ključeva.

## Kada ekstenzija doda ili promijeni poruke

Svakog ponedjeljka automatska provjera poredi sve prijevode s najnovijim izdanjem svake ekstenzije. Ako nešto nedostaje ili se engleski tekst promijenio, otvara ili ažurira Issue „Translations to update“ s tačnim spiskom.

- Poruke koje nedostaju, zastarjeli ključevi i pogrešne varijable nestaju sa spiska čim se datoteka ispravi.
- Ekstenzije se porede s posljednjim stabilnim izdanjem. Jezgra i `flarum/*` ekstenzije porede se s izdanjem 2.1 koje platforma koristi, i kada je beta. Kada platforma pređe na sljedeću verziju, promijenite `FLARUM_MINOR` u `.github/scripts/sync-upstream.py`.
- Poruke čiji se engleski tekst promijenio ostaju na spisku dok se nova verzija ne prihvati. Nakon ispravke prijevoda pokrenite workflow **Check upstream translations** (*Actions → Check upstream translations → Run workflow*) i u polje `accept` upišite nazive datoteka, npr. `fof-upload,fof-oauth`, ili `all`.

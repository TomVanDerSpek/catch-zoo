# Pravila privatnosti aplikacije PollenUur

PollenUur je aplikacija za iPhone koju je razvio Tom van der Spek. Možete odabrati mjesto i vidjeti prognozu peludi bez otvaranja računa za PollenUur i bez dopuštanja pristupa lokaciji. Aplikacija pokriva Hrvatsku, Bosnu i Hercegovinu, Crnu Goru, Albaniju, Kosovo, Češku, Slovačku, Srbiju, Mađarsku, Sjevernu Makedoniju, Sloveniju, Maltu, europski dio Nizozemske, Belgiju, Njemačku, Austriju, njemačko, francusko i talijansko govorno područje Švicarske, Luksemburg, Lihtenštajn, Italiju, San Marino, Vatikan, Andoru, europski dio Francuske s Korzikom i Monako.

Dnevnik ostaje na vašem iPhoneu. Možete izraditi vlastitu kopiju. Aplikacija i widget preuzimaju regionalne datoteke s podacima o peludi i kvaliteti zraka s usluge Cloudflare Pages. Za vremensku prognozu aplikacija na iPhoneu šalje usluzi Apple Weather zaokružene koordinate mjesta, područja ili točke na karti.

Osnovne su značajke besplatne. Ako odaberete **PollenUur Plus**, pretplatom upravlja App Store. Vaš iPhone uspoređuje termine za vaše rutine.

## Što ostaje na vašem iPhoneu?

**Dnevnik.** Ako koristite dnevnik, aplikacija sprema datume, vremena pojave simptoma, ocjene, simptome i bilješke koje unesete. Ovi zdravstveni podaci čuvaju se u zasebnoj datoteci koju štiti sustav iOS i koja je izuzeta iz sigurnosnih kopija. PollenUur ne dijeli vaš dnevnik s autorom aplikacije, widgetom ni pružateljima vremenskih i peludnih prognoza. Zapisi ostaju na iPhoneu dok ih ne izbrišete ili dok ne izbrišete aplikaciju. Autor ih nakon toga ne može vratiti. Ako uključite tu opciju, uz dnevnu se ocjenu spremaju i tada dostupne satne prognoze za pojedine vrste peludi i sati na koje se odnose. Dnevnik uz prognozu ne bilježi vašu lokaciju.

**Izvoz i obnova.** Sami odabirete razdoblje i mjesto spremanja nešifrirane kopije u formatu JSON. Da bi ostala na uređaju, odaberite **Na mojem iPhoneu**. Druge usluge za pohranu datoteka mogu kopiju spremiti na internet. Čuvajte je na sigurnom i zasebno je izbrišite kad vam više ne treba. Za obnovu zapisa aplikacija na iPhoneu čita datoteku koju odaberete. Nakon vaše potvrde dodaje samo dane koji nedostaju.

**Postavke.** Aplikacija pamti zadano mjesto, omiljena mjesta, vaše oznake, vrste peludi i postavke obavijesti. Za planer sprema vremenski raspon i trajanje, bez odabranog dana. Radi ograničavanja ponovljenih upozorenja bilježi je li posljednja razina dosegla vaš prag i kada je poslano upozorenje. Postavke ostaju spremljene dok ih ne promijenite ili ne izbrišete aplikaciju. Ovisno o postavkama sustava iOS, mogu biti uključene u sigurnosne kopije.

**Rutine u Plusu.** iPhone sprema naziv aktivnosti, dane u tjednu, vremenski raspon, trajanje, odabrana mjesta i njihove koordinate te postavke za oborine. Aplikacija čuva rutine u zasebnoj datoteci zaštićenoj sustavom iOS i izuzetoj iz sigurnosnih kopija. Na iPhoneu ostaju dok ih ne izbrišete ili potpuno ne izbrišete aplikaciju. Obnova pretplate na drugom uređaju ne prenosi vaše rutine. Widget i Apple Watch ih ne primaju.

**Plan šetnje.** Kad spremite šetnju, aplikacija bilježi odabrano mjesto i njegove koordinate, datum, vrijeme, trajanje i odabrane vrste peludi. Datoteka je zaštićena sustavom iOS i izuzeta iz sigurnosnih kopija. Možete spremiti jednu šetnju, zamijeniti je ili izbrisati. Aplikacija briše plan kad započnete šetnju ili pri prvoj provjeri nakon zakazanog vremena završetka. Plan ne možete spremiti za područje koje aplikacija automatski prati. iPhone uspoređuje peludno opterećenje na dva mjesta lokalno, pomoću regionalnih datoteka. Upareni Apple Watch prima sažetak opisan u nastavku.

**Zadnja šetnja.** Kako biste mogli ocijeniti zadnju šetnju, aplikacija privremeno sprema vrijeme početka i završetka u zasebnu zaštićenu datoteku izuzetu iz sigurnosnih kopija. Šetnju možete ocijeniti u roku od 24 sata od završetka. Tek ako odlučite zabilježiti simptome, aplikacija dodaje bilješku u dnevnik za dan polaska. Bilješka ne sadrži lokaciju. Ostaje u dnevniku dok je ne uredite, ne izbrišete zapis ili ne izbrišete aplikaciju. Izvoz dnevnika koji uključuje dan šetnje sadrži i tu bilješku.

**Widget i prognoza.** Aplikacija i widget na iPhoneu dijele zadano mjesto, odabrane vrste peludi, zadnju prognozu peludi i regionalne datoteke s podacima o peludi i kvaliteti zraka. Te su datoteke izuzete iz sigurnosnih kopija. Novi podaci zamjenjuju prethodne. Ako se veza prekine, aplikacija može koristiti zadnju lokalno spremljenu prognozu peludi do 24 sata od preuzimanja. Sam widget traži samo datoteku za područje zadanog mjesta.

## Kako rade pretraživanje mjesta, prognoza peludi i vremenska prognoza?

**Odabir mjesta.** Pri prvom otvaranju možete odabrati **Upotrijebi moju trenutačnu lokaciju** ili **Odaberi mjesto stanovanja**. PollenUur pamti vaš odabir na iPhoneu. Regija postavljena na iPhoneu određuje prve prijedloge i, ako odmah uključite praćenje lokacije, zadano mjesto.

Za Hrvatsku je zadano mjesto Zagreb, za Bosnu i Hercegovinu Sarajevo, za Crnu Goru Podgorica, za Albaniju Tiranë, za Kosovo Prishtinë, za Češku Praha, za Slovačku Bratislava, za Mađarsku Budapest, za Sjevernu Makedoniju Скопје, za Srbiju Beograd, za Sloveniju Ljubljana, za Maltu Valletta, za Belgiju Antwerpen, za Njemačku Berlin, za Austriju Wien, za Švicarsku Zürich, za Luksemburg Luxembourg, za Lihtenštajn Vaduz, za Italiju Roma, za Francusku Paris, za Monako Monaco, za Andoru Andorra la Vella, za San Marino istoimeni grad, za Vatikan Città del Vaticano, a za ostale regije Utrecht. Na njemačkom je za Italiju zadano mjesto Bozen. Na talijanskom je za Švicarsku zadano mjesto Lugano. Na francuskom su za Belgiju i Švicarsku zadana mjesta Bruxelles i Genève.

**Pretraživanje mjesta.** Nakon unosa dvaju slova iPhone pretražuje lokalne popise gradova, sela, zaselaka i četvrti dok pišete. Za PollenUur smo prilagodili popise iz baze [GeoNames](https://www.geonames.org/export/) pod licencom [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Obuhvaćaju gore navedene zemlje i područja. U Hrvatskoj su uključene sve županije i Grad Zagreb. Na Malti pretraživanje pokriva svih 68 općina u šest okruga, uključujući otoke Gozo i Comino. Podjela 212 slovenskih općina na 12 statističkih regija temelji se na podacima [Statističkog ureda Republike Slovenije (SURS)](https://www.stat.si/obcine/sl/).

Uz svaki rezultat prikazuje se oznaka zemlje. Iza naziva mjesta možete upisati HR, BA, ME, AL, XK, SK, RS, HU, MK, CZ, SI, MT, NL, BE, DE, AT, CH, LU, LI, IT, FR, MC, AD, SM ili VA. Oznaka BE pokriva cijelu Belgiju. CH obuhvaća općine njemačkog, francuskog i talijanskog govornog područja. FR pokriva europski dio Francuske s Korzikom. IT uključuje Južni Tirol, koji ima vlastitu kartu i kalendar. Vaš upit ostaje na iPhoneu. Pretraživanje radi bez interneta, čak i kad ga otvorite s karte. Kad odaberete mjesto, aplikacija može dohvatiti vremensku prognozu za njega. Pregled točke na karti ne mijenja zadano mjesto.

**Pelud i kvaliteta zraka.** Aplikacija i widget preuzimaju regionalne datoteke s usluge Cloudflare Pages putem HTTPS-a. Neka područja dijele datoteke.

- Za sva mjesta u Sjevernoj Makedoniji i za kartu cijele zemlje dovoljna je jedna datoteka `/v18/mk.bin`.
- Za sva mjesta u Mađarskoj i za kartu cijele zemlje dovoljna je jedna datoteka `/v17/hu.bin`.
- Za sva mjesta u Srbiji i za kartu cijele zemlje dovoljna je jedna datoteka `/v16/rs.bin`.
- Za sva mjesta u Slovačkoj i za kartu cijele zemlje dovoljna je jedna datoteka `/v15/sk.bin`.
- Za sva mjesta na Kosovu i za kartu cijele zemlje dovoljna je jedna datoteka `/v14/xk.bin`.
- Za sva mjesta u Albaniji i za kartu cijele zemlje dovoljna je jedna datoteka `/v13/al.bin`.
- Za sva mjesta u Crnoj Gori i za kartu cijele zemlje dovoljna je jedna datoteka `/v12/me.bin`.
- Za sva mjesta u Bosni i Hercegovini i za kartu cijele zemlje dovoljna je jedna datoteka `/v11/ba.bin`.
- **Hrvatska** koristi `/v10/hr-w.bin` za zapadni dio i `/v10/hr-e.bin` za istočni dio. U prvoj su datoteci, primjerice, Zagreb, Rijeka, Pula i Split, a u drugoj Osijek, Ilok i Dubrovnik. Za jedno mjesto dovoljna je jedna datoteka, za kartu Hrvatske preuzimaju se obje.
- **Češka** koristi `/v9/cz.bin`, a **Slovenija** `/v8/si.bin`.
- **Malta, Gozo i Comino** dijele `/v7/it-sw.bin` s jugozapadnom Italijom, uključujući Siciliju.
- Nizozemska, Flandrija i Bruxelles dijele `/v2/low-countries.bin`. Njemačko govorno područje Belgije, Luksemburg i jugozapadna Njemačka dijele `/v3/de-sw.bin`.
- Njemačka ima četiri datoteke u `/v3/`, po jednu za sjeverozapad, sjeveroistok, jugozapad i jugoistok. Za jedno mjesto dovoljna je jedna datoteka od oko 2,5 MB. Usporedba mjesta može zahtijevati drugu datoteku. Karta Njemačke koristi sve četiri.
- Austrija koristi `/v4/at.bin`. Lihtenštajn i njemačko, francusko i talijansko govorno područje Švicarske dijele `/v4/ch-de.bin`.
- Za jedno mjesto u Francuskoj dovoljna je jedna datoteka u `/v6/`. Karta europskog dijela Francuske s Korzikom koristi svih osam datoteka. Valonija izvan njemačkog govornog područja dijeli `/v6/fr-n.bin` sa sjevernom Francuskom. Monako dijeli `/v6/fr-se.bin` s jugoistočnom Francuskom i Korzikom. Andora dijeli `/v6/fr-sw.bin` s jugozapadnom Francuskom.
- Južni Tirol koristi `/v5/it-bz.bin`. Ostatak Italije koristi jednu od šest datoteka u `/v7/` po mjestu i svih šest za kartu. San Marino dijeli `/v7/it-ne.bin` sa sjeveroistočnom Italijom, a Vatikan `/v7/it-c.bin` sa središnjom Italijom.

Cloudflare iz naziva datoteke može zaključiti koje područje pokriva. Ako nekoliko područja dijeli datoteku, naziv ne otkriva koje ste od njih odabrali. Datoteke sadrže obrađene satne podatke iz skupa [Copernicus CAMS ENSEMBLE](https://doi.org/10.24381/a4005cee) pod licencom [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Vaš iPhone lokalno odabire točku mreže modela i primjenjuje odabir vrsta peludi. Zahtjev za datoteku ne sadrži traženi pojam, koordinate, odabrano mjesto ni odabir peludi. Plus koristi iste datoteke. Za mjesta u različitim područjima možda će trebati više preuzimanja. U zahtjevu se ne šalju naziv ni raspored rutine.

**Cloudflare.** Za isporuku datoteke Cloudflare prima vašu IP adresu i traženu web-adresu. Za rad i zaštitu usluge može obraditi i tehničke podatke o vezi. PollenUur tim preuzimanjima ne dodaje kolačiće ni analitičke alate. Pročitajte [pravila privatnosti usluge Cloudflare](https://www.cloudflare.com/privacypolicy/). Brisanje aplikacije ne uklanja eventualne zapise koje čuva Cloudflare.

**Apple Weather.** Aplikacija na iPhoneu putem sustava WeatherKit traži temperaturu, vjerojatnost oborina, vremenske uvjete, vjetar i UV indeks. Apple prima zaokružene koordinate. Zahtjevi ne sadrže dnevnik, odabrane vrste peludi ni vaše osobne oznake. PollenUur vremenske podatke privremeno čuva u memoriji i ne zapisuje ih u datoteku na iPhoneu. [Apple objašnjava kako WeatherKit koristi podatke o lokaciji](https://developer.apple.com/weatherkit/).

- **Zadano mjesto.** Aplikacija zaokružuje koordinate mjesta na dvije decimale. Prognozu mogu osvježiti i Siri prečac ili zakazano jutarnje ažuriranje.
- **Trenutačno područje.** Kad koristite ovu značajku, iPhone zaokružuje koordinate područja na jednu decimalu.
- **Karta.** Aplikacija koristi stalnu točku blizu odabranog mjesta. Ako uključite sloj vjetra, može koristiti koordinate do 24 stalne točke po području, do 14 u Flandriji i do 16 na Malti.
- **Rutine u Plusu.** Kad pregledate ili osvježite prijedloge, aplikacija može zatražiti vremensku prognozu za odabrana mjesta. Apple Weather prima njihove koordinate zaokružene na dvije decimale. Naziv rutine, dani u tjednu, vremena, trajanje i ograničenje za oborine ostaju na iPhoneu.

Za vjetar, UV indeks i kvalitetu zraka iPhone odabire stalnu točku na karti u krugu od oko 45 km od odabranog mjesta. Ako otvorite poveznicu na vanjski izvor, na vaš posjet primjenjuju se pravila privatnosti te stranice.

## Kako aplikacija provjerava moju pretplatu na Plus?

Apple obrađuje kupnje i obnove pretplate putem trgovine App Store. U verzijama s Plusom aplikacija PollenUur pri otvaranju može putem sustava StoreKit zatražiti cijene i provjeriti imate li pristup, čak i ako nikada ništa niste kupili. Kad odaberete **Obnovi kupnje**, Apple može zatražiti da se prijavite.

Aplikacija iz podataka koje je potvrdio Apple provjerava vrstu pretplate, datum isteka i je li Apple opozvao ili zamijenio kupnju. Ako Apple odobri dodatni rok za plaćanje, aplikacija provjerava i kada on završava. PollenUur rezultat čuva u memoriji. Ne traži podatke o kartici i ne uključuje podatke o kupnji u zahtjeve za prognozu peludi ili vremena.

Kad se pretplatite, Apple izrađuje identifikator pretplatnika specifičan za vas i autora aplikacije. U izvješćima trgovine App Store autor vidi podatke o pretplati te vašu zemlju ili regiju. Apple može pružiti i podatke o kupnjama i povratima novca. PollenUur te podatke ne povezuje s dnevnikom ni rutinama.

Brisanje aplikacije ne utječe na aktivnu pretplatu ni na povijest kupnji kod Applea. Saznajte više na stranici [App Store i privatnost](https://www.apple.com/legal/privacy/data/hr/app-store/).

## Kada PollenUur koristi vašu lokaciju?

Pri prvom otvaranju PollenUur traži pristup lokaciji samo ako dodirnete **Upotrijebi moju trenutačnu lokaciju**. Uz vaše dopuštenje značajka **Prati moju lokaciju** prilagođava prognozu, planer, kartu i kalendar trenutačnom području. Zadano mjesto ostaje spremljeno. Postavku možete kasnije promijeniti u **Danas → U pokretu**. Opcija **Upozorenja u pokretu** u početku je isključena. Koristi lokaciju kako bi vas upozorila kad stignete u drugo područje. Te dvije opcije možete neovisno uključivati i isključivati.

PollenUur na iPhoneu uspoređuje lokaciju koju dostavi iOS s pojednostavljenim granicama na karti. Ne sprema vašu točnu lokaciju. Zatim koristi samo utvrđeno područje i koordinate zaokružene na 0,1 stupanj. iPhone u tom području pronalazi mjesto najbliže zaokruženim koordinatama i koristi njegov naziv za područje. Prognoza peludi dolazi iz polja mreže modela za vaše područje. Dok je aplikacija otvorena u prvom planu, usluga Apple Weather može primiti zaokružene koordinate područja. Izvan pokrivenog područja prikazuje se zadano mjesto.

Ako uključite **I u pozadini** i pristup lokaciji postavite na **Uvijek**, iOS može prijaviti značajne promjene lokacije dok je aplikacija zatvorena. Aplikacija tada može osvježiti zajedničku datoteku i na iPhoneu usporediti peludno opterećenje područja s vašim pragom. PollenUur ne bilježi rutu. Za upozorenja u pozadini može u zaštićenoj predmemoriji čuvati zadnje područje sa zaokruženim koordinatama i vremensku oznaku. Pri ponovnom pokretanju koristi to područje samo ako je spremljeno u posljednjih šest sati. Isključivanjem upozorenja u pozadini brišete tu datoteku.

## Apple Karte, Siri i obavijesti

Usluga Apple Karte daje osnovnu kartu i može obrađivati podatke o području koje gledate. iPhone lokalno izračunava sloj u boji i uspoređuje mjesta. Saznajte više na stranici [Apple Karte i privatnost](https://www.apple.com/legal/privacy/data/hr/apple-maps/).

Aplikacija sadrži pojednostavljene granice iz skupa Natural Earth. Švicarske jezične granice prilagođene su iz skupa [Sprachgebiete 2020, općine na dan 1. siječnja 2026.](https://statistik.admin.ch/de/themen/raeumliche-analysen/raeumliche-gliederungen) (© švicarski Savezni zavod za statistiku, BFS). Za Luksemburg i Lihtenštajn koriste se pojednostavljeni podaci projekta [geoBoundaries](https://www.geoboundaries.org/). Izvor za Luksemburg je INSPIRE Geoportal Luxembourg (CC0), a za Lihtenštajn © [suradnici projekta OpenStreetMap](https://www.openstreetmap.org/copyright) putem Wambachera. Prilagođenu granicu Lihtenštajna možete podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

**Srbija.** [Granicu](https://www.openstreetmap.org/relation/1741311) smo pojednostavnili prema podacima © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright) od 26. prosinca 2026. u 08:29 UTC. Nazivi i koordinate mjesta dolaze iz baze © [GeoNames](https://www.geonames.org/export/). Putem informacija o karti možete podijeliti prilagođenu granicu pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) i popis mjesta pod licencom [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Sjeverna Makedonija.** [Granicu](https://www.openstreetmap.org/relation/53293) smo pojednostavnili prema podacima © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright). Prilagođenu granicu možete podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Nazivi i koordinate mjesta dolaze iz baze © [GeoNames](https://www.geonames.org/export/) pod licencom [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Za dopunu i ispravak oznaka općina upotrijebili smo podatke organizacija EuroGeographics / Regional IM Working Group - Europe preko [geoBoundaries](https://www.geoboundaries.org/api/current/gbOpen/MKD/ADM2/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Podjela 80 općina na osam statističkih regija temelji se na podacima [Državnog zavoda za statistiku iz 2024.](https://www.stat.gov.mk/publikacii/2024/Godishnik_Regioni_2024_kor.pdf#page=13)

**Mađarska.** [Granicu](https://www.openstreetmap.org/relation/21335) smo pojednostavnili prema podacima © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright). Isti su podaci upotrijebljeni na karti Austrije za granicu s Mađarskom. Prilagođenu granicu možete podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Nazivi i koordinate mjesta dolaze iz baze © [GeoNames](https://www.geonames.org/export/) pod licencom [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Slovačka.** [Granicu](https://www.openstreetmap.org/relation/14296) smo pojednostavnili prema podacima © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright). Granica s Austrijom potječe s karte [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) u javnom vlasništvu. Prilagođenu granicu možete podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Nazivi i koordinate mjesta dolaze iz baze © [GeoNames](https://www.geonames.org/export/) pod licencom [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Kosovo.** Za [granicu](https://www.openstreetmap.org/relation/2088990) i podjelu na 38 općina i 7 okruga koristili smo podatke © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright) putem servisa [Geofabrik](https://download.geofabrik.de/europe/kosovo.html) od 27. prosinca 2026. Nazivi i koordinate mjesta dolaze iz istih podataka i iz baze © [GeoNames](https://www.geonames.org/export/) pod licencom [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Pojednostavnjenu granicu i prilagođeni popis mjesta možete zasebno podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

[Državnu granicu Albanije](https://www.openstreetmap.org/relation/53292) i obalu pojednostavili smo prema podacima © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright) putem servisa [Geofabrik](https://download.geofabrik.de/europe/albania.html) od 27. prosinca 2026. Nazivi i koordinate mjesta dolaze iz baze © [GeoNames](https://www.geonames.org/export/) pod licencom [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Pripadnost općinama i okruzima odredili smo prema granicama iz istih podataka OpenStreetMap. Prilagođenu granicu i popis mjesta možete zasebno podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

[Državnu granicu Crne Gore](https://www.openstreetmap.org/relation/53296) i obalu pojednostavili smo prema podacima © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright) putem servisa [Geofabrik](https://download.geofabrik.de/europe/montenegro.html) od 27. prosinca 2026. Nazivi i koordinate mjesta dolaze iz baze © [GeoNames](https://www.geonames.org/export/) pod licencom [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Pripadnost općinama odredili smo prema granicama iz istih podataka OpenStreetMap. Prilagođenu granicu i popis mjesta možete zasebno podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

[Državnu granicu Bosne i Hercegovine](https://www.openstreetmap.org/relation/2528142) i obalu pojednostavili smo prema podacima © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright) putem servisa [Geofabrik](https://download.geofabrik.de/europe/bosnia-herzegovina.html) od 27. prosinca 2026. Nazivi i koordinate mjesta dolaze iz baze © [GeoNames](https://www.geonames.org/export/) pod licencom [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Pripadnost općinama i kantonima odredili smo prema granicama iz istih podataka OpenStreetMap. Prilagođenu granicu i popis mjesta možete zasebno podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

[Državna granica Hrvatske](https://www.openstreetmap.org/relation/214885) i obale kopna i otoka pojednostavljene su prema podacima © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright) putem servisa [Geofabrik](https://download.geofabrik.de/europe/croatia.html) od 27. prosinca 2026. Prilagođene granice možete podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

[Državna granica Češke](https://www.openstreetmap.org/relation/51684) pojednostavljena je prema podacima © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright) preuzetima 28. prosinca 2026. Prilagođenu granicu možete podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

[Državna granica Slovenije](https://www.openstreetmap.org/relation/218657) i obala pojednostavljene su prema podacima © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright) putem servisa [Geofabrik](https://download.geofabrik.de/europe/slovenia.html) od 27. prosinca 2026. Prilagođenu granicu možete podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Za Maltu PollenUur koristi pojednostavljene obale otoka, a za Andoru prilagođenu [državnu granicu](https://www.openstreetmap.org/relation/9407). Oba skupa podataka dolaze od © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright) putem servisa Geofabrik za [Maltu](https://download.geofabrik.de/europe/malta.html) i [Andoru](https://download.geofabrik.de/europe/andorra.html) od 26. prosinca 2026. Te granice možete podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Za Francusku se koristi prilagođena [granica IGN ADMIN EXPRESS putem projekta La Manufacture des lamas](https://www.data.gouv.fr/datasets/contours-france) od 2. srpnja 2026. pod licencom Licence Ouverte 2.0 i [popis općina organizacija DINUM i Insee](https://geo.api.gouv.fr/decoupage-administratif/communes). Prilagođena granica Monaka temelji se na podacima © [suradnika projekta OpenStreetMap](https://www.openstreetmap.org/copyright) putem servisa [Geofabrik](https://download.geofabrik.de/europe/monaco.html) od 26. prosinca 2026. Možete je podijeliti putem informacija o karti pod licencom [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Za Bruxelles i Valoniju, uključujući njemačko govorno područje Belgije, aplikacija koristi podatke © Nationaal Geografisch Instituut (NGI) i Statbel putem projekta [belgica](https://github.com/pieterjanscheir/belgica) (© 2026 Pieter-Jan Scheir). Prilagođene granice Italije, Južnog Tirola, San Marina i Vatikana te šifre talijanskih općina potječu iz podataka [© Istat od 1. siječnja 2026.](https://www.istat.it/notizia/confini-delle-unita-amministrative-a-fini-statistici-al-1-gennaio-2018-2/). Za PollenUur smo pojednostavnili granice iz oba izvora pod licencom [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Ako koristite Siri, Apple može obraditi vaš zahtjev ovisno o vašim postavkama. U odgovoru se može spomenuti vaše zadano mjesto ili vrsta peludi. Prečac **Zabilježi simptome** zahtijeva potvrdu identiteta na uređaju. Aplikacija vam javlja jesu li simptomi zabilježeni. Dnevna ocjena i bilješke ostaju u dnevniku. Saznajte više na stranici [Siri, Diktat i privatnost](https://www.apple.com/legal/privacy/data/hr/ask-siri-dictation/).

iPhone lokalno zakazuje obavijesti. Ovisno o postavkama, na zaključanom zaslonu mogu se prikazati naziv mjesta, vrsta peludi ili razina opterećenja. Neobavezni podsjetnik za spremljenu šetnju prikazuje vrijeme polaska bez prognoze peludi i naziva mjesta.

## Šetnje na zaključanom zaslonu

**Aktivnost uživo.** Kad započnete šetnju, iOS prima naziv mjesta, vrijeme početka i završetka te izračunato peludno opterećenje za sljedećih nekoliko sati. Na zaključanom zaslonu i na Dynamic Islandu mogu se prikazati naziv mjesta, peludno opterećenje i preostalo vrijeme. Aktivnost uživo ne prima koordinate ni podatke iz dnevnika. Aplikacija koristi prognozu za polazište i ne prati vašu rutu. Kartica može ostati vidljiva nakon šetnje dok ponovno ne otvorite aplikaciju.

## Apple Watch i brojčanik

Ako instalirate PollenUur na upareni Apple Watch, iPhone šalje sažetak na sat putem sustava WatchConnectivity. Sažetak sadrži naziv zadanog mjesta, prognozirane razine po satima, prevladavajuću vrstu peludi za svaki sat kad je poznata, vremenske oznake i vaš prag za upozorenje. Za spremljenu šetnju sadrži i naziv mjesta, datum i vrijeme polaska te trajanje. Trenutačna lokacija, koordinate, cijeli odabir vrsta peludi, ocjena šetnje i dnevnik ostaju na iPhoneu.

Aplikacija i komplikacija na satu dijele zaštićenu datoteku izuzetu iz sigurnosnih kopija. Svaki novi sažetak zamjenjuje prethodni. Satne vrijednosti smatraju se zastarjelima 24 sata nakon preuzimanja na iPhone. Plan šetnje nestaje sa zaslona u zakazano vrijeme završetka ili kad sat primi obavijest o brisanju. Stari podaci mogu ostati u datoteci do sljedeće sinkronizacije. Sat zasebno pamti jeste li uključili upozorenja na prelazak praga. Na brojčaniku se može prikazati naziv zadanog mjesta.

## Upravljanje podacima

- **Isključivanje pristupa lokaciji.** Na kartici **Danas** dodirnite naziv mjesta i odaberite **U pokretu**. Isključite **Prati moju lokaciju** i **Upozorenja u pokretu**. Pristup možete ukinuti i u **Postavke → Privatnost i sigurnost → Lokacijske usluge → PollenUur**. Prognoza za zadano mjesto ostaje dostupna.
- **Promjena obavijesti i widgeta.** Dodirnite zvono na kartici **Danas** za isključivanje jutarnje obavijesti i upozorenja o porastu peludnog opterećenja. Pretpreglede obavijesti prilagodite u postavkama iPhonea. Widgete možete ukloniti sa zaslona.
- **Brisanje plana šetnje.** Na kartici **Danas** ili **Planer** dodirnite koš uz spremljenu šetnju i odaberite **Izbriši šetnju i podsjetnik**. Spremljenu bilješku u dnevniku možete zasebno urediti ili izbrisati.
- **Završetak šetnje.** Dodirnite **Zaustavi šetnju** u aplikaciji ili aktivnosti uživo. U postavkama iPhonea možete i isključiti aktivnosti uživo za PollenUur.
- **Promjena postavki sata Apple Watch.** Na satu isključite **Upozorenje na prelazak praga** ili uklonite komplikaciju s brojčanika. Da biste zaustavili prijenos podataka, uklonite i PollenUur sa sata.
- **Upravljanje pretplatom.** Otvorite **Danas → PollenUur Plus → Upravljaj pretplatom**. Ako otkažete pretplatu, spremljene rutine ostaju na iPhoneu.
- **Uređivanje ili brisanje rutina.** Otvorite **Danas → PollenUur Plus**. Dodirnite tri točkice uz rutinu pa **Uredi** ili **Izbriši**. Nakon isteka pretplate rutine i dalje možete pregledavati i brisati u odjeljku **Danas → Trenutačno peludno opterećenje → Spremljene rutine**. Dodirnite **Izbriši** za potvrdu. Brisanje rutine ne utječe na pretplatu.
- **Uklanjanje omiljenih mjesta.** Pri odabiru mjesta ponovno dodirnite zvjezdicu za uklanjanje omiljenog mjesta i njegove osobne oznake. U prethodno spremljenim rutinama mjesto ostaje. Za promjenu zadanog mjesta odaberite drugo mjesto.
- **Uređivanje ili brisanje zapisa u dnevniku.** Otvorite zapis na kartici **Dnevnik**. Unesite promjene i dodirnite **Spremi** ili odaberite **Izbriši zapis → Izbriši**. Da biste izbrisali lokalne podatke aplikacije s iPhonea, potpuno izbrišite aplikaciju. Ako samo rasteretite aplikaciju ili je uklonite s početnog zaslona, podaci ostaju na uređaju.

## GitHub i Gmail

Aplikacija nema oglasa ni ugrađenih analitičkih alata trećih strana. Pomoć u aplikaciji i ova pravila privatnosti dostupni su bez interneta. Web-stranice aplikacije PollenUur koriste GitHub. Ako ih posjetite, GitHub može obraditi vašu IP adresu, podatke o pregledniku i posjećenoj stranici. Pogledajte [GitHubovu izjavu o privatnosti](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Ako pošaljete e-poruku autoru aplikacije, on putem Gmaila prima vašu adresu e-pošte, poruku i eventualne privitke kako bi vam mogao odgovoriti. Dopisivanje čuva onoliko dugo koliko je potrebno za rješavanje vašeg upita i eventualnih dodatnih pitanja. Nemojte slati zdravstvene podatke, bilješke iz dnevnika, točnu lokaciju, potvrde o kupnji ni podatke o plaćanju. E-poštom možete zatražiti brisanje dopisivanja. Pogledajte [Googleova pravila privatnosti](https://policies.google.com/privacy?hl=hr).

Cloudflare, Apple, GitHub i Google mogu obrađivati podatke izvan Europskoga gospodarskog prostora. Njihova pravila privatnosti, uključujući [Appleova pravila privatnosti](https://www.apple.com/legal/privacy/), objašnjavaju međunarodne prijenose podataka i zaštitne mjere.

## Kontakt i vaša prava

Za pitanja ili zahtjeve o privatnosti u aplikaciji PollenUur obratite se autoru aplikacije. **Tom van der Spek** dostupan je na adresi [pavement.gaming@gmail.com](mailto:pavement.gaming@gmail.com).

Možete zatražiti pristup svojim podacima, njihov ispravak, brisanje ili prijenos te ograničenje obrade. Također možete uložiti prigovor na obradu. Prava koja možete ostvariti ovise o načinu uporabe vaših podataka. Ako se obrada temelji na privoli, možete je u svakom trenutku povući. Povlačenje privole ne utječe na zakonitost obrade prije povlačenja. Lokalnim dnevnikom možete upravljati na iPhoneu.

Saznajte više o [svojim pravima prema Općoj uredbi o zaštiti podataka](https://eur-lex.europa.eu/eli/reg/2016/679/oj/hrv). Možete podnijeti i pritužbu nadležnom nadzornom tijelu. U Nizozemskoj je to [nizozemsko tijelo za zaštitu osobnih podataka](https://autoriteitpersoonsgegevens.nl/en/submitting-a-tip-off-or-a-complaint-to-the-ap?qa=Klacht).

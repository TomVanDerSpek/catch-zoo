# Zásady ochrany soukromí v aplikaci PollenUur

PollenUur je aplikace pro iPhone, kterou vyvinul Tom van der Spek. Místo si můžete vybrat a předpověď pylové zátěže zobrazit i bez účtu PollenUur a bez přístupu k poloze. Aplikace pokrývá Česko, Slovensko, Srbsko, Maďarsko, Severní Makedonii, Chorvatsko, Bosnu a Hercegovinu, Černou Horu, Albánii, Kosovo, Slovinsko, Maltu, evropskou část Nizozemska, Belgii, Německo, Rakousko, německy, francouzsky a italsky mluvící oblasti Švýcarska, Lucembursko, Lichtenštejnsko, Itálii, San Marino, Vatikán, Andorru, evropskou část Francie včetně Korsiky a Monako.

Deník zůstává na vašem iPhonu. Můžete si vytvořit vlastní kopii. Aplikace a widget stahují regionální soubory s údaji o pylu a kvalitě ovzduší ze služby Cloudflare Pages. Pro předpovědi počasí odesílá aplikace na iPhonu službě Počasí Apple zaokrouhlené souřadnice místa, oblasti nebo bodu na mapě.

Základní funkce jsou zdarma. Pokud zvolíte **PollenUur Plus**, předplatné spravuje App Store. Časové úseky pro vaše rutiny porovnává přímo váš iPhone.

## Co zůstává na vašem iPhonu?

**Deník.** Pokud používáte deník, aplikace ukládá zadaná data, časy výskytu příznaků, hodnocení, příznaky a poznámky. Tyto zdravotní údaje jsou v samostatném souboru chráněném systémem iOS a vyloučeném ze záloh. PollenUur deník nesdílí s vývojářem, widgetem ani poskytovateli předpovědí počasí a pylu. Záznamy zůstávají na iPhonu, dokud je nesmažete nebo aplikaci neodstraníte. Vývojář je poté nemůže obnovit. Pokud tuto možnost zapnete, k dennímu hodnocení se uloží také aktuálně dostupné hodinové předpovědi pro jednotlivé druhy pylu včetně příslušných hodin. Deník k předpovědi neukládá vaši polohu.

**Export a obnova.** Vyberete období a místo uložení nešifrované kopie ve formátu JSON. Zvolíte-li **V mém iPhonu**, kopie zůstane na zařízení. Jiné služby pro správu souborů ji mohou ukládat online. Kopii chraňte a až ji nebudete potřebovat, smažte ji samostatně. Při obnově aplikace přečte na iPhonu soubor, který vyberete. Po potvrzení doplní jen chybějící dny.

**Předvolby.** Aplikace si pamatuje výchozí místo, oblíbená místa, vlastní označení, druhy pylu a nastavení oznámení. V plánovači ukládá časové rozmezí a délku procházky. Vybraný den se neukládá. Kvůli omezení opakovaných upozornění zaznamenává také, zda poslední zátěž dosáhla limitu a kdy upozornění odeslala. Předvolby zůstanou uložené, dokud je nezměníte nebo aplikaci nesmažete. V závislosti na nastavení iOS mohou být součástí záloh.

**Rutiny Plus.** iPhone ukládá název aktivity, dny v týdnu, časové rozmezí, délku, vybraná místa a jejich souřadnice i vaše předvolby pro srážky. Aplikace ukládá rutiny do samostatného souboru chráněného systémem iOS a vyloučeného ze záloh. Na iPhonu zůstávají, dokud je nesmažete nebo aplikaci úplně neodstraníte. Obnovením předplatného na jiném zařízení se rutiny nepřenesou. Widget ani Apple Watch je nedostávají.

**Plán procházky.** Při uložení procházky zaznamená aplikace zvolené místo, souřadnice, datum, čas, délku a vybrané druhy pylu. Soubor chrání systém iOS a je vyloučen ze záloh. Můžete mít uloženou jednu procházku, nahradit ji nebo smazat. Aplikace plán smaže při zahájení procházky nebo při první kontrole po plánovaném konci. Pro automaticky sledovanou oblast nelze plán uložit. Pylovou zátěž na dvou místech porovnává iPhone lokálně pomocí regionálních souborů. Spárované Apple Watch dostávají souhrn popsaný níže.

**Poslední procházka.** Abyste mohli poslední procházku zhodnotit, aplikace dočasně ukládá čas začátku a konce do samostatného chráněného souboru vyloučeného ze záloh. Procházku můžete zhodnotit do 24 hodin od skončení. Jen pokud se rozhodnete zaznamenat příznaky, přidá aplikace do deníku ke dni odchodu poznámku bez polohy. Poznámka zůstane uložená, dokud ji neupravíte, nesmažete záznam nebo aplikaci. Pokud do exportu deníku zahrnete den procházky, bude obsahovat i poznámku.

**Widget a předpověď.** Aplikace a widget na iPhonu sdílejí výchozí místo, vybrané druhy pylu, poslední pylovou předpověď a regionální soubory s údaji o pylu a kvalitě ovzduší. Tyto soubory se nezahrnují do záloh. Nové údaje nahrazují předchozí. Při výpadku připojení může aplikace použít poslední místně uloženou pylovou předpověď nejvýše 24 hodin od stažení. Samotný widget žádá pouze o soubor pro oblast vašeho výchozího místa.

## Jak funguje hledání míst, pylová předpověď a počasí?

**Výběr místa.** Při prvním spuštění můžete zvolit **Použít moji aktuální polohu** nebo **Vybrat bydliště**. PollenUur si volbu zapamatuje na iPhonu. Oblast nastavená na iPhonu určuje první návrhy a při okamžitém zapnutí sledování polohy i výchozí místo.

Výchozím místem pro Česko je Praha, pro Slovensko Bratislava, pro Srbsko Beograd, pro Maďarsko Budapest, pro Severní Makedonii Скопје, pro Chorvatsko Záhřeb (Zagreb), pro Bosnu a Hercegovinu Sarajevo, pro Černou Horu Podgorica, pro Albánii Tiranë, pro Kosovo Prishtinë, pro Slovinsko Ljubljana, pro Maltu Valletta, pro Belgii Antwerpen, pro Německo Berlin, pro Rakousko Wien, pro Švýcarsko Zürich, pro Lucembursko Luxembourg, pro Lichtenštejnsko Vaduz, pro Itálii Roma, pro Francii Paris, pro Monako Monaco, pro Andorru Andorra la Vella, pro San Marino stejnojmenné město, pro Vatikán Città del Vaticano a pro ostatní oblasti Utrecht. V němčině je pro Itálii výchozím místem Bozen, v italštině pro Švýcarsko Lugano. Ve francouzštině jsou pro Belgii a Švýcarsko výchozími místy Brusel a Genève.

**Vyhledávání míst.** Po zadání dvou písmen iPhone při psaní prohledává místní seznamy měst, obcí, osad a čtvrtí. Pro PollenUur jsme tyto seznamy sestavili z dat [GeoNames](https://www.geonames.org/export/) s licencí [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Pokrývají výše uvedené země a oblasti. Na Maltě vyhledávání zahrnuje všech 68 obcí v šesti okresech včetně ostrovů Gozo a Comino. Členění 212 slovinských obcí do 12 statistických regionů vychází z údajů [Statistického úřadu Republiky Slovinsko (SURS)](https://www.stat.si/obcine/sl/).

U každého výsledku se zobrazuje kód země. Za název místa můžete zadat CZ, HR, BA, ME, AL, XK, SK, RS, HU, MK, SI, MT, NL, BE, DE, AT, CH, LU, LI, IT, FR, MC, AD, SM nebo VA. Kód BE zahrnuje celou Belgii. CH pokrývá německy, francouzsky a italsky mluvící obce. FR zahrnuje evropskou část Francie včetně Korsiky. IT zahrnuje i Jižní Tyrolsko, které má vlastní mapu a kalendář. Vyhledávací dotaz zůstane na iPhonu a vyhledávání funguje i bez internetu, včetně vyhledávání z mapy. Po výběru místa může aplikace načíst místní předpověď počasí. Samotným zobrazením bodu na mapě se výchozí místo nezmění.

**Pyl a kvalita ovzduší.** Aplikace a widget stahují ze služby Cloudflare Pages regionální soubory přes HTTPS. Některé oblasti soubory sdílejí.

- Pro všechna místa v Severní Makedonii i pro mapu celé země stačí jeden soubor `/v18/mk.bin`.
- Pro všechna místa v Maďarsku i pro mapu celé země stačí jeden soubor `/v17/hu.bin`.
- Pro všechna místa v Srbsku i pro mapu celé země stačí jeden soubor `/v16/rs.bin`.
- Pro všechna místa na Slovensku i pro mapu celé země stačí jeden soubor `/v15/sk.bin`.
- Pro všechna místa v Kosovu i pro mapu celé země stačí jeden soubor `/v14/xk.bin`.
- Pro všechna místa v Albánii i pro mapu celé země stačí jeden soubor `/v13/al.bin`.
- Pro všechna místa v Černé Hoře i pro mapu celé země stačí jeden soubor `/v12/me.bin`.
- Pro všechna místa v Bosně a Hercegovině i pro mapu celé země stačí jeden soubor `/v11/ba.bin`.
- Pro jedno místo v Chorvatsku stačí jeden soubor, `/v10/hr-w.bin` na západě nebo `/v10/hr-e.bin` na východě. Mapa Chorvatska používá oba.
- **Česko** používá `/v9/cz.bin`.
- **Slovinsko** používá `/v8/si.bin`.
- **Malta, Gozo a Comino** sdílejí `/v7/it-sw.bin` s jihozápadní Itálií včetně Sicílie.
- Nizozemsko, Flandry a Brusel sdílejí `/v2/low-countries.bin`. Německy mluvící část Belgie, Lucembursko a jihozápadní Německo sdílejí `/v3/de-sw.bin`.
- Německo má v `/v3/` čtyři soubory pro severozápad, severovýchod, jihozápad a jihovýchod. Jednomu místu odpovídá jeden soubor o velikosti zhruba 2,5 MB. Porovnání míst může vyžadovat druhý soubor. Mapa Německa používá všechny čtyři.
- Rakousko používá `/v4/at.bin`. Lichtenštejnsko a německy, francouzsky a italsky mluvící oblasti Švýcarska sdílejí `/v4/ch-de.bin`.
- Pro jedno místo ve Francii stačí jeden soubor v `/v6/`. Mapa evropské části Francie včetně Korsiky používá všech osm souborů. Valonsko mimo německojazyčnou oblast sdílí `/v6/fr-n.bin` se severní Francií. Monako sdílí `/v6/fr-se.bin` s jihovýchodní Francií a Korsikou. Andorra sdílí `/v6/fr-sw.bin` s jihozápadní Francií.
- Jižní Tyrolsko používá `/v5/it-bz.bin`. Pro zbytek Itálie se pro jedno místo používá jeden ze šesti souborů v `/v7/`, pro mapu všech šest. San Marino sdílí `/v7/it-ne.bin` se severovýchodní Itálií a Vatikán `/v7/it-c.bin` se střední Itálií.

Podle názvu souboru může Cloudflare poznat, jakou oblast soubor pokrývá. Pokud soubor sdílí několik oblastí, název neprozradí, kterou jste vybrali. Soubory obsahují upravené hodinové údaje z [Copernicus CAMS ENSEMBLE](https://doi.org/10.24381/a4005cee) s licencí [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). iPhone místně vybere bod modelové sítě a zohlední vaše předvolby pylu. Požadavek na soubor neobsahuje hledaný výraz, souřadnice, vybrané místo ani výběr druhů pylu. Plus používá stejné soubory. Místa v různých oblastech mohou vyžadovat několik stažení. Název ani časový plán rutiny se v požadavcích neodesílá.

**Cloudflare.** Aby vám Cloudflare mohl soubor doručit, obdrží vaši IP adresu a požadovanou webovou adresu. Pro provoz a zabezpečení služby může zpracovávat i technické údaje o připojení. PollenUur k těmto stažením nepřidává cookies ani analytické nástroje. Viz [zásady ochrany soukromí Cloudflare](https://www.cloudflare.com/privacypolicy/). Smazáním aplikace se nesmažou případné záznamy uchovávané službou Cloudflare.

**Počasí Apple.** Aplikace na iPhonu používá WeatherKit k získání teploty, pravděpodobnosti srážek, povětrnostních podmínek, větru a UV indexu. Apple dostává zaokrouhlené souřadnice. Požadavky neobsahují deník, vybrané druhy pylu ani vlastní označení míst. PollenUur dočasně uchovává údaje o počasí v paměti bez zápisu do souboru na iPhonu. [Apple popisuje, jak WeatherKit využívá údaje o poloze](https://developer.apple.com/weatherkit/).

- **Výchozí místo.** Aplikace zaokrouhlí souřadnice místa na dvě desetinná místa. Předpověď může aktualizovat také zkratka Siri nebo naplánovaná ranní aktualizace.
- **Aktuální oblast.** Při použití této funkce zaokrouhlí iPhone souřadnice oblasti na jedno desetinné místo.
- **Mapa.** Aplikace použije pevný bod poblíž vybraného místa. Při zapnutí vrstvy větru může využít souřadnice až 24 pevných bodů na oblast, ve Flandrech až 14 a na Maltě až 16.
- **Rutiny Plus.** Při zobrazení nebo aktualizaci návrhů může aplikace načíst počasí pro vybraná místa. Počasí Apple obdrží jejich souřadnice zaokrouhlené na dvě desetinná místa. Název rutiny, dny v týdnu, časy, délka a limit srážek zůstávají na iPhonu.

Pro vítr, UV index a kvalitu ovzduší vybírá iPhone pevný bod na mapě do vzdálenosti přibližně 45 km od vybraného místa. Pokud otevřete odkaz na externí zdroj, návštěva se řídí pravidly ochrany soukromí příslušného webu.

## Jak aplikace ověřuje předplatné Plus?

Nákupy a obnovování předplatného zpracovává Apple prostřednictvím App Storu. Ve verzích s Plus může PollenUur při spuštění prostřednictvím StoreKitu zjistit ceny a ověřit váš přístup, i když jste nikdy nic nekoupili. Když zvolíte **Obnovit nákupy**, Apple vás může požádat o přihlášení.

Z údajů ověřených Applem aplikace zjišťuje typ předplatného, datum vypršení platnosti a případné zrušení nebo nahrazení nákupu Applem. Pokud vám Apple poskytne dodatečnou lhůtu, ověří aplikace i její konec. PollenUur uchovává výsledek v paměti. Nežádá údaje o platební kartě a do požadavků na pylové a meteorologické údaje nezahrnuje informace o nákupech.

Při zahájení předplatného vytvoří Apple identifikátor předplatitele specifický pro vás a vývojáře. V přehledech App Storu vidí vývojář informace o předplatném a vaši zemi nebo oblast. Apple může poskytnout i informace o nákupech a vrácení peněz. PollenUur tyto údaje nepropojuje s deníkem ani rutinami.

Po smazání aplikace zůstane předplatné aktivní a historie nákupů u Applu se zachová. Další informace najdete na stránce [App Store a soukromí](https://www.apple.com/legal/privacy/data/cs/app-store/).

## Kdy PollenUur používá vaši polohu?

Při prvním spuštění požádá PollenUur o přístup k poloze jen tehdy, když klepnete na **Použít moji aktuální polohu**. S vaším svolením přizpůsobí funkce **Sledovat moji polohu** předpověď, plánovač, mapu a kalendář aktuální oblasti. Výchozí místo zůstane uložené. Nastavení můžete později změnit v **Dnes → Na cestách**. Funkce **Upozornění na cestách** je ve výchozím stavu vypnutá. Pomocí polohy vás upozorní při příjezdu do jiné oblasti. Obě funkce můžete zapínat a vypínat nezávisle na sobě.

PollenUur na iPhonu porovná polohu poskytnutou systémem iOS se zjednodušenými hranicemi na mapě. Přesnou polohu neukládá. Dál používá pouze určenou oblast a souřadnice zaokrouhlené na desetiny stupně. V této oblasti najde iPhone místo nejbližší zaokrouhleným souřadnicím a jeho název použije pro oblast. Pylová předpověď pochází z buňky modelové sítě odpovídající vaší oblasti. Při používání aplikace v popředí může služba Počasí Apple obdržet zaokrouhlené souřadnice oblasti. Mimo pokryté území aplikace zobrazí výchozí místo.

Pokud zapnete **I na pozadí** a přístup k poloze nastavíte na **Vždy**, může systém iOS hlásit významné změny polohy i při zavřené aplikaci. Ta pak může aktualizovat sdílený soubor a na iPhonu porovnat pylovou zátěž v oblasti s vaším limitem. PollenUur nezaznamenává trasu. Pro upozornění na pozadí může v chráněné mezipaměti uchovávat poslední oblast se zaokrouhlenými souřadnicemi a časový údaj. Po novém spuštění použije tuto oblast jen tehdy, pokud byla uložena během posledních šesti hodin. Vypnutím upozornění na pozadí soubor smažete.

## Mapy Apple, Siri a oznámení

Služba Mapy Apple poskytuje podkladovou mapu a může zpracovávat informace o prohlížené oblasti. Barevnou vrstvu i porovnání míst počítá přímo váš iPhone. Další informace uvádí stránka [Mapy Apple a soukromí](https://www.apple.com/legal/privacy/data/cs/apple-maps/).

Aplikace obsahuje zjednodušené hranice z dat Natural Earth. Švýcarské jazykové hranice vycházejí z dat [Sprachgebiete 2020, obce k 1. lednu 2026](https://statistik.admin.ch/de/themen/raeumliche-analysen/raeumliche-gliederungen) (© švýcarský spolkový statistický úřad, BFS). Pro Lucembursko a Lichtenštejnsko používáme zjednodušená data [geoBoundaries](https://www.geoboundaries.org/). Zdrojem pro Lucembursko je INSPIRE Geoportal Luxembourg (CC0) a pro Lichtenštejnsko © [přispěvatelé OpenStreetMap](https://www.openstreetmap.org/copyright) prostřednictvím Wambacheru. Upravenou hranici Lichtenštejnska můžete sdílet z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

**Srbsko.** [Hranici](https://www.openstreetmap.org/relation/1741311) jsme zjednodušili z dat © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright) z 26. prosince 2026 v 08:29 UTC. Názvy a souřadnice pocházejí z databáze © [GeoNames](https://www.geonames.org/export/). Z obrazovky informací o mapě můžete sdílet upravenou hranici s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) a seznam míst s licencí [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Severní Makedonie.** [Hranici](https://www.openstreetmap.org/relation/53293) jsme zjednodušili z dat © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright). Upravenou hranici můžete sdílet z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Názvy a souřadnice pocházejí z databáze © [GeoNames](https://www.geonames.org/export/) s licencí [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). K doplnění a opravě kódů obcí jsme použili data EuroGeographics / Regional IM Working Group - Europe přes [geoBoundaries](https://www.geoboundaries.org/api/current/gbOpen/MKD/ADM2/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Rozdělení 80 obcí do osmi statistických regionů vychází z údajů [Státního statistického úřadu z roku 2024](https://www.stat.gov.mk/publikacii/2024/Godishnik_Regioni_2024_kor.pdf#page=13).

**Maďarsko.** [Hranici](https://www.openstreetmap.org/relation/21335) jsme zjednodušili z dat © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright). Na mapě Rakouska pochází hranice s Maďarskem ze stejného zdroje. Upravenou hranici můžete sdílet z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Názvy a souřadnice pocházejí z databáze © [GeoNames](https://www.geonames.org/export/) s licencí [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Slovensko.** [Hranici](https://www.openstreetmap.org/relation/14296) jsme zjednodušili z dat © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright). Hranice s Rakouskem pochází z volně dostupné mapy [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) ve veřejné doméně. Upravenou hranici můžete sdílet z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Názvy a souřadnice pocházejí z databáze © [GeoNames](https://www.geonames.org/export/) s licencí [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Kosovo.** [Hranice](https://www.openstreetmap.org/relation/2088990) a členění na 38 obcí a 7 okresů vycházejí z dat © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright) ze služby [Geofabrik](https://download.geofabrik.de/europe/kosovo.html) z 27. prosince 2026. Názvy a souřadnice pocházejí ze stejných dat a z databáze © [GeoNames](https://www.geonames.org/export/) s licencí [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Zjednodušenou hranici a upravený seznam míst můžete sdílet samostatně z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

[Státní hranici Albánie](https://www.openstreetmap.org/relation/53292) a pobřeží jsme zjednodušili z dat © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright) ze služby [Geofabrik](https://download.geofabrik.de/europe/albania.html) z 27. prosince 2026. Názvy a souřadnice pocházejí z databáze © [GeoNames](https://www.geonames.org/export/) s licencí [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). K přiřazení míst k obcím a krajům jsme použili hranice ze stejných dat OpenStreetMap. Upravenou hranici a seznam míst můžete sdílet samostatně z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

[Státní hranici Černé Hory](https://www.openstreetmap.org/relation/53296) a pobřeží jsme zjednodušili z dat © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright) ze služby [Geofabrik](https://download.geofabrik.de/europe/montenegro.html) z 27. prosince 2026. Názvy a souřadnice pocházejí z databáze © [GeoNames](https://www.geonames.org/export/) s licencí [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). K přiřazení míst k obcím jsme použili hranice ze stejných dat OpenStreetMap. Upravenou hranici a seznam míst můžete sdílet samostatně z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

[Státní hranici Bosny a Hercegoviny](https://www.openstreetmap.org/relation/2528142) a pobřeží jsme zjednodušili z dat © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright) ze služby [Geofabrik](https://download.geofabrik.de/europe/bosnia-herzegovina.html) z 27. prosince 2026. Názvy a souřadnice pocházejí z databáze © [GeoNames](https://www.geonames.org/export/) s licencí [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). K přiřazení míst k obcím a kantonům jsme použili hranice ze stejných dat OpenStreetMap. Upravenou hranici a seznam míst můžete sdílet samostatně z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

[Státní hranici Chorvatska](https://www.openstreetmap.org/relation/214885) i pobřeží pevniny a ostrovů jsme zjednodušili z dat © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright) ze služby [Geofabrik](https://download.geofabrik.de/europe/croatia.html) z 27. prosince 2026. Upravené hranice můžete sdílet z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

[Státní hranici Česka](https://www.openstreetmap.org/relation/51684) jsme zjednodušili z dat © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright) stažených 28. prosince 2026. Upravenou hranici můžete sdílet z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

[Státní hranice Slovinska](https://www.openstreetmap.org/relation/218657) a pobřeží vycházejí ze zjednodušených dat © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright) ze služby [Geofabrik](https://download.geofabrik.de/europe/slovenia.html) z 27. prosince 2026. Upravenou hranici můžete sdílet z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Pro Maltu používá PollenUur zjednodušené pobřežní čáry ostrovů a pro Andorru upravenou [státní hranici](https://www.openstreetmap.org/relation/9407). Obě sady údajů pocházejí od © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright) ze služby Geofabrik pro [Maltu](https://download.geofabrik.de/europe/malta.html) a [Andorru](https://download.geofabrik.de/europe/andorra.html) z 26. prosince 2026. Tyto hranice můžete sdílet z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Pro Francii aplikace používá upravenou [hranici IGN ADMIN EXPRESS prostřednictvím La Manufacture des lamas](https://www.data.gouv.fr/datasets/contours-france) z 2. července 2026 s licencí Licence Ouverte 2.0 a [seznam obcí od DINUM a Insee](https://geo.api.gouv.fr/decoupage-administratif/communes). Upravená hranice Monaka pochází od © [přispěvatelů OpenStreetMap](https://www.openstreetmap.org/copyright) ze služby [Geofabrik](https://download.geofabrik.de/europe/monaco.html) z 26. prosince 2026. Můžete ji sdílet z obrazovky informací o mapě s licencí [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Pro Brusel a Valonsko včetně německojazyčné oblasti používá aplikace data © Nationaal Geografisch Instituut (NGI) a Statbel prostřednictvím [belgica](https://github.com/pieterjanscheir/belgica) (© 2026 Pieter-Jan Scheir). Upravené hranice Itálie, Jižního Tyrolska, San Marina a Vatikánu i kódy italských obcí pocházejí z dat [© Istat k 1. lednu 2026](https://www.istat.it/notizia/confini-delle-unita-amministrative-a-fini-statistici-al-1-gennaio-2018-2/). Pro PollenUur jsme zjednodušili hranice z obou zdrojů s licencí [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Pokud používáte Siri, může Apple v závislosti na nastavení zpracovat váš požadavek. Odpověď může obsahovat výchozí místo nebo druh pylu. Zkratka **Zaznamenat příznaky** vyžaduje ověření na zařízení. Aplikace vám sdělí, zda se příznaky zaznamenaly. Denní hodnocení i poznámky zůstanou v deníku. Další informace uvádí stránka [Siri, diktování a soukromí](https://www.apple.com/legal/privacy/data/cs/ask-siri-dictation/).

iPhone plánuje oznámení místně. V závislosti na nastavení se může na zamčené obrazovce zobrazit název místa, druh pylu nebo pylová zátěž. Volitelná připomínka uložené procházky uvádí jen čas odchodu, bez pylové předpovědi a názvu místa.

## Procházky na zamčené obrazovce

**Živá aktivita.** Když zahájíte procházku, iOS obdrží název místa, čas začátku a konce a vypočtenou pylovou zátěž na několik dalších hodin. Na zamčené obrazovce a v Dynamic Islandu se mohou zobrazit název místa, pylová zátěž a zbývající čas. Živá aktivita neobdrží souřadnice ani údaje z deníku. Aplikace používá předpověď pro místo odchodu a nesleduje vaši trasu. Po skončení procházky může karta zůstat viditelná, dokud aplikaci znovu neotevřete.

## Apple Watch a ciferník

Pokud PollenUur nainstalujete na spárované Apple Watch, iPhone odešle na hodinky souhrn přes WatchConnectivity. Zahrnuje název výchozího místa, předpovězenou zátěž po hodinách, hlavní druh pylu pro jednotlivé hodiny, je-li známý, časové údaje a limit pro upozornění. U uložené procházky zahrnuje i název místa, datum a čas odchodu a délku. Aktuální poloha, souřadnice, úplný výběr druhů pylu, hodnocení procházky a deník zůstávají na iPhonu.

Aplikace a komplikace na hodinkách sdílejí chráněný soubor vyloučený ze záloh. Nový souhrn vždy nahradí předchozí. Hodinové hodnoty se po 24 hodinách od stažení iPhonem považují za zastaralé. Plán procházky zmizí z obrazovky v plánovaném čase konce nebo po přijetí informace o smazání. Původní údaje mohou v souboru zůstat do příští synchronizace. Hodinky si samostatně pamatují, zda jste zapnuli upozornění na překročení limitu. Název výchozího místa se může zobrazit na ciferníku.

## Správa údajů

- **Vypnutí přístupu k poloze.** Na panelu **Dnes** klepněte na název místa a vyberte **Na cestách**. Vypněte **Sledovat moji polohu** i **Upozornění na cestách**. Přístup můžete odebrat také v **Nastavení → Soukromí a zabezpečení → Polohové služby → PollenUur**. Předpověď pro výchozí místo bude dál dostupná.
- **Změna oznámení a widgetů.** Klepnutím na zvonek na panelu **Dnes** vypnete ranní upozornění a upozornění na zvýšení zátěže. Náhledy oznámení upravíte v nastavení iPhonu. Widgety můžete z obrazovky odstranit.
- **Smazání plánu procházky.** Na panelu **Dnes** nebo **Plánovač** klepněte na koš u uložené procházky a zvolte **Smazat procházku a připomínku**. Uloženou poznámku v deníku můžete upravit nebo smazat zvlášť.
- **Ukončení procházky.** Klepněte na **Zastavit procházku** v aplikaci nebo v živé aktivitě. V nastavení iPhonu můžete pro PollenUur také vypnout živé aktivity.
- **Změna nastavení Apple Watch.** Vypněte na hodinkách **Upozornění na překročení limitu** nebo odeberte z ciferníku komplikaci. Chcete-li zastavit přenosy, odstraňte z hodinek i aplikaci PollenUur.
- **Správa předplatného.** Přejděte do **Dnes → PollenUur Plus → Spravovat předplatné**. Uložené rutiny zůstanou na iPhonu i po zrušení předplatného.
- **Úpravy a mazání rutin.** Otevřete **Dnes → PollenUur Plus**. Klepněte na tři tečky u rutiny a zvolte **Upravit** nebo **Smazat**. I po skončení předplatného lze rutiny zobrazit a smazat v části **Dnes → Aktuální pylová zátěž → Uložené rutiny**. Smazání potvrďte volbou **Smazat**. Smazáním rutiny se předplatné nezmění.
- **Odebrání oblíbených míst.** Dalším klepnutím na hvězdičku při výběru místa odstraníte oblíbené místo i jeho vlastní označení. V dříve uložených rutinách zůstane místo zachované. Výchozí místo změníte výběrem jiného místa.
- **Úpravy a mazání záznamů v deníku.** Na panelu **Deník** otevřete záznam. Upravte ho a klepněte na **Uložit** nebo vyberte **Smazat záznam → Smazat**. Chcete-li z iPhonu vymazat místní údaje aplikace, smažte aplikaci úplně. Při odložení aplikace nebo jejím odebrání z plochy údaje na zařízení zůstanou.

## GitHub a Gmail

Aplikace neobsahuje reklamy ani vestavěné analytické nástroje třetích stran. Nápověda v aplikaci i tyto zásady fungují bez připojení. Web PollenUur využívá GitHub. Když na něm navštívíte stránku, může GitHub zpracovávat vaši IP adresu, údaje o prohlížeči a navštívené stránce. Viz [prohlášení GitHubu o ochraně soukromí](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Pokud vývojáři napíšete e-mail, obdrží prostřednictvím Gmailu vaši e-mailovou adresu, zprávu a případné přílohy, aby vám mohl odpovědět. Korespondenci uchová po dobu potřebnou k vyřízení dotazu a případných doplňujících otázek. Neposílejte zdravotní údaje, poznámky z deníku, přesnou polohu, účtenky ani platební údaje. E-mailem můžete vývojáře požádat o smazání korespondence. Viz [zásady ochrany soukromí společnosti Google](https://policies.google.com/privacy?hl=cs).

Společnosti Cloudflare, Apple, GitHub a Google mohou zpracovávat údaje mimo Evropský hospodářský prostor. Jejich zásady ochrany soukromí včetně [zásad společnosti Apple](https://www.apple.com/legal/privacy/) popisují mezinárodní předávání údajů a ochranná opatření.

## Kontakt a vaše práva

S dotazy a žádostmi týkajícími se soukromí v aplikaci PollenUur se obraťte na vývojáře. **Tom van der Spek** je k zastižení na adrese [pavement.gaming@gmail.com](mailto:pavement.gaming@gmail.com).

Můžete požádat o přístup ke svým údajům, jejich opravu, výmaz, přenos nebo omezení zpracování. Proti zpracování můžete také vznést námitku. Uplatnění jednotlivých práv závisí na způsobu využití údajů. Jestliže je zpracování založeno na vašem souhlasu, můžete ho kdykoli odvolat. Odvolání nemá vliv na zákonnost předchozího zpracování. Místní deník můžete spravovat na svém iPhonu.

Přečtěte si více o [svých právech podle GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj/ces). Můžete rovněž podat stížnost u příslušného dozorového úřadu. V Nizozemsku je to [nizozemský úřad pro ochranu osobních údajů](https://autoriteitpersoonsgegevens.nl/en/submitting-a-tip-off-or-a-complaint-to-the-ap?qa=Klacht).

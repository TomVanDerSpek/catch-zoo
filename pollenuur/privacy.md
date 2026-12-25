# Privacyverklaring van PollenUur

> **PollenUur vanaf build 9 · 25 december 2026**  
> Gebruik je een eerdere versie? Lees de tekst voor [build 8](https://github.com/TomVanDerSpek/catch-zoo/blob/0db83eba3112e8baeb8c1f4495f51ea3e6f7b376/pollenuur/privacy.md) of [build 6](https://github.com/TomVanDerSpek/catch-zoo/blob/d7a01d6f8bd15da9216335aedfe74f62db772706/pollenuur/privacy.md).

PollenUur is een iPhone-app van Tom van der Spek. Je kunt zonder account een plaats in Europees Nederland kiezen en de pollenverwachting bekijken. Je dagboek staat op je iPhone. Je kunt zelf een kopie maken. De app en widget downloaden hetzelfde landelijke bestand voor pollen en luchtkwaliteit via Cloudflare Pages. Voor het weer stuurt de iPhone-app de afgeronde coördinaten van een plaats, regio of kaartpunt naar Apple Weather. Je kunt locatietoegang uit laten staan.

Ga direct naar [Je gegevens beheren](#je-gegevens-beheren), [Contact en je rechten](#contact-en-je-rechten) of [Hulp bij PollenUur](support.md).

## Wat blijft op je iPhone?

**Dagboek.** Als je het dagboek gebruikt, bewaart de app de datums, klachtenmomenten, scores, symptomen en notities die je invult. Deze gezondheidsgegevens staan in een afzonderlijk bestand met iOS-bestandsbeveiliging, uitgesloten van reservekopieën. PollenUur deelt je dagboek niet met de ontwikkelaar, de widget of de diensten voor weer en pollen. Je registraties blijven bewaard totdat je ze wist of de app verwijdert. Daarna kan de ontwikkelaar ze niet herstellen. Als je dit inschakelt, bevat een dagscore ook de destijds bekende uurverwachting per soort en de bijbehorende tijden. De plaats wordt daarbij niet in het dagboek opgeslagen.

**Export en herstel.** Je kiest zelf de periode en bestemming van de onversleutelde JSON-kopie. Kies ‘Op mijn iPhone’ om het bestand lokaal te houden. Een andere bestandsdienst kan je kopie online opslaan. Beveilig de kopie en verwijder die afzonderlijk als je haar niet meer nodig hebt. Bij herstel leest de app het gekozen bestand op de iPhone en voegt na bevestiging alleen ontbrekende dagen toe.

**Voorkeuren.** De app onthoudt je vaste plaats, favorieten, persoonlijke labels, pollensoorten en instellingen voor meldingen. Om herhaalde waarschuwingen te beperken, bewaart de app ook de laatste drempelstatus en het tijdstip van een waarschuwing. Voorkeuren blijven bewaard tot je ze aanpast of de app verwijdert. Afhankelijk van je iOS-instellingen kunnen ze in een reservekopie staan.

**Widget en verwachting.** De app en de widget delen op je iPhone je vaste plaats, soortkeuze, de laatste pollenverwachting en het landelijke bestand voor pollen en luchtkwaliteit. Deze bestanden zijn uitgesloten van reservekopieën. Nieuwe gegevens vervangen de vorige. Bij verbindingsproblemen kan de app je laatst opgehaalde plaatselijke pollenverwachting maximaal 24 uur gebruiken. De widget vraagt zelf alleen het landelijke bestand op.

## Hoe werken plaatsen zoeken, pollen en weer?

**Plaatsen zoeken.** Je iPhone zoekt in een bewerkte lijst van 7.789 Nederlandse plaatsen, buurtschappen en wijken van [GeoNames](https://www.geonames.org/export/) onder [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.nl). Ook de naam van een reisregio wordt lokaal bepaald. Je kunt zonder internet zoeken. PollenUur stuurt de zoekterm niet naar een zoekdienst. Als je een plaats kiest, kan de app het weer voor die plaats ophalen.

**Pollen en luchtkwaliteit.** De app en de widget downloaden via HTTPS hetzelfde landelijke bestand `/v1/nl.bin` van Cloudflare Pages. Het bestand bevat bewerkte uurgegevens van [Copernicus CAMS ENSEMBLE](https://doi.org/10.24381/a4005cee) onder [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.nl). Je iPhone kiest het modelpunt en past je soortkeuze lokaal toe. Het verzoek voor het bestand bevat geen zoekterm, coördinaten, gekozen plaats of pollenselectie.

**Cloudflare.** Om het bestand te leveren, ontvangt Cloudflare je IP-adres en het opgevraagde webadres. Cloudflare kan ook technische verbindingsgegevens verwerken voor het beheer en de beveiliging van de dienst. PollenUur voegt bij deze download geen cookies of eigen analysetools toe. Lees meer in de [privacyverklaring van Cloudflare](https://www.cloudflare.com/privacypolicy/). De app verwijderen wist eventuele logbestanden bij Cloudflare niet.

**Apple Weather.** De iPhone-app vraagt via WeatherKit temperatuur, neerslagkans, weerbeeld, wind en uv op. Daarbij krijgt Apple afgeronde coördinaten. De app stuurt je dagboek, soortkeuze en persoonlijke labels daarvoor niet mee. De app bewaart de weerwaarden tijdelijk in het geheugen. PollenUur schrijft ze niet naar een bestand op je iPhone. [Apple beschrijft hoe WeatherKit locatiegegevens gebruikt](https://developer.apple.com/weatherkit/).

- **Vaste plaats.** De plaatscoördinaten op twee decimalen. Bij de eerste start is de vaste plaats Utrecht. Ook een Siri-opdracht of ochtendplanning kan de verwachting vernieuwen.
- **Huidige regio.** De reisregio, op je iPhone afgerond op één decimaal, wanneer je de functie gebruikt.
- **Kaart.** Een vast kaartpunt nabij de gekozen plaats. Als je de windlaag aanzet, kan de app de coördinaten van maximaal 24 vaste kaartpunten gebruiken.

De kaart gebruikt voor wind, uv en luchtkwaliteit een vast kaartpunt binnen ongeveer 45 km van de gekozen plaats. Je iPhone kiest dat kaartpunt. Als je via een bronvermelding een externe website bezoekt, verwerkt die site je bezoek volgens de eigen privacyverklaring.

## Wanneer gebruikt PollenUur je locatie?

**Volg mijn locatie** en **Waarschuw onderweg** staan standaard uit. Als je een van beide opties inschakelt en iOS toegang geeft, gebruikt de app je locatie voor de regionale verwachting of om je bij aankomst in een andere regio te waarschuwen. Je iPhone kiest het dichtstbijzijnde modelpunt uit het landelijke bestand. Voor het weer en de regionaam rondt ze de locatie af op 0,1 graad. Je iPhone zoekt de regionaam lokaal op. Als de app op de voorgrond staat, kan Apple Weather de afgeronde regiocoördinaten ontvangen voor de weersverwachting.

Met **Ook op de achtergrond** en locatietoegang **Altijd** kan iOS een grotere verplaatsing doorgeven terwijl de app gesloten is. De app kan dan het landelijke bestand vernieuwen en op je iPhone de regionale pollendruk vergelijken met je drempel. PollenUur bewaart geen route. Voor achtergrondwaarschuwingen kan één laatste afgeronde regio met tijdstip in de beveiligde cache staan. Bij een herstart gebruikt de app deze regio alleen als die maximaal zes uur geleden is opgeslagen. Bij uitschakelen van de achtergrondfunctie verwijdert de app dit bestand.

## Apple Kaarten, Siri en meldingen

Apple Kaarten levert de kaartondergrond en kan gegevens over het bekeken kaartgebied verwerken. De omtrek van Nederland uit Natural Earth zit in de app. Je iPhone berekent de kleurenlaag en vergelijkt de plaatsen lokaal. Lees meer over [Apple Kaarten en privacy](https://www.apple.com/legal/privacy/data/nl/apple-maps/).

Als je Siri gebruikt, kan Apple afhankelijk van je instellingen je verzoek verwerken. Een antwoord kan je vaste plaats of een pollensoort noemen. De opdracht **Registreer klachten** vereist lokale apparaatauthenticatie. De app geeft terug of het moment is toegevoegd. Je dagscore en notities blijven in het dagboek. Lees meer over [Siri en privacy](https://www.apple.com/legal/privacy/data/nl/ask-siri-dictation/).

Je iPhone plant de meldingen lokaal. Afhankelijk van je instellingen kunnen een plaatsnaam, pollensoort of niveau zichtbaar zijn op het toegangsscherm.

## Wandeling op het toegangsscherm

**Live activiteit.** Als je een wandeling start, krijgt iOS de plaatsnaam, begin- en eindtijd en berekende pollenniveaus voor de komende uren. De plaatsnaam, het niveau en de resterende tijd kunnen op het toegangsscherm en in de Dynamic Island verschijnen. De activiteit krijgt geen coördinaten of dagboekgegevens. De app gebruikt de verwachting voor de startplaats en legt geen wandelroute vast. De kaart kan na afloop zichtbaar blijven totdat je de app weer opent.

## Apple Watch en wijzerplaat

Als je PollenUur op een gekoppelde Apple Watch installeert, stuurt de iPhone via WatchConnectivity een samenvatting naar je horloge. Die bevat de naam van je vaste plaats, de verwachte niveaus per uur, waar beschikbaar de belangrijkste pollensoort per uur, tijdstippen en je meldingsdrempel. Je actuele locatie, coördinaten, volledige soortkeuze en dagboek gaan niet mee.

De Watch-app en de complicatie delen op je horloge een beveiligd bestand buiten de reservekopie. Een nieuwe samenvatting vervangt de vorige. Na 24 uur vanaf het ophalen op de iPhone gelden de uurwaarden als verouderd, ook als het bestand nog op het horloge staat. Het horloge onthoudt afzonderlijk of je drempelmeldingen hebt ingeschakeld. De naam van je vaste plaats kan op de wijzerplaat verschijnen.

## Je gegevens beheren

- **Locatie uitzetten.** Tik op **Vandaag** op de plaatsnaam en kies **Onderweg**. Zet zowel **Volg mijn locatie** als **Waarschuw onderweg** uit. Je kunt de toegang ook intrekken via **Instellingen → Privacy en beveiliging → Locatievoorzieningen → PollenUur**. De verwachting voor je vaste plaats blijft beschikbaar.
- **Meldingen en widgets aanpassen.** Schakel de ochtendmelding en de waarschuwing bij stijging uit via de bel op **Vandaag**. Pas in de iPhone-instellingen de voorvertoningen van meldingen aan. Je kunt widgets van je scherm verwijderen.
- **Wandeling beëindigen.** Tik in de app of op de live activiteit op **Stop wandeling**. Je kunt live activiteiten voor PollenUur ook uitzetten in de instellingen van de iPhone.
- **Apple Watch aanpassen.** Zet **Drempelmelding** uit op je horloge of verwijder de complicatie van de wijzerplaat. Om de overdracht te stoppen, verwijder je PollenUur ook van je horloge.
- **Favorieten wissen.** Tik in de plaatskiezer nogmaals op de ster om een favoriet en het persoonlijke label te verwijderen. Kies een andere plaats om je vaste plaats te wijzigen.
- **Dagboek aanpassen of wissen.** Open de registratie in **Dagboek**. Pas die aan en tik op **Bewaar** of kies **Registratie verwijderen → Verwijderen**. Om de lokale appgegevens op je iPhone te wissen, verwijder je de app daar volledig. Alleen de app opruimen of van het beginscherm halen laat gegevens staan.

## Gebruik van GitHub en Gmail

De app bevat geen advertenties of ingebouwde analysetools van derden. De hulp en privacytekst in de app werken offline. De website van PollenUur gebruikt GitHub. Als je zo’n pagina bezoekt, kan GitHub onder meer je IP-adres, browsergegevens en de bezochte pagina verwerken. Zie de [privacyverklaring van GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Als je de ontwikkelaar mailt, ontvangt hij via Gmail je e-mailadres, de inhoud van je bericht en eventuele bijlagen om je vraag te beantwoorden. De afhandeling van je vraag en eventuele vervolgvragen bepaalt hoelang de correspondentie nodig is. Stuur geen medische gegevens, dagboeknotities of exacte locatie mee. Je kunt per mail vragen om je correspondentie te verwijderen. Zie het [privacybeleid van Google](https://policies.google.com/privacy?hl=nl).

Cloudflare, Apple, GitHub en Google kunnen gegevens buiten de Europese Economische Ruimte verwerken. Zie hun privacyverklaringen voor meer informatie over internationale doorgiften en waarborgen, waaronder het [privacybeleid van Apple](https://www.apple.com/nl/legal/privacy/).

## Contact en je rechten

Voor privacyvragen en verzoeken over PollenUur kun je contact opnemen met **Tom van der Spek** via [pavement.gaming@gmail.com](mailto:pavement.gaming@gmail.com).

Je kunt vragen om inzage, correctie, verwijdering, beperking of overdracht van je gegevens. Je kunt ook bezwaar maken. Welk recht geldt, hangt af van de verwerking. Waar de verwerking op toestemming berust, kun je die altijd intrekken. Dat verandert niets aan de rechtmatigheid van wat er vóór het intrekken gebeurde. Je lokale dagboek kun je zelf op je iPhone beheren.

Lees meer over [je rechten onder de AVG](https://eur-lex.europa.eu/eli/reg/2016/679/oj/nld). Je mag ook een klacht indienen bij je toezichthouder. In Nederland is dat de [Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl/nl/zelf-doen/privacyrechten/klacht-over-gebruik-persoonsgegevens?qa=Klacht).

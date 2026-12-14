# Privacyverklaring voor PanTango

14 december 2026 · PanTango 1.0

Tom van der Spek is de ontwikkelaar van PanTango en verantwoordelijk voor de verwerking van gegevens door de app. Je hebt geen PanTango-account nodig. PanTango bevat geen advertenties en volgt je niet voor reclamedoeleinden.

## Wat blijft op je iPhone?

Je iPhone bewaart je kookboek, voorraad, voorkeuren, concepten, kooksessies, berichten en openstaande imports. Foto’s van producten en de herkenning van producten en bonnen worden op je toestel verwerkt. De receptenservice ontvangt geen foto’s of volledige kassabon. Geselecteerde productnamen en hoeveelheden kunnen wel deel zijn van een kookvraag. Camera en meldingen zijn optioneel. Je beheert ze in Instellingen op je iPhone.

## Wanneer gaan gegevens naar OpenAI?

Kies je **Delen met OpenAI toestaan**, dan geef je toestemming om bij het maken, herkennen of aanpassen van recepten en bij kookadvies de benodigde invoer via de receptenservice op Google Cloud naar OpenAI te sturen. De dienst gebruikt die gegevens om je vraag te beantwoorden en het voorstel aan je voorkeuren aan te passen.

- Bij een recept gaat het om je wens, porties, ingrediënten, hoeveelheden, gekozen voorraad en smaak. Actieve eetvoorkeuren kunnen ook uitgesloten producten, informatie over allergieën en op grond van etiketten uitgesloten producten bevatten.
- Bij een kookvraag kunnen ook het recept, de actieve en afgeronde stappen, timers, recente berichten en het vorige voorstel meegaan. Voor een bijgerecht kan de app daarnaast gegevens over andere gerechten en een selectie uit je kookboek meesturen.
- Bij import gaat de ingevoerde of herkende tekst zonder weblinks mee. Bij een gedeeld ChatGPT-gesprek kan dat de hele gesprekstekst zijn. Deel alleen wat je mag delen en verwijder privégegevens vooraf.

De receptenservice bewaart geen kookvragen of antwoorden in een eigen receptenarchief. De dienst vraagt OpenAI om de antwoorden niet als opvraagbare gesprekken op te slaan. OpenAI kan voor misbruikcontrole standaard tot 30 dagen inhoud bewaren, of langer als dat wettelijk verplicht is. OpenAI gebruikt API-invoer en -uitvoer standaard niet voor modeltraining. [Gegevensverwerking door OpenAI](https://developers.openai.com/api/docs/guides/your-data)

Kies **Doorgaan zonder AI** als je geen gegevens naar de receptenservice wilt sturen. Je kunt je voorraad beheren en bestaande recepten en timers gebruiken. Via **Kookboek → Privacy en AI → Toestemming intrekken** stop je nieuwe AI-verzoeken en zet je automatische chatherkenning uit. Dit werkt voor toekomstige verzoeken. De verwerking van eerdere verzoeken wordt hiermee niet teruggedraaid.

## Installatiecontrole en gebruikslimieten

Apple App Attest controleert je app-installatie. De receptenservice gebruikt Google Cloud Run en Firestore voor het afhandelen en beveiligen van verzoeken. De dienst bewaart per installatie een afgeleide installatiecode, publieke verificatiesleutel, verificatietellers, tijdstippen en gebruiksaantallen om misbruik en herhaalde verzoeken te voorkomen en de limieten toe te passen. De privésleutel blijft op je toestel. De installatiecode wordt niet als onderdeel van je kookvraag naar OpenAI gestuurd.

De tellers worden bij gebruik bijgewerkt. De registratie heeft geen automatische vervaldatum en wordt niet gewist door de app te verwijderen. Google Cloud kan technische verzoekgegevens zoals IP-adres, tijdstip, route en status in servicelogboeken verwerken. [Privacy bij Google Cloud](https://cloud.google.com/terms/cloud-privacy-notice)

## Links en delen via iCloud

Bij het lezen van een gedeelde link maakt je iPhone contact met de bronwebsite. Die kan technische gegevens van je bezoek ontvangen. Iedereen met een openbare deellink kan mogelijk de inhoud zien. Trek de link zo nodig bij de bron in. Directe verwerking van nieuw gedeelde gesprekken zet je uit via **Kookboek → Importinstellingen → Voortaan eerst vragen**.

Alleen als je dit zelf inschakelt, bewaart Apple de keuken in iCloud. Een uitgenodigde kookmaat die toegang krijgt, kan onder meer je recepten, varianten, kookgeschiedenis, voorraad, weekbon, stappen en timers bekijken en aanpassen. Je eigen voorkeuren, invoer in het Atelier, gesprekken en importwachtrij worden niet als onderdeel van de keuken gedeeld. Een recept kan wel iets over je voorkeuren laten zien. Bespreek welke gegevens jullie willen delen. [Privacy bij Apple](https://www.apple.com/nl/privacy/)

## Gegevens beheren en verwijderen

Verwijder lokale gegevens met **Verwijder app** op je iPhone. Beheer eerst het delen via het kookboek. Als eigenaar kun je **Keuken uit iCloud verwijderen** kiezen. Als deelnemer kun je de keuken verlaten. Kopieën die iemand eerder heeft gemaakt en reservekopieën kunnen blijven bestaan. Je beheert je iCloud-reservekopieën bij Apple.

Mail [pavement.gaming@gmail.com](mailto:pavement.gaming@gmail.com) voor inzage, correctie, verwijdering, bezwaar of een vraag over je gegevens. Vermeld geen medische gegevens of geheime sleutels. Er is geen account waarmee we een installatie op naam kunnen opzoeken. We gebruiken je e-mailadres en bericht om je verzoek en eventuele vervolgvragen af te handelen. Je kunt ook vragen eerdere correspondentie te wissen of een klacht indienen bij je privacytoezichthouder.

Deze pagina staat op GitHub. Bij het openen geldt ook de [privacyverklaring van GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

[Hulp bij PanTango](./support.md)

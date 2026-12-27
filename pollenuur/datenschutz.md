# Datenschutzerklärung von PollenZeit

PollenZeit ist eine iPhone-App von Tom van der Spek. Du kannst ohne PollenZeit-Konto einen Ort in Deutschland, in Österreich, in der Deutschschweiz, in Luxemburg, in Liechtenstein, im europäischen Teil der Niederlande oder in Flandern wählen und die Pollenvorhersage ansehen. Dein Tagebuch bleibt auf deinem iPhone. Du kannst selbst eine Kopie anlegen.

App und Widget laden regionale Dateien für Pollen und Luftqualität über Cloudflare Pages. Für die Wettervorhersage übermittelt die iPhone-App die gerundeten Koordinaten eines Ortes, einer Region oder eines Kartenpunkts an Apple Wetter. Du kannst die Standortfreigabe ausgeschaltet lassen.

Die Grundfunktionen sind kostenlos. Wenn du dich für **PollenZeit Plus** entscheidest, läuft dein Abo über den App Store. Dein iPhone vergleicht die Zeitfenster für deine Routinen.

Direkt zu [So verwaltest du deine Daten](#so-verwaltest-du-deine-daten), [Kontakt und deine Rechte](#kontakt-und-deine-rechte) oder [Hilfe zu PollenZeit](hilfe.md).

## Was bleibt auf deinem iPhone?

**Tagebuch.** Wenn du das Tagebuch nutzt, speichert die App die von dir eingetragenen Daten, Zeitpunkte von Beschwerden, Bewertungen, Symptome und Notizen. Diese Gesundheitsdaten liegen in einer separaten Datei mit iOS-Dateischutz, die vom Backup ausgeschlossen ist. PollenZeit gibt dein Tagebuch weder an den Entwickler noch an das Widget oder die Wetter- und Pollendienste weiter. Deine Einträge bleiben erhalten, bis du sie oder die App löschst. Danach kann der Entwickler sie nicht wiederherstellen. Auf Wunsch enthält eine Tagesbewertung auch die zum Zeitpunkt des Eintrags verfügbaren stündlichen Vorhersagen je Pollenart mit den zugehörigen Uhrzeiten. Der Ort wird dabei nicht im Tagebuch gespeichert.

**Export und Wiederherstellung.** Du bestimmst den Zeitraum und den Speicherort der unverschlüsselten JSON-Kopie. Wähle „Auf meinem iPhone“, wenn die Datei auf deinem Gerät bleiben soll. Andere Dateidienste können die Kopie online speichern. Schütze die Kopie und lösche sie separat, wenn du sie nicht mehr brauchst. Bei der Wiederherstellung liest die App die ausgewählte Datei auf deinem iPhone und ergänzt nach deiner Bestätigung nur fehlende Tage.

**Einstellungen.** Die App merkt sich deinen festen Ort, Favoriten, eigene Bezeichnungen, ausgewählte Pollenarten und Mitteilungseinstellungen. Vom Planer speichert sie das Zeitfenster und die Dauer, aber keinen ausgewählten Tag. Um wiederholte Warnungen zu begrenzen, merkt sich die App auch, ob der Schwellenwert zuletzt erreicht war und wann sie dich gewarnt hat. Die Einstellungen bleiben erhalten, bis du sie änderst oder die App löschst. Je nach iOS-Einstellungen können sie in einem Backup enthalten sein.

**Plus-Routinen.** Dein iPhone speichert den Namen der Aktivität, die Wochentage, das Zeitfenster, die Dauer, die gewählten Orte mit Koordinaten und deine Einstellungen zum Regen. Die Routinen liegen in einer separaten Datei mit iOS-Dateischutz außerhalb des Backups. Sie bleiben auf deinem iPhone, bis du sie oder die App vollständig löschst. Wenn du dein Abo auf einem anderen Gerät wiederherstellst, werden die Routinen nicht übertragen. Auch das Widget und die Apple Watch erhalten deine Routinen nicht.

**Geplanter Spaziergang.** Wenn du einen Spaziergang speicherst, schreibt die App den gewählten Ort mit seinen Ortskoordinaten, Datum, Uhrzeit, Dauer und Pollenarten in eine Datei mit iOS-Dateischutz außerhalb des Backups. Du kannst einen Spaziergang speichern, ersetzen oder löschen. Die App entfernt den Plan beim Start dieses Spaziergangs oder bei der ersten Prüfung nach der geplanten Endzeit. Eine automatisch ermittelte Region lässt sich nicht als Spaziergang speichern. Dein iPhone vergleicht die Pollenbelastung an zwei Orten anhand der regionalen Dateien auf dem Gerät. Eine gekoppelte Apple Watch erhält die weiter unten beschriebene Zusammenfassung.

**Rückblick.** Damit du auf deinen letzten Spaziergang zurückblicken kannst, speichert die App Start- und Endzeit vorübergehend in einer separaten geschützten Datei außerhalb des Backups. Der Rückblick ist bis zu 24 Stunden nach dem Ende verfügbar. Nur wenn du selbst deine Beschwerden festhältst, legt die App im Tagebuch eine Notiz ohne Ortsangabe für den Starttag an. Sie bleibt dort, bis du sie änderst, den Eintrag löschst oder die App löschst. Beim Export des Tagebuchs ist die Notiz enthalten, wenn der Starttag in den ausgewählten Zeitraum fällt.

**Widget und Vorhersage.** App und Widget teilen sich auf deinem iPhone den festen Ort, deine Auswahl an Pollenarten, die letzte Pollenvorhersage und die regionalen Dateien für Pollen und Luftqualität. Diese Dateien sind vom Backup ausgeschlossen. Neue Daten ersetzen die bisherigen. Bei Verbindungsproblemen kann die App die zuletzt abgerufene örtliche Pollenvorhersage bis zu 24 Stunden lang verwenden. Das Widget selbst ruft nur die regionale Datei ab.

## Wie funktionieren Ortssuche, Pollen- und Wettervorhersage?

**Ortswahl.** Beim ersten Start entscheidest du, ob du deinen aktuellen Standort verwenden oder selbst einen Wohnort auswählen möchtest. PollenZeit speichert deine Wahl auf deinem iPhone. Die Regionseinstellung deines iPhones bestimmt die ersten Vorschläge und bei sofortiger Standortverfolgung auch deinen festen Ort. Für Deutschland ist das Berlin, für Österreich Wien, für die Schweiz Zürich, für Belgien Antwerpen, für Luxemburg die Stadt Luxemburg (Luxembourg), für Liechtenstein Vaduz und für alle anderen Regionen Utrecht.

**Ortssuche.** Ab zwei Buchstaben durchsucht dein iPhone während der Eingabe die bearbeiteten Listen mit Orten, Gemeinden und Stadtteilen aus Deutschland, Österreich, der Deutschschweiz, Luxemburg, Liechtenstein, den Niederlanden und Flandern von [GeoNames](https://www.geonames.org/export/) unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Bei jedem Ergebnis steht das Länderkürzel. Du kannst auch DE, AT, CH, LU, LI, NL oder BE hinter den Ortsnamen schreiben. Deine Suchanfrage bleibt auf dem iPhone und funktioniert ohne Internet, auch wenn du die Ortssuche über die Karte öffnest. Wenn du einen Ort auswählst, kann die App das Wetter für diesen Ort abrufen. Wenn du dir einen Kartenpunkt ansiehst, bleibt dein fester Ort unverändert.

**Pollen und Luftqualität.** App und Widget laden die benötigten Dateien über HTTPS von Cloudflare Pages. Sie enthalten bearbeitete Stundenwerte aus [Copernicus CAMS ENSEMBLE](https://doi.org/10.24381/a4005cee) unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Dein iPhone wählt den Modellpunkt aus und berücksichtigt deine Pollenarten auf dem Gerät. Die Dateianfrage enthält weder den Suchbegriff noch Koordinaten, Ortsnamen oder ausgewählte Pollenarten. Auch für Plus verwendet die App diese regionalen Dateien. Für Orte in mehreren Regionen kann sie mehrere Dateien laden. Name und Zeitplan deiner Routine werden dabei nicht übertragen.

- Für die Niederlande und Flandern gibt es eine gemeinsame Datei unter `/v2/low-countries.bin`.
- Deutschland ist in vier Gebiete aufgeteilt. Die Dateien heißen `/v3/de-nw.bin` für den Nordwesten, `/v3/de-ne.bin` für den Nordosten, `/v3/de-sw.bin` für den Südwesten und `/v3/de-se.bin` für den Südosten. Für einen deutschen Ort genügt in der Regel eine Datei von etwa 2,5 MB. Beim Vergleich von Orten in verschiedenen Gebieten können mehrere Dateien nötig sein. Die Deutschlandkarte lädt alle vier.
- Für Luxemburg und Südwestdeutschland lädt die App dieselbe Datei `/v3/de-sw.bin`. Liechtenstein und die Deutschschweiz teilen sich `/v4/ch-de.bin`.
- Für Österreich gibt es eine eigene Datei unter `/v4/at.bin`.

**Cloudflare.** Zur Auslieferung erhält Cloudflare deine IP-Adresse und die angeforderte Internetadresse. Am Dateinamen erkennt Cloudflare, welches Gebiet die Datei abdeckt. Bei einer gemeinsamen Datei geht aus dem Namen nicht hervor, welches der beiden Länder du ausgewählt hast. Cloudflare kann außerdem technische Verbindungsdaten für den Betrieb und die Sicherheit des Dienstes verarbeiten. PollenZeit setzt bei diesem Download keine Cookies oder eigenen Analysewerkzeuge ein. Weitere Informationen findest du in der [Datenschutzerklärung von Cloudflare](https://www.cloudflare.com/de-de/privacypolicy/). Wenn du die App löschst, bleiben etwaige Protokolldateien bei Cloudflare davon unberührt.

**Apple Wetter.** Die iPhone-App ruft über WeatherKit Temperatur, Niederschlagswahrscheinlichkeit, Wetterlage, Wind und UV-Index ab. Apple bekommt dafür gerundete Koordinaten. Dein Tagebuch, deine Pollenarten und deine persönlichen Bezeichnungen werden dabei nicht übertragen. Die App hält die Wetterwerte vorübergehend im Arbeitsspeicher. PollenZeit speichert sie nicht in einer Datei auf deinem iPhone. [Apple erläutert die Nutzung von Standortdaten durch WeatherKit](https://developer.apple.com/weatherkit/).

- **Fester Ort.** Die App rundet die Ortskoordinaten auf zwei Nachkommastellen. Auch ein Siri-Kurzbefehl oder die Planung der Morgenmeldung kann die Vorhersage aktualisieren.
- **Aktuelle Region.** Wenn du die Funktion unterwegs nutzt, rundet dein iPhone die Koordinaten der Region auf eine Nachkommastelle.
- **Karte.** Die App verwendet einen festen Kartenpunkt in der Nähe des gewählten Ortes. Mit aktivierter Windebene kann sie pro Aktualisierung die Koordinaten von bis zu 24 festen Punkten je Gebiet verwenden, in Flandern bis zu 14.
- **Plus-Routinen.** Wenn du Vorschläge aufrufst oder aktualisierst, kann die App die Wettervorhersage für die gewählten Orte abrufen. Apple Wetter erhält die auf zwei Nachkommastellen gerundeten Ortskoordinaten. Name, Wochentage, Uhrzeiten, Dauer und Regenobergrenze der Routine bleiben auf deinem iPhone.

Für Wind, UV-Index und Luftqualität wählt dein iPhone einen festen Kartenpunkt im Umkreis von etwa 45 km um den ausgewählten Ort. Wenn du über einen Quellenlink eine externe Website öffnest, verarbeitet diese deinen Besuch gemäß ihrer eigenen Datenschutzerklärung.

## Wie prüft die App mein Plus-Abo?

Apple wickelt Käufe und Verlängerungen über den App Store ab. In Versionen mit Plus kann PollenZeit beim Öffnen über StoreKit Preise abrufen und deinen Zugang prüfen, auch wenn du nichts gekauft hast. Bei **Käufe wiederherstellen** kann Apple dich bitten, dich anzumelden.

Anhand der von Apple bestätigten Daten prüft die App, welches Abo du hast, wann es abläuft und ob Apple den Kauf widerrufen oder ersetzt hat. Falls Apple eine Zahlungsfrist einräumt, prüft die App auch deren Enddatum. PollenZeit hält das Ergebnis im Arbeitsspeicher. Die App fragt keine Zahlungskartendaten ab und übermittelt beim Abruf von Pollen- und Wetterdaten keine Kaufinformationen.

Bei einem Abo erstellt Apple eine Abonnenten-ID für dich und den Entwickler. Über Berichte des App Store kann der Entwickler Angaben zum Abo und zu deinem Land oder deiner Region einsehen. Apple kann auch Informationen zu Käufen und Rückerstattungen bereitstellen. PollenZeit verknüpft diese Angaben weder mit deinem Tagebuch noch mit deinen Routinen.

Wenn du die App löschst, läuft dein Abo weiter. Deine Einkaufsstatistik bei Apple bleibt bestehen. Weitere Informationen findest du unter [App Store und Datenschutz](https://www.apple.com/legal/privacy/data/de/app-store/).

## Wann nutzt PollenZeit deinen Standort?

Beim ersten Start fragt PollenZeit nur dann nach der Standortfreigabe, wenn du auf **Aktuellen Standort verwenden** tippst. Mit deiner Erlaubnis passt **Meinem Standort folgen** die Vorhersage, den Planer, die Karte und den Kalender an deine aktuelle Region an. Dein fester Ort bleibt gespeichert. Du kannst die Einstellung später unter **Heute → Unterwegs** ändern. **Unterwegs warnen** ist anfangs ausgeschaltet und nutzt deinen Standort, um dich bei der Ankunft in einer anderen Region warnen zu können. Du kannst beide Optionen unabhängig voneinander ein- und ausschalten.

PollenZeit gleicht die von iOS gemeldete Position auf deinem iPhone mit vereinfachten Kartengrenzen ab. Die App speichert deinen genauen Standort nicht. Danach verwendet sie das ermittelte Gebiet und deine gerundeten Regionskoordinaten. Für den Regionsnamen sucht dein iPhone innerhalb dieses Gebiets den Ort, der den auf 0,1 Grad gerundeten Koordinaten am nächsten liegt. Die Pollenvorhersage stammt aus dem Rasterfeld deiner Region. Ist die App im Vordergrund, kann Apple Wetter die gerundeten Regionskoordinaten erhalten. Außerhalb der unterstützten Gebiete zeigt die App deinen festen Ort an.

Mit **Auch im Hintergrund** und der Standortfreigabe **Immer** kann iOS größere Ortswechsel auch bei geschlossener App melden. Die App kann dann die regionale Datei aktualisieren und die regionale Pollenbelastung auf deinem iPhone mit deinem Schwellenwert vergleichen. PollenZeit speichert keine Route. Für Warnungen im Hintergrund kann die zuletzt ermittelte Region mit gerundeten Koordinaten und Zeitstempel im geschützten Zwischenspeicher liegen. Nach einem Neustart verwendet die App diese Region nur, wenn sie vor höchstens sechs Stunden gespeichert wurde. Schaltest du die Hintergrundfunktion aus, löscht die App diese Datei.

## Apple Karten, Siri und Mitteilungen

Apple Karten stellt die Hintergrundkarte bereit und kann Daten über den angezeigten Kartenausschnitt verarbeiten. Die App enthält vereinfachte Grenzen von Natural Earth. Die Grenze der Deutschschweiz beruht auf einer Bearbeitung der [Sprachgebiete 2020, Gemeindestand 01.01.2026](https://statistik.admin.ch/de/themen/raeumliche-analysen/raeumliche-gliederungen) (© Bundesamt für Statistik, BFS). Für Luxemburg und Liechtenstein nutzt die App vereinfachte Grenzen von [geoBoundaries](https://www.geoboundaries.org/). Die Daten stammen vom INSPIRE Geoportal Luxembourg (CC0) und für Liechtenstein von © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) über Wambacher. Die bearbeitete Grenze Liechtensteins steht unter der [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) und kann über die Karteninformationen geteilt werden. Dein iPhone berechnet die Farbfläche und vergleicht die Orte auf dem Gerät. Weitere Informationen findest du unter [Apple Karten und Datenschutz](https://www.apple.com/legal/privacy/data/de/apple-maps/).

Wenn du Siri nutzt, kann Apple je nach deinen Einstellungen deine Anfrage verarbeiten. Eine Antwort kann deinen festen Ort oder eine Pollenart nennen. Für den Kurzbefehl **Beschwerden erfassen** musst du dich auf dem Gerät authentifizieren. Die App meldet zurück, ob der Zeitpunkt hinzugefügt wurde. Deine Tagesbewertung und deine Notizen bleiben im Tagebuch. Weitere Informationen findest du unter [Siri und Datenschutz](https://www.apple.com/legal/privacy/data/de/ask-siri-dictation/).

Dein iPhone plant die Mitteilungen auf dem Gerät. Je nach Einstellungen können ein Ortsname, eine Pollenart oder eine Belastungsstufe auf dem Sperrbildschirm sichtbar sein. Die optionale Erinnerung an einen gespeicherten Spaziergang nennt die Startzeit und enthält weder eine Pollenvorhersage noch einen Ortsnamen.

## Spaziergang auf dem Sperrbildschirm

**Live-Aktivität.** Wenn du einen Spaziergang startest, erhält iOS den Ortsnamen, Start- und Endzeit und die berechneten Belastungsstufen für die kommenden Stunden. Der Ortsname, die Stufe und die verbleibende Zeit können auf dem Sperrbildschirm und in der Dynamic Island erscheinen. Die Aktivität erhält keine Koordinaten oder Tagebuchdaten. Die App verwendet die Vorhersage für den Startort und zeichnet keine Route auf. Die Anzeige kann nach dem Ende sichtbar bleiben, bis du die App wieder öffnest.

## Apple Watch und Zifferblatt

Wenn du PollenZeit auf einer gekoppelten Apple Watch installierst, sendet das iPhone über WatchConnectivity eine Zusammenfassung an deine Uhr. Sie enthält den Namen deines festen Ortes, die erwarteten Belastungsstufen je Stunde, soweit verfügbar die wichtigste Pollenart je Stunde, die Zeitangaben und deinen Schwellenwert für Mitteilungen. Bei einem gespeicherten Spaziergang kommen Ortsname, Startdatum, Startzeit und Dauer hinzu. Dein aktueller Standort, Koordinaten, die vollständige Auswahl an Pollenarten, der Rückblick und dein Tagebuch werden nicht übertragen.

Die Watch-App und die Komplikation teilen sich auf der Uhr eine geschützte Datei außerhalb des Backups. Eine neue Zusammenfassung ersetzt die vorherige. Die Stundenwerte gelten 24 Stunden nach dem Abruf auf dem iPhone als veraltet. Ein geplanter Spaziergang verschwindet zur geplanten Endzeit oder wenn die Uhr die Löschung empfangen hat. Die vorherigen Daten können bis zur nächsten Synchronisierung in der Datei bleiben. Die Uhr merkt sich separat, ob du die Pollenwarnung aktiviert hast. Der Name deines festen Ortes kann auf dem Zifferblatt erscheinen.

## So verwaltest du deine Daten

- **Standort ausschalten.** Tippe unter **Heute** auf den Ortsnamen und wähle **Unterwegs**. Schalte **Meinem Standort folgen** und **Unterwegs warnen** aus. Du kannst den Zugriff auch unter **Einstellungen → Datenschutz & Sicherheit → Ortungsdienste → PollenZeit** entziehen. Die Vorhersage für deinen festen Ort bleibt verfügbar.
- **Mitteilungen und Widgets anpassen.** Über die Glocke unter **Heute** kannst du die Morgenmeldung und die Warnung bei einem Anstieg ausschalten. In den iPhone-Einstellungen kannst du die Vorschau von Mitteilungen anpassen. Widgets kannst du vom Bildschirm entfernen.
- **Geplanten Spaziergang löschen.** Tippe unter **Heute** oder im **Planer** beim gespeicherten Spaziergang auf den Papierkorb und wähle **Spaziergang und Erinnerung löschen**. Bereits gespeicherte Tagebuchnotizen kannst du separat bearbeiten oder löschen.
- **Spaziergang beenden.** Tippe in der App oder in der Live-Aktivität auf **Spaziergang beenden**. Du kannst Live-Aktivitäten für PollenZeit auch in den iPhone-Einstellungen deaktivieren.
- **Apple Watch anpassen.** Schalte auf der Uhr die **Pollenwarnung** aus oder entferne die Komplikation vom Zifferblatt. Wenn du die Übertragung beenden möchtest, entferne PollenZeit auch von deiner Uhr.
- **Abo verwalten.** Wähle **Heute → PollenZeit Plus → Abo verwalten**. Nach der Kündigung bleiben deine gespeicherten Routinen auf dem iPhone.
- **Routinen bearbeiten oder löschen.** Öffne **Heute → PollenZeit Plus**. Tippe bei der Routine auf die drei Punkte und wähle **Bearbeiten** oder **Löschen**. Nach Ablauf des Abos kannst du deine Routinen unter **Heute → Pollenbelastung jetzt → Gespeicherte Routinen** weiterhin ansehen und löschen. Bestätige mit **Löschen**. Das Löschen einer Routine hat keinen Einfluss auf dein Abo.
- **Favoriten löschen.** Tippe in der Ortsauswahl erneut auf den Stern, um einen Favoriten und deine eigene Bezeichnung zu entfernen. In bereits gespeicherten Routinen bleibt der Ort erhalten. Wähle einen anderen Ort, um deinen festen Ort zu ändern.
- **Tagebuch bearbeiten oder löschen.** Öffne den Eintrag im **Tagebuch**. Ändere ihn und tippe auf **Speichern** oder wähle **Eintrag löschen → Löschen**. Um die lokalen App-Daten auf deinem iPhone zu löschen, lösche die App dort vollständig. Beim Auslagern oder Entfernen vom Home-Bildschirm bleiben Daten erhalten.

## GitHub und Gmail

Die App enthält keine Werbung und keine eingebauten Analysewerkzeuge von Drittanbietern. Die Hilfe und die Datenschutzerklärung in der App funktionieren offline. Die Website von PollenZeit nutzt GitHub. Wenn du eine solche Seite besuchst, kann GitHub unter anderem deine IP-Adresse, Browserdaten und die besuchte Seite verarbeiten. Weitere Informationen findest du in der [Datenschutzerklärung von GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Wenn du dem Entwickler eine E-Mail schreibst, erhält er über Gmail deine E-Mail-Adresse, den Inhalt deiner Nachricht und etwaige Anhänge, um deine Frage zu beantworten. Wie lange der Schriftwechsel benötigt wird, hängt von der Bearbeitung deiner Anfrage und möglicher Rückfragen ab. Bitte sende keine medizinischen Angaben, Tagebuchnotizen, genauen Standortdaten, Kaufbelege oder Zahlungsdaten. Du kannst per E-Mail um Löschung des Schriftwechsels bitten. Weitere Informationen findest du in der [Datenschutzerklärung von Google](https://policies.google.com/privacy?hl=de).

Cloudflare, Apple, GitHub und Google können Daten außerhalb des Europäischen Wirtschaftsraums verarbeiten. Über internationale Datenübermittlungen und Schutzmaßnahmen informieren die jeweiligen Datenschutzerklärungen, darunter die [Datenschutzrichtlinie von Apple](https://www.apple.com/de/legal/privacy/).

## Kontakt und deine Rechte

Bei Datenschutzfragen und Anliegen zu PollenZeit erreichst du **Tom van der Spek** unter [pavement.gaming@gmail.com](mailto:pavement.gaming@gmail.com).

Du kannst Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung oder Übertragung deiner Daten verlangen. Du kannst auch Widerspruch einlegen. Welche Rechte gelten, hängt von der jeweiligen Verarbeitung ab. Beruht die Verarbeitung auf deiner Einwilligung, kannst du diese jederzeit widerrufen. Die Rechtmäßigkeit der Verarbeitung bis zum Widerruf bleibt davon unberührt. Dein lokales Tagebuch kannst du selbst auf dem iPhone verwalten.

Weitere Informationen findest du in der [Datenschutz-Grundverordnung (DSGVO)](https://eur-lex.europa.eu/eli/reg/2016/679/oj/deu). Du kannst dich auch bei einer zuständigen Datenschutzaufsichtsbehörde beschweren, zum Beispiel an deinem Wohnort. In den Niederlanden ist dies die [Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl/nl/zelf-doen/privacyrechten/klacht-over-gebruik-persoonsgegevens?qa=Klacht).

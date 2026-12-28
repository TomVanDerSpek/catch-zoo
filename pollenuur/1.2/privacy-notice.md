# PollenUur privacy policy

PollenUur is an iPhone app by Tom van der Spek. You can choose a place and see the pollen forecast without creating a PollenUur account or giving the app access to your location. Coverage includes Croatia, Bosnia and Herzegovina, Montenegro, Albania, Kosovo, Slovakia, Serbia, Hungary, North Macedonia, Czechia, Slovenia, Malta, the European Netherlands, Belgium, Germany, Austria, the German-, French- and Italian-speaking areas of Switzerland, Luxembourg, Liechtenstein, Italy, San Marino, Vatican City, Andorra, metropolitan France including Corsica, and Monaco.

Your diary stays on your iPhone. You can make your own copy. The app and widget download regional pollen and air quality files from Cloudflare Pages. For weather forecasts, the iPhone app sends Apple Weather the rounded coordinates of a place, region or point on the map.

The basic features are free. If you choose **PollenUur Plus**, the App Store manages your subscription. Your iPhone compares time slots for your routines.

## What stays on your iPhone?

**Diary.** If you use the diary, the app saves the dates, times of symptoms, scores, symptoms and notes you enter. It keeps this health information in a separate file protected by iOS and excluded from backups. PollenUur does not share your diary with the developer, the widget or the weather and pollen services. Your entries stay on your iPhone until you delete them or delete the app. The developer cannot recover them afterwards. If you enable this option, your daily score also includes the hourly forecasts for each pollen type available at the time and the hours they cover. The diary does not record your location with the forecast.

**Export and restore.** You choose the date range and where to save your unencrypted JSON copy. Choose **On My iPhone** to keep it on your device. Other file services may store your copy online. Keep the copy secure and delete it separately when you no longer need it. To restore entries, the app reads the file you choose on your iPhone. Once you confirm, it adds only the missing days.

**Preferences.** The app remembers your default place, favourites, personal labels, pollen types and notification settings. For the Planner, it saves your time window and duration but leaves out the day you chose. To limit repeat alerts, it also records whether the last level reached your threshold and when it sent an alert. Your preferences remain until you change them or delete the app. Depending on your iOS settings, backups may include them.

**Plus routines.** Your iPhone stores the activity name, days of the week, time window, duration, chosen places and their coordinates, and your preferences for rain. The app keeps your routines in a separate file protected by iOS and excluded from backups. They stay on your iPhone until you delete them or delete the app completely. Restoring your subscription on another device does not transfer your routines. The widget and your Apple Watch do not receive them.

**Walk plan.** When you save a walk, the app records the place you chose, its coordinates, the date, time, duration and the pollen types you selected. It stores this file under iOS file protection and excludes it from backups. You can save one walk at a time, replace it or delete it. The app clears the plan when you start the walk or the first time it checks after the scheduled end time. You cannot save a walk plan for a region that the app follows automatically. Your iPhone uses the regional pollen files to compare pollen levels in two places locally. A paired Apple Watch receives the summary described below.

**Your last walk.** To let you review your last walk, the app temporarily saves its start and end times in a separate protected file excluded from backups. You can review the walk for up to 24 hours after it ends. Only if you choose to log your symptoms does the app add a note to your diary for the day you set off. The note contains no location. It stays there until you edit it, delete the entry or delete the app. A diary export that covers the day of your walk includes the note.

**Widget and forecast.** On your iPhone, the app and widget share your default place, selected pollen types, the latest pollen forecast and the regional pollen and air quality files. These files are excluded from backups. New data replaces the previous data. If the connection fails, the app can use the last local pollen forecast for up to 24 hours after it downloaded it. The widget itself requests only the file for the area containing your default place.

## How do place searches, pollen forecasts and weather work?

**Choosing a place.** When you first open the app, you can select **Use my current location** or **Choose my home town**. PollenUur remembers your choice on your iPhone. Your iPhone’s region setting determines the initial suggestions and, if you start following your location straight away, your default place.

The defaults are Zagreb for Croatia, Sarajevo for Bosnia and Herzegovina, Podgorica for Montenegro, Tiranë for Albania, Prishtinë for Kosovo, Bratislava for Slovakia, Beograd for Serbia, Budapest for Hungary, Скопје for North Macedonia, Praha for Czechia, Ljubljana for Slovenia, Valletta for Malta, Antwerpen for Belgium, Berlin for Germany, Wien for Austria, Zürich for Switzerland, Luxembourg for Luxembourg, Vaduz for Liechtenstein, Roma for Italy, Paris for France, Monaco for Monaco, Andorra la Vella for Andorra, San Marino for San Marino, Città del Vaticano for Vatican City and Utrecht for all other regions. If the app is in German, the default for Italy is Bozen. In Italian, the default for Switzerland is Lugano. In French, the defaults are Brussels for Belgium and Genève for Switzerland.

**Searching for places.** Once you type two letters, your iPhone searches the local lists of towns, villages, hamlets and neighbourhoods as you type. PollenUur adapted these lists from [GeoNames](https://www.geonames.org/export/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). They cover the countries and regions listed above. In Malta the search covers all 68 municipalities in six districts, including Gozo and Comino. The grouping of Slovenia’s 212 municipalities into 12 statistical regions follows the [Statistical Office of the Republic of Slovenia (SURS)](https://www.stat.si/obcine/sl/).

Each result shows a country code. You can also type BA, ME, AL, XK, SK, RS, HU, MK, HR, CZ, SI, MT, NL, BE, DE, AT, CH, LU, LI, IT, FR, MC, AD, SM or VA after a place name. BE covers all of Belgium. CH covers the German-, French- and Italian-speaking municipalities. FR covers metropolitan France including Corsica. IT includes South Tyrol, which has its own map and calendar. Your search stays on your iPhone and works offline, even if you open the search from the map. When you select a place, the app may fetch the weather for it. Viewing a point on the map leaves your default place unchanged.

**Pollen and air quality.** The app and widget download regional files over HTTPS from Cloudflare Pages. Several areas share files.

- North Macedonia uses one file, `/v18/mk.bin`, for every place and the whole map.
- Hungary uses one file, `/v17/hu.bin`, for every place and the whole map.
- Serbia uses one file, `/v16/rs.bin`, for every place and the whole map.
- Slovakia uses one file, `/v15/sk.bin`, for every place and the whole map.
- Kosovo uses one file, `/v14/xk.bin`, for every place and the whole map.
- Albania uses one file, `/v13/al.bin`, for every place and the whole map.
- Montenegro uses one file, `/v12/me.bin`, for every place and the whole map.
- Bosnia and Herzegovina uses one file, `/v11/ba.bin`, for every place and the whole map.
- A place in Croatia uses one file, `/v10/hr-w.bin` in the west or `/v10/hr-e.bin` in the east. The map of Croatia uses both.
- **Czechia** uses `/v9/cz.bin`.
- **Slovenia** uses `/v8/si.bin`.
- **Malta, Gozo and Comino** share `/v7/it-sw.bin` with south-western Italy, including Sicily.
- The Netherlands, Flanders and Brussels share `/v2/low-countries.bin`. German-speaking Belgium, Luxembourg and south-western Germany share `/v3/de-sw.bin`.
- Germany has four files under `/v3/`, one each for the north-west, north-east, south-west and south-east. One file of about 2.5 MB covers a single place. Comparing places may require a second file. The German map uses all four.
- Austria uses `/v4/at.bin`. Liechtenstein and the German-, French- and Italian-speaking areas of Switzerland share `/v4/ch-de.bin`.
- One file under `/v6/` covers a single place in France. The map of metropolitan France including Corsica uses all eight files. Wallonia outside the German-speaking area shares `/v6/fr-n.bin` with northern France. Monaco shares `/v6/fr-se.bin` with south-eastern France and Corsica. Andorra shares `/v6/fr-sw.bin` with south-western France.
- South Tyrol uses `/v5/it-bz.bin`. The rest of Italy uses one of six files under `/v7/` for each place and all six for the map. San Marino shares `/v7/it-ne.bin` with north-eastern Italy. Vatican City shares `/v7/it-c.bin` with central Italy.

Cloudflare can tell which area a file covers from its name. If several areas share the file, the name does not reveal which of them you selected. The files contain adapted hourly data from [Copernicus CAMS ENSEMBLE](https://doi.org/10.24381/a4005cee) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Your iPhone selects the model grid point and applies your pollen preferences locally. The file request contains no search term, coordinates, chosen place or pollen selection. Plus uses the same files. Places in different areas may require several downloads. Requests leave out the name and schedule of your routine.

**Cloudflare.** To deliver the file, Cloudflare receives your IP address and the requested web address. It may also process technical connection data to run and secure its service. PollenUur adds no cookies or analytics to these downloads. See [Cloudflare’s privacy policy](https://www.cloudflare.com/privacypolicy/). Deleting the app does not erase any logs Cloudflare may hold.

**Apple Weather.** The iPhone app uses WeatherKit to request temperature, chance of precipitation, weather conditions, wind and UV levels. Apple receives rounded coordinates. These requests leave out your diary, selected pollen types and personal labels. PollenUur temporarily keeps weather data in memory and does not write it to a file on your iPhone. [Apple explains how WeatherKit uses location data](https://developer.apple.com/weatherkit/).

- **Default place.** The app rounds the coordinates of the place to two decimal places. A Siri shortcut or a scheduled morning update can also refresh the forecast.
- **Current region.** When you use this feature, your iPhone rounds the region’s coordinates to one decimal place.
- **Map.** The app uses a fixed point near the place you select. If you turn on the wind layer, the app may use the coordinates of up to 24 fixed points per area, up to 14 in Flanders and up to 16 in Malta.
- **Plus routines.** When you view or refresh suggestions, the app may request the weather for your chosen places. Apple Weather receives their coordinates rounded to two decimal places. The routine name, days of the week, times, duration and rain threshold stay on your iPhone.

For wind, UV and air quality, your iPhone picks a fixed map point within about 45 km of your chosen place. If you follow a source link to an external website, that site handles your visit under its own privacy policy.

## How does the app check my Plus subscription?

Apple processes purchases and renewals through the App Store. In versions with Plus, PollenUur may use StoreKit to request prices and check your access when you open the app, even if you have never made a purchase. When you select **Restore purchases**, Apple may ask you to sign in.

The app uses information verified by Apple to check your subscription plan, when it expires and whether Apple has revoked or replaced the purchase. If Apple grants a grace period, the app also checks when it ends. PollenUur keeps the result in memory. It does not ask for card details or include purchase information in pollen or weather requests.

When you subscribe, Apple creates a subscriber ID specific to you and the developer. App Store reports let the developer see subscription information and your country or region. Apple may also provide information about purchases and refunds. PollenUur does not link this information to your diary or routines.

Deleting the app leaves your subscription active and your purchase history with Apple intact. Read more about the [App Store and privacy](https://www.apple.com/legal/privacy/data/en/app-store/).

## When does PollenUur use your location?

When you first open PollenUur, it asks for location access only if you tap **Use my current location**. With your permission, **Follow my location** adjusts the forecast, Planner, map and calendar to your current region. Your default place stays saved. You can change this setting later under **Today → On the go**. **Alerts on the go** is off by default. It uses your location to alert you when you arrive in another region. You can switch these two options on and off independently.

On your iPhone, PollenUur checks the position reported by iOS against simplified map boundaries. The app does not store your exact position. It then uses only the area it identified and your regional coordinates rounded to 0.1 degrees. Your iPhone finds the nearest place to those rounded coordinates within the area and uses its name for the region. The pollen forecast comes from the model grid cell for your region. While the app is open in the foreground, Apple Weather may receive the rounded regional coordinates. Outside the areas covered, the app shows your default place.

If you enable **Also in the background** and set location access to **Always**, iOS may report significant changes in your location while the app is closed. The app can then update the shared file and compare regional pollen levels with your threshold on your iPhone. PollenUur does not record your route. For background alerts, it may keep the most recent rounded region and a timestamp in a protected cache. When the app restarts, it uses that region only if it was saved within the last six hours. Turning off background alerts deletes this file.

## Apple Maps, Siri and notifications

Apple Maps provides the base map and may process information about the area you view. Your iPhone calculates the colour overlay and compares places locally. Read more about [Apple Maps and privacy](https://www.apple.com/legal/privacy/data/en/apple-maps/).

The app includes simplified boundaries from Natural Earth. The Swiss language boundaries are adapted from [Sprachgebiete 2020, municipalities as of 1 January 2026](https://statistik.admin.ch/de/themen/raeumliche-analysen/raeumliche-gliederungen) (© Swiss Federal Statistical Office, BFS). The app uses simplified [geoBoundaries](https://www.geoboundaries.org/) data for Luxembourg and Liechtenstein. The sources are INSPIRE Geoportal Luxembourg (CC0) and, for Liechtenstein, © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) via Wambacher. You can share the adapted boundary of Liechtenstein from the map information panel under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

**Serbia.** We simplified the [boundary](https://www.openstreetmap.org/relation/1741311) using data from © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), dated 26 December 2026 at 08:29 UTC. Place names and coordinates come from © [GeoNames](https://www.geonames.org/export/). From the map information screen you can share the adapted boundary under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) and the place list under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**North Macedonia.** We simplified the [boundary](https://www.openstreetmap.org/relation/53293) using data from © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). You can share the adapted boundary from the map information screen under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Place names and coordinates come from © [GeoNames](https://www.geonames.org/export/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We filled in missing municipal codes and corrected outdated ones using data from EuroGeographics / Regional IM Working Group - Europe via [geoBoundaries](https://www.geoboundaries.org/api/current/gbOpen/MKD/ADM2/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). The grouping of 80 municipalities into eight statistical regions follows the [State Statistical Office, 2024](https://www.stat.gov.mk/publikacii/2024/Godishnik_Regioni_2024_kor.pdf#page=13).

**Hungary.** We simplified the [boundary](https://www.openstreetmap.org/relation/21335) using data from © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). The map of Austria uses the same data for the border with Hungary. You can share the adapted boundary from the map information screen under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Place names and coordinates come from © [GeoNames](https://www.geonames.org/export/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Slovakia.** We simplified the [boundary](https://www.openstreetmap.org/relation/14296) using data from © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). The border with Austria comes from the public domain map by [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/). You can share the adapted boundary from the map information screen under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Place names and coordinates come from © [GeoNames](https://www.geonames.org/export/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Kosovo.** The [boundary](https://www.openstreetmap.org/relation/2088990) and the division into 38 municipalities and 7 districts use data from © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) via [Geofabrik](https://download.geofabrik.de/europe/kosovo.html), dated 27 December 2026. Place names and coordinates come from these data and from © [GeoNames](https://www.geonames.org/export/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can share the simplified boundary and the adapted place list separately from the map information screen under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

The [national boundary of Albania](https://www.openstreetmap.org/relation/53292) and its coastline are simplified from data by © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) via [Geofabrik](https://download.geofabrik.de/europe/albania.html), dated 27 December 2026. Place names and coordinates come from © [GeoNames](https://www.geonames.org/export/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We used boundaries from the same OpenStreetMap data to assign municipalities and counties. You can share the adapted boundary and the place list separately from the map information screen under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

The [national boundary of Montenegro](https://www.openstreetmap.org/relation/53296) and its coastline are simplified from data by © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) via [Geofabrik](https://download.geofabrik.de/europe/montenegro.html), dated 27 December 2026. Place names and coordinates come from © [GeoNames](https://www.geonames.org/export/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We used boundaries from the same OpenStreetMap data to assign municipalities. You can share the adapted boundary and the place list separately from the map information screen under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

The [national boundary of Bosnia and Herzegovina](https://www.openstreetmap.org/relation/2528142) and its coastline are simplified from data by © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) via [Geofabrik](https://download.geofabrik.de/europe/bosnia-herzegovina.html), dated 27 December 2026. Place names and coordinates come from © [GeoNames](https://www.geonames.org/export/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We used boundaries from the same OpenStreetMap data to assign municipalities and cantons. You can share the adapted boundary and the place list separately from the map information screen under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Croatia’s [national boundary](https://www.openstreetmap.org/relation/214885) and the coastlines of the mainland and islands are simplified from data by © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) via [Geofabrik](https://download.geofabrik.de/europe/croatia.html), dated 27 December 2026. You can share the adapted outline from the map information panel under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Czechia’s [national boundary](https://www.openstreetmap.org/relation/51684) is simplified from data by © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), downloaded on 28 December 2026. You can share the adapted outline from the map information panel under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Slovenia’s [national boundary](https://www.openstreetmap.org/relation/218657) and coastline are simplified from data by © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) via [Geofabrik](https://download.geofabrik.de/europe/slovenia.html), dated 27 December 2026. You can share the adapted outline from the map information panel under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

For Malta, PollenUur uses the simplified coastlines of the islands. For Andorra, it uses the adapted [national boundary](https://www.openstreetmap.org/relation/9407). Both datasets come from © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) via Geofabrik for [Malta](https://download.geofabrik.de/europe/malta.html) and [Andorra](https://download.geofabrik.de/europe/andorra.html), dated 26 December 2026. You can share these boundaries from the map information panel under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

For France, the app uses an adapted [IGN ADMIN EXPRESS boundary via La Manufacture des lamas](https://www.data.gouv.fr/datasets/contours-france) dated 2 July 2026 under Licence Ouverte 2.0 and the [list of municipalities from DINUM and Insee](https://geo.api.gouv.fr/decoupage-administratif/communes). The adapted boundary of Monaco comes from © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) via [Geofabrik](https://download.geofabrik.de/europe/monaco.html), dated 26 December 2026. You can share it from the map information panel under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

For Brussels and Wallonia, including German-speaking Belgium, the app uses data from © Nationaal Geografisch Instituut (NGI) and Statbel via [belgica](https://github.com/pieterjanscheir/belgica) (© 2026 Pieter-Jan Scheir). The adapted boundaries of Italy, South Tyrol, San Marino and Vatican City and the Italian municipal codes come from [© Istat, 1 January 2026](https://www.istat.it/notizia/confini-delle-unita-amministrative-a-fini-statistici-al-1-gennaio-2018-2/). PollenUur simplified the boundaries from both sources under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

If you use Siri, Apple may process your request depending on your settings. A reply may mention your default place or a pollen type. The **Log symptoms** shortcut requires authentication on your device. The app tells you whether it logged the symptoms. Your daily score and notes stay in your diary. Read more about [Siri and privacy](https://www.apple.com/legal/privacy/data/en/ask-siri-dictation/).

Your iPhone schedules notifications locally. Depending on your settings, your Lock Screen may show a place name, pollen type or level. The optional reminder for a saved walk shows the departure time and leaves out the pollen forecast and place name.

## Walks on the Lock Screen

**Live Activity.** When you start a walk, iOS receives the place name, start and end times and calculated pollen levels for the next few hours. Your Lock Screen and Dynamic Island may show the place name, pollen level and time left. The Live Activity receives no coordinates or diary data. The app uses the forecast for your starting point and does not track your route. The card may stay visible after the walk until you reopen the app.

## Apple Watch and watch face

If you install PollenUur on a paired Apple Watch, your iPhone sends a summary to your watch via WatchConnectivity. It includes the name of your default place, hourly forecast levels, the leading pollen type for each hour where available, timestamps and your alert threshold. For a saved walk, it also includes the place name, departure date and time, and duration. Your current location, coordinates, full selection of pollen types, walk review and diary stay on your iPhone.

The Watch app and complication share a protected file on your watch that is excluded from backups. Each new summary replaces the previous one. Hourly values are considered out of date 24 hours after your iPhone fetched them. A walk plan disappears from the screen at its scheduled end time or once your watch receives the deletion. The previous data may remain in the file until the next sync. Your watch separately remembers whether you enabled threshold alerts. The name of your default place may appear on the watch face.

## Managing your data

- **Turn off location access.** In **Today**, tap the place name and choose **On the go**. Turn off both **Follow my location** and **Alerts on the go**. You can also revoke access in **Settings → Privacy & Security → Location Services → PollenUur**. Your default place forecast remains available.
- **Change notifications and widgets.** Tap the bell in **Today** to turn off the morning alert and alerts for rising pollen levels. Adjust notification previews in your iPhone settings. You can remove widgets from your screen.
- **Delete a walk plan.** In **Today** or **Planner**, tap the bin next to the saved walk and choose **Delete walk and reminder**. You can edit or delete a saved diary note separately.
- **End a walk.** Tap **Stop walk** in the app or the Live Activity. You can also turn off Live Activities for PollenUur in your iPhone settings.
- **Change your Apple Watch settings.** Turn off **Threshold alert** on your watch or remove the complication from the watch face. To stop transfers, remove PollenUur from the watch as well.
- **Manage your subscription.** Go to **Today → PollenUur Plus → Manage subscription**. If you cancel, your saved routines stay on your iPhone.
- **Edit or delete routines.** Open **Today → PollenUur Plus**. Tap the three dots next to a routine and choose **Edit** or **Delete**. After your subscription ends, you can still view and delete routines under **Today → Current pollen level → Saved routines**. Tap **Delete** to confirm. Deleting a routine leaves your subscription unchanged.
- **Remove favourites.** Tap the star again in the place picker to remove a favourite and its personal label. Previously saved routines keep the place. To change your default place, choose another one.
- **Edit or delete diary entries.** Open the entry in **Diary**. Make your changes and tap **Save**, or choose **Delete entry → Delete**. To erase the app’s local data from your iPhone, delete the app completely. Offloading it or removing it from the Home Screen leaves the data on your device.

## GitHub and Gmail

The app has no adverts or built-in third-party analytics. In-app help and this privacy policy work offline. PollenUur’s website uses GitHub. If you visit a page there, GitHub may process information including your IP address, browser details and the page you visited. See the [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

If you email the developer, he receives your email address, message and any attachments through Gmail so he can reply. He keeps the correspondence for as long as needed to deal with your enquiry and any follow-up questions. Please leave out medical information, diary notes, your precise location, purchase receipts and payment details. You can email the developer to ask him to delete the correspondence. See [Google’s privacy policy](https://policies.google.com/privacy?hl=en).

Cloudflare, Apple, GitHub and Google may process data outside the European Economic Area. Their privacy policies, including [Apple’s privacy policy](https://www.apple.com/legal/privacy/), explain international transfers and safeguards.

## Contact and your rights

For privacy questions or requests about PollenUur, contact **Tom van der Spek** at [pavement.gaming@gmail.com](mailto:pavement.gaming@gmail.com).

You can ask to access, correct, erase or transfer your data or to restrict how it is processed. You can also object to processing. The rights that apply depend on how your data is used. If processing is based on your consent, you can withdraw it at any time. This does not affect the lawfulness of processing before you withdrew consent. You can manage your local diary on your iPhone.

Read more about [your rights under the GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng). You can also lodge a complaint with your supervisory authority. In the Netherlands, this is the [Dutch Data Protection Authority](https://autoriteitpersoonsgegevens.nl/en/submitting-a-tip-off-or-a-complaint-to-the-ap?qa=Klacht).

# WalkingPad Bediening

Een lichtgewicht, zelfstandige webapplicatie (`index_15.html`) om **KingSmith WalkingPad** loopbanden en loopbanden met standaard **FTMS (Fitness Machine Service)** via **Web Bluetooth** direct vanuit de browser te bedienen.

## Belangrijkste functies

* **Bluetooth-verbinding & automatische herverbinding**
  * Ondersteunt zowel het KingSmith WalkingPad-protocol (`0xFE00` met `0xFE01` notificaties en `0xFE02` write) als standaard FTMS (`0x1826` met `0x2ACD` treadmill data, `0x2AD9` control point en `0x2AD4` snelheidsbereik).
  * Probeert bij het opstarten automatisch te verbinden met een eerder gekoppeld apparaat (`navigator.bluetooth.getDevices()`) en herstelt onbedoeld verbroken verbindingen automatisch tot maximaal 10 pogingen met oplopende wachttijd.
* **Snelheids- en modusbediening**
  * Schakel tussen **Standby**, **Handmatig** en **Automatisch**.
  * Start en stop de loopband met prioriteit voor stopcommando's en een commandowachtrij met rustpauze (`160 ms`) om de loopband soepel aan te sturen.
  * Stel de doelsnelheid in via de schuifregelaar, `−` en `+` knoppen, of snelkeuzeknoppen in stappen van **0,5 km/u** (standaard) of **0,1 km/u** (fijn).
* **Live sessie-uitlezing & grafiek**
  * Toont live snelheid (`km/u`), tijd, afstand (`km`), stappen en geschatte energie (`kcal`).
  * Inklapbare **Live grafiek** (`<canvas>`) met het snelheidsverloop tijdens de huidige sessie.
  * **Status & Laatst opgeslagen sessie** om de huidige staat of de laatst opgeslagen sessie (`0xA7`) op te vragen.
* **Automatisch stoppen bij doel**
  * Stel optionele limieten in voor stoptijd (minuten), calorieën (`kcal`) of aantal stappen; de band stopt automatisch zodra een ingesteld doel wordt bereikt.
* **Aanpasbare sneltoetsen**
  * In- en uitschakelbaar via **Logboek en sneltoetsen** en opgeslagen in `localStorage` (`walkingpad_shortcuts_v1`).
  * Standaardtoetsen: `ArrowUp` (sneller), `ArrowDown` (langzamer), `s` (start band) en `Spatiebalk` (stop band). Houd `Shift` ingedrukt voor fijne stappen van `0,1`.
* **Thema & zwevend venster (Document Picture-in-Picture)**
  * Schakel tussen **Auto** (systeemvoorkeur), **Licht** en **Donker** thema (met opslag in `walkingpad_theme_v1`).
  * Klik op **Zwevend** om het bedieningspaneel in een compact **Document Picture-in-Picture**-venster te openen en bij sluiten netjes terug te plaatsen.

## Vereisten en gebruik

* **Browser:** Een browser met ondersteuning voor **Web Bluetooth** en **Document Picture-in-Picture**, zoals **Google Chrome** of **Microsoft Edge** (desktop).
* **Gebruik:**
  1. Sluit de KS-Fit-app op je telefoon volledig af (de loopband accepteert doorgaans maar één actieve BLE-verbinding tegelijk).
  2. Open `index_15.html` in Chrome of Edge (bij voorkeur via `http://localhost` of `https://`, aangezien Web Bluetooth een veilige context vereist).
  3. Klik op **Verbinden** en kies je WalkingPad / loopband in het Bluetooth-venster.

## Technische notities

* Alles zit in één enkel HTML-bestand zonder externe build-stappen of frameworks.
* Het ingebouwde logboek onder **Logboek en sneltoetsen** toont uitgaande en binnenkomende FTMS- en KingSmith-frames, foutmeldingen en verbindingsgebeurtenissen.

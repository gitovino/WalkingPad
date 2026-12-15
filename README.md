# WalkingPad Bediening

Een lichtgewicht **Web Bluetooth**-afstandsbediening in het Nederlands voor **KingSmith WalkingPad**-loopbanden (`index.html`), met ondersteuning voor het KingSmith-protocol (`0xFE00`) en het standaard Fitness Machine Service-protocol (**FTMS** `0x1826`), automatische stopdoelen, aanpasbare sneltoetsen, een live snelheidsgrafiek, een 3D-meewandelweergave en een zwevend venster (**Document Picture-in-Picture**).

## Belangrijkste functies

* **Web Bluetooth-verbinding:** Maakt rechtstreeks vanuit de browser verbinding met je WalkingPad, inclusief automatisch herverbinden bij een onbedoelde onderbreking en het automatisch verbinden met eerder gekoppelde apparaten wanneer ondersteund.

* **Dubbele protocolondersteuning:** Werkt met KingSmith (`0xFE00` / `0xFE01` / `0xFE02`) én standaard FTMS (`0x1826`).

* **Soepele bandbesturing:** Starten en stoppen van de band, wisselen tussen *Handmatig*, *Automatisch* en *Standby*, stapgrootte kiezen (`0,5` of `0,1`), schuifregelaar, snelkeuzeknoppen en sneltoetsen.

* **Aanpasbare & uitschakelbare sneltoetsen:** Schakel sneltoetsen in of uit en stel voor *Sneller*, *Langzamer*, *Start band* en *Stop band* je eigen toetsen in (automatisch bewaard in `localStorage` met knop om de standaardtoetsen te herstellen).

* **Live telemetrie:** Toont actuele snelheid, tijd, afstand, stappen en geschatte energie (kcal).

* **Automatisch stoppen bij doel:** Stel optionele limieten in voor stoptijd (minuten), calorieën (kcal) of stappen om de loopband automatisch te stoppen zodra een doel wordt bereikt.

* **Apparaatvoorkeuren & sessiestatus:** Lees de huidige staat of laatst opgeslagen sessie uit en pas ondersteunde voorkeuren aan (zoals maximumsnelheid, startsnelheid, starttype, gevoeligheid, display, eenheden, kinderslot en apparaatdoelen).

* **Live grafiek & 3D wandeling:** Uitklapbare modules voor het snelheidsverloop tijdens de sessie en een 3D-omgeving (*Berglandschap*, *Stad* of *Bosroute*) die reageert op snelheid en stappen.

* **Zwevend venster (PiP):** Open een compact venster via Document Picture-in-Picture met uit- en inklapbare 3D wandeling.

* **Logboek en foutmeldingen:** Toont communicatie met de loopband, verbindingsmeldingen en eventuele scriptfouten direct in de interface.

## Vereisten en gebruik

1. **Ondersteunde browser:** Gebruik een browser met Web Bluetooth en Document Picture-in-Picture (zoals Google Chrome of Microsoft Edge op desktop).

2. **Enkele verbinding:** Sluit de KS-Fit-app op je telefoon volledig af voordat je verbindt; de loopband accepteert doorgaans maar één actieve BLE-verbinding tegelijk.

3. **Starten:** Open `index.html` via een lokale webserver of via `https://` (Web Bluetooth vereist een veilige context, behalve op `localhost`).

4. **Verbinden:** Klik op **Verbinden**, kies je WalkingPad in het Bluetooth-venster en start de band.

## Standaard sneltoetsen

| Toets | Actie | 
| ----- | ----- | 
| `↑` / `↓` | Doelsnelheid verhogen of verlagen met de gekozen stapgrootte (instelbaar via *Logboek en sneltoetsen*) | 
| `Shift` + gekozen snelheidstoets | Doelsnelheid fijner aanpassen (`±0,1`) | 
| `S` | Band starten (instelbaar via *Logboek en sneltoetsen*) | 
| `Spatiebalk` | Band stoppen (instelbaar via *Logboek en sneltoetsen*) | 

## Disclaimer

Dit project is onafhankelijk ontwikkeld en niet officieel verbonden aan KingSmith of WalkingPad. Gebruik de loopband altijd veilig en controleer de fysieke omgeving en noodstopvoorzieningen tijdens het lopen.
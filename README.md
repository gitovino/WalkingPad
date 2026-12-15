# WalkingPad Bediening

Een lichtgewicht **Web Bluetooth**-afstandsbediening in het Nederlands voor **KingSmith WalkingPad**-loopbanden, inclusief ondersteuning voor het KingSmith-protocol (`0xFE00`) en het standaard Fitness Machine Service-protocol (**FTMS** `0x1826`), automatische stopdoelen, een live snelheidsgrafiek, een 3D-meewandelweergave en een zwevend venster (**Document Picture-in-Picture**).

In deze repository vind je ook een interactieve layout-showcase (`walkingpad-layout-mockups.html`) waarmee je moderne ontwerpen en het zwevende PiP-venster live kunt testen.

## Belangrijkste functies

- **Web Bluetooth-verbinding:** Maakt rechtstreeks vanuit de browser verbinding met je WalkingPad zonder native app op de computer.
- **Dubbele protocolondersteuning:** Werkt met KingSmith (`0xFE00` / `0xFE01` / `0xFE02`) én standaard FTMS (`0x1826`).
- **Soepele bandbesturing:** Starten en stoppen van de band, wisselen tussen *Handmatig*, *Automatisch* en *Standby*, stapgrootte kiezen (`0,5` of `0,1`), schuifregelaar, snelkeuzeknoppen en sneltoetsen (`↑`/`↓`, `Shift` + `↑`/`↓`, `S`, `Spatie`).
- **Live telemetrie:** Toont actuele snelheid, tijd, afstand, stappen en geschatte energie (kcal).
- **Automatisch stoppen bij doel:** Stel optionele limieten in voor stoptijd (minuten), calorieën (kcal) of stappen.
- **Apparaatvoorkeuren & sessiestatus:** Lees de huidige staat of laatst opgeslagen sessie uit en pas ondersteunde voorkeuren aan (zoals maximumsnelheid, startsnelheid, starttype, gevoeligheid, display, eenheden en kinderslot).
- **Live grafiek & 3D wandeling:** Uitklapbare modules voor het snelheidsverloop tijdens de sessie en een 3D-omgeving (*Berglandschap*, *Stad* of *Bosroute*) die reageert op snelheid en stappen.
- **Zwevend venster (PiP):** Open een compact venster via Document Picture-in-Picture met uit- en inklapbare 3D wandeling.
- **Interactieve layout-mockups:** Vergelijk *Modern Glass Cockpit*, *Crisp Bento Studio* en *Zwevend PiP* inclusief licht/donker thema, wireframe-grid en wandelsimulatie.

## Vereisten en gebruik

1. **Ondersteunde browser:** Gebruik een browser met Web Bluetooth en Document Picture-in-Picture (zoals Google Chrome of Microsoft Edge op desktop).
2. **Enkele verbinding:** Sluit de KS-Fit-app op je telefoon volledig af voordat je verbindt; de loopband staat doorgaans maar één actieve BLE-verbinding tegelijk toe.
3. **Starten:** Open de HTML-pagina via een lokale webserver of via `https://` (Web Bluetooth vereist een veilige context, behalve op `localhost`).
4. **Verbinden:** Klik op **Verbinden**, kies je WalkingPad in het Bluetooth-venster en start de band.

## Bestanden in dit project

- `index.html` (of je actuele versie zoals `index_8.html`): De Web Bluetooth-bediening voor de WalkingPad.
- `walkingpad-layout-mockups.html`: Interactieve layout-mockups (*Modern Glass Cockpit*, *Crisp Bento Studio* en *Zwevend PiP*) met live simulatie.
- `README.md`: Deze projectdocumentatie.

## Sneltoetsen

| Toets | Actie |
| :--- | :--- |
| `↑` / `↓` (of `+` / `-`) | Doelsnelheid verhogen of verlagen met de gekozen stapgrootte |
| `Shift` + `↑` / `↓` | Doelsnelheid fijner aanpassen (`±0,1`) |
| `S` | Band starten |
| `Spatie` | Band stoppen |

## Disclaimer

Dit project is onafhankelijk ontwikkeld en niet officieel verbonden aan KingSmith of WalkingPad. Gebruik de loopband altijd veilig en controleer de fysieke omgeving en noodstopvoorzieningen tijdens het lopen.
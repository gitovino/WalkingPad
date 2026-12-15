# WalkingPad Bediening

Web Bluetooth-afstandsbediening in de browser voor **KingSmith WalkingPad**-loopbanden (zoals de `KS-HD-A1P`), met ondersteuning voor zowel **FTMS (`0x1826`)** als het **KingSmith WalkingPad-protocol (`0xFE00`)**.

## Functies

* **Starten, stoppen en snelheid regelen:** Met schuifregelaar, snelkeuzeknoppen, fijn- of standaardstap (`0,1` of `0,5`) en sneltoetsen.
* **Sneltoetsen:** `↑` / `↓` (of `+` / `-`) voor snelheid (met `Shift` voor `±0,1`), `S` om te starten en `Spatiebalk` om direct te stoppen.
* **Zwevend venster (Picture-in-Picture):** Compacte weergave om de loopband tijdens werk of kijken erbij te houden in ondersteunde browsers (Chrome / Edge).
* **Automatisch stoppen bij doel:** Stel lokaal een limiet in op tijd (minuten), calorieën of stappen.
* **Voorkeuren & sessie-info (`0xFE00`):** Beschikbaar wanneer het loopbandmodel de KingSmith `0xFE00`-service blootstelt. Bij FTMS-only modellen (zoals `KS-HD-A1P`) werkt de kernbediening en auto-stop via FTMS en de browser.

## Gebruik op GitHub Pages

1. Plaats `index.html` (en eventueel `README.md`) in de hoofdmap van je GitHub-repository.
2. Ga in GitHub naar **Settings → Pages** en kies de branch (meestal `main` / `/ (root)`).
3. Open de gepubliceerde HTTPS-URL in **Chrome** of **Edge** (Web Bluetooth vereist een veilige `https://`-verbinding).
4. Sluit de KS Fit-app op je telefoon eerst volledig af, aangezien de loopband meestal maar één actieve Bluetooth-verbinding tegelijk toestaat.

# Café d’Amour
Personal, independent mobile coffee companion for the KRUPS Harmony EA5088E0. English/French; 25 fixed recipes, 40 bilingual love notes, one local favorites list, custom recipes, machine care and offline PWA.

## GitHub Pages deployment
1. Make a new repository, for example `cafe-damour`. Free public GitHub Pages normally requires a public repository/site: the source and built-in greetings are publicly readable. Do not use personal secrets. Do not upload to a public repository if privacy is required.
2. Unzip this package and upload the **contents** (index.html, app.js, recipes.js, style.css, sw.js, manifest.webmanifest, assets folder and README) to the root of the repository.
3. Commit to the main branch. In Settings > Pages, select Deploy from a branch, main, / (root), then Save. Open the URL once GitHub confirms deployment.
4. On iPhone open the URL in Safari, Share > Add to Home Screen. On Android open it in Chrome and use Install app / Add to Home screen.
5. Open online once to populate the offline cache. External manufacturer videos and manuals require internet.

## Local development
Run `python -m http.server 8000` in this directory and visit http://localhost:8000. Service workers do not run on file:// URLs. No server, external API or build dependencies are required. When publishing an update, increment the service worker cache version.

## Important limits
The app is an instructional companion, not a machine controller. Temperature levels refer to brewing, not automated milk temperature. Steaming time is a manually adjustable reminder; use a thermometer for target temperature and stop steam manually. Syrup, water, ice, and milk are added manually. The cold drinks use standard hot brewing. The guided preparation starts with the coffee selector. The guide uses a real control-panel photo with an indicative dial position and button highlights; verify the actual volume dispensed. Ingredients remain on the recipe page. Recipe target volumes are selected/measured on the physical machine, not sent to it. Coffee volume ranges are from matching series documentation and should be checked against actual dispensing. Photos are generated illustrations of drinks. The default recipe volumes and proportions are suggested formulations, not manufacturer recipes. A favorites list, creations and settings are stored in each device's browser; backups can be exported and imported between devices. They do not synchronize automatically. The 40 greetings are generic affectionate messages, randomly selected on each opening, without consecutive repeats. French is the default on new devices; the user’s saved language choice is respected. The app's user data is not sent anywhere by the app.

## Sources
- Exact-model manufacturer specifications: https://www.krups.de/p/harmony-kaffeevollautomat-ea5088e0/7211419988
- Exact model support: https://www.krups.es/instructions-for-use/Productos/Bebidas/Cafetera-Superautom%C3%A1tica/harmony-cafetera-espresso-automatica-4-bebidas-negro/csp/7211419988
- Matching KRUPS 8020012664 manual mirror: https://manuals.plus/krups/8020012664-intensity-harmony-serenity-manual
- Matching series coffee volumes and settings: https://manuals.plus/m/800feb5c1a414b0d6608d1c4da2e2adfb76123414ffa597bf9d7707796a4c65e_optim.pdf
- KRUPS steam nozzle: https://www.youtube.com/watch?v=l183q1ZUlDM
- KRUPS descale: https://www.youtube.com/watch?v=2ZeN8lFdivY

Check the official quick-start guide before using care functions. The full official PDF link was not directly retrievable in the research environment, so model specifications were cross-checked with matching manual text and KRUPS videos. Test installation on actual iPhone/Android before relying on it.
Hidden troubleshooting: from Menu, tap the app title five times within three seconds. This is a local guide with no password or connection to machine diagnostics.

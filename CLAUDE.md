# RouteFast Planner

PWA-navigatie voor DHL-bezorgers. Laadt de PDF-laadlijst, zoekt de adressen op
via PDOK, berekent de route via OSRM en navigeert met MapLibre op
OpenFreeMap-tiles. Draait als website en, via Capacitor, als iOS-app.

Live: https://fastroute.vercel.app
Repo: https://github.com/wvte/fastroute
Eigenaar: Wessel, DHL-bezorger en student Logistiek Management in Zwolle.

## Wat de app wel en niet doet

RouteFast is een **sequentiële navigator, geen routeplanner**. De DHL-volgorde
is leidend en wordt niet herschikt. Kernfunctie: tik op "Klaar" of kom dichtbij
genoeg, en je wordt naar het volgende adres gestuurd.

Twee uitzonderingen, allebei bewust:

- **.1/.2/.3-pakketten** (`repositionFreeStops`) worden laat in DHL's
  sorteerproces tussengevoegd en staan daardoor vaak geografisch fout. Deze
  klanten hebben geen tijdslot, dus een 0.1 mag naar een 45.1.
- **900-serie** (`insertOverflowStops`), overloop-pakketten zonder eigen plek
  in de route. Zonder invoegen belanden ze achteraan en rijd je ervoor terug.

**Niet opnieuw inbouwen:** algemene route-optimalisatie van de gewone stops.
Die zat er tot build 45 in, draaide op hemelsbrede afstanden en kon een rit
slechter maken terwijl hij winst meldde. Verantwoord pas met een echte
routeserver die met rijtijden rekent. De code ervoor is in build 53 verwijderd
en staat in de git-historie (`git show fb9761b`, build 45 en eerder).

## Bestanden

De repo is de bron van waarheid.

| Bestand | Wat |
|---|---|
| `index.html` | de hele app: markup, stijl en logica in één bestand |
| `sw.js` | service worker, offline kaart-cache. `CACHE_VERSION` bumpen bij elke build |
| `icon.png`, `gps-icon.png` | app-icoon en de GPS-pijl |
| `capacitor.config.json`, `package.json`, `scripts/` | iOS-wrapper, zie IOS-BUILD.md |
| `.github/workflows/ios-ipa.yml` | bouwt de IPA bij elke push naar main |

In OneDrive staat nog een kopie (`Claude Projecten/RouteFast Planner`) met
`RouteFast.html` als oude master en `fastroute-deploy/index.html`. Die zijn
sinds build 53 niet meer leidend. Werk in de repo.

## Deployen

```bash
git clone https://github.com/wvte/fastroute.git
# wijzig index.html
git commit -am "Build NN: korte omschrijving" && git push
```

Vercel zet elke push naar `main` binnen een minuut live, en de workflow bouwt
een nieuwe IPA. Bij een nieuwe build drie dingen gelijktrekken:

1. het buildnummer in de comment bovenaan `index.html` (daar leest de
   iOS-build de app-versie uit, hoofdletter B in "Build NN")
2. `CACHE_VERSION` in `sw.js`
3. de regel onderaan het instellingenpaneel

**Vanuit de bus zonder pc:** open github.com/wvte/fastroute op je telefoon,
tik `index.html`, het potlood, wijzig, commit. Vercel zet het live.

## Techniek

- MapLibre GL JS 4.7.1 met OpenFreeMap-tiles, geen API-sleutel nodig
- OSRM voor routes en afslag-voor-afslag aanwijzingen
- PDOK voor Nederlandse adressen, Nominatim als terugval
- PDF.js leest de laadlijst
- Overpass voor de snelheidslimiet

### Dingen die je moet weten voor je iets wijzigt

- **OSRM is de gratis gedeelde demoserver.** Die knijpt je af bij te zware of
  te veel verzoeken. Daarom: route in stukken van 25 punten
  (`osrmRouteChunked`), een timeout op elke externe aanroep (`fetchT`),
  busy-vlaggen tegen opstapelende aanroepen (`rebuildBusy`, `navLineBusy`) en
  een oplopende wachttijd na mislukkingen (`navBackoffUntil`). Haal daar niets
  weg zonder vervanging.
- **Een busy-guard mag een aanroep nooit laten verdwijnen.** Onthoud hem
  (`navLineAgain`) of laat de trigger intact. Zie build 47.
- **Afvinken doet geen netwerkaanroep.** `trimRouteInfo()` rekent het restant
  lokaal door; `canTrimRouteInfo()` weigert als de volgorde gewijzigd is. Laat
  `afterStopChange()` niet weer ongeclausuleerd `rebuildRoute()` aanroepen.
- **De geocode-cache is één gedeeld object in het geheugen** (`_geocache`) met
  een gedebouncede schrijfactie. Vijf workers parallel die elk de hele
  localStorage lazen en terugschreven overschreven elkaar. `adminClearCache()`
  moet `_geocache = null` zetten.
- **Tijdens een pinch worden de kaartmarkers verborgen** (`.map-pinch`). Bij
  100 stops staan er 200+ DOM-elementen op de kaart en MapLibre schrijft daar
  elk frame een transform naar.
- **De laadlijst heeft twee indelingen.** Sinds oktober 2026 staat de ritkop op
  élke pagina; de parser groepeert op ritnummer plus datum en de
  rolcontainercode is optioneel. Beide indelingen worden ondersteund.

### Testen zonder telefoon

Er draait geen browser in de meeste sandboxes, maar Chrome plus Playwright
werkt wel, en pdf.js kun je lokaal uit npm halen (`pdfjs-dist@3.11.174`) in
plaats van van de CDN. Vervang de maplibre-scripttag door een stub, laad
`index.html` als bestand, voer een echte laadlijst-PDF in via `#file` en lees
`state.rides` uit. Daarmee is build 53 gecontroleerd: 17 ritten, 1152
pakketten, geen runtime-fouten, exact dezelfde uitkomst als build 52.

## Ontwerp (sinds build 53)

- Rustige neutrale vlakken. De kleur zit in de inhoud, niet in de chrome.
- **DHL rood** is de primaire actie en verder niets. **DHL geel** betekent één
  ding: hier sta je nu. Groen betekent afgerond.
- De kop is op elk scherm hetzelfde donkere paneel, net als de navigatiebalk.
  Daardoor klopt de witte iOS-statusbalk overal.
- Cijfers in mono met vaste breedte, zodat een aftellende afstand niet trilt.
  Tekst in de systeemletter. Geen hoofdletterlabels, geen vetter dan 600.
- Eén tijdnotatie (`fmtDur`: `6u 25m`) en komma's als decimaalteken (`nl()`).
- Alle maten op een raster van 4 px.
- De genummerde schijf is het vaste herkenningspunt: hetzelfde nummer als op
  het pakket, in de lijst, op de kaart en in de aankomstmelding.

## Admin

Inloggen met `wwj` / `657895`. Testmodus, meldingen wissen, profielen en cache
beheren.

## Buildgeschiedenis

Staat in de git-historie, één commit per build met een omschrijving:

```bash
git log --oneline
git show <hash>
```

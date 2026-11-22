# RouteFast als iOS-app

De iOS-app is een Capacitor-wrapper om `index.html`. Die HTML blijft de enige
bron: de PWA op Vercel en de IPA draaien op exact dezelfde code.

## Downloaden

```
https://github.com/wvte/fastroute/releases/latest/download/RouteFast.ipa
```

Die link wijst altijd naar de nieuwste build. Open hem op de MacBook of direct
op de iPhone, upload de IPA bij Signulous en installeer via de link die
Signulous teruggeeft.

De IPA heeft geen certificaat, alleen een ad-hoc handtekening. Die is nodig
omdat de binary anders geen `LC_CODE_SIGNATURE`-slot heeft en Signulous er dan
niets in kan schuiven. Signulous zet jouw certificaat erin, dus een jaar
geldig.

## Wanneer hij bouwt

Bij elke push naar `main` die `index.html`, `sw.js`, een icoon, de
Capacitor-config of de scripts raakt. Handmatig kan ook: Actions, Build iOS
IPA, Run workflow. Bouwtijd is ongeveer 5 tot 8 minuten.

Capacitor 8 gebruikt Swift Package Manager in plaats van CocoaPods, dus er is
geen `.xcworkspace` en de build gaat direct via `ios/App/App.xcodeproj`. Node
22 of hoger is vereist.

## Wat de build doet

1. `scripts/prepare-www.sh` kopieert `index.html`, `sw.js` en de iconen naar `www/`
2. `npx cap add ios` genereert het Xcode-project
3. `@capacitor/assets` maakt de app-iconen uit `icon.png`
4. `scripts/patch-ios.sh` zet in `Info.plist`:
   - locatierechten, when-in-use en always
   - `UIBackgroundModes: location`, zodat GPS doorloopt met het scherm uit
   - het versienummer uit de `Build NN`-comment bovenaan `index.html`
   - en in `AppDelegate.swift`: `isIdleTimerDisabled = true`, want
     `navigator.wakeLock` bestaat niet in een WKWebView
5. `xcodebuild` maakt een Release-build zonder certificaat
6. De `.app` wordt ad-hoc gesignd en in `Payload/` gezipt tot `RouteFast.ipa`
7. De release met tag `latest` wordt bijgewerkt

`ios/`, `www/`, `node_modules/` en `assets/` staan in `.gitignore`: die worden
elke build opnieuw gegenereerd, dus er is niets dubbel te onderhouden.

De app vraagt alleen om je locatie. Tot build 53 stonden er ook teksten voor
camera en fotobibliotheek in `Info.plist`, voor functies die de app niet heeft.
Die zijn eruit.

## Lokaal bouwen op de MacBook

```bash
npm install
npm run ios:setup      # www bouwen, ios/ genereren en patchen
npm run ios:open       # opent Xcode
```

Na een wijziging in `index.html`:

```bash
npm run ios:sync
```

## Bekend punt

MapLibre en pdf.js komen van een CDN (unpkg, cdnjs). De service worker cachet
die in de browser, maar op het `capacitor://`-scheme werken service workers
niet. De app heeft dus internet nodig bij de eerste start na een installatie.
WKWebView cachet de scripts daarna zelf. Wordt dat in de bus een probleem, dan
kunnen die twee libraries lokaal in de repo.

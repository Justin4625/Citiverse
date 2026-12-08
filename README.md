# Citiverse GO

Citiverse GO is een stempeltocht door Rotterdam voor jongeren van 11 tot 15 jaar. Je loopt met je telefoon naar echte plekken in de stad. Bij elke plek woont een Buddy die hulp nodig heeft met een digitaal probleem. Je helpt de Buddy door een minigame te spelen, en daarna krijg je een stempel. Elke plek hoort bij een van de tien digitale kinderrechten van Stichting Digital Child Rights (DCR).

Het spel is gemaakt door Groep D van de Minor Data-driven & AI Solutions (Hogeschool Rotterdam) voor Digital Child Rights. Het is een prototype: het werkt helemaal, maar het is nog niet klaar voor een grote groep spelers.

- Live versie: https://justin4625.github.io/Citiverse/ (let op de hoofdletter C, met een kleine c krijg je een 404)
- Losse rondleiding (demo): https://github.com/Justin4625/Citiverse-demo

## Op je eigen computer zetten

Het spel is gewone HTML, CSS en JavaScript. Er is geen build-stap en je hoeft niets te installeren met npm. Je hebt alleen Git en Python nodig om het te starten.

### Stap 1: Git en Python installeren

Kijk eerst of je ze al hebt. Open een terminal (Mac: Terminal, Windows: PowerShell) en typ:

```bash
git --version
python3 --version
```

Krijg je een versienummer terug, dan kun je door naar stap 2. Anders:

- Mac: typ `xcode-select --install` in de terminal. Daarmee krijg je Git en Python 3.
- Windows: installeer Git via https://git-scm.com/download/win en Python via https://www.python.org/downloads/. Vink bij Python "Add python.exe to PATH" aan. Op Windows heet het commando vaak `python` of `py` in plaats van `python3`.

Een code-editor is handig maar niet verplicht. Wij gebruikten Visual Studio Code (https://code.visualstudio.com/).

### Stap 2: De repository clonen

Ga in de terminal naar de map waar je het project wilt hebben en clone de repo:

```bash
cd ~/Documents
git clone https://github.com/Justin4625/Citiverse.git
cd Citiverse
```

Je hebt nu een map `Citiverse` met alle code, de kaart, de foto's en de stemmen erin. Het clonen kan even duren, want de kaartdata en de geluidjes zitten in de repo.

### Stap 3: Een lokale server starten

Het spel moet via een webserver draaien. Als je `index.html` dubbelklikt, werkt het niet, omdat de browser dan geen modules en kaartbestanden mag laden. Start in de map `Citiverse` daarom:

```bash
python3 -m http.server 8000
```

Laat dit venster open staan. Zolang het draait, staat het spel op je computer klaar.

### Stap 4: Het spel openen

Open in Chrome of Safari:

http://localhost:8000/?debug

Door `?debug` start het spel in testmodus. Je hoeft dan niet echt door Rotterdam te lopen: je tikt op de kaart om te lopen, en als je op een stop ver weg tikt, sta je er meteen naast. Zonder `?debug` gebruikt het spel je gps. Ben je niet in Rotterdam, dan schakelt het zelf over naar testmodus en zet het je bij Rotterdam Centraal.

Het spel is gemaakt voor een telefoon. Op een laptop kun je in Chrome de DevTools openen (F12 of Cmd+Option+I) en op het telefoon-icoon klikken. Kies dan bijvoorbeeld een breedte van 390 pixels.

### Stap 5 (optioneel): Testen op je eigen telefoon

Zet je telefoon en laptop op hetzelfde wifi-netwerk. Start de server zo dat andere apparaten erbij kunnen:

```bash
python3 -m http.server 8000 --bind 0.0.0.0
```

Zoek het IP-adres van je laptop op (Mac: Systeeminstellingen > Wi-Fi > Details, Windows: `ipconfig`) en open op je telefoon bijvoorbeeld `http://192.168.2.10:8000/?debug`. Een telefoon geeft alleen gps aan websites met https. Via je laptop werk je dus altijd in testmodus. Wil je met echte gps testen, gebruik dan de live versie op GitHub Pages.

### Stap 6 (optioneel): Je eigen live versie

De live versie draait op GitHub Pages en wordt bij elke push naar `main` vanzelf bijgewerkt. Wil je een eigen kopie online zetten:

1. Fork de repo op GitHub, of maak een nieuwe repo aan en push de code ernaartoe.
2. Ga in je repo naar Settings > Pages.
3. Kies bij Source "Deploy from a branch", branch `main` en map `/ (root)`.
4. Na een minuut of twee staat het spel op `https://<jouw-naam>.github.io/<repo-naam>/`.

Alle paden in de code zijn relatief. Houd dat zo, anders werkt het niet meer in een submap zoals `/Citiverse/`.

### Let op: de cache van de app

Het spel is een PWA: het werkt ook als app op je beginscherm en bewaart bestanden in de cache via `sw.js` (de service worker). Pas je iets aan, verhoog dan het nummer in `sw.js`:

```js
const CACHE = 'stamprally-v74';   // maak hier bijvoorbeeld v75 van
```

Doe je dat niet, dan kunnen spelers nog een oude versie zien. Voeg je een nieuw bestand toe, zet het dan ook in de lijst `SHELL` in `sw.js`. Tijdens het ontwikkelen helpt het om in Chrome DevTools bij Application > Service Workers "Update on reload" aan te zetten.

## Wat er in het spel zit en hoe het werkt

### De kaart

Je ziet een 3D-kaart van Rotterdam, een beetje zoals Pokémon GO. Jij bent de Digital Twinny, het witte poppetje in het midden. Je draait de kaart door met één vinger een rondje te slepen, en je zoomt door te knijpen met twee vingers. De gebouwen komen uit 3D Rotterdam van de gemeente. Het gebouw van elke stop krijgt de kleur van zijn thema, zodat je het van ver herkent.

Op de kaart staan tien stops. Een stop is een ronde foto op een paaltje met de Buddy ernaast. Een stop ver weg is wat kleiner en rustiger. Sta je binnen 80 meter, dan wordt de stop wakker: hij gloeit, de Buddy springt en roept "Help!". Een verzamelde stop krijgt de stempel van zijn thema.

Bovenaan zitten twee knoppen. Het logo linksboven opent **Voortgang** met je level, XP en badges. Het tandwiel rechtsboven opent **Instellingen**: de testmodus, "Stempels wissen" en de bronnen van de kaart en foto's. Onderin zit de **GO**-knop voor het stempelboek.

### Een stop spelen

1. Loop naar een stop en tik erop. De camera duikt naar de stop en het stopscherm opent.
2. Je ziet de foto van de plek, de Buddy die zich voorstelt, wat je kunt verdienen en een "Wist je dat?" over de plek.
3. Tik op **Help <Buddy>**. De minigame begint altijd met een oefenronde: een hand en een korte tekst laten in het echte spel zien wat je moet doen. Er is geen uitlegscherm vooraf.
4. Na "Je snapt het!" begint het echte spel. Er zit geen tijdsdruk in de spellen en niets hoeft te scrollen.
5. Na afloop krijg je XP en vertelt de Buddy een geheim: een tip over jouw digitale recht.
6. Tik op **Stempel pakken**. De stempel landt in je boek en je Twinny kleurt een stukje bij in de kleur van dat thema. Na alle tien stempels heeft je Twinny alle kleuren.

Tik je op een stop die ver weg ligt, dan zie je wel het stopscherm, maar de knop wordt **Route naar <stop>**. Spelen kan alleen op de plek zelf.

### De tien stops en minigames

| Stop | Recht (thema) | Buddy | Minigame | Zo speel je het |
| --- | --- | --- | --- | --- |
| Rotterdam Centraal | Privacy | Privy | Wat hebben ze nodig? | Vier formulieren op het station (wifi, fietsenstalling, gevonden voorwerpen, treinkaartje-app). Vink alleen aan wat echt nodig is. |
| Markthal | Fair | Fairy | Koopjesjacht | Je hebt €30 en een boodschappenlijstje. Bij elke kraam kies je tussen twee aanbiedingen en lees je de kleine letters met een vergrootglas. |
| Kubuswoningen | Freedom | Freely | Moderator | Reacties onder Freely's livestream komen een voor een binnen. Laat staan of haal weg, Freely legt elke keuze uit. |
| Erasmusbrug | Everybody | Every | Iedereen over de brug | Herschrijf een bericht tot drie heel verschillende Rotterdammers het snappen. |
| Rechtbank | Rules | Ruly | Kruisverhoor | Verzamel bewijs bij getuigen en roep "Bezwaar!" als Sanne iets zegt wat niet klopt. |
| Euromast | Opinion | Opiny | Overtuig de stad | Een debat met kaarten. Speel sterke argumenten en trek het publiek naar jouw kant. |
| Het Park | Healthy | Healy | Ontsnap uit de app | Zet in een nep-app vijf trucjes uit (autoplay, eindeloos scrollen enzovoort) terwijl pop-ups je terug proberen te lokken. |
| Politiebureau | Safe | Safy | Nep of echt? | Berichten komen binnen in de meldkamer. Tik Nep of Echt en bouw een reeks op. |
| Stadhuis | Active | Acty | Pitch in de raad | Pitch een idee voor je buurt aan drie raadsleden en haal 2 van de 3 stemmen. |
| Centrale Bibliotheek | Chances | Chancy | Jij bent het algoritme | Een echt klein AI-model kiest sollicitanten en slaat iedereen uit Zuid over. Jij repareert het model. |

Alle teksten per stop (Buddy, rol, intro, "Wist je dat?", geheim) staan in `js/stops.js`. De spellen staan in `js/games/`, elk in een eigen bestand.

### Het stempelboek (GO-knop)

Bovenaan zie je een rij met alle tien stempels. Daaronder staat "Nog te doen": de stops die je nog niet hebt, met de afstand, het aantal minuten lopen en een knop **Route**. Een route is een roze lijn over de kaart naar de stop, berekend met de looproute-service van OpenStreetMap. Onderaan staat "Verzameld" met de datum van elke stempel.

### XP, levels en badges

Een minigame geeft 50 XP voor het uitspelen en tot 150 XP extra voor wat je goed had. Speel je een stop opnieuw, dan krijg je alleen het verschil met je beste score erbij. Er zijn vijf levels (Nieuwkomer, Buurtbewoner, Stadskenner, Rotterdammer, Havenbaas) en tien badges, bijvoorbeeld "Eerste stempel", "Foutloos" en "Dagtocht". Dit staat in `js/progress.js`.

### Voorlezen

Bij elk blok tekst staat een klein luidsprekertje. Tik erop en de tekst wordt in het Nederlands voorgelezen. Vaste teksten (startscherm, stopschermen, oefenrondes) zijn opgenomen met ElevenLabs en staan als mp3 in `audio/`. Al het andere leest de browser zelf voor.

### Testmodus

Zet testmodus aan via het tandwiel, of open het spel met `?debug`. De gps staat dan uit. Tik op de kaart om te lopen, tik op een stop ver weg om ernaartoe te springen. "Stempels wissen" zet je voortgang terug op nul. Met `?debug&nopractice` sla je de oefenronde over, alleen handig bij het testen.

### Privacy en opslag

Er zijn geen accounts en er is geen server. Stempels, XP en badges worden alleen op de telefoon zelf bewaard (localStorage). Het enige dat het spel naar buiten stuurt, is het begin- en eindpunt van een route, afgerond op ongeveer 10 meter.

## Hoe de code in elkaar zit

| Bestand of map | Wat erin zit |
| --- | --- |
| `index.html`, `styles.css` | De pagina en alle opmaak |
| `js/app.js` | Het startpunt: gps, testmodus, stempels ophalen, menu's |
| `js/locations.js` | De tien plekken met coördinaten, foto en fotocredit. `RADIUS_M` (80 m) is hoe dichtbij je moet zijn |
| `js/stops.js` | Alle teksten per stop en welke minigame erbij hoort |
| `js/stop.js` | Het stopscherm, de oefenronde, XP en het geheim |
| `js/games/` | De tien minigames. `index.js` koppelt een game-id aan een bestand, `guide.js` is de oefenronde, `kit.js` bevat gedeelde hulpjes |
| `js/map.js`, `js/mapStyle.js`, `js/mapData.js` | De kaart (MapLibre GL), de kleuren en het laden van stukjes kaart rond de speler |
| `js/stops3d.js`, `js/twinny3d.js`, `js/twinny.js` | De stops en de Twinny in 3D (Three.js) |
| `js/book.js`, `js/progress.js`, `js/progressView.js` | Stempelboek, XP en Voortgang |
| `js/route.js` | Looproutes via OpenStreetMap |
| `js/tts.js` | Het voorlezen |
| `js/brand.js` | Koppelt elk thema aan de Buddy, het icoon, de stempel en de kleuren van DCR |
| `js/ai.js` | Koppeling met een lokaal AI-model (Ollama), zie verderop |
| `data/` | De kaart van Rotterdam in kleine stukjes, gemaakt door `tools/bake_map.py` |
| `img/` | Foto's van de stops en de DCR-artwork in `img/dcr/` |
| `audio/` | De opgenomen stemmen, gemaakt door `tools/voices.mjs` |
| `sw.js`, `manifest.webmanifest` | Alles voor de PWA en de cache |

De kaart en Three.js worden van unpkg.com geladen, het lettertype van Google Fonts. Daarvoor is dus internet nodig.

### Iets aanpassen

**Een tekst bij een stop veranderen.** Pas `js/stops.js` aan. Heeft die tekst een opgenomen stem, dan valt het spel voor die tekst terug op de stem van de browser. Wil je weer een opgenomen stem, draai dan `node tools/voices.mjs`. Daarvoor heb je Node.js en een eigen ElevenLabs API-sleutel nodig in `~/.config/elevenlabs.key`. Zet die sleutel nooit in de repo, want de repo is openbaar.

**Een stop verplaatsen of toevoegen.** Zet de plek in `js/locations.js` (met een foto in `img/<id>.jpg`) en de teksten in `js/stops.js` onder hetzelfde id. Kies een thema dat in `js/brand.js` staat.

**Een minigame toevoegen.** Een minigame is een module met een functie `mount(element, { character, difficulty, onSite, onFinish })`. Als het spel klaar is, roept die `onFinish({ correct, total, summary })` aan, en de functie geeft een opruimfunctie terug. Registreer het spel in `js/games/index.js` en zet het id bij `game` in `js/stops.js`. Kijk naar `js/games/watNodig.js` als voorbeeld, dat is het eenvoudigste spel.

**De kaart opnieuw maken.** Alleen nodig als het speelgebied groter wordt of als 3D Rotterdam nieuwe data heeft. Uitleg staat bovenin `tools/bake_map.py`. Je hebt Python met `shapely` en `numpy` nodig.

## Lokale AI (niet in de officiële versie)

In het begin praatten de Buddies via een lokaal AI-model (Ollama, getest met Llama 3.2). Je kon ze dan vragen stellen op het stopscherm, en een paar spellen maakten extra inhoud met AI. Dat werkt alleen als het model op dezelfde laptop draait, niet op de telefoon van elke speler. Daarom zit het niet in de officiële versie. De code staat er nog wel in (`js/ai.js`). Zonder model verschijnt de knop "Stel een vraag" gewoon niet, en de spellen gebruiken hun vaste teksten.

Zelf proberen kan zo:

```bash
ollama pull llama3.2
ollama serve
python3 -m http.server 8000
```

Open daarna http://localhost:8000/?debug&model=llama3.2. Met `?ai=off` zet je het weer uit. Persoonlijke gegevens zoals telefoonnummers, e-mailadressen en postcodes worden uit een vraag gehaald voordat die naar het model gaat.

## Mogelijke vervolgstappen

Dit zijn ideeën die we zelf niet meer hebben kunnen doen, of die we bewust hebben laten liggen.

**AI op een server.** Als het AI-model op een server draait in plaats van op een laptop, kan elke speler de Buddies vragen stellen. Dan kan AI ook terug in de minigames, bijvoorbeeld een eigen stelling bedenken in het debat bij de Euromast. Daar moet wel goed over nagedacht worden: wat gebeurt er met de vragen van kinderen, en wie betaalt de server?

**Meer stops en wijken.** Nu liggen alle tien stops in en rond het centrum. Een tocht per wijk, zoals Zuid of Noord, maakt het spel ook leuk voor kinderen die niet in het centrum wonen.

**Moeilijkheid per leeftijd.** Een kind van 11 en een kind van 15 spelen nu hetzelfde spel. Alleen Nep of echt wordt moeilijker als je level stijgt. Een keuze voor leeftijd aan het begin kan de teksten en spellen beter laten passen.

**Feiten nakijken.** De feitjes in `js/stops.js` moeten nog een keer gecontroleerd worden, bijvoorbeeld via data.rotterdam.nl.

**De bibliotheek.** De Centrale Bibliotheek aan de Hoogstraat is tot ongeveer 2028 dicht voor een verbouwing. De bieb zit tijdelijk aan de Librijesteeg en daar staat de stop nu ook. De foto en de teksten gaan nog over het oude gebouw met de gele buizen.

**Kruisverhoor eenvoudiger.** Van de tien spellen is Kruisverhoor het lastigste voor de jongste spelers. Dat kan korter of met minder getuigen.

**Testen met kinderen buiten.** We hebben getest met een groep van ongeveer 15 tot 20 kinderen in Theater Zuidplein, maar nog niet met een echte tocht door de stad met gps. Ook moeten de opgenomen stemmen nog op een echte iPhone gecheckt worden.

**Voor scholen.** Een leraar zou kunnen zien hoe ver de klas is. Dat vraagt wel om accounts en een server, en daar hebben we bewust nog niet voor gekozen, zodat er geen gegevens van kinderen worden bewaard.

**Andere talen.** Het spel is nu alleen Nederlands. Een Engelse versie maakt het toegankelijk voor meer kinderen in Rotterdam.

## Artwork en bronnen

Het logo, de tien Buddies, de thema-iconen, de GO-stempels, de sterren en de achtergronden in `img/dcr/` zijn van Digital Child Rights (Drive-map "Citiverse GO"), bijgesneden en verkleind.

De kaart komt uit [3D Rotterdam](https://www.3drotterdam.nl/) © Gemeente Rotterdam (CC BY 4.0). De looproutes zijn © OpenStreetMap-bijdragers, via routing.openstreetmap.de. De stemmen zijn gemaakt met [ElevenLabs](https://elevenlabs.io/).

De foto's van de stops komen van Wikimedia Commons (bijgesneden en verkleind). De links staan bij `credit` in `js/locations.js` en in het spel onder Instellingen > Bronnen:

- Rotterdam Centraal: Hein56didden, CC BY-SA 3.0
- Markthal: DaHuzyBru, CC BY-SA 4.0
- Kubuswoningen: Choinowski, CC BY-SA 4.0
- Erasmusbrug: Michielverbeek, CC BY-SA 4.0
- Rechtbank: Marcel Douwe Dekker, CC BY-SA 2.0
- Euromast: W. Bulach, CC BY-SA 4.0
- Het Park: Jan Geerling, CC BY-SA 4.0
- Politiebureau: Jan Geerling, CC BY-SA 4.0
- Stadhuis: Ttzavaras, CC BY-SA 4.0
- Centrale Bibliotheek: Frans Berkelaar, CC BY-SA 2.0

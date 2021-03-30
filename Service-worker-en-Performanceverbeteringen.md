# Lightroom audits
## Desktop
![lightroom audit](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/assets/img/documentation/lightroom_audit.png)

## Mobile
![lightroom audit mobile](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/assets/img/documentation/lightroom_audit_mobile.png)

Ik heb verschillende mogelijkheden verkend om op de volledige lighthouse-scores uit te komen;
#### Performance
- Ik serveer afbeeldingen in een formaat passend bij de context en leg het bepalen van het meest geschikte formaat bij de browser dmv de 'srcset' en 'sizes'-properties     
- Ik geef een width en height mee aan de afbeeldingen om layout shift te voorkomen     
- Ik cache de afbeeldingen zodat ze na de first view niet meer fully ingeladen hoeven worden 
- Ik defer het inladen van de icons zodat ze niet als render-blocking optreden
- Ik serveer m'n afbeeldingen in next-gen formats (jpeg2000!)
- Ik heb ongebruikte CSS verwijderd

Quirk: wellicht kan de 512x512-icon nog specifiek defer ingeladen worden

#### Accessibility
- Ik heb gebruik gemaakt van passende HTML-elementen voor een semantisch correcte structuur
- Ik heb voldoende contrast toegepast tussen de elementen en hun background
- Ik heb een `<title>`-element aan het document meegegeven
- Ik heb een `lang`-attribuut aan het document meegegeven
- Ik heb voor iedere afbeelding een alt-tekst benoemd
- Aan links heb ik een passende tekst meegegeven


#### Best Practice
- Ik toon de afbeeldingen met de juiste aspect-ratio
- Ik toon afbeeldingen van voldoende kwaliteit en juiste resolutie
- Ik benoem de HTML-doctype en charset UTF8


#### SEO
- Ik heb een `<meta name="viewport">`-tag met `width` of `initial-scale` toegevoegd aan het document
- Ik heb een `<title>`-element toegevoegd aan het document
- Ik heb een metaomschrijving toegevoegd
- Alle links zijn crawlable en hebben een descriptive tekst
- Alle images hebben een alt-tekst
- Het document heeft een valide hreflang-value
- Ik heb een default (system) font gebruikt
- Ik heb links voldoende grootte gegeven voor mobiele devices

# Eleventy templates
![home template](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/assets/img/documentation/codesnippets/index.png)
![detail template](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/assets/img/documentation/codesnippets/detail.png)

Maakt gebruik van de global data files die ik via /_data aanlever en gebruikt kunnen worden als variables in de templates
Ik heb verder in vrijwel het gehele afgelopen jaar in m'n projecten gebruik gemaakt van Eleventy en ook in de Tech Track bij de vakken FP en FD mijn kennis hierover uitgelegd, waardoor ik niet het nut ervan inzag om er nógmaals uitvoerig op in te gaan om te bewijzen dat ik begrijp hoe 't werkt; als ik het niet zou begrijpen, had ik niet in staat geweest oa de data files, pagination, plugins, etc te kunnen gebruiken. 

# Service Worker
![sw code](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/assets/img/documentation/codesnippets/serviceworker.png)

![sw plugin](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/assets/img/documentation/codesnippets/eleventyconfig.png)
Staat tussen de gebruiker en je applicatie; vangt requests op en communiceert met de DOM (niet controlling, maar comm via postMessage)

Wordt in mijn applicatie gepowered door Google Workbox; 


>The workbox-build module integrates into a node-based build process and can generate an entire service worker, or just generate a list of assets to precache that could be used within an existing service worker.

Ik generate er dus een door middel van de 11ty SW plugin, maar in essentie doet 'ie;

#### Registreren
De browser wordt hier verteld waar de serviceworker.js-file zich bevindt

```js
    navigator.serviceWorker.register('/sw.js')  
```

#### Installeren
```js
self.addEventListener('install', function(event) {
// Open cache
// Cache bestanden
// Bevestig of de assets gecached zijn 
}
```

#### Ontvang en cache requests
De SW ontvangt requests van de user en returnt cached bestanden
```
self.addEventListener('fetch', function(event) {
  event.respondWith(
    caches.match(event.request)
      .then(function(response) {
        // Cache hit - return response
        if (response) {
          return response;
        }}))}

```

Verder:
- Ik heb een maskable icon toegevoegd    
- Mijn site bevat een passende iconenset met verschillende formats    
- De content is passend voor de viewport
- Er is een custom theme toegevoegd
- De service worker heeft een aangegeven startpagina (duh)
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

#### Accessibility

#### Best Practice

#### SEO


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
# Lightroom audits
## Desktop
![lightroom audit](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/assets/img/documentation/lightroom_audit.png)

## Mobile
![lightroom audit mobile](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/assets/img/documentation/lightroom_audit_mobile.png)

# Service Worker
![sw code](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/assets/img/documentation/codesnippets/serviceworker.png)

![sw plugin](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/assets/img/documentation/codesnippets/eleventyconfig.png)
Staat tussen de gebruiker en je applicatie; vangt requests op en communiceert met de DOM (niet controlling, maar comm via postMessage)

Wordt in mijn applicatie gepowered door Google Workbox; 

# Eleventy templates
![home template](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/assets/img/documentation/codesnippets/index.png)
![detail template](https://github.com/deannabosschert/progressive-web-apps-2021/blob/trunk/assets/img/documentation/codesnippets/detail.png)

Maakt gebruik van de global data files die ik via /_data aanlever en gebruikt kunnen worden als variables in de templates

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
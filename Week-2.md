### Service worker

Deze week begon weer met een uitleg van Declan. Hierna gingen we aan de slag met het implementeren van een service worker en kijken hoe je de app installeerbaar kan maken. Ik ging eerst aan de slag met de service worker. Hiervoor heb ik het volgende gedaan.

```js
if ('serviceWorker' in navigator) {
	window.addEventListener('load', function() {
		navigator.serviceWorker.register('service-worker.js')
		.then(function(registration) {
		console.log('ServiceWorker registration successful with scope: ', registration.scope);
		return registration.update();
		}, function(err) {
		console.log('ServiceWorker registration failed: ', err);
		});
	});
}
```

Ik heb via een javascript bestand mijn service worker aangezet. Deze code is ervoor om onload aan te geven dat er een service worker aanwezig is en hem te registreren in de browser.

Daarna ben ik begonnen aan de service worker zelf. Hiermee zat ik lang te stoeien omdat ik mijn app maar niet de offline pagina kon kon laten registreren. Uiteindelijk heb ik het wel op kunnen lossen 

```js
const CACHE_NAME = 'site-cache-v1';
const CORE_ASSETS = [
'/offline',

'css/style.css',
'css/buttons.css',

'js/enable-sw.js',

'manifest.json',

'assets/room_illustration.svg',
'assets/linkedin.svg',
'assets/github.svg',
'fonts/Merriweather/Merriweather-Light.ttf',
'fonts/Hema_Futura/FuturaHEMAProOT-Book.otf',
]
```

Ik ben begonnen met het speciferen van wat ik precies in wilde laden in mijn cache. Omdat ik leken mij de css, js fonts en assets het meest belangrijk en vergeet ook de `/offline` pagina niet. 

```js
// * Install * //
self.addEventListener('install', (event) => {
 console.log("Installed");
 event.waitUntil(
  caches.open(CACHE_NAME)
   .then(cache => cache.addAll(CORE_ASSETS))
   .then(() => self.skipWaiting())
   .then(() => {
     return self.clients.matchAll({ type: 'window' });
})
.then((clients) => {
 clients.forEach((client) => {
  client.navigate(client.url);
  });
 })
);

});
```



```js
// * Activate * //
self.addEventListener("activate", (event) => {
 console.log("Activated")
 event.waitUntil(clients.claim())
});
```



```js
// * Fetching * //
self.addEventListener("fetch", (event) => {
const req = event.request;
console.log("Fetching:" + req.url);

event.respondWith(
 caches.open(CACHE_NAME)
  .then((cache) => {
   return cache.match(req).then((cachedRes) => {
    if (cachedRes) {
     return cachedRes;
    }
    return fetch(req).then((fetchRes) => {
    if (
     !fetchRes ||
     fetchRes.status !== 200 ||
     fetchRes.type !== "basic"
    ) {
     return fetchRes;
    }
    cache.put(req, fetchRes.clone());
    return fetchRes;
    });
  });
})
.catch(() => {
  return caches.match('/offline');
 })
);

});
```
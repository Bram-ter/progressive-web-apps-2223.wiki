Na de uitleg van Declan in de eerste week heb ik mij bezig gehouden met het omzetten van mijn portfolio naar een progressive webapp. 

Hiervoor moest redelijk wat gebeuren. Declan had aangeraden om het niet te moeilijk te maken en externe libraries en tools achterwegen te laten. Ik had voor dit portfolio in de projectweek geexperimenteert met Vite en TypeScript. Omdat ik hier nog niet heel veel van weet, is het niet heel handig om op door te bouwen en heb ik het eruit moeten slopen.

Na een dag is het mij gelukt om de website om te zetten zodat hij nu vanilla JavaScript weer gebruikt en de server start met Nodemon. Omdat het aangeraden werd om ongeveer 3 pagina's te maken moest ik er een extra maken, een detailpagina. Ik ben nog niet heel bekend met backend, dus dit was voor mij even struggelen uiteindelijk wel gelukt met het voorbeeld hieronder.

```js
// Controller.js
const details = (req, res) => {
const username = "Bram-ter"
const repoName = req.params.repoName;
let url = `https://api.github.com/repos/${username}/${repoName}`;

fetch(url)
 .then(response => response.json())
 .then(repo => {
 res.render('pages/details', { repo });
})
 .catch(error => console.error(error));
};
```
```js
// Routes.js
router.get('/details/:repoName', controller.details);
```

### Wat is niet gelukt?

Iets wat niet gelukt is wat wel kan wachten is het inladen van Three.js. Op mijn homepage had ik een 3D kubus ingeladen met Three.js maar dit omzetten wilde niet echt lukken en gaf mij steeds een error. Daarom heb ik maar besloten om dit even neer te leggen en aan belangrijkere dingen door te gaan.
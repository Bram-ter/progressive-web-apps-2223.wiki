In week drie stond het in teken van optimaliseren. Dit heb ik dan ook geprobeerd te doen en wilde ik kijken of ik:

- CSS kon minifien samen met mijn Javascript. Dit mogelijk met een build tool zoals gulp.
- Mijn lighthouse score proberen te verbeteren.
- Mijn app installeerbaar proberen te maken.

### Installeerbare app

Hoewel ik dit al had geprobeerd aan het einde van vorige week was dit nog niet helemaal gelukt. Ik had het volgende proberen op te zetten:

```js
{
"name": "Bram's Portfolio",
"short_name": "Portfolio Bram",
"theme_color": "#2e20ca",
"background_color": "#ffffff",
"display": "standalone",
"scope": "/",
"start_url": "/",
"icons": [
{
 "src": "assets/small.png",
 "sizes": "80x80",
 "type": "image/png"
},
{
 "src": "assets/medium.png",
 "sizes": "173x174",
 "type": "image/png"
}
]
}
```

Dit was mijn eerste manifest.json. Ik dacht al deze tijd dat ik een button moest maken in mijn webpagina zelf om de website installeerbaar te maken want ik zag niet hetzelfde als anderen (een knopje in mijn url balk). Dit bleek omdat mijn manifest hierboven verkeerd was. Ik had niet genoeg maten icons waardoor ik niet in aanmerking kwam om hem installeerbaar te maken.

Daarom heb ik de volgende veranderingen gemaakt:

```js
{
"name": "Bram's Portfolio",
"short_name": "Portfolio Bram",
"theme_color": "#2e20ca",
"background_color": "#ffffff",
"display": "standalone",
"scope": "/",
"start_url": "/",
"icons": [
{
 "src": "assets/icon-141x141.png",
 "sizes": "141x141",
 "type": "image/png"
},

{
 "src": "assets/icon-192x192.png",
 "sizes": "192x192",
 "type": "image/png"
},

{
 "src": "assets/icon-256x256.png",
 "sizes": "256x256",
 "type": "image/png"
},

{
 "src": "assets/icon-384x384.png",
 "sizes": "384x384",
 "type": "image/png"
},

{
 "src": "assets/icon-512x512.png",
 "sizes": "512x512",
 "type": "image/png"
}
]
}
```

Door mijn favicon in illustrator aan te passen kon ik een paar gevraagde maten maken. Dit was best frustrerend uiteindelijk want het bleek dat ik dus maar 1 kleun dingetje miste al deze tijd. 

### Minifien met gulp

Ik had bij blok-tech en mijn stage al een keer met gulp gewerkt. Hierdoor wist ik dus al een beetje hoe een gulpfile werkte en wat ik met gulp kon. Hierbij de volgende gulpfile:

```js
const gulp = require('gulp');
const concat = require('gulp-concat');
const nodemon = require('gulp-nodemon');
const cleanCSS = require('gulp-clean-css');
const uglify = require('gulp-uglify');
const autoprefixer = require('gulp-autoprefixer');

gulp.task('css', () => (
gulp.src('./public/css/*.css')
.pipe(autoprefixer('last 2 version', 'safari 5', 'ie 8', 'ie 9'))
.pipe(concat('style.min.css'))
.pipe(cleanCSS({compatibility: 'ie8'}))
.pipe(gulp.dest('public/dist'))
))

gulp.task('js', async () => {
gulp.src('./public/js/*.js')
.pipe(concat('script.min.js'))
.pipe(uglify())
.pipe(gulp.dest('public/dist'))
})

gulp.task('watch', async () => (
gulp.watch('./public/css/*.css', gulp.parallel('css')),
gulp.watch('./public/js/*.js', gulp.parallel('js'))
))

gulp.task('start', (done) => (
nodemon({
script: 'server.js',
ext: 'css',
tasks: ['css'],
ignore: ['public/dist'],
done: done
})
))

gulp.task('default', gulp.parallel('css', 'js', 'start', 'watch'))
```

#### Css

Als eerste het stukje css. Hierbij maak ik een task aan die ervoor zorgt dat mijn css word verkleind en daarin ook browser eigen webkit regels meekrijgen doormiddel van autoprefixer. Deze schrijf ik daarna weg naar dist map die ik ook in de public map aanmaak.

#### JS

Met JavaScript doe ik eigenlijk hetzelfde als met css en is uglify de javascript manier van cleanCSS.

#### Watching

Door mijn css en javascript folders te watchen kijk ik of er bestandsveranderingen zijn.

#### Task

Met de task start ik mijn nodemod server op en specificeer ik waar hij niet op moet letten en waar de file van de server zijn. In de laatste task vertel ik welke functies hij mee moet nemen als ik gulp run.
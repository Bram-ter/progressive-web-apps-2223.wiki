Welkom om mijn wiki voor het vak progressive web apps gevolgd tijdens de minor web!'

Tijdens dit vak heb ik mij gefocused op het maken van een PWA. Ik heb hiervoor een project die ik eerder bij een ander vak heb gemaakt omgezet  naar een PWA. Dit project was eigenlijk mijn portfolio maar dan gebouwd als een webapp met een homepagina, github repo pagina en een detailpagina voor ieder project. Hierbij heb ik later in het project ook een offline pagina bij bedacht. 

## Server side rendering

Het doel van deze opdracht was om mijn website gemaakt bij web app from scratch (waar we vooral focusten op het client-side renderen) om te bouwen naar server-side applicatie. Hierbij zou een voordeel ook zijn dat de pagina dan offline ook zou kunnen werken doormiddel van een service worker en cache.  

## Activity diagram

![Activity Diagram](./img/activity-diagram.jpg)

Ik heb ook een activity diagram waar ik de flow van mijn applicatie in uit heb gelegd. In week 2 ben ik dieper ingegaan op mijn code die ik heb geschreven voor mijn service worker en wat erbij kwam kijken, dit heb ik in korte stappen beschreven in de activity diagram.

## Critical rendering path

Om de performance van mijn webapp te verbeteren heb ik ook aan het critical rendering path gewerkt. Hoewel de app herschrijven als een server-side appilcatie al helpt voor de critial render path heb ik de volgende dingen gedaan:

#### Gulp

In de derde week heb ik wat geschreven over het gebruik van gulp in mijn applicatie. Hiermee heb ik mijn css en JavaScript geminified wat wil zeggen dat alle overbodige tekens, zoals spaties, opmaak- en commentaarcodes, uit de broncode worden verwijderd. En in mijn geval heb ik ook nog browser compatibility regels toegevoegd zoals bijvoorbeeld `-webkit`.

#### Pre-caching

In lighthouse zag ik dat github het vrij moeilijk maakte om de pagina snel te laden omdat de fetchtijd nooit onder de 4 seconden kwam. Ik heb hiervoor gekeken of ik de blokken waar de content in kwam al kon prerenderen. Maar dit bleek vrij moeilijk omdat alle content uit dat blok uit  de api komt. Daar heb ik ervoor gekozen om on page load de pagina al te prerenderen. Hierdoor doet hij de fetch al op de homepagina en hoeft hij niet 4 seconden te laden als je naar de url toegaat wat wachten dus ontzettend vermindert.

#### Kleine laadoptimalisaties

Ik heb ook kleine optimalisaties toegevoegd zoals het toevoegen van `defer` bij mijn javascript bestanden zodat het uitvoeren van het script moet worden uitgesteld totdat de rest van de pagina is geladen.

```html
<script type="module" src="/dist/script.min.js" defer></script>
```

Ook heb ik ervoor gezorgd dat mijn font op een soort async manier word ingeladen met `font-display: swap` waardoor hij de fallback font eerst laat zien als het bron bestand van de font nog niet is geladen. 

```css
@font-face {
  font-family: futura;
  src: url(../fonts/Hema_Futura/FuturaHEMAProOT-Book.otf) format('opentype');
  font-display: swap;
}
```

#### Lighthouse

Google lighthouse is een tool om te kijken hoe goed je browser scoort in performance, accessibility, performance en SEO. Ik heb deze test ook gedaan op de pagina waar ik mijn api calls inlaad. De performance was niet heel goed voor de optimalisaties omdat dingen zoals images en code te groot waren of the lang. Door de bovenstaande dingen te doen kreeg ik het volgende resultaat in mijn lighthouse:

![Lighthouse](./img/lighthouse.png)




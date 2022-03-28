# Bundlers 📂
<img width="706" alt="image" src="https://user-images.githubusercontent.com/94362031/160104008-d973c179-497c-4678-9806-fa4d25cb48b9.png">

## Wat zijn Bundlers? 🤨
Bundler is een tool die stukjes Javascript en andere bestanden bundelt in één bestand. Meestal begint het met een invoerbestand, vanuit daar wordt alle code die nodig is voor dit invoerbestand gebundeld. 

<img width="746" alt="image" src="https://user-images.githubusercontent.com/94362031/160357014-72200d19-b6a3-492f-be63-98650de15cd4.png">

Je hebt twee 'stages' voor bundlers. 

1. **Dependency Resolution**
1. **Packing**

Wanneer je begint met het invoerbestand (zoals app.js uit het voorbeeld hierboven), is het doel van de Dependency Resolution om te kijken naar alle andere stukjes code die nodig zijn om te functioneren en een grafiek te maken. Deze grafiek heet ook wel een Dependency Graph. 

Als je dit gedaan hebt, kun je de Dependency Graph packen of converten naar één bestand die de app kan gebruiken.

## Gulp 🧃
Voor ons project gaan we de bundler Gulp gebruiken. Met Gulp kun je jouw workflow automatiseren en verbeteren. Wij hebben gekozen voor Gulp omdat...

Andere bekende bundlers zijn onder andere Webpack, Browserify en FuseBox. Elke bundler heeft zo zijn eigen voordelen, deze heb ik op een rijtje gezet.

### Webpack voordelen
* Het verwijdert automatisch de dependencies en neemt ze mee in de uiteindelijk bundle op basis van de Dependency Graph. 
* Door middel van de features code splitting en lazy loading kun je sneller je website bouwen.
* Ook door de improved long-term caching mechanism kun je gemakkelijk en snel je website bouwen.

### Browserify voordelen
* Het is gemakkelijk te leren
* Je hebt hierbij geen eigen CLI tools nodig om je dependencies te managen, dit zorgt voor gemakkelijke integratie met NPM.
* Het heeft een automatische watch-and-build feature dat de stres verlicht van het bouwproces.

### FuseBox voordelen
* CSS wordt automatisch gesplitst en geoptimaliseerd
* Filesystem caching.
* De mogelijkheid om Babel te vervangen.


**Author: Dana**

## Bronnen
* https://enlear.academy/top-5-javascript-module-bundlers-for-2021-e6fe17657fb
* https://www.freecodecamp.org/news/lets-learn-how-module-bundlers-work-and-then-write-one-ourselves-b2e3fe6c88ae/
* https://gulpjs.com/


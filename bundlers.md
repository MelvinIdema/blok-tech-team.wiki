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

## Populaire Bundlers 

Bekende bundlers zijn onder andere Gulp, Webpack, Browserify en FuseBox. Elke bundler heeft zo zijn eigen voordelen, deze heb ik op een rijtje gezet.

### Gulp
* Flexible: gebruik code in plaats van configuratie ➡️ gebruik alle Javascript om je file te maken ➡️ taken kunnen worden geschreven met eigen code of plug-ins.
* Composable: schrijf gerichte en individuele taken en deel deze op in grotere 'operations'. Hiermee werk je snel en nauwkeurig, herhaling wordt verminderd.
* Efficient: door Gulp-streams te gebruiken kun je tranformaties op je bestanden toepassen terwijl je je in het geheugen bevindt voordat er iets naar de schijf wordt geschreven, hierdoor wordt je bouwproces versneld. 
 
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

## Keuze: Gulp 🧃
Voor ons project gaan we de bundler **Gulp** gebruiken. Met Gulp kun je jouw workflow automatiseren en verbeteren. Hoe werkt dit? Hieronder staan een aantal regels code die wij toepassen in ons project.

`const gulp = require('gulp');`

Dit is gulp zelf, zorgt ervoor dat je bepaalde gulp functies kan runnen zoals gulp.task, gulp.watch, gulp.dest, etc. 

`const concat = require('gulp-concat');`

Zorgt ervoor dat alles wat wij minifien en samenvoegen, dit wordt uitgesorteerd tot 1 bestand --> style.min.css en script.min.js

`const nodemon = require('gulp-nodemon');`

Zorgt ervoor dat de nodemon en gulp samen kunnen starten. Door gulp kun je nodemon en gulp tegelijk starten zonder twee losse commands te hoeven uitvoeren. Het gaat in één keer.

`const cleanCSS = require('gulp-clean-css');`

Zorgt ervoor dat de CSS zo compact mogelijk gemaakt wordt, met name verwijderen van witruimte etc. De CSS wordt één regel, door deze minified file in te laden laad de website een stuk sneller dan wanneer je alles los in de CSS hebt staan.

`const uglify = require('gulp-uglify');`

Is de clean CSS maar dan de JS variant. Dus ook hier wordt de Javascript zo compact mogelijk gemaakt en komt alles op één regel.

`const autoprefixer = require('gulp-autoprefixer');`

Soms als je je code op elke browser wilt kunnen openen, heb je een speciale regel code nodig zodat het 'compatible' is met een bepaalde browser. Autoprefixer zorgt ervoor dat die specifieke regel code automatisch wordt toegevoegd voor elke browser. 

<img width="380" alt="image" src="https://user-images.githubusercontent.com/94362031/161528407-f7d3f26b-cf34-4c95-8889-afb91f1e266a.png">


**We hebben uiteindelijk voor Gulp gekozen omdat een docent de tip gaf dat deze bundler erg vet is. We zijn de uitdaging uitgegaan en hebben Gulp toegepast in ons project!**

**Author: Dana**

## Bronnen 💧
* https://enlear.academy/top-5-javascript-module-bundlers-for-2021-e6fe17657fb
* https://www.freecodecamp.org/news/lets-learn-how-module-bundlers-work-and-then-write-one-ourselves-b2e3fe6c88ae/
* https://gulpjs.com/


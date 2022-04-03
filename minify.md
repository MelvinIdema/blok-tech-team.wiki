# Minify Assests 👶🏼
**Author: Sharon**

### Before:
![before-minify](https://user-images.githubusercontent.com/94179710/160234538-a5150252-875c-4ac4-a0b7-8ddadb66b05d.png)

### After:
![after-minify](https://user-images.githubusercontent.com/94179710/160234551-aadad25d-e1b3-4bd0-bbeb-ba9173558b35.png)




## Waarom zou je een Build Tool als Minify gebruiken? 👀

Het scheelt zó veel render tijd. Je pagina zal sneller inladen omdat de bestanden die je ge-minified heb, kleiner zijn. Het gaat niet om veel render tijd, maar die paar tiende secondes maakt het toch wel net een klein beetje sneller en gebruikers willen zo snel als mogelijk bij hun doel komen. Een zo kort mogelijke render tijd van je pagina is wenselijk voor nieuwe gebruikers, maar ook voor de zoekmachine ranking. Hoe hoger je in de ranking staat hoe meer profijt je er van hebt. Dat betekent meer gebruikers en een betere gebruikerservaring.

## Wat doet een Minifier? 🔎

Simpel gezegd haalt een minifier alle tabs, spaties, comments, en overige code uit een bestand en zet deze op 1 regel achter elkaar. Als je veel code hebt worden dit meerdere regels maar ga je alsnog van 1000 regels naar 3. Aan de ene kant is het natuurlijk goed om veel comments te schrijven als je samenwerkt of samen gaat werken. Dan kan je wat meer informatie geven aan je mede-nerds, maar voor de render tijd is het alleen maar negatief. Die extra regels zijn voor het web helemaal niet nodig. Een minifier haalt deze 'onzin' er dus voor je uit!

Je kan een minifier voor je HTML, CSS en JavaScript gebruiken. Wij hebben ervoor gekozen om een minifier voor onze css bestanden te gebruiken en voor onze js bestanden. Zo kunnen we eigenlijk zoveel bestanden maken als we willen en overzicht houden waar wat in staat. Naast 2 minifiers gebruiken we ook de bundler Gulp, deze hebben een goede samenwerking! Voor meer informatie over bundlers zie de research van Dana [hier](https://github.com/MelvinIdema/blok-tech-team/wiki/bundlers).

## Welke minifier kun je gebruiken? 🤷🏽‍♀️
**Websites**

Je hebt een aantal website waar je je code kan laten minifien, die kan je dan op het einde van je project toevoegen en dan heb je ook een kleiner css bestand. Maar dan wordt het lastig als je er later nog eens aan gaat zitten of als je in een team moet werken. Voor een eenmalig individueel project is het wel handig om te gebruiken zonder van alles te moeten installeren.
* [https://www.toptal.com/developers/cssminifier/](https://www.toptal.com/developers/cssminifier/) (Voor CSS)
* [https://www.minifier.org/](https://www.minifier.org/) (Voor CSS & JS)
* [https://www.willpeavy.com/tools/minifier/](https://www.willpeavy.com/tools/minifier/) (Voor HTML, CSS & JS)

**Clean-CSS**

Clean-CSS wordt gesupport door Node.js, perfect dus voor ons om te gebruiken. Het is makkelijk te installeren, zoals we gewend zijn, en daarnaast hoef je maar 2 regels code te schrijven. Wij werken dus ook met Gulp dus naast dat je 'const = cleanCSS = require('gulp-clean-css');` gebruikt, gebruik je ook `.pipe(cleanCSS({ compatibility: 'ie8' }))` in een `gulp.task`. Het stukje compatibility: 'ie8' is optioneel. Om de hele code te zien verwijs ik je naar onze gulpfile.js.

Download / meer info: [https://www.npmjs.com/package/clean-css](https://www.npmjs.com/package/clean-css)

**Uglify**

Uglify lijkt erg op Clean-CSS maar dan is het voor JS. Uglify heeft ook een package voor gulp, namelijk gulp-uglify. Daar maken wij dus gebruik van. We gebruiken een soort gelijke code maar dan met uglify in plaats van cleanCSS. 

Download / meer info: [https://www.npmjs.com/package/gulp-uglify](https://www.npmjs.com/package/gulp-uglify)






## Bronnen 💧
* [https://www.elegantthemes.com/blog/tips-tricks/how-to-minify-your-websites-css-html-javascript](https://www.elegantthemes.com/blog/tips-tricks/how-to-minify-your-websites-css-html-javascript)
* [https://www.geekboots.com/story/what-is-minification-and-how-it-help-in-seo](https://www.geekboots.com/story/what-is-minification-and-how-it-help-in-seo)




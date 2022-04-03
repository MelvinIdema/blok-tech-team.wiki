# MVC⚙️

Ons project is gestructureerd volgens het **M**odel **V**iew **C**ontroller architectuur. Wat eigenlijk inhoudt dat je je project opdeelt in blokjes. Elk zo'n blokje is verantwoordelijk voor 1 specifiek deel van de applicatie. Communicatie met de database, het weergeven van die data en het construeren en renderen van die data. Een logischere naam zou dan ook eigenlijk zijn : View, Controller Model. Maar ik denk dat VCM niet zo mooi klonk als MVC. 

## Model
Een app die alleen maar simpele pagina's laat zien zonder gegevens die veranderen (dynamisch) heeft ook eigenlijk helemaal geen back-end nodig. Helaas, maar ook eigenlijk gelukkig, hebben we een internet die wel dynamisch is. Waardoor je kunt zien wat je klasgenoot uit 2010 vanavond gegeten heeft. Al die dynamische content wordt opgeslagen in een database. En die gegevens in de database stoppen, eruit halen of veranderen gebeurd door een *Model*. In het geval van een statusupdate wil je die kunnen toevoegen aan de database en wéér ophalen. 

## Controller
Maar die data op zichzelf betekent vrij weinig. Oké, ik heb nu een enorme lijst met status updates. En dat ziet er dan ook vaak zo uit:
![Schermafbeelding 2022-04-03 om 21 00 34](https://user-images.githubusercontent.com/2219074/161443760-5a6a0e9f-ef8e-46a5-8030-fd2ce2f19e34.png)
Totaal onoverzichtelijk. I.P.V een ID: `ff4e0147-d016-45db-85bd-1cf4b98ed492` zouden we graag de gebruiker willen zien `Willempie12`. En een timestamp: `1648820870` als datum `Zo 3 April`. Dat **manipuleren** van de data gebeurd door een controller. Vaak haalt een controller data uit de database, manipuleert die data en zegt vervolgens welke *view* er geladen moet worden en welke data deze nodig heeft.
```js
const Status = require('./models/Status.js');

function show(req, res) {
  const statusUpdate = Status.findOne({ time: 'Most Recent'});
  statusUpdate.timeStamp = toDate();
  statusUpdate.userId = toUser();
  return # res.render('statusPage', statusUpdate);
}
```

## View
En die View zijn we het meest comfortabel mee. Daar begint web development mee: HTML. Het is gewoon de pagina die je altijd schrijft. Met HTML, CSS en Javascript. Alleen is in het geval van de MVC-structuur vaak een *Templating Engine* nodig. Zodat je de data die de controller meestuurt kunt tonen:
```ejs
<h1> <%= statusUpdate.title %> </h1>
<h2> Gepost op: <%= statusUpdate.timeStamp %> </h2>
```

En dan krijg je in plaats van die lelijke uitgespuugde data een mooie pagina:

![Schermafbeelding 2022-04-03 om 21 10 24](https://user-images.githubusercontent.com/2219074/161444103-7e6885eb-5944-46c0-852f-bdf1c5e18819.png)

## Conclusie
Samen vormen deze drie de basis voor een applicatie opgedeeld aan de hand van een MVC-structuur.
 
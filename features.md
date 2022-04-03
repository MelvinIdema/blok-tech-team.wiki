# Features

## User feature

## Pupple feature
Onze app matched ouderen met honden uit een asiel. Hiervoor hebben wij een aantal cards gemaakt met profielen van honden. Deze staan in de database, wij gebruiken daarvoor [MongoDB](https://www.mongodb.com/). Omdat wij ook werken met een template engine ([EJS](https://ejs.co/)), kunnen we het makkelijk ophalen. Naast wat andere code in de server-side is dit hoe we het ophalen:

![Schermafbeelding 2022-04-03 om 7 54 51 PM](https://user-images.githubusercontent.com/94179710/161441365-3ed9c60c-2558-4a2e-9cbf-574b52dba13d.png)

We hebben ook met Mongoose een schema gemaakt en hieruit kunnen we met weinig code alle informatie ophalen uit de database. We hebben dit een soort van verdeeld over 2 pagina's. De pupple cards pagina en de info pagina. Hier halen we weer meer informatie op uit de database om zo dynamische code op te halen. Hierdoor kunnen we ook verder met de appointment feature omdat we van 11 honden alle informatie weten en deze kunnen ophalen

### Resultaat
![Schermafbeelding 2022-04-03 om 8 36 49 PM](https://user-images.githubusercontent.com/94179710/161442987-dc9e1e3b-3d91-47da-82e9-ec610de0b5e6.png)
![Schermafbeelding 2022-04-03 om 8 40 37 PM](https://user-images.githubusercontent.com/94179710/161443097-e66507f1-e5ea-41f4-b151-769683694764.png)





## Appointment feature
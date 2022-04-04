# API 🗺
Bij onze app wilde wij een map hebben waar de eenzame ouderen kunnen zien waar de asielhond zich bevindt. Dit is belangrijk omdat de ouderen hiermee kunnen beslissen of de afstand te doen is. Maar ook andersom, of het haalbaar is dat de asielhond naar de oudere komt. Aangezien Bram al een map in zijn concept had zitten leek het ons handig om dezelfde API te hergebruiken voor dit project.

## Leaflet 🍂

```
/* eslint-disable */

/* Init leaflet map with the lat en lon */
const map = L.map('map').setView([latitude, longitude], 13);
L.tileLayer('https://api.mapbox.com/styles/v1/{id}/tiles/{z}/{x}/{y}?access_token={accessToken}',
  {
    maxZoom: 18,
    id: 'mapbox/streets-v11',
    tileSize: 512,
    zoomOffset: -1,
    accessToken: 'your.mapbox.access.token',
  }
).addTo(map);
```
Hierboven is de code te zien voor het inladen van de map, het werkt als volgt: 

- Hierbij maken we eerst een variabel met daarin de lon, lat en 13. Dit kan je zien als horizontaal, verticaal en dan hoever hij is ingezoomd de hoogte dus.

- Daarna laden we de api key in, voor nu heb deze even teruggezet naar de standaard key want ik wil niet dat iedereen mijn key zo gaat gebruiken. :)

- Hierna geven we nog waarden mee, zoals bijvoorbeeld het maximum hoever de gebruiker kan zoomen, en het id om de map te stylen (bijvoorbeeld dark mode of een satelliet beeld). Dit kan je zelf nog verder customizen.

- En als laatste zetten we het standaard punt waar de map naar moet kijken door de `map` const weer aan te roepen met de `addto();`.

```
/* Set marker at lat en lon */
L.marker([latitude, longitude], 13)
  .addTo(map)
  .bindPopup(`${dogsName} locatie`)
  .openPopup();

/* Set marker for current location */
if (navigator.geolocation) {
  navigator.geolocation.getCurrentPosition(setMarker);
}

function setMarker(position) {
  L.marker([position.coords.latitude, position.coords.longitude], 13)
    .addTo(map)
    .bindPopup(`Jouw locatie`);
}
```

Met de volgende code geven wij de markers aan die op de map worden gezet. Die van de hond met de `lat` en `lon` uit de database, en die van de gebruiker die word opgehaald met geolocation vanuit de browser.

- Het bovenste stukje code zet op de plaats waar de map word ingeladen en marker neer met de locatie van de hond. Deze `[latitude, longitude]` zijn hetzelfde als die van waar de map word ingeladen zodat de map altijd start bij de locatie van de hond. Hierbij word de marker aan de map toegevoegd, word er een popup gemaakt met de naam van de hond en word de popup op open gezet met de `.openPopup();` zonder dit stukje zou de popup dus niet automatisch openen.

- Voor het tweede stukje is er een if statement die kijkt of geolocation is aangezet en zo ja, dan voert hij de `setMarker()` functie uit. 

- Het laatste stukje is de `setMarker()` functie. Deze functie zet een marker neer op jouw `lat` en `lon` die hij heeft opgehaald met geolocation. Daarna voegt hij de marker weer toe aan de map en zet hij er een popup bij. 
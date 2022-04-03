# API 🗺

Voor ons concept wilden wij een map hebben waar de eenzame ouderen hun hond op zouden kunnen halen voor de playdate. Of juist andersom, zodat de hond naar de hun toe zou kunnen komen. Aangezien Bram al een map in zijn concept had zitten leek het ons handig om dezelfde API te hergebruiken voor dit project.

## Leaflet

```
/* eslint-disable */

/* Init leaflet map with the latlng */
const map = L.map('map').setView([latitude, longitude], 13);
L.tileLayer(
  'https://api.mapbox.com/styles/v1/{id}/tiles/{z}/{x}/{y}?access_token=pk.eyJ1IjoiYnJhbXRlciIsImEiOiJjbDBqb3hraXowY2l0M2NxdDdtbHl1Y2hlIn0.PWAp8l3jQZhXJYMrG-_v2Q',
  {
    maxZoom: 18,
    id: 'mapbox/streets-v11',
    tileSize: 512,
    zoomOffset: -1,
    accessToken:
      'pk.eyJ1IjoiYnJhbXRlciIsImEiOiJjbDBqb3hraXowY2l0M2NxdDdtbHl1Y2hlIn0.PWAp8l3jQZhXJYMrG-_v2Q',
  }
).addTo(map);

```


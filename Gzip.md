# Gzip 🤐

### Zonder Gzip
![gzipniet](https://user-images.githubusercontent.com/82580596/160115385-6090b1aa-93e1-4836-bcc2-2337f6a1444d.jpg)
### Met Gzip
![gzipwel](https://user-images.githubusercontent.com/82580596/160115367-8b382c02-a9a0-4eb4-87fe-100c963c0183.jpg)

## Waarom Gzip gebruiken? 🧐

Bestanden zippen is een goed manier om je site sneller te maken, omdat er minder data verstuurd hoeft te worden. Maar waarom is dit handig? Normaal gebeurt het zo: de browser vraagt aan de server de index.html, de server gaat op zoek en vind de index.html die stuurt hij dan naar de browser, maar dat bestand is erg groot waardoor het dus een tijdje duurt voordat de pagina wordt geladen. Maar de browser heeft het bestand dus wat is het probleem? Het werkt maar het is niet efficiënt, als het te lang duurt voor een gebruiker om een pagina in te laden kan het zijn dat de gebruiker afhaakt, en dus weggaat van je site. In HTML zit veel onnodige text die alleen maar opslag opneemt. Daarom is het dus een goed plan om de HTML in een zipje te versturen naar de browser zodat het een stuk sneller gaat en fijner is voor de gebruiker. Dit gaat zo: De browser vraagt aan de server een gecomprimeerde index.html, de server gaat op zoek en vind het gecomprimeerde bestand, de server stuurt dit bestandje wat veel minder zwaar is naar de browser en de browser pakt het uit en laat het zien aan de gebruiker.

**Author: Martin**

## Bronnen 💧
https://betterexplained.com/articles/how-to-optimize-your-site-with-gzip-compression/
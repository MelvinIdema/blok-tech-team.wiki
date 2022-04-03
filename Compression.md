# Compression 🤐

### Zonder compression
![gzipniet](https://user-images.githubusercontent.com/82580596/160115385-6090b1aa-93e1-4836-bcc2-2337f6a1444d.jpg)
### Met compression
![gzipwel](https://user-images.githubusercontent.com/82580596/160115367-8b382c02-a9a0-4eb4-87fe-100c963c0183.jpg)

## Waarom compression gebruiken? 🧐

Bestanden zippen is een goede manier om je site sneller te maken omdat er minder data verstuurd hoeft te worden. Maar waarom is dit handig? Normaal gebeurt het zo: de browser vraagt aan de server de index.html, de server gaat op zoek en vind de index.html, die stuurt hij dan naar de browser maar dat bestand is erg groot waardoor het dus een tijdje duurt voordat de pagina wordt geladen. Maar de browser heeft het bestand dus wat is het probleem? Het werkt, maar het is niet efficiënt. Als het te lang duurt voor een gebruiker om een pagina in te laden kan het zijn dat de gebruiker afhaakt en dus weggaat van je site. In HTML zit veel onnodige tekst die alleen maar opslag inneemt. Daarom is het dus een goed plan om de HTML in een zipje te versturen naar de browser zodat het een stuk sneller gaat en fijner is voor de gebruiker. Dit gaat als volgt: De browser vraagt aan de server een gecomprimeerde index.html, de server gaat op zoek en vind het gecomprimeerde bestand, de server stuurt dit bestandje wat veel minder zwaar is naar de browser en de browser pakt het uit en laat het zien aan de gebruiker.

## Hoe installeer en gebruik je compression? 🛠

**Npm install command**

```npm install compression```

**API**

```const compression = require('compression')```

**Express/connect**

```
const compression = require('compression')

const express = require('express')
 
const app = express()
 
// compress all responses▼

app.use(compression())
 
// routes ▼

```

## Hoe check je of er ook echt compression gebruikt wordt? ✅

<img width="838" alt="compression check" src="https://user-images.githubusercontent.com/82580596/161251877-05414bab-d25f-408b-a734-4858f7e6caf3.png">

## Grote bestand met en zonder compression 📄

**Zonder Compression**
<img width="798" alt="zondercompression" src="https://user-images.githubusercontent.com/82580596/161252836-aa85ed10-6941-48b9-ad17-4e9a2768dcdc.png">

**Met Compression**
<img width="798" alt="metcompression" src="https://user-images.githubusercontent.com/82580596/161252894-4168e071-faa7-4dcb-8b03-1837bbf28efc.png">



**Author: Martin**

## Bronnen 💧
https://betterexplained.com/articles/how-to-optimize-your-site-with-gzip-compression/
https://www.npmjs.com/package/compression
# Mongoose 🦢

Voor dit project hebben wij Mongoose gebruikt. Het goeie van Mongoose is dat je niet meer veel extra code hoeft te schrijven omdat Mongoose dit voor je doet. 

Bijvoorbeeld:
```
let addPerson = {
    slug: slug(req.body.name),
    name: req.body.name,
    selecthobby: req.body.selecthobby,
    region: req.body.region,
    age: req.body.age,
    lon: req.body.lon,
    lan: req.body.lan
};

await db.collection('profiles').insertOne(addPerson, (err, item) => {

 res.redirect(`/profile/${item.insertedId}`)
})
```
Dit is code die ik in mijn eigen project heb gebruikt. Dit is standaard gedaan met MongoDB en niet met Mongoose. Door Mongoose toe te passen hoef je de await functie van hierboven om iets uit de database te halen niet te schrijven, want Mongoose doet dit voor je.

```
const Pupple = require('./../models/Pupple.js');

async function cards(req, res) {
  const pupples = await Pupple.find({});
  const randomPupple = Math.floor(Math.random() * pupples.length);

  return res.render('pupplecards', {
    pupple: pupples[randomPupple],
  });
}
```

Dit is code uit ons groepsproject, waarbij wij een Mongoose schema hebben gebruikt. Het handige hiervan was dat we direct konden specificeren wat we op wilde halen met Mongoose. Hierbij konden we bijvoorbeeld met `const pupples = await Pupple.find({});` direct zoeken naar pupples in de database.

## Queries 🗂️

- `Model.deleteMany()`
- `Model.deleteOne()`
- `Model.find()`
- `Model.findById()`
- `Model.findByIdAndDelete()`
- `Model.findByIdAndRemove()`
- `Model.findByIdAndUpdate()`
- `Model.findOne()`
- `Model.findOneAndDelete()`
- `Model.findOneAndRemove()`
- `Model.findOneAndReplace()`
- `Model.findOneAndUpdate()`
- `Model.replaceOne()`
- `Model.updateMany()`
- `Model.updateOne()`

Dit zijn een aantal functies die je aan kan roepen om een mongoose query object terug te vragen. Hoewel deze functies er zijn hebben wij ze echter niet echt hergebruikt in ons project.
  
## Database structure 📊

Om onze database structuur aan te geven heb ik een model gemaakt met de volgende structuur.

```
const mongoose = require('mongoose');

mongoose.connect(process.env.DB_URI);

const puppleSchema = new mongoose.Schema({
  imgUrl: String,
  name: String,
  location: { lat: String, lon: String },
  city: String,
  age: Number,
  personality: String,
  walkDuration: Number,
  description: String,
});

module.exports = mongoose.model('Pupple', puppleSchema);
```

Hierboven is de code te zien van ons schema voor onze pupples. Met dit schema geven wij aan de database terug hoe de data eruit moet zien, waarbij de `String` en `Number` het type data is. Ook hebben wij een `object` met een lon en lat die weer gebruik maakt van een `String`. Voor nu gebruiken wij alleen deze datatypes maar er zijn er nog veel meer die je kan gebruiken. 

Hieronder staan ze in een lijstje:

- `String`
- `Number`
- `Date`
- `Buffer`
- `Boolean`
- `Mixed`
- `ObjectId`
- `Array`
- `Decimal128`
- `Map`

**Author: Bram**


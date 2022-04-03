# Features✨
In onze app hebben we natuurlijk meerdere features uitgewerkt, hieronder zijn al onze uitgewerkte features te vinden.

## User feature 👤
Vrijwel elke app begint met een feature om een account te kunnen aanmaken, zo ook onze app. Deze feature hebben wij de `User` feature genoemd. Je kunt een User aanmaken door jezelf te registeren, je kunt een User bekijken op de account pagina en je (zou ook kunnen) kunt ook je User aanpassen op de account pagina. 

Het inloggen maakt gebruik van Session Cookies en BCrypt om de wachtwoorden te cashen. 

```js
  // Pakt de gebruiker uit de database
  const dbUser = await User.findOne({ username: user.username });

  // Checkt of de wachtwoorden overeenkomen
  if (!dbUser || !bcrypt.compareSync(user.password, dbUser.password)) {
    return res.render('login');
  }

  // Zo ja, dan maakt het een Session aan met het ID van de gebruiker en de gebruikersnaam.
  req.session.user = {
    id: dbUser._id,
    username: dbUser.username,
  };
```

Het registreren werkt zoals elke andere feature

```js

const user = {
      name: register.name,
      avatar: register.avatar,
      phone: register.phone,
      age: isNaN(register.age) ? 0 : register.age,
      mobility: register.mobility,
      username: register.username,
      password: register.password,
    };

    // Slaat de gebruiker op in de database
    const dbUser = new User(user);
    await dbUser.save();

    // Maakt een Session aan met de gebruiker zodat de gebruiker gelijk is ingelogd.
    req.session.user = {
      id: dbUser._id,
      username: dbUser.username,
    };
```

En de gebruiker kan zijn/haar profiel bekijken op de account pagina:

![Schermafbeelding 2022-04-03 om 21 17 05](https://user-images.githubusercontent.com/2219074/161444341-7a53f2c9-7d3e-432e-af34-64a5331c41b9.png)

## Pupple feature 🐶
Onze app matched eenzame ouderen met honden uit een asiel. Hiervoor hebben wij een aantal cards gemaakt met profielen van honden. Deze staan in de database, wij gebruiken daarvoor [MongoDB](https://www.mongodb.com/). Omdat wij ook werken met een template engine ([EJS](https://ejs.co/)), kunnen we het makkelijk ophalen. Naast wat andere code in de server-side, is dit de manier hoe we het ophalen:

![Schermafbeelding 2022-04-03 om 7 54 51 PM](https://user-images.githubusercontent.com/94179710/161441365-3ed9c60c-2558-4a2e-9cbf-574b52dba13d.png)

We hebben ook met Mongoose een schema gemaakt en hieruit kunnen we met weinig code alle informatie ophalen uit de database. We hebben dit een soort van verdeeld over 2 pagina's: de pupple cards pagina en de info pagina. We halen hier weer meer informatie op uit de database om zo dynamische code op te halen. Hierdoor kunnen we ook verder met de appointment feature omdat we van 11 honden alle informatie weten en deze kunnen ophalen.

### Resultaat
![Schermafbeelding 2022-04-03 om 8 36 49 PM](https://user-images.githubusercontent.com/94179710/161442987-dc9e1e3b-3d91-47da-82e9-ec610de0b5e6.png)
![Schermafbeelding 2022-04-03 om 8 40 37 PM](https://user-images.githubusercontent.com/94179710/161443097-e66507f1-e5ea-41f4-b151-769683694764.png)


## Appointment feature 📅
Met de appointment feature zorgen we ervoor dat de gebruiker een afspraak kan maken om met de Pupple (de gematchde hond) op een playdate te gaan. We maken gebruik van een session waardoor we de gegevens van de gebruiker voor onthouden tot de gebruiker uitlogt. De gebruiker kan zelf een dag en datum kiezen, hierna is de afspraak te zien bij het kalendericoon in het menu.

Ook bij deze feature halen we gegevens op uit de database met hulp van een Mongoose schema. Hierin staan gegevens van de hond en van de ingevoerde tijd en dag van de gebruiker. Dit is de variabele van het schema van Mongoose om data op te halen:

![Schermafbeelding 2022-04-03 om 8 44 46 PM](https://user-images.githubusercontent.com/94179710/161443238-093270e2-7456-45ed-91e8-47c8abd75508.png)

Om de gegevens te laten zien halen we het net zoals bij de Pupple feature op. De afspraak moet ook bevestigd worden, dit doen we met een confirm functie. Hiermee zeggen we eigenlijk dat de dag en tijd moeten worden opgeslagen en verstuurd worden naar de pagina met alle geplande afspraken. Met een create function 'updaten' we eigenlijk de pagina met een nieuwe 'confirm'.

![Schermafbeelding 2022-04-03 om 9 01 26 PM](https://user-images.githubusercontent.com/94179710/161443796-d671c027-7032-483e-80f3-60f431f32f6e.png)


-> alle code kun je in onze repo vinden! 👀

 
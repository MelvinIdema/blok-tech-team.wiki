<h1 align="center">
  <img src="https://www.passportjs.org/images/logo.svg" height="75"/> <br>
  Passport.js
</h1>
<div align="center">
Passport is authenticatie middleware voor nodeJS en zou gemakkelijk in express applicaties geplaatst kunnen worden om zowel gebruikersnaam/wachtwoord combinaties als OAuth strategieën (Twitter, Google, Facebook etc) te ondersteunen.
</div>

## Verschil Authenticatie en Autorisatie 🔎
Hoewel **Authenticatie** en **Autorisatie** vaak in één adem genoemd worden zit er een degelijk verschil in de twee. Passport noemt zichzelf heel specifiek authenticatie middleware. Authenticatie is namelijk het verifiëren van een gebruiker. Is diegene wie diegene zegt te zijn? Terwijl autorisatie bepaald wat diegene dan mag zien, doen en waar diegene mag komen in jouw applicatie.

## Authenticatie Beginselen 👨🏽‍💻
Tegenwoordig is OAuth een zeer populaire authenticatie-standaard geworden en heeft developers ertoe in staat gesteld om authenticatie uit te besteden. Bijvoorbeeld door je gebruikers te laten in loggen met hun Google of Facebook account. Vroeger was het zo dat elke applicatie zijn eigen database bijhield met gebruikers. Wachtwoorden opsloeg en de authenticatie lokaal deed. In Passport wordt dit een **Local Strategy** genoemd en is het eigenlijk maar een klein deel geworden van wat Passport kan.

## Strategieën 🧐
Passport maakt gebruikt van zogenoemde strategieën. Hier zijn er wel meer dan 480 (!) van. Dat zijn een hele boel manieren om je gebruiker te verifiëren. In onze app maken we momenteel alleen gebruik van de gebruikersnaam/wachtwoord strategie. Dit is alleen geen interessante strategie om passport te gebruiken vanwege de eenvoud van deze manier. Maar wel mooi om gelijk even uit te proberen.

### Local Strategy ✅
De Local Strategy heeft alleen een verify functie nodig die checkt of de gebruiker in de database bestaat en of het wachtwoord overeen komt. Mocht de gebruiker niet bestaan, voert hij de callback uit met `cb(null, false, { message: '' })`. Ditzelfde voert hij uit als het wachtwoord niet overeenkomt. Komt het wachtwoord wel overeen, dan voert hij de callback uit met: `cb(null, userObject)`. Dit userObject wordt weer doorgegeven aan de `passport.serializeUser` functie. 

#### serializeUser 👤
serializeUser doet niets meer dan de gebruiker toevoegen aan de session: `req.session.passport.user.{}`. Aangezien we niet het wachtwoord en andere gevoelige informatie van de gebruiker in de session nodig hebben, zorgt dit ervoor dat we alleen toevoegen wat er nodig is. In dit geval: `{ id: user._id, username: user.username}`. 

#### deserializeUser 📄
In serializeUser hebben we een object toegevoegd aan `req.session.passport.user`. deserializeUser is een gebaksfunctie die dit object weer toevoegt aan het `req.user` object.

## Login middleware  ⌨️
Zodra er een post request naar de login pagina gestuurd wordt kun je met de volgende middleware de local strategy uitvoeren:
```js
AuthRouter.post('/login', passport.authenticate('local', {
  successReturnToOrRedirect: '/',
  failureRedirect: '/login',
  failureMessage: true
}));
```

### Hoe weet je dan of iemand is ingelogd? 
Dit kan heel simpel met de `req.isAuthenticated()` functie!

### Uitloggen?
met `req.logOut()`!

## Andere strategieën 👀
Maar de magie van passport zit hem eigenlijk niet echt in deze 'local strategy'. In mijn individuele login feature heb ik geen library gebruikt voor de authenticatie en dit was meer dan prima voor alleen een username / password strategie. Je kunt je gebruikers ook laten inloggen met hun [Google Account](https://github.com/jaredhanson/passport-google-oauth). Dat is eigenlijk veel interessanter. Je hebt in totaal meer dan 480 van zulke strategieën om je gebruikers te verifiëren.
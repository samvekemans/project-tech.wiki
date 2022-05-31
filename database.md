# Database Structure

## MongoDB 
[[/images/mongodb.png|api]]
In week 3 zijn wij begonnen met het implementeren van MongoDB in ons project, ik had al een goed idee van wat ik wou gaan doen en ik had al een keer met Strapi gewerkt. Dit is een open source database en is enigsinds vergelijkbaar met mongoDB. Ik ben begonnen met het opzetten van de database op de mongoDB website. 

Ik heb een eerst een database aangemaakt voor mijn project en heb hier een collection profiles ingezet. Ik ga alle profiles in 1 collection zetten en deze stond nu klaar. Ik had eerst wat moeite met het ophalen van data uit de database maar na een tijdje was het mij gelukt. Hierna verliep alles best wel soepel. Ik ging aan de slag met het toevoegen van een account. Na een tijdje was dit ook gelukt door de volgende regel:
```js
const user = {
    accountType: req.body.account,
    name: req.body.name,
    age: req.body.age,
    aboutUser: req.body.description,
    help: req.body.help,
    image: `uploads/${req.file.filename}`,
    oldTrades: req.body.oldPersonTrades,
    careTrades: req.body.careGiverTrades,
  };

await db.collection('profiles').insertOne(user);
```
Hier voeg ik een user toe die ik aanmaak met de data uit de `req.body`. 

Het lastige hieraan vond ik de input Types goedkrijgen. Het was erg lastig om een array aan checkboxes te krijgen. 

Om de image goed in de database te zetten zowel als te uploaden naar mijn project heb ik gebruik gemaakt van multer. Hiermee kan je dus foto's uploaden naar een map in je project. Dit doe je door door de volgende code: 
```js
const storage = multer.diskStorage({
  destination: `${__dirname}/public/uploads`,
  filename(req, file, cb) {
    cb(null, file.fieldname + Date.now() + path.extname(file.originalname));
  },
});
const upload = multer({
  storage,
}).single('pictureUser');
```
Je maakt eerst storage aan, hierin zet je waar de file heengaat en wat de naam van de file gaat zijn. Ik heb hierbij gekozen om een `Date.now()` toe te voegen. Hierdoor zal elk bestand een andere naam krijgen. Hierna voeg je deze storage toe aan een upload variable zowel als de naam van de input bij de single functie. 

```js
app.post('/ouderen', upload, async (req, res) => {
```

Deze upload functie zet je dat in je post request zodat hij word uitgevoerd. 

Nadat ik een user heb toegoevoegd is het tijd om een andere pagina te laden en hierop alle passende users te laten zien. Eerst maak ik dus in de post request een query aan:
```js
query = {
    accountType: req.body.account === 'ouderen' ? 'zorgmedewerker' : 'ouderen',
    oldTrades: { $in: req.body.oldPersonTrades },
    careTrades: { $in: req.body.careGiverTrades },
    help: { $in: req.body.help },
  };
```
Hiermee zeg ik dat als het een ouderen account is hij zorgmedewerker accounts moet laden zowel als andersom en zeg ik dat in iedergeval 1 van de oudereneigenschappen, zorgmedewerkereigenschappen en help overeen moet komen.


Hierna redirect ik in de post request en maak ik titels voor de volgende pagina als volgt:
```js
if (req.body.account === 'ouderen') {
careTradesTitle = 'Mijn eigenschappen:';
oldTradesTitle = 'De zorgmedewerker wil dit graag van de ouderen:';
}
if (req.body.account === 'zorgmedewerker') {
oldTradesTitle = 'Mijn eigenschappen:';
careTradesTitle = 'Wat de ouderen verwacht van jou:';
}

res.redirect('/users');
```

En zeg ik bij het renderen van users dit:
```js
app.get('/users', async (req, res) => {
  const users = await db.collection('profiles').find(query).toArray();

  res.render('pages/users', {
    users,
    oldTradesTitle,
    careTradesTitle,
  });
});
```
Ik haal dus de nieuwe users uit de database op met de query die ik net heb aangemaakt.

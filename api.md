# API's
Voor deze feature heb ik 2 API's gebruikt, waarvan 1 web API en 1 Public API. Ze zijn beide gefocust op het registreren van de gebruiker.

## The web API
De web API waar ik gebruik van heb gemaakt is de URL API, met deze API kun je URL's aanmaken en verwijderen. Ik heb gebruik gemaakt van de method `createObjectURL()`. Hiermee kun je een file, blob of mediaSource object nemen en hiervan een object URL maken. Met deze object URL kan je dan meerdere dingen doen. Ik zelf heb deze gebruikt om een preview te geven van de profielfoto die je via een input invuld.
[[/images/web-api.png|api]]
### Hier zie je de input, dit is de afbeelding. Als je dus op deze afbeelding drukt kan je een photo uploaden, als je dit gedaan hebt krijg je een preview als volgt:
[[/images/web-api2.png|api]]
Nu zie je een preview van jou foto, ook kan je nogmaals op de foto klikken om hem aan te passen.
### the code:
```js
const img = document.querySelector('.img');

document.getElementById('pictureUser').addEventListener('change', (event) => {
  if (event.target.files.length !== 0) {
    const imgFile = event.target.files[0];
    const imgSrc = URL.createObjectURL(imgFile);
    img.src = imgSrc;
  }
});
```
Hier neem ik het imgElement in een variabele. Hierna pak ik de pictureInput en zey ik hierop een `eventListener` ik maak gebruik van het change event en hiermee zie je dus of er iets aan de input is toegevoegd. Ik geef het event mee en check of er daadwerkelijk iets is geupload door middel van het if statement. Ik kijk of er iets in de event.target.files zit, zo ja dan pak ik deze file en maak ik hier een object URL van door middel van de methode `URL.createObjectURL()` en tot slot zet ik de `img.src` gelijk aan de nieuwe `imgSrc`.

## The public API
Ik heb voor een public API gekozen voor een API die een adress genereerd bij het invoeren van een postcode en huisnummer. Dit heb ik toegevoegd aan het formulier.

Ik heb voor deze API gekozen omdat het belangrijk is dat mensen weten waar je woont bij het vinden van hulp of een ouderen. 

Code:
```js
adressButton.addEventListener('click', async () => {
  if (zipCode.value && houseNumber.value) {
    zipCode.value.toUpperCase();
    fetch(
      `https://api.postcodedata.nl/v1/postcode/?postcode=${zipCode.value}&streetnumber=${houseNumber.value}&ref=domeinnaam.nl&type=json`
    )
      .then((response) => response.json())
      .then((apiData) => {
        const data = apiData;
        if (data.status === 'error') {
          errorMessage.textContent = 'Adress is onjuist';
        }
        if (data.status === 'ok') {
          city.textContent = data.details[0].city;
          street.textContent = data.details[0].street;
          zipCodeText.textContent = data.details[0].postcode;
          province.textContent = data.details[0].province;

          cityInput.value = data.details[0].city;
          streetInput.value = data.details[0].street;
          zipCodeTextInput.value = data.details[0].postcode;
          provinceInput.value = data.details[0].province;
        }
      })
      .catch((error) => {
        throw error;
      });
  }
});
```
Ik heb een button waarmee je een adress kan genereren, hierna maak ik een fetch call en voer ik hier de postcode en het huisnummer in. Hierna zet ik alle data die ik terugkrijg om in html. 
# Bouwen 

Omdat ik de keuze had gemaakt om een andere layout te hanteren volgens de huisstijl ben ik dit vervolgens gaan bouwen, het was goed om iets te gaan maken. Frisse start om iets moois te maken voor Vervoerregio Amsterdam.

Ik heb me erg gefocust op custom properties en om dit vaak te gebruiken in mijn werk. Soms moet ik nog wel de goede namen vinden maar voor de variabelen. Ik gebruik nu ook in de root een breedte en border-radius, erg makkelijk om alles goed in een keer te stijlen en makkelijk later aan te passen.

```css
:root {
  --c-white: #fff;
  --magenta: #b9005f;
  --teks-zwart: #111;
  --achtergrond: #eaeaea;
  --huistijl: linear-gradient(123.52deg, #cf0d4e 0%, #cd0069 100%);
  --panel-background: rgb(219, 219, 219);

  --radius: 0.6rem;
  --width: 90%;
}
``` 

## Form 

De opdrachtgever wou graag een pagina waarop je feedback kon schrijven aan de ontwikkelaar. Door de workshop van Suus kon ik dit toepassen in mijn pagina.

Dit is de opbouw die gebruikt heb:

```html
          <fieldset>
            <legend>Vragen Ontwikkelaar</legend>
            <label for="Firstname">Voornaam</label>
            <input id="firstname" type="text" required />

            <label for="lastname">Achternaam</label>
            <input id="lastname" type="text" required />
          </fieldset>
```

***






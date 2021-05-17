## Progressive enhancement
Progressive enhancement zorgt ervoor dat gebruikers de best mogelijke website ervaring krijgen. 
Het principe is dat een website begint met een sterke basis, waarna de website in een aantal stappen
uitgebreid wordt om de website nog beter te maken. Het idee is dus dat een website simpel begint,
maar steeds verder wordt uitgebreid naar een steeds complexere website. Het komt er dus op neer dat 
er eerst gefocust wordt op de content van een website.

Als progressive enhancement wordt toegepast zorgt het ervoor dat de website voor elke browser en voor 
elke browser werkend is en stabiel is. Zo kunnen gebruikers met een verouderde browser nog steeds de website
bezoeken met de basiswebsite, terwijl bezoekers met een moderne browser de extra features van de website kunnen zien.

### Toepassing van progressive enhancement
Bij het bouwen van een website met progressive enhancement wordt er als eerst gefocust op de HTML met daabij
de content van de pagina. Dit is de eerste laag van de website en deze is dus ook het belangrijkst. Als deze laag werkt 
kan elke bezoeker, ongeachte de browser, de website bezoeken waar het voor bedoelt is.

De tweede laag is de CSS. Hiermee kan de website gestijld worden en dit zorgt ervoor dat alles op de website op de goede plek staat.
Als er nog hele oude browsers zijn die geen CSS ondersteunen, kan de bezoeker evengoed de content zien van de website.

De laatste laag is JavaScript. Hiermee kunnen animaties en interactieve elementen toegevoegd worden aan een website.
Dit is het minst belangrijk aan een website, waardoor het ook niet nodig is om een website te bekijken of gebruiken.
De website kan dus ook gebruikt worden zonder deze laag.

### Eigen toepassing van progressive enhancement
Ik heb dit aan mijn app door middel omdat de CSS niet nodig is. Als de CSS wegvalt ziet de website er minder
netjes uit, maar de content van de website is nog steeds leesbaar. Dit is bijvoorbeeld mogelijk door het downloaden van
de fonts, in plaats van door de fonts te linken. 

Voor JavaScript geldt hetzelfde. De ervaring van de website is minder leuk, maar de content is nog steeds te zien.

### Scope
In JavaScript zijn twee type scopes, namelijk: 
- Global scope
- Local scope

De scope bepaald de zichtbaarheid van een variabele. Varabelen die gedefinieerd zijn in een functie
zijn namelijk niet zichtbaar buiten die functie. 

#### Global scope
Een globale scope zijn variabelen die buiten een functie gedefinieerd zijn, zodat de variabele
over het hele document zichtbaar is. 
Bijvoorbeeld:
```javascript
const subject = 'front-end development'

function frontEnd() {
  // hier kan de variabele subject gebruikt worden
}

function backEnd() {
  // ook hier kan de variabele subject gebruikt worden
} 
```

#### Local scope
Een lokale scope is een variabele die gedefinieerd wordt in een functie. Hierdoor kan de rest van het
document niet bij de variabele en dus de inhoud daarvan niet zien. Omdat lokale variabelen niet buiten de functie worden herkent, kunnen dezelfde namen gebruikt worden in een andere scope. Deze optie is een veiligere keuze, omdat de data van de variabele niet over de hele website beschikbaar is. Bijvoorbeeld:
```javascript
function frontEnd() {
  const subject = 'front-end development'
  // de variabele kan hier gebruikt worden
}

function backEnd() {
  // hier kan de variabele niet gebruikt worden
}
```

#### Block statements
Block statements, zoals if statements en for loops, maken geen nieuwe scope aan. Als een variabele wordt aangemaakt in een 
if statement, is deze variabele ook toegankelijk buiten het statement. 

**Dit geldt alleen voor variabelen die gedeclareerd zijn met `var`. Variabelen die gedeclareerd zijn met `let` of `const` worden wel toegevoegd aan de scope.**

Bijvoorbeeld:

```javascript
if (true) {
    var name = 'Tom';
    let likes = 'Coding';
    const skills = 'JavaScript and CSS';
}

console.log(name); // 'Tom'
console.log(likes); // Uncaught ReferenceError: likes is not defined
console.log(skills); // Uncaught ReferenceError: skills is not defined
```

### Context
De context in JavaScript heeft te maken met `this`. De definitie van `this` wordt bepaald door een object van een functie. Als `this`
lokaal wordt aangeroepen laat het alle informatie in de console zien, omdat `this` in dat geval gekoppeld is aan de window, dus het hele document.

Als `this` wordt aangeroepen in een object, laat het alleen alle waarden van het object zien. 

Voorbeelden van `this` in een object:
```javascript
var person = {
  firstName: "Tom",
  lastName : "van den Berg",
  id     : 1,
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};

console.log(person.fullName()) // Tom van den Berg
```

### Hoisting
Functies en variabelen worden in JavaScript van nature naar boven geplaatst. Variabelen verplaatsen zich dus automatisch naar het begin van de scope. 
Dit houdt in dat een variabele gebruikt kan worden voordat deze gedeclareerd is. Bijvoorbeeld:

Normaal: 
```javascript
var a = 5;
console.log(a); // 5
```

Hoisting:
```javascript
a = 5;
console.log(a);
var a; // 5
```

Dit werkt alleen als een variabele gedeclareerd wordt met `var`. Als een variabele gedeclareerd wordt met `const` of `let`,
worden de wel herkend en naar boven verplaatst, maar de inhoud van variabelen worden niet geïnitialiseerd. 

### Closure
Een closure is een combinatie van functies die aan elkaar zijn gekoppeld. Een closure geeft toegang tot variabelen in een functie die buiten de scope staan, vanuit een functie in een scope. 

Voorbeeld van closure;
```javascript
function makeFunc() {
  var name = 'Tom';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```

In dit voorbeeld kan de closure `myFunc()` bij de variabele `name`. Dit komt omdat die waarde wordt meegegeven in de functie. 
Door closure hebben alle variabelen en functies toegang tot elkaar, zelfs als deze in elkaar zijn genest. Dit is ook waarom closing zo handig is.


### Bronnen:
#### Progressive enhancement
- Dwyer, S. (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? Smashing Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/
- Veroude, S. (2015, 18 mei). Ontwikkelen met progressive enhancement · Fronteers. fronteers.nl. https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement

#### Scopes
- JavaScript Scope. (z.d.). W3schools.com. Geraadpleegd op 12 mei 2021, van https://www.w3schools.com/js/js_scope.asp
- Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript

#### Context
- JavaScript this. (z.d.). W3schools.Com. Geraadpleegd op 17 mei 2021, van https://www.w3schools.com/js/js_this.asp

#### Hoisting
- JavaScript Hoisting. (z.d.). W3schools.Com. Geraadpleegd op 17 mei 2021, van https://www.w3schools.com/js/js_hoisting.asp
- JavaScript Hoisting (with Examples). (z.d.). Programiz.Com. Geraadpleegd op 17 mei 2021, van https://www.programiz.com/javascript/hoisting

#### Closure
- Closures - JavaScript | MDN. (2021, 27 april). Https://Developer.Mozilla.Org/. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
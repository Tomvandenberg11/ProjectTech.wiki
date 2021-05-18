Voor de computer maakt het niet uit hoe de code eruit ziet, maar als code wordt gebruikt door meerdere developers is het belangrijk dat de code er netjes uit ziet en makkelijk leesbaar is. 

### HTML
Duidelijke structuur is belangrijk voor HTML pagina's. Ook is het handig om commands te schrijven bij verschillende stukken code, zodat jijzelf en andere developers weten waar het stuk over gaat.
Ook moet het gebruik van div's geminimaliseerd worden en in plaats daarvan moeten sections worden gebruikt. Ook moeten de namen van classes en id's logisch zijn.

### CSS
De CSS code moet goed gestructureerd zijn. De stylesheet wordt meestal heel onoverzichtelijk doordat er veel code in staat. Zo is het 
het handigst als de CSS in volgorde staat van de HTML, zodat het makkelijker te vinden is. Ook is het gebruik van commands boven elk nieuw deel handig, zo is de onderscheid goed te zien.

### JavaScript
Het gebruik van duidelijke namen van variabelen of functies kan hierbij goed helpen, ook het gebruiken van commands als toelichting op de code is een goede aanvulling om de code leesbaarder te maken. 
Voorbeeld:
```javascript
// contact title
const contactTitle = document.querySelector('h1')
```


Ook het gebruik van consistente namen voor variabelen en functies bevordert de gebruiksvriendelijkheid van de code. Voorbeeld:

Fout:
```javascript
const contacttiteltje = document.querySelector('h1')
```

Goed:
```javascript
const contact-title = document.querySelector('h1')
```

Ook is het belangrijk om consistent te zijn met de namen van de functies en variabelen. Gebruik bijvoorbeeld altijd camelCase als dit gebruikt 
wordt door andere developers. 

## Bronnen
- McDermott, R. (z.d.). ryanmcdermott/clean-code-javascript. GitHub. Geraadpleegd op 18 mei 2021, van https://github.com/ryanmcdermott/clean-code-javascript
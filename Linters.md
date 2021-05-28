Linters zijn packages of hulpprogramma's die de geschreven code analyseerd, waardoor fouten in de code snel gezien worden. Deze packages zijn meestal aanpasbaar, waardoor er geen irritante foutmeldingen in beeld komen. 

### JS Lint
JS Lint is de linter met de minste configuratiemogelijkheden. De linter is dus vrij basic. Deze linter is de oudste linter
die gebruikt kan worden. Doordat de linter vrij basic is is het makkelijker te gebruiken.

### JS Hint
JS Hint is een mix van JS Lint en ES Lint. Er zijn een aantal opties, maar niet zo veel als bij ES Lint het geval is. 

### ES Lint
Deze linter is heel uitgebreid, er zijn dus veel aanpassingen nodig om deze linter optimaal te gebruiken, waardoor het gebuik 
een stuk lastiger is dan JS Lint. Omdat de aanpassingen eindeloos zijn, kan de linter wel helemaal naar wens worden ingesteld.

De linter die ik gebruik is ESLint. Deze linter zit wordt gesupport door mijn editor WebStorm dus deze is heel makkelijk te gebruiken.
Om de linter in het gewenste project te installeren moet de volgende command uitgevoerd worden in de terminal:

`npm install eslint`

Hierna wordt er een configuratie bestand aangemaakt in de projectmap, waarin de configuratie van de linter wordt aangegeven.

## Bronnen
- ESLint | WebStorm. (z.d.). WebStorm Help. Geraadpleegd op 10 mei 2021, van https://www.jetbrains.com/help/webstorm/eslint.html
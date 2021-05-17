## Lokaal
### Clonen
Om de app lokaal te laten draaien moet het project eerst lokaal worden gecloned. 
Als dit stukje code gerunt wordt in de terminal wordt de repository lokaal gecloned:

`gh repo clone tomvandenberg11/ProjectTech.git`

Ga eerst naar de folder waarin je wilt dat het project gecloned wordt. Je kan in de terminal navigeren met `cd` met daar achter de map waar je heen wilt.

Daarna is het nodig om `node` en `npm` geinstalleerd te hebben op je lokale computer. Als je deze stappen gevolgd hebt, worden met `npm install` de benodigde packages gedownload.

### Database
De app heeft een database met daarin de data voor de app. Deze app gebruikt daarvoor [MongoDB](https://www.mongodb.com/). 
Je hebt een account nodig om een database aan te maken. Hier kan je dan vervolgens alle gewenste data in zetten.
Als je een database hebt aangemaakt is het wel nodig om de configuratie te laten werken. In het .env file staan een aantal invoervelden die
ingevuld moeten worden:

`MONGO_USER=` gebruikersnaam MongoDB database hier

`MONGO_PASS=` wachtwoord MongoDB database hier

`MONGO_URI=` link MongoDB database hier

### Running
Als je de bovenstaande stappen gevolgd hebt kan de app opgestart worden door `npm run server` te runnen in de terminal. 
Je ziet dan een bericht in de terminal staan op welke link de app te zien is.

## Heroku 

Om de app op een website te laten draaien is er een server nodig. Ik heb mijn app draaiend via de Heroku server.
Hiervoor moet je ook eerst een account aanmaken. Vervolgens moet je een project aanmaken die je op de server wilt zetten. Daarna moet je kiezen hoe je de app wilt koppelen. 
Ik heb ervoor gekozen om deze te koppelen met mijn GitHub repository. De deployment heb ik op auto-deployment gezet,
zodat de app op Heroku automatisch update als er nieuwe pushes zijn naar GitHub. Om de database te 
koppelen is het nodig om via de settings de 'Config vars' in te vullen van de database. Dit werkt hetzelfde als lokaal dus:

`MONGO_USER=` gebruikersnaam MongoDB database hier

`MONGO_PASS=` wachtwoord MongoDB database hier

`MONGO_URI=` link MongoDB database hier
## Heroku 

Om de app op een website te laten draaien is er een server nodig. Ik heb mijn app draaiend via de [Heroku](https://id.heroku.com/login) server.
Hiervoor moet je ook eerst een account aanmaken. Vervolgens moet je een project aanmaken die je op de server wilt zetten. Daarna moet je kiezen hoe je de app wilt koppelen. 
Ik heb ervoor gekozen om deze te koppelen met mijn GitHub repository. De deployment heb ik op auto-deployment gezet,
zodat de app op Heroku automatisch update als er nieuwe pushes zijn naar GitHub. Om de database te 
koppelen is het nodig om via de settings de 'Config vars' in te vullen van de database. Dit werkt hetzelfde als lokaal dus:

`MONGO_USER=` gebruikersnaam MongoDB database hier

`MONGO_PASS=` wachtwoord MongoDB database hier

`MONGO_URI=` link MongoDB database hier

### Andere opties

Een aantal andere opties om een server te gebruiken zijn bijvoorbeeld:

- AWS
- Google App Engine
- Back4App
- Firebase
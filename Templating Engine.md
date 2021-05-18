Er zijn een aantal mogelijkheden om JavaScript templates te gebruiken. Door middel van templates is het mogelijk om stukken code opnieuw te gebruiken
en dus zo efficient mogelijk te kunnen coderen. Ook is het met templating mogelijk om data vanuit een database aan de voorkant van de website te laten zien, zonder
een back-end taal zoals PHP te hoeven gebruiken. 

Het gebruiken van een templating engine kan door aangegeven worden in de `server.js`. Tijdens het renderen van een pagina kan meegegeven worden welke
templating engine gebruikt kan worden, bijvoorbeeld:

```javascript
app.set('view engine', 'ejs')
```

Ik heb twee templating engines onderzocht:

#### Pug
Pug heeft het voordeel dat het heel minimaal is. Hierdoor is de code wat overzichtelijker, maar het maakt het lastiger om te begrijpen, bijvoorbeeld:

```pug
doctype html
html(lang='en')
 head
   title Hello, World!
 body
   h1 Hello, World!
   div.remark
     p Pug rocks!

```

Zoals in het voorbeeld hierboven te zien is is de code heel minimaal, maar het is wat lastiger om te begrijpen waar welke tag bij hoort en waar welke
tag sluit. 

#### EJS
Voor deze app heb ik voor deze template engine gekozen. Dit omdat deze template het meeste op normale HTML lijkt, en dus mij het makkelijkst leek om mee
te werken. 

```ejs
<%- include('header'); -%>
<h1>
  Title
</h1>
<p>
  My page
</p>
<%- include('footer'); -%>
```

De tags werken hetzelfde zoals in HTML. De content vanuit de database kan worden ingeladen door middel van haakjes, bijvoorbeeld:  `<% title &>`.


### Bronnen
- Tate, D. (2018, 13 maart). JavaScript Templating: What is Templating? - Darlene Tate. Medium. https://medium.com/@BuildMySite1/javascript-templating-what-is-templating-7ff49d97db6b
- Getting Started – Pug. (z.d.). Pugjs.Org. Geraadpleegd op 18 mei 2021, van https://pugjs.org/api/getting-started.html
- EJS -- Embedded JavaScript templates. (z.d.). Ejs.Co. Geraadpleegd op 18 mei 2021, van https://ejs.co/
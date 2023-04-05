# Analyseren 

20-3 

Ik heb de leertaak doorgelezen, en gekeken naar wat ik voor elk deel van de dev cycle ga doen. Ik ga voor ontwerpen een wireflow en een breakdown maken. Met bouwen ga ik node, express en ejs  gebruiken. Ik ga een .env file proberen te maken. Ik wou een zoek functie maken maar bij deze sprint valt de user story over reserveren beter dus ik ga die kiezen. Ik denk dat het te veel werk gaat worden om beide te doen zeker omdat ik ook nog naar de kaart moet kijken. Voor intregeren zet ik mijn site weer life met cyclic. Voor testen staan er sites om te gebruiken om te kijken of je website in verschillende browsers werkt. 
  

# Ontwerpen 

20-3  

Ik heb een wireflow en een breakdown gemaakt.  

<img src="" alt="">  

Mijn wireflow begint op het home scherm, dat is ook de overzichts pagina. Je komt op de detail pagina door op de knop met het i'tje te klikken. Je ko t op de booking pagina door of onder in het menu op book te drukken of door op book later te klikken bij de smartzone. Alle pagina's hebben een data base error state. Er zijn twee errors voor als je een smartzone wilt reseveren. Of er mist informatie/informatie is niet goed ingevuld, en de plek kan niet beschikbaar zijn. Als het gelukt is om een smartzone te reserveren ga je terug naar de overzichtspagina en krijg je een melding die je verteld dat de reservering gelukt is. 


<img src="" alt="">  

Ik heb een breakdown gemaakt met html elementen die ik denk nodig te hebben. Ik heb een header en een nav. Ik heb twee sections een met het overzicht en een met het formulier. In het formulier heb ik fieldset imputs en labels nodig. 


3-4 
Ik heb een site map en een control flow gemaakt van mijn site. 

<img site map>

In deze site map staan de twee pagina's die ik heb gemaakt, ze bestaan beide uit partials. De eerst pagina is de pagina met de kaart als je daar naar de book site gaat kom je op de tweede pagina. De book pagina is in prince een pagina maar op basis van de url parameters die meegegeven worden, word er al wat informatie in het formulier ingevult, dus ik heb het als meerder pagina's getekent.
  

<img control flow> 

In deze control flow staat hoe de routes can de index en de book pagina gaan, ook staat er hoe de post route gaat. 

# Bouwen 

22-3  

Ik heb een route gemaakt voor mijn formulier en ik heb een post geschreven. Ik heb en begin gemaakt aan het formulier. Bij de get route voor het formulier was er een error die uiteindelijkj opgelost is door de hele laptop opnieuw optestarten zonder enig idee waarom dat de error verholpen heeft. Het probleem was eerst dat ik in de nav verkeerd naar de booking site verwees maar toen dat opgelost was bleef de site laden terwijl de search site wel bereikbaar was. Na het opnieuw opstarten werkte het wel weer fatsoenlijk.   

29-3

Ik heb bij het stylen van een link een nieuwe css property gevonden, ik wou dat mijn link niet naar een andere regel versprong.

```css
a {
white-space: nowrap;
}
```  

Ik heb aan de styling van mijn site gewerkt en aan de javascript. Ik heb mijn formulier wat beter styling gegeven en de overzichtspagina heb ik gestyled. Ik heb in javascript gewerkt aan de datum meegeven als je op book now drukt en dat je niet in het verleden kunt boeken.

30-3
Ik heb ervoor gezorgd dat wanneer je op de book now link klikt de datum automatisch ingevult word op vandaag. En ik heb ervoor gezorgd dat als je op book later of op book now klikt de smartzone correct ingevult word.

Dit is hoe de post er uiteindelijk uit is komen te zien.
Eerst wordt de tijd aangepast zodat het in het format staat waarin de API het wilt hebben. Dan geef ik een url mee waarvan een deel uit een .env bestand komt. Die worden in een post Json meegestuurd. En dan voor ik een get uit zodat de data om de website opnieuw te laden er is. 

``` js
  app.post('/post', (request, response) => { 
    request.body.timeStart = request.body.dateStart + 'T' + request.body.timeStart + ':00Z'; 
    request.body.timeEnd = request.body.dateEnd + 'T' + request.body.timeEnd + ':00Z';    
    let url = `${process.env.API_URL}/reservations`
    postJson(url, request.body).then((data) => {
      let newReservation = { ... request.body} 
     if (data.data.id.length > 0) {
          response.redirect('/?reservationPosted') 
      }
      else {
      const errorMessage = data.message //als er een foutmelding is word die in een variable gezet
      const newData = { error: errorMessage, values: newReservation }

        let urlSmartzones = `${process.env.API_URL}/smartzones` 
        fetchJson(urlSmartzones).then((smartzones) => { 
          let id = request.query.id || 'clene4gw60aqg0bunwwpawr1p'
          let time = request.query.time 
          let url = `${process.env.API_URL}/reservations?id=${id}`
          fetchJson(url).then((reservations) => { 
            let data = {smartzones: smartzones, reservations: reservations}
            response.render('book', {smartzones: data.smartzones.smartzones, selectedSmartzoneId: id, time: time})
          })
        })
      }
    })
  })
```

# Intregeren

20-3  

Ik heb de code die ik van de vorige sprint heb in deze reposetory gezet. Ik heb insomnia gedownload om te helpen met het kijken wat er met de API gebeurt. 
  

# Testen 

 31-3
Ik heb mijn site op een ipod touch met safari versie 6 getest. 

De css styling werkt niet, maar in principe is de site nog steeds te gebruiken.
De javascript werkt ook niet, dus als je een datum invult word niet automatisch de andere datum ook ingevuld. Ook werkt de failsafe om te voorkomen dat je een datum in het verleden selecteerd niet. 
Als je een reservatie maakt en je het formulier verstuurd crashed de site (het bleek niet de site te zijn maar aan de api/code te liggen). 


Ik heb ook mijn site op verschillende browsers getest.

In edge heb ik geen problemen gevonden. Je kan nog steeds goed door de site tabben, je kan niet in het verleden reserveren. Als ik op book now klik dan vult hij alle info in. 

In firefox gaat het met de focus nog mis. De focus verdwijnt op de book now linkjes. Ook kom je de select niet in met tab en enter.

Ik heb hem in chrome gebouwd dus daar werkt alles.

Ik safari stond er naast mijn smartzone lijst een witte balk waarvan ik geen idee heb waarom hij er inzit. Voor de rest is alles wel functioneel. 
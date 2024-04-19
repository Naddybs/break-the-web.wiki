
#  Usability en Performance in het web

## Wat is usability in het web?
Usability in het web gaat over hoe gemakkelijk een webapplicatie kan worden gebruikt door gebruikers. Het omvat verschillende aspecten, zoals de bruikbaarheid van de interface, de navigatie op de website, de duidelijkheid van de inhoud en de snelheid waarmee de pagina's laden. Kortom, het gaat er eigenlijk om dat gebruikers zonder problemen kunnen vinden wat ze zoeken en acties kunnen uitvoeren.

### De 5 principes van web usability
<details><summary>Lees meer..</summary>

`1. Availability:` Availibility oftewel bescjikbaarheid, gaat over hoe gemakkelijk het is om toegang te krijgen tot je website. Dit kan worden beinvloed door de webhosting die je gebruikt en hoe goed je website werkt op verschillende apparaten.

`2. Clarity:` Clarity oftewel duidelijkheid, is belangrijk voor de bruikbaarheid van een website. Als de vormgeving van je website bezoekers afleidt of in de war brengt, zullen ze moeite hebben om te vinden wat ze zoeken. Houdt het dus simpel en zo duidelijk mogelijk. 

`3. Recognition:` Recognition oftewel herkenning, gaat over hoe snel gebruikers leren hoe ze je website moeten gebruiken. Het moet gemakkelijk zijn voor bezoekers om de belangrijkste functies van je website te vinden en te begrijpen.

`4. Credibility:` Credbility oftewel geloofwaardigheid, gaat over het vertrouwen van de gebruiker. Het is belangrijk om transparant te zijn over je bedrijf en doelen om geloofwaardigheid op te bouwen.

`5. Relevance:` Relevance oftewel relevantie, gaat over of de inhoud van je website interessant is voor je bezoekers. Dit draait echt om de behoeften van je doelgroep.

[Lees hier meer over de principes van web-usability](https://99designs.com/blog/web-digital/website-usability-principles/)
</details>

### Waarom is usability belangrijk?
Usability is belangrijk omdat het direct van invloed is op de ervaring van de gebruiker. Een website met goede usability maakt het gemakkelijk voor gebruikers om te vinden wat ze nodig hebben, waardoor ze tevreden zijn en meer geneigd zijn om terug te komen. Het gaat allemaal om de indruk die je website uiteindelijk achterlaat op de gebruiker en de impact die het heeft.


***

## Performance en toegankelijkheid
Performance in het web gaat over hoe snel een website laadt en reageert op de interacties van gebruikers. Het omvat verschillende aspecten, zoals laadtijden, reactiesnelheid en de gehele responsiveness van je website. Gebruikers kunnen afhaken als een website te langzaam is. Snelle laadtijden zorgen dus voor een betere gebruikerservaring en kunnen zelfs van invloed zijn op de ranking van de website in zoekmachines.

Een goede performance is niet alleen belangrijk voor de gebruikerservaring, maar ook voor de toegankelijkheid van een website. Snelle laadtijden zijn vooral belangrijk voor gebruikers met oudere apparaten. Bovendien kunnen trage websites problematisch zijn voor gebruikers met een beperkte mobiliteit of di afhankelijk zijn van hulpmiddelen voor toegankelijkheid. Door te zorgen voor een snelle en responsieve website wordt de toegankelijkheid verbeterd en bereik je een grotere groep gebruikers.


***

## Core web vitals en hun rol in de user experience
[Lees hier meer over in dit artikel](https://web.dev/articles/vitals)

Core web vitals zijn een set van specifieke gebruikersgerichte performance indicatoren die door google zijn gedefinieerd, en die de gebruikerservaring van een website meten. Het zijn dus eigenlijk metingen die laten zien hoe snel een website laadt, hoe snel je ermee kunt werken en hoe stabiel de pagina is tijdens het gebruik.

Er zijn 4 belangrijke metingen (vitals):

[Lees hier meer over in dit artikel](https://www.speak.nl/nieuws/google-core-web-vitals-optimaliseren)

<img width="707" alt="Schermafbeelding 2024-04-17 om 17 36 29" src="https://github.com/Naddybs/break-the-web/assets/144009698/2f47ae62-196b-40d4-b737-8672f9b621bd">

`1. Largest Contentful Paint (LCP):` Dit meet hoe snel de belangrijkste inhoud van een pagina laadt. Het moet binnen 2.5 seconden gebeuren voor een goede gebruikerservaring.

`2. Cumulative Layout Shift(CLS):` Dit meet hoe stabiel de pagina is tijdens het gebruik, bijvoorbeeld of knoppen verschuiven terwijl je erop klikt. Het moet zo laag mogelijk zijn, 0.1 of minder.

`3. First Input Delay (FID):` Dit meet de interactiviteit van een website. Dit betekent hoe snel de website reageert wanneer een gebruiker voor het eerst probeert te interacteren. Bijvoorbeeld door een formulier in te vullen. Het moet minder dan 100 milliseconden zijn voor een goede gebruikerservaring.

`4. Interaction to Next Paint(INP):` Dit meet hoe snel je met de pagina kunt interacteren, zoals klikken op knoppen. Het moet binnen 200 milliseconden gebeuren voor een goede gebruikerservaring.

Het is belangrijk om te streven naar deze doelen om ervoor te zorgen dat je website snel, gebruiksvriendelijk en stabiel is voor de meeste gebruikers.



***
## Render tree construction en user experience
De render tree construction is het proces waarbij de browser de HTML en CSS code van een webpagina analyseert en omzet un de visuele elementen zie je ziet wanneer je de pagina bekijkt. Denk aan de tekst, afbeeldingen,knoppen en andere elementen die je op een website ziet. 

Een efficiente render tree construction is belangrijk omdat het bijdraagt aan een snelere laadtijd van de pagina en een soepelere gebruikerservaring. Als de rednerboom snel en effcient wordt opgebouwd, kan de pagina sneller worden weergegeven,wat de gebruikerservaring verbetert.

##  Verbeteren van de render tree construction
Om de RTC te verbeteren en de performance van de website te optimaliseren, kan je een paar dingen doen:

[Lees hier meer over in dit artikel](https://www.codemotion.com/magazine/frontend/web-developer/advanced-web-performance-optimization/)

### Verbteren van prestaties in de core functionality met code:
Om de peformance van de core functionality van je website te verbeteren, kun je verschillende technieken gebruiken:

`1. Lazy loading:`
<details><summary>Wat is het?</summary>
Als je veel afbeeldingen op je website hebt, kun je lazy loading implementeren. Met Lazy loading hoef je niet Alle afbeeldingen tegelijk te laden wanneer de pagina wordt geladen. In plaats daarvan worden de afbeeldingen pas geladen wanneer ze in het zichtbare deel van de pagina komen. Hierdoor wordt de laadtijd verkort, omdat dus alleen de afbeeldingen die momenteel nodig zijn worden geladen.
</details>

* Dit kan je doen door  het HTML attribuut `loading=“Lazy”` toe te voegen aan je img tags.

`2. Code splitting: `
<details><summary>Wat is het?</summary>
Stel dat je een grote JS codebase hebt die alle functies van je website bevat. Elke keer dat een gebruiker je website bezoekt, moet de browser de volledige JS code downloaden, ook als er maar een deel nodig is. Met code splitsing kan je je JS code opsplitsen in kleinere modules die alleen worden geladen wanneer ze nodig zijn. Op deze manier wordt de laadtijd van je website verkort omdat alleen de relevante code wordt gedownload. 
</details>

* Dit kan je doen door tools zoals, `Webpack `dat automatisch code splitsing kan toepassen op je JS.


`3. Caching: `
<details><summary>Wat is het?</summary>
Stel je website bevat veel statische bronnen, zoals CSS bestanden, JS bestanden en afbeeldingen. Telkens wanneer een gebruiker je website bezoekt, moeten deze bronnen worden gedownload vanaf de server, zelfs al zijn ze niet gewijzigd sinds het laatste bezoek. Met caching kunnen deze bronnen worden opgeslagen in de cache van de browser van de gebruiker, zodat ze niet telkens opnieuw hoeven te worden gedownload bij elk bezoek aan de website. 
</details>

* Dit kan je doen door caching headers in te stellen op je server
https://quasar.dev/quasar-cli-webpack/lazy-loading/







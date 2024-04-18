# Performance test & internet snelheid van Pinterest
In deze testfase heb ik de prestaties en de internetsnelheid van de website pinterest getest. Hiervoor heb ik gebruik gemaakt van de website PageSpeed insights.

## Resultaten op de mobiele versie van Pinterest:
<img width="957" alt="Schermafbeelding 2024-04-19 om 00 06 18" src="https://github.com/Naddybs/break-the-web/assets/144009698/f9f75c99-968e-480a-a8e2-b86f8107faf4">

### Performance:
De mobiele versie van Pinterest behaalde een performance score van 26, heel laag :/. 
`**First Contenful Paint(FCP):** `Het duurde 8,4 seconden voordat de eerste inhoud van de pagina zichtbaar was

`**Largest Contentful Paint(LCP):**` De grootste content werd pas na 21,2 seconden geladen.

`**Total Blocking Time(TBT):** `Tijdens het laden van de pagina waren er totaal 2530 milliseconden blokkeringen.

`**Cumulative Layout Shift(CLS):** `Er vond een kleine layout shift plaats met een score van 0.003. Dit is dus wel goed.

`**Speed index:** `De totale snelheidsindex was 13,7 seconden.


## Resultaten op de desktop versie van Pinterest

<img width="902" alt="Schermafbeelding 2024-04-19 om 00 50 52" src="https://github.com/Naddybs/break-the-web/assets/144009698/662f2351-40b2-4585-a516-b95446aa4ea8">

### Performance:
De desktop versie van pinterest behaalde een score van 31, al iets beter.

`**First Contentful Paint(FCP):** `Het duurde 2,2 seconden voordat de eerste inhoud op het scherm verscheen nadat de website was geladen.

`**Largest Contentful Paint(LCP):**` Het duurde 4,7 seconden voordat het grootste stuk inhoud op het scherm verscheen.

`**Total Blocking Time(TBT):** `De tijd dat de browser werd geblokkeerd door taken van hoge prioriteit was in totaal 1.540 milliseconden.

`**Cumulative Layout Shift(CLS):** `Er waren 0 onverwachte layout shifts

`**Speed Index:**` De totale snelheidsindex van de pagina was 4,5 seconden. Dit is beter dan de mobiele versie.

`## Conclusie resultaten:`
Het is interessant om te zien dat de performance op mobiel en desktop verschillen. Desktops hebben namelijk vaker snellere internetverbindingen en zijn krachtigere apparaten. Over het algemeen laden de webpagina's langzamer op mobiele apparaten. Op mobiel was gebleken dat het bvb langer duurde voordat de eerste inhoud op het scherm verscheen (FCP) en het grootste stuk inhoud werd geladen (LCP), vergeleken met de desktop.

_Om de performance van beide te verbeteren kunnen er een paar stappen worden ondernomen. _

`Voor mobiel kan je:`
- Afbeeldingen optimaliseren (https://imageoptim.com/mac) voor een snellere laadtijd
- Onnodige JS code te minimaliseren of verwijderen
- Lazy loading implementeren om alleen de zichtbare inhoud naarmate je scrollt direct te laden.

`Voor desktop kan je:`
- gebruik van caching, desktop computers hebben vaak meer opslagruimte. hierdoor kan je statische bronnen zoals css en js opslaan in de cache van de browser. Dit vermindert de laadtijd voor gebruikers die de site opnieuw bezoeken.
- Je kan afbeeldingen en media van hogere kwalitwit gebruiken zonder dat het ten koste gaat van de laadtijd of performance.

## Diagnostische gegevens geresulteerd uit de testen (mobiel & desktop)

<img width="959" alt="Schermafbeelding 2024-04-19 om 01 27 33" src="https://github.com/Naddybs/break-the-web/assets/144009698/2bb75e3a-358b-4b1c-b9f5-dd7fbf23135f">

<img width="954" alt="Schermafbeelding 2024-04-19 om 01 27 01" src="https://github.com/Naddybs/break-the-web/assets/144009698/16c64007-9969-440b-a075-c86de0269558">

### Een paar punten hiervan geanalyseerd met mogelijke oplossingen:
Er zijn een paar punten weergegeven die aangeven wat er precies verkeerd is gegaan. Hierbij ga ik analyseren wat pinterest kan doen om de perfomance te verbeteren.
<details>
`**JS uitvoeringstijd verkorten:**` 

De JS code duurde te lang om uitgevoerd te worden, dit vertraagt de laadtijd van de pagina. Dit kan verbeterd worden door de JS code te verbeteren en onnodige functies te verwijderen.

`**Afbeelding LCP vooraf laden:** `

Laad belangrijke afbeeldingen (heros, grote visuals) eerder om de laadtijd van de pagina te verkorten. Zo kunnen gebruikers de belangrijkste visuele inhoud sneller zien wanneer ze de pagina openen.

`**Geef afbeeldingen het juiste formaat:** `

Lever afbeeldingen met het juiste formaat om mobiele data te besparen en de laadtijd te verbeteren.

`**Lever afbeeldingen in moderne indelingen:** `

Moderne afbeeldingsindelingen, zoals webP, bieden betere kwaliteit dan oudere indelingen zoals JPEG of PNG. Door dit te doen kan de bestandgrootte worden verkleind en word dus de laadtijd van de pagina verbeterd.

`**Voorkom dat verouderde JS wordt geleverd aan moderne browsers:**`

Verwijder onnodige JS code voor een snellere laadtijd.

`**Lever statische items met een efficiente cachebeleid:**`

Statische bronnen zoals CSS, JS bestanden en afbeeldingen kunnen worden gecachet in de browser van de gebruiker. Hierdoor hoeven de bronnen niet steeds opnieuw te worden gedownload bij elk bezoek aan de website, wat de laadtijd kan verkorten. Stel dus een cachebeleid in om de statische items snel te kunnen laden vanuit de cache van de browser.

`**Laad afbeeldingen die niet in beeld zijn nog niet:** `

Door alleen afbeeldingen te laden die momenteel zichtbaar zijn voor de gebruiker, voorkom je onnodig dataverbruik en belasting van de server, wat de laadtijd van de pagina verbeterd. 

* Dit kan je verbeteren met `lazyloading`, hieroor worden de afbeeldingen dus pas geladen wanneer ze nodig zijn.

`**Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van webfonts:** `

De tekst op de pagina moet zichtbaar blijven, ook tijdens het laden van de webfonts. Door ervoor te zorgen dat de standaard lettertypen tijdelijk wordt weergegeven totdat de webfonts zijn geladen, blijft de tekst leesbar en verbeter je de gebruikerservaring. 

* Dit kan je bereiken met `de CSS functie "font-display"`, dit bepaalt hoe webfonts worden weergegeven en zich gedragen tijdens het laden. Door deze functie te gebruiken met `de waarde "swap"` zorg je er dan voor dat de standaardlettertype tijdelijk wordt weergegeven tot de webfonts worden geladen.
</details>



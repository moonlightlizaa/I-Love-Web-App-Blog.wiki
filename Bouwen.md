# Bouwen

Hier documenteer ik de belangrijkste delen van mijn bouwfase💗 

**Inhoud:**

* [💗 - Sidebar Navigation: Issue & Oplossing](https://github.com/moonlightlizaa/i-love-web-app/wiki/Bouwen#sidebar-navigation-issue--oplossing)
* [💗 - Prismic: Slicemachine](https://github.com/moonlightlizaa/i-love-web-app/wiki/Bouwen#prismic-slicemachine)

***

## Sidebar Navigation: Issue & Oplossing

Voor mijn site heb ik een sidebar navigation. Ik heb deze gemaakt met hulp van een [tutorial](https://www.youtube.com/watch?v=aLjAyF0N-GE) op YouTube van Open Source Coding. Vervolgens had ik voor mijn layout een grid gemaakt, waarin de content van de website aan de rechterkant te zien is. Dit ging opzich heel makkelijk, omdat ik heel vaak met een grid werk.

![bwslast-2](https://github.com/moonlightlizaa/i-love-web-app/assets/106411511/9b417927-de0d-45d6-a3a5-6379b81b10ce)


Werken met een tutorial is soms handig, maar kan ook met problemen komen. Er is in deze video gebruik gemaakt van jQuery. Ik heb hier zelf helemaal geen ervaring mee. Dus ik liep tegen het volgende probleem aan:

* Wanneer je de website opent, is de sidebar navigation open. Maar als ik de sidebar sluit, moet de content een beetje meer naar links gaan. Dit is in de tutorial niet behandeld, dus moet ik het zelf doen. 

### Hoe heb ik het uiteindelijk opgelost?

Ik heb als eerste meerdere bronnen opgezocht op Google om dit te doen. ([W3Schools](https://www.w3schools.com/howto/tryit.asp?filename=tryhow_js_sidenav_push), [StackOverflow](https://stackoverflow.com/questions/54904903/sidebar-push-content) en nog veel meer) Maar niets werkte. 

Dus dan ga ik naar mijn _last resort_ ChatGPT. Dit gaat ook niet altijd direct in 1 keer goed. Daarom gebruik ik dit bijna nooit meteen. Het is eigenlijk net zoveel werk als zelf alle bronnen opzoeken, lezen en uitproberen. Na MEERDERE prompts was het eindelijk gelukt. 

***Het belangrijkste waar ik altijd op let wanneer ik ChatGPT gebruik voor hulp, is dat ik wel begrijp wat er in de code gebeurd.**

![bwslast-3](https://github.com/moonlightlizaa/i-love-web-app/assets/106411511/3c17e76c-5c7d-4244-96fe-74b490c273c3)

**Breakdown:**

1. Met het eerste deel van de code word er gekeken of de sidebar open of dicht is:

` if ($(".sidebar").hasClass("active")) {`
<br>
`      $("body").css("grid-template-columns", "300px 1fr");`
<br>
`    } else {`
<br>
`      $("body").css("grid-template-columns", "300px 1fr");`

2. Dit zorgt ervoor dat de grid template word aangepast gebaseerd op of de sidebar open of dicht is. Als het open is dan is de breedte 300px, als het gesloten is dan is het 130px

`function toggleGrid() {`
<br>
`    var sidebarWidth = $(".sidebar").width();`
<br>
`    var newGridTemplate = sidebarWidth > 130 ? "130px 1fr" : "300px 1fr";`
<br>
`    $("body").css("grid-template-columns", newGridTemplate);`
<br>
`  }`

### Evaluatie

Voor nu ben ik blij dat het uiteindelijk wel gelukt is. Misschien ga ik in de toekomst nog meer leren of jQuery zelf, omdat ik nu nogsteeds niet heel veel erover weet (behalve dat het een JavaScript Library is.) Waarschijnlijk kon het ook op een andere (en zelfs betere) manier. Maar voor nu is dit goed.

## Prismic: Slicemachine

Ik gebruik voor mijn website als headless CMS Prismic. Ik vind dit een makkelijke CMS om te gebruiken en heb een goede developer experience hiermee. Prismic werkt met Slices die je in Slicemachine kan opbouwen. Hieronder leg ik uit wat ik heb gedaan om mijn content voor de homepage in Prismic te maken als een slice. 

Op de home page heb ik mijn about me, portfolio en blog CTA sections (zie voorbeeld hieronder). Ze hebben precies dezelfde opmaak en content en hierdoor is het makkelijk om hier een slice van te maken en kan ik deze gewoon blijven gebruiken.

![bwslast-4](https://github.com/moonlightlizaa/i-love-web-app/assets/106411511/8d626c39-76dc-4fa1-be60-2afd8da0e4c4)

In de `localhost:9999` kan je Slicemachine opstarten. Hierin kan je page types, custom types en slices maken. Ik heb een nieuwe slice aangemaakt en het de naam "CtaBlock" gegeven. Daarna heb ik fields erin toegevoegd. Ik heb naar mijn Figma bestand gekeken om te kijken welke fields ik nodig heb. Het bestaat uit de volgende delen: 

* Een titel
* Tekst
* Button met een link naar de bijbehorende pagina

Hiervoor heb ik aan mijn slice de volgende fields toegevoegd:

* Key Text: voor de titel (titel)
* Rich Text: voor de tekst (tekst)
* Key Text: voor de button tekst (label)
* Link: voor de link naar de andere pagina (link)

Hieronder heb ik nog een screenshot om het duidelijker te maken. Ook heb ik een screenshot toegevoegd, zodat je later nog kan zien hoe de slice eruit ziet. 

![bwslast-5](https://github.com/moonlightlizaa/i-love-web-app/assets/106411511/c886826e-b9db-4ed2-bc87-c545d046b015)

### Content toevoegen in Prismic

Vervolgens is het tijd om de slice die we net hebben gemaakt te vullen met content. In Prismic heb ik de homepage al staan dus die kan ik gewoon selecteren om aan te passen. Je kan een slice toevoegen. Ik heb de CtaSlice toegevoegd aan de home page. Het fijne van werken met slices is dat je de volgorde kan aanpassen door de slice op een andere plaats te slepen. 

Hieronder heb ik een screenshot waarin je kan zien hoe ik mijn content heb ingevuld. Je kan via de link field heel makkelijk naar een andere Prismic pagina linken. Dat vind ik heel fijn, want dan werkt het gelijk. 

![bwslast-6](https://github.com/moonlightlizaa/i-love-web-app/assets/106411511/719c4e74-b995-4cee-858b-45f40538fb88)
***Er is nu ook een live preview beschikbaar als je content aanpast via Prismic maar ik weet nog niet precies hoe het werkt.**

### Slice in de code

Als laatst moet de slice nog aangepast worden in de code, want als je naar de website gaat zie je een placeholder in plaats van de content die nu in Prismic staat. 

Hiervoor ga je naar je code en open je de folder "Slices" in de lib folder. Vervolgens kan je in de `index.svelte` alles klaarzetten voor de slice. Dat ziet er zo uit:

![bwslast-7](https://github.com/moonlightlizaa/i-love-web-app/assets/106411511/fa81fbc0-f7ec-416e-978d-3b604730abfc)

Als je teruggaat naar de Slicemachine in `localhost:9999` en de slice opent kan je de code snippets bekijken. Deze kan je gelijk in de 
`index.svelte` plakken. Daarna is de content wel gelijk te zien

![bwslast-8](https://github.com/moonlightlizaa/i-love-web-app/assets/106411511/bf46b508-4e33-4e7a-aee2-b558d4407233)

Vervolgens ziet dat er in de code zo uit. Ik zet ze altijd nog in aparte sections of articles omdat ik de styling nog wil veranderen.
De styling kan je gewoon in hetzelfde bestand met de `<style>` tag aanpassen. 

Voor de styling heb ik precies mijn voorbeeld in Figma nagebouwd. Ik ben hiervoor **mobile first** begonnen. 

* De font van de titel is Quincy CF
* De font van de tekst is Montserrat
* Er zijn ook custom properties voor de kleuren, maar deze zijn vastgelegd in `app.html`

![bwslast-9](https://github.com/moonlightlizaa/i-love-web-app/assets/106411511/1fdc0b77-450b-4a99-9cf3-29d7af7ac6fd)

### Belangrijke Bronnen

Op deze manier gebruik ik Prismic Slices om de website op te bouwen. Deze stappen blijf ik elke keer gebruiken. Ik heb een groot deel hiervan zelf moeten uitzoeken met de volgende bronnen: 

* [What is Slicemachine?](https://prismic.io/docs/slice-machine)
* [What is a slice?](https://prismic.io/docs/slice)
* [Deze YouTube playlist](https://youtube.com/playlist?list=PLUVZjQltoA3wnaQudcqQ3qdZNZ6hyfyhH&si=bUh5yy1OPFfCzyfy)
* [Documentatie Slices](https://prismic.io/docs/slice-machine#slices)
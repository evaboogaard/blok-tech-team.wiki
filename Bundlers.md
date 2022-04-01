In het kopje ‘Perfomance’ hebben we het al een beetje overgehad hoe je je website sneller in zou kunnen laden. Dit zorgt natuurlijk voor een snellere en betere user experience. Een manier om dit te doen is om alle css files of/ en javascript files samen te voegen in een gezamelijke file. Dit zal ervoor zorgen dat de browser minder regels moet aflezen wat zal resulteren in een sneller ladende site. Dit proces kan gemakkelijk gedaan worden door bundlers. Een bundler is een tool waardoor je deze files samen kan voegen tot een bestand, zodat je dit niet handmatig hoeft te doen. Dit is natuurlijk ideaal voor een developer om te gebruiken. Naast dat het je tijd bespaard, zal dit ook helpen dat er geen fouten komen te staan in het samengevoegde document. In dit onderzoek zal ik paar bundlers gaan onderzoeken en kijken wat de voordelen van deze bundlers zijn. Aan het einde van het onderzoek zal ik er een kiezen. Deze zal ik voorstellen aan het team en we zullen dan gezamenlijk beslissen of we deze bundler willen gaan gebruiken voor ons eigen project. 

De bundlers die ik zal onderzoeken zijn:


-	Parcel 
-	Webpack 
-	Browserify 
-	ESbuild 


__Parcel__

Parcel is een bundler die vooral bekend staat voor zijn snelheid en effectiviteit. Het neemt je mee door het hele proces van het starten van een project tot het online gooien van je applicatie. 

De tools die parcel aanbiedt zijn:

-	Image optimization: parcel ondersteund en helpt je met het optimalizeren van de images op je website. Denk onder andere aan resizing en converting van de afbeeldingen. 
-	Minification: Parcel zal je hele code, JavaScript, CSS en HTML maximaal optimaliseren om zo je website sneller te laten laden. 
-	Parcel supports lazy loading by splitting the bundle into small pieces 
-	Claims to be 10x-20x faster than other JavaScript-based tools 










__Webpack__

Webpack is een van de populairste bundlers die nu op de markt staat. Naast het bundelen van al je documenten heeft het meerdere functies die je kan gebruiken om het gebruik van Webpack zo efficiënt mogelijk te maken. Het staat er bekend om dat het makkelijk te gebruiken is en het makkelijk is om het te begrijpen. 

De tools die Webpack aanbiedt zijn: 

-	Optie om plugins te gebruiken om meer features aan je bundler te koppelen
-	Met gebruik van long-term caching mechanisme wordt het bouwen en laden van je applicatie een gemakklijk en snel proces. 
-	Er worden loaders gebruikt om documenten bij elkaar te voegen
-	Maakt gebruik van Hot module replacement waardoor je documenten kan aanpassen zonder dat je je hele applicatie hoeft te herladen. 



__Browserify__

Browserify is ook een populaire bundler die bekend staat als de grootste concurrent van Webpack. Het is makkelijk te gebruiken en biedt, net als de andere bundlers, andere functies aan naast het bundlen van  code. 
 
De tools die Browserify aanbiedt zijn:
-	Makkelijk te gebruiken als je ervaring hebt in Node.js
-	Supports CSS and SCSS files
-	Heeft plugins ( worden ook wel transforms genoemd ) nodig om alles samen te voegen en leesbaar te maken voor de browser 

__ESbuild__

Esbuild heeft als doel om de snelste bundler te zijn die op dit moment op de markt zijn. Het is vergeleken met de andere bundlers best nieuw waardoor er niet veel mensen van af weten. Daarnaast zijn ze nu nog vooral bezig met het verbeteren en opbouwen van de bundler. 

De tools die ESbuild op dit moment aanbiedt zijn:
-	Maakt gebruik van een API voor JavaScript
-	Een aanbod voor verschillende plugins die gedownload kunnen worden
-	Is snel en effectief zonder het gebruik van een cache



__Mijn keuze__

Na dit onderzoek heb ik veel kunnen leren over de verschillende blundlers die momenteel op de markt staan. Ik heb nu een duidelijk overzicht en kan nu goed gaan kijken naar welke bundler geschrikt zou kunnen zijn voor ons project. ESbuild is wat ik in het onderzoek best nieuw waardoor het momenteel niet veel functies heeft die relevant zou kunnen zijn voor ons project. Browserify zou een goede optie kunnen zijn maar heeft plugins nodig om het te laten werken. Dit neemt weer tijd in om alles te installeren en te onderzoeken. Webpack zou ook een hele goede optie kunnen zijn. Het is makkelijk te gebruiken en geeft de mogelijkheid om verder te groeien door het gebruik van plugins. Maar ik kies persoonlijk voor Parcel omdat de features goed passen bij ons project. Het zal alle images die wij op onze website hebben zo optimalizeren en in laden zonder dat het de snelheid van de website beinvloed. Verder staat het bekend als de snelste bundler die op de markt staat. 


__Bronnen:__

-	https://parceljs.org
-	https://dev.to/underscorecode/javascript-bundlers-an-in-depth-comparative-is-webpack-still-the-best-bundler-in-2021-59jk
-	https://enlear.academy/top-5-javascript-module-bundlers-for-2021-e6fe17657fb
-	https://esbuild.github.io

Dit stuk is geschreven door Anneke 
# Performance

## Lazy Loading

Lazy loading is een techniek wat gebruikt wordt om je website sneller in te laten laden. Zonder het gebruik van lazy loading worden alle componenten van de website gelijk ingeladen wat veel tijd kan innemen, vooral als het een grote website is. Met het gebruik van lazy loading worden alle componenten die deze attribute hebben, pas ingeladen op het moment dat de gebruiker bijna bij de component is. Dit zal dus ervoor zorgen dat de site sneller laad omdat de website niet alles hoeft te laden. 

## Less HTTP requests and Compression

In een onderzoek van Yahoo is er uitgekomen dat 80% van de tijd dat de website nodig heeft komt door de http requests. Daarom is het belangrijk om als developer goed naar je code te kijken om te kijken of alle code echt nodig zijn om je website te kunnen runnen. Als je het aantal van http request kan verminderen zal dit het laden van de website veel verbeteren. 

Verder zou het ook helpen als je verschillende files samenvoegt. Met een grote website heb je veel verschillende files die natuurlijk ook ervoor zorgen dat het inladen van de website wat langer duurt. Dit kan verbeterd worden als je files samenvoegt door middel van bundlers. Bundlers voegen files samen en zorgt voor minder wit ruimte. Dit maakt het natuurlijk niet makkelijker om te lezen maar dit zorgt er wel voor dat de browser minder regels hoeft in te laden. 

## Asynchronous loading 

De Css en JavaScript zijn vaak grote files die veel regels bevatten om de website te runnen. Maar niet alle regels worden altijd gelijk gebruikt. Dit komt natuurlijk omdat de gebruiker niet gelijk de hele site in een oogopslag te zien krijgt. Dit kan verbeterd worden door het gebruik van asynchroon laden. Als de code synchronisch is getypt dan zal de browser van boven naar beneden gelezen worden. Dit zorgt ervoor dat de files niet verder worden gelezen als een stukje code wat tijd nodig heeft om volledig te laden. Om je code asynchroon te typen zorgt het ervoor dat de code verder wordt gelezen op het moment dat een stukje code langer tijd nodig heeft om te laden. 


## Sources
* https://filipvitas.medium.com/lazy-load-images-with-zero-javascript-2c5bcb691274
* http://expressjs.com/en/resources/middleware/compression.html
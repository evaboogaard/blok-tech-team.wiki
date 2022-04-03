# Error Handling
## Wat is error handling en waarom zou je het moeten toepassen?
Bugfixing is vrij lastig en het kan soms erg lang duren voor je de error gevonden en opgelost hebt, error handling kan je hierbij helpen. Error handling helpt je namelijk met het op sporen van de errors en helpt je om de gevonden errors vervolgens zo snel mogelijk op te lossen. Dit is dus niet iets wat je per se moet gebruiken, maar het scheelt je een hoop tijd en hoofdpijn als je wel error handling toepast in je code.

## Soorten errors
Alle errors zijn onder te verdelen in twee categorieën: operational errors en programmer errors. Bij een operationele error worden er fouten verwacht in de Node.js-runtime die afgehandeld moeten worden, dit betekent dus niet dat de applicatie zelf bugs bevat. Denk bij een operationele error aan een ongeldige gebruikers invoer of een fout bij het connecten met de server. 
Programmer errors komen voort uit een slecht geschreven code, de fout ligt hier dus bij de programmeur. Denk hierbij aan een asynchrone functie zonder callback of onjuiste parameters die worden doorgegeven aan een functie.

Het is belangrijk om het verschil tussen deze twee soorten errors te weten, omdat je dan niet onnodig je applicatie plat hoeft te leggen. Stel er treedt een operational error op omdat de gebruiker een ongeldige input heeft gegeven, is het heel onhandig om de hele applicatie opnieuw op te starten. Daartegenover staat dat wanneer er een programmer error optreedt, het geen nut heeft om de app met bug draaiende te houden. Je kan in dat geval beter de applicatie even offline te halen om de bug op te lossen.

## Hoe pas je error handling toe?

### Error objects
Het eerste dat je moet weten over error handling zijn error objects. Hier zie je een voorbeeld van hoe zo een error object eruit kan zien:
```
throw new Error ('Something went wrong')
```
Bij een error object gebeuren er twee dingen; er wordt een error object aangemaakt en wordt vervolgens aangeroepen (throw). Het aanmaken van dit object wordt gedaan met ```new Error ('Something went wrong')```. ```new``` is het keyword voor een nieuw errorobject, ```Error``` is de naam die je het error object meegeeft (hier kun je dus zelf een geschikte naam voor bedenken) en ```('Something went wrong')``` is de message die in de console log verschijnt als de error optreedt.
Nu het error object is aangemaakt, kunnen we het door middel van ```throw``` versturen. Het throw keyword zorgt ervoor dat het programma wordt stopgezet en de errormessage verstuurd wordt naar de console log.


### Try/catch statement
```
try {
  // some code
} catch (e) {}
```

### Promises
```
doSomething1()
  .then(doSomething2)
  .then(doSomething3)
  .catch(err => console.error(err))
```

### Async/await
```
async function someFunction(){
  try{
    await someOtherFunction()
  } catch (err) {
  
```


## Toepassing van error handling in Dinder



Door Pip 

https://sematext.com/blog/node-js-error-handling/

https://www.geeksforgeeks.org/how-to-handle-errors-in-node-js/#:~:text=Error%20handling%20is%20a%20mandatory%20step%20in%20application,because%20their%20behavior%20may%20vary%2C%20unlike%20synchronous%20functions.

https://stackify.com/node-js-error-handling/

https://nodejs.dev/learn/error-handling-in-nodejs
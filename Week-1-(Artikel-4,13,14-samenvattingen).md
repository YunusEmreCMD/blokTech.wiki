## Artikel 4 ) Datastructure: Objects & Arrays

### Datastructure: Objects & Arrays
Getallen, Booleans en strings zijn de gegevens waaruit datastructuren zijn opgebouwd. 

### Datasets
Verschillende soorten cijfers kunnen als “string” worden opgeslagen, maar dit is niet de juiste manier. Gelukkig biedt Javascript een gegevenstype dat specifiek bedoeld is voor het opslaan van reeksen waarde (dit kan alle soorten waarde zijn). Dit gegevenstype wordt een “array” genoemd, dit wordt geschreven als een lijst met waarden tussen vierkante haken, gescheiden door komma’s:

> laat  listOfNumbers  = [ 2 , 3 , 5 , 7 , 11 ];

> console . log ( listOfNumbers [ 2 ]);

> // → 5 

> console . log ( listOfNumbers [ 0 ]);

> // → 2 

> console . log ( listOfNumbers [ 2  -  1 ]);

> // → 3

Om de waarde uit een array te halen, gebruiken we vierkante haken met daarin de index (de positie van de waarde in de array). De eerste index van een array is 0 en niet 1. Het eerste element wordt dus als volgt opgehaald:

`listOfNumbers[0]`

### Properties
Bijna alle Javascript-waarden hebben eigenschappen, “null” en “undefined” zijn uitzonderingen. Een voorbeeld is `myString.length` (om de lengte van de string uit te lezen). 
De 2 belangrijkste manieren om toegang te krijgen tot eigenschappen in Javascript zijn met een punt en met vierkante haken. Beiden `value.x` en `value[x] `geven toegang tot een eigenschap. Het verschil hierin is dat “x” in `value.x` de naam van de eigenschap is. En “x” in `value[x]` is een eigenschap die opgehaald wordt.

### Methods
Elke string heeft een `toUpperCase `en `toLowerCase `eigenschap, dit worden methodes genoemd. Zie hier een voorbeeld van een enkel methodes om een array te manipuleren:

`let sequence = [1, 2, 3];`
`sequence.push(4);`
`sequence.push(5);`
`sequence.push("hello");`
`sequence.push(82);`
`console.log(sequence);`
`// → [1, 2, 3, 4, 5]`
`sequence.pop();`
`sequence.pop();`
`// → 5`
`console.log(sequence);`
`// → [1, 2, 3, 4]`

De push methode voegt waarden toe aan het eind van de array, en de pop methode doet het tegenovergestelde, die haalt namelijk de laatste waarde weg uit de array.
De delete operator, verwijderd een object. De in operator bekijkt of het object zich bevindt in de string.

> delete anObject.left;

> console.log(anObject.left);

 
### Wat andere relevante operators:

> console.log(Object.keys({x: 0, y: 0, z: 2}));
> // → ["x", "y", "z"]

> let objectA = {a: 1, b: 2};
> Object.assign(objectA, {b: 3, c: 4});
> console.log(objectA);
> // → {a: 1, b: 3, c: 4}


### Multability

Strings, getallen en booleans kunnen niet worden veranderd. Objecten daarentegen wel. 



***

## Artikel 13 ) Javascript and the browser

### Netwerken en internet
Computer netwerken bestaan al sinds 1950. Het “internet”, wat in 1980 is ontstaan, is tot stand gekomen door verschillende machines over de hele wereld met elkaar te verbinden en dit voort te zetten. 
Deze netwerken worden gebruikt om verschillende computer met elkaar te laten communiceren, dit wordt ook wel “network protocol” genoemd. Denk bijvoorbeeld aan het versturen van mailtjes, bestanden of het op afstand bedienen van computers.
Hypertext Transfer Protocol, ook wel “HTTP” genoemd, is een protocol voor het ontvangen van bestandsdelen en informatie, zoals webpagina’s en foto’s. Dit protocol geeft de server een regel code, waarin de bestandsdelen en de versie van de protocol die gebruikt wordt. Dat ziet er zo uit:
GET /index.html HTTP/1.1

Transmission Control Protocol (TCP) is een protocol dat ervoor zorgt dat alle apparaten die verbonden zijn aan het internet met elkaar kunnen communiceren. Een TCP-verbinding werkt als volgt: De ene computer wacht en luistert naar andere computers, totdat deze begint te communiceren. Om verschillende soorten communicatie te ontvangen heeft elke computer een poort die deze opvangt. 
De luisterende computer wordt ook wel de “server” genoemd en de computer die wilt verbinden noemen we de “client”.

### Het web
Het World Wide Web is een reeks protocollen en indelingen waarmee we webpagina's in een browser kunnen bezoeken. Het “web” gedeelte in de naam verwijst naar het feit dat dergelijke pagina’s gemakkelijk naar elkaar kunnen linken, hier kunnen gebruikers doorheen.
Om deel uit te maken van het web moet het apparaat op internet zijn aangesloten en op poort 80 te laten luisteren met een HTTP-Protocol, zodat het apparaat kan communiceren met andere apparaten.
 
Elk document op het web wordt genoemd door een Uniform Resource Locator, of beter bekend als “URL”, die ziet er ongeveer zo uit:

`  http://eloquentjavascript.net/13_browser.html `
 `| | | | `
 `protocol serverpad`

Apparaten die met het internet zijn verbonden krijgt een IP-adres. Een nummer dat kan worden gebruikt om berichten naar andere apparaten te sturen (bijvoorbeeld: 149.210.142.219 of 2001:4860:4860::8888) Dit is hetzelfde als een domeinnaam.

_Apparaat – Server – Document_

## HTML & Javascript
Html staat voor Hypertext Markup Language, dit is een documentformaat dat wordt gebruikt voor webpagina’s. Bestaande uit tags, die de structuur van het document bepaald. Dit is een voorbeeld stukje:

![Code Screenshot](https://github.com/YunusEmreCMD/blokTech/blob/main/images/FED-Samenvatting-Code-Screenshot.PNG)

`<!doctype html>` Vertelt de browser de pagina te interpreteren als moderne HTML.

Door de HTML-tag <script> te gebruiken kan je Javascript in het document toevoegen.

### In the sandbox
Programma’s dat gedownload kan worden via het internet kunnen gevaarlijk zijn, je data kan gestolen worden, je kunt een virus krijgen en/of je kan gehackt worden. Browsers limiteren daarom de mogelijkheden/rechten van Javascript, het limiteren van mogelijkheden/rechten van programma’s wordt “Sandboxing” genoemd. Je kunt veel nuttige dingen doen, maar het is beperkt.

### Compatibility and the browser wars
In de begin fase van het internet domineerde een browser, genaamd Mosaic. Daarna volgde Netscape en vervolgens Microsoft Internet Explorer. In deze tijd ontstond de “Browseroorlog”. Het was een moeilijke tijd voor de mensen die webpagina’s schreven, de browsers zaten vol met bugs.
In het jaar 2000 kwam Mozilla Firefox, die veroverde de positie van Internet Explorer. Rond deze tijd kwam ook nog eens Google met Google Chrome en Apple met Safari. Later kwam Microsoft weer terug met een nieuwe versie, namelijk Microsoft Edge. Er was en is nog steeds een grote concurrentie in de browserwereld, vandaar de naam “Browseroorlog” destijds. 


***


## Artikel 14 ) The Document Object Model

De gegevensstructuur die de browser gebruikt om het de document weer te geven wordt het Document Object Model genoemd, afgekort “DOM”. 
Een datastructuur wordt een “Tree” genoemd, wanneer deze geen vertakkingen heeft. Dit wordt ook wel de “Root’ genoemd.
Een typische Tree heeft verschillende knooppunten, bijvoorbeeld ID’s en Waarden. Knooppunten kunnen “children” hebben, hierbij zijn de ID’s “Leaves” of knooppunten zonder children.

Een aantal Javascript eigenschappen:

`nodeType, childNodes, firstChilden, lastChild, null, previousSiblingen, nextSibling, appendChild, insertBefore, replaceChild, document.createTextNode, Array.from, getAttribute`

### Indeling & styling

Elementen die op de hele breedte worden weergegeven, noemen we “blokelementen”. Andere elementen die dat niet doen, worden “inline elementen” genoemd.
Met de offsetWidth en offsetHeight eigenschappen kun je zien hoeveel ruimte een element inneemt in pixels. De eigenschappen clientWidth en clientHeight geeft de ruimte binnen het element weer, zonder de border-width mee te rekenen.
Om de precieze locatie te achterhalen kan de getBoundingClientRect methode gebruikt worden (de top, bottom, left en right eigenschap wordt weergegeven, uitgaande van de elementen eromheen). Om de positie te achterhalen, relatief gezien van het gehele document, moet je de scrollpositie toevoegen, wat achterhaald kan worden door pageXOffset en pageYOffset te gebruiken.
De styling van een element kan aangepast worden met Javascript door “.style” te gebruiken met daar achter de eigenschap die je wilt wijzigen, zie hieronder en voorbeeld:

> p.style.color = “red”;

CSS staat voor Cascading Style Sheet

Selecteren van elementen kan op de volgende manieren:

`getElementByTagName, document.querySelector, Array.from`






 




 

Naar aanleiding van project Tech heb ik onderzoek gedaan naar Syntactically awesome style sheets oftewel Sass. Sass is CSS, maar dan veel uitgebreider met veel meer functies die het leven gemakkelijker maken. Alleen een klein dingetje is, de browser kan geen Sass code lezen, alleen maar CSS. Dus je zou de Sass code eerst moeten omzetten naar CSS, dit kan je doen door een Sass Compiler te gebruiken, ik heb hiervoor de extensie "Live Sass Compiler" geinstalleerd.

### Mogelijkheden met Sass

Zoals ik al zei is Sass veel uitgebreider dan Css, hier op een rij wat je kan doen met Sass, wat niet mogelijk is met CSS:

#### Variables maken
Door een dollar teken "$" te gebruiken kun je bijvoorbeeld een variabele aanmaken voor de tekstkleur. Deze variabele kan je dan steeds toepassen. Stel je zou in de toekomst de tekstkleur willen aanpassen, dan hoef je alleen maar de de kleur in de variabele aan te passen.

#### Code nesten 
Je kunt je code nesten, dit zorgt ervoor dat je niet de heletijd dezelfde code opnieuw hoeft te schrijven, en daarnaast vind ik het ook nog eens overzichtelijker. Je nest als het waren de verschillende (html)elementen in elkaar, in plaats van uit en door elkaar. Hieronder het verschil tussen CSS en Sass:

##### CSS

> section {

> }

> section div {

> }

> section div h2{

> }

##### Sass

> section {

>  div {

>  }

>   h2 {

>   }

> }


`section {`

 `div {`

 `}`
  `h2 {`

  `}`
`}`
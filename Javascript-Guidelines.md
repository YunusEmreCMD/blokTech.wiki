Het is belangrijk om je code zo overzichtelijk mogelijk te schrijven, niet alleen voor nu en jezelf is dit handig, Maar ook voor later en anderen. Het is goed om te weten wat je precies schrijft er waar je mee bezig bent. Je wilt je code niet alleen nu, maar ook jaren later kunnen en willen begrijpen. En niet alleen jij wilt dat, anderen willen dat ook, vooral als je open-source werkt waarbij anderen je code bekijken. Het is essentieel dat je zorgvuldig en clean te werk gaat. 

In dit artikel ga ik het hebben over een aantal onderwerpen die belangrijk zijn om aan te houden en goed op orde te hebben. Ik ga een aantal voorbeelden van mijn eigen code weer geven om te laten zien, maar ook van anderen wat goed en fout is.

## Variabele
Gebruik betekenisvolle en uitspreekbare variabele namen.

### fout
```js
var filterKnop = document.getElementById("filter-knop");
```

### goed
```js
var knnopppp = document.getElementById("filter-knop");
```


## Functies
Dit is 1 van de belangrijkste regels onder developers. Wanneer functies meer dan 1 ding doen zijn ze harder te composen en testen. Daarom is het handig om functies apart te schrijven, dit maakt de code wat cleaner.

### fout
```js
function emailClients(clients) {
  clients.forEach(client => {
    const clientRecord = database.lookup(client);
    if (clientRecord.isActive()) {
      email(client);
    }
  });
}
```

### goed
```js
function emailActiveClients(clients) {
  clients.filter(isActiveClient).forEach(email);
}

function isActiveClient(client) {
  const clientRecord = database.lookup(client);
  return clientRecord.isActive();
}
```
## ProxyParty
Die PartyAPI arbeitet viel mit dem Datentyp *ProxyParty*. Dieser Datentyp speichert nützliche Infos zu einer Party.

#### Initialisieren
```
ProxyParty party = new ProxyParty(ProxiedPlayer owner);
```

## Funktionen
```
//add Player to Party
party.join(ProxiedPlayer player);

//remove Player from Party
party.quit(ProxiedPlayer player);

//get all Member from Party
List<ProxiedPlayer> memberList = party.getMember();

//get Owner from Party
ProxiedPlayer owner = party.getOwner();
```
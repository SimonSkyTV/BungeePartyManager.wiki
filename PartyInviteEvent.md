## PartyInviteEvent
```
@EventHandler
public void onPartyInvite(PartyInviteEvent e){
	ProxiedPlayer host = e.getHost();
	ProxyParty party = e.getParty();
	ProxiedPlayer player = e.getPlayer();
}
```

Das **PartyInviteEvent** wir aufgerufen sobald ein Spieler in eine Party eingeladen wurde.
* `e.getHost()` gibt den *ProxiedPlayer* zurück der die Anfrage gesendet hat.
* `e.getParty()` gibt die *ProxyParty* zurück in welche der Spieler eingeladen wurde.
* `e.getPlayer()` gibt den *ProxiedPlayer* zurück welcher die Anfrage erhalten hat.
## PartyJoinEvent
```
@EventHandler
public void onPartyJoin(PartyJoinEvent e){
	ProxyParty party = e.getParty();
	ProxiedPlayer player = e.getPlayer();
}
```
Das **PartyInviteCloseEvent** wird aufgerufen sobald ein Spieler die Party-Anfrage angenommen hat, und somit der Party beigetreten ist.
* `e.getParty()` gibt die *ProxyParty* zurück in welcher der Spieler beigetreten ist.
* `e.getPlayer()` gibt den *ProxiedPlayer* zurück welcher der Party beigetreten ist.
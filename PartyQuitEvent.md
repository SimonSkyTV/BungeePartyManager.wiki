## PartyQuitEvent
```
@EventHandler
public void onPartyQuit(PartyQuitEvent e){
	ProxyParty party = e.getParty();
	ProxiedPlayer player = e.getPlayer();
	QuitReason reason = e.getReason();
}
```
Das **PartyQuitEvent** wird aufgerufen sobald:
* eine Spieler eine Party verlässt `Reason: QuitReason.NOMRAL_QUIT`
* ein Spieler aus der Party gekickt wird `Reason: QuitReason.KICK_QUIT`
* die Party aufgelöst wird `Reason: QuitReason.CLOSE_QUIT`

bei diesem Event haben wir zugriff auf folgende Parameter:
* `e.getParty()` gibt die *ProxyParty* zurück welche der Spieler verlassen hat.
* `e.getPlayer()` gibt den *ProxiedPlayer* zurück welcher die Party verlassen hat.
* `e.getReason()` gibt den Enum *QuitReason* zurück welcher aussagt weshalb der Spieler die Party verlassen hat.
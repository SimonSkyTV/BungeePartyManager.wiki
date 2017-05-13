## PartyInviteCloseEvent
```
@EventHandler
public void onPartyInviteClose(PartyInviteCloseEvent e){
	ProxiedPlayer host = e.getHost();
	ProxyParty party = e.getParty();
	ProxiedPlayer player = e.getPlayer();
	InviteCancelReason reason = e.getReason();
}
```
Das **PartyInviteCloseEvent** wird aufgerufen wenn:
* eine Party-Anfrage ausläuft `Reason: InviteCancelReason.TIMEOUT`
* eine Party-Anfrage abgelehnt wird `Reason: InviteCancelReason.DECLINE`
* eine Party-Anfrage angenommen wird `Reason: InviteCancelReason.ACCEPT`
* bereits eine Anfrage gesendet wurde `Reason: InviteCancelReason.CANCEL`
* Der Angefragte Spieler Party-Anfragen deaktiviert hat `Reason: InviteCancelReason.DISSABLED`

bei diesem Event haben wir zugriff auf folgende Parameter:
* `e.getHost()` gibt den *ProxiedPlayer* zurück der die Anfrage gesendet hat.
* `e.getParty()` gibt die *ProxyParty* zurück in welche der Spieler eingeladen wurde.
* `e.getPlayer()` gibt den *ProxiedPlayer* zurück welcher die Anfrage erhalten hat.
* `e.getReason()` gibt den Enum *InviteCancelReason* zurück welcher aussagt weshalb die Anfrage beendet wurde.
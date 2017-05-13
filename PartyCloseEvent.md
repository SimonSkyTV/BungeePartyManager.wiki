## PartyCloseEvent
```
@EventHandler
public void onPartyClose(PartyCloseEvent e){
	ProxyParty party = e.getParty();
}
```

Das **PartyCloseEvent** wir aufgerufen sobald eine Party aufgelöst wird.
* `e.getParty()` gibt die *ProxyParty* zurück welche aufgelöst wird.
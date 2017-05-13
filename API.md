## API

```
PartyAPI.invite(ProxiedPlayer player, ProxiedPlayer host, ProxyParty party);
```

Lädt den Spieler **player** in die Party **party** ein. Der Spieler **host** beschreibt den Spieler der die Anfrage sendet.

```
PartyAPI.acceptInvite(ProxiedPlayer player, ProxiedPlayer host, ProxyParty party);
```

Der Spieler **player** akzeptiert die Party-Anfrage in die Party **party** falls diese vorhanden ist. Der Spieler **host** beschreibt den Spieler der die Party-Anfrage gesendet hat.

```
PartyAPI.declineInvite(ProxiedPlayer player, ProxiedPlayer host, ProxyParty party);
```

Der Spieler **player** lehnt die Party-Anfrage in die Party **party** ab falls diese vorhanden ist. Der Spieler **host** beschreibt den Spieler der die Party-Anfrage gesendet hat.

```
PartyAPI.leaveParty(ProxiedPlayer player, ProxyParty party);
```

Der Spieler **player** verlässt die Party **party** falls er ein Mitglied dieser Party ist.

```
PartyAPI.getOwner(ProxyParty party);
```

Gibt den Owner der Party **party** als *ProxiePlayer* zurück.

```
PartyAPI.disbandParty(ProxyParty party);
```

Schliesst die Party **party**.

```
PartyAPI.togglePartyRequests(ProxiedPlayer player);
```

Aktiviert/Deaktiviert Party-Anfragen für den Spieler **player**

```
PartyAPI.canPlayerGetInvite(ProxiedPlayer player);
```

Gibt einen *boolean* zurrück ob der Spieler Party-Anfragen Aktiviert hat.

```
PartyAPI.getMember(ProxyParty party);
```

Gibt einer *List* zurück in der Alle Mitglieder der Party **party** als *ProxiedPlayer* gespeichert sind.

```
PartyAPI.getPlayerParty(ProxiedPlayer player);
```

Gibt die Party des Spielers **player** als *ProxyParty* zurück.

```
PartyAPI.isPlayerInParty(ProxiedPlayer player, ProxyParty party);
```

Gibt einen *boolean* zurück ob der Spieler **player** sich in der Party **party** befindet.

```
PartyAPI.isPlayerInParty(ProxiedPlayer player);
```

Gibt einen *boolean* zurück ob der Spieler **player** sich in einer Party befindet.

```
PartyAPI.sendPartyToServer(ProxyParty party, ServerInfo server);
```

Sendet alle Mitglieder der Party **party** auf den Server **server**.

```
PartyAPI.sendResourcePackToParty(ProxyParty party);
```

*Diese Funktion ist zum Aktuellen zeitpunkt noch nicht implementiert*.
Start by creating a new instance of `FortniteXMPP` by:
```java
final var configuration = new FortniteXMPPConfiguration(true, true, true);
final var xmpp = FortniteXMPP.newFortniteXMPP(username, password, FortniteXMPP.AppType.FORTNITE, FortniteXMPP.PlatformType.WIN, configuration);
```

The configuration used in this example has:
- Log exceptions/warnings enabled
- Load roster enabled
- Reconnect on error enabled

This will attempt to login to Fortnite, if that failed this will throw a `FortniteAuthenticationException`.

Finally, we can connect to the service.
```java
xmpp.connect();
```

Or you can connect async
```
xmpp.connectAsync(result -> {
                
});
```

```java
xmpp.onReconnect(v -> // do something {});
```

```java
xmpp.onConnected(v -> // do something {});
```

If `result` is false this indicates that the attempt made to connect failed.

# Cleanup
To cleanup and disconnect use, make sure to always do this or else you will be spammed with packets next connect.

```java
xmpp.disconnect();
```

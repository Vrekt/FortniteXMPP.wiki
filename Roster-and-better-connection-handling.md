For accounts with a large amount of friends problems can arise with the roster. The roster contains entries about a users presence and if there are too many entries to give then an error will be thrown. This is problematic because:
- It breaks the connection
- It could happen randomly

Its recommended to disable roster loading for accounts with more than 1K friends. Here's how:
```java
final var configuration = new FortniteXMPPConfiguration(true, false);
final var xmpp = FortniteXMPP.newFortniteXMPP(username, password, FortniteXMPP.AppType.FORTNITE, FortniteXMPP.PlatformType.WIN, configuration);
xmpp.connect();
```

This configuration has:
- Logging exceptions enabled
- Loading roster disabled

# Connection handling
If you run a service that runs 24/7 it may be desirable to automatically reconnect every X hours since the Fortnite access token only lasts 8 hours.
```java
final var configuration = new FortniteXMPPConfiguration(true, true, true, 7, TimeUnit.HOURS);
final var xmpp = FortniteXMPP.newFortniteXMPP(username, password, FortniteXMPP.AppType.FORTNITE, FortniteXMPP.PlatformType.WIN, configuration);
xmpp.connect();
```

This will reconnect every 7 hours.

# How to tell if a reconnection is in progress
```java
if(xmpp.isReconnecting()) // do something
```

```java
xmpp.onReconnect(v -> // do something {});
```

```java
xmpp.onConnected(v -> // do something {});
```

# Closing notes
If a connection error occurs then the library will attempt to automatically reconnect within the specified time from the configuration, or 5 seconds as default.


Start by building a `Fortnite` instance.

```java
var fortnite = DefaultFortnite.Builder.newInstance(username, password).build();
```

This will connect to Fortnite, next you can use this to build a `FortniteXmpp` instance.

```java
var xmpp = FortniteXmpp.newBuilder(fortnite).setApplication(AppType.FORTNITE).setPlatform(PlatformType.WIN).build();
```

Working with parties, requires `AppType.FORTNITE`. Otherwise, `AppType.LAUNCHER` will work just fine.

Platform is irrelevant in most cases.

Finally, you can connect.

```java
xmpp.connect();
```

# Cleaning up

This should be done when you exit the application, if the connection is not closed a few things happen:
 - Next time you connect you will get spammed with packets
 - Possible memory leaks 

```java
xmpp.disconnect();
```

This also clears and maps/lists created internally.
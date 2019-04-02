The `PresenceResource` can be used to collect session IDs, party information, and server information!

# Misc stuff
**If you want to only handle available presences: (this is already enabled by default)**
```java
xmpp.presence().setOnlyHandleAvailablePresences(true);
```

**If you want to reload the roster**

The boolean value indicates whether or not to wait for the roster to finish reloading. If this value is true the method will block until reloading is complete.

```java
xmpp.presence().reloadRoster(false);
```

**If you want to handle your whole friends list at once**
```java
xmpp.presence().handleAllRosterEntries();
```

# Notice
The `FortnitePresence` interface has a method `isValid`, which returns false if there was an error parsing the presence.

# Listener

You can implement `FortnitePresenceListener` and start listening to all presences sent to you.
```java
xmpp.presence().addPresenceListener(presence -> {
    if(!presence.isValid()) return; // always make sure its valid before continuing!
    System.err.println("Presence From: " + presence.accountId());
    System.err.println("Session: " + presence.sessionId().orElse("No Session"));
});
```

# Handler

Sometimes receiving all presences all the time isn't desirable, maybe you want to only receive presences from a certain set of users. With the `PresenceResource` this is possible.

Start by implementing `FortnitePresenceHandler`, here is an example implementation:
```java
public final class PresenceHandler implements FortnitePresenceHandler {

    private final Set<String> relevantAccounts = new HashSet<>();

    public PresenceHandler(final Set<String> relevantAccounts) {
        this.relevantAccounts.addAll(relevantAccounts);
    }

    @Override
    public boolean isActive() {
        return true;
    }

    @Override
    public boolean isReady() {
        return true;
    }

    @Override
    public boolean isRelevant(String accountId) {
        return relevantAccounts.contains(accountId);
    }

    @Override
    public void handlePresence(FortnitePresence fortnitePresence) {
        System.err.println("Session? " + fortnitePresence.sessionId().isPresent());
        System.err.println("Party? " + fortnitePresence.partyId().isPresent());

        System.err.println("Status: " + fortnitePresence.status());
    }
}
```

- `isActive` indicates if this handler is active or not.
- `isReady` indicates if this handler is ready for presences or not, useful for blocking operations.
- `isRelevant` indicates if a certain account ID is relevant to this handler.

When a new presence is received, the internal `PresenceResource` will ensure handlers are active, ready and the presence is relevant.

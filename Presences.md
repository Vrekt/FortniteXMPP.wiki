The `PresenceService` can be used to collect session IDs for matches and other information.

Start by implementing `FortnitePresenceListener`

```java
public class PresenceManager implements FortnitePresenceListener {

    @Override
    public void handlePresence(FortnitePresence fortnitePresence) {
        // handle the presence
    }
}
```

Then register it:
```java
service.addPresenceListener(new PresenceManager());
```

# Handle only available presences (online accounts)
```java
service.setOnlyHandleAvailablePresences(true);
```

# Reload the roster and collect new presences

This should be run every once and awhile, it will attempt to reload the roster internally and will also
get the current presence for each user on the accounts friends list and invoke handlePresence.

```java
        Executors.newSingleThreadScheduledExecutor().scheduleWithFixedDelay(() -> {
            service.handlePreviouslyCollectedPresences();
            service.reloadRoster(true); // this will block, false = non blocking
        }, 1000, 1000, TimeUnit.MILLISECONDS);
```


# Collect session IDs.
```java
    @Override
    public void handlePresence(FortnitePresence fortnitePresence) {
        fortnitePresence.getSessionId().ifPresent(sessionId -> {
            System.out.println("Player: " + fortnitePresence.getAccountId() +
                    "\nSession: " + sessionId +
                    "\nPlaying: " + fortnitePresence.isPlaying()
                    + "\nParty: " + fortnitePresence.getPartyId().orElse(""));
        });
    }
```

# Presence Handler

This class is used for cases where for example you have a discord bot and want to only collect a certain set of account IDS, (like those in a voice channel).

```java
           service.addPresenceHandler(new PresenceHandler() {
            @Override
            public boolean isActive() {
                // is this handler active? 
            }

            @Override
            public boolean isReady() {
                // is this handler ready? this is for performing any possibly blocking tasks you need to execute.
            }

            @Override
            public boolean isRelevant(String accountId) {
                // store a list of relevant accountIds for this method.
            }

            @Override
            public void handlePresence(FortnitePresence presence) {
               // handle the presence
            }
        });
```




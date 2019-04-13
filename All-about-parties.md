This page tries to cover everything about parties, including the capabilities of the library itself!

# Overview

**NOTICE**

This wiki is pretty much always outdated until I get around to update it/document more (which sucks).

If you are finding a method or something doesn't exist anymore check out the examples below. They are almost always updated because its what I use to test!

**EXAMPLES**

Check out my gist, currently two examples exist.

[FakePartyExample](https://gist.github.com/Vrekt/c6cb7cc3c9389a3faff7909f6f3d38e9)

[JoinPartyOnceInvitedExample](https://gist.github.com/Vrekt/49c89d1b0e21cde913757453ac13d47f)

**GENERAL**

All party requests (as in packets used to communicate to other party members) implement `PartyRequest`.

Initializing requests is done through the constructor. Here is an example of creating an invite request:
```java
final var invite = new PartyInvitation("662C71B64D7B44A3CDD7F780ECC6580A", "3B664AD44067353C6964D59BD1D8B710", xmpp.displayName());

final var invite = new PartyInvitation(party, xmpp.displayName());
```

To listen for certain requests or events you can implement `PartyListener`, and then register this with the `PartyResource`, as an example:
```java
xmpp.party().addPartyListener(this);
```

# How joining a party works
This section covers how joining a party works. Fortnite has a basic authentication system in place for joining parties.

`Myself` is referred to as the current connected account, `Recipient` is whoever we are communicating with.

**WHEN TRYING TO JOIN A PARTY INVITED TO**
- Recipient sends `com.epicgames.party.invitation`
- Myself receives the invitation and replies with `com.epicgames.party.joinrequest`
- Recipient receives the join request and replies with `com.epicgames.party.joinrequest.approved`
- Myself receives the join request approved and replies with `com.epicgames.party.joinacknowledged`
- Recipient replies with `com.epicgames.party.memberjoined`
- Recipient replies with `com.epicgames.party.data`
- Recipient replies with `com.epicgames.party.memberdata`
- Recipient receives join acknowledge and replies with `com.epicgames.party.joinacknowledged.response`
- Recipient replies with `com.epicgames.party.data`
- Recipient replies with `com.epicgames.party.updatepartyconfiguration`

**ANOTHER MEMBER IS JOINING A PARTY YOU CREATED**
- Myself sends `com.epicgames.party.invitation`
- Recipient receives the invite and responds with `com.epicgames.party.invitationresponse`
- Recipient receives the invite and responds with `com.epicgames.party.queryjoinability`
- Myself receives the query joinability and replies with `com.epicgames.party.queryjoinability.response`
- Recipient receives the query joinability response and replies with `com.epicgames.party.joinrequest`
- Myself receives the join request and replies with `com.epicgames.party.joinrequest.approved`
- Myself replies with `com.epicgames.party.memberjoined`
- Myself replies with `com.epicgames.party.data`
- Myself replies with `com.epicgames.party.memberdata`
- Recipient receives the join request approved and replies with `com.epicgames.party.joinacknowledged`
- Myself receives the join acknowledged and replies with `com.epicgames.party.joinacknowledged.response`
- Myself receives the join acknowledged and replies with `com.epicgames.party.data`
- Myself receives the join acknowledged and replies with `com.epicgames.party.updatepartyconfiguration`

# PartyMemberData

`PartyMemberData` is data about a party member. An example of what this contains:
- Their cosmetic loadout
- Their battle-pass information
- Their location (if they are in a game, a replay, etc)
- If they are emoting or dancing
- If they have readied up or preloaded content.
- How many players are left in their game.

You can create your own `PartyMemberData` like so:
```java
final var data = self = PartyMemberData.create(partyId, Skin.CID_175_Athena_Commando_M_Celestial,
                Backbling.BID_138_Celestial, null, InputType.KEYBOARD_AND_MOUSE, PlatformType.WIN);
```

In the code snippet above this creates `PartyMemberData` with the galaxy skin and backbling, no battlepass, an input type of keyboard and mouse and a platform type of windows.

You can also use the `PartyMemberDataTemplate` this holds on to the above information but allows you to set the party ID whenever. Useful for managing multiple parties.
```java
final var self = new PartyMemberDataTemplate(Skin.CID_061_Athena_Commando_F_SkiGirl, Backbling.BID_005_Raptor, InputType.KEYBOARD_AND_MOUSE, null, PlatformType.WIN);

// later... or another event...
resource.sendRequestTo(self.build(party), party.members());
```

There are many static methods to do various things with `PartyMemberData` make sure you check them all out!

Here are a few:
```java
PartyMemberData.createToChangeSkin(<args>);
PartyMemberData.createToChangeBackbling(<args>);
PartyMemberData.createToChangeStatus(<args>);
```

You can also receive somebody elses `PartyMemberData` and get properties about them! Do this by overriding `onPartyMemberDataReceived` in `PartyListener`.
```java
    @Override
    public void onPartyMemberDataReceived(Party party, ImmutablePartyMemberData data, Jid from) {
        System.err.println("Skin: " + data.getSkin());
        System.err.println("Backbling: " + data.getBackbling());
    }
```

Some fields may return null or be entirely empty so be aware of this!

**WHEN SHOULD I SEND MY DATA?**

If you are joining another persons party, you should override the method `onJoinAcknowledgedResponse` in `PartyListener`.
```java
    
    final var resource = xmpp.party();
    final var self = new PartyMemberData()...

    // ....

    @Override
    public void onJoinAcknowledgedResponse(Party party, Jid from) {
        resource.sendRequestTo(self, party.members());
    }
```

Or if you are using a fake party (a party you created) you would want to override `onJoinAcknowledged` in `PartyListener`.
```java
    @Override
    public void onJoinAcknowledged(Party party, Jid from) {
        resource.sendRequestTo(self, from);
    }
```

**NOTE: You must send more than just this for fake parties, if you need an example click [here](https://gist.github.com/Vrekt/c6cb7cc3c9389a3faff7909f6f3d38e9)**

# Party configuration
The party configuration contains information about the privacy settings of the party.

You can create a party configuration like so:
```java
final var presencePermissions = ThreadLocalRandom.current().nextLong(100000000L, 111111111L);
final var configuration = new PartyConfiguration(PrivacySetting.PRIVATE_ALLOW_FRIENDS_OF_FRIENDS, 4, presencePermissions);
```

The above code snippet creates a configuration that allows friends of friends and has a max party size of 4.

You can send the above created configuration like so:
```java
final var resource = xmpp.party();
// ....

resource.sendRequestTo(new PartyUpdateConfiguration(party, configuration), to);
```

# Party Data
Party data contains information about the privacy, playlist, custom key, etc.

You can create your own like so:
```java
final var presencePermissions = ThreadLocalRandom.current().nextLong(100000000L, 111111111L);
final var configuration = new PartyConfiguration(PrivacySetting.PRIVATE_ALLOW_FRIENDS_OF_FRIENDS, 4, presencePermissions);

final var data = PartyData.createNewWithConfiguration(configuration, StandardPlaylists.SQUAD, partyId);
```

You can provide your own playlist name instead of using `StandardPlaylists`.

You can also change the playlist, custom key and privacy settings with the static methods like so:
```java
PartyData.forNewCustomKey("abc123", partyId);
PartyData.forNewPlaylist(StandardPlaylists.CREATIVE.getName(), partyId);
PartyData.forNewPrivacySettings(configuration, partyId);
```

# Party members

**PROMOTE SOMEBODY TO PARTY LEADER**
```java
resource.sendRequestTo(new PartyMemberPromoted(party, "192fd8eb7a144605bfda0e386f10ed18", false), party.members());
```

**TO LEAVE A PARTY**
```java
resource.sendRequestTo(new PartyMemberExited(party, "192fd8eb7a144605bfda0e386f10ed18", false), party.members());
```

**TO EMOTE OR DANCE IN A PARTY**
```java
resource.sendRequestTo(new PartyEmote(party, Dance.EID_BreakDance, PartyEmote.Stage.START), party.members());
// stop it sometime later or never....
// ...
resource.sendRequestTo(new PartyEmote(party, Dance.EID_BreakDance, PartyEmote.Stage.STOP), party.members());
```

```java
resource.sendRequestTo(new PartyEmote(party, Emoji.Emoji_100APlus), party.members());
```

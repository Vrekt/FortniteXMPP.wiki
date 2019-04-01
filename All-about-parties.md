This page tries to cover everything about parties, including the capabilities of the library itself!

# Overview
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
- Recipient receives the join acknowledged and replies with `com.epicgames.party.joinacknowledged.response`

**ANOTHER MEMBER IS JOINING A PARTY YOU CREATED**
- Myself sends `com.epicgames.party.invitation`
- Recipient receives the invite and responds with `com.epicgames.party.invitationresponse`
- Recipient receives the invite and responds with `com.epicgames.party.queryjoinability`
- Myself receives the query joinability and replies with `com.epicgames.party.queryjoinability.response`
- Recipient receives the query joinability response and replies with `com.epicgames.party.joinrequest`
- Myself receives the join request and replies with `com.epicgames.party.joinrequest.approved`
- Recipient receives the join request approved and replies with `com.epicgames.party.joinacknowledged`
- Myself receives the join acknowledged and replies with `com.epicgames.party.joinacknowledged.response`
- Myself receives the join acknowledged and replies with `com.epicgames.party.memberjoined`
- Myself receives the join acknowledged and replies with `com.epicgames.party.data`
- Myself receives the join acknowledged and replies with `com.epicgames.party.memberdata`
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
final var data = PartyMemberData.forMyself(Skin.CID_175_Athena_Commando_M_Celestial, Backbling.BID_138_Celestial, InputType.KEYBOARD_AND_MOUSE, FortniteXMPP.PlatformType.WIN);
```

In the code snippet above this creates `PartyMemberData` with the galaxy skin and backbling, an input type of keyboard and mouse and a platform type of windows.

Before sending this, make sure you update the party Id to whatever party you are sending to.
```java
final var data = PartyMemberData.forMyself(Skin.CID_175_Athena_Commando_M_Celestial, Backbling.BID_138_Celestial, InputType.KEYBOARD_AND_MOUSE, FortniteXMPP.PlatformType.WIN);
data.setPartyIdAndBuild(partyIdHere);

// send the data....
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
    final var self = PartyMemberData.forMyself(Skin.CID_175_Athena_Commando_M_Celestial, Backbling.BID_138_Celestial, 
    InputType.KEYBOARD_AND_MOUSE, FortniteXMPP.PlatformType.WIN);

    // ....

    @Override
    public void onJoinAcknowledgedResponse(Party party, Jid from) {
        self.setPartyIdAndBuild(party.partyId());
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



**EXAMPLES CAN BE FOUND AT THE BOTTOM OF THIS PAGE**

**NEED HELP? DISCORD: VREKT#4387**

**THIS WIKI IS A WIP**

# Overview

**GENERAL**

All party requests, (e.g. invitations, data, configuration, etc) implement `PartyPacket`. They all follow the same naming scheme `PacketPartyNameHere`. An example: `PacketPartyInvitation`.

Initializing packets can be done through their constructor. Other things like data, configuration, etc are done through Builders.

FortniteXMPP2 has a basic event system. You can implement `PartyListener` and then choose the events you want to override. You can then register it with `PartyService#addPartyListener`.

`PartyService#sendPacketToAll` will ignore your own account JID if present in the list.

**FAKE PARTIES**

Fake parties refers to hosting a party yourself, (which requires a random ID and key to be generated.).

Once you have created a fake party, you are in charge of authenticating and directing data around until somebody else is promoted to party leader.

Best practices for fake parties:
 - Keep a list of all members
 - Use `PartyService#sendPacketToAll` method for everything except for joining/authentication.
 - Use `PartyService#sendTo` method for joining/authenticating.
 - Keep an instance of your fake party and party configuration instead of using `event.getParty()`.
 - Keep an instance of your own `PartyMemberData`.
 - Listen for events and then rebroadcast them to other clients as needed.

You can find a good fake party example [here](https://gist.github.com/Vrekt/6e2aa1ba0dcffb6e3e4cfef65443d706).

# How authentication works

**FOR FAKE PARTIES**

 - Bot sends the invite: `PacketPartyInvitation` `com.epicgames.party.invitation`
 - User receives invite, they send back `com.epicgames.party.queryjoinability`
 - Bot receives `com.epicgames.party.queryjoinability` and responds with `PacketPartyQueryJoinabilityResponse` `com.epicgames.party.queryjoinability.response`
 - User receives `com.epicgames.party.queryjoinability.response` and sends `com.epicgames.party.joinrequest`
 - Bot receives `com.epicgames.party.joinrequest` and responds with PacketPartyJoinRequestApproved `com.epicgames.party.joinrequest.approved`
 - User receives `com.epicgames.party.joinrequest.approved`and sends `com.epicgames.party.joinacknowledged`
 - Bot receives `com.epicgames.party.joinacknowledged` and responds with `PacketPartyJoinAcknowledgedResponse` `com.epicgames.party.joinacknowledged.response`
 - User receives `com.epicgames.party.joinacknowledged.response` and sends `com.epicgames.party.memberjoined`
 - User sends `com.epicgames.party.memberdata`

**FOR PARTIES INVITED TO**
 - User sends `com.epicgames.party.invitation`
 - Bot receives `com.epicgames.party.invitation` and sends `PacketPartyJoinRequest` `com.epicgames.party.joinrequest`
 - User receives `com.epicgames.party.joinrequest` and responds with `com.epicgames.party.joinrequest.approved`
 - Bot receives ``com.epicgames.party.joinrequest.approved` and responds with `PacketPartyJoinAcknowledged` `com.epicgames.party.joinacknowledged`
 - User receives `com.epicgames.party.joinacknowledged` and responds with `com.epicgames.party.joinacknowledged.response`
 - Bot receives `com.epicgames.party.joinacknowledged.response` and responds with their own data.

# Party Member data

**OVERVIEW**

`PartyMemberData` is data about the player. It is always required when joining or else the party will be bugged.

This data includes things like:
 - Their cosmetic loadout
 - Their battle pass information, (purchased?, xp boost.., etc)
 - Their location (in-game, watching replay)
 - If they are emoting
 - If they have preloaded content
 - If they are ready
 - How many players are left in their game, (if in game)

**BUILDING YOUR OWN DATA**
```java
var data = PartyMemberData.newBuilder(MemberDataBuildType.MEMBER)
                .setSkin(Skin.CID_028_Athena_Commando_F)
                .setInputType(InputType.KEYBOARD_AND_MOUSE)
                .setPlatform(PlatformType.WIN).build();
```

This is the most basic version, only these three methods are required to be set.

**THE MEMBERDATABUILDTYPE ENUM**

This enum is for specifying what kind of data you want to build.

 - MEMBER - Allows you to build your own complete data set.
 - OTHER_MEMBER - Is used internally for events.
 - SKIN - Allows you to change your skin
 - BACKBLING - Allows you to change your backbling
 - READY - Allows you to set a ready status.
 - PRELOADED - Allows you to set a preloaded status.
 - PLAYERS_LEFT - Allows you to set a location and how many players are alive in the game.

When building with types other than `MEMBER` and `OTHER_MEMBER` only the method relevant to the build type is required.

Example:

```java
var data = PartyMemberData.newBuilder(MemberDataBuildType.SKIN).setSkin(Skin.CID_028_Athena_Commando_F).build();
```

```java
var data = PartyMemberData.newBuilder(MemberDataBuildType.BACKBLING).setBackbling(Backbling.BID_056_FighterPilot).build();
```

```
var data = PartyMemberData.newBuilder(MemberDataBuildType.READY).setIsReady(true).build();
```

You can then send these updates with the `PartyService`.
```java
service.sendPacket(new PacketPartyMemberData(data, whoImSendingTo));
```

**WHEN TO SEND YOUR DATA?**

If you are joining another party, its best to send your data when the event `onJoinAcknowledgedResponse` is fired.

An example:
```java
    @Override
    public void onJoinAcknowledgedResponse(Party party, Jid from) {
        // the server (our party leader) has received our join acknowledged packet.
        // they send back a response and this is where we send data about ourself.
        service.sendPacket(new PacketPartyMemberData(party, myData));
    }
```

If you are self hosting a party (aka fake party), its best to send it when the event `onJoinAcknowledged` is fired.

# Party configuration

`PartyConfiguration` contains information about the parties privacy settings.

You can create your own configuration like so:
```java
var configuration = new PartyConfiguration(PrivacyType.PRIVATE, true, 4, presencePermissions);
```
This creates a configuration with private privacy type, allows friends of friends, and has a max size of 4.

`presencePermissions` is for presence related things. This number should be 9 characters long, not less than 100000000 but not greater than 111111111. *If you are having issues with presencePermissions try a constant value like 171518976*

**SENDING THE CONFIGURATION**
```java
service.sendPacket(new PacketPartyConfiguration(fakeParty, configuration);
```

# Create a fake party

This generates a random 32 character `partyId` and `accessKey` which is required for parties.

You must provide a party configuration.
```java
fakeParty = Party.createParty(configuration);
```

# Party data

`PartyData` contains information about privacy settings, the lobby information (such as a custom key, playlist, etc).

When self hosting a party (aka fake party) you must build a full set of `PartyData` to send or else the party will be bugged.

To build:
```java
var data = new PacketPartyData(fakeParty, PartyData.newBuilder(PartyDataType.FULL)
                .setPlaylistName("Playlist_DefaultDuo")
                .setPartyType("Private") // private party
                .setPartyInviteRestriction("AnyMember") // any member can join, allow friends of friends basically
                .setOnlyLeaderFriendsCanJoin(false) // ^^
                .setMatchmakingInfoString("") // prevent errors
                .setCustomKey("").build();
```

This will build a full set of data to be sent. Make sure you set the related privacy settings accordingly.

**OTHER EXAMPLES**

Change the playlist:
```java
service.sendPacketTo(new PacketPartyData(fakeParty, PartyData.newBuilder(PartyDataType.CHANGE_PLAYLIST).setPlaylistName("Playlist_DefaultDuo").build()), from);
```

Playlist names usually start with "Playlist_NameHere", but the names can vary. For example: the mode "One shot" would not actually be "Playlist_OneShot" but instead "Playlist_Low_Squads".

Change the custom key:
```java
service.sendPacketTo(new PacketPartyData(fakeParty, PartyData.newBuilder(PartyDataType.CUSTOM_KEY).setCustomKey("KEY").build()), from);
```

**SENDING THE DATA**
```json
service.sendPacket(new PacketPartyData(data, from));
```

# Member actions

**BEHAVIOR**

`PartyMemberExited` is always sent by the client, if you are self hosting (aka fake party) you must rebroadcast this packet to all other members.

Other party member actions are not sent, you must construct them yourself.

**ACTIONS**
To promote a member:
```java
// service.sendPacket(new PacketPartyMemberPromoted("party", "accountId", "wasFromLeaderLeaving"));
service.sendPacket(new PacketPartyMemberPromoted(party, "192fd8eb7a144605bfda0e386f10ed18", false));
```

You can also force promote yourself, simply set the accountId to your accountId and set "fromLeaderLeaving" to true.

To leave a party:
```java
// service.sendPacket(new PacketPartyMemberExited("party", "accountId", "wasKicked"));
service.sendPacket(new PacketPartyMemberExited(party, "192fd8eb7a144605bfda0e386f10ed18", false));
```

# Emoting in parties

To dance:
```java
service.sendPacket(new PacketPartyEmote(party, Dance.EID_TakeTheL, PacketPartyEmote.Stage.START));
```

This will dance forever, to stop it sometime later:
```java
service.sendPacket(new PacketPartyEmote(party, Dance.EID_TakeTheL, PacketPartyEmote.Stage.STOP));
```

To emote:
```java
service.sendPacket(new PacketPartyEmote(party, Emoji.Emoji_1HP));
```

```java
var party = Party.createParty(configuration)
```

# Events

Implement `PartyListener` and choose which events you want to override.

```java
/**
     * Invoked when an invitation is received.
     *
     * @param event the event
     */
    default void onInvitation(PartyInvitationEvent event) {

    }

    /**
     * Invoked when a response is received from an invite
     *
     * @param event the event
     */
    default void onInvitationResponse(PartyInvitationResponseEvent event) {

    }

    /**
     * Invoked when a join request is received.
     *
     * @param event the event
     */
    default void onJoinRequest(PartyJoinRequestEvent event) {

    }

    /**
     * Invoked when a request to join a party is approved.
     *
     * @param event the event
     */
    default void onJoinRequestApproved(PartyJoinRequestApprovedEvent event) {

    }

    /**
     * Invoked when a request to join a party is rejected.
     *
     * @param party the party
     */
    default void onJoinRequestRejected(Party party, Jid from) {
        System.out.println("rejected :(");
    }

    /**
     * Invoked when the approval to join was acknowledged by a client.
     *
     * @param party the party
     */
    default void onJoinAcknowledged(Party party, Jid from) {

    }

    /**
     * Invoked when you acknowledge you can join.
     *
     * @param party the party
     */
    default void onJoinAcknowledgedResponse(Party party, Jid from) {

    }

    /**
     * invoked when another player checks if they can join your party.
     *
     * @param event the event
     */
    default void onPartyQueryJoinability(PartyQueryJoinabilityEvent event) {
        System.out.println("Query: " + event.getCrossplayPreference());
    }

    /**
     * Invoked when a response to check the joinability of a party is received.
     *
     * @param event the event
     */
    default void onPartyQueryJoinabilityResponse(PartyQueryJoinabilityResponseEvent event) {

    }

    /**
     * Invoked when party member data is received.
     *
     * @param party the party
     * @param data  the data.
     * @param from  who it was sent from
     */
    default void onPartyMemberData(Party party, OtherPartyMemberData data, Jid from) {
        System.out.println("Skin: " + data.getSkinName().orElse(""));
        System.out.println("Backbling: " + data.getBackbling().orElse(""));
        System.out.println("Level: " + data.getSeasonLevel());
        final var pass = data.getBattlePass();

        System.out.println("Purchased: " + pass.hasPurchased());
    }

    /**
     * Invoked when a party member is promoted.
     *
     * @param event the event
     */
    default void onPartyMemberPromoted(PartyMemberPromotedEvent event) {

    }

    /**
     * Invoked when a party member leaves
     *
     * @param event the event
     */
    default void onPartyMemberExited(PartyMemberExitedEvent event) {

    }

    /**
     * Invoked when a party member joins
     *
     * @param event the event
     */
    default void onPartyMemberJoined(PartyMemberJoinedEvent event) {

    }

    /**
     * Invoked when the party configuration is updated.
     *
     * @param event the event
     */
    default void onPartyConfigurationUpdated(PartyConfigurationUpdatedEvent event) {

    }

    /**
     * Invoked when party data is received.
     *
     * @param event the event
     */
    default void onPartyDataReceived(PartyDataEvent event) {

    }

    /**
     * Invoked when a message is received.
     *
     * @param message the message
     */
    default void onMessageReceived(Message message) {

    }
```


# Examples

Create a fake party and allow people to join and be invited [link](https://gist.github.com/Vrekt/6e2aa1ba0dcffb6e3e4cfef65443d706).

Have the bot join a party when invited [link](https://gist.github.com/Vrekt/9242a9466e7ea8fbe550514f10632bde).






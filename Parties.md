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

# Party configuration

This is still somewhat WIP, just one thing is a bit iffy and thats detecting correct party privacy settings.

Party configuration has data about the parties privacy settings, presence information and 'max members'. (which is not limited to 4)

If you are planning to use a fake party, you need to create one yourself, which is fairly easy.

```java
var configuration = new PartyConfiguration(PrivacyType.PRIVATE, true, 4, presencePermissions);
```

This creates a configuration with private privacy type, allows friends of friends, and has a max size of 4.

`presencePermissions` is still somewhat unknown. I can only assume its for "syncing" presence updates between party members.

This number should be 9 in length, greater than 100000000 but less than (this is still iffy) 199999998.

If you are having issues with presence permissions, (stuff like party members not joining when invited) try a constant number like: (171518976)

# Create a fake party

This generates a random 32 character `partyId` and `accessKey` which is required for parties.

You must provide a party configuration.

```java
var party = Party.createParty(configuration)
```

# Party Member Data

This is the data sent by every party member and includes things like
 - Their skin
 - Their backbling
 - Their banner
 - Their pickaxe
 - Battle pass information
 - Are they emoting?
 - Are they ready?
 - How many players are alive in their game
 - Where they are (in game, watching replay, etc)

Failure to send your own member data or incorrectly sending it to others if you are hosting a fake party will result in them not being shown, not being able to ready up, etc.

# Bulding your own party member data

```java
var data = PartyMemberData.newBuilder(MemberDataBuildType.MEMBER)
                .setSkin(Skin.CID_028_Athena_Commando_F)
                .setInputType(InputType.KEYBOARD_AND_MOUSE)
                .setPlatform(PlatformType.WIN).build();
```

This is the most basic version, all three fields above are required.

There are more fields and customization you can do, be sure to check out all the methods.

# Explanation of MemberDataBuildType

 - MEMBER - Build data yourself, mostly for yourself.
 - OTHER_MEMBER - This is mostly used internally to build data from another member for events.
 - SKIN - Change your skin
 - BACKBLING - Change your backbling
 - READY - Ready up
 - PRELOADED - Send a message that you have preloaded, this will connect to the matchmaking service then, but will fail.
 - PLAYERS_LEFT - Set how many players are left in the game

# Sending the data

```java
service.sendPacket(new PacketPartyMemberData(party, myData));
```

# Changing your cosmetic loadout

Skin:
```java
var skin = PartyMemberData.newBuilder(MemberDataBuildType.SKIN).setSkin(Skin.CID_189_Athena_Commando_F_Exercise).build();
service.sendPacket(new PacketPartyMemberData(party, skin));
```

Backbling:
```java
var backbling = PartyMemberData.newBuilder(MemberDataBuildType.BACKBLING).setBackbling(Backbling.BID_005_Raptor).build();
service.sendPacket(new PacketPartyMemberData(party, backbling));
```

Fake being in-game:
```java
var inGame = PartyMemberData.newBuilder(MemberDataBuildType.PLAYERS_LEFT).setLocation("InGame").setPlayersLeft(88).build();
service.sendPacket(new PacketPartyMemberData(party, inGame));
```

# Examples

Create a fake party and allow people to join and be invited [link](https://gist.github.com/Vrekt/6e2aa1ba0dcffb6e3e4cfef65443d706).

Have the bot join a party when invited [link](https://gist.github.com/Vrekt/9242a9466e7ea8fbe550514f10632bde).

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

# Member actions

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

# Other party actions

To change the playlist:
```java
service.sendPacketTo(new PacketPartyData(fakeParty, PartyData.newBuilder(PartyDataType.CHANGE_PLAYLIST).setPlaylistName("Playlist_DefaultDuo").build()), from);
```

Playlist names usually start with "Playlist_<name>", but the names can vary. For example: the mode "One shot" would not actually be "Playlist_OneShot" but instead "Playlist_Low_Squads".

To change the custom key:
```java
service.sendPacketTo(new PacketPartyData(fakeParty, PartyData.newBuilder(PartyDataType.CUSTOM_KEY).setCustomKey("KEY").build()), from);
```








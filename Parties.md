# BEHAVIOR, BEST PRACTICES AND GENERAL INFORMATION

**EXAMPLES CAN BE FOUND AT THE BOTTOM OF THIS PAGE**

**NEED HELP? DISCORD: VREKT#4387**

**THIS WIKI IS A WIP**

Wanting to send a party packet? All packets implement `PartyPacket`.

Creating instances of these packets is simple, here's an example: (`service` refers to `PartyService`).

```java
service.sendPacket(new PacketPartyInvitation(party, fortniteXmpp.getDisplayName(), sendInvitationTo));
```

Here we are sending an invite packet to the specified JID, (sendInvitationTo).

There are also events for when the server, (or party leader) sends a packet to you.
 - To see all events available implement `PartyListener` and choose which methods you want to override.
 - If you want to respond to a packet sent to you, its best to use `event.getFrom()` instead of `party.getFrom()`

# Fake party practice
Best practices for hosting a fake party and having it work.

 - Keep a list of all party members
 - Generate a random presence permission long for each party you create
 - Keep an instance of the party and configuration and use that instead of the party passed in from events
 - Keep an instance of your own party member data.

If you are party leader you are in-charge of directing data around.

For example: Leaving is sent by the client, you must capture the event and then broadcast the packet to all remaining members.

This also goes for everything else.

If you are sending a packet, you must send it to ** ALL ** party members, emoting, data, joining, leaving, promoting, ETC! Except for authentication stuff, like join request, join approve, etc.

This can be done by:
```java
service.sendPacketToAll(myPacket, membersList);
```

Need a good example of fake party? [link](https://gist.github.com/Vrekt/6e2aa1ba0dcffb6e3e4cfef65443d706)

# Behavior
This is to document the behavior of the `PartyService`

Currently, `PartyService#sendPacketToAll` will ignore the currents account JID if present in the party members list.

# Register your PartyListener

```java
var service = fortniteXmpp.getPartyService();
service.addPartyListener(new MyPartyListener());
```

# Events
You can choose which events to implement from the `PartyListener` interface. Most of them are self explanatory,
if you find an event that is somewhat confusing or you are not sure about the behavior some documentation can be found within the source.

As mentioned above, when replying to an event, (sending a packet back, for example sending a join request when you are invited) its best to use `event.getFrom()` instead of `party.getFrom()`.

Some events will have who it was sent from in the method arguments itself.

```java
@Override
public void onJoinAcknowledged(Party party, Jid from) {
    // in this case you should still use the from instead of party.getFrom();
}
```

If you are using a fake party, (you created the party yourself) its also best to store this instance and use it instead of using the party instance passed in the method.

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








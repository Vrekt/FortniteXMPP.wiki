This wiki page is for documenting all message types and their payload

# Types
```
com.epicgames.party.invitation - Invitation

com.epicgames.party.invitationresponse - Response from invite, (accepted/rejected)

com.epicgames.party.joinrequest - Request to join

com.epicgames.party.joinrequest.approved - Request approved

com.epicgames.party.joinrequest.rejected - Request rejected

com.epicgames.party.joinacknowledged - Acknowledge a join

com.epicgames.party.joinacknowledged.response - Acknowledge an acknowledge to join

com.epicgames.party.memberdata - Member data, cosmetic loadout, dancing/emoting, etc

com.epicgames.party.memberjoined - A member joined

com.epicgames.party.memberexited - A member exited

com.epicgames.party.memberpromoted - A member was promoted

com.epicgames.party.data - Party data (custom key, playlist, matchmaking, privacy, etc)

com.epicgames.party.updatepartyconfiguration - Party configuration, mostly privacy settings

com.epicgames.party.queryjoinability - Query if you can join a party

com.epicgames.party.queryjoinability.response - A response to that query

com.epicgames.party.leaverequest - Useless, only sent to self, if sent to another client is rejected
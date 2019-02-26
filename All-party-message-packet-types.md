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
```

# Invitation JSON payload
```json
{"type":"com.epicgames.party.invitation","payload":{"partyId":"B7022A5E4F22E2F36CC503BE3DEE6837","partyTypeId":286331153,"displayName":"vrekt_","accessKey":"DE023AF34D1ED33D9E30F293D0DCEBBF","appId":"Fortnite","buildId":"4774386"},"timestamp":"2019-02-25T19:14:06.136Z"}
```

Notes:
 - PartyTypeId is always 286331153
 - BuildId changes with every major Fortnite patch
 - appId is always Fortnite

# Invitation Response JSON payload
```json
{"type":"com.epicgames.party.invitationresponse","payload":{"partyId":"88AX6VGYGPIGGOSLAYOVZZPSCA1ZOTE0","response":2},"timestamp":"2019-02-26T04:19:28.467Z"}
```

Notes:
 - If response = 2 that means it was rejected
 - Only got it to fire once when I accepted and the response was 1

# Join request JSON payload
```json
{"type":"com.epicgames.party.joinrequest","payload":{"partyId":"BHMFG7NYDI7HWX63Y2NRTIEQY2XU7YVO","displayName":"Queue Sniper 1","accessKey":"QAUYSA5GWX5IKE1ZVQQQV3JWSCA0KLU0","appid":"Fortnite","buildid":"4774386","joinData":{"Rev":0,"Attrs":{"CrossplayPreference_i":1}}},"timestamp":"2019-02-26T04:22:13.232Z"}
```

Notes:
 - CrossplayPrefence == 1 means Opted in, have not seen 0 yet
 - BuildId changes with every major Fortnite patch
 - appId is always Fortnite

# Join request approved JSON payload
```json
{"type":"com.epicgames.party.joinrequest.approved","payload":{"partyId":"B7022A5E4F22E2F36CC503BE3DEE6837","presencePermissions":156752896,"invitePermissions":32515,"partyFlags":2,"notAcceptingMembersReason":7,"maxMembers":4,"password":"","accessKey":"DE023AF34D1ED33D9E30F293D0DCEBBF","members":[{"userId":"192fd8eb7a144605bfda0e386f10ed18","xmppResource":"V2:Fortnite:WIN::5EBF92824A08DC859ACA17829D2CC6CC","displayName":"vrekt_"}]},"timestamp":"2019-02-25T19:14:06.440Z"}
```

Notes:
 - Presence permissions will sometimes be negative ? is also a random number
 - partyFlags, notAcceptingMembersReason and invitePermissions change based on privacy settings

# Join request rejected JSON payload
TODO

# Join acknowledged JSON payload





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

com.epicgames.tournaments.complete - Sent when a tournament is completed, seems to only be with the test tournaments.
```

# Invitation JSON payload
```json
{"type":"com.epicgames.party.invitation","payload":{"partyId":"B7022A5E4F22E2F36CC503BE3DEE6837","partyTypeId":286331153,"displayName":"vrekt_","accessKey":"DE023AF34D1ED33D9E30F293D0DCEBBF","appId":"Fortnite","buildId":"4774386"},"timestamp":"2019-02-25T19:14:06.136Z"}
```

```json
{
  "type": "com.epicgames.party.invitation",
  "payload": {
    "partyId": "B7022A5E4F22E2F36CC503BE3DEE6837",
    "partyTypeId": 286331153,
    "displayName": "vrekt_",
    "accessKey": "DE023AF34D1ED33D9E30F293D0DCEBBF",
    "appId": "Fortnite",
    "buildId": "4774386"
  },
  "timestamp": "2019-02-25T19:14:06.136Z"
}
```

Notes:
 - PartyTypeId is always 286331153
 - BuildId changes with every major Fortnite patch
 - appId is always Fortnite

# Invitation Response JSON payload
```json
{"type":"com.epicgames.party.invitationresponse","payload":{"partyId":"88AX6VGYGPIGGOSLAYOVZZPSCA1ZOTE0","response":2},"timestamp":"2019-02-26T04:19:28.467Z"}
```

```json
{
  "type": "com.epicgames.party.invitationresponse",
  "payload": {
    "partyId": "88AX6VGYGPIGGOSLAYOVZZPSCA1ZOTE0",
    "response": 2
  },
  "timestamp": "2019-02-26T04:19:28.467Z"
}
```

Legend:
 - Response == 2 > ACCEPTED
 - Response == 1 > REJECTED

# Join request JSON payload
```json
{"type":"com.epicgames.party.joinrequest","payload":{"partyId":"BHMFG7NYDI7HWX63Y2NRTIEQY2XU7YVO","displayName":"Queue Sniper 1","accessKey":"QAUYSA5GWX5IKE1ZVQQQV3JWSCA0KLU0","appid":"Fortnite","buildid":"4774386","joinData":{"Rev":0,"Attrs":{"CrossplayPreference_i":1}}},"timestamp":"2019-02-26T04:22:13.232Z"}
```

```json
{
  "type": "com.epicgames.party.joinrequest",
  "payload": {
    "partyId": "BHMFG7NYDI7HWX63Y2NRTIEQY2XU7YVO",
    "displayName": "Queue Sniper 1",
    "accessKey": "QAUYSA5GWX5IKE1ZVQQQV3JWSCA0KLU0",
    "appid": "Fortnite",
    "buildid": "4774386",
    "joinData": {
      "Rev": 0,
      "Attrs": {
        "CrossplayPreference_i": 1
      }
    }
  },
  "timestamp": "2019-02-26T04:22:13.232Z"
}
```

Legend:
 - CrossplayPreference == 1 > OPTED IN
 - CrossplayPreference == 3 > NOT OPTED IN
 - CrossplayPreference == 0 > OPTED IN

Notes:
 - BuildId changes with every major Fortnite patch
 - appId is always Fortnite

# Join request approved JSON payload
```json
{"type":"com.epicgames.party.joinrequest.approved","payload":{"partyId":"B7022A5E4F22E2F36CC503BE3DEE6837","presencePermissions":156752896,"invitePermissions":32515,"partyFlags":2,"notAcceptingMembersReason":7,"maxMembers":4,"password":"","accessKey":"DE023AF34D1ED33D9E30F293D0DCEBBF","members":[{"userId":"192fd8eb7a144605bfda0e386f10ed18","xmppResource":"V2:Fortnite:WIN::5EBF92824A08DC859ACA17829D2CC6CC","displayName":"vrekt_"}]},"timestamp":"2019-02-25T19:14:06.440Z"}
```

```json
{
  "type": "com.epicgames.party.joinrequest.approved",
  "payload": {
    "partyId": "B7022A5E4F22E2F36CC503BE3DEE6837",
    "presencePermissions": 156752896,
    "invitePermissions": 32515,
    "partyFlags": 2,
    "notAcceptingMembersReason": 7,
    "maxMembers": 4,
    "password": "",
    "accessKey": "DE023AF34D1ED33D9E30F293D0DCEBBF",
    "members": [
      {
        "userId": "192fd8eb7a144605bfda0e386f10ed18",
        "xmppResource": "V2:Fortnite:WIN::5EBF92824A08DC859ACA17829D2CC6CC",
        "displayName": "vrekt_"
      }
    ]
  },
  "timestamp": "2019-02-25T19:14:06.440Z"
}
```

Notes:
 - Presence permissions seem to always be positive in this request, but can sometimes be negative in party configuration.
 - partyFlags, notAcceptingMembersReason and invitePermissions change based on privacy settings.

# Join request rejected JSON payload
```json
{"type":"com.epicgames.party.joinrequest.rejected","payload":{"partyId":"81ECLE8TAYJXFSW10LVKEQEAHBUZRDHQ","rejectionType":-686087675,"resultParam":""},"timestamp":"2019-02-26T05:15:01.650Z"}
```

```
{
  "type": "com.epicgames.party.joinrequest.rejected",
  "payload": {
    "partyId": "81ECLE8TAYJXFSW10LVKEQEAHBUZRDHQ",
    "rejectionType": -686087675,
    "resultParam": ""
  },
  "timestamp": "2019-02-26T05:15:01.650Z"
}
```

Notes:
 - Rejection types are unknown, the one given above was thrown when trying to join a party with an invalid ID and key.
 - It may be random, but rejectionType can also be `-252` with the resultParam set to an accountId.

# Join acknowledged JSON payload
```json
{"type":"com.epicgames.party.joinacknowledged","payload":{"partyId":"BHMFG7NYDI7HWX63Y2NRTIEQY2XU7YVO"},"timestamp":"2019-02-26T04:22:13.424Z"}
```

```json
{
  "type": "com.epicgames.party.joinacknowledged",
  "payload": {
    "partyId": "BHMFG7NYDI7HWX63Y2NRTIEQY2XU7YVO"
  },
  "timestamp": "2019-02-26T04:22:13.424Z"
}
```

# Join acknowledged response JSON payload
```json
{"type":"com.epicgames.party.joinacknowledged.response","payload":{"partyId":"5LQBS3O2VRNKJFW0XRKXO8PGNYAGYQYC"},"timestamp":"2019-02-24T21:49:43.816Z"}
```

```
{
  "type": "com.epicgames.party.joinacknowledged.response",
  "payload": {
    "partyId": "5LQBS3O2VRNKJFW0XRKXO8PGNYAGYQYC"
  },
  "timestamp": "2019-02-24T21:49:43.816Z"
}
```

# Party member data JSON payload
```json
{"type":"com.epicgames.party.memberdata","payload":{"partyId":"BHMFG7NYDI7HWX63Y2NRTIEQY2XU7YVO","payload":{"Rev":0,"Attrs":{"Location_s":"PreLobby","CampaignHero_j":{"CampaignHero":{"heroItemInstanceId":"","heroType":"FortHeroType'/Game/Athena/Heroes/HID_003_Athena_Commando_F.HID_003_Athena_Commando_F'"}},"MatchmakingLevel_U":"0","ZoneInstanceId_s":"","HomeBaseVersion_U":"1","HasPreloadedAthena_b":false,"FrontendEmote_j":{"FrontendEmote":{"emoteItemDef":"None","emoteItemDefEncryptionKey":"","emoteSection":-1}},"NumAthenaPlayersLeft_U":"0","UtcTimeStartedMatchAthena_s":"0001-01-01T00:00:00.000Z","IsReadyAthena_b":false,"HiddenMatchmakingDelayMax_U":"0","ReadyInputType_s":"Count","CurrentInputType_s":"Touch","AthenaCosmeticLoadout_j":{"AthenaCosmeticLoadout":{"characterDefinition":"AthenaCharacterItemDefinition'/Game/Athena/Items/Cosmetics/Characters/CID_003_Athena_Commando_F_Default.CID_003_Athena_Commando_F_Default'","characterDefinitionEncryptionKey":"","backpackDefinition":"None","backpackDefinitionEncryptionKey":"","pickaxeDefinition":"AthenaPickaxeItemDefinition'/Game/Athena/Items/Cosmetics/Pickaxes/DefaultPickaxe.DefaultPickaxe'","pickaxeDefinitionEncryptionKey":"","cosmeticVariants":[]}},"AthenaBannerInfo_j":{"AthenaBannerInfo":{"bannerIconId":"","bannerColorId":"","seasonLevel":5}},"BattlePassInfo_j":{"BattlePassInfo":{"bHasPurchasedPass":false,"passLevel":2,"selfBoostXp":0,"friendBoostXp":0}},"Platform_j":{"Platform":{"platformStr":"AND"}},"PlatformUniqueId_s":"INVALID","PlatformSessionId_s":"","CrossplayPreference_s":"OptedIn"}}},"timestamp":"2019-02-26T04:22:13.507Z"}
```

```
{
  "type": "com.epicgames.party.memberdata",
  "payload": {
    "partyId": "BHMFG7NYDI7HWX63Y2NRTIEQY2XU7YVO",
    "payload": {
      "Rev": 0,
      "Attrs": {
        "Location_s": "PreLobby",
        "CampaignHero_j": {
          "CampaignHero": {
            "heroItemInstanceId": "",
            "heroType": "FortHeroType'/Game/Athena/Heroes/HID_003_Athena_Commando_F.HID_003_Athena_Commando_F'"
          }
        },
        "MatchmakingLevel_U": "0",
        "ZoneInstanceId_s": "",
        "HomeBaseVersion_U": "1",
        "HasPreloadedAthena_b": false,
        "FrontendEmote_j": {
          "FrontendEmote": {
            "emoteItemDef": "None",
            "emoteItemDefEncryptionKey": "",
            "emoteSection": -1
          }
        },
        "NumAthenaPlayersLeft_U": "0",
        "UtcTimeStartedMatchAthena_s": "0001-01-01T00:00:00.000Z",
        "IsReadyAthena_b": false,
        "HiddenMatchmakingDelayMax_U": "0",
        "ReadyInputType_s": "Count",
        "CurrentInputType_s": "Touch",
        "AthenaCosmeticLoadout_j": {
          "AthenaCosmeticLoadout": {
            "characterDefinition": "AthenaCharacterItemDefinition'/Game/Athena/Items/Cosmetics/Characters/CID_003_Athena_Commando_F_Default.CID_003_Athena_Commando_F_Default'",
            "characterDefinitionEncryptionKey": "",
            "backpackDefinition": "None",
            "backpackDefinitionEncryptionKey": "",
            "pickaxeDefinition": "AthenaPickaxeItemDefinition'/Game/Athena/Items/Cosmetics/Pickaxes/DefaultPickaxe.DefaultPickaxe'",
            "pickaxeDefinitionEncryptionKey": "",
            "cosmeticVariants": []
          }
        },
        "AthenaBannerInfo_j": {
          "AthenaBannerInfo": {
            "bannerIconId": "",
            "bannerColorId": "",
            "seasonLevel": 5
          }
        },
        "BattlePassInfo_j": {
          "BattlePassInfo": {
            "bHasPurchasedPass": false,
            "passLevel": 2,
            "selfBoostXp": 0,
            "friendBoostXp": 0
          }
        },
        "Platform_j": {
          "Platform": {
            "platformStr": "AND"
          }
        },
        "PlatformUniqueId_s": "INVALID",
        "PlatformSessionId_s": "",
        "CrossplayPreference_s": "OptedIn"
      }
    }
  },
  "timestamp": "2019-02-26T04:22:13.507Z"
}
```

Legend:
 - emoteSection == -1 > NOT EMOTING / STOP EMOTING
 - emoteSection == -2 > START EMOTING
 - backpack = backbling

Notes:
 - PlatformUniqueId_s seems to always be "INVALID"
 - This data is also sent for changing skin, backbling, pickaxe, etc. 
 - This data is also sent for preloading and readying up, although not everything seen here is sent.
 - If you set preload and ready up, Fortnite will attempt to connect to the matchmaking service.

# Party member joined JSON payload
```json
{"type":"com.epicgames.party.memberjoined","payload":{"partyId":"5LQBS3O2VRNKJFW0XRKXO8PGNYAGYQYC","member":{"userId":"5a99a809bf17493abc9076cca7140986","xmppResource":"V2:Fortnite:WIN","displayName":"vrekt"}},"timestamp":"2019-02-24T21:49:43.816Z"}
```

```
{
  "type": "com.epicgames.party.memberjoined",
  "payload": {
    "partyId": "5LQBS3O2VRNKJFW0XRKXO8PGNYAGYQYC",
    "member": {
      "userId": "5a99a809bf17493abc9076cca7140986",
      "xmppResource": "V2:Fortnite:WIN",
      "displayName": "vrekt"
    }
  },
  "timestamp": "2019-02-24T21:49:43.816Z"
}
```
# Party member exited JSON payload
```json
{"type":"com.epicgames.party.memberexited","payload":{"partyId":"BHMFG7NYDI7HWX63Y2NRTIEQY2XU7YVO","memberId":"0fc2397a34c1407ca539d39c0921d647","wasKicked":false},"timestamp":"2019-02-26T04:22:16.939Z"}
```

```json
{
  "type": "com.epicgames.party.memberexited",
  "payload": {
    "partyId": "BHMFG7NYDI7HWX63Y2NRTIEQY2XU7YVO",
    "memberId": "0fc2397a34c1407ca539d39c0921d647",
    "wasKicked": false
  },
  "timestamp": "2019-02-26T04:22:16.939Z"
}
```

# Party member promoted JSON payload
```json
{"type":"com.epicgames.party.memberpromoted","payload":{"partyId":"206891F808D69B6FB3380228ABA14DDC","promotedMemberUserId":"5a99a809bf17493abc9076cca7140986","fromLeaderLeaving":false},"timestamp":"2019-02-26T05:00:02.955Z"}
```

```json
{
  "type": "com.epicgames.party.memberpromoted",
  "payload": {
    "partyId": "206891F808D69B6FB3380228ABA14DDC",
    "promotedMemberUserId": "5a99a809bf17493abc9076cca7140986",
    "fromLeaderLeaving": false
  },
  "timestamp": "2019-02-26T05:00:02.955Z"
}
```

Notes
 - You can force promote yourself by setting "promotedMemberUserId" to your account Id and "fromLeaderLeaving" to true.

# Party data JSON payload
```json
{"type":"com.epicgames.party.data","payload":{"partyId":"206891F808D69B6FB3380228ABA14DDC","payload":{"Rev":1,"Attrs":{"PrimaryGameSessionId_s":"","PartyState_s":"BattleRoyaleView","LobbyConnectionStarted_b":false,"MatchmakingResult_s":"NoResults","MatchmakingState_s":"NotMatchmaking","SessionIsCriticalMission_b":false,"ZoneTileIndex_U":"-1","ZoneInstanceId_s":"","TheaterId_s":"","TileStates_j":{"TileStates":[]},"MatchmakingInfoString_s":"","CustomMatchKey_s":"","PlaylistData_j":{"PlaylistData":{"playlistName":"Playlist_DefaultDuo","tournamentId":"","eventWindowId":""}},"AllowJoinInProgress_b":false,"LFGTime_s":"0001-01-01T00:00:00.000Z","AthenaSquadFill_b":true,"PartyIsJoinedInProgress_b":false,"GameSessionKey_s":"","PrivacySettings_j":{"PrivacySettings":{"partyType":"Public","partyInviteRestriction":"AnyMember","bOnlyLeaderFriendsCanJoin":false}},"PlatformSessions_j":{"PlatformSessions":[]}}}},"timestamp":"2019-02-26T04:59:57.104Z"}
```

```json
{
  "type": "com.epicgames.party.data",
  "payload": {
    "partyId": "206891F808D69B6FB3380228ABA14DDC",
    "payload": {
      "Rev": 1,
      "Attrs": {
        "PrimaryGameSessionId_s": "",
        "PartyState_s": "BattleRoyaleView",
        "LobbyConnectionStarted_b": false,
        "MatchmakingResult_s": "NoResults",
        "MatchmakingState_s": "NotMatchmaking",
        "SessionIsCriticalMission_b": false,
        "ZoneTileIndex_U": "-1",
        "ZoneInstanceId_s": "",
        "TheaterId_s": "",
        "TileStates_j": {
          "TileStates": []
        },
        "MatchmakingInfoString_s": "",
        "CustomMatchKey_s": "",
        "PlaylistData_j": {
          "PlaylistData": {
            "playlistName": "Playlist_DefaultDuo",
            "tournamentId": "",
            "eventWindowId": ""
          }
        },
        "AllowJoinInProgress_b": false,
        "LFGTime_s": "0001-01-01T00:00:00.000Z",
        "AthenaSquadFill_b": true,
        "PartyIsJoinedInProgress_b": false,
        "GameSessionKey_s": "",
        "PrivacySettings_j": {
          "PrivacySettings": {
            "partyType": "Public",
            "partyInviteRestriction": "AnyMember",
            "bOnlyLeaderFriendsCanJoin": false
          }
        },
        "PlatformSessions_j": {
          "PlatformSessions": []
        }
      }
    }
  },
  "timestamp": "2019-02-26T04:59:57.104Z"
}
```

Notes:
 - Primary game session ID will be set if player is in game
 - MatchmakingResult and MatchmakingState will be updated when matchmaking stats are received, (eg. "Queue is full...")
 - PlatformSessions array seems to always be empty
 - Playlist names start with "Playlist_NAME_HERE", example: "Playlist_DefaultSolo"

# Party configuration JSON payload
```json
{"type":"com.epicgames.party.updatepartyconfiguration","payload":{"partyId":"206891F808D69B6FB3380228ABA14DDC","presencePermissions":-722586621,"invitePermissions":3,"partyFlags":7,"notAcceptingMembersReason":0,"maxMembers":4,"password":"","accessKey":"2069434A08D69B6FB3380656ABA14E43"},"timestamp":"2019-02-26T04:59:58.210Z"}
```

```json
{
  "type": "com.epicgames.party.updatepartyconfiguration",
  "payload": {
    "partyId": "206891F808D69B6FB3380228ABA14DDC",
    "presencePermissions": -722586621,
    "invitePermissions": 3,
    "partyFlags": 7,
    "notAcceptingMembersReason": 0,
    "maxMembers": 4,
    "password": "",
    "accessKey": "2069434A08D69B6FB3380656ABA14E43"
  },
  "timestamp": "2019-02-26T04:59:58.210Z"
}
```

Notes:
 - Presence permissions here seem to always be negative.
 - partyFlags, notAcceptingMembersReason and invitePermissions change based on privacy settings.

# Party query joinability JSON payload
```json
{"type":"com.epicgames.party.queryjoinability","payload":{"partyId":"SQXXKMVTR2BQSDXYVETCLRGZ8QHUVRFT","accessKey":"UUUQIVJUYYO98IBFQKEZL8X0FBXSDMWJ","appid":"Fortnite","buildid":"4774386","joinData":{"Rev":0,"Attrs":{"CrossplayPreference_i":1}}},"timestamp":"2019-02-26T05:05:55.608Z"}
```

```json
{
  "type": "com.epicgames.party.queryjoinability",
  "payload": {
    "partyId": "SQXXKMVTR2BQSDXYVETCLRGZ8QHUVRFT",
    "accessKey": "UUUQIVJUYYO98IBFQKEZL8X0FBXSDMWJ",
    "appid": "Fortnite",
    "buildid": "4774386",
    "joinData": {
      "Rev": 0,
      "Attrs": {
        "CrossplayPreference_i": 1
      }
    }
  },
  "timestamp": "2019-02-26T05:05:55.608Z"
}
```

Legend:
 - CrossplayPreference == 1 > OPTED IN
 - CrossplayPreference == 3 > NOT OPTED IN
 - CrossplayPreference == 0 > OPTED IN

Notes:
 - BuildId changes with every major Fortnite patch
 - appId is always Fortnite

# Party query joinability response JSON payload
```json
{"type":"com.epicgames.party.queryjoinability.response","payload":{"partyId":"216C8B5608D69B75F343183E4BA269AC","isJoinable":true,"rejectionType":0,"resultParam":""},"timestamp":"2019-02-26T05:08:27.349Z"}
```

```
{
  "type": "com.epicgames.party.queryjoinability.response",
  "payload": {
    "partyId": "216C8B5608D69B75F343183E4BA269AC",
    "isJoinable": true,
    "rejectionType": 0,
    "resultParam": ""
  },
  "timestamp": "2019-02-26T05:08:27.349Z"
}
```

Notes:
- Setting "CrossplayPreference" to 3 will result in the following response:
```json
"isJoinable":false,"rejectionType":1,"resultParam":"8"
```

# Tournament completed payload
```
{"type":"com.epicgames.tournaments.complete","payload":"{
    "gameId": "Fortnite",
    "eventId": "epicgames_GauntletTest_Solo",
    "eventWindowId": "GauntletTest_Solo_Event4",
    "teamId": "192fd8eb7a144605bfda0e386f10ed18",
    "teamAccountIds": [
        "192fd8eb7a144605bfda0e386f10ed18"
    ],
    "pointsEarned": 0,
    "rank": 2733928,
    "percentile": 0.83200105174519401,
    "score": 80001,
    "pointBreakdown":
    {
        "MATCH_PLAYED_STAT:1":
        {
            "timesAchieved": 2,
            "pointsEarned": -4
        }
    },
    "sessionHistory": [
        {
            "sessionId": "d3a45b8adaff4c34a43d0716af36f8cb",
            "endTime": "2019-03-25T01:48:14.075Z",
            "trackedStats":
            {
                "PLACEMENT_STAT_INDEX": 60,
                "TEAM_ELIMS_STAT_INDEX": 0,
                "MATCH_PLAYED_STAT": 1,
                "PLACEMENT_TIEBREAKER_STAT": 40,
                "VICTORY_ROYALE_STAT": 0
            }
        }
    ]
}","timestamp":"2019-03-25T01:57:00.913Z"}
```



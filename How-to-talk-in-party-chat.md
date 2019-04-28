`resource` is the PartyResource within FortniteXMPP#party()

```java
        resource.sendMessageToParty(party, "Hey!");
        resource.sendMessageToParty("partyId", "Hey!");

        final var chat = resource.getChatForParty(party);
        try {
            if (!chat.isJoined()) chat.join(Resourcepart.EMPTY);
        } catch (final Exception exception) {
            exception.printStackTrace();
        }

        chat.addMessageListener(message -> {
            if (message.getBody().equalsIgnoreCase("hi")) {
                try {
                    chat.sendMessage("hey!");
                } catch (final Exception exception) {
                    exception.printStackTrace();
                }
            }
        });
```
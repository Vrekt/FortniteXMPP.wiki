The `ChatService` offers methods and listeners for receiving and replying to messages.

First get an instance of the `ChatService`
```
var service = xmpp.getChatService();
```

# Listening for incoming chat messages

First, implement `IncomingMessageListener`.

```java
public class ChatListener implements IncomingMessageListener {

    @Override
    public void onMessageReceived(Message message) {
        
    }
}
```

With the `Message` object you can get:
- Who it was sent from, (their JID)
- The message itself
- The `Chat` object from the Smack libary.
- a reply method, which returns false if replying failed.

To reply:
```java
        if (message.getMessage().equalsIgnoreCase("hello")) {
            message.reply("Hi!");
        }
```

# Sending a message

```java
service.sendMessage(String accountId, String message);
service.sendMessage(EntityBareJid user, String message);
```

Both of these methods will return false if an exception occurred while trying to send the message.


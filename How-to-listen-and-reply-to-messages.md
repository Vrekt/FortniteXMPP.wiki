Here is a basic example of how to listen for messages and reply to them.

```java
xmpp.chat().addIncomingMessageListener(message -> {
                System.err.println("Message: " + message.getMessage() + ", from: " + message.getFrom().asUnescapedString());
                if (message.getMessage().equalsIgnoreCase("hello")) message.reply("Hey!");
});
```

You can also send a message directly like so:
```java
// xmpp.chat().sendMessage(accountId, messageHere);
xmpp.chat().sendMessage("192fd8eb7a144605bfda0e386f10ed18", "Hey there.");
```


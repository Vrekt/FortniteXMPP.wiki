You can listen for friend events by implementing `FriendListener`

```java
public class FriendHandler implements FriendListener {

    @Override
    public void onFriendRequestReceived(FriendRequest request) {
        System.out.println("Accepting...");
        request.accept(); // accept the friend request
    }

    @Override
    public void onFriendRequestAccepted(String accountId) {
        System.out.println("acccepted!"); // this will also fire if you accept yourself
    }

    @Override
    public void onFriendRequestAborted(String accountId) {
        System.out.println("aborted!");
    }

    @Override
    public void onFriendRequestRejected(String accountId) {
        System.out.println("rejected!");
    }

    @Override
    public void onFriendRequestDeleted(String accountId) {
        System.out.println("deleted!");
    }
}
```

# Register the listener
```java
fortniteXmpp.getFriendService().addFriendListener(new FriendHandler());
```

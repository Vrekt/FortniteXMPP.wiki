Start by registering a new instance of `FriendListener` in the `FriendResource`.


```java
            xmpp.friend().addFriendListener(new FriendListener() {
                @Override
                public void onFriendRequestReceived(String accountId) {
                    // accept the friend request we received.
                    xmpp.friend().acceptFriendRequest(accountId);                   
                }

                @Override
                public void onFriendRequestAccepted(String accountId) {

                }

                @Override
                public void onFriendRequestAborted(String accountId) {

                }

                @Override
                public void onFriendRequestRejected(String accountId) {

                }

                @Override
                public void onFriendRequestDeleted(String accountId) {

                }

                @Override
                public void onXMPPFriendMessage(Message message) {

                }
            });
```

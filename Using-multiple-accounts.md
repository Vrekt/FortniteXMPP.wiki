Sometimes you may have multiple accounts that you want to have connected to the XMPP service. The `MultipleAccountsProvider` aims to make this easier.

# Comparison
Take 3 accounts for example, all connecting to the XMPP service with roster loading off.
```java
            final var xmpp = FortniteXMPP.newFortniteXMPP(username, password, FortniteXMPP.AppType.FORTNITE, FortniteXMPP.PlatformType.WIN);
            final var xmpp2 = FortniteXMPP.newFortniteXMPP(username, password, FortniteXMPP.AppType.FORTNITE, FortniteXMPP.PlatformType.WIN);
            final var xmpp3 = FortniteXMPP.newFortniteXMPP(username, password, FortniteXMPP.AppType.FORTNITE, FortniteXMPP.PlatformType.WIN);
            xmpp.setLoadRoster(false);
            xmpp2.setLoadRoster(false);
            xmpp3.setLoadRoster(false);
            xmpp.connect();
            xmpp2.connect();
            xmpp3.connect();
```

This is alot to write and is in general pretty messy. Here is the equivalent with the `MultipleAccountsProvider`.
```java
        final var args = new String[] {username1, password1, username2, password2, username3, password3};
        final var provider = new MultipleAccountsProvider();
        final var config = new FortniteXMPPConfiguration(true, false, true, 1, TimeUnit.MINUTES);
        provider.addManyAccounts(config, FortniteXMPP.AppType.FORTNITE, FortniteXMPP.PlatformType.WIN, args);

        provider.connectAllAsync(result -> {
            if (result) System.err.println("All accounts connected!");
            if (!result) System.err.println("Something failed!");
        });
```

Or you can connect sync:
```java
        final var args = new String[] {username1, password1, username2, password2, username3, password3};
        final var provider = new MultipleAccountsProvider();
        final var config = new FortniteXMPPConfiguration(true, false, true, 1, TimeUnit.MINUTES);
        provider.addManyAccounts(config, FortniteXMPP.AppType.FORTNITE, FortniteXMPP.PlatformType.WIN, args);

        provider.connectAll();
```

# Getting an account
```java
final var mainAccount = provider.getByDisplayName("vrekt");
final var backup = provider.getByDisplayName("vrekt 2");
final var other = provider.getByAccountId("192fd8eb7a144605bfda0e386f10ed18");
```

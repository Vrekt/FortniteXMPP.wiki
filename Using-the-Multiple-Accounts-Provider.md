The `MultipleAccountsProvider` class is for using multiple accounts.

You can add an account with `MultipleAccountsProvider#addAccount`. This requires an ID, which is only used in the class for identifying different accounts.

You can then use `MultipleAccountsProvider#connectAll` or `MultipleAccountsProvider#connectOne` to connect. Using `MultipleAccountsProvider#connectAll` will store all the instances within the class, you can then use the ID you assigned to get the instance of `FortniteXmpp` 
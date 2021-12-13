# Final Bugs 

1. If the accounts associated with entered SteamIDs do not have any common games or an account is private, page will load infinitely without an error message.

2. Steam API likes to randomly crash or return values sometimes, nothing that we can do to fix (to our knowledge).

3. SteamID input validates by checking in the length is equal to 17, not to see if an actual output is retrieved by the Steam API. This means an invalid string with length equal to 17 would not be caught.

4. Chat does not update dynamically, only when user sends a message.



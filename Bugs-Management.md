# Overview
With our development process we made sure that we resolves all code breaking bugs before we merge to main. We also made sure that all commits are accepted by the team leader before merging.

* First we Pull and merge Main to our branch
* Make any changes to code and test if they work
* Create a pull request to be reviewed by at least the team leader and one other member before merge is done

# Final Bugs 

1. [If the accounts associated with entered SteamIDs do not have any common games or an account is private, page will load infinitely without an error message.](https://github.com/WSU-4110/westeam/issues/38)

2. [Steam API likes to randomly crash or return values sometimes, nothing that we can do to fix (to our knowledge).](https://github.com/WSU-4110/westeam/issues/39)

3. [SteamID input validates by checking in the length is equal to 17, not to see if an actual output is retrieved by the Steam API. This means an invalid string with length equal to 17 would not be caught.](https://github.com/WSU-4110/westeam/issues/40)

4. [Chat does not update dynamically, only when user sends a message.](https://github.com/WSU-4110/westeam/issues/41)



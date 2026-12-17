# Twitch discovery · Start with the search flow

**[Open the client](https://github.com/thechenyuzhang/twitchfe)** · [Request helpers](https://github.com/thechenyuzhang/twitchfe/blob/main/src/utils.js) · [Mocked tests](https://github.com/thechenyuzhang/twitchfe/blob/main/src/App.test.js)

Searching for a game involves two decisions. Can a name be resolved to a game ID? If it can, which streams, clips and videos belong to that game?

| Input | Requests the client should send |
| --- | --- |
| Blank name | None |
| Unknown name | One game lookup |
| Matching name | A game lookup followed by a content search |

An empty list after the first request is a valid outcome. Sending an empty ID to the second endpoint would make a missing game harder to distinguish from a game with no content.

This is the project index. The linked frontend contains the runnable exercise. The account, favorites and recommendation services are separate dependencies.

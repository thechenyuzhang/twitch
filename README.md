# Twitch · Project index

The runnable frontend lives in [twitchfe](https://github.com/thechenyuzhang/twitchfe). This repository currently holds only this project index.

If you are tracing a search, begin with [the frontend request helpers](https://github.com/thechenyuzhang/twitchfe/blob/main/src/utils.js). The interface resolves a game name to an ID before looking for related content. A search that finds no game should stop before the second request.

The client expects a separate HTTP service for authentication, favorites and recommendations. This repository contains no server implementation, streaming data or deployment configuration. The frontend README explains how to check the request flow with mocked responses.

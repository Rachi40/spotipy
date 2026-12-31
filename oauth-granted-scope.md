Store the granted scopes of a token in SpotifyOAuth

**Before:** `SpotifyOAuth` stores the scopes that the current app asked for with every new or refreshed token, not the scopes that Spotify reports for it. If two scripts share a cache, the one that needs fewer scopes refreshes the token and the cache then lists only those. The other script finds its scopes missing and asks the user to log in again, although the token still has them.

**After:** the scopes in Spotify's response are stored, as `SpotifyPKCE` already does. If the response has none, the requested scopes are stored as before.

The new test fails without the change. The unit tests pass, except `test_spotify_client_credentials_get_access_token`, which needs a connection to Spotify that I don't have in my test environment. flake8 and isort pass, and the changelog has an entry.

Assisted by Claude Code

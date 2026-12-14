# Reference

Material that does not fit in the README: how `japonette` signs you in,
how it talks to the 42 API, and what to know if you fork it.

## What happens during `japonette login`

You do not need a 42 API app of your own. The CLI uses a hosted OAuth
broker (a Cloudflare Worker), so you sign in with your 42 account. Step by
step:

1. The CLI asks the broker's `/config` for the app's client id and
   redirect URI.
2. It starts a listener on a free port of `127.0.0.1` and puts that port
   and a random nonce in the OAuth `state`.
3. It prints the 42 authorization URL and tries to open your default
   browser. The CLI asks for the `public` scope.
4. You sign in on 42 as usual. 42 redirects to the broker's `/callback`,
   which trades the code for tokens using the app secret.
5. The broker serves a page that POSTs the tokens and the nonce to
   `http://127.0.0.1:<port>/cb`. The CLI keeps them only if the nonce
   matches, and stops waiting after 5 minutes.
6. The CLI saves the tokens to `~/.config/42-cli/token.json`, reads
   `/v2/me` and prints `✓ logged in as <login> (<display name>)`.

If the browser does not open, copy the printed URL into a browser on the
same machine. The broker's page posts to `127.0.0.1`, so a browser on
another machine (for example, your laptop while the CLI runs over SSH)
cannot finish the login.

Check that it worked with:

```bash
japonette me
```

It shows your login, name and status (`online` with your workstation
host, or `offline`). If you are online at a seat that has a cluster map,
the map is drawn below with your seat marked `[X]`. `--info` adds email,
cursus and piscine levels, campus and pool. A successful `me` also proves
the saved token works.

## OAuth broker

```
CLI ──▶ browser ──▶ 42 /oauth/authorize ──▶ Worker /callback ──▶ 42 /oauth/token
 ▲                                          (holds the secret)
 └──────── page POSTs tokens + nonce to 127.0.0.1:<port>/cb ────────┘
```

- `client_secret` lives only in the Worker, as a Cloudflare secret. It is
  never in the npm package.
- `client_id` is public. It is in the authorization URL, and the Worker's
  `/config` returns it.
- The Worker keeps no state: it has no storage bindings and answers each
  request on its own.
- The token's lifetime is whatever 42 returns in `expires_in`. Before an
  API read, a token that expires within 60 seconds is refreshed: the CLI
  POSTs the refresh token to the Worker's `/refresh`, which forwards it
  to 42 with the secret and returns 42's answer unchanged. If 42 sends no
  new refresh token, the CLI keeps the old one. If the Worker answers the
  refresh with an error status, the CLI asks you to run `japonette login`
  again.

To point the CLI at another broker without rebuilding, set
`JAPONETTE_WORKER_URL`. Self-hosting the broker is documented in
[CONTRIBUTING.md](../CONTRIBUTING.md#if-youre-forking-to-run-your-own-broker).

## Request pacing

- API reads in one run are spaced at least 500 ms apart. Calls to the
  Worker are not paced.
- Each read gets one retry at most. After a `429` it waits the
  number of seconds in `Retry-After` (1 second if the header is missing),
  and at least 500 ms. A `Retry-After` that is not a number of seconds is
  not honored. After a `401` it marks the token expired, so the retry
  refreshes it first.
- List endpoints are read 100 items per page. `campus` with the default
  50 rows reads one page of active sessions, plus the campus list when
  the slug is not in the local cache. `cluster`, and `me` or `user` for
  someone at a mapped seat, read up to 1,000 active sessions, which is up
  to 10 pages.

If you hit a `429` in normal use, please
[open an issue](https://github.com/sakemyali/japonette/issues).

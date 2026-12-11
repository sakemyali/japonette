# japonette

A command-line client for the 42 intra API that shows who is at a campus right now, looks up profiles, logtime and cluster seat maps, and keeps a local friends watchlist. It only reads from the API.

![japonette printing its version, the grouped help, and the messages it gives before a campus is set](https://raw.githubusercontent.com/sakemyali/japonette/main/docs/demo.gif)

The recording runs with an empty config and no sign-in, so it shows only output that needs no 42 account.

## Install and sign in

```sh
npm install -g japonette       # Node 18 or newer
japonette login
japonette campus set <slug>    # slugs come from `japonette campus list`
```

`npx japonette --help` tries it without installing. `login` opens the 42 authorization page in your browser and prints the URL in case the browser does not open. You do not need your own 42 API app.

If a global install needs root or Node is older than 18, as on 42 cluster machines, this script installs without sudo. With Node 18 or newer it installs under `~/.npm-global`. Otherwise it installs nvm and a Node LTS in your home directory.

```sh
curl -fsSL https://raw.githubusercontent.com/sakemyali/japonette/main/scripts/cluster-install.sh | bash
```

The script cannot change the PATH of the shell that ran it, so open a new terminal (or `source ~/.zshrc`) before `japonette login`. Update with `npm update -g japonette`; `japonette --version` prints the installed version.

## Commands

| Command | What it does |
|---|---|
| `login`, `logout` | sign in through the browser; delete the saved tokens |
| `me [--info]`, `user <login> [--info]` | profile card and current seat; `--info` adds cursus, piscine, campus and pool |
| `campus [-c slug] [-n rows]` | who is logged in at the campus now, newest first, 50 rows by default |
| `campus list` | every campus and its slug |
| `campus set [slug]` | set the default campus, or show it (detected from your profile the first time) |
| `cluster [id]` | occupancy and friend count for each mapped cluster, or one cluster's seat map (from up to 1,000 active sessions) |
| `logtime [login] [-d days \| -m months]` | time logged per month with a bar, plus the total and the daily average; the last 4 months by default |
| `friends [-c slug]`, `friends list` | which friends are among up to 1,000 active sessions at the campus; the whole watchlist |
| `friends add <login>`, `friends remove <login>` | edit the watchlist; `add` checks the login exists first |
| `completion [bash\|zsh\|fish]` | print a completion script; the shell defaults to `$SHELL` |
| `uninstall [-y]` | delete all local state; `-y` skips the confirmation |

Campus commands pick the campus from `-c`, then `$JAPONETTE_CAMPUS`, then the saved default. `japonette <command> --help` lists the flags of one command.

To turn on completion for the current zsh session, run `eval "$(japonette completion zsh)"`.

## Example

```
$ japonette campus
no campus provided and no default set. Try `japonette campus set <slug>`.
$ japonette logtime --days 7 --months 2
pass either --days or --months, not both
$ japonette friends remove alice
alice is not in your friends list
```

## How it works

- 42's token exchange needs a client secret, and a secret inside an npm package would be exposed to everyone. A Cloudflare Worker in [`worker/`](https://github.com/sakemyali/japonette/tree/main/worker) holds it instead.
- `login` opens a listener on a free port of 127.0.0.1 and puts the port and a random nonce in the OAuth `state`. 42 redirects to the Worker, which trades the code for tokens. The Worker then serves a page that POSTs them to `127.0.0.1:<port>/cb`. The CLI keeps them only if the nonce matches, and stops waiting after 5 minutes.
- Before an API read, a token that expires within 60 seconds is refreshed through the Worker. API reads in one run are spaced at least 500 ms apart; calls to the Worker are not paced. Each read gets one retry at most: after a 429 it waits for `Retry-After`, and after a 401 it marks the token expired so the retry refreshes it. List endpoints are read 100 items per page.
- `logtime` reads the user's locations newest first and stops at the first session that began before the range. Each session is clipped to the range and counted in the UTC month it began in.
- A cluster map is a JSON file of text lines, where each `[·]` is a seat, plus a `hosts` list in the same order. A file whose seat and host counts differ is rejected.
- Maps load from `$JAPONETTE_CLUSTERS_DIR`, then `~/.config/42-cli/clusters/`, then the bundled [`clusters/`](https://github.com/sakemyali/japonette/tree/main/clusters), which has the six Tokyo clusters. `me` and `user` look for the person's seat in the maps of their primary campus only (their first campus if none is marked primary). If it is there, they draw that cluster with the seat marked `[X]`.

## Local files

Everything lives in `~/.config/42-cli/`: `config.json` (default campus), `token.json` (access and refresh token), `campuses.json` (campus list cache) and `friends.json`.

Before each write the CLI sets the directory to mode 0700, and after writing it sets the config and token files to 0600. If `chmod` fails, it carries on.

`logout` deletes `token.json`. `uninstall` deletes the whole directory but does not revoke the token on 42's side. Remove the program itself with `npm uninstall -g japonette`.

## Build from source

```sh
git clone https://github.com/sakemyali/japonette.git
cd japonette
npm install
npm run build
npm test
node dist/cli.js --help
```

To run your own broker, deploy `worker/` (see its README) and set `JAPONETTE_WORKER_URL` to its address.

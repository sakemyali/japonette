# Cluster maps

Text layouts of 42 campus clusters, drawn by `japonette cluster`,
`japonette me` and `japonette user`. Each campus has its own folder with
one JSON file per physical cluster.

```
clusters/
├── tokyo/
│   ├── c1.json
│   ├── c2.json
│   └── ...            (c1 to c6)
└── <your-campus>/
    └── <your-cluster>.json    ← add yours
```

## Why contribute

Without a map for your campus, `japonette user alice` can only say that
alice is online at `c2r1s4`. With one, `user` and `me` draw the cluster
under the profile card with alice's seat marked `[X]`, so you can find
them in a busy room. `japonette cluster` also lists each mapped cluster
with its count of occupied and total seats and how many of your friends
sit there, and
`japonette cluster <id>` draws one cluster with live occupancy.

The CLI ships with the maps people contribute. Adding yours is one PR.

## File naming

The folder name is the campus slug: the campus name in lowercase with
spaces turned into hyphens, as in the `slug` column of
`japonette campus list`.

The file name, without `.json`, is the cluster's code, so pick the name
your campus uses for the cluster. Tokyo's hosts look like `c1r1s8`
(`c<N>r<N>s<N>`), so its files are `c1.json` through `c6.json` for its six
clusters. `japonette cluster <id>` opens a map by code or by its `name`
field, ignoring case (`cluster c1` or `cluster "Cluster 1"`).

To place someone, `me` and `user` take the person's primary campus (their
first campus if none is marked primary) and scan every map in that
campus's folder for a `hosts` entry equal to their workstation host.

## JSON schema

```jsonc
{
  // Shown above the map and in the `japonette cluster` list.
  "name": "Cluster 1",

  // Optional and not read by the CLI, which finds maps by folder name.
  // Keep it equal to the folder name.
  "campus_slug": "tokyo",

  // Optional: your 42 login, so reviewers can credit you. Not read by
  // the CLI.
  "contributed_by": "mosakura",

  // Optional: notes for people reading the file, such as where the door
  // is. Not shown by the CLI.
  "notes": "Door is the elevator entrance, top-left.",

  // The map itself, one line per array entry.
  //
  // Draw the room with box-drawing characters, dashes, arrows and
  // labels. Put `[·]` (left bracket, middle dot, right bracket: exactly
  // 3 characters) wherever a workstation sits.
  //
  // The renderer only replaces `[·]` tokens. Everything else is printed
  // as written.
  "ascii": [
    "    door ──────────────────              ",
    "         ▼                                ",
    "                                          ",
    "      01 [·]            01 [·]           ",
    "            [·] 02            [·] 02     ",
    "      03 [·]            03 [·]           ",
    "            [·] 04            [·] 04     ",
    "      05 [·]            05 [·]           ",
    "            [·] 06            [·] 06     ",
    "      07 [·]            07 [·]           ",
    "            [·] 08            [·] 08     "
  ],

  // Workstation host strings, in the same reading order as the `[·]`
  // tokens in `ascii` (top to bottom, left to right within each line).
  // Copy them from the `host` column of `japonette campus -c <slug>`
  // (`-n 200`, for example, shows more than the default 50 rows).
  //
  // The length must equal the number of `[·]` tokens in `ascii`. If it
  // does not, the CLI refuses the file and prints both counts.
  "hosts": [
    "c1r1s1", "c1r2s1",
    "c1r1s2", "c1r2s2",
    "c1r1s3", "c1r2s3",
    "c1r1s4", "c1r2s4",
    "c1r1s5", "c1r2s5",
    "c1r1s6", "c1r2s6",
    "c1r1s7", "c1r2s7",
    "c1r1s8", "c1r2s8"
  ]
}
```

> The example above uses JSONC (JSON with comments) for readability.
> Real cluster files must be plain JSON, without comments.

## Render legend

Each `[·]` in the file is replaced based on live occupancy:

| After render | Meaning                                                      |
| ------------ | ------------------------------------------------------------ |
| `[·]` (dim)  | empty seat                                                   |
| `[■]` (cyan) | someone is logged in at this workstation                     |
| `[X]` (red)  | the seat of the person looked up with `me` or `user <login>` |

`japonette cluster <id>` shows only empty and occupied seats. Every
replacement is also 3 characters, so the map width never changes.

## Test your file locally before opening a PR

You need to be logged in: the commands look up the campus and fetch live
occupancy from the 42 API.

```bash
git clone https://github.com/sakemyali/japonette
cd japonette
npm install
npm run build
node dist/cli.js login

# Add your file at clusters/<your-campus>/<your-cluster>.json, then:
JAPONETTE_CLUSTERS_DIR=$(pwd)/clusters node dist/cli.js cluster <your-cluster> -c <your-campus>

# Check the [X] marker with someone who is online in that cluster:
JAPONETTE_CLUSTERS_DIR=$(pwd)/clusters node dist/cli.js user <their-login>
```

If `clusters/<your-campus>/` does not exist yet, create it. If the id
matches no map, `cluster` lists the maps it found for the campus; a file
whose seat and host counts differ stops the command with an error.

You can also test with the installed CLI, without a checkout. The CLI
looks for maps in `$JAPONETTE_CLUSTERS_DIR`, then
`~/.config/42-cli/clusters/`, then the bundled `clusters/` folder, and the
first file found with a given name wins. So a file at
`~/.config/42-cli/clusters/<your-campus>/<your-cluster>.json` is used in
place of a bundled file with the same name.

## PR checklist

- [ ] `name` is a short human label
- [ ] The folder name matches your campus's slug in `japonette campus list`
- [ ] Every `[·]` in `ascii` has a corresponding entry in `hosts`
- [ ] `hosts` are in reading order (top to bottom, left to right)
- [ ] You have tested locally with `JAPONETTE_CLUSTERS_DIR`
- [ ] Optional: `contributed_by` and `notes` filled in

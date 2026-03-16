# Commands

---

## Player Commands

Permission: `freezetag.play` (default: everyone)

| Command | Description |
|---|---|
| `/ft join` | Join a game or queue, auto-picks an arena |
| `/ft join `arena`` | Join a specific arena |
| `/ft leave` | Leave your current game or queue |
| `/ft vl join` | Join the vote lobby |
| `/ft vl leave` | Leave the vote lobby |

---

## Admin Commands

Permission: `freezetag.admin` (default: op)

### Arena Management

| Command | Description |
|---|---|
| `/fta arena create `name`` | Create a new arena |
| `/fta arena delete `name`` | Delete an arena |
| `/fta arena enable `name`` | Enable an arena |
| `/fta arena disable `name`` | Disable an arena |
| `/fta arena setlobby `name`` | Set the arena lobby spawn |
| `/fta arena addrunner `name`` | Add a runner spawn at your location |
| `/fta arena addtagger `name`` | Add a tagger spawn at your location |
| `/fta arena setbounds `name`` | Set arena bounds using your WorldEdit selection |
| `/fta arena setvoteonly `name` `true/false`` | Toggle vote-only mode |

### Vote Lobby

| Command | Description |
|---|---|
| `/fta vl setspawn` | Set the vote lobby spawn at your location |

### Game Control

| Command | Description |
|---|---|
| `/fta start `arena`` | Force start a game |
| `/fta stop `arena`` | Force stop a game |
| `/fta reload` | Reload the plugin config |

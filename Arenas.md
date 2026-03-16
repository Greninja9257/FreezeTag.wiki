# Arenas

Arenas are the playable maps in FreezeTag. Each arena has its own spawns, bounds, and settings.

---

## Creating an Arena

/fta arena create `<name>`



## Setup Checklist

| Step | Command |
|---|---|
| Set lobby spawn | `/fta arena setlobby `<name>`` |
| Add runner spawn | `/fta arena addrunner `<name>`` |
| Add tagger spawn | `/fta arena addtagger `<name>`` |
| Set bounds | `/fta arena setbounds `<name>`` |
| Enable arena | `/fta arena enable `<name>`` |

> You can add multiple runner and tagger spawns. Players are distributed across them at game start.

---

## Vote-Only Arenas

A vote-only arena **will not appear** in `/ft join` listings.  
It only becomes playable through the [Vote Lobby](Vote-Lobby).

/fta arena setvoteonly name true



To revert:
/fta arena setvoteonly name false



---

## Managing Arenas

/fta arena enable name
/fta arena disable name
/fta arena delete name



## Force Start / Stop

/fta start arena
/fta stop arena
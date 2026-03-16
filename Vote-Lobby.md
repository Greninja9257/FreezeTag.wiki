# Vote Lobby

The Vote Lobby is a universal pre-game lobby where players vote on which arena to play next.  
It is completely separate from arena lobbies.

---

## Setup

Set the vote lobby spawn point:
/fta vl setspawn



Stand at the desired location before running the command.

---

## Joining & Leaving

| Action | Command |
|---|---|
| Join vote lobby | `/ft vl join` |
| Leave vote lobby | `/ft vl leave` |

Players are returned to their original location when they leave.

---

## How It Works

1. Players join via `/ft vl join`
2. A **rainbow glass block** in the hotbar opens the map vote GUI
3. Players vote for their preferred arena
4. When enough players join, a countdown begins
5. The arena with the most votes wins — the game launches instantly

---

## Scoreboard

The vote lobby scoreboard shows:
- Countdown timer (or "Waiting for players...")
- Player count
- Your selected role
- Your selected class
- Current leading vote

---

## Vote-Only Arenas

Arenas marked as `vote-only` **only appear** in the vote lobby map list.  
Direct joining via `/ft join` is blocked for these arenas.

See [Arenas](Arenas#vote-only-arenas) for setup.
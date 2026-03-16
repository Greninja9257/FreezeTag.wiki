# Classes

Every player picks a class before the game starts. Classes give **passive stats** and **two abilities** — one for Runners, one for Taggers.

---

## Built-in Classes

| Class | Passive | Runner Ability | Tagger Ability |
|---|---|---|---|
| **Default** | None | — | — |
| **Sprinter** | Speed I | Sprint Burst — Speed III for 5s | Hunter's Snare — Slowness III AoE |
| **Jumper** | Jump Boost I | High Jump — Jump V for 4s | Freeze Wave — AoE freeze nearby runners |
| **Acrobat** | Speed + Slow Falling | Dash — Launch forward | Shadow Cloak — Invisibility for 4s |
| **Tactician** | Slightly slower | Group Rescue — Unfreeze all nearby frozen runners | Slow Field — Slowness II AoE |

---

## Custom Classes

Classes are defined in YAML and are fully configurable.  
You can create unlimited custom classes with your own abilities, passives, and items.

Class files are located in:
plugins/FreezeTag/classes/



### Example Class Config

```yaml
name: "Sprinter"
passive:
  speed: 1
runner-ability:
  type: SPRINT_BURST
  duration: 5
  cooldown: 15
tagger-ability:
  type: HUNTERS_SNARE
  radius: 5
  cooldown: 12
Selecting a Class
Players open the class selection GUI from the hotbar in any lobby.

The GUI shows each class with its abilities and a description before confirming.



---

## 📄 Vote-Lobby.md

```markdown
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
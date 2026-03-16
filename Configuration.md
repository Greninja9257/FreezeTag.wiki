# Configuration

Config file location: `plugins/FreezeTag/config.yml`

---

## Options

```yaml
# Minimum players required to start a game
min-players: 2

# Maximum players per game
max-players: 16

# Game duration in seconds
game-duration: 180

# Countdown before game starts (seconds)
start-countdown: 10

# Minimum players to start vote lobby countdown
vote-lobby-min-players: 2

# Enable/disable class abilities
abilities-enabled: true

# Teleport players to world spawn after game ends
teleport-on-end: true
```
# Reloading

After editing the config:


`/fta reload`

Arena data and class files are reloaded automatically.
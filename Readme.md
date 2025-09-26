Haoang Zhao 6411224 Yeqing Chen 6420167
🚀 Vertical Shooter – “Project SkyStrike”
Small Java/Swing arcade game inspired by 1942 & Vampire Survivors.
Two handcrafted stages, ~5 minutes total play‑time, CSV‑driven waves and a Boss fight.

Gameplay at a Glance
Key element	Details
Controls	Arrow keys ← ↑ → ↓ – move only (the plane auto‑fires)
Stages	Stage 1 (2 min) gradual enemy ramp‑up & power‑ups → Stage 2 (30 s pre‑boss, then Boss battle)
Enemies	2 basic types (straight & zig‑zag) + 1 Boss (multi‑phase, area shots)
Power‑ups	MULTI permanent weapon level ↑ & spread
SHIELD blocks 1 hit
MOVE_SPEED 7 s attack‑speed × 2
UI	Live score, current speed level (1–4), weapon level (1–3)
Audio	Per‑scene BGM, laser / explosion / pickup SFX

Project Structure
src/gdd/
├─ scene/                 # Scene1, Scene2, Title, GameOver
├─ sprite/                # Player, Enemy, Boss, Bomb, Shot, PowerUp, Explosion
├─ system/                # StageLoader, StageEvent, Global, AudioPlayer, Game
resources/
├─ images/ ...            # Spritesheets & backgrounds
└─ audio/  ...            # WAV music & SFX
gdd/scene/stage1.csv      # Wave script (old format)
gdd/scene/stage2.csv

Level Scripting
Stages are fully data‑driven.
CSV format (legacy):
frame,entity_type,subtype,x_pos
0,ENEMY,1,240
1800,BOSS,_,320
2000,POWERUP,MULTI,300
frame : when to spawn (60 fps)
entity_type : ENEMY, POWERUP, BOSS
subtype : 1|2 (enemy variants) or MULTI|SHIELD|MOVE_SPEED
Modify / replace CSV files to design new waves without touching code.

Build & Run
Prerequisites
JDK 21+ (tested on Eclipse Adoptium 21.0.7)
Maven 3 (optional, ready‑to‑use pom.xml)
# with Maven
mvn package
java -jar target/skystrike-1.0.jar

# plain javac
javac -d bin $(find src -name "*.java")
java -cp bin gdd.Game

Roadmap / Ideas
Game‑pad support via JInput
More enemy patterns & mid‑boss
JavaFX migration for richer effects
Leaderboard with SQLite
Pull requests are welcome – happy blasting! 🚀
help needed, my code is full of bugs. its a fan made live action game for jjk. witt 9 modes, 50 charachters and an unlockable dabura and older yuji.
What Is This?
This is a Unity C# fighting game called "JJK Showdown" — a fan-made game based on the Jujutsu Kaisen manga/anime. It's a 2.5D/3D arena fighter with a 51-character roster, 9 game modes, a story mode, arcade ladder, domain expansion mechanics, and an unlockable epilogue. Here's each file explained:

📄 CharacterData.cs — The Fighter Blueprint
This is a Unity ScriptableObject (a data container asset). Every single fighter in the game is defined by one of these. It stores:

Identity: CharacterID enum (53 fighters including Dabura and "Modulo Yuji"), their display name, Japanese name, rank, and bio.
Appearance: Hair color, eye color, outfit colors, and flags for unique traits like Gojo's blindfold, Mahito's stitches, Sukuna's tattoos, Hanami's branches, etc.
Stats: HP, cursed energy (CE), base damage, move speed, attack range, jump force.
Passive ability: A named passive with a description string (e.g. Hakari's jackpot, Shoko's RCT healing).
3 special moves + a domain/super move: Each with energy cost, damage multiplier, and description.
Domain Expansion stats: Duration, tick rate, radius, damage per tick, color, and the VFX prefab to spawn.
Special mechanical flags: hasRCT, hasSimpleDomain, isImmuneToCE (for Toji/Maki), isDeathPainting, canBeAbsorbedByYuji, etc.
AI weights: Sliders (0–1) for how aggressive, defensive, dodge-happy, or domain-happy the AI is.
Rank modifiers: Higher-ranked fighters (Special Grade) deal more damage but have less HP (the game balances this intentionally — weaker fighters are tankier).
Audio & prefab references: Attack sounds, hit sounds, domain activation SFX, VFX prefabs for each move.


📄 CharacterRoster.cs — The Full Fighter Database (1,776 lines)
This is presumably a large static registry that maps every CharacterID to a pre-configured CharacterData. Think of it as the game's "character select screen data" — it's where all 51 fighters' actual numbers live.

📄 JujutsuGameController.cs — The Player Controller (986 lines)
This is the human player's character script. It handles:

Movement: WASD/joystick movement, jumping, ground detection via Physics.CheckSphere.
Combat: Light attacks, combo strings (buffered inputs with a comboDelay), blocking, dodging, knockback.
Energy system: CE regenerates over time (with a delay after spending), using a float accumulator to avoid a Unity rounding bug where Mathf.RoundToInt(5 * deltaTime) would always equal 0.
Character-specific mechanics for many fighters, including:

Yuji: Sukuna possession — after 8 seconds the AI takes over; absorbing Death Paintings (Eso, Kechizu, Choso) unlocks new moves.
Gojo: Infinite Void domain, passive HP regen, Blue/Red/Purple.
Panda: Switches between three "cores" (Panda, Gorilla, Triceratops) mid-fight.
Inumaki: Lozenge healing every 20 seconds; cursed speech commands that stun/slow enemies.
Nobara: Hairpin and straw doll mechanics.
Shoko: Reverse Cursed Technique healing.
Domain Amplification: A toggle (for Maki, Toji, Naobito, Kusakabe) that drains CE to nullify enemy domains — also uses an accumulator fix.


Bug fixes documented in the header (10 specific fixes for Unity 6 compatibility, including _rb.linearVelocity replacing the deprecated .velocity setter).


📄 EnemyAI.cs — The AI Opponent (450 lines)
This is the state-machine AI that drives every CPU-controlled fighter. States: Idle → Patrol → Chase → Attack → UseSpecial → UseDomain → Retreat → Block → Dodge → Staggered → Frozen → Dead. It:

Detects the player within detectionRange (12 units).
Chooses actions based on probability weights from CharacterData (aggressiveness, dodge frequency, domain tendency).
Has cooldowns for each special move and the domain.
Uses a DifficultyProfile to scale its reaction time, damage, and HP.
Has TakeDamageUnblockable() for instant-kill events like Takaba's punchline ability.


📄 DomainExpansion.cs — Domain & Super Move System (489 lines)
This defines a DomainBase abstract class and then a separate implementation class for every character's domain or super move. The base class handles:

Activation (checks energy cost, spawns VFX, plays audio).
A tick loop (deals domainDamagePerTick every domainTickRate seconds to nearby enemies via Physics.OverlapSphereNonAlloc).
A duration loop that deactivates the domain after domainDuration seconds.
A Deactivate() method that stops coroutines and destroys the VFX.

Each character's domain subclass overrides OnStart() and OnEnd() for unique behavior (e.g. Gojo's Infinite Void blinds enemies, Sukuna's Malevolent Shrine deals slashing damage in an area, Mahito's Self-Embodiment of Perfection reshapes enemies).

📄 DifficultyManager.cs — Difficulty Scaling (154 lines)
A singleton that manages 5 global difficulty tiers:

Newcomer: Enemy damage ×0.5, HP ×0.7.
Student: No modifier (baseline).
Grade 1: Damage ×1.2, HP ×1.1.
Special Grade: Damage ×1.5, HP ×1.3, domains used frequently.
King of Curses: 2-frame reaction time, full aggression, maximum chaos.

It also locks difficulty for certain modes — Story mode scales to the character's canonical rank, and Challenge mode has its own fixed difficulty.

📄 GameCore.cs — The Game Manager + Save System + Modulo Epilogue (578 lines)
Three classes packed into one file:
GameManager is the central singleton orchestrator. It:

Loads fight scenes (SceneManager.LoadScene) while storing the chosen characters and mode in PlayerPrefs.
Handles fight outcome events — calls the right manager (Arcade, Tournament, Challenge) depending on the current game mode.
Manages global events: Sukuna possession cutscene, Megumi's Mahoraga secret spawn, Miguel cancelling all active domains, Takaba's instant-elimination joke attack, Kirara's repel physics.
Triggers "Spectacle Events" in the Culling Game mode when the last two surviving fighters are both Special Grade — activates a cinematic overlay.

SaveSystem handles 3 save slots stored in PlayerPrefs as JSON. It tracks: fights completed, story clear %, arcade clears per character, challenge clears (12 total), tournament wins, and whether the secret "Daburu" character is unlocked.
ModuloEpilogue is a self-contained narrative sequence — a 3-fight story mode set 68 years after the main events. You play as "Modulo Yuji" (a massively powered-up Yuji) against Simurian sorcerers and a final boss named Dabura. It runs as a coroutine-driven story flow with narration text and a written ending that plays after you win.

📄 GameModes.cs — Mode Managers (910 lines)
Implements the logic for each of the 9 game modes:

VS Mode: Standard 1v1.
Arcade: 10-fight ladder with a rival fight and ending screen per character.
Tournament: Single-elimination bracket (8, 16, or 32 fighters).
Story Mode: Chapter-by-chapter canonical JJK arc fights (Vs. Curses, Shibuya, Culling Game).
Training Mode: Infinite HP toggle, move list display, hitbox viewer.
Battle Royale: Multiple AI fighters on one stage; Special Grade kills award bonus points; Spectacle Events trigger.
Survival: Endless waves with partial HP carry-over between rounds.
Challenge Mode: 12 scripted challenges (no-hit runs, time limits, handicap fights, specific move requirements).
Culling Game Mode and Modulo Epilogue (handed off to their own managers).


📄 CullingGame.cs — Culling Game Mode (624 lines)
Implements the Culling Game from the manga — a Battle Royale-style mode with a points system (killing earns points based on the victim's rank), a barrier that shrinks the arena over time, and a colony map with multiple stages. Special Grade kills trigger the Spectacle Event in GameManager. Megumi dying secretly spawns a weakened Mahoraga.

📄 CharacterRenderer.cs — Visual Character Builder (246 lines)
A procedural renderer that builds character visuals at runtime from the CharacterAppearance data in CharacterData — setting material colors for hair, skin, outfit, aura, and toggling accessory GameObjects (blindfold, glasses, stitches, branches, etc.) rather than using separate prefabs per costume variant.

Summary
In short: this is a well-structured, feature-complete Unity fighting game codebase for a JJK fan game. It covers the full game loop — character data, player controls, AI, domains, difficulty, save/load, and 9 distinct game modes — and shows clear attention to Unity 6 compatibility, bug-fixing (documented inline), and lore accuracy.

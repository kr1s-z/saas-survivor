# SaaS Survivor

A browser-based survival game inspired by Vampire Survivors. Build your startup, collect MRR, survive refunds, pass compliance, and close your founding rounds to raise money from VCs. Built with vanilla JavaScript, HTML, and SVG graphics. No dependencies, no build step — just open and play.

## Play Now

**[Play SaaS Survivor](https://kr1s-z.github.io/saas-survivor/)**

## About

You are a SaaS founder fighting through three acts of the startup journey. Move to survive. Fight enemies on contact. Collect MRR units, compliance certs, and funding pickups to power up.

### Controls

| Key | Action |
|-----|--------|
| `W` / `Arrow Up` | Move up |
| `S` / `Arrow Down` | Move down |
| `A` / `Arrow Left` | Move left |
| `D` / `Arrow Right` | Move right |

No shooting button needed — weapons auto-fire!

### Levels (Acts)

| Level | Theme | Enemies | Boss |
|-------|-------|--------|------|
| 1 | MRR Grind | Refund requests | Big Refunds Boss |
| 2 | Compliance Maze | Regulation documents, audits | SOC2 Boss |
| 3 | Founding Rounds | VC associates, due diligence | VC Boss (pile of cash) |

### Weapons

Weapons spawn as pickups and fire automatically. Collecting duplicates upgrades them.

| Weapon | Effect | Upgrade |
|--------|--------|---------|
| Feature Launch | Fires at nearest enemy | More projectiles, faster fire rate |
| Growth Hack | Damages all enemies in a ring around you | Bigger radius, more damage |
| Integrations | Orbits around you, hitting enemies | Extra integrations, wider orbit |

### Mechanics

- **Boss every 500 points** — each level's boss appears when you hit the score threshold
- **MRR / Certs / Funding pickups** — collect for points and random upgrades (+HP, +Speed, +Damage, +Max HP)
- **Boss square attack** — bosses summon a formation of enemies around you
- **High scores** — saved locally in your browser via localStorage
- **Beat all 3 bosses** to win and close your Series round!

## Tech Stack

- Single `index.html` file (~1400 lines)
- Vanilla JavaScript (no frameworks, no dependencies)
- SVG for all graphics (no Canvas, no images)
- CSS for UI overlays
- `requestAnimationFrame` game loop
- `localStorage` for high score persistence

## Run Locally

Just open the file:

```bash
open index.html
```

Or serve it:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## License

Open source. Do whatever you want with it.

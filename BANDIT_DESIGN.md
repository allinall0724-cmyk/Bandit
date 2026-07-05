# Bandit (working title) — Full Detailed Design Doc

**Platform target:** CrazyGames (web/HTML5) and/or Steam. Third-person, so more ambitious than a tiny arcade game — see scope notes.
**Engine:** Godot 4.x — **3D project, third-person camera** (behind the raccoon).
**Graphics:** Code-only (3D primitives), committed to a deliberate **FLAT LOW-POLY** art style — see the dedicated Art & Animation Direction section (Section 2A). This is a direct response to past projects where code-primitive graphics/animation looked janky: the fix is committing to a simple style that looks INTENTIONAL, not fighting to make primitives look realistic.
**Genre:** Third-person stealth "extraction" heist game. You're a raccoon sneaking through a city stealing loot, deciding when to risk grabbing more vs. banking what you've got — because if you're caught before banking it, you lose it all and have to escape animal control.
**The heart of the fun:** the STEAL-and-BANK risk/reward loop (an extraction loop) + COLLECTING loot toward upgrades and a completable collection. This targets the designer's confirmed core joys: collecting/stealing rare things AND tense "do I push my luck?" decisions.

> **Scope reality — honest:** This is a Wildskin-tier ambition (third-person, stealth AI, a city area, missions) — bigger than the arcade games, achievable but multi-chunk, NOT a weekend. Key scope-savers baked in: third-person (proven tech for you), a BOUNDED city area (not a giant open world), single-player, code-only art. The chunked build plan (Section 14) and hard Definition of Done (Section 13) keep it from becoming the wizard game.
>
> **THE #1 RULE (learned the hard way): build in chunks, PLAY-TEST each before the next prompt. Skipping testing is what wrecked past projects.**

---

## 1. The Game in One Sentence
You're a raccoon who sneaks out from your base into a city, stealing loot from trash and around the neighborhood while avoiding people, dogs, and animal control — and the loot is only truly yours once you sneak it back and bank it at base, so every run is a tense push-your-luck decision between grabbing more and getting out safe.

## 2. The Core Loop (why it's fun — the extraction hook)
1. **Start at your base** (safe home — a den/hideout). Choose to head out.
2. **Sneak into the city** and steal loot — rummage trash cans, snatch items, raid spots around the map.
3. **Carry what you grab** — but it's NOT safe yet. It's "unbanked" loot you're holding.
4. **The core tension:** the more you carry, the more you have to lose. Do you push deeper for more, or head back and bank what you've got?
5. **Bank it:** sneak back to base and "confirm" your haul — now it's permanently yours (safe, spendable, added to your collection).
6. **OR get caught:** if people/dogs/animal control catch you while carrying unbanked loot, you LOSE all of it, get hauled off by animal control, and must play a quick **escape minigame** to break out (back to base empty-handed on success).
7. **Spend banked loot** on upgrades (better sneaking/climbing/capacity) and toward a **collection** to complete.
8. Head out again, richer and better-equipped, chasing rarer loot and full runs.

**Why it works:** this is an EXTRACTION loop (risk vs. reward, "bank it or push it") — one of the most addictive structures in games — fused with COLLECTING (the designer's favorite thing). Every run is a story of nerve and greed.

## 2A. Art & Animation Direction (READ THIS — it fixes the #1 past problem)

Past projects looked janky because they tried to make code-built primitives look realistic and animated them stiffly. This game fixes that by COMMITTING to a simple style that looks intentional. The rules below are not optional polish — they ARE the art plan.

### Visual style: FLAT LOW-POLY
- **Flat colors, simple geometry, cohesive palette.** No attempt at realism or detailed textures. Everything built from clean primitive shapes with flat, confident colors.
- **Consistency is everything** — the raccoon, the city, NPCs, loot, UI all share the same flat low-poly language so it reads as a deliberate STYLE, not a limitation.
- **Black cartoon outlines: OPTIONAL, not required.** A toon/cel outline (black edges) would push it toward a cartoon look, but it requires custom OUTLINE SHADERS which are finicky and can cost web performance. **Do NOT block on this.** Build in clean flat low-poly first; a toon-outline shader can be added later as a polish pass IF it proves easy and performant. The game must look good and ship WITHOUT it.
- **Strong silhouettes + iconic features do the heavy lifting.** A raccoon is instantly recognizable from its mask + striped tail + shape — nail those few iconic features and simple geometry reads clearly as "raccoon." Same for enemies (animal control = uniform/net silhouette; dog = dog shape). Recognizable shapes > detail.
- **Confident color palette** — strong, harmonious colors make simple shapes look polished. Pick a cohesive palette for the whole game.
- **Chunky-cute proportions welcome** — slightly exaggerated, toy-like proportions (bigger head, expressive shape) add charm and hide simplicity. Cute reads as intentional.

### Animation: SNAPPY, STYLIZED, JUICE-BASED (not realistic)
Realistic limb-by-limb animation on primitives looks stiff — that was the past problem. Instead:
- **Squash & stretch** — the single highest-impact technique. Squash on landing, stretch on jumping/dashing, a little squash on grabbing loot. This alone makes a simple character feel alive. Use it everywhere.
- **Whole-body motion over limb detail** — a bob while walking, a lean into runs, a tilt when turning, a wiggle of the tail, a crouch-squish when sneaking. Simple transforms on the whole body sell "alive" far better than trying to animate individual legs realistically.
- **Snappy & exaggerated, NOT smooth-realistic** — fast, springy, punchy motion reads as a stylistic choice; slow realistic motion on primitives reads as broken. Bias every animation toward quick and bouncy.
- **Signature moments get extra juice** — the loot-grab snatch, the dart-through-a-gap escape, the "bagged" catch, the bank/"haul confirmed" — punch these up with scale pops, quick anticipation, and particles.

### Game feel / juice (covers a multitude of sins)
- Particles, small screen shake, pop/scale effects on actions, satisfying grab/bank feedback. Good FEEL makes simple visuals feel great to PLAY — players forgive simple graphics when the game is juicy. Budget real attention here; it's not optional polish, it's core to the game not feeling cheap.

### The rule
Do not try to make primitives look realistic or animate them lifelike — that's what looked janky before. Make them look intentionally simple, clean, cute, and snappy. A cohesive flat low-poly game with squashy, juicy animation looks GOOD; a "realistic raccoon made of boxes" looks bad. Commit to the style.

## 3. The Raccoon (player character)
- A third-person raccoon in the flat low-poly, chunky-cute style (Section 2A): simple geometry, but nail the iconic silhouette — the mask, the striped tail, the shape — so it reads instantly as a charming raccoon. Reuse the proven third-person controller + camera. Animate it snappy and squashy (bob, tail wiggle, crouch-squish on sneak), NOT realistically.
- **Movement:** WASD + mouse-look, third-person. Sneaking should feel nimble and fun (raccoons are quick and scrappy).
- **Sneaking:** a crouch/sneak mode (slower, quieter, harder to detect) vs. normal move (faster, louder/more visible). Core stealth verb.
- **Traversal (scoped — see below):** the ability to climb fences, crawl through holes/gaps, and clamber onto/over things — a raccoon's signature. **v1 scope:** implement a few KEY traversal interactions well (e.g. climb-over-fence at marked spots, crawl-through-gap at marked spots, hop onto low objects) rather than full free-form climbing everywhere. Marked/contextual traversal points are far more finishable than free climbing and still deliver the raccoon fantasy. Expand later.
- **Carry capacity:** the raccoon can hold a limited amount of unbanked loot (upgradeable). Fuller = higher stakes.

## 4. Stealing & Loot (the collecting core)
- **Loot sources:** trash cans (rummage — a brief interaction), items lying around (grab), specific "steal" spots (a picnic, an open garage, a porch). Some loot is out in the open (risky), some tucked in hidden/hard-to-reach spots (safer but needs traversal to reach).
- **Loot rarity tiers** (CENTRAL to the fun): Common → Uncommon → Rare → Legendary (e.g. common = half-eaten sandwich/bottle cap; legendary = a dropped wallet, a shiny watch, a rare collectible). Rarer loot is worth more, spawns less often, and often sits in riskier/harder-to-reach spots. The thrill of spotting a rare item is the hook.
- **Unbanked vs. banked:** loot you're carrying is unbanked (losable). Loot you've confirmed at base is banked (safe — counts toward money + collection).
- **Value/money:** each loot item has a value. Banked value = your spendable money AND your collection progress.

## 5. Enemies & Detection (the stealth tension)
Three threat types, escalating:
- **People (civilians):** wander the city. If they spot the raccoon (especially doing something suspicious), they raise alarm / call animal control / chase briefly. Lowest threat individually.
- **Dogs:** more dangerous — they detect by proximity/sight, chase faster, and are harder to escape. Some are chained/fenced (a hazard to avoid), some roam.
- **Animal Control:** the real threat — actively patrols, and once alerted, hunts the raccoon. Getting caught by animal control = you're bagged (lose unbanked loot + escape minigame).
- **Detection system (keep readable):** enemies have a vision/awareness (a cone or radius); sneaking reduces detection, cover/hiding breaks it. A clear visual indicator of your detection state (hidden / suspicious / spotted / chased) — readability is essential for stealth to feel fair. Getting spotted escalates: suspicion → search → full chase.
- **Losing pursuers:** break line of sight, use hiding spots (dumpsters, bushes, under cars), or traversal (dart through a gap a dog can't fit through — a satisfying raccoon-specific escape) to lose heat and return to sneaking.

## 6. Getting Caught & The Escape Minigame
- **Caught while carrying unbanked loot** (animal control bags you) → you LOSE all unbanked loot → cut to the **escape minigame**.
- **Escape minigame (quick, self-contained):** you're in the animal control truck/pound and have to break out — e.g. a small stealth/puzzle sequence: pick/wiggle the cage lock, sneak past a sleeping officer, find the gap in the fence, time your move past a patrol. Short and tense (a minute or two), with a satisfying "you're free!" payoff. Succeed → back to base empty-handed. (Keep it simple and self-contained for v1 — one or two escape scenarios, not a whole second game.)
- **This makes failure fun**, not just punishing — a mini-adventure instead of a "game over" screen. It's part of the game's personality.

## 7. The Base (home / hub)
- Your den/hideout — a safe zone (no enemies).
- **Bank/confirm loot:** bring unbanked loot here to make it permanent.
- **Upgrades shop:** spend banked money on upgrades (Section 8).
- **Collection display:** view your completed collection (Section 9) — ideally displayed in/around the den (decorate your hideout with your finds — a satisfying visual home for the collection).
- **Head out:** launch into the city for another run.

## 8. Upgrades (spending money — progression)
Spend banked money on upgrades that improve runs (real gameplay effects):
- **Bigger pockets / capacity:** carry more unbanked loot per run (higher risk/reward).
- **Better sneaking:** quieter, smaller detection radius.
- **Better traversal:** climb faster, reach new spots (opens up new loot), squeeze through more gaps.
- **Speed / stamina:** faster movement or sprint for escaping.
- **Gadgets (optional, later):** distractions (knock over a can to lure a guard), a brief speed boost, etc.
- Upgrades gate access to better loot areas (e.g. better climbing reaches rooftop loot), giving a sense of growing power.

## 9. The Collection (the completionist hook — YOUR favorite)
- Beyond raw money, loot feeds a **collection** to complete: a gallery/log of all the unique items you can find in the city (owned vs. locked/silhouetted, by rarity, completion %).
- Chasing the rare/legendary items to complete the collection is a core long-term driver (the "gotta find them all," exactly the pleasure the designer loves).
- Displaying finds in the den makes the collection tangible and rewarding.

## 10. Missions (from other animal characters)
- Around the city (or at base) you meet **other animal NPCs** (other raccoons, a cat, a pigeon, etc.) who give **missions**: e.g. "steal 3 shiny things from the east yards," "grab the sausages from the butcher without getting caught," "reach the rooftop stash." 
- **Rewards:** money, rare loot, or upgrades — reasons to take on specific challenges beyond free-roaming theft.
- **v1 scope:** a small set of simple missions (fetch/steal-specific-thing/reach-a-place objectives) — NOT a deep branching quest system. Enough to add direction and variety; keep the logic simple (objective + reward + completion check).

## 11. The City (the map)
- A **bounded city neighborhood** (NOT a giant open world — the key scope-saver): streets, backyards, alleys, trash areas, a few buildings/rooftops, fences, and the props/cover that make stealth work.
- Big enough to explore and feel like a real neighborhood to prowl; small enough to build and populate well. Think "a few blocks," not "a whole city."
- **Designed for stealth + traversal:** cover (dumpsters, bushes, cars), traversal points (climbable fences, crawl gaps, low walls), loot spots (trash, yards, porches), and enemy patrol routes woven through it.
- **Base (den) is part of the map** — sneak from the city back to it to bank loot (the extraction destination).
- Can expand to more areas/neighborhoods post-launch; v1 is one well-crafted neighborhood.

## 12. Juice / Game Feel
- **Grabbing loot:** a satisfying snatch (item pops into your stash, a little counter tick, rarer items get a bigger flourish — the rare-item thrill).
- **Sneaking tension:** clear detection-state feedback (calm → suspicious → spotted → chased), maybe a subtle music/vignette shift as heat rises.
- **Near-miss escapes:** darting through a gap as a dog skids to a stop = a signature satisfying moment; reward it with feedback.
- **Banking loot:** a rewarding "haul confirmed!" moment at base (the payoff for a successful run — this is the dopamine beat of the extraction loop; give it weight).
- **Getting caught:** a comedic-but-tense bagged animation into the escape minigame (personality, not just failure).
- **Escape success:** a triumphant "free!" beat.
- **Collection/den:** a satisfying "new item collected!" and the den visibly filling up with your finds.

## 13. Definition of Done (Phase 1 — SHIP THIS)
DONE when:
- [ ] Third-person raccoon with movement, mouse-look camera, and a sneak/crouch mode that reduces detection.
- [ ] A few key traversal interactions work at marked spots: climb over a fence, crawl through a gap, hop onto low objects.
- [ ] A bounded city neighborhood to prowl, with cover, loot spots, traversal points, and enemy patrol routes.
- [ ] Loot can be stolen (trash/items/spots), with rarity tiers; carried loot is "unbanked."
- [ ] Enemies exist — at least people/civilians, dogs, and animal control — with a readable detection system (vision/awareness, sneaking reduces it) and escalation (suspicious → spotted → chase).
- [ ] The extraction loop works: bank loot at base to make it permanent; get caught with unbanked loot = lose it.
- [ ] Getting caught by animal control triggers a quick, self-contained escape minigame; succeeding returns you to base empty-handed.
- [ ] A base/hub: bank loot, spend money on upgrades, view collection, head out.
- [ ] At least a few real upgrades that change gameplay (capacity, sneaking, traversal, speed).
- [ ] A collection screen/log (owned vs locked, rarity, completion %) that banked loot fills.
- [ ] At least a few simple missions from animal NPCs with rewards.
- [ ] Local save: banked money, collection, upgrades, and progress persist between sessions.
- [ ] Juice: satisfying loot-grab, readable detection states, a rewarding bank/"haul confirmed" moment, and the caught→escape flow.
- [ ] Art direction actually followed (Section 2A): cohesive flat low-poly style, strong raccoon silhouette, and SNAPPY squash-and-stretch / whole-body animation (not stiff realistic animation). The game should look intentionally stylized, not janky.

**When all boxes are checked, the game is shippable. STOP adding features and ship it.**

## 14. Build Plan (chunks — TEST EACH BEFORE THE NEXT PROMPT)
Build in order; PLAY-TEST each chunk before the next prompt. This is what gets it finished.

**Chunk 1 — Raccoon + city + stealing + banking (the core loop):**
Third-person raccoon (move, sneak, camera), a bounded test neighborhood with cover, loot you can steal (with rarity) into an unbanked stash, and a base where you bank it to make it permanent. No enemies yet — just prove the steal→carry→bank loop feels good. ESTABLISH THE ART DIRECTION HERE (Section 2A): commit to flat low-poly with a strong raccoon silhouette and snappy squash-and-stretch animation from the start, so the look is right from chunk 1 rather than patched on later. (Test: prowling, grabbing loot, and banking it feels good AND looks intentionally stylized, not janky.)

**Chunk 2 — Enemies + detection + getting caught + escape:**
Add people, dogs, and animal control with a readable detection/chase system; getting caught with unbanked loot loses it and triggers the escape minigame; escaping returns you to base. (Test: stealth is tense and fair, the risk/reward of carrying loot is real, catch+escape works.)

**Chunk 3 — Base systems: upgrades + collection + traversal depth:**
The upgrades shop (real gameplay upgrades), the collection screen/log filling from banked loot, and the key traversal interactions (fence climb, crawl gaps, hop-ups) fully working and possibly gated/enhanced by upgrades. (Test: spending money matters, the collection hook is satisfying, traversal feels good.)

**Chunk 4 — Missions + polish + save + juice:**
Animal-NPC missions with rewards, local save/persistence, and the full juice pass (loot-grab feedback, detection states, bank moment, catch/escape personality, collection/den satisfaction). (Test: the full loop — prowl, steal, risk, bank, upgrade, collect, do missions — is complete and satisfying, and persists between sessions.)

Four chunks. Test each. Do NOT run the next prompt until the current one works when you play it.

## 15. Explicitly OUT of Scope for Phase 1 (resist these!)
- **A giant open-world city** — one bounded neighborhood only (the #1 scope trap).
- **Free-form climbing everywhere** — marked/contextual traversal points instead (full free-climb is a huge system; defer).
- **Black cartoon outline / toon-cel shader** — NOT required for v1 (see Section 2A). Ship in clean flat low-poly first; add a toon-outline shader only later as an optional polish pass if it proves easy and web-performant. Do not block the project on it.
- **Multiplayer / online** — single-player only.
- **Deep branching quest/story system** — a few simple missions only.
- Deep NPC schedules / full city-sim simulation.
- Combat systems (this is stealth/evasion, not fighting — the raccoon avoids, doesn't fight).
- Hundreds of loot items (a solid set with rarity is plenty for v1).
- Sound/music (adds a lot of juice later; not required to ship).
- Mobile/touch controls.
- Anything not in the Definition of Done.

## 16. Why This One Fits You
- Built directly on your confirmed core joys: COLLECTING/STEALING rare things + a push-your-luck RISK/REWARD loop. The extraction "bank it or lose it" mechanic (your own invention here) is one of the most addictive structures in games and fuses perfectly with collecting.
- Real personality/charm (a raccoon vs. animal control) makes it fun to build and memorable to play.
- Scoped down from the open-world/free-climb instinct to something finishable (bounded neighborhood, contextual traversal, single-player) without losing the fantasy.
- Reuses proven tech (third-person controller, primitive art, code-only) — build risk is in content and stealth tuning, not scary new tech.

## 17. The One Rule
This exists to be FINISHED and SHIPPED. Its fun is the STEAL→BANK risk/reward loop + COLLECTING — protect that, and cut what bloats scope (giant city, free-climbing, missions-as-an-RPG, combat). Build in four tested chunks. When in doubt, CUT, don't add. A shipped raccoon heist game that nails the "bank it or lose it" thrill beats an unshipped open-world dream.

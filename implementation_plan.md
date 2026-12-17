# Zelva-Style 3D Tamil Story Animation & Minimal Video Showcase

Builds a complete 70.11-second, 1080×1920 vertical 3D animated film of the Tamil folk story (*"The Boy Who Sold a Stone for 100 Gold Coins"*) inside the sandbox using a **full human base-model modification workflow** for all 10 characters, paired with **Sculta** precision 3D props and village architecture, **`arjun988/blender-skills`** rigging, cinematography, and rich action/reaction choreography inside the **Zelva** cel-shaded pipeline, delivered on a minimal single-screen video showcase.

---

### User Review & Critical Decisions

> [!IMPORTANT]
> Per your revision, no characters are sculpted from scratch. All 10 cast members—including the Clever Boy and Greedy Merchant—are built by extensively modifying inspected existing human GLB base models while preserving useful base geometry and rigging.

- **Confirmed Decision 1 — Full Human Base-Model Modification for All 10 Characters**: Inspection of `CJ7MSD/animation` identified **6 human GLB bases** (`drawnlab-treasurer.glb`, `drawnlab-king.glb`, `drawnlab-planter.glb`, `drawnlab-sage.glb`, `drawnlab-official.glb` at ~150k–156k vertices each, plus `petrov.glb` at 20.3k vertices with a clean 24-bone humanoid armature inside `zelva-style-skill.zip`) and **5 animal GLBs** (`cow`, `deer`, `elephant`, `rhino`, `tiger`). All animal models are excluded. All 10 story characters are derived from the 6 human GLBs—selecting `drawnlab-treasurer.glb` as the lean base for the **Clever Boy**, `drawnlab-king.glb` as the broad base for the **Greedy Merchant**, and creating **8 distinct Tamil villagers** from modified variants of `drawnlab-planter.glb`, `drawnlab-sage.glb`, `drawnlab-official.glb`, `drawnlab-treasurer.glb`, and `petrov.glb`.
- **Confirmed Decision 2 — 8-Dimension Character Customization Pipeline**: Every base model is preserved for core limb/torso topology and extensively customized across **face & head shape**, **hairstyle & facial hair**, **body proportions**, **traditional Tamil clothing**, **Zelva cel-shaded materials & textures**, **story accessories**, **facial expressions**, and **unified rigging with articulated hand/finger gestures**.
- **Confirmed Decision 3 — High-Detail Sculta Props + `blender-skills` Framing & Acting**: Combines **Sculta** (`wrong-nebula/sculta` declarative polyhedral modeling with bevels, boolean cuts, watertight checks, and contact-graph validation) for intricate foreground props and Tamil village architecture (300+ scene objects) with **`arjun988/blender-skills`** workflows (`asset-optimization`, `rigging`, `animation`, `camera-cinematography`, `lighting`, `set-dressing`, `qa-review`).
- **Confirmed Decision 4 — Expanded Actions, Facial Expressions & Crowd Reactions**: Adds anticipation/overlap body acting, hand-to-prop interactions (tossing the stone, counting coins, slamming the counter), multi-beat facial expressions, and dedicated villager reaction cuts across all 17 shots.
- **Confirmed Decision 5 — Narration, Captions & Minimal Web Page**: Preserves your uploaded 70.11-second Tamil voiceover, exact 152-word `.srt` timing, burned-in Zelva yellow (`#F7C942`) `Noto Sans Tamil` Bold captions, synthesized score/SFX bed, and the single-screen 9:16 video player with one **Download Video** button.
- **Open Trade-Off — High Mesh Density vs. Sandbox Memory (2 vCPUs / 4 GB RAM)**: Because each DrawnLab base GLB ships at ~283k–290k triangles, the modification pipeline runs topology-preserving decimation (~25k–35k triangles per character) alongside Sculta QEM decimation for props before instancing, gated by multi-angle `qa-review` contact sheets prior to the full 1,683-frame render.

---

### 1. Overview & Core Concept

- **What It Does**: Adapts existing human 3D GLB bases into 10 unmistakably Tamil village characters, places them inside a dense Sculta-modeled South Indian market square and moonlit shop interior, animates every spoken line of the 70.11-second Tamil folktale with expressive actions and crowd reactions, renders `1080×1920` @ 24 fps via the Zelva pipeline, and serves the finished film in a distraction-free screening room.
- **Target Audience / Persona**: Creators and storytellers producing vertical 9:16 animated folklore shorts who want rich 3D detail, authentic cultural visual transformation, and expressive acting without bloated web UI clutter.
- **Key Value**: Achieves bespoke story casting by systematically transforming proven human base meshes rather than starting from zero or settling for mismatched default assets.

---

### 2. Inspected Base Models & 10-Character Cast Mapping

Inspection of the available GLBs determined the optimal base assignment so every character starts from compatible anatomy and silhouette:

| Story Role | Selected Human Base Model | Why Selected (Inspected Traits) | Key Structural & Visual Modifications |
|---|---|---|---|
| **1. Clever Tamil Boy** *(Hero)* | `drawnlab-treasurer.glb` | Slimmest frame (`width 0.54`, `depth 0.15`), clean upright stance, high-resolution surface mesh | Scaled to youthful `1.35m` (~4.5-head ratio); rounded cheeks, bright mischievous brow/eyes; tousled dark boyish hair; tucked white-and-ochre cotton veshti + simple tunic; bare feet; cloth sling & smooth beveled stone; custom smirk/wink/confident expressions + articulated hand rig for tossing/pointing |
| **2. Greedy Merchant** *(Antagonist)* | `drawnlab-king.glb` | Broadest, heaviest silhouette (`width 0.85`, `depth 0.46`), commanding torso mass | Crown, scepter, and royal cape removed; kept stocky `1.72m` build with rounded belly; heavy jowls, thick furrowed brows, curled handlebar mustache; gold-bordered silk vest/kurta, veshti, waist coin pouch, gold rings; greedy/squint/sleepless/furious/shamed expressions + coin-counting finger rig |
| **3. Village Elder** | `drawnlab-sage.glb` | Robed upright posture (`width 0.59`), naturally suited to draped elder garments | Trimmed fantasy robe fringes into draped white cotton veshti & shoulder *angavastram*; sculpted white hair knot & trimmed beard; hollowed cheeks, kindly crow's-feet expression; carved Sculta walking staff & brass betel box |
| **4. Spice Stall Vendor** | `drawnlab-sage.glb` *(Variant B)* | Re-proportioned torso and broadened shoulders (`1.66m`) | Reshaped jawline and fuller cheeks; tied cloth *thalappagai* (turban), neat mustache, earthy terracotta tunic + waist apron; carrying woven spice tray & brass scoop; animated leaning/whispering reactions |
| **5. Village Potter** | `drawnlab-planter.glb` | Sturdy working build (`width 0.61`), grounded stance | Stripped original planter gear; muscular forearms, square jaw, curly cropped hair + stubble; clay-stained indigo lungi & sleeveless cotton vest; Sculta clay water pot under arm; gasping/pointing crowd reactions |
| **6. Woman Basket Seller** | `drawnlab-planter.glb` *(Variant B)* | Re-proportioned shoulders/hips/waist via lattice (`1.56m`) | Softened jaw/brow/cheekbones; braided hair bun with jasmine garland; draped mustard-and-crimson Tamil cotton saree with pleated pallu & bangles; balanced woven bamboo basket prop; nudging/gossiping/laughing reactions |
| **7. Silk & Grain Neighbor** | `drawnlab-official.glb` | Tall, tidy vertical silhouette (`width 0.62`) | Reworked official collar into crisp ivory silk shirt + bordered veshti & folded shoulder cloth; rounded spectacles, neat parted hair, trimmed mustache; holding Sculta brass ledger clip; skeptical/amazed reaction beats |
| **8. Woman Water-Bearer** | `drawnlab-official.glb` *(Variant B)* | Slimmed waist and tapered limbs (`1.58m`) | Reshaped oval face, expressive arched brows, long dark braid; teal-and-gold border saree, forehead *bindi*, brass anklets; carrying Sculta beaten-brass *kudam* water pot; startled gasp & amused laugh cuts |
| **9. Curious Village Youth** | `petrov.glb` | Pre-rigged 24-bone humanoid armature (`20.3k` verts, `1.76m` scaled down to `1.54m`) | Removed Soviet cap/uniform geometry; reshaped cheekbones, nose, and messy youth hair; dressed in rolled-sleeve cotton shirt & tucked plaid lungi; carrying cloth bundle; animated peeking and laughing reactions |
| **10. Town Watchman / Shop Bystander** | `petrov.glb` *(Variant B)* | Pre-rigged 24-bone humanoid armature (`1.75m` broadened chest/jaw) | Broadened shoulders and strong square jaw; thick mustache & tied turban; khaki-ochre tunic, leather belt, and wooden baton; standing by shop archway reacting to chase and punchline |

---

### 3. User Experience & Visual Design

- **Key User Flows**:
  1. **Immediate Showcase State**: Opening the app loads a centered obsidian-framed `9:16` video theater displaying `final.mp4` with native playback, scrubbing, audio, and fullscreen controls, plus a single **Download Video** button below.
  2. **Playback & Verification**: Users review the 70.11s film with synchronized word-by-word Tamil captions, score, and SFX at full `1080×1920` resolution.
  3. **One-Click Download**: Clicking **Download Video** saves the rendered MP4 (`zelva-tamil-story.mp4`) directly to the user's device.
- **Visual Identity & Theme**:
  - *Aesthetic Direction*: Ultra-minimal nocturnal screening theater matching the Zelva palette—zero navigation bars, zero sidebars, zero status tickers.
  - *Color Palette & Mood*: Deep midnight canvas (`--background: #10122A`), elevated theater frame (`--surface: #1E2352`), crisp off-white primary ink (`--foreground: #F8FAFC`), muted helper labels (`--muted: #94A3B8`), and a single high-contrast Zelva gold CTA (`--accent: #F7C942` with `#1E1A2A` ink).
  - *Typography & Hierarchy*: `Plus Jakarta Sans` for crisp UI labels; `Noto Sans Tamil` Bold burned into the video lower-middle safe zone (`#F7C942`, thick `#1E1A2A` ink outline, drop shadow).
  - *Component Styling & Layout*: Single centered `aspect-[9/16]` (`max-h-[78vh]`) video frame with hairline slate-navy border (`1px`), rounded outer bezel, and one primary **Download Video** button below.
- **Interactive Feedback & Motion**: 150ms button elevation (`cubic-bezier(0.16, 1, 0.3, 1)`), smooth byte-range scrubbing, and an inline retry trigger only if the video fails to load.

---

### 4. Key Product Decisions & Trade-Offs

- **Decision 1 — Full Base-Model Modification vs. Scratch Sculpting**:
  - *Chosen Approach*: Preserve base mesh topology and `petrov.glb`'s 24-bone rig as the shared skeletal foundation, applying automated Blender Python mesh surgery (hat/crown removal, lattice proportion warping, facial feature sculpting, separate draped Tamil cloth layers, hair/mustache meshes, decimation to ~25k–35k tris, and weight transfer + added finger/facial bones) across all 10 human bases.
  - *Why*: Respects your requirement to modify suitable existing human GLBs rather than sculpting from scratch, while ensuring none of the 10 characters look like unedited clones or mismatched fantasy officials.
  - *Alternatives Considered*: Scratch sculpting hero characters (rejected by user) or dropping unmodified GLBs into the scene (breaks story believability).
- **Decision 2 — Sculta Precision Props & Architecture + `blender-skills` Cinematography**:
  - *Chosen Approach*: Model intricate architectural kits and hero props in `sculta-3d` (`Sculta-Pipe` bevels, booleans, arrays, watertight & contact-graph linting, LSCM UVs, multi-part `.glb` export)—including carved veranda pillars, stone arches, tiered terracotta roof tiles, hanging brass balance scales, 100 beveled gold coins & clasp chest, velvet stone cushion, bullock cart, clay pots, spice bowls, oil lamps, and cobblestones (300+ scene objects). Assemble, cel-shade (Zelva 2-band shader + `#1E1A2A` ink hulls), light, and frame in Blender following `arjun988/blender-skills` (`camera-cinematography`, `set-dressing`, `lighting`, `qa-review`).
  - *Why*: Delivers razor-sharp close-up prop geometry and cohesive depth framing (foreground/midground/background) without hand-coding raw vertices.
  - *Alternatives Considered*: Basic primitive placeholders in Blender (lacks high-detail framing quality).
- **Decision 3 — Unified Rigging, Finger Articulation & Dual Expression System**:
  - *Chosen Approach*: Fit the 24-bone humanoid rig onto all 8 static DrawnLab variants (and reuse `petrov.glb`'s rig on the remaining 2), extend every hand with thumb/index/grip finger bones + IK targets (`bs.ik`), and drive expressions via both swappable Zelva drawn face cards (`neutral`, `smirk`, `doubt`, `greedy`, `shock`, `exhausted`, `rage`, `laugh`, `shame`, `blink`) and brow/jaw/mustache bone offsets.
  - *Why*: Enables nuanced prop handling (pinching coins, holding the stone, waving fists) and punchy comedic reactions that survive tight 85–135mm close-ups.
  - *Alternatives Considered*: Stiff mitt hands without finger articulation (ruins coin-counting and stone-reveal inserts).
- **Decision 4 — Multi-Pass QA Contact-Sheet Gate**:
  - *Chosen Approach*: Inspect Sculta `--render quad` previews for hero props, character turnaround sheets verifying all 10 modified designs, and multi-shot Blender `qa-review` contact sheets across all 17 shots before launching the 1,683-frame full render.
  - *Why*: Catches silhouette, clipping, lighting-band, or facial-card alignment issues before investing 2-vCPU render time.

---

### 5. Technical Architecture & Data Strategy *(Technical Reference)*

- **Production Pipeline & Component Flow**:

```
┌─────────────────────────────────────────────────────────────────────────┐
│               BASE-MODEL MODIFICATION & 3D PRODUCTION                   │
│                                                                         │
│  ┌──────────────────────┐   ┌──────────────────────┐                    │
│  │ 6 Inspected Human    │   │ Sculta Prop & Set    │                    │
│  │ GLB Bases            │   │ Forge (sculta-3d)    │                    │
│  │ • 5 DrawnLab human   │   │ • Carved shop/arches │                    │
│  │   models + petrov    │   │ • Brass scales/coins │                    │
│  │ • Decimate & strip   │   │ • Stone/cushion/pots │                    │
│  │ • Reshape face/body  │   │ • Watertight + lint  │                    │
│  │ • Add Tamil clothes, │   └──────────┬───────────┘                    │
│  │   hair, accessories, │              │                                │
│  │   finger/face rigs   │              │                                │
│  └──────────┬───────────┘              │                                │
│             └──────────────┬───────────┘                                │
│                            ▼                                            │
│  ┌─────────────────────────────────────────────────┐                    │
│  │ Blender Scene Assembly & Zelva Shading          │                    │
│  │ - All 10 customized Tamil characters + 300+     │                    │
│  │   Sculta/village props dressed in 3 depth planes│                    │
│  │ - Zelva 2-band cel shader + inverted ink hulls  │                    │
│  │ - Motivated lenses (24mm/50mm/85mm/135mm)       │                    │
│  │ - Rich acting, hand gestures & crowd reactions  │                    │
│  └─────────────────────────┬───────────────────────┘                    │
│                            ▼                                            │
│  ┌─────────────────────────────────────────────────┐                    │
│  │ QA Review Gate (Turnarounds + 17-Shot Stills)   │                    │
│  └─────────────────────────┬───────────────────────┘                    │
│                            ▼ (Approved Stills)                          │
│  ┌─────────────────────────────────────────────────┐                    │
│  │ Full Render (1,683 frames) + FFmpeg Compositor  │                    │
│  │ - 1080×1920 @ 24fps + Noto Sans Tamil captions  │                    │
│  │ - Tamil voiceover + ducked folk score & SFX     │                    │
│  └─────────────────────────┬───────────────────────┘                    │
└────────────────────────────┼────────────────────────────────────────────┘
                             │ Outputs final.mp4
                             ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   MINIMAL WEB SHOWCASE (Port 3000)                      │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ Nocturnal Theater View                                            │  │
│  │  • Centered 9:16 Video Player (Accept-Ranges byte-seek streaming) │  │
│  │  • Single Primary CTA: "Download Video" (final.mp4 attachment)    │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

- **17-Shot Action, Facial Expression & Reaction Choreography**:
  - *Shot 1 (0.05–4.93s)*: 28mm low-angle market reveal; modified Boy holds the beveled stone forward with splayed fingers and confident smirk while foreground Sculta spice bowls frame the Merchant eyeing his gold stacks.
  - *Shot 2 (5.33–8.46s)*: 85mm push-in across Sculta velvet cushion and flickering brass lamp; warm rim light hits the stone facets against deep navy shadows.
  - *Shot 3–4 (8.89–15.70s)*: 24mm crane through carved columns and bustling market stalls where all 8 modified villagers converse and carry pots/baskets; Boy hops onto the shop step as Merchant leans lazily over his ledger.
  - *Shot 5–7 (16.04–31.20s)*: 50mm/85mm shot-reverse-shot; Boy taps his temple and leans in ("turns to gold at night!"), Merchant squints skeptically then throws head back laughing, Boy flips empty pockets with a calm shrug while Villagers #3–#6 crane closer in reaction cutaways.
  - *Shot 8 (31.60–35.63s)*: Insert + reaction cut; Merchant's ringed fingers eagerly slide 100 Sculta gold coins forward and snatch the stone while bystanders gasp and nudge each other.
  - *Shot 9–10 (36.00–42.05s)*: Cool moonlit navy room + warm oil lamp; Merchant paces nervously, wipes sweat, checks sandglass, and leans nose-to-stone until golden morning light exposes the plain gray stone—switching his face card from wide-eyed hope to jaw-dropped shock.
  - *Shot 11–13 (42.44–53.88s)*: 35mm tracking chase past stalls and startled townsfolk; Merchant charges waving fists, Boy sidesteps smoothly behind a Sculta cart, raises one finger with a cheeky grin ("I never said *when*!"), and rapid 85mm reaction cuts show the 8 villagers bursting into laughter.
  - *Shot 14–16 (54.21–66.19s)*: Boy steps forward firmly, pointing at the Merchant's rigged brass balance scales; Merchant freezes, shoulders slump, mustache droops in shame as villagers nod in silent judgment.
  - *Shot 17 (66.52–70.11s)*: 28mm sunlit village road framed by stone archways and trees; Boy strolls away casually tossing another stone into the air.
- **Audio, Caption & Showcase Mapping**:
  - Cuts align 2 frames ahead of the 17 `.srt` sentence starts; 2–3 word Tamil caption bursts (`Noto Sans Tamil` Bold, `#F7C942`, `#1E1A2A` outline) sync to all 152 spoken words over a ducked (`-16 dB`) synthesized score and story SFX (coin clinks, crickets, dawn chime, angry footsteps, crowd laughter).
  - The web app renders only the centered `9:16` HTML5 video player (with `Accept-Ranges` byte-seek support and clean error retry) plus the single **Download Video** button.

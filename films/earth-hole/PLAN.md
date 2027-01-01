# PLAN.md — Steel Ball Through Earth (Malayalam 3D What If Short)

**Topic:** What if you dropped a steel ball through a hole drilled straight through Earth?
**Voice:** Malayalam (`edge-tts`, `ml-IN-MidhunNeural`, 48 kHz mono `voice.wav`). Universal physics topic — no regional theme.
**Captions:** Malayalam (`Noto Sans Malayalam Bold`, 1–2 words per group, verified via `dump-layout` and visual HarfBuzz shaping check).
**Target length:** 40.0 seconds (`1200` frames at `30` fps, `1080×1920` vertical 9:16).
**View rule (`LOOK.md`):** `40 / 1.6 = 25.0` → **25 fresh evidence views** across 40 s (aim ~1 new fact/reveal every 1.6 s, zero camera rest > 2.5 s).

---

## 1. Verified Physics & Sources

| Quantity | Value | Source |
|---|---|---|
| Earth mean radius $R$ | $6{,}371\text{ km}$ ($6.371 \times 10^6\text{ m}$) | NASA Earth Fact Sheet / standard reference |
| Uniform-density tunnel (one-way) | $42\text{ min } 12\text{ s}$ ($2{,}532\text{ s}$) | $t = \pi\sqrt{R/g} = \pi\sqrt{6.371\times 10^6 / 9.81} \approx 2532.4\text{ s}$ |
| Uniform-density peak speed (center) | $7.9\text{ km/s}$ | $v_{\max} = \sqrt{gR} \approx 7.906\text{ km/s}$ (limiting case) |
| **Real Earth (PREM) tunnel (one-way)** | **$38\text{ min } 11\text{ s}$** | Alexander R. Klotz, *"The Gravity Tunnel in a Non-Uniform Earth"*, *American Journal of Physics* 83, 231 (2015), arXiv:1308.1342 |
| **Real Earth (PREM) peak speed (center)** | **$9.9\text{ km/s}$** | Klotz (2015) — denser iron core raises gravity to ~110% near core-mantle boundary before falling to $0$ at center |
| Kola Superdeep Borehole (SG-3) | $12{,}262\text{ m}$ ($12.26\text{ km}$, ~0.19% of $R$), ~180–200 °C | Borehole SG-3 record (depth check: $12.26 / 6371 = 0.00192$) |
| Inner core temperature | ~5,000–6,000 °C | Geophysical estimate |
| Gravity at exact center ($r = 0$) | $0\text{ m/s}^2$ | Shell theorem — symmetric mass pulls equally in all directions |

### Limiting Case Check
- If Earth were uniform density, $g(r) = g_0 (r/R)$, giving simple harmonic motion $\ddot{r} = -(g_0/R)r$ with half-period $t_{1/2} = \pi\sqrt{R/g_0} \approx 42\text{ min }12\text{ s}$ and peak speed $v_{\max} = \sqrt{g_0 R} \approx 7.91\text{ km/s}$.
- Because Earth's dense iron-nickel core concentrates mass inward (PREM), $g(r)$ peaks near $10.7\text{ m/s}^2$ at the core-mantle boundary (~2,900 km depth) rather than dropping linearly, shortening transit time to **38 min 11 s** and raising peak speed to **9.9 km/s**.

### Explicit Idealized Assumptions (Labeled & Spoken)
This film visualizes an **idealized model**:
1. Airless vacuum tunnel (no air drag, which would otherwise slow the ball to terminal velocity in seconds).
2. Heat-proof lined shaft (real inner core is ~5,000–6,000 °C and destroys rock/steel).
3. Pole-to-pole straight axis / non-rotating frame (no Coriolis wall scrape).
4. Layer thicknesses in the cutaway Earth view are slightly exaggerated at the crust (`0.96` vs real `0.994`) so the crust band stays readable at wide scale.

---

## 2. Malayalam Narration Script (Draft — Locked After `edge-tts` Word Timings)

1. **Hook (0–4 s):** ഭൂമിയുടെ ഒരറ്റം മുതൽ മറ്റേ അറ്റം വരെ ഒരു തുളയിട്ട് ഒരു സ്റ്റീൽ ബോൾ ഇട്ടാൽ എന്ത് സംഭവിക്കും?
2. **Drop & travel (4–8 s):** കൈയിൽ നിന്ന് അത് വീഴുന്ന നിമിഷം തന്നെ… അതിന്റെ യാത്ര ആരംഭിക്കുകയായി.
3. **Kola reality check (8–12.5 s):** മനുഷ്യൻ കുഴിച്ച ഏറ്റവും ആഴമുള്ള കുഴി വെറും 12 കിലോമീറ്ററാണ്.
4. **Assumptions & crust/mantle (12.5–18 s):** വായു ഇല്ലാത്ത, ചൂട് താങ്ങുന്ന ഒരു തുരങ്കം സങ്കൽപ്പിക്കൂ! 35 കിലോമീറ്റർ കഴിഞ്ഞ് അത് മാന്റിലിലേക്ക് കടക്കുന്നു.
5. **Dense core gravity rise (18–23.5 s):** ഭാരം കൂടിയ ഇരുമ്പ് കാമ്പ് കാരണം, ഗുരുത്വാകർഷണം ആദ്യം വർദ്ധിക്കും!
6. **Center peak & zero g (23.5–29 s):** കേന്ദ്രത്തിൽ എത്തുമ്പോൾ വേഗം സെക്കൻഡിൽ ഏതാണ്ട് 10 കിലോമീറ്ററാകും. അവിടെ ഗുരുത്വാകർഷണം പൂജ്യമാണ്!
7. **Momentum & far side (29–35 s):** എന്നാലും ആ വേഗം അതിനെ മറുഭാഗത്ത് എത്തിക്കും. 38 മിനിറ്റ് 11 സെക്കൻഡിനു ശേഷം!
8. **Oscillation payoff (35–39.5 s):** ആരും പിടിച്ചില്ലെങ്കിൽ… അത് വീണ്ടും താഴേക്ക് വീണുകൊണ്ടേയിരിക്കും.

*(Final word boundaries will come straight from `edge-tts` `WordBoundary` events in `voice-words.json` — `film.json` will be built strictly from those real timestamps.)*

---

## 3. Visual Architecture & Shots (Continuous Story + 25 Views)

- **Shot 0 — Surface Ground & Person Dropping Ball (`k = 0`, 0.0–8.0 s, `f0–f239`)**
  - Sunlit daylight grassy clearing (`kloofendal_48d_partly_cloudy_puresky` HDR + `leafy_grass` + `grass_medium_01` tufts) around a reinforced `concrete_layers_02` circular bore collar cut into `excavated_soil_wall` strata (`ground.blood` section).
  - Full clothed person (`MakeHuman hm08`, `male_casualsuit01` + `denim_fabric` weave + `shoes04`, shoes grounded at `y = 0.0`) standing firmly at the collar edge, left articulated hand (`human.blood`) holding the gleaming chrome steel ball directly over the shaft.
  - Dust puffs (`puff`) drift off the rim; brass speed `gauge` (`0 km/s`) and `clock` (`0:00`) sit on a concrete pedestal by the collar.
  - **Frame 0:** Person + outstretched hand gripping the steel ball right over the gaping dark shaft — immediate visual question!
  - Hand opens (`Pose.Grip` → `Pose.Palm`) around `t = 4.2 s` (`f126`, aligned to actual Malayalam drop word!), ball slips free with a metallic release cue, falls cleanly into the bore, kicking a brief dust puff; camera dives straight down the concrete collar chasing the falling ball into darkness!

- **Shot 1 — Upper Shaft & Kola Depth Comparison (`k = 1`, dissolve at `f240`, 8.0–15.0 s, `f240–f449`)**
  - Vertical cutaway rock-and-soil trench (`concrete_layers_02` → `excavated_soil_wall` → `rock_face_03`), steel casing rings rushing upward past the speeding steel ball!
  - Luminous depth marker bar (`bar` from `markers.blood`) marks the **Kola Superdeep 12 km** limit as the ball blows straight past it; glowing dust/heat sparks streak upward around the rim.
  - Explicit vacuum/heat-shield cutaway rings visually show the idealized insulated tunnel wall.

- **Shot 2 — Planetary Cutaway Descent: Crust → Mantle → Outer Core → Inner Core → Center (`k = 2`, dissolve at `f450`, 15.0–29.5 s, `f450–f884`)**
  - Full layered Earth cutaway (`planet.blood` + `core.blood` + NASA Blue Marble 2004 + `rock_face_03` + procedural magma emission maps) with a **straight pole-to-pole drilled cylindrical shaft** cut right down the vertical axis.
  - Camera tracks the gleaming steel ball as it transitions from dark crust → glowing orange mantle (`35–2,900 km`) → bright molten outer core (`2,900–5,150 km`) → incandescent inner core center (`6,371 km`).
  - Side-by-side animated brass `gauge` needle climbs past **10 km/s** (labeled scale: `0 / 5 / 10` km/s, peaking at `9.9 km/s`!) and brass gravity-vector `bar` arrow **grows stronger** entering the outer core (~1.1 g!), then shrinks to **zero** right at the center (`r = 0`)!
  - Subtle heat embers (`scatter_arc`) shimmer behind the shield walls; camera whips into a tight center pass as the ball hits peak velocity (`~f760`)!

- **Shot 3 — Deceleration, Far-Side Emergence & Endless Oscillation (`k = 3`, dissolve at `f885`, 29.5–40.0 s, `f885–f1199`)**
  - Camera travels straight up the far-side tunnel chasing the ball as it slows against rising-then-constant gravity (`bar` flips direction, pointing *back* toward Earth's center!).
  - Brass `clock` advances to **38:11** as the ball emerges through the **far-side surface collar**, rises to an exact momentary stop (`v = 0.0`, `f1030`) flush with the opposite surface rim, hangs for a breathless beat, then **reverses and drops straight back down** into the shaft (`f1060–f1199`) — looping right back into the premise!

### Planned 25 Evidence Views (`film.json` `"views"`, finalized after real `voice.wav` timings)
`[0, 36, 78, 120, 162, 204, 246, 294, 342, 390, 444, 492, 540, 588, 636, 684, 732, 780, 828, 876, 924, 972, 1020, 1068, 1128]`
*(Adjusted exactly to spoken Malayalam word cues and real contact/reversal frames once `voice-words.json` is generated.)*

---

## 4. Sound Design Plan (`sounds.csv`)
- Mix target: **−18 LUFS integrated**, true peak **≤ −1.0 dBTP**.
- `voice.wav` automatically ducks SFX via `sound.blood`.
- Key cues:
  - `f0–f15`: subtle surface wind swell (`swell` / `sizzle` low gain) + collar rumble anticipation.
  - Hand release contact (`~4.2 s`): crisp metallic `impact` / `crack` snap.
  - Shaft entry drop: falling `whoosh` + concrete-chamber `rumble`.
  - Kola 12 km pass: brief `hit` ping + `whoosh` rush.
  - Mantle / Outer Core heat zone: rising low `swell` + `sizzle` thermal crackle.
  - Center peak (`9.9 km/s`): punchy `burst` + high-speed `whoosh` Doppler sweep.
  - Far-side deceleration & zero-speed apex: fading `rumble`, quiet silence beat (`v = 0`).
  - Reversal plunge: fresh downward `whoosh` + deep `impact`/`rumble` loop.

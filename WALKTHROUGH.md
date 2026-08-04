# Pickaxe Consistency Harness — Walkthrough

How a seed-locked character kit was built, measured, and broken — and what the
breakages teach.

This document accompanies the harness (`pickaxe_flux2_klein_mascot_API.json`) and
its README. It is a **harness**, not a canvas workflow: the JSON is API-format and
will not drag onto the ComfyUI graph. That is stated up front because it is a
feature of the approach — a script-driven prompt is byte-checkable against the last
run, which is the entire point of what follows.

---

## 1. The measured claim

Re-running this harness unchanged, on **the same machine**, reproduces the stored
reference image with a **mean absolute difference of 0.0000**. Bit-identical. Not
"close enough", not "consistent-looking" — the same pixels.

That was measured on 2026-07-28 by regenerating the locked base with an unchanged
prompt and differencing it pixel-wise against the reference on disk.

**Scope, stated honestly.** One machine, one weights file, full precision
(RTX 5070 Ti 16GB, ~32s per 1024x1280 image). Bit-identity **across** different
GPUs, drivers, and PyTorch builds is **not verified and generally does not hold** —
CUDA kernels are not guaranteed deterministic between hardware. Nothing here claims
otherwise. What you can rely on is that *your* machine reproduces *your* character
indefinitely, which is the property a character kit actually needs.

If you regenerate and see a visible difference, something in your stack differs.
The usual culprit is the fp8 weights variant rather than the full-precision file;
see the reproducibility traps in the README before reporting a mismatch.

**Why lead with this.** Every consistency method on the internet claims
consistency. Almost none of them state a measurement, a scope, or a way for you to
falsify it yourself. The number is the product; the rest of this document is what
the number cost.

---

## 2. The figures

All figures are straight harness output. **Nothing in this release has been
retouched, upscaled, composited, or re-rolled.** If any image had been touched up,
the 0.0000 claim above would be void — you could not reproduce what you are
looking at.

| Figure | File | What it is |
|---|---|---|
| **A** | `demo/pickaxe_mascot_consistency_sheet.png` | Hero sheet, 2168x744. Four poses: `00_CONTROL`, `01_waving`, `03_armscrossed`, `06_walking`. |
| **B** | `demo/pickaxe_mascot_07_jumping.png` | **Labelled failure figure.** Identity break under a high-energy pose phrase. Discussed in §4.3. |
| — | `demo/pickaxe_mascot_00_control.png` etc. | The individual panels at full size, for inspection. |

![Figure A — four-panel consistency sheet](demo/pickaxe_mascot_consistency_sheet.png)

***Figure A.** The four shipped poses. One locked seed, one changed phrase per panel.*

Figure B is deliberately **excluded from the hero sheet** and kept as a case study.
It is the single clearest piece of evidence this project produced, and it is worth
more as a labelled failure than as an undefendable fifth panel.

---

## 3. The method in one sentence

**Hold the seed and every other token identical, and swap only the pose phrase.**

In the positive prompt the swap target is the literal substring:

```
full body standing pose
```

Replace that phrase — and nothing else. Do not reorder tokens, do not reword
neighbouring clauses, do not "improve" the prompt while you are in there. Seed,
checkpoint, sampler, scheduler, steps, cfg, resolution, and the negative prompt are
all held constant.

The lock is the **whole prompt**, not just the seed. Seeds are tied to a specific
checkpoint; the same seed number under a different model, or a different prompt, is
a different character. §4.3 has a concrete demonstration of exactly that.

---

## 4. Three principles

These are the transferable findings. They are not specific to red pandas.

### 4.1 Implicit seed properties drift. Explicit prompt terms hold.

The mascot wears an **open, unzipped** hooded jacket. In v1 that openness was an
emergent property of the seed — it was never stated in the prompt. It survived
**3 of 10** poses and zipped itself shut in the other 7.

The fix was not a better seed or more steps. It was saying the thing out loud:
`open unzipped teal hooded jacket` added to the positive, and
`zipped jacket, closed jacket` added to the negative. Result in v2: **10/10 open.**

**Rule: anything you need held must be stated.** Do not rely on what the seed
happens to hand you. A property you did not ask for is a property the model is free
to withdraw the moment you change anything else.

### 4.2 Determinism means you cannot re-roll a bad pose.

This is the trade-off nobody mentions, and it is the direct cost of §1.

Same seed plus same prompt equals the same pixels, forever. When a pose comes out
wrong, the ordinary escape hatch — run it again, take the better one — **does not
exist**. There is no variance left to exploit. You have exactly two levers:

1. **Reword the pose phrase.** Cheap, local, and the first thing to try.
2. **Amend the base prompt.** Effective, but it changes the character, which forces
   a **re-lock** and a full re-run of the entire pose set.

Seed-lock buys reproducibility by spending your ability to reroll. Both directions
of that trade are real and you should know about it before you build a kit on it.

**Corollary: ambiguity surfaces wherever the model has room to invent.**
`cream chest fur` is ambiguous — fur, or a garment? In v1 it did not matter, because
the zipped jacket covered the region entirely. The moment v2 forced the jacket open,
the model had a large unresolved area to fill and rendered **clothing**: a flat
"bib" panel with a hard edge, on 5 of 10 poses.

The ambiguity was there the whole time. Fixing one problem exposed it. Expect that:
**fixing one ambiguity often reveals the next one**, and it will surface in whatever
region your prompt specifies least.

### 4.3 The pose phrase leaks. It does not stay in its lane. — **Figure B**

The premise of the whole method is that the pose phrase is the *only* variable.
It isn't.

![Figure B — the jumping pose, identity broken](demo/pickaxe_mascot_07_jumping.png)

***Figure B.** The identity break. Compare the face against any panel in Figure A.*

The phrase `full body jumping with both arms raised` **rewrote the face**:

- open grin with visible mouth interior (the base has a closed, neutral mouth)
- shorter, rounder muzzle
- narrower eye mask
- larger head on a more compact body

Not one facial term changed in the prompt. The result reads as a *younger redesign
of the character*, not the same character mid-jump — which, for a character kit, is
a total failure. Consistency that survives four calm poses and dies on a jump is not
consistency.

**Why it happens.** High-energy pose phrases carry an implicit emotional register,
and the model resolves that register by editing whatever the prompt left
underspecified. `friendly confident expression` was too weak to hold the face
against `jumping with both arms raised`.

**Rule: the more energetic the pose, the more prompt weight the face needs.**

**Two failure axes, and only one of them gets discussed.** Figure B's *anatomy* is
clean — correct limb count, no fusion, no melting. Its *identity* is broken. Those
are independent, and identity is the one that matters for a character kit.
Worth noting alongside: `06_walking` and `07_jumping` came out anatomically clean in
**both** v2 and v3, and those are exactly the limb-heavy poses that produced extra
and fused legs on an earlier watercolour set. Cel-shaded forms appear more robust to
limb errors here — which makes it easy to declare victory on the wrong axis.

**Same seed, opposite failure — proof the prompt governs.** Seed `1081270445` under
an unrelated watercolour-fox prompt could not be made to render an open muzzle
across five attempts. The same seed number under the mascot prompt **volunteered an
open muzzle unasked**, as part of this exact failure. One seed, two prompts,
opposite behaviours. The seed is not the character. The prompt is the character, and
the seed only makes it repeatable.

---

## 5. Known residual drift — named here, before you find it

Present in the four shipped poses of Figure A. Found on full-size review and
**deliberately not fixed**. Read this before you go looking.

### 5.1 The chest/belly boundary drifts on two axes

**(a) Extent.** The cream region terminates at a different height in every panel:
low and broad on `00`, higher with a rust band beneath it on `01`, partly masked by
the arms on `03`, lowest on `06` — where the rust lower body reads closer to
leggings than to fur.

**(b) Tone.** The cream is not even uniform *within* a panel: on `00` it graduates
to a warmer peach/tan toward the bottom, where `01` and `03` hold flat cream.

**Cause.** The prompt **names** the region — `bare cream fur chest and belly` — but
never **bounds** it. Naming without bounding is room to invent, exactly per the
corollary in §4.2. This is the *second* distinct failure from this one region: the v2
bib panel was the first. It is the least-specified area of the prompt and it behaves
accordingly.

**What that means.** The drift is **confined to one nameable region with a known
cause**. That is a materially different situation from diffuse instability — a
bounded, explained defect is evidence of control; scattered drift is evidence of
luck. But it is still a defect, and it is visible at full size, so here it is in
writing first.

### 5.2 Background tone varies

Panels run warm to cool despite `plain light neutral background`. Same class of
failure — named but unbounded — at lower stakes.

### 5.3 Why it ships unfixed

Fixing either one means amending the base prompt. By §4.2 that forces a re-lock and
a full pose-set re-run — i.e. polishing an asset before knowing whether anyone wants
it. And retouching the sheet by hand is not an option at all: the images must be
straight harness output or the 0.0000 claim in §1 is void.

Unfixed and explained beats fixed and unverifiable.

---

## 6. The worked case: v1 → v3

Three iterations, ten poses each, same locked seed throughout.

| Version | Change | Result | Clean |
|---|---|---|---|
| **v1** | Baseline. Jacket openness implicit (not in prompt). | Jacket drift: **3 open / 7 zipped**. Control MAD 0.0000. Anatomy 10/10 clean, including walking and jumping. | — |
| **v2** | Stated the open jacket; negated the closed one. | Jacket fixed: **10/10 open**. But exposed the bib artifact on 5 panels (`00 01 02 03 08`). | **5/10** (`04 05 06 07 09`) |
| **v3** | Chest reworded to `bare cream fur chest and belly`. | Bib reduced to 3 (`02 08 09`) — but **broke two poses that were clean in v2**: `04` (fist instead of extended finger), `05` (melting posture, not cross-legged). | **5/10** (`00 01 03 06 07`) |

**v2 → v3 traded problems instead of converging.** Same score, different failures.
That is the definition of whack-a-mole, and it was the pre-agreed stop condition, so
the work stopped at v3. Further prompt-tuning has negative expected value against an
unvalidated market — and a four-pose demo probes interest as well as a ten-pose one.

**Do not cherry-pick across versions.** v2-clean (`04 05 06 07 09`) plus v3-clean
(`00 01 03 06 07`) is 8 of 10, which looks free. It isn't. v2 and v3 have **different
base prompts**, so they are not strictly the same character, and nobody running
either version could reproduce a mixed sheet. Mixing them would break the one claim
this release makes. Ship one version's set.

That last point is the general lesson: **the moment a demo stops being reproducible,
it stops being evidence.**

---

## 7. Open question — the structural tell (UNTESTED)

⚠️ **Flagged as a hypothesis, not a finding. It has not been tested. Do not cite it
as a result.**

Reading the pose phrases back against the base phrase — `full body standing pose` —
an ordering suggests itself:

| Pose | Phrase | Keeps "standing"? | Outcome |
|---|---|---|---|
| `00` | `full body standing pose` | yes (is the base) | holds best |
| `03` | `full body standing with arms crossed` | yes | holds best |
| `01` | (drops "standing") | no | holds acceptably |
| `06` | (drops "standing") | no | holds acceptably |
| `07` | drops "standing" **and** adds `with both arms raised` | no | **only identity break** |

The two poses that hold best both retain the word *standing*. `07` is structurally
the phrase **furthest** from the base — it drops a shared token and adds a new
clause — and it is the only one that broke identity.

**Hypothesis: edit distance from the base pose phrase predicts drift.** If it holds,
it converts pose-phrase authoring from taste into something measurable — generate a
set of phrases at graded edit distances from the base, hold everything else, and
score identity drift against distance.

**Why it is only a hypothesis.** n = 5 poses, one character, one seed, one style, and
the confound is obvious: energetic phrases are also *longer* phrases, so edit
distance and emotional register move together here. Separating them needs a
high-energy phrase at *low* edit distance (e.g. `full body standing with both arms
raised`) and a calm phrase at *high* edit distance. Neither has been run.

It is cheap to test — one pose set, ~5.4 minutes of GPU time — and if it survives
it is a genuinely novel claim. Stated here as an open question so that anyone who
tests it first can have it.

---

## 8. Takeaways

1. **State what you need held.** Implicit properties of a seed will be withdrawn the
   moment anything else changes (§4.1).
2. **Determinism costs you the reroll.** Reproducibility and "try again" are opposite
   ends of one lever (§4.2).
3. **Name *and* bound your regions.** A named-but-unbounded region is where drift
   goes to live — twice, in this project, in the same spot (§4.2, §5.1).
4. **The pose phrase is not the only variable.** Energetic phrases edit faces. Weight
   the face accordingly (§4.3).
5. **The prompt is the character; the seed only makes it repeatable.** One seed, two
   prompts, opposite failures (§4.3).
6. **Measure, scope, and publish the failures.** A number with a stated scope and a
   named defect is stronger than a clean sheet with neither.

---

Harness, method documentation, and demo character — ytcreator432327
(Civitai `ytcreator432327` · GitHub `zoomg333` — same person; see README Credits.)
Licensing: harness MIT · demo images CC BY-NC 4.0 · model stack Apache 2.0.
Full terms and attribution in `README.md` beside this file.

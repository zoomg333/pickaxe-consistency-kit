# Pickaxe Consistency Harness — FLUX.2 klein 4B

A seed-locked batch harness for **reproducible character consistency**, with a
measured control. Commercial-safe model stack, verified against primary sources.

**Read this first: this is an API-format JSON. It will not drag onto the ComfyUI
canvas.** That is deliberate, not an oversight. This is a reproducibility harness,
not a canvas workflow — it is driven by a script so that every run is byte-checkable
against the last one. If you want a graph to click around in, this is not that.

![Four-panel consistency sheet: the same mascot in four poses, all straight harness output](demo/pickaxe_mascot_consistency_sheet.png)

*Four poses, one locked seed, one changed phrase per panel. Straight harness output —
not retouched, not upscaled, not re-rolled.*

---

## The claim, stated precisely

Re-running this harness unchanged on **the same machine** reproduces the reference
image with a mean absolute difference of **0.0000** — bit-identical. Not "close",
not "consistent". Identical.

**Scope of that claim, honestly:** it was measured on one machine, with one weights
file, at full precision. Bit-identity **across** different GPUs, drivers, and PyTorch
builds is *not* verified and generally does not hold — CUDA kernels are not
guaranteed deterministic between hardware. What you can rely on is that **your**
machine will reproduce **your** character indefinitely, which is the property a
character kit actually needs.

If you regenerate and get a visible difference, something in your stack differs.
See "Reproducibility traps" below — it is almost always the weights file.

---

## What you need

Three model files. All three must match, or the seed lock means nothing.

| Node | File | Goes in |
|---|---|---|
| 1 UNETLoader | `flux-2-klein-base-4b.safetensors` | `ComfyUI/models/diffusion_models/split_files/diffusion_models/` |
| 2 CLIPLoader | `qwen_3_4b.safetensors` | `ComfyUI/models/text_encoders/` |
| 3 VAELoader | `flux2-vae.safetensors` | `ComfyUI/models/vae/` |

Authoritative install instructions: ComfyUI's own FLUX.2 klein tutorial at
`docs.comfy.org/tutorials/flux/flux-2-klein`. Weights come from Black Forest Labs
on Hugging Face (`black-forest-labs/FLUX.2-klein-4B`).

Weights are **not bundled** with this release — download them from the sources
above. This keeps the download small and means you are getting the files from
their publishers rather than from me.

### Reproducibility traps — read before reporting a mismatch

1. **Use the full-precision file, not fp8.** ComfyUI's tutorial documents a flat
   layout using `flux-2-klein-base-4b-fp8.safetensors`. This harness loads
   `flux-2-klein-base-4b.safetensors` at `weight_dtype: default`. **fp8 will produce
   different pixels.** Same seed, same prompt, different numbers.
2. **Note the nested path.** Node 1 expects the UNET under a
   `split_files/diffusion_models/` subfolder inside `models/diffusion_models/`. If
   your install is flat, either nest the file to match or edit `unet_name` in node 1.
3. **Do not change steps, cfg, sampler, or resolution.** 30 steps / cfg 5.0 / euler
   / 1024x1280. Every one of these is part of the lock.

---

## Running it

The JSON is an API-format prompt. POST it to a running ComfyUI instance's
`/prompt` endpoint, or drive it with the included builder pattern. It is not
loaded through the UI.

Output lands with the `pickaxe_mascot` filename prefix.

---

## The method: Method B seed-lock

The entire technique, in one sentence: **hold the seed and every other token
identical, and swap only the pose phrase.**

In the positive prompt, the swap target is the literal substring:

```
full body standing pose
```

Replace that phrase — and nothing else — with your pose. Do not reorder tokens,
do not reword neighbouring clauses, do not "improve" the prompt while you are in
there. The lock is the whole prompt, not just the seed.

Seed, checkpoint, sampler, scheduler, steps, cfg, resolution, and the negative
prompt are all held constant. Seeds are tied to a specific checkpoint — the same
number under a different model is a different character.

---

## Known limits — named here so you don't have to find them

This harness ships with documented defects. A clean-looking demo that hides its
failures is worth less than a defective one that explains them.

**1. The pose phrase leaks into the face.** The premise is that the pose phrase is
the only variable. It isn't. A high-energy pose (`full body jumping with both arms
raised`) rewrote the character's face — different muzzle, different eye mask,
different head proportion — with no facial term changed in the prompt. Energetic
pose phrases carry an implicit emotional register, and the model resolves it by
editing whatever the prompt left underspecified. **The more energetic the pose, the
more prompt weight the face needs.** The failure case is included in this release
as a labelled figure rather than quietly deleted.

![Failure figure: the jumping pose, where the pose phrase rewrote the character's face](demo/pickaxe_mascot_07_jumping.png)

*The failure, shown rather than described. Anatomy is clean — correct limbs, no fusion.
Identity is not: shorter muzzle, narrower eye mask, open grin, larger head. No facial
term changed in the prompt. Compare against any panel in the sheet above.*

**2. Naming a region without bounding it invites drift.** The prompt says
"bare cream fur chest and belly" but never says where that region ends. Across
poses, the cream area terminates at different heights and shifts tone. It is a
bounded, explained defect confined to one nameable region — not diffuse
instability — and it is deliberately unfixed, because fixing it means amending the
base prompt, which forces a full re-lock.

**3. Background tone varies** warm to cool despite "plain light neutral
background". Same cause, lower stakes.

**4. Determinism means you cannot re-roll.** Same seed plus same prompt equals the
same pixels, forever. There is no "try again" — the usual escape hatch does not
exist under seed-lock. Your only levers are rewording the pose phrase, or amending
the base prompt and re-locking the character. This is a genuine trade-off of the
method, not a bug.

---

## Licensing — three separate layers

These are different things with different terms. Read the one you care about.

### 1. The model stack — Apache 2.0, commercial use permitted

| Component | License | Publisher |
|---|---|---|
| `flux-2-klein-base-4b.safetensors` | Apache 2.0 | Black Forest Labs |
| `flux2-vae.safetensors` (FLUX.2 autoencoder) | Apache 2.0 | Black Forest Labs |
| `qwen_3_4b.safetensors` (Qwen3-4B) | Apache 2.0 | Alibaba / Qwen |

**The 4B/9B split matters.** FLUX.2 klein **4B Base** is Apache 2.0. **9B Base is
not** — it ships under a non-commercial licence. If you swap in the 9B model, the
commercial-safety of this stack no longer holds. Verify for yourself:
`huggingface.co/black-forest-labs/FLUX.2-klein-4B`, BFL's FLUX.2 klein announcement
at `bfl.ai`, and `LICENSE.md` in `github.com/black-forest-labs/flux2`.

The text encoder is **not** a Black Forest Labs component, so no BFL licence
statement covers it. Its authority is Qwen's own model card:
`huggingface.co/Qwen/Qwen3-4B` (apache-2.0). Note that the file distributed for
ComfyUI is a **repackaged** text-encoder checkpoint, not Qwen's original
distribution — the licence flows through, but the filename will not match Qwen's
repo exactly.

Apache 2.0 is permissive, **not** public domain: it requires the licence text and
attribution on redistribution. Credit Black Forest Labs and Qwen accordingly.

### 2. The harness — MIT

The JSON, the builder script, and the method documentation are MIT licensed.
Commercial use explicitly granted. Build a paid character kit with this if you want
to — that is the point.

### 3. The demo images — CC BY-NC 4.0

The five demo PNGs and the four-panel hero sheet are licensed
**CC BY-NC 4.0**: free to view, share, remix, and study, with attribution, for
non-commercial purposes.

**Why this one is different, plainly:** the red panda is a brand asset and may
become the face of a paid product. The *method* is what is being given away, and it
is given away completely — commercially, without restriction. The character is not.
You can build a commercial character kit with this harness; you just can't ship
my red panda.

**On AI images and copyright:** the copyright status of AI-generated images is
unsettled in most jurisdictions. This grants whatever rights exist rather than
asserting exclusive ownership I may not hold. It is a statement of intent about
what I am and am not offering, not a legal conclusion.

---

## Credits

- FLUX.2 klein — Black Forest Labs (Apache 2.0)
- Qwen3-4B text encoder — Qwen team, Alibaba Cloud (Apache 2.0)
- Harness, method documentation, and demo character — ytcreator432327

**Same person, two handles:** Civitai `ytcreator432327` · GitHub `zoomg333`. The CC
BY-NC attribution target for the demo images is **ytcreator432327**. This note exists
so the repo and the Civitai listing can be verified against each other in both
directions — a release that asks you to trust its measurements should not have an
unverifiable author.

Contact: ytcreator432@gmail.com

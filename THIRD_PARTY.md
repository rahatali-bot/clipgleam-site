# ClipGleam — outside parts and their licences

ClipGleam's own code and pictures are © 2026 ClipGleam. Only permissively licensed parts are used.

| Part | Use | Licence |
|---|---|---|
| Jost, Inter (Google Fonts) | Website fonts | SIL Open Font License 1.1 |
| Z-Image Turbo (via mflux) | Made the website stills on our own machine | Apache-2.0 (model and tool) |
| Didot (macOS system font) | Mock label on the perfume still (image only, font not shipped) | Apple system font, rendered into an image |

Rule: no AGPL, GPL or non-commercial code goes inside ClipGleam. Those tools may only be studied or run as separate internal tools.
| Kokoro-82M (bm_fable voice) | Max the director voice lines (pre-recorded audio) | Apache-2.0 |
| rembg (u2net_human_seg) | Cut Max out of his background (image only) | MIT |

## ClipGleam Sound (12/12/2026): sound on the showcase AI clips
**Model check:** we looked for an open video-to-audio (foley) model to run on our own GPU. None was clean for selling:
| Candidate | Code | Weights | Verdict |
|---|---|---|---|
| MMAudio | MIT | CC BY-NC 4.0 | ✗ non-commercial |
| ThinkSound | Apache-2.0 | README: "research and educational purposes only. Commercial use is NOT permitted" (+ Stable Audio Open VAE, Stability licence) | ✗ |
| HunyuanVideo-Foley | Tencent Hunyuan Community | Tencent Hunyuan Community: territory excludes the EU, **UK** and South Korea | ✗ (we are in the UK) |
| FoleyCrafter | Apache-2.0 | adapters Apache-2.0, but needs Auffusion (CC BY-NC-SA 4.0) | ✗ |
| ControlFoley, LiveFoley, Sony Woosh | — | CC BY-NC 4.0 / non-commercial | ✗ |
| Diff-Foley | Apache-2.0 | MIT (Stable Diffusion VAE/UNet lineage) | licence OK, but 16 kHz Griffin-Lim audio (2023), not product quality |

**Chosen route: CC0 sounds + our own matching.**
| Part | Use | Licence |
|---|---|---|
| Freesound sounds filtered to Creative Commons 0 (each one re-checked on its own page; list in `~/clipgleam/engine/sound/bank/bank.json`) | the audio in the showcase clips | CC0 1.0 (public domain, no attribution needed, listed anyway) |
| CLAP `laion/larger_clap_general` | picks the sound that best matches the prompt, and does the quality check | Apache-2.0 |
| AST `MIT/ast-finetuned-audioset-10-10-0.4593` | independent "listen" check (what it hears vs the prompt) | BSD-3-Clause |
| ffmpeg (separate tool, not shipped) | mixing, loudness normalisation | LGPL/GPL binary used as an external tool only |

## ClipGleam Sound v2 (12/12/2026): sound designed from the picture
| Part | Use | Licence |
|---|---|---|
| Claude (Anthropic) via `claude -p`, the owner's existing Claude subscription | reads 24 frames, writes the sound plan (beds + timed one-shot events) | Anthropic consumer/commercial terms; output is ours; no new paid service |
| OpenCV Farneback optical flow (`opencv-python`) | finds the frames where contact happens, so each sound lands on its frame | Apache-2.0 |
| Freesound CC0 sounds, CLAP, AST, ffmpeg | as in v1 above | as above |

**Open text-to-audio models checked for commercial use in the UK (12/12/2026):**
| Model | Weights licence | Commercial use? |
|---|---|---|
| Stable Audio Open 1.0 / Open Small (Stability AI) | Stability AI Community License (last updated 5 Jul 2024); training audio CC0 / CC-BY / CC Sampling+ | **Yes, if annual revenue of us + affiliates is at most USD 1,000,000.** Above that the licence ends and an Enterprise licence is needed. Also required: register commercial use with Stability (stability.ai/community-license), show "Powered by Stability AI" and ship a Notice file. Worldwide, no UK exclusion. HF repo is gated. |
| AudioLDM2 (cvssp/audioldm2) | CC BY-NC-SA 4.0 | No |
| Tango 2 (declare-lab/tango2) | CC BY-NC-SA 4.0 | No |
| TangoFlux (declare-lab) | "non-commercial research use only" | No |
| AudioGen medium (facebook/audiogen-medium) | CC BY-NC 4.0 | No |

Stable Audio Open is the only usable generator.

## ClipGleam Sound v3 (12/12/2026): generation step
| Part | Use | Licence |
|---|---|---|
| Stable Audio Open 1.0 (stabilityai/stable-audio-open-1.0), unmodified, run on a RunPod GPU via diffusers | generates the one-shots and ambience beds the CC0 bank lacks or matches poorly | Stability AI Community License (5 Jul 2024): **free while annual revenue of ClipGleam + affiliates is under USD 1M**; Enterprise licence needed above that |

Duties met: owner accepted the Hugging Face gate and signed the Community License (account TeachMe00, 12/12/2026 05:03); Notice file + copy of the agreement in `engine/sound/NOTICE` and `engine/sound/STABILITY_AI_COMMUNITY_LICENSE.md`; "Sound effects powered by Stability AI" in the site footer. Generated sounds are stored with licence `SAO-Community` in the sound bank; CC0 files keep `CC0-1.0`.

## ClipGleam Lip Line PATCH fix (12/12/2026): blends the new mouth into the face
| Part | Use | Licence |
|---|---|---|
| MediaPipe Face Landmarker (`mediapipe` + `face_landmarker.task` model) | face landmarks -> lips/chin mask (the face-parsing mask), patch score zones | Apache-2.0 (code and model) |
| OpenCV (`opencv-python`) | colour (Lab) transfer, feathering, unsharp mask, grain, seam measures | Apache-2.0 |
| NumPy | arrays | BSD-3-Clause |

Checked and NOT used: BiSeNet face-parsing weights (trained on CelebAMask-HQ, non-commercial dataset terms); GFPGAN restore (non-commercial parts, dropped 07/12).

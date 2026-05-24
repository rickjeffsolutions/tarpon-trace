# TarponTrace Fraud Detection — Technical Whitepaper
**version 0.9.1** (draft, do not distribute — Keiko is still reviewing the hash section)

---

## Overview

TarponTrace is a tournament integrity platform for competitive tarpon fishing. The core problem: anglers lie. Not all of them. But enough. The scale fraud we've seen ranges from comically obvious (a 180lb fish on a certified scale that maxes at 120lb, hi Greg) to genuinely sophisticated multi-person operations with doctored video timestamps and staged weigh-ins.

This document describes the two primary fraud detection mechanisms:

1. Statistical outlier detection on reported catch weights
2. Video hash chain verification for weigh-in footage

There is also a third system — geofence validation cross-referenced against tidal charts — but that's Dmitri's problem and he hasn't pushed the spec yet. See #CR-2291.

---

## 1. Statistical Outlier Model

### 1.1 Background

We collect historical weight distributions per tournament zone, species sub-type (Atlantic tarpon vs. juvenile), and seasonal window. The distribution is emphatically *not* Gaussian. Don't try to fit a normal curve to it. I made that mistake in February and lost two weeks. Tarpon weights follow something closer to a log-normal with a right tail that gets weird during spawn migrations.

Current model: **modified Grubbs test** applied to a rolling Z-score, anchored against a Bayesian prior built from three seasons of IGFA records + our own platform data (n ≈ 14,000 verified catches as of last month).

### 1.2 Z-Score Calculation

For a reported weight $w$ in a given zone/season stratum:

$$z = \frac{\ln(w) - \mu_{stratum}}{\sigma_{stratum}}$$

Where $\mu_{stratum}$ and $\sigma_{stratum}$ are the MLE estimates from that stratum's historical log-weight distribution.

A catch is flagged for manual review if $z > 3.1$. Why 3.1 and not 3.0? Empirically we had too many false positives at 3.0 — specifically in the Boca Grande pass zone during summer, where fish genuinely run heavier. 3.1 dropped the false positive rate to something the review team could actually handle. Très empirique, je sais.

Catches with $z > 4.5$ are **auto-rejected** pending appeal. This threshold has never been wrong. Touch it and we talk.

### 1.3 Stratum Construction

Strata are defined by:

- **Zone**: 47 named zones derived from FWC management boundaries (see `zones/fwc_boundaries.geojson`)
- **Season window**: 14-day rolling windows, Jan 1 through Dec 31
- **Angler tier**: rookie / veteran / pro (based on platform history). Pro anglers get a slightly wider band because they actually catch bigger fish. The data is unambiguous on this.

Minimum stratum size for a valid prior: **n = 30 catches**. Below that we fall back to the global prior. There are 6 strata that have never hit 30. Probably never will. Zone 39 (offshore Dry Tortugas, hurricane season) is one of them.

### 1.4 Peer Comparison

Beyond the historical model, we also run a **within-tournament comparison**. If angler A reports 143lb and the next closest fish in the same tournament is 97lb, that's a flag regardless of historical z-score. The delta threshold is currently:

$$\Delta_{flag} = 1.4 \times \max(\text{other catches in event})$$

This catches the "one absurd fish in an otherwise normal tournament" pattern. Seen it four times. All four were fraud. Coincidence? No.

---

## 2. Video Hash Verification

### 2.1 Why Video Alone Isn't Enough

Tournament rules require video of the weigh-in. Great. Video can be faked. We learned this the hard way in the 2023 Homosassa Classic incident (internal ref: JIRA-8827, details in the incident review doc which I will finish writing eventually).

So we don't just accept video. We verify it.

### 2.2 Hash Chain Architecture

Every frame of submitted video is hashed using **SHA-256** (yes I know, perceptual hashing is more robust to re-encoding, we are getting there, see TODO below). The hash chain is:

```
H_0 = SHA256(frame_0 || tournament_id || angler_id || unix_timestamp)
H_n = SHA256(frame_n || H_{n-1})
```

The chain anchors to our server-generated nonce issued at weigh-in registration. An angler can't pre-record a fake weigh-in without knowing the nonce in advance. The nonce is 128-bit random, issued per event, expires in 4 hours.

The final hash `H_N` (last frame) is what we store and what we audit against.

### 2.3 Temporal Integrity

We extract the following from submitted video metadata:

- Device-reported timestamp
- GPS coordinates embedded by camera app (when present — not all devices do this, ugh)
- Frame rate and total frame count → derived duration

Cross-checks performed:
1. Duration of video must be ≥ 45 seconds (can't rush a legitimate weigh-in)
2. Device timestamp must fall within the registered weigh-in window (±12 minutes — we allow some slop for clock drift)
3. If GPS is present, coordinates must be within 2km of the declared weigh-in location

Failure on check 1 or 3 → automatic rejection.
Failure on check 2 alone → flag for review (clock drift is real, especially on older Android devices — Fatima pushed back on making this an auto-reject and she was right).

### 2.4 Perceptual Hash Layer (TODO)

<!-- still haven't implemented this properly. the plan: -->

The SHA-256 chain detects *any* modification but is brittle to innocent re-encoding (e.g., angler uploads from iPhone, our processor transcodes, hashes break). Right now we work around this by requiring original files, which is a pain and anglers complain constantly.

Plan is to add a **pHash layer**: compute perceptual hashes on keyframes (every 30th frame), store them separately from the chain. pHash comparison allows ~15% bit difference before flagging. This should survive standard transcoding while still catching frame substitution attacks.

Blocked on: finding a Go library that doesn't suck for this. The ones I've tried either don't handle interlaced video or have licensing issues. TODO: ask Ryo about the one he was using for the marine biology project.

### 2.5 Scale Readout Extraction

This is the part I'm actually proud of.

We run a lightweight OCR pass on frames where motion is lowest (fish on scale = minimal movement = clear frame). We're not doing deep learning here — it's template matching against known scale display fonts combined with a seven-segment decoder. Covers about 83% of commonly used tournament-legal scales as of v0.9.

The extracted weight is compared against the reported weight. Tolerance: **±0.3 lbs** (scale precision + OCR error budget).

If OCR reads 141.6 and angler reports 148.0, that's fraud. End of story.

Current coverage by scale manufacturer:

| Manufacturer | Coverage | Notes |
|---|---|---|
| Brecknell | ✓ full | Most common, best template library |
| Rice Lake | ✓ full | |
| Mettler-Toledo | ✓ partial | some display variants not covered yet |
| Chatillon | ~ partial | legacy displays are a mess |
| Generic/off-brand | ✗ not covered | anglers using these get manual review |

Expanding the template library is ongoing. If you have scale footage and want to contribute, see `CONTRIBUTING.md` (which also doesn't exist yet, sorry).

---

## 3. Combined Scoring

Both subsystems produce independent suspicion scores in [0, 1]. Final fraud score:

$$F = 1 - (1 - S_{statistical})(1 - S_{video})$$

Simple. If either system is highly confident, the combined score is high. Not trying to be clever with the combination — the independence assumption is approximately true and the math is easy to explain to a tournament director at 6am.

Thresholds:

- F < 0.35 → pass
- 0.35 ≤ F < 0.72 → manual review queue
- F ≥ 0.72 → hold pending investigation

The 0.72 cutoff was calibrated against our labeled dataset (847 confirmed fraud cases, 13,291 clean). Don't ask me to lower it. We've had that conversation.

---

## 4. Known Limitations & Open Issues

- Zone 12 (Tampa Bay, urban weigh-ins) has anomalously high noise in the OCR layer due to varying lighting conditions at boat ramps. Working on it. Has been "working on it" since April.
- We have exactly zero defense against two anglers colluding to swap a fish after registration. This is the hardest problem. 不知道怎么解决这个。Maybe geofence + timeline correlation but that's Dmitri's thing again.
- The 4-hour nonce expiry causes problems at multi-day events where weigh-ins run long. Extending to 8 hours for v1.0, see issue #441.
- No API rate limiting on the hash verification endpoint. This is fine until it isn't. Keiko yelled at me about this already.

---

## 5. References

- Grubbs, F.E. (1969). Procedures for Detecting Outlying Observations in Samples. *Technometrics*, 11(1).
- IGFA World Records Database, accessed 2025-11 (credentials in the internal wiki, not here)
- FWC Tarpon tagging dataset 2019–2024, obtained via public records request (see `data/fwc_raw/`)
- Our own 14,000-catch dataset which I manually cleaned over three weekends in January and I will never do that again

---

*last meaningful edit: 2026-03-08, 2:17am. if something is wrong here it is probably in a section i haven't touched since then.*
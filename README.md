# postal-spectre-detector

Synthetic-media and semantic-contradiction detection modules for political
direct mail, in dependency-free ESM JavaScript (Node 18+ / Bun).

- **synthetic-detector** — diffusion-artifact heuristics for print imagery
  and copy: glyph-melting typography (Shannon entropy, consonant clusters,
  pseudo-alphabetic bigrams), semantic context collisions ("hydraulic
  press" style token collisions), raytraced cutaneous sheen vs. dermal
  relief, digital halftone spectral variance. Emits a 0–1 synthetic
  probability with per-signal breakdowns.
- **contradiction-engine** — cross-mailer contradiction scoring: policy
  polarity collisions, affective-divergence Shannon entropy,
  signal-jamming metrics for co-delivered batches.

## Run

```bash
npm test        # node --test, 20 tests
```

```javascript
import { SyntheticCampaignArtifactDetector } from 'postal-spectre-detector';

const result = new SyntheticCampaignArtifactDetector().analyze({
  textSegments: ["MAKE MONEY FAST! HYDRAULIC PRESS"],
  imageMetrics: { ... },
});
```

## Status

Working — 20/20 tests pass (2026-09-30 audit). No source bugs found; the
suite was green as committed. Changes applied in audit:

- `package.json`: renamed to `postal-spectre-detector` (was the colliding
  `@sovereign/postal-spectre`); removed unused dependency declarations
  (nothing imports them) and dead lint/build scripts.
- Wrote this README (the repo had none).

Lineage: a module subset of the consolidated `postal-spectre` engine,
carrying its own variant code (extra JSDoc, small fixes) — not a copy.
Sibling `postal-spectre-correlator` covers the entity-graph and
demographic-profiling modules.

## Notes

Heuristic engine, not ground truth: scores are investigative signals for
analysts. MIT license.

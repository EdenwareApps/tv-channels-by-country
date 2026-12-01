# Affiliates Discovery Flow

Discover networks and their affiliates in each country, then apply `retransmits` to channels for accurate parent→affiliate relationships.

> **Note:** This flow uses maintenance scripts in `scripts/` (not shipped in the npm package). Output goes to `reports/`, which is gitignored—local only.

## Overview

Few broadcasters have enough reach to have affiliates. This flow helps:

1. **Discover** which networks have affiliates (from existing `retransmits`)
2. **Infer** channels that likely retransmit a parent but lack the field
3. **Apply** suggested retransmits to the JSON files

## Steps

### 1. Discover

```bash
node scripts/discover-affiliates.js
```

- Reads all `channels/*.json`
- Builds parent→affiliates from existing `retransmits`
- Infers name patterns (e.g. "Band Amazonas", "Band Bahia" → prefix "Band ")
- Suggests channels missing `retransmits` that match those patterns
- Excludes likely sister channels (News, Sports, Kids, etc.)
- Writes `reports/affiliates-discovery.json` (local; `reports/` is gitignored)

```bash
node scripts/discover-affiliates.js --summary
```

Prints networks per country and top suggestions.

### 2. Review

Inspect the local report `reports/affiliates-discovery.json`:

- `byCountry.{cc}.networks` — confirmed parent → [affiliates]
- `byCountry.{cc}.suggested` — channels possibly missing retransmits
- `suggestions` — flat list for apply

Remove false positives from the report before applying, or skip apply for countries with uncertain data.

### 3. Apply

```bash
node scripts/apply-retransmits.js --dry-run
```

Shows what would be changed.

```bash
node scripts/apply-retransmits.js
```

Updates `channels/*.json` with the suggested `retransmits` values.

### 4. Compact (optional)

```bash
node scripts/compact-channels.js
```

Omits default values to keep JSON files compact.

## Data rules

- **retransmits**: Use only for affiliates that rebroadcast the main network
- **Do not use** for sister/co-channels (e.g. Band News does not retransmit Band)
- Parent name in `retransmits` must match the canonical network name used in the data

### Definition (working)

`retransmits` means: the child carries a **substantial share of the parent's programming** — the working
reference is roughly **20% of the child's airtime over a seven-day window**, counting live sports and special
coverage. The 20% is a calibration aid, not a hard gate: some networks supply far fewer hours than that
(e.g. FOX provides ~15 h/week of primetime, ≈9%), so a confirmed affiliate still gets the field even when
the weekly share falls short.

A shared brand, ownership, affiliation, broadcast infrastructure or programming library is **not**
sufficient by itself.

### Counts as retransmittance

- Regional, time-shift and international **feeds** of the same signal (e.g. `TruTV East` → `TruTV`,
  `CNBC Europe` → `CNBC`, `TeenNick Latin America` → `TeenNick`). Time-shifted feeds are the same feed
  delayed, so they stay linked; note the delay rather than dropping the field.
- **Local stations** that carry a network's schedule (e.g. `FOX 32 Chicago` → `FOX`, `CBS 47` → `CBS`).
  The parent is the network, never its news division: a local news stream does not retransmit `CBS News`
  or `FOX News`.
- Networks' own 24/7 news/entertainment streams that reuse the national signal (`CBS News <city>` →
  `CBS News`, `FOX News Now` → `FOX News`).
- **Alternate / Plus sports channels** only when they carry the main signal outside event conflicts;
  otherwise leave the field out.

### Does not count

- Sister brands and thematic multiplexes with different schedules (e.g. `Band News` → `Band`,
  `Showtime 2` / `Showtime Extreme` → `Showtime`, `NBC Universo` → `NBC`).
- Programming **strands** and FAST spin-offs (e.g. `CNN Headlines` → `CNN`, `Top Stories by Newsy` →
  `Newsy`, `AMC Presents` → `AMC`, `PBS Travel` → `PBS`).
- Program blocks named after a show (e.g. `Super! SpongeBob` → `SpongeBob Schwammkopf`).
- **Digital subchannels** pointing at their host station (`WABC DT 2` → `WABC DT`): the subchannel
  broadcasts a *different* network, and the host is infrastructure, not a parent. Link the subchannel to
  the network it actually carries, or leave the field out.
- Chain links that invert the hierarchy (e.g. `RT` → `RT America`; the global network is the parent).

### Validation checklist

1. Does the child actually air the parent's signal? Cite the share/window or the feed relationship.
2. Name similarity alone is never evidence — `discover-affiliates.js` guesses by prefix and will produce
   false positives; filter the report before applying.
3. If a parent is not listed in the same country file, keep the canonical name anyway (the network may
   live in another file).

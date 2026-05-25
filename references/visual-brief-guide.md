# Visual brief guide

Rules for turning textual descriptions of physical objects into structured briefs that illustrators (human or AI) can work from.

## Core principle

A visual brief describes a **type**, not a **specimen**. It aggregates descriptions from multiple sources to create a generalized representation. This is both legally safer (not a derivative of any single copyrighted photograph) and scientifically more accurate (a type drawing reflects the class, not the idiosyncrasies of one artifact).

## Three brief scopes

A brief can be written at any of three scopes. The template fields are the same; only what `MUSEUM` / `INVENTORY` / `SOURCES AGGREGATED` refer to changes.

### Single-object brief

One extant catalogued specimen is the subject. `MUSEUM` and `INVENTORY` refer to that specific object; measurements are this specimen's measurements; comparable drawings include drawings of this exact specimen *plus* drawings of close comparanda used to fill description gaps.

Use when: the corpus centres on one famous or uniquely surviving object (e.g., the Eliarov shashka at the Hermitage), and the article or content piece is about that specific object.

### Assemblage-level brief

An excavation, hoard, or burial yielded a coherent group described as a whole. `MUSEUM` is typically a single institution; `INVENTORY` is a range or a list; measurements are aggregate (range or mean ± variation across the group); comparable drawings are drawings of objects from this assemblage. The brief describes the group's typical specimen, with explicit notes on variation.

Use when: the corpus describes the group rather than individual specimens (e.g., "15 helmets + 16 shields + 50 quivers from the Ayanis temple"), or when the content piece is about the assemblage as a unit.

### Type-level brief

A category aggregated across multiple specimens from multiple sources and institutions (e.g., "Urartian bimetallic sword type", "early 19th-century Tiflis kindjal with niello scabbard"). `MUSEUM` is "various — see SOURCES AGGREGATED"; `INVENTORY` lists the contributing specimens; measurements are typical ranges; comparable drawings are the published drawings of representative specimens.

Use when: the content piece is about a type or class, not a specific object; or when no single specimen has full enough documentation but several together do.

**Picking the scope.** Default to type-level for content about classes or periods; single-object only when the object itself is the subject; assemblage-level when a discrete archaeological context is the subject. If you can't tell from the corpus whether enough sources exist for a type-level brief, start at single-object and upgrade if the cross-cluster object map (§4b) shows the same type recurring across the corpus.

## Aggregation rules

### Gather from all sources

For each object or type, pull physical descriptions from every source in the corpus. Different sources often describe different aspects: one gives dimensions, another construction method, a third decorative elements. The brief merges them.

### Prioritize by evidence grade

When sources give conflicting measurements or descriptions, prefer higher-grade evidence:
- A (catalogue with inventory) beats B (general assemblage description)
- B beats D (chronicle description)
- Published archaeological drawings beat text descriptions

When two A-grade sources disagree on measurements, record both with source keys. Do not average them — the illustrator needs to know there is variation.

### Mark gaps explicitly

If no source describes the cross-section, write `CROSS-SECTION: not described in sources`. Do not infer. An illustrator who sees a gap can make a defensible choice; an illustrator who sees a fabricated detail thinks it's documented.

### Dimensions format

Use centimeters. Give: overall length, blade length, blade width (at widest), blade thickness, hilt length, weight. If only some are available, list what exists and mark the rest as "not given."

```
OVERALL DIMENSIONS: total 44 cm, blade 33 cm × 4.6 cm wide, hilt 11 cm; weight not given
```

## Avoiding derivative work

The brief must produce an **original illustration**, not a copy of a copyrighted image.

### What you can use

- Textual descriptions from any source (facts are not copyrightable)
- Published measurements and dimensions
- Typological classifications (e.g., "Esayan Type II, flanged-hilt")
- Multiple archaeological line drawings from different publications as general reference for a type (not copying any single drawing)
- Your own written description aggregated from multiple sources

### What you cannot do

- Load a copyrighted museum photograph and ask AI to "redraw it in another style" — this produces a derivative work
- Copy the composition, angle, and specific details of a single published archaeological drawing
- Describe a single copyrighted photograph in enough detail that the AI output is recognizably based on it

### The safe method

1. Find 3+ published descriptions or drawings of the same weapon type from different sources
2. Note what they have in common (that's the type) and where they differ (that's specimen variation)
3. Write the brief from the common features + published measurements
4. The illustrator creates from the brief, not from any single image

### Documentation trail

Every visual brief must include:
- `SOURCES AGGREGATED`: every source used, with section references
- `DO NOT COPY`: any specific copyrighted image the brief should not reproduce
- `ILLUSTRATION NOTE`: a standard statement that the illustration is a generalized type

This trail protects both the project and the illustrator.

## Brief format by object category

### Bladed weapon (sword, dagger, knife)

All fields from the main SKILL.md template, plus:
- Edge geometry (single/double edge, edge angle if described)
- Fuller/groove count and placement
- Ricasso (if present)
- Tang visible or hidden
- Balance point (if described)

### Decorated weapon (19th-century kindjal, ceremonial blade)

Add:
- Ornament zones (blade face, blade spine, hilt, scabbard mouth, scabbard body, scabbard chape)
- Ornament technique per zone (niello, gilding, koftgari, engraving, inlay)
- Ornament motifs per zone (floral scroll, zoomorphic, geometric, calligraphic/inscription)
- Inscription language and script (Armenian, Georgian, Russian, Arabic/Persian)
- Inscription content if transcribed

### Bronze Age cast weapon

Add:
- Casting method (single-piece / two-piece mold / lost-wax)
- Mold seam evidence (if described)
- Surface treatment (polishing, patination)
- Inlay technique (if two-tone, describe which metal where)

## Output quality check

Before delivering a visual brief, verify:
1. Every measurement traces to a specific source
2. No field is filled by inference from a different object
3. At least 2 sources contributed to the brief (if only 1 exists, note it as single-source)
4. The DO NOT COPY field lists any museum photograph the user might be tempted to reference
5. The brief is detailed enough that an illustrator could draw without seeing any photograph

# Evidence grading framework

Every claim gets a grade based on the type of evidence supporting it. The grade reflects what kind of evidence exists, not personal confidence. Two claims can both be true but get different grades if one rests on raw measured data and the other on a scholar's interpretation.

The same A–G letter scale is used across domains, but **the meaning of each grade depends on the corpus**. A clinical trial corpus and an archaeology corpus need different definitions of what counts as "A-grade evidence."

## Picking a grading preset

Before extracting any claims, pick a preset:

- **Archaeology, history, material culture** → use `references/grading/archaeology-history.md`
- **Medical, biomedical, clinical, scientific research** → use `references/grading/medical-scientific.md`
- **Any other domain** (social science, policy, design research, internal company research, business analysis, etc.) → ask the user up-front. Propose the closest preset as a starting point, confirm or adapt the A–G mapping with them, and **record the adopted mapping at the top of the output** so future readers know what each grade means in this corpus.

Do not silently re-interpret a shipped preset for a different domain. If the corpus doesn't fit a shipped preset cleanly, surface that as a setup question — better one extra round-trip than a confused mapping baked into the output.

## Universal principles (apply across all domains)

These rules hold no matter which preset is used.

### Grade by the weakest essential element

Grade a claim by the weakest element that is essential to its truth. If a claim mixes a measurable fact with an evaluative judgment, the evaluative judgment drags the grade down.

**Solution: split the claim.** State the measurable part with its strong grade and the evaluative part with its weaker grade. Both can be true; they just rest on different kinds of evidence.

**Do not grade by the strongest element.** This systematically inflates grades and hides interpretive leaps behind hard facts.

### Distinguish raw data from interpretation of data

In every domain, the same body of evidence supports two different kinds of claims:
- A raw fact ("the artifact measures 44 × 4.6 cm" / "the trial reduced HbA1c by 0.8%") — generally a high grade.
- An interpretation of that fact ("this represents a transitional type" / "this is clinically meaningful") — generally a lower grade, even when the underlying data is strong.

Resist letting strong primary data buoy weak interpretation. Split the claim instead.

### Never convert speculation into assertion

In the resolution field of any contradiction or tension, "may be" stays "may be." Do not let synthesis pressure produce certainty the sources do not support. An honest "unresolved — do not guess" is a successful resolution.

### Compound evidence notation

When a claim is supported by multiple evidence types, note the primary grade with secondary types in brackets. The primary grade reflects the strongest direct evidence; the bracketed notes show the full picture.

**Pattern 1 — chronicle + epic + gap:**
"Bulat steel was known in Bagratid Armenia" — grade D [chronicle term attested by Dymydyuk (E); epic reference in David of Sassoun (F); no archaeometallurgical confirmation (gap)].

**Pattern 2 — primary text + modern reading:**
"Xenophon describes Armenian cavalry as armored horsemen at the Centrites crossing" — grade D [Greek historian's *Anabasis*; modern identification of "Centrites" as the Bohtan Su by Bradford (E)].
The grade stays D because the chronicle is the load-bearing evidence; the modern reading is bracketed to show it depends on a scholar's identification, not on the text itself.

**Pattern 3 — statistical aggregate + transaction corroboration:**
"297 of 454 documented Transcaucasian weaponsmiths (1842–1917) were Armenian" — grade C-stat [aggregate from registries; corroborated by named C-trans cases such as Alexander II's 1861 purchase from Geurk Eliarov].
The C-stat aggregate is primary; bracketed C-trans cases are not corroborating evidence for the *aggregate* itself but make the aggregate's reality more concrete by giving a named instance.

When and when not to use brackets: use them when the bracketed evidence changes how a downstream reader should weigh the primary claim (gap = "be cautious," corroboration = "be confident," modern-reading = "this is interpreted, not literal"). Don't use them merely to list every source that touches the topic — that's what the inventory in §4 is for.

## When sources disagree

- When two scholars or two studies disagree, extract both claims separately and grade each on its own evidence. Do not pre-resolve at the extraction stage.
- When a secondary source cites a specific number or measurement, trace it to the primary. If the primary is identified but not directly accessible, grade as the next step down from primary. If the secondary doesn't cite a primary at all, treat as unverified (lowest grade).
- When a source says "it is believed that" or "scholars think that" without naming the scholars, treat as unverified unless the actual scholars are identifiable from context.

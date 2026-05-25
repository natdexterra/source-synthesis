# Evidence grades — archaeology and historical research

Letter scale for material culture, archaeology, historical-document, and adjacent corpora. Use alongside `references/evidence-grades.md` (universal principles).

## Grades

### A — Excavated object with published catalogue data

A physical object that has been excavated, catalogued with an inventory number, measured, and published in an excavation report or museum catalogue.

Example: "The Artik dagger (HMA inv. 2346-331) measures 44 × 4.6 cm and is dated to the 13th–12th centuries BCE."

Requirements: inventory number, measurements or material analysis, published source with author and date.

### B — Archaeological context without full catalogue

An archaeological find or assemblage described in a published report, but without individual inventory numbers or with incomplete measurements. Also applies to chemical/metallurgical analyses in peer-reviewed journals, and to museum website entries without excavation report citations.

Example: "Karmir Blur yielded iron swords of different sizes, some with bronze handles."

### C — Archival or historical record

A claim based on documents that have been cited by a scholar: guild records, tax registers, correspondence, purchase records, workshop registrations, statistical compilations.

**Subtypes** (use the tag in the grade field):

- `C-doc`: a specific dated document — a letter, a decree, a contract. The document is identified by date, author, and recipient. Example: "Grand Duke Konstantin Pavlovich wrote to General Yermolov about Tiflis daggers on June 27, 1817."

- `C-stat`: statistical aggregates derived from registries or administrative records. The underlying individual records may not be publicly accessible. Example: "297 of 454 documented Transcaucasian weaponsmiths (1842–1917) were Armenian."

- `C-trans`: a documented commercial transaction with price, date, buyer, and seller. Example: "In 1861, Tsar Alexander II purchased five objects from Geurk Eliarov for 350 rubles."

Why subtypes matter: a specific dated letter (C-doc) is harder to fabricate or misremember than a statistical aggregate (C-stat). A transaction with a named buyer and price (C-trans) is somewhere between. When cross-referencing, C-doc and C-trans claims that corroborate a C-stat claim strengthen the overall picture.

### D — Historical text (chronicle, travelogue, ancient author)

A claim from a written historical source — an Armenian chronicle, a Greek or Roman historian, an Ottoman or Persian travel account. The text is real and attributable, but reports events through the author's lens and era.

Example: "Xenophon describes Armenian cavalry as armored horsemen at the Centrites crossing."

Distinguish between what the text literally says (grade D) and modern interpretations of the text (grade E).

### E — Modern scholarly interpretation

An interpretation, typology, classification, or argument made by a modern scholar based on evidence. The reasoning may be sound, but it is analysis, not raw data.

Example: "Dymydyuk concludes that the saber arrived in Armenia via North Caucasus, Byzantine, Muslim, or Seljuk influences in the 10th–11th centuries."

Also applies to typological frameworks (e.g., Esayan's four sword types) and evaluative judgments ("the most celebrated master").

### F — Legend, epic, or oral tradition

A claim from an epic, folk tradition, or legendary narrative. May reflect historical memory, but is not documentary evidence.

Example: "The hero David of Sassoun wielded a bulat steel sword."

Always flag whether the scholarly source treats the reference as literary memory or as historical evidence.

### G — Popular secondary source or unverified web content

A claim from a popular article, tourism website, social media post, or secondary compilation that does not cite primary sources. May be correct, but cannot be trusted without verification.

Example: "Metsamor is the world's oldest foundry."

## Worked example of grading by weakest element

If a claim says "Geurk Eliarov was the most celebrated Tiflis bladesmith" — the fact that his works are in four museums is grade A/B, but "most celebrated" is an evaluative judgment (grade E). The claim as written depends on the evaluative judgment, so it gets grade E.

Solution: split.
- "Works by Geurk Eliarov are held in the Hermitage, Tsarskoe Selo, SHM Moscow, and Dagestan museum" = grade A/B.
- "Geurk Eliarov is considered the most celebrated Tiflis bladesmith of the early 19th century" = grade E.

Both are true. They just rest on different kinds of evidence.

## Domain-specific decision rules

- When a museum website gives an object description without an excavation report citation, grade B.
- When a chronicle is reported via a modern scholar without independent verification, grade D (the underlying chronicle) with E-bracket (the modern reading), not E alone.
- Legend (F) corroborating a chronicle (D) does not raise the chronicle's grade — it adds a bracketed note.

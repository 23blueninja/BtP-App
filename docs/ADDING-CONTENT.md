# Adding new content

How new rules content (spells, maneuvers, classes, subclasses, ancestries,
backgrounds, weapons, armor, items) gets into the character builder.

**The short version:** write it in the Homebrewery rules document, copy the
source into `rules/BtP-Alpha-Rules.md`, run `npm run parse-rules`, then run
the tests. The app reads its text and most numbers straight from that file.
You only touch code when the app should *do* something with the content, such
as raising a stat or spending a resource.

## 1. The basic loop (every time)

1. Write the content in Homebrewery, in the same format as its neighbours
   (copy an existing entry and change it).
2. Copy the whole Homebrewery source (the markdown, not the PDF) into
   `rules/BtP-Alpha-Rules.md`.
3. Rebuild the parsed rules:
   ```
   npm run parse-rules
   ```
4. Run the quick tests:
   ```
   npm run test:qa
   ```
   A failure usually means a heading the app relies on was renamed or moved,
   or a new facet needs mechanics (see section 4).
5. Look at it: `npm run dev`, then check the Rules tab and the builder.
6. Commit on a branch and open a PR (see the setup guide). Run
   `npm run test:all` before merging.

Then do the same in the Monster Maker (section 6), so both apps share the
same rules.

## 2. Content that works with no code

These appear in the app as soon as you re-parse, as long as they follow the
existing format.

| Content | Where it goes in the rules | Notes |
| --- | --- | --- |
| Spell | `# Spells` → `## Arcana` or `## Evocations` → `### <Type>` (Fire, Flame…) | Needs the italic line, e.g. `*Fire Cantrip*` or `*Ice Arcanum, 2nd-level*`. The app finds the tier and level from it. |
| Maneuver | `# Maneuvers` → `### <Type>` (Feral, Martial…) | Italic line like `*Feral Maneuver, 1st-level*`. |
| Spell or maneuver inside a class | Under the class facet that grants it, e.g. Rage under Berserker Maneuvers | Same italic line. The app tags it with the class. |
| Facet for a level | `### Facet Name < lvl 2 >` inside the class | Shows at that level. Its text shows on the sheet. |
| Class table numbers | The `{{classTable` table | Bonus, die, resources, Known and Max columns are read from it. |
| Class Alignment and Endurance | `#### Alignment`, `#### Endurance` in the class | Keep the sentence wording the same. |
| Subclass | Under the class's subclass list (e.g. `## Wild Fervors`) | New subclasses show up in the builder. |
| Weapon | A row in the Weapons tables | DV, Deadly DV, damage, requirements and properties are read from the row. |
| Weapon property | Under Weapon Properties | Shown as rules text. |
| Armor quality | The Armor Quality table | |
| Condition, basic action | Their lists in the rules | Also printed on the PDF sheet; run `npm run build-sheets` after. |
| Any rules text | Anywhere | Shows in the Rules tab, searchable. |

Content inside `<!-- -->` comments stays hidden. To include a hidden block
anyway (playtest content), add it to `scripts/unreleased.mjs`.

Spell and maneuver lists pick up new entries automatically, by type and
level. A class that can learn Feral maneuvers will offer a new Feral maneuver
without any change.

## 3. Content that needs code

| Content | File | What to add |
| --- | --- | --- |
| New class | `src/data/classes.ts` | A `ClassDef`: its rules section, class table, die name, training, Save Check Tandems, resources (Stamina, Prisma…), subclasses, spell or maneuver lists. Copy the closest existing class. |
| New ancestry | `src/data/ancestries.ts` | An `AncestryDef` and its facets with their effects. |
| New background or Heritage Facet | `src/data/backgrounds.ts` | One line each: profession, hobbies, heritage. |
| New spell or maneuver type (a new Light) | `src/content/index.ts` | Add it to `ARCANA_TYPES`, `EVOCATION_TYPES` or `MANEUVER_TYPES`. |
| Content above 2nd level | `src/engine/derive.ts` | Raise `MAX_LEVEL`. |
| Facet with uses per rest | the class's `facetExtras` | `uses: { count: 1, per: 'Long Rest' }`, keyed by the facet's section name in lowercase with dashes. |
| A choice inside a facet (pick an Attribute…) | the class's `choices` | Copy an existing `attrChoice`. |

Section ids are the headings in lowercase with dashes, nested by level, for
example `classes/berserker/berserker-maneuvers/rage`.

## 4. Making the app use a facet's effect

Every facet's text shows on the sheet. To make it change numbers, add an
**effect** in its `facetExtras` (classes) or facet list (ancestries). The
effect kinds are listed in `src/data/types.ts` (`Effect`), for example:

- `{ kind: 'movement', amount: 1 }`
- `{ kind: 'resistance', type: 'Thermic', amount: 'level' }`
- `{ kind: 'immunity', condition: 'Blinded' }`
- `{ kind: 'saveTandem', attr: 'VIG' }`

Amounts can scale: `'level'`, `'classBonus'`, `{ attr: 'VIG' }` and so on.

`tests/coverage.test.ts` checks this. If a new facet always changes a number
(Resistance, Movement, AC, Endurance…) and has no effect, that test fails.
Either add the effect, or, if it only applies while something is active, list
the facet in its `ALLOWED` table with the reason.

## 5. Making Cast and Use buttons do things

The Cast and Use buttons spend AP, resources and uses by reading the costs
from the rules text. To make them also apply something (heal, Temporary
Endurance, damage, an Active Effect like Rage), add an entry to `ACTIVATIONS`
in `src/engine/activations.ts`, keyed by the section id. Copy a nearby entry
such as Ice Armor or Rage.

## 6. Items and equipment

- **Weapons and armor** come from the rules tables (section 2).
- **General gear** (Backpack, Rope, Rations…) isn't in the rules yet. When the
  gear table is added to the rules document, it needs a small parser in
  `src/content/index.ts` like the weapons one, and inventory support in
  `src/engine/inventory.ts`. Ask Claude to wire it up the first time.
- **One-off PM items** (magic weapons, sentient items, boons and curses) don't
  need code: build them in the app's Homebrew section and export them as files.

## 7. Keeping the Monster Maker in step

The Monster Maker keeps its own copy of the rules. After you change the rules:

1. Copy the same file into `BtP-Monster-Maker/rules/BtP-Alpha-Rules.md`. If
   `scripts/parse-rules.mjs` or `scripts/unreleased.mjs` changed here, copy
   them across too.
2. In the Monster Maker, run `npm run parse-rules` (this also rebuilds its
   weapons and reference lists), then `npm run test:qa`. A test fails if you
   forget to re-parse.

Summonable creatures for Bestial and Spiritual Communion live in
`src/content/creatures.json`. Add one by appending its Monster Maker export
(`npm run check-monster -- <file> --json` in that repo).

## Checklist

- [ ] Written in Homebrewery in the existing format
- [ ] Source copied to `rules/BtP-Alpha-Rules.md` in both repos
- [ ] `npm run parse-rules` in both repos
- [ ] Mechanics added if the app should apply them
- [ ] `npm run test:qa` passes, and you've looked at it in `npm run dev`
- [ ] `npm run build-sheets` if Conditions or basic actions changed
- [ ] PR opened; `npm run test:all` passes before merging

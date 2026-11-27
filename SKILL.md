---
name: familysearch-tree-audit
description: >-
  Audit, verify, and clean up ancestral lines on FamilySearch Family Tree and
  cross-check primary records across genealogy sites (Find a Grave,
  FamilyTreeDNA, WikiTree, and state or national archives). Use whenever
  auditing a family line, checking record hints or duplicates, merging or
  detaching profiles, attaching sources, or documenting changes on FamilySearch.
---

# FamilySearch Tree Audit and Genealogy Verification

An unofficial, community-built workflow for auditing family lines on `www.familysearch.org`, verifying every claim against primary records, making only evidence-backed edits, and leaving clear first-person Collaborate notes. This skill is not affiliated with, endorsed by, or supported by FamilySearch International.

For site-specific quirks, API workarounds, and common pitfalls across FamilySearch, Find a Grave, FamilyTreeDNA, WikiTree, and archive websites, read [references/site-gotchas.md](./references/site-gotchas.md).

## Non-Negotiable Standards

1. **Audit first, verify second, edit third.** Never edit profiles during the initial inspection pass. Complete a read-only audit of the target profiles, verify every discrepancy against primary records (reading original images whenever accessible), and only then execute edits.
2. **Edit only on solid primary evidence.** Do not guess, invent dates, or merge same-named people without documentary proof tying them to the same family. When records conflict or lack proof (such as unsourced marriage dates, conflicting gravestone vs. census dates, possible infant deaths between censuses, or strong candidate parents with an unresolved census discrepancy), **leave the profile unchanged and flag the conflict in a Collaborate note**.
3. **Always post a thorough first-person Collaborate note.** Every edited, merged, or detached profile—including detached wrong-family profiles so other researchers see why a parent or child was removed—must receive a first-person (`I...`) Collaborate note in plain text (no Markdown; field limits are **255 characters** for Title and **10,000 characters** for Note body) in this exact two-part format:
   - **`Summary:`** Plain-English explanation of what I changed, what was wrong, and what proved the fix. Avoid technical jargon, ARK IDs, and internal shorthand so any family member can read it easily.
   - **`Technical details:`** Exact FamilySearch PIDs, full ARK citations, certificate/book/page/film numbers, Change Log history showing how the error entered the tree, and any unresolved conflicts left unchanged.
4. **Always enter a cited Reason Statement** on every field edit, merge, source attachment/detachment, and relationship change.
5. **Apply clear, literal prose.** Use active voice, simple sentences, and consistent terms (`profile`, `record`, `Collaborate note`, `detached`, `deleted`, `merged`, `attached`, `flagged`). Avoid metaphors and fluff. Format dates consistently as `d Mon YYYY` (e.g., `29 Oct 1939`) and standardize places (e.g., `County Co., ST` in the U.S., or the local equivalent jurisdiction).

## Workflow

### Step 1: Read-Only Tree Audit

Require the user to be signed in to FamilySearch in the browser (signed-out FamilySearch ignores place filters and blocks tree editing). Inspect every profile in the target line—plus spouses and affected children—without editing:

- **Vitals & Life Sketch:** Check Name (verify titles like `Rev.` live in the Title field rather than Given Name; check maiden vs. married surname; watch for given names mistaken for military ranks such as `Major` or `General`), Birth, Death, and Burial (unstandardized places, abbreviated months, typos, non-standard phrases like `"at his home in"`, funeral dates entered as death dates).
- **Other Information:** Flag malformed places (e.g., `Springfield, , Illinois`, extra parentheses `))`), blank or duplicated custom events, undated residences, redundant `Birth Name` alternates, and misspelled `Also Known As` entries.
- **Family Members:** Check for:
  - Stray single-parent slots left behind by old merges (e.g., an unsourced placeholder mother beside biological parents).
  - Impossible timelines (`Birth after Mother's Death`, births overlapping another marriage, children born before a prior spouse died).
  - Duplicate children or duplicate unmerged couples holding a missing marriage record.
  - Wrong mother assignments across multiple marriages.
- **Research Help:** Record all Data Problems, Possible Duplicates (with PIDs), and Record Hints.
- **Sources & Collaborate:** List attached sources (flagging wrong-county/wrong-person records, retired duplicate redirects, and duplicate citations) and read all existing Collaborate notes and discussions so you do not undo settled research.

### Step 2: Primary-Record Verification

Before making any edit, verify each anomaly against primary records:

1. **Read original images when available.** Indexes frequently misread handwriting (transposed letters, misread ages like `38` for `58`, or mangled surnames) or assign the wrong county or jurisdiction.
2. **Inspect the Change Log.** Before detaching parents, reverting a rename, or deleting an unsourced event, check the Change Log to see *who* added it, *when*, and whether a bad merge dragged in unrelated records.
3. **Never delete distinct records that look like duplicates.** Check exact ARK IDs and record subjects before detaching:
   - Two `NUMIDENT` sources on one person are often **distinct**: one is the person's own Social Security application and the other is a child's application naming them as parent.
   - Two `Find a Grave` sources may document a real burial cemetery and a separate cenotaph.
   - Two state death citations may index the death event vs. death registration, or two tax digests may index separate years or lists.
   - Only detach **identical** duplicates or **retired** citations that explicitly redirect to a surviving ARK.
4. **Cross-check family counts and probate divisions:**
   - Use 1900/1910 census `children born / children living` totals alongside every census household roster (1850–1950) to spot duplicate children or unrelated children from another family.
   - Use wills, estate returns, guardianships, and final receipts to separate children of first vs. second marriages.
   - Verify whether a wife's surname on a marriage record was a prior married name (check `Previously Married: Y` and earlier county marriages).
5. **Avoid creating junk stubs.** Do not create parent profiles from initial-only names (`W. L. Smith`, `C. M. Jones`) or `"NO RECORD"` death certificate fields; record them in a Collaborate note instead.

### Step 3: Batched FamilySearch Edits

Execute verified edits through the browser carefully:

- **Keep batches small to avoid context truncation.** Edit **2–3 profiles** per batch (and keep each batch prompt concise) when passing exact Collaborate note text and Reason Statements. If using a browser subagent or long-running browser session, start a fresh session after ~200–250 steps so context compaction does not drop instructions.
- **Standardize dates and places** via FamilySearch's Place Authority when editing Vitals or Events.
- **Prefer non-destructive flagging when uncertain.** If an unsourced child might have died in infancy between censuses, or an unsourced marriage date might come from a family Bible despite conflicting with a Social Security application, leave it intact and document the discrepancy in a Collaborate note.
- **Verify every write.** Confirm the updated Vitals, Family Members count, Sources count, and Collaborate count (`Collaborate (n)`) appear saved in the UI before moving on.

### Step 4: Update Local Research Logs (If Used)

If the user maintains local genealogy research logs or derived files in their workspace:

1. Update the relevant branch or topic log first. Cite every primary record inline with its ARK ID, certificate/book/page number, or Find a Grave memorial ID.
2. Keep family-knowledge confirmations clearly separated from record-sourced facts (for example, reserve a marker like `✅` strictly for facts confirmed directly by the user, never for record-only facts).
3. Update the main research log hub or index with today's date (`YYYY-MM-DD`), a summary of what changed, and the next research target.
4. Update any derived views (such as maps, timelines, or audit reports) only after the logs are updated.

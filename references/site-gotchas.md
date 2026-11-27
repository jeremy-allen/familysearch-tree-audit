# Genealogy Site Gotchas and Tool Reference

Verified quirks, workarounds, and common pitfalls across FamilySearch, Find a Grave, FamilyTreeDNA, WikiTree, and archive websites. Check this list before searching external genealogy sites so you do not repeat failed methods.

## FamilySearch (`www.familysearch.org`)

- **Collaborate Note field limits and formatting.** Title (`input[name="title"]`) has `maxlength="255"` (no UI counter); Note body (`textarea[name="text"]`) has `maxlength="10000"` with a live remaining-character counter in the UI. Notes render as **plain text** (no Markdown—avoid `**bold**` and backticks).
- **Signed-out searches ignore place filters.** Always confirm the user is signed in to FamilySearch in the browser before searching or auditing.
- **Never probe FamilySearch with `curl` or shell tools.** Use the signed-in browser session.
- **Multi-word full-text queries are ORed, not ANDed.** Searching `"John Smith" "Mary Jones"` returns hundreds of thousands of hits. Search a single quoted phrase and filter results programmatically in JavaScript.
- **Full-text API `textDocument` excerpts are truncated.** A record can match a search while the excerpt omits the target name. Open the image's Full Text view to read the whole page.
- **Avoid long multi-query loops in one tab.** Running 15+ full-text queries in one script can hit browser timeouts. Run 3–5 searches per call.
- **Full-text `q.groupName` drops its filter after 300 results (3 pages of 100).** To read an entire film:
  1. POST `{type:"film-data",args:{dgsNum:"<DGS>",state:{i:"1"},locale:"en"}}` to `/search/filmdatainfo/film-data` to get the image list.
  2. GET each image's OCR text from `sg30p0.familysearch.org/service/records/volunteer/orchestration/sls/image/records/<ark>` using the session's Bearer token and an `FS-User-Agent-Chain` header (8 parallel requests read ~575 pages in ~40 seconds).
- **Locked images (FamilySearch Center / affiliate library only).** Some vital, probate, and land record films cannot be viewed from home. Record the film, DGS, and image number, and note that the image is locked.
- **Find a Grave numeric memorial IDs on FamilySearch.** FamilySearch's Find a Grave Index pages do not always expose the numeric Find a Grave memorial ID in the indexed DOM table (only behind the external `View on findagrave.com` button). Record the FamilySearch ARK ID alongside any known Find a Grave memorial ID.
- **Common indexing and filming errors to watch for:**
  - **Duplicate census film items:** A single microfilm reel sometimes films the same Enumeration District twice under two different item numbers, with the second item mis-tagged under a neighboring district or township. Compare original images before detaching, and keep the accurately tagged item.
  - **Misstandardized counties:** Census indexes frequently standardize a county to the wrong jurisdiction even when the original image header clearly states the correct county and state. Always check the image header.
  - **Handwriting misreads:** Automated and volunteer indexes commonly misread ages (e.g., `38` for `58`), middle initials, and phonetic surnames.
  - **Misfiled books and manuscripts:** Digitized genealogies and county abstract books on microfilm are occasionally cataloged under a neighboring film's title or an unrelated place name. Verify by DGS number and image range rather than relying only on catalog titles.

## Find a Grave (`www.findagrave.com`)

- **Blocks automated fetch via `robots.txt`.** Always inspect Find a Grave in the browser, never via `curl` or web fetch.
- **Search ignores `location=` without `locationId`.** Use the site's location picker or supply the matching `locationId` parameter when filtering searches by county, parish, or state.
- **Verify dates against primary records.** Find a Grave memorials frequently copy obituary **funeral dates** as death dates or repeat bad user-tree merges (such as substituting a married name for a maiden name). Always prefer death certificates, NUMIDENT/SSDI, or clear gravestone photos.

## FamilyTreeDNA (`www.familytreedna.com`)

- **Public surname project URLs:** Use `familytreedna.com/public/<project-slug>?iframe=ydna-results-overview`. Note that `<project-slug>` is sometimes hyphenated or capitalized differently from the surname alone (e.g., `surname-ydna` or an alternate spelling).
- **Discover haplogroup paths:** `discover.familytreedna.com/y-dna/<SNP>/story` and `/path` verify exact SNP equivalences across testing companies and downstream phylogenetic paths.

## U.S. State Archives & Regional Repositories

- **Library of Virginia (LVA):**
  - Working catalog host: `lva.primo.exlibrisgroup.com` (`vid 01LVA_INST:01LVA`), not `lva-virginia.primo.exlibrisgroup.com`.
  - Chancery Records Index is searchable by county and surname and is invaluable for separating same-named colonial and early-republic Virginians.
  - Land patent scans are hosted as bi-level TIFFs at `image.lva.virginia.gov/LONN/...`; convert to PNG (e.g., with `sips -s format png` on macOS or ImageMagick) when viewing locally.
- **North Carolina Digital Collections (`digital.ncdcr.gov`):** IIIF server returns at most 512 px per request; fetch 512-px tiles and stitch them when reading full colonial wills or large manuscripts.
- **Vital records privacy windows:** State and national privacy closures vary widely (often 50–100 years for birth certificates and 25–50 years for death certificates). Check the jurisdiction's closure rules before assuming a missing online index means no record exists.

## WikiTree, RootsWeb, Archive.org, & Geni

- **WikiTree & RootsWeb:** Return empty pages to plain `curl`; open in the browser.
- **Geni (`geni.com`):** Blocks automated fetches and mirrors unverified user trees; treat snippets as unverified leads only.
- **Archive.org lending books:** Lending-only volumes (such as digitized county will and deed abstract books) return `401` to automated fetches; check FamilySearch full-text search for digitized copies of the same abstracts.

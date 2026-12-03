# Memorial Parkway Community Association — By-Laws review

This is a repository-ready review package, not a published or adopted governing instrument.

## Structure
\
MPCA-Bylaws/\
│\
├── README.md\
├── comparison.md\
├── comparison.csv\
│\
├── sources/\
│   ├── Original_ByLaws.pdf\
│   └── Modernized_ByLaws.pdf\
│\
└── versions/\
    ├── 1974-original.md\
    └── 2026-06-02-draft.md\

## Source file integrity (SHA-256)

### Top
- `README.md` : `92148c06e19eb04d2716beafd1cba0feb656eddc4a1678d673da8a53eef5cd38`
- `comparison.csv` : `5f62975042137299d65c246dd6d3ac4ac8d63b1071ff9b76c90856e022ff9534`
- `comparison.md` : `a41acddce82e51a232f60036bda55a2fcf495e53d1b7db20433b4a6111ca4eb2`\
### sources:
- `Modernized_ByLaws.pdf`: `525441b9970e73a669a700833f21c86a162209414ee664f17b902699e16a69d3`
- `Original_ByLaws.pdf`: `8cf43c73083a1e1ac707f8ce5ec53c20a5912fca8a11206b81cb9208526b2392`\
### versions:
- `1974-original.md`: `d5a914289eea2308a034fb7d88c27d8856fd379b18576f6519eeefa9171d019f`
- `2026-06-02-draft.md`: `570f631788821bced6187c4685540366fd3e691d279b97240f4a2322002627bb`

## Contents

- [Side-by-side comparison](comparison.md): clause-aligned analysis with stable issue IDs, source page references, and review priorities.
- [CSV comparison](comparison.csv): identical review entries for filtering or an issue tracker.
- [1974 text snapshot](versions/1974-original.md): manually transcribed from the scan, with line-wrap hyphens and formatting normalized; handwritten execution details and signatures represented by annotations. It should be independently proofread against the scan before use as an authoritative transcription.
- [2026-06-02 draft text snapshot](versions/2026-06-02-draft.md): extracted from the draft PDF text layer, normalized for headings and paragraph wrapping; repeating draft/page footers removed. The date and draft status are retained in its filename and this README.
- [Original PDF](sources/Original_ByLaws.pdf) and [draft PDF](sources/Modernized_ByLaws.pdf): original, unchanged source files; authoritative for wording in this review, not verified as current recorded instruments.

## Recommended Git workflow

1. Commit the source PDFs, dated snapshots and comparison as the review record. Keep adoption status explicit.
2. For GitHub's native side-by-side redline, use a stable path on a dedicated version-history branch (not the published current-law branch):

   ```sh
   git switch -c bylaws-history
   cp versions/1974-original.md bylaws.md
   git add bylaws.md
   git commit -m "Baseline: transcribed 1974 bylaws"
   git tag bylaws-1974-baseline
   cp versions/2026-06-02-draft.md bylaws.md
   git add bylaws.md
   git commit -m "Proposal: committee draft 2026-06-02 (not adopted)"
   git tag bylaws-2026-06-02-draft
   git diff --word-diff bylaws-1974-baseline bylaws-2026-06-02-draft -- bylaws.md
   ```

3. On GitHub, compare the two tags and select the **Split** view for `bylaws.md`. Keep subsequent edits at that same path. The comparison table is better for moved/renumbered provisions; automated diffs can misalign those sections.
4. Add decision, reviewer, date and resolution fields to the CSV or GitHub issues; reference the stable IDs (e.g. `III-06`). Do not rewrite the historical source files.
5. Before publishing, independently verify the original scan transcription, recording references, applicable governing documents and current legal requirements. Do not label the 2026 proposal adopted until approval is established.


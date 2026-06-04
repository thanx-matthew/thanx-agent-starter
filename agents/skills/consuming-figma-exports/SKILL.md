---
name: consuming-figma-exports
description: Use when working with Figma design screenshots or mockups that were exported into a figma_export directory (grouped PNGs plus a manifest.json). Explains where to find the assets, what to ask and prompt the user about, how to read and consume the manifest, and stresses that the export is a potentially incomplete snapshot with heuristic groupings. Triggers on figma_export, manifest.json, design reference, mockups, design screenshots, UI reference, "build this screen from Figma".
allowed-tools: Read, Glob, Grep
---

## Context

- figma_export directories found: !{find . -maxdepth 4 -type d -name figma_export 2>/dev/null | head -5}
- manifest files found: !{find . -maxdepth 6 -name manifest.json -path '*figma_export*' 2>/dev/null | head -5}

## What this output is

A figma_export directory is produced by the Figma export plugin (from the figma-scraper repo). It holds PNG screenshots of individual app pages from a Figma design, organised into folders, plus a manifest.json that describes every screenshot. It exists so an agent that can only see one image at a time still gets the grouping and source context for each screen.

Folder layout:

```
figma_export/
  manifest.json
  <Section>/<Sub-section>/<Page name>.png      e.g. General Settings/Brand Voice/RAI - Brand Voice.png
  _ungrouped/<inferred label>/<Page name>.png   loose frames grouped by a positional guess
```

## Step 1: Locate the assets

1. Check the Context block above for a figma_export directory and a manifest.json.
2. If none is found in this repo, do not assume the design does not exist. Ask the user where the export lives, or whether it still needs to be generated. If it needs generating, point them at the figma-scraper repo (run receiver.py, then the "Export pages" plugin in the Figma desktop app).
3. Always read manifest.json first. It is the index. Do not glob the PNG folders and guess.

## Step 2: Ask and prompt the user before relying on the export

Surface these questions when a user asks you to build, match, or reference a screen from the export:

1. Currency: ask when the export was last regenerated and whether the Figma design has changed since. The export is a point-in-time snapshot, not a live view.
2. Scope: confirm which Figma page and revision this export came from (manifest.json records page_name). A design file often has many revisions; the export covers only the one that was scraped.
3. Completeness: if the screen the user wants is not in the manifest, ask whether it is missing because it does not exist yet, or because it was not captured (see Step 4). Do not silently conclude it is absent.
4. Source of truth: if a screenshot looks stale or ambiguous, prompt the user to open the figma_link for that entry and confirm against live Figma.

## Step 3: Consume the manifest

manifest.json shape:

```
{
  "page_name": "R10",            page/revision that was scraped
  "count": 66,                    number of PNGs written
  "source": "figma-plugin",      "figma-plugin" (preferred) or the REST scraper
  "pages": [
    {
      "file": "General Settings/Brand Voice/RAI - Brand Voice.png",
      "node_id": "1510:3864",
      "name": "RAI - Brand Voice",
      "category": ["General Settings", "Brand Voice"],
      "category_source": "section",   "section" | "inferred" | "none"
      "figma_link": "https://www.figma.com/design/.../?node-id=1510-3864",
      "bbox": { "x": 0, "y": 0, "width": 400, "height": 800 },
      "inferred_label_offset": { "dx": 10, "dy": -40 }   present only when inferred
    }
  ]
}
```

How to use each field:

- file: path to the PNG, relative to the figma_export directory. Read it to view the screen.
- category plus category_source: the grouping. Trust section groupings. Treat inferred groupings as guesses (see Step 4).
- figma_link: open this to inspect the live source node when a screenshot is unclear or possibly stale.
- name: the Figma layer name. Duplicate names are disambiguated on disk with a numeric suffix, for example "RAI - Brand Voice [2].png".
- bbox: the frame size in Figma pixels. Useful for telling a full page apart from a small modal or fragment.

To find screens, filter the pages array by category or by name rather than browsing folders blindly.

## Step 4: Treat the output as potentially incomplete

This is the most important part. The export is never guaranteed to be a complete or current picture of the design. Always reason with that in mind, and tell the user when a gap might matter.

Known sources of incompleteness:

- Snapshot staleness: the PNGs reflect the design at export time only. If the design changed since, the export is wrong and must be regenerated.
- Inferred groupings are heuristic: any entry with category_source of "inferred" was placed by nearest-label-above proximity, not by an authoritative Figma section. A large inferred_label_offset.dy (for example several hundred to a couple thousand pixels) means the nearest heading was far away and the grouping is low confidence. Verify against the PNG or figma_link before trusting it.
- Single page only: the export covers one Figma page or revision (page_name). Other pages, revisions, and backup boards are not included.
- Granularity ceiling: only top-level page frames are captured. Sub-components, nested layers, and the inner parts of a page are intentionally not exported as separate images.
- States not in the design: hover, focus, expanded, error, loading, and empty states exist only if the designer drew them as their own frames. Absence in the export does not mean the state is undefined.
- Minimum size filter: frames below a minimum size threshold are skipped, so very small frames may be missing.
- Noise excluded by design: pasted bitmap rectangles, stray text labels, and connector arrows are deliberately omitted.
- REST fallback gaps: if source is not "figma-plugin", the export may have come from the rate-limited or paywalled REST path and could be partial. count tells you how many images were actually written.

When something the user expects is not present, prefer asking or checking Figma over assuming it does not exist. State your uncertainty plainly rather than presenting the export as exhaustive.

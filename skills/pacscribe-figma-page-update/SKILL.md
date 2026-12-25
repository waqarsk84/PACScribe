---
name: pacscribe-figma-page-update
description: Update a PACScribe page design in Figma from a Word content doc - replace text in place, add new sections in the page's own style, and handle images with real photos only.
---

# PACScribe – Figma page update from a content doc

Use when Waqar shares a PACScribe Figma page link plus a Word (.docx) content file and asks to update the text and design any new sections.

## Workflow
1. Read the .docx (pandoc to markdown). Read the project doc "claude/PACScribe Working Rules.md" and follow it.
2. Load figma-use + figma-generate-design skills, create a Figma session, get metadata and a full screenshot of the page frame.
3. Dump every text node (id, parent, characters, styled segments, list options) with a read-only use_figma call.
4. Map doc → layers. For each layer compare normalized text (collapse whitespace, straight quotes). Update only the ones that differ, in the same layer:
   - load fonts first; keep the base style; re-apply bold ranges (heading bold phrase, bullet labels up to the colon);
   - re-apply list options and indentation for bullet lists;
   - also update hidden duplicate layers (e.g. FAQ answer states).
5. List doc sections/items that have no layer yet → these are new designs.
6. New rows/cards: clone the closest existing component/row on the page (keeps styles), insert at the doc's position, fill text from the doc. Do not move or flip existing elements without asking.
7. New sections: build from the page's own styles (tinted cards #E3EFF8 / #EEEDF6 alternating, radius 20, no stroke, CTA gradient #1480DA → #785DC7, Plus Jakarta Sans, 42 headings Regular + Bold phrase, 26 SemiBold titles, 16/26 body). Make repeated cards a local component with TEXT properties. Clear default white fills on script-made auto-layout frames. Equalize card heights per row.
8. Images: real clinical photos only, relevant to the exact text, varied compositions, bright cool-blue grade, full-bleed, no readable patient data or vendor logos. Figma AI generate_image returns illustrations – do not use it for photos. Reuse real photos from other pages of the PACScribe file (search large IMAGE fills, preview, pick), or ask Waqar for photos. Mark temporary ones "placeholder – replace".
9. Fix heights: grow rows whose text overflows; resize the fixed-height outer page frame to the inner auto-layout height.
10. Verify with one full-page screenshot: no clipping, no placeholders, no dark/odd images, every visible word exists in the doc.
10b. Mobile frame (402): repeat steps 3–9 on the mobile page. Match text by content, edit instance text in place, update FAQ through the Question/Answer component properties, add new feature cards by cloning an existing card, and turn long repeated sets into a swipe carousel cloned from the page's existing carousel. Flag (don't fix) any section order that differs from the doc.
11. Report briefly: what changed, what was new, every design decision I made, and anything needing Waqar's input (images, CTA rule conflicts).
12. End of task: add new learnings to "claude/PACScribe Working Rules.md" and propose an update to this skill.

## Never
- Write any copy that is not in the doc.
- Change layout, image side, or styles of existing sections without approval.
- Use vector/illustration/3D images, or the same image twice on a page.

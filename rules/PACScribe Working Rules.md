# PACScribe – Working Rules (agreed with Waqar)

Apply to every PACScribe task (Figma pages, sections, mobile, handoff). Updated at the end of every task with anything new learned.

## 1. Content
- Every visible word comes from the content doc (Word file) or the approved desktop design. Never write copy myself. If something is missing or unclear, ask first.
- Replace text inside the same existing text layer; keep its styles (font, size, bold labels, bullet lists).
- Follow the doc's section and item order. If the doc order moves a block, say so clearly.
- Only update what differs; report what changed and what already matched.
- Meta title/description are for the developer, not the Figma design.

## 2. Design changes need approval
- Do not move, swap, flip or restyle existing elements (e.g. image left/right, layout order) on my own. If a design decision is needed, ask first or at least flag it clearly as my decision.
- New sections must reuse the page's existing look: same card styles, colours, radii, gradients, icons and spacing. No generic white outlined cards.
  - Cardiology page reference: tinted cards #E3EFF8 / #EEEDF6 (alternating), radius 20, no stroke; CTA gradient #1480DA → #785DC7; Plus Jakarta Sans; headings 42 Regular + Bold phrase; card titles 26 SemiBold; body 16/26.
- Auto-layout frames created by script get a default white fill – clear it.
- After content grows, resize any fixed-height outer frame so nothing is clipped (FAQ/footer).

## 3. Images (very important)
- Real clinical photography only. Never vector, flat, illustration, cartoon or 3D-render style.
- Every image must match its exact text (e.g. measurement tools visible for "Measurements", two studies side by side for "Comparison").
- Vary compositions across rows; not the same over-the-shoulder pose everywhere.
- Match neighbouring images: bright, clean, cool blue grade; full-bleed photo (no device mockup on grey background). Check that no image looks dark next to others.
- No readable patient data, no vendor logos, avoid images already used elsewhere on the same page.
- Figma AI generate_image (all models tried, Dec 2026) produces illustration-style images, not photos – do not use it for photos. Instead: reuse real photos already in the PACScribe Figma file, or ask Waqar for stock/own photos. If AI credits are used, say so.
- Mark any temporary image clearly (layer name "placeholder – replace") and tell Waqar.

## 3b. Mobile version of a page
- Apply the same doc text to the mobile frame. Match by text, not by position. Instance text is edited in place; FAQ items use component properties (Question/Answer), so update those with setProperties.
- New feature rows on desktop = new feature cards on mobile (clone an existing card, same real photos as desktop).
- Long repeated sets (e.g. 9 modalities) become a swipe carousel cloned from the page's existing carousel (300 px cards, dots + arrows, Viewport overflow = horizontal scroll). Mobile card: 20/24 padding, 44 px gradient icon tile, title 20/28 SemiBold, body 14/22.
- Closed FAQ items still store an Answer property that shows when opened in the prototype. Always check and update the Answer of closed items too, then preview each one in the Open state and set it back to Closed.
- A carousel cloned by detaching an instance loses its prototype. Rebuild it as a component set (one variant per slide, Track shifted 312 px, active dot) with Next/Prev ON_CLICK and Viewport ON_DRAG → CHANGE_TO, Smart Animate ease-out 300 ms, then place an instance. Always run a prototype check on new sections before saying they're done.
- If the mobile section order differs from the doc (e.g. Closing CTA above FAQ), flag it and ask; don't move it on my own.

## 3c. Desktop prototype
- Prototype work must not change any text or the static look. Turn buttons and FAQ items into components whose default variant is the exact current design, then swap in instances and compare sizes before/after (they must match).
- Buttons: Default/Hover/Pressed like mobile (hover = +white 14% overlay, pressed = +black 16%; ghost = white 12% / 22% fill), Dissolve ease-out 150 ms, ON_HOVER and ON_PRESS on the Default variant, plus Hover → Pressed.
- FAQ: Open/Closed variants, Smart Animate ease-out 250 ms on click; keep each item in the state it shows now. Closed icon = Font Awesome 6 Pro Regular codepoint U+F055 (ligature names don't render there).
- After combineAsVariants, read component property keys from the set. Variants cloned inside a set lose their text property bindings – re-bind them. If one item differs in size (e.g. answer width), add a variant instead of accepting a size change.
- Header nav hover: the gradient outline is one absolute "Hover outline" layer in a nav component set (one variant per item); each item ON_HOVER → CHANGE_TO its variant with Smart Animate ease-out 200 ms so the outline slides. Outline = item width + 6 px each side (nav gap is 12), Platforms keeps its original outline.
- White call button: hover #E3EFF8, pressed #C9E0F0 (proposal, shown to Waqar for approval).
- Add a flow starting point for the frame and run a full-page screenshot + text check at the end.

## 4. Communication
- Answer yes/no questions directly first, then the short reason.
- Own mistakes plainly, fix them, and don't repeat them.
- Reply in simple English / Roman Urdu as Waqar writes.

## 5. Saving and delivery
- At the end of every task: add new learnings to this rules doc and to the PACScribe skill (propose the skill update).
- Weekly: package the PACScribe skills, push them to GitHub (waqarsk84/PACScribe, skills folder) and send the .skill file here for download.

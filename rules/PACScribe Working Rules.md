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

## 4. Communication
- Answer yes/no questions directly first, then the short reason.
- Own mistakes plainly, fix them, and don't repeat them.
- Reply in simple English / Roman Urdu as Waqar writes.

## 5. Saving and delivery
- At the end of every task: add new learnings to this rules doc and to the PACScribe skill (propose the skill update).
- Weekly: package the PACScribe skills, push them to GitHub (waqarsk84/PACScribe, skills folder) and send the .skill file here for download.

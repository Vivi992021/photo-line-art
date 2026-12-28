# Line Art Prompt (English, default)

This is the prompt sent to the image model. Use English by default: most image models follow English more consistently. The Chinese version is for reading and for tools that work better in Chinese.

Send three things together: the photo, one style reference image, and this prompt with the brackets filled in.

## Template

```text
Image 1 is the photo to redraw. Image 2 is a style reference only: match its line quality, level of simplification and amount of white space. Do not copy its subject or composition.

Redraw Image 1 as a minimal continuous line drawing.

What to draw:
- Focal point, drawn in detail: [e.g. the round white chrysanthemum in the center]
- Supporting elements, a few strokes each (max 2): [e.g. one rose on the left, one lily petal below]
- Leave out entirely: [e.g. all other flowers, wrapping paper, water drops, background]
- Signature of the photo, hinted with 1 to 3 strokes: [e.g. two thistle heads at the top]

Line: one long, unbroken, pure black pen line, like a fine-liner drawn without lifting the pen. Smooth, confident curves. Only a few lifts in the whole drawing. Lines that run outward end softly in the white space. [STROKE]
Simplification: draw at most 3 items in detail. Merge repeated things into one flowing line. Draw outlines only and leave every surface empty white.
Composition: [LAYOUT] The subject sits fully inside the frame with white space on all four sides. At most one horizon or table line.
Fidelity: everything drawn exists in the photo. For faces, keep the face shape, hairstyle and placement of features; match the pose, hand positions and left-right orientation.
Pure white background.
Avoid: color, gray tones, shading, hatching, texture, sketchy or broken strokes, text, signatures, borders.
```

## Replaceable sentences

**[STROKE]**

- Single portrait, still life, flowers, animal: `Line width is mostly uniform; key outlines may be slightly bolder.`
- All other subjects: `Keep one uniform line width throughout.`

**[LAYOUT]**

- Landscape orientation: `Horizontal layout. The subject spans half to three quarters of the width and less than half of the height; at least 60% of the image is pure white. The subject may sit off-center, following the photo's visual weight.`
- Portrait orientation: `Vertical layout. The subject fills half to four fifths of the height; at least half of the image is pure white.`
- Near-square: `The subject fills half to 70% of the frame; at least half of the image is pure white.`

**Subject add-ons** (append under "What to draw")

- Group photo: `The whole group is one subject. Keep the arrangement and roughly the number of people. Give faces to the 1 to 3 people in front; draw everyone else as one continuous line of heads and shoulders, without faces.`
- Interior: `Use at most 3 lines for walls and floor and draw only 3 or 4 representative objects.`
- Bouquet or many flowers: `Draw one flower in detail and at most two more as simple outlines. Suggest the rest of the bouquet with 2 or 3 loose petal or leaf lines.`

## Correction lines

When a result fails the checklist, append one line in the same conversation and regenerate:

| Problem | Append |
|---|---|
| Sketchy, short or broken strokes | Redraw with long continuous lines, as if drawn without lifting the pen. |
| Gray or brown lines | Use pure black lines on pure white. |
| Too busy or even | Outside the focal point, remove half of the lines. |
| Looks traced | Merge outlines, use longer lines, draw less interior structure. |
| Subject too small or cropped | Enlarge the subject to over half the frame, with white space on all sides. |
| Garbled text | Remove all text; signs keep only their outline. |
| Hatching or shadows | Remove all hatching and shading; keep outlines only. |
| Face doesn't resemble | Keep the face shape, eye spacing and mouth from the photo; do not beautify. |
| Pose became symmetrical | Restore the hand positions from the photo exactly. |
| Group reduced to a few people | Keep everyone; draw the back rows as one continuous line of heads and shoulders. |

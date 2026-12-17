# Akṣaras and Graphemes

An **akṣara** in the Editor is two things at once: a shape outlined on the manuscript image, and a
sequence of graphemes that says how that shape is read.

![The akṣara editor: grapheme sequence, text-critical marks, and akṣara properties](/images/editor/aksara-editor.jpg)

## An akṣara is a sequence of graphemes

This is the part that surprises people. The grapheme catalogue does not contain syllables — searching
it for `sa` returns nothing. It contains the individual signs the syllable is built from:

- consonants — `k`, `k̲`, `kh`, `v`, `v́`, `vh`, `ś` …
- vowels — `a`, `ā`, `ă`, `i`, `u` …

So the akṣara **śu** is recorded as two graphemes, `ś` + `u`, and appears in the pane as two chips:

> `ś` Consonant &nbsp;&nbsp; `u` Vowel

Recording the components rather than the syllable is what lets the Viewer's
[paleography view](/viewer/paleography-view) group signs, and what lets a token start or end in the
middle of an akṣara.

## Drawing an akṣara

In **Akṣaras** mode, click **Draw** at the top left of the image or press **P** when the image
pane has focus. To give it focus, click a blank area of the image. The shortcut is inactive
while you type in a field.

1. **Click once for each point** around the sign.
2. **Close the shape** by clicking the first point again, or double-clicking.

An on-screen prompt repeats this while the tool is armed, along with **Cancel drawing**.

Trace the ink rather than boxing it. The outline is what the Viewer cuts out for the paleography
view and the akṣara inspector, so a tight outline gives a usable sign chart and a loose one does not.
If the image has an [ink mask](/editor/ink-masks), the Editor can do the tracing for you — see
[Fitting the outline to the ink](#fitting-the-outline-to-the-ink).

Completing the shape opens the akṣara editor on the right.

## Fitting the outline to the ink

When the image has an [ink mask](/editor/ink-masks), the akṣara editor opens with an **Outline**
section above the grapheme sequence. Images without one do not show the section; draw by hand as
above.

**Fit to ink** replaces the shape you drew with a single outline traced around the ink inside it. So
the drawing can be quick: a rough polygon that takes in the whole sign and nothing else is enough.

- Only ink **inside** your shape counts. Take in the whole sign — detached vowel signs and anusvāra
  included — but keep the neighbouring signs out.
- Separate parts of the sign are joined into one outline, holes are filled, and small specks are
  ignored.
- The first fit on an image can take a moment while its mask downloads. Later fits are immediate.

Once fitted, the button is disabled — *Already fitted — adjust the threshold in Fit settings*. Drag
a vertex and it becomes available again, fitting from your edited shape. **Revert** puts back the
shape you had before fitting.

**Fit settings**, collapsed by default:

| | |
| --- | --- |
| **Threshold** | How sure the mask must be that a pixel is ink, `0.05`–`0.95`, default `0.50`. Lower gives fuller outlines but more stray marks; higher gives tighter outlines but may drop faint strokes. Moving it re-fits from the shape you drew, not from the last result. It returns to `0.50` when the page is reloaded |
| **Auto-fit after drawing** | Fits as soon as you close a new shape. Remembered in this browser |

*No ink detected at this threshold* leaves your shape as it was — lower the threshold, or draw a
larger shape.

Nothing is stored until **Save**; a fitted outline is saved exactly like a hand-drawn one.

::: info When Fit to ink is not available
If the mask is still being made, or failed, the Outline section says so in place of the buttons. See
[Ink Masks](/editor/ink-masks#what-contributors-see).
:::

## Filling in the editor

**Grapheme sequence** — the **+** adds a slot and opens the picker straight away. The picker
searches from the start of the transliteration, so `k` finds `k`, `k̲`, `kh`, `kh̲`. Each chip can be
clicked to reselect it, and **Remove grapheme** deletes it. Add the graphemes in the order they are
read. If you already know the reading, you can also [type the whole akṣara](#typing-a-whole-aksara).

**Text-critical marks** — apply to the *selected grapheme*, not the whole akṣara. See
[Text-Critical Marks](/editor/text-critical-marks).

**Akṣara properties** — apply to the whole sign:

| | |
| --- | --- |
| **Clarity** | How legible the sign is, `0`–`5` |
| **Obscuration** | What is in the way — *Scratch*, *Fold*. More than one may be chosen |
| **Notes** | Free text |

To save a new or edited akṣara, click **Save** or press **Ctrl+Enter** (**⌘+Enter** on Mac)
while the akṣara editor has focus. Close any open dropdown first. In **Notes**, **Enter** on
its own starts a new line.

After you save or cancel, focus returns to the image unless you've moved to another control.
Press **P** to draw the next akṣara without clicking the image again.

### Typing a whole akṣara {#typing-a-whole-aksara}

The **Transliteration of the whole akṣara** field is always visible under **Grapheme sequence**,
above the chips. It starts blank even when you edit an existing akṣara.

1. Type one whole akṣara without spaces. Include
   [text-critical marks](/editor/text-critical-marks#the-six-marks) if needed.
2. To review the graphemes first, click **Parse** or press **Enter**. To parse and save in one
   step, click **Save** or press **Ctrl+Enter** (**⌘+Enter** on Mac).

If the akṣara already has graphemes, **Parse** changes to **Replace**. Both previewing and
saving a typed reading replace the entire sequence and its marks, including unsaved changes.
To keep the current chips, press **Esc** in the field to clear the typed reading. Use **+** to
add just one grapheme.

The Editor takes the longest catalogue match at each step. All three readings below give you
two chips, `th` (consonant) and `a` (vowel). The brackets tell the Editor which readings are uncertain.

| You type | `th` | `a` |
| --- | --- | --- |
| `tha` | Unmarked | Unmarked |
| `[th]a` | `[ ]` | Unmarked |
| `[tha]` | `[ ]` | `[ ]` |

When you preview a reading, the field clears and the first chip is selected. A gold dot marks
each chip with a text-critical mark. Select any chip to change it in the picker, adjust its mark
or remove it.
The outline and akṣara properties stay as they were. Click **Save** or use the save shortcut
when you're happy with the preview.

If the Editor [rejects the reading](/reference/troubleshooting#typing-errors), it highlights the
problem and leaves the existing chips and marks intact. Nothing is saved. Correct the text and
try again, or press **Esc** in the field to discard what you typed.

## Editing an existing akṣara

Click its outline on the image, or a cut-out in the akṣara table. The editor opens on it, and the
outline grows **vertex handles** — drag them to correct the shape. Click **Save** or press
**Ctrl+Enter** (**⌘+Enter** on Mac) in the akṣara editor to save the outline and graphemes together.

Dragging the body of a selected outline pans the image. To move the whole outline, use
[Move akṣaras](#moving-aksaras-together).

[Fit to ink](#fitting-the-outline-to-the-ink) works here too, taking the existing outline as the
area to search. An akṣara outlined in several parts comes back as a single outline.

**Delete** removes the akṣara. Any token using its graphemes loses them.

![An akṣara selected for editing, with vertex handles on its outline](/images/editor/aksara-selected.jpg)

## Moving akṣaras together

After [replacing a reconstructed image](/editor/images#replacing-an-image-file), a fragment may have
moved while its akṣara outlines stayed in their old positions. **Move akṣaras** lets you reposition
one outline or a group on the **current image of the current edition**. It preserves the shapes,
their spacing, graphemes, and token links; it translates them without rotating or resizing them.
Other editions must be realigned separately by their owners.

1. Choose **Akṣaras** in the header. Save or cancel any open akṣara edit and finish or cancel drawing.
2. Click **Move akṣaras**, the four-arrow button directly below **Draw** at the top left of the image.
   The right pane becomes **Move akṣaras**, with instructions and a count of selected signs.
3. Select the akṣaras to move using the gestures below. Selected outlines are amber.
4. Drag any selected akṣara to move the whole group. The right pane reports **Moved by … px**,
   horizontally then vertically. Positive values mean right and down. The group stops at the image
   edges; it cannot be dragged outside the picture.
5. Press **Save** to store the placement, or **Cancel** to restore the previous positions. Save moves
   the whole group together and clears the selection; Cancel keeps the selection for another try.
   Move mode stays open, so you can repeat for the next fragment.

| Gesture | What it does |
| --- | --- |
| **Click an akṣara** | Selects that akṣara alone |
| **Ctrl + click** (Mac: **⌘ + click**) | Adds an akṣara to the selection, or removes it |
| **Shift + drag** | Draws a selection box, replacing the selection |
| **Ctrl + Shift + drag** (Mac: **⌘ + Shift + drag**) | Adds the akṣaras inside the box |
| **Drag a selected akṣara** | Moves the whole selected group |
| **Drag elsewhere** without Shift | Pans the image |
| **Esc** | Clears the selection when no move is pending |

A box selects only akṣaras **fully enclosed** by it. If an akṣara has several outlines, all its
parts must fit inside the box, and they move as one sign. Panning does not change the selection.

Once you have moved the group, the selection is locked until you **Save** or **Cancel**. You can
still drag the group again or pan to check its placement. If saving fails, the error appears in the
right pane and the pending placement stays on screen; try **Save** again or **Cancel**.

Drawing is disabled during Move mode. The akṣara table still highlights signs when you hover over
them, but clicking rows or cut-outs does not select anything or open the akṣara editor.

To leave, click **Exit move mode** in the right pane, or click the active **Move akṣaras** button
again. If a move is pending, choose **Discard** or **Keep editing** when asked.

::: warning Save before switching away
Switching image, edition, or header mode exits Move mode and discards an unsaved move **without
asking**. Save or Cancel before switching. These switches do not cancel a save already sent.
:::

## The akṣara table

The bottom pane lists every akṣara on the current image, one row per reading, with each instance as
a cut-out — the same sign chart the Viewer offers, built as you work.

- **Search** filters by whole akṣara, comma-separated: `ta, ṭa, da, ḍa`.
- **Polygon** switches the cut-outs between a padded rectangle and the traced outline.
- **Clicking a row** highlights every instance of that reading on the image; **clicking a cut-out**
  selects that one instance and opens it for editing. These click actions are disabled in
  [Move mode](#moving-aksaras-together).

Blank cut-outs are akṣaras with no surviving ink — restorations, whose outline is a placeholder
rather than a trace.

::: tip The count and the table are counting different things
The number in the right-hand pane is the akṣara count for the **whole edition**; the table lists the
**current image** only. On a single-image text they agree.
:::

## The vowel carrier

The Editor writes a **vowel carrier** — a zero-onset consonant — before any vowel that opens an
akṣara or follows another vowel. It is stored, but never shown: it is not in the grapheme picker,
and it is stripped again on display.

You will only notice it in its effects. `a` followed by `i` renders as **aï**, and `a` followed by
`u` as **aü**, because the carrier between them marks the two vowels as separate rather than a
diphthong. There is nothing to do about it — the Editor inserts and hides it for you.

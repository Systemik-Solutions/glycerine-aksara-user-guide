# The Workspace at a Glance

The Editor is one screen: a header, and three panes that always keep their places.

![The Editor in Akṣaras mode: manuscript image top left, akṣara table below, akṣara editor on the right](/images/editor/aksara-mode.jpg)

- **Top left — the image.** The manuscript, deep-zoomable, with every akṣara of the current edition
  outlined on it.
- **Bottom left — the akṣara pane.** All currently outlined akṣara segments.
- **Right — the inspector.** Whatever you currently have selected.

All three dividers can be dragged.

## The three modes

The switch in the middle of the header is the most important control in the Editor. It changes what
the bottom and right panes contain — and, with them, what a click on the image means.

| Mode | Bottom pane | Right pane | Clicking the image |
| --- | --- | --- | --- |
| **Akṣaras** | The akṣara table, one row per sign | The akṣara editor | Selects one akṣara to edit |
| **Tokens & Lines** | The transcription, line by line | The token inspector | Picks akṣaras to build a word from |
| **Sequences** | The sequence tree | The sequence inspector | — |

The image pane never changes place, but the outlines on it are recoloured to suit the mode. In
Tokens & Lines, for instance, they are shaded by how much of each akṣara has already been used by a
word.

**Switching modes clears the current selection**, deliberately — a selected akṣara and a selected
token are different kinds of thing. If you have an unsaved inspector draft, you are asked before the
switch goes through. Pending moves follow the separate rules below.

### Moving outlines in Akṣaras mode

**Move akṣaras** is a tool within Akṣaras mode, opened by the four-arrow button below **Draw** on
the image. It replaces the right pane with group-move controls and temporarily disables selection
from the akṣara table. Use it to realign outlines after
[replacing an image](/editor/images#replacing-an-image-file). See
[Moving akṣaras together](/editor/aksaras#moving-aksaras-together).

Save or cancel a pending move before changing image, edition, or header mode: those switches
discard it **without prompting**. Leaving with **Exit move mode** or the active Move button asks
before discarding a pending move.

## The header

**Left** — the folder icon opens [Manage](/editor/opening), where texts, editions, images, and
collections live. Beside it, the text you have open and, under it in smaller type, the edition.

**Right** —

| Control | What it does |
| --- | --- |
| **i** — Edition properties | Jumps straight to this edition's form in Manage |
| **Share** | Opens the edition in the [Viewer](/editor/viewer-preview), or its report |
| **Wrench** | Admin menu: [lemma administration](/editor/canonical-lemmas) and [ink masks](/editor/ink-masks#generating-masks-administrators) — administrators only |
| **Bell** | [Notifications](/editor/notifications) |
| **Avatar** | Change password, log out |

## Saving

Workspace edits are not saved as you type. Each inspector has its own **Save** and **Cancel**, and
until you press Save the change exists only on screen. In Manage,
[replacing an image file](/editor/images#replacing-an-image-file) takes effect when you confirm
**Replace**, independently of Save for its name and description.

Actions that would discard an inspector draft — switching mode, switching edition, closing Manage —
ask first. A pending **Move akṣaras** placement has the different switching behaviour described
above: save it before navigating away.

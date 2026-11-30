# Images

Images belong to the **text**, not to any one edition. Every edition of a manuscript works on the
same images, which is what makes two editions of the same fragment comparable.

## Uploading

In [Manage](/editor/opening) → **Texts** → **Images**, use **Upload**, or drag files onto the drop
zone. JPEG and PNG are accepted, up to **50 MB per file**. Several files can go at once; each shows
its own progress, and a failed upload can be retried or dismissed without disturbing the others.

Uploaded images are tiled for deep zoom, so a large plate can be inspected at full resolution
without the whole file being downloaded.

Each upload also queues an [ink mask](/editor/ink-masks) for the image, which is what
[Fit to ink](/editor/aksaras#fitting-the-outline-to-the-ink) works from. It is ready a few minutes
later.

## Naming and ordering

Each image card carries its name, a pencil to edit it, and a trash icon.

**Editing** an image gives you **Name** (required) and **Description**. The name is what identifies
the image in the Editor's image bar, so a systematic scheme — `RS22-02_1`, `RS22-02_2` — is worth
keeping to.

**Reordering** is done by dragging a card by the grip at the left of its name. The order set here is
the order the images appear in, in both the Editor and the Viewer, so it should follow the physical
sequence of the manuscript.

## Replacing an image file

Use this when a reconstruction changes — for example, when you add or reposition a fragment — and
you want to keep the akṣaras already annotated on the image. You must own the text to replace its
images.

1. In **Manage** → **Texts** → **Images**, click the image card's **pencil**.
2. In **Image file**, click **Replace image…** and choose a JPEG or PNG, up to **50 MB**. This section
   is available for images served by the IIIF image server.
3. Compare the **Current** and **New** pixel dimensions. Neither the width nor the height may be
   smaller than the current image's. For example, a 2400 × 3100 px image can become 2400 × 3600 px,
   but not 2300 × 3600 px. A smaller dimension blocks replacement; **Cancel** and choose another file.
4. Review the warnings, then click **Replace**. The section shows upload and processing progress,
   then updates the thumbnail and dimensions. If the transfer or processing fails, use **Retry**;
   **Cancel** clears the attempt. For an unsupported or unreadable file, cancel and choose another.
5. Close Manage to load the replacement in the workspace. Check the outlines against the new image.

The image keeps its name, description, place in the image order, and all its annotated akṣaras.
Because images belong to the text, the replacement appears in **every edition** using that image.
Each edition's akṣara positions stay exactly where they were: they are neither shifted nor scaled.
Even a replacement of the same pixel size can leave outlines misaligned if the content moved.
Use [Moving akṣaras together](/editor/aksaras#moving-aksaras-together) to reposition them in each
affected edition that you own. The Move tool translates outlines; it cannot rotate or resize them.

::: warning Replacement is permanent
The old image file is permanently replaced; there is no image history or undo. Keep a local copy
if you need it. **Replace** takes effect independently of the form's **Save**: Save and Cancel for
Name and Description do not undo a completed replacement.
:::

The old [ink mask](/editor/ink-masks) is discarded and a new one is queued for the replacement.
Fit to ink is unavailable until the new mask is ready. If a mask is already queued or being
generated, replacement is refused; wait a few minutes and use **Retry**.

You can cancel during the file transfer. Once processing has started, the replacement cannot be
cancelled. Returning to the image grid leaves the transfer running; closing Manage or switching
text stops a transfer still in progress, but a replacement already being processed can finish.

## Deleting

The trash icon deletes an image. The confirmation warns you when akṣaras have been drawn on it,
because those akṣaras go with it — in every edition of the text, not just the one you have open.
Its ink mask goes too. This cannot be undone.

## When changes appear in the workspace

The image pane behind the dialog is not updated while Manage is open. Uploads, replacements,
renames, reorders, and deletions are all picked up in one go when you close it. Replacing the active
image reloads it and resets the zoom and pan position, so save any workspace edits first.

## Working across several images

When a text has more than one image, an image bar appears in the workspace for moving between them.
Akṣaras belong to the image they were drawn on, so the akṣara table shows the current image's signs
only — the count in the akṣara editor is for the whole edition.

Tokens, by contrast, can span images. Selecting a token whose akṣaras are on another image switches
the workspace to that image automatically.

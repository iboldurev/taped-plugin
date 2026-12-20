---
name: save-to-taped
description: Save a design reference to the user's taped library from a link. Use when the user asks to save, tape, keep or bookmark a post, pin, shot, page, picture or video in taped, or to add it to a taped collection.
---

# Save to taped

Call `save_ref` only when the user asks to save something.

- `url`: the link to the post itself (X, Pinterest, Dribbble, Instagram, Threads), a page, or a picture or video file.
- `collection`: only if the user named one. A name that does not exist makes a new collection, so check `list_collections` when the name may be misspelled. Without it the ref goes to Unsorted.
- `notes`: what the user said they like about it, in their words. Do not invent a reason.

Then give the user the link to the new ref.

If the site does not let taped read the link, say so and suggest the taped browser extension or uploading the file at https://taped.dev.

There is no tool to edit, move or delete refs. The user does that at https://taped.dev.

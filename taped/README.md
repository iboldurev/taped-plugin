# taped

Your agent looks at the interfaces you saved before it builds one.

[taped](https://taped.dev) is a library of UI, interaction and motion references: pictures and videos you save from X, Pinterest, Dribbble, Instagram, Threads or any page. This plugin connects that library to Claude, ChatGPT and Codex through the taped MCP server at `https://taped.dev/mcp`.

## What it does

- Searches your refs and opens the pictures themselves, not only their titles. Of a video it sees up to 16 frames in order, each with its time.
- Reads a whole collection, for example to sum up its style before work starts.
- Searches the public refs in Inspiration when your library has nothing close.
- Saves a link to a collection when you ask.

It can add refs. It cannot edit or delete anything.

## Skills

- `design-with-refs`: find the right refs, look at them, and build in their style.
- `save-to-taped`: save a link, with a collection and a note.

## Getting started

In Claude Code:

```
/plugin install taped --marketplace iboldurev/taped-plugin
```

1. Install the plugin and connect **taped**. Your browser opens taped.dev, where you sign in and press Allow. There is no API key.
2. Save a few refs at [taped.dev](https://taped.dev), or start with the public ones in Inspiration.
3. Ask: "Find my refs for a pricing page and design one in their style."

Disconnect it at any time in taped, under Settings → Agents.

## Your data

The plugin runs no code on your computer. The assistant you use receives the refs it opens: title, notes, source, author and picture. See the [privacy policy](https://taped.dev/privacy).

Help: [taped.dev/support](https://taped.dev/support) or hello@taped.dev.

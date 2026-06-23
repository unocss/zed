# UnoCSS for Zed

A [Zed](https://zed.dev) extension that runs the official
[`@unocss/language-server`](https://www.npmjs.com/package/@unocss/language-server)
for completion, hover, color previews and matched-utility underlining.

Highlights:

- attaches to **`TypeScript`** and **`CSS`** (not just `TSX`), so plain `.ts`
  files — e.g. **Lit** components with `class="..."` inside `` html`...` ``
  template literals — get completion and hover.
- uses the **official** `@unocss/language-server`.

## Install (dev extension)

1. `zed: install dev extension` from the command palette.
2. Point it at this repository's root directory.

Zed compiles the Rust crate to wasm; the language server itself is fetched from
npm on first use via Zed's bundled Node.

## Requirement for plain `.ts` / `.js` (Lit, vanilla web components)

The language server only offers completion in files that pass UnoCSS's content
**pipeline filter**. By default that filter does **not** include `.ts`/`.js`
(only `.vue`, `.svelte`, `.[jt]sx`, `.html`, …). This is a server/config
behaviour — no editor extension can override it.

To get completion inside Lit `.ts` files, opt them into the pipeline in your
`uno.config` / Vite config:

```ts
UnoCSS({
  content: {
    pipeline: {
      include: [
        /\.(vue|svelte|[jt]sx|mdx?|astro|elm|php|phtml|html)($|\?)/,
        /\.[jt]s($|\?)/, // <- scan plain .ts/.js (Lit html`...` templates)
      ],
    },
  },
  // ...presets
})
```

Alternatively add `// @unocss-include` to the top of individual files.

## Settings

Configure the server under `lsp.unocss.settings` in Zed `settings.json`. Keys
are forwarded under the `unocss` namespace the server expects:

```json
{
  "lsp": {
    "unocss": {
      "settings": {
        "root": "./",
        "remToPxRatio": 16,
        "autocomplete": { "matchType": "fuzzy" }
      }
    }
  }
}
```

## Languages

`HTML`, `CSS`, `JavaScript`, `TypeScript`, `TSX`, `Vue.js`, `Svelte`, `Astro`,
`Markdown`, `PHP`, `ERB`. (Framework languages such as `Vue.js`/`Svelte`/`Astro`
only exist when their own Zed extensions are installed.)

## Underlining matched utilities (semantic tokens)

The server emits every matched utility as a `unocss` semantic token, so editors
can style them — an editor-agnostic take on the VSCode `unocss.underline`
decoration. The server emits the `unocss` token **by default**; you opt in on
the Zed side with two pieces of config:

1. Enable semantic tokens for the relevant languages. This works in your user
   settings or a per-project `.zed/settings.json` (an example is shipped in this
   directory):
   ```json
   {
     "languages": {
       "HTML": { "semantic_tokens": "combined" },
       "TypeScript": { "semantic_tokens": "combined" }
     }
   }
   ```
   You can turn the server tokens off with:
   ```json
   {
     "lsp": {
       "unocss": {
         "settings": { "semanticTokens": false }
       }
     }
   }
   ```
2. Add the styling rule. **This MUST go in your USER settings**
   (`~/.config/zed/settings.json`) — `global_lsp_settings` is a global setting
   Zed reads only from your user settings, so unlike the per-language
   `semantic_tokens` above it is not picked up from a project-local
   `.zed/settings.json`:
   ```json
   {
     "global_lsp_settings": {
       "semantic_token_rules": [
         { "token_type": "unocss", "underline": true }
       ]
     }
   }
   ```

`underline` accepts `true` (text color) or a hex string. For the other fields
(`foreground_color`, `background_color`, `font_weight`, `font_style`,
`strikethrough`, `style`) see Zed's
[semantic token rules](https://zed.dev/docs/semantic-tokens) docs.

### Using theme styles

Instead of a fixed underline you can borrow a color from the active theme with
the `style` field — a list of theme style names, first match wins. `unocss` is a
custom token type with no dedicated theme entry, so point it at an existing
style; the look then adapts as you switch themes:

```json
{
  "global_lsp_settings": {
    "semantic_token_rules": [
      { "token_type": "unocss", "style": ["link_text", "function"] }
    ]
  }
}
```

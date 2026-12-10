# goku-karabiner-config

Goku (Karabiner-Elements) keymap configurations for macOS. This repository doubles
as a backup of the configuration in active use and an archive of past drafts.

<a href="https://soh-arch.github.io/goku-karabiner-config/">
  <img src="assets/manual-hero.png" alt="The AbcAct keymap reference manual: a full keyboard diagram with the four Act keys a, s, d and f highlighted on the home row">
</a>

### [📖 Read the manual →](https://soh-arch.github.io/goku-karabiner-config/)

## The Act system

**Hold one key. The whole right hand changes meaning.**

Three hold-keys open three layers. Inside the main layer, four Act keys under the
left hand — `a` `s` `d` `f` — are held, not tapped, and stack freely into 16 tiers
that each give the right hand a different, consistent meaning.

The name **AbcAct** spells this out: **A**sterisk, **B**ra and **C**ket are the three
layers, and **Act** is the tier system inside the main one.

<a href="https://soh-arch.github.io/goku-karabiner-config/#act">
  <img src="assets/act-tiers.png" alt="The 16 Act tiers, from the ground state through every combination of a, s, d and f — text cursor, select, delete, mouse cursor, placement, tab, window, app and space">
</a>

## Documentation

- **[Reference manual](https://soh-arch.github.io/goku-karabiner-config/)** (English)
  — illustrated and searchable, with an interactive explorer for all 16 tiers.
  Published via GitHub Pages; the source is the single self-contained file
  [`docs/index.html`](./docs/index.html).
- **[`NOTES.md`](./NOTES.md)** (English) — records of gotchas, abandoned attempts
  and design decisions behind this config, kept as written at the time.

## Keymaps

| File | Status | Notes |
| --- | --- | --- |
| [`AbcAct.edn`](./AbcAct.edn) | **Active** | Currently symlinked to `~/.config/karabiner.edn` and in daily use. Asterisk / Bra / Cket layer system with an Act-key axis. |
| [`HySCOT.edn`](./HySCOT.edn) | Archived draft | SCOT Matrix layout (Shift/Cmd/Opt/Ctrl priority rows on the right hand). |
| [`HyMeCO.edn`](./HyMeCO.edn) | Archived draft | Hyper/Meh two-tier layer system with semicolon/quote/slash sub-layers. |

## Usage

1. Install [Karabiner-Elements](https://karabiner-elements.pqrs.org/) and [Goku](https://github.com/yqrashawn/GokuRakuJoudo).
2. Make sure Karabiner has a profile named `Default` — Goku writes into that
   one unless a config names another, and `AbcAct.edn` doesn't. With a
   renamed or multi-profile setup, `goku` succeeds and nothing changes.
3. Symlink the active file (`AbcAct.edn`) to `~/.config/karabiner.edn`.
4. Run `goku` to compile it into a Karabiner-Elements complex modification.

```bash
ln -s /path/to/AbcAct.edn ~/.config/karabiner.edn
goku
```

5. For the AirDrop clipboard action, double-click
   [`shortcuts/AirDrop Clip.shortcut`](./shortcuts/AirDrop%20Clip.shortcut) to
   import it into Shortcuts.app. Keep its name: `AbcAct.edn` runs it by name.

The Bra keys run `scripts/bra.js` by an absolute path and call Claude Code at
`/opt/homebrew/bin/claude`. Change the `:bra` template in `AbcAct.edn` and `CLAUDE`
in `scripts/bra.js` to match your machine. Other apps the config expects, such as
Raycast and Maccy, are listed under "External dependencies" in
[`NOTES.md`](./NOTES.md).

## Contributing

Forking and referencing this configuration is welcome. That said, this is a
personal, individually-tuned setup rather than a general-purpose project, so
Issues and Pull Requests may not receive a response.

## License

[MIT](./LICENSE) — fork, adapt, and reuse freely.

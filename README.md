# iterm2-to-ghostty-kit

Real-binary verified **iTerm2 -> Ghostty 1.4.0** config gotchas, sanitized migration `fixtures/`, and a clean `config.ghostty` reference — companion repo to **[TermShift](https://suyuelab.com/termshift/?utm_source=github&utm_medium=readme&utm_campaign=termshift_companion)** (browser-local converter; matches 37 popular presets validated against Ghostty 1.4.0's 819 built-in themes, zero upload).

[![Open TermShift Converter](https://img.shields.io/badge/Live_Converter-TermShift-2563eb?style=for-the-badge)](https://suyuelab.com/termshift/?utm_source=github&utm_medium=readme&utm_campaign=termshift_companion)
[![Ghostty 1.4.0 Verified](https://img.shields.io/badge/Verified-Ghostty_1.4.0-0f172a?style=for-the-badge)](#ghostty-140-real-binary-gotchas)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](./LICENSE)

---

## Ghostty 1.4.0 Real-Binary Gotchas

Verified directly against `Ghostty 1.4.0 stable` (`ghostty +validate-config` and `ghostty +list-themes --plain`):

| Trap | What breaks / leaks | Verified Ghostty 1.4.0 fix |
| --- | --- | --- |
| Silent bell | `bell-features = none` exits 1 (`invalid value "none"`) | `bell-features = no-system,no-audio,no-attention,no-title,no-border` |
| Theme naming | `One Dark`, `Solarized Dark`, `Ayu Dark`, `Everforest Dark` don't match verbatim | `Atom One Dark`, `iTerm2 Solarized Dark`, `Ayu`, `Everforest Dark Med` (37 popular presets validated against 819 built-in themes) |
| Deprecated key | `bold-is-bright = true` deprecated since Ghostty 1.2.0 | Omit and tune ANSI palette / OSC 4 manually |
| Font strings | PostScript names (`JetBrainsMonoNF-Regular 14`) | Split to `font-family` + `font-size`, check `ghostty +list-fonts` |
| Binary `.plist` leaks | `Initial Text`, `Bound Hosts`, `Custom Command`, `Triggers` | Strip 24 sensitive iTerm2 keys locally before committing dotfiles |

---

## Fixtures Included (`fixtures/`)

- `fixtures/dracula-dev-profile.json` — Sanitized iTerm2 JSON profile containing dummy `Initial Text` / `Bound Hosts` keys to test privacy stripping.
- `fixtures/catppuccin-dual-mode.json` — Sanitized iTerm2 Dual Light/Dark Mode profile (`theme = dark:Catppuccin Mocha,light:Catppuccin Latte`).
- `fixtures/expected-config.ghostty` — Reference Ghostty 1.4.0 output generated directly from TermShift and verified with `ghostty +validate-config` (exit 0).

---

## Browser-Local Conversion (Binary `.plist`, XML, JSON, `.itermcolors`)

Open **[TermShift](https://suyuelab.com/termshift/?utm_source=github&utm_medium=readme&utm_campaign=termshift_companion)** — click **Upload File** for JSON / `.itermcolors` / XML `.plist`, or click **Advanced: binary com.googlecode.iterm2.plist** right beneath the green upload button for binary `bplist00` exports.

## License

MIT

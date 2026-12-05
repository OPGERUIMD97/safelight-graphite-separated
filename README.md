# Graphite Separated Theme

A cool graphite theme for [Safelight](https://github.com/anthonyreimche/SafeLight). Blue-grey headers, a cyan accent, a teal slider and a cooler grey around the photo.

## Install

In Safelight, go to **View ▸ Extensions** and enter:

```
OPGERUIMD97/safelight-graphite-separated
```

Then apply it via **View ▸ Theme**. No build step; `index.js` is the bundle.

## Palette

| Role | Hex | Safelight token |
| --- | --- | --- |
| Canvas | `#101419` | `--color-surface-0` |
| Panels | `#171c22` | `--color-surface-1` |
| Panel headers | `#4d6175` | `--color-surface-2` |
| Selected | `#355f91` | `--color-surface-3` |
| Hover | `#2a3b4c` | `--color-surface-4` |
| Borders | `#32404d` | `--color-border` |
| Subtle borders | `#1d2630` | `--color-border-subtle` |
| Body text | `#dce5ed` | `--color-text-primary` |
| Labels | `#b7c2cd` | `--color-text-secondary` |
| Placeholder | `#738191` | `--color-text-muted` |
| Accent | `#7fb6ff` | `--color-accent` |
| Accent hover | `#9dc8ff` | `--color-accent-hover` |
| Slider fill | `#53c7b4` | `--color-slider-fill` |
| Text on accent | `#101419` | `--color-on-accent` |
| Stars | `#e0a84f` | `--color-rating` |
| Develop surround | `#565d66` | `--color-canvas-surround` |

## Notes

- `--font-mono` is left unset, so **Preferences ▸ Interface ▸ Interface font** keeps working (in Safelight 3.x that variable is the interface font).
- Flags and colour labels keep their own colours. Panel titles use Switzer when installed, then Avenir Next and Helvetica Neue.

## Changelog

### 1.0.5

- Dialogue colours for Safelight 3.2.9: danger, warning, scrim, and the menu and overlay shadows.
- A selected row still follows Preferences. Neutral uses surface 3; otherwise the accent at 20%.

### 1.0.4

- The description matches the README.

### 1.0.3

- The name in the theme list is Graphite Separated Theme. The README uses the same sections as the other themes.

### 1.0.2

- Larger panel expand arrow and close button.

### 1.0.1

- README in the same layout as the other themes.

### 1.0.0

- First release: cool graphite palette, blue-grey headers, cyan accent and a teal slider.

## License

MIT

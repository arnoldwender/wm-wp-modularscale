# WM Modular Scale

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/Language-English%20(Default)-blue.svg" alt="English Documentation" /></a>
  <a href="README.de.md"><img src="https://img.shields.io/badge/Sprache-Deutsch-lightgrey.svg" alt="Deutsche Dokumentation" /></a>
  <a href="README.es.md"><img src="https://img.shields.io/badge/Idioma-Espa%C3%B1ol-lightgrey.svg" alt="Documentación en Español" /></a>
  <a href="#translated-documentation"><img src="https://img.shields.io/badge/Translated%20READMEs-24%20(headings%20only)-lightgrey.svg" alt="24 translated READMEs, headings only" /></a>
  <a href="#translated-documentation"><img src="https://img.shields.io/badge/Translations-28%20Locales%20(UI%20%2B%20Blocks)-brightgreen.svg" alt="28 UI and Block Locales" /></a>
</p>

<p align="center">
  <a href="https://wordpress.org"><img src="https://img.shields.io/badge/WordPress-6.4%20--%207.2+-21759b.svg?logo=wordpress&logoColor=white" alt="WordPress Version" /></a>
  <a href="https://php.net"><img src="https://img.shields.io/badge/PHP-8.2%20%7C%208.3%20%7C%208.4-777bb4.svg?logo=php&logoColor=white" alt="PHP Version" /></a>
  <img src="https://img.shields.io/badge/Zero--CDN-no%20external%20fonts-purple.svg" alt="Zero-CDN" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPLv2%20or%20later-brightgreen.svg" alt="License" /></a>
</p>

> **Typographic scale calculator, fluid `clamp()` token generator and Gutenberg / GeneratePress / GenerateBlocks typography bridge for WordPress**  
> **Plugin page:** [https://arnoldwender.com/wordpress-plugins/wm-modularscale/](https://arnoldwender.com/wordpress-plugins/wm-modularscale/)  
> **Built with an agentic workflow:** developed with AI coding agents. Review and test it like any third-party code before you use it in production.  
> **Support & Liability:** Zero support — reproducible bugs on [GitHub Issues](https://github.com/arnoldwender/wm-wp-modularscale/issues) only · no private support · AS IS / no liability ([SUPPORT.md](SUPPORT.md))  
> **Author & Ownership Contact:** Arnold Wender — https://arnoldwender.com (mail@arnoldwender.com, directory/legal ownership verification only; zero technical support, see [SUPPORT.md](SUPPORT.md)).

> This README describes what the plugin ships. Until 2026-09-14 it also described unshipped CLI subcommands, custom REST routes, a frontend grid shortcode and ledger exports; none of those exist in this repository (measured: no `WP_CLI::add_command`, `register_rest_route`, `add_shortcode` or `dbDelta` call). The plugin stores eleven options and prints CSS.

---

## Showcase

!WM Modular Scale banner

| Settings & Sandbox | Block Editor | Frontend Blocks | Dashboard Widget |
|---|---|---|---|
| ![Modular Scale settings screen with ratio presets, WCAG 1.4.4 zoom bounds and live clamp() sandbox](.wordpress-org/screenshot-1.png) | ![Block editor showing wm-scale/ratio-visualizer (step curve and inspector sidebar)](.wordpress-org/screenshot-2.png) | ![Frontend rendering of Fluid Heading, Ratio Visualizer and APCA Contrast Badge blocks](.wordpress-org/screenshot-3.png) | ![WordPress dashboard widget displaying base font size, active ratio and H1-H3 tokens](.wordpress-org/screenshot-4.png) |

---

## What the plugin does

1. **Calculates a modular scale.** One base size, one ratio (Major Second 1.125 … Golden Ratio 1.618, or a custom value, filterable via `wm_modularscale_ratios`), nine steps from −2 (micro caption) to +6 (hero) — `ArnoldWender\ModularScale\Core\Scale_Engine`.
2. **Prints fluid CSS tokens into `<head>`** when *apply to the site* is on: `@property` declarations and a `:root` block with `--wm-step-neg-2 … --wm-step-6` and `--ms-neg-2 … --ms-6` (`--ms-0 … --ms-6`) as `clamp(min, preferred, max)` between the configured viewports (default 360 px → 1440 px), matching `--wm-lh-*` line heights, semantic aliases (`--wm-font-size-h1 … body`) and GeneratePress aliases (`--gp-font-size-*`), plus the utility classes `.has-fluid-h1-font-size … .has-fluid-body-font-size` and `.wm-fluid-container` (container queries). Each step is checked against WCAG 1.4.4 zoom safety (max ≤ 2.5 × min). Optional anti-CLS `@font-face` fallback override (Inter → Arial, Roboto → Arial, Merriweather → Georgia, Playfair → Times).
3. **Optional legacy sheet.** The settings page's *apply* toggle also enqueues `wm-modularscale.css`, which sizes `body`, `h1`–`h6`, `p`/lists from `--wmmsp-*` variables computed from base, ratio, unit and precision. No viewport rule shrinks the configured base size (default 16 px); the plugin does not enforce a minimum, the field accepts any value from 1.
4. **Seven Gutenberg blocks with compiled editor sidebar controls (`build/index.js`)** in the "WM Modular Scale" category — each one with its slug, `InspectorControls`, attributes and defaults in **[docs/BLOCKS.md](docs/BLOCKS.md)** (`wm-scale/*`): Fluid Heading, Fluid Lead Text, Fluid Container (`@container`), Typographic Grid (CSS grid with a scale gap), Ratio Visualizer (the nine steps drawn at their sizes, with dark/light theme and step-card toggle), APCA Contrast Badge (Lc of a colour pair per apca-w3 0.1.9 with target role selector; APCA is not part of WCAG), Theme.json Exporter (selectable `both`, `json`, or `tailwind` output).
5. **theme.json bridge.** Filters `wp_theme_json_data_theme`: `settings.typography.fontSizes` become the nine fluid steps (`wm-step-neg-2 … wm-step-6`), `defaultFontSizes: false`, `fluid: true`.
6. **GeneratePress bridge.** Empties the Google Fonts list and hides it in the Font Manager, dequeues `generate-fonts`, appends `--gp-font-size-*` plus `h1`–`h6` rules to GeneratePress' dynamic typography CSS, and lists Inter, Outfit, Cinzel, Cabinet Grotesk and a system stack in the font pickers (the plugin ships no font files; those names resolve only if the site provides them).
7. **GenerateBlocks 1.x & 2.x + WordPress 6.5–6.9 ecosystem bridges.** Global styles `wm-fluid-h1/h2/h3/body`, typography presets `wm-step-0 … 6`, `container-type: inline-size` on Container blocks with `useContainerQueries`, a GenerateBlocks 2.x Dynamic Tag `{{wm_scale_token}}` (`GenerateBlocks_Register_Dynamic_Tag`), a WordPress 6.5+ Block Bindings source `wm-modularscale/tokens`, two block patterns (`wm-modularscale/typographic-specimen` and `wm-modularscale/gb-fluid-hero`), and a WordPress 6.9 Ability (`wm-modularscale/compute-scale`) in `ArnoldWender\ModularScale\Integration\Ecosystem_Bridge`.
8. **Admin & opt-in uninstall.** Settings page (menu *Modular Scale*, or under *WM Suite* when the hub is active; also *Settings › Modular Scale*) with a live sandbox preview, one-click ratio presets, and an opt-in checkbox (`wmmsp_delete_data_on_uninstall`, default off) controlling whether `uninstall.php` deletes stored options; plus a dashboard widget with the configured base, ratio and apply state. Both render from the WM Suite admin family sheets.
9. **WM Suite Hub spoke.** `includes/class-modularscale-spoke-adapter.php` registers through `wm_register_suite_module`: CycloneDX 1.6 SBOM entry with the SHA-256 of the main file, telemetry (base size, ratio, applied, H1–H3 tokens) and the `self_test` / `calculate_scale` actions. Also ships a standalone `bom.json` and `.wordpress-org/blueprints/blueprint.json` for WordPress Playground.

### Not shipped

No WP-CLI commands, no REST endpoints, no shortcodes, no custom database tables, no audit log or export, no external requests.

---

## Quick start

1. Install and activate the plugin (WordPress 6.4+, PHP 8.2+).
2. Open **Modular Scale** in the admin menu (**WM Suite › Modular Scale** with the hub).
3. Pick a ratio preset or type one, set base size, unit and precision, watch the sandbox, tick *Skala auf der Website anwenden* (translated automatically across all 28 bundled UI locales), save.
4. In the editor, insert any of the seven blocks from the *WM Modular Scale* category (with full sidebar `InspectorControls`), apply the bundled block patterns, bind Core paragraphs/headings via `wm-modularscale/tokens`, or use `{{wm_scale_token}}` and `--ms-*` / `--wm-step-*` in GenerateBlocks.

### Options

| Option | Default | Written by |
| --- | --- | --- |
| `wmmsp_base_size` | 16 | settings page |
| `wmmsp_ratio` | 1.25 | settings page |
| `wmmsp_unit` | px | settings page |
| `wmmsp_precision` | 2 | settings page |
| `wmmsp_apply_typography` | 1 for the token output, 0 for the legacy sheet — see Known issues | settings page |
| `wmmsp_delete_data_on_uninstall` | 0 (preserve options on uninstall unless ticked) | settings page |
| `wmmsp_base_size_max` | 18 | not exposed in the UI (`wp option update`) |
| `wmmsp_min_viewport` / `wmmsp_max_viewport` | 360 / 1440 | not exposed in the UI (`wp option update`) |
| `wmmsp_ratio_name` | major-third | not exposed in the UI; read by nothing |
| `wmmsp_font_override_preset` | inter-to-arial | not exposed in the UI (`wp option update`) |

A stored value the scale cannot use (0, empty, viewports in the wrong order, a maximum below the base size) falls back to the default above; until 2026-09-15 every save of the settings page wrote 0 into the options without a field.

---

## Developers

Hooks, classes, tokens, `Ecosystem_Bridge` and the hub adapter: **[DEVELOPERS.md](DEVELOPERS.md)**. Architecture: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Deployment: docs/DEPLOYMENT.md.

```bash
php tests/test-suite.php        # standalone assertions: engine, tokens, 7 blocks + editorScript, bridges, uninstall, i18n
bash tests/run-mutations.sh     # each correction in tests/mutations.php undone must turn the suite red
php tests/test-pot-freshness.php # every string the code translates has an entry in the .pot (needs wp-cli)
npm run build && npm test       # compile build/index.js + run vitest (sandbox, engine formulas, editor bundle)
npm run lint                    # eslint flat config with --max-warnings 0
```

### Known issues

- `wmmsp_apply_typography` has two defaults: 1 for the fluid tokens, the settings page, the widget and the hub telemetry, 0 for the legacy sheet. A fresh install that was never saved prints the tokens but not the legacy sheet, although the toggle shows ticked.
- Ratio Visualizer (`dark` / `light` palette), Theme.json Exporter and APCA Contrast Badge render self-contained inline styles so their specimen cards remain legible regardless of the active frontend theme.

---

## Translated documentation

`languages/` ships complete `.po`, compiled `.mo`, and Gutenberg JED `.json` (`wm-modularscale-<locale>-dfbff627e6c248bcb3b61d7d06da9ca9.json`) catalogs across all 28 bundled locales (covering all 24 official EU languages plus `en_US`, `fi`, `tr_TR` and `ar`, verified with `msgfmt --check-format`). Translated READMEs in `docs/translations/README.<lang>.md` remain a separate structure: **their headings are translated and their bodies carry the English text of this file** (generated by `wp-plugin-fleet-translations-sync.py`), which is why the `Translated READMEs` badge stays grey (`headings only`) alongside the green UI/Blocks locale badge.

| Language (Native) | Locale Code | Language (Native) | Locale Code |
|---|---|---|---|
| [Български](docs/translations/README.bg.md) | `bg_BG` | [Magyar](docs/translations/README.hu.md) | `hu_HU` |
| [Čeština](docs/translations/README.cs.md) | `cs_CZ` | [Italiano](docs/translations/README.it.md) | `it_IT` |
| [Dansk](docs/translations/README.da.md) | `da_DK` | [Lietuvių](docs/translations/README.lt.md) | `lt_LT` |
| [Deutsch](README.de.md) | `de_DE` | [Latviešu](docs/translations/README.lv.md) | `lv_LV` |
| [Ελληνικά](docs/translations/README.el.md) | `el_GR` | [Malti](docs/translations/README.mt.md) | `mt_MT` |
| [English](README.md) | `en_GB` | [Nederlands](docs/translations/README.nl.md) | `nl_NL` |
| [Español](README.es.md) | `es_ES` | [Polski](docs/translations/README.pl.md) | `pl_PL` |
| [Eesti](docs/translations/README.et.md) | `et_EE` | [Português](docs/translations/README.pt.md) | `pt_PT` |
| [Suomi](docs/translations/README.fi.md) | `fi_FI` | [Română](docs/translations/README.ro.md) | `ro_RO` |
| [Français](docs/translations/README.fr.md) | `fr_FR` | [Slovenčina](docs/translations/README.sk.md) | `sk_SK` |
| [Gaeilge](docs/translations/README.ga.md) | `ga_IE` | [Slovenščina](docs/translations/README.sl.md) | `sl_SI` |
| [Hrvatski](docs/translations/README.hr.md) | `hr_HR` | [Svenska](docs/translations/README.sv.md) | `sv_SE` |

---

## Compliance

- **Zero external requests:** no CDN, no Google Fonts (the GeneratePress bridge removes them), no telemetry to third parties.
- **Accessibility:** the configured base size (default 16 px) holds on every viewport, every fluid step is checked against WCAG 1.4.4 zoom (max ≤ 2.5 × min), the APCA badge shows the Lc of a colour pair against the selected target role. No conformity with WCAG or the BFSG is claimed.
- **Privacy:** no personal data is processed; the plugin reads and writes its own options only, and preserves them on uninstall unless the administrator explicitly opts in to deletion.

---

## Contribution & Security

- [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [CHANGELOG.md](CHANGELOG.md)

---

## License

Distributed under the **GNU General Public License v2 or later**.  
Copyright (C) 2026 Arnold Wender.  

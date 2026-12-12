# hermes-lang-pl — Polish language pack for Hermes Agent

**Polski** dla Hermes Agent: komunikaty CLI i gatewaya (rdzeń), aplikacja Hermes Desktop oraz TUI.

This is the reference *language pack* plugin for [Hermes Agent](https://github.com/NousResearch/hermes-agent):
a **text-only** plugin — no Python, no JavaScript, no network. It ships three YAML catalogs that Hermes layers
over its bundled English:

| File | Surface | Source it mirrors | Keys |
|---|---|---|---|
| `locales/pl.yaml` | core (Python `t()`: approval prompts, gateway/slash replies, CLI, tips, tool verbs…) | `locales/en.yaml` | 3585 / 3585 |
| `locales/pl.desktop.yaml` | Hermes Desktop | `apps/desktop/src/i18n/en.ts` (`locales/_keys.desktop.json`) | 7458 / 7476 (18 skipped, see below) |
| `locales/pl.tui.yaml` | Hermes TUI (`hermes --tui`) | `ui-tui/src/i18n/en.ts` (`locales/_keys.tui.json`) | 1465 / 1465 |

The *Keys* column shows translated keys / English keys on Hermes `main` @ `386e0a799a` (2026-12-12).
For the Hermes 1.0.2 release the pack covers core 3553 / 3553, TUI 1462 / 1462 and Desktop 6135 / 6151.

The Desktop catalog also has 1202 `redesign.*` keys. Hermes 1.0.2 does not know these keys and ignores them.
That release shows the matching screens in English. The translations apply in a Hermes version that has the
`redesign.*` keys.

## Install

```bash
hermes plugins install https://github.com/imper86/hermes-lang-pl
hermes config set display.language pl
```

This repository is a fork of [teknium1/hermes-lang-pl](https://github.com/teknium1/hermes-lang-pl) and keeps the
same plugin name. If the original pack is installed, remove it first: `hermes plugins uninstall hermes-lang-pl`.

Restart the gateway / Desktop / TUI afterwards. `hermes plugins validate <path>` on a checkout of this repo
confirms the pack parses and its keys are known. Requires Hermes `>= 0.22` (pluggable i18n).

To go back: `hermes config set display.language en`; to remove: `hermes plugins uninstall hermes-lang-pl`.

## How it works

- `plugin.yaml` declares `provides_locales: [{id: pl, endonym: Polski, rtl: false}]`. The plugin loader
  registers every `locales/pl[.tui|.desktop].yaml` automatically (`ctx.register_locale_dir`) — a manifest-only
  pack needs no `__init__.py`.
- Resolution order for a key: plugin pack → user overlay (`$HERMES_HOME/locales/pl.yaml`) → bundled → English.
  Packs may be partial; missing keys fall back to English, so this pack keeps working when Hermes adds strings.
- Registering the pack never changes `display.language`; you opt in with the config command above.

## Pack conventions (apply to any language pack)

- **Keys** are copied verbatim from the English catalogs and nested the same way (leaf keys that contain dots,
  e.g. `fieldLabels."display.personality"`, stay a single quoted key). YAML reserved words used as keys
  (`yes`, `no`, `on`, `off`) are quoted.
- **Core placeholders** are named and must match English exactly: `{count}`, `{error}`, `{model}` … (`str.format`).
- **Desktop/TUI function-valued entries** — English catalogs contain entries like
  `(name, count) => \`Install ${name} (${count})\``. A pack expresses those as a plain string with **positional
  placeholders in argument order**: `"Zainstaluj {0} ({1})"`. The renderer wraps the string back into a function.
  Only arguments the English text actually interpolates need to appear; arguments used purely as
  booleans/discriminators are dropped (see *Not translated* below).
- **Plural forms**: positional strings cannot branch on the count, so Polish uses number-neutral phrasing
  (`Narzędzia: {0}`, `{0} wyników`) instead of the English `tool${n === 1 ? "" : "s"}` ternary.
- **Left in English on purpose**: product names (Hermes, Nous, Skills Hub, Kanban), slash-command and tool names,
  config keys (`display.language`), paths, model/provider ids, code in backticks, keyboard key names.
- Hotkey prompts keep the English letters (`[o] jednorazowo | [s] na sesję | [a] zawsze | [d] odrzuć`,
  `Wybór [o/s/a/D]:`) because the letters are the accepted inputs.

### Not translated (fall back to English)

18 Desktop entries are intentionally absent from `pl.desktop.yaml`. The app shows English for them.

- Editorial intro content: `intro.custom`.
- Array or object values: `composer.newSessionPlaceholders`, `composer.followUpPlaceholders`,
  `composer.portalPlaceholders`, `settings.backup.replaces`, `settings.backup.keeps`,
  `sidebar.projects.branchOff`.
- Entries that return their argument unchanged: `settings.vault.identifierShown`,
  `commandCenter.maintenance.bytes`, `rightSidebar.folderTip`.
- Entries where a flag selects the wording and no neutral wording is correct: `desktop.yoloSystem`,
  `statusStack.control.gateLastExit`, `redesign.agentOverview.needsSetupSummary`.
- An empty English value: `redesign.portalBranch.branchedFrom.after`.
- Entries with a different meaning in different Hermes versions: `commandCenter.maintenance.debugShareDesc`,
  `debugShareConfirm`, `debugShareConfirmDesc` and `debugShareRunning`. Hermes 1.0.2 uploads the debug report to
  a public paste service. Later versions send it privately to Nous. One Polish text cannot be correct for both,
  and a wrong text here is a privacy risk.

A pack string is positional and cannot branch. If English uses a flag to choose between two wordings, use a
neutral wording that is true for both, for example `Włącz lub wyłącz zestaw narzędzi {0}`. If there is no such
wording, leave the entry out.

The files also carry keys that are not in the current English catalogs: 98 core, 10 TUI and 158 Desktop keys.
Hermes ignores them. They stay in the pack because older Hermes versions (`>= 0.22`) can still use them.

## Validation

`hermes plugins validate <checkout>` (Hermes `feat/pluggable-i18n`) reports every locale file against the English
catalog it mirrors — see [VALIDATION.md](VALIDATION.md) for the recorded output of the current release.
The pack is text-only, so the plugin security scanner's *caution* findings (`sudo`, `~/.ssh`, `curl | sh`
mentioned inside translated UI strings) are expected and are not code.

Each release also gets a script check per surface: the YAML parses, every leaf is a non-empty string, the key set
equals the English key set minus the documented skips, and the placeholders are valid for the English entry. See
[VALIDATION.md](VALIDATION.md) for the results.

## Contributing

Fix a string → edit the YAML, keep the key and placeholders, open a PR. New Hermes strings → add the key under the
same path as English; unknown keys are reported by `hermes plugins validate` as warnings, never errors.

## License

MIT — see `LICENSE`.

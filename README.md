# Dark factory Devin plugins

The dark factory's own [Devin plugin](https://docs.devin.ai/product-guides/plugins)
marketplace: one repo, one meta-plugin, four required plugins.

Devin discovers [Agent Skills](https://docs.devin.ai/product-guides/skills) from
`.agents/skills/`, `.devin/skills/`, `.cursor/skills/` and friends in a repo, and
from installed plugins. Cursor marketplace plugins do **not** load natively in
Devin — the converted plugins here are repackaged SKILL.md trees, not a live
Cursor integration.

## What's inside

| Plugin | What it is |
|:--|:--|
| `dark-factory-pack` (root) | Meta-plugin. Installing it pulls the four required plugins below. |
| [`factory-baseline`](plugins/factory-baseline) | Factory house rules: draft-PR-only checklist, Done means + Keep handoff, no-secrets-in-kitchen screen. |
| [`pstack`](plugins/pstack) | Conversion of the public MIT [pstack](https://github.com/cursor/plugins/tree/main/pstack) Cursor plugin (poteto-mode, `principle-*`, verification authoring, review workflows). |
| [`cursor-team-kit`](plugins/cursor-team-kit) | Conversion of the public MIT [cursor-team-kit](https://github.com/cursor/plugins/tree/main/cursor-team-kit) Cursor plugin (`deslop`, `verify-this`, `control-cli`, `control-ui`, PR/CI helpers). |
| [`cloud-commands`](plugins/cloud-commands) | Devin-native cloud workflow commands: PR autopilot, loop routing, shell passthrough, PR splitting, and extensibility authoring. |
| [`lua-kit`](plugins/lua-kit) | GMod Lua bar (poteto EXIT, net, Derma, rg gate). Twin of plug-factory `lua-kit`. |

Skills resolve as `/<plugin>:<skill>`, e.g. `/cursor-team-kit:deslop`,
`/factory-baseline:draft-pr-only`, `/pstack:poteto-mode`.

## Install

CLI / Desktop:

```bash
devin plugins install Dahhrk/devin-factory-plugins
devin plugins list
```

A single plugin, or a local checkout while editing:

```bash
devin plugins install ./plugins/factory-baseline
```

Cloud sessions — an admin adds one required entry under
**Settings → Resources → Plugins** (managed manifest):

```json
{
  "requiredPlugins": [
    { "source": "github", "repo": "Dahhrk/devin-factory-plugins" }
  ]
}
```

Required plugins install recursively, so requiring `dark-factory-pack` brings
`factory-baseline`, `pstack`, `cursor-team-kit`, and `cloud-commands` with it.
`optionalPlugins` do **not** auto-install - they are opt-in offers, and `lua-kit` is listed as
the example. Seat language kits per repo with `/factory-baseline:seat-kit`
(or let `factory-init` do it during bootstrap); it reads `kits.json` at this
repo's root for the extension-to-kit map. Cloud sessions only get kits from
the org manifest (org-wide, admin action) - per-repo plugin requirements do
not exist.

Devin Cloud supports rules, skills, hooks (except `SessionEnd`), and MCP
servers. Plugin hooks in cloud sessions are best effort and fail open. Subagents
(`agents/`) are CLI/Desktop-only today, so the ported `agents/` trees are inert
in cloud sessions.

## Validate

```bash
node scripts/validate-plugins.mjs
node scripts/export-devin-plugin-manifests.mjs --assert
```

CI runs `validate-plugins` on every PR. After mirroring kits from plug-factory,
run `export-devin-plugin-manifests.mjs --assert` so every kit has
`plugins/<kit>/.devin-plugin/plugin.json` (Cursor-only trees are a defect).

## Twin drift checks

`scripts/drift-check.mjs` compares the packs here against the Cursor pack
twin (`Dahhrk/plug-factory`, or public `Dahhrk/plugins` as a fallback):

```bash
node scripts/drift-check.mjs [plug-factory-path] [--content]
```

It also runs a structural check on the ZCode pack twin
(`Dahhrk/zcode-factory`): plugin manifest, conventions mirrors, and the
required skill set, plus a section-header comparison of
`conventions/language-conventions.md` against
`plugins/factory-baseline/rules/language-conventions.md`. Point it at a
checkout with `ZCODE_FACTORY_REPO` or the `--zcode <path>` flag; unset, it
falls back to `~/Projects/zcode-factory`. A flag or env pointing at a
missing checkout is a setup failure (exit 2), not a skip; with neither
set, the check warns and skips.

CI (`validate.yml`) clones `plug-factory` with `PLUG_FACTORY_TOKEN` /
`PLUG_FACTORY_READ_TOKEN` and `zcode-factory` with `ZCODE_FACTORY_TOKEN` /
`ZCODE_FACTORY_READ_TOKEN`. Both twins are private; without a token the
job warns and falls back (Cursor) or skips (ZCode), so wire the secrets to
make the checks enforce.

## Attribution

`pstack` and `cursor-team-kit` are **inspired-by conversions**
of MIT-licensed upstream work, redistributed under the upstream licenses kept in
each plugin directory. See [NOTICE.md](NOTICE.md). This repo is not affiliated
with or endorsed by Cursor, Anysphere, or the upstream authors.

## House rules

Draft PRs only — never merge, Autopilot stays off, Riddler → Gordon → human
plate. See [AGENTS.md](AGENTS.md).

# agentfiles

A plugin marketplace for Claude Code. `.claude-plugin/marketplace.json` lists the plugins. Each plugin
lives in `plugins/<name>/`, with its manifest in `.claude-plugin/plugin.json` and its skills in
`skills/<skill>/SKILL.md`. Codex reads the same marketplace and manifest files.

## Rules

- The repository is public. Write every file in English, trigger phrases in skill descriptions included.
- Keep out data, names, identifiers, terms and examples from employers', clients' or other private
  projects. Take an example from a neutral domain instead.
- A skill refers to a bundled file by its path inside the skill's directory, never by an install path.
  Claude Code puts each plugin version in a cache directory of its own, and Codex installs elsewhere.
- Leave `version` out of `plugin.json` and of the marketplace entry. Claude Code then versions a plugin
  by its commit SHA, so every push reaches the users who installed it.
- A plugin's entry in `marketplace.json` carries the same `name` as its `plugin.json`.
- A skill `description` stays within 1024 characters, the limit of the Agent Skills format.
- The skills in `plugins/thinking` and `plugins/writing-style` are copies of skills from
  `umputun/cc-thingz` under the MIT license. Keep the `LICENSE` file in each of their directories.

## Checks

- `claude plugin validate .` checks the marketplace and every plugin in it.
- `grep -rnP '\p{Cyrillic}' --exclude-dir=.git .` prints nothing.
- `bash -n <script>` for every changed script.

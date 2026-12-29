.dotfiles/skills
========

To make all skills in this repository available to Codex across projects,
link this directory to [Codex’s user skills directory](https://developers.openai.com/codex/skills/).

```bash
mkdir -p ~/.agents
ln -s ~/.dotfiles/skills ~/.agents/skills
```

If `~/.agents/skills` already exists as a directory, link individual skills instead.

```bash
ln -s ~/.dotfiles/skills/commit ~/.agents/skills/
```

Run `/skills` in Codex CLI to verify that `commit` appears.

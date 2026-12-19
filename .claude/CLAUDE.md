# FinLab skill documentation

The [skill entrypoint](../skills/finlab/SKILL.md) lists the reference guides. When editing any of them, follow the [standards, file-specific guidance and completion checks](skill-authoring.md): check against the implementation and test the examples you change.

Do not add `version` to `.claude-plugin/plugin.json` or `marketplace.json`: marketplace update detection uses the git commit (enforced by `tests/test_plugin_updates.py`).

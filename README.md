# My AI Development Marketplace

A GitHub-hosted Codex marketplace containing:

- **Roo Code Toolkit (Codex edition):** independently authored Codex skills inspired by common software-engineering workflows. It is not the Roo Code extension and does not bundle Roo Code source.
- **Ralph Wiggum Loop:** a bounded, supervised plan/build/test/fix workflow.
- **CodeRabbit:** the official CodeRabbit skills plugin, referenced from its upstream GitHub repository and pinned to a verified commit.

## Repository structure

```
.agents/plugins/marketplace.json
plugins/
  roo-code-toolkit/
    .codex-plugin/plugin.json
    plugin.json
    skills/
      architect/SKILL.md
      debugger/SKILL.md
      issue-investigator/SKILL.md
      pr-fixer/SKILL.md
      docs-extractor/SKILL.md
      merge-resolver/SKILL.md
  ralph-wiggum-loop/
    .codex-plugin/plugin.json
    plugin.json
    skills/ralph-loop/SKILL.md
```

## Install with Windows PowerShell

```powershell
git clone https://github.com/Vaibhav1305-iitm/my-ai-development-marketplace.git
cd my-ai-development-marketplace
codex plugin marketplace add .
codex plugin marketplace list
```

Or add it directly from GitHub:

```powershell
codex plugin marketplace add Vaibhav1305-iitm/my-ai-development-marketplace --ref main
```

Restart the Codex/ChatGPT desktop app if needed, open the Plugins Directory, choose **My AI Development Marketplace**, and install the plugins individually. Do not use sparse checkout: the two local plugins live under `plugins/`.

## CodeRabbit CLI (Windows)

The CodeRabbit marketplace entry resolves the official upstream plugin at a pinned commit. For CLI-powered local reviews, install and authenticate the CodeRabbit CLI separately:

```powershell
irm https://cli.coderabbit.ai/install.ps1 | iex
coderabbit --version
coderabbit auth login
coderabbit auth status
```

For GitHub pull-request feedback workflows, install GitHub CLI and authenticate with `gh auth login` as required by CodeRabbit.

## Compatibility and safety

- Marketplace catalog: `.agents/plugins/marketplace.json`.
- Local source paths are relative to the repository root.
- CodeRabbit is maintained by CodeRabbit; this repository does not fork or copy its files. Its upstream source is pinned to commit `218590c03ecb1eee32e457870d90234656d591e4`.
- Roo Code Toolkit is an independent adaptation of workflow concepts, not the Roo Code extension.
- The Ralph workflow uses bounded iterations and approval gates. Do not enable unrestricted terminal or production access.
- The original Roo Code repository is archived; this package does not attempt to install the retired editor extension.

## Add another plugin

Create a folder under `plugins/<plugin-name>/`, add `.codex-plugin/plugin.json` and `skills/<skill-name>/SKILL.md`, then add a marketplace entry with a local `source.path`. Include `policy.installation`, `policy.authentication`, and `category` on every entry.

## Licensing

The locally authored skill packages are MIT licensed. CodeRabbit remains under its upstream license. Review upstream terms before redistributing upstream materials.

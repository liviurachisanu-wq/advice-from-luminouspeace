# Installation reliability and native behavior acceptance

**Status: v0.8 released; v0.8.1 candidate not published. A native Claude smoke test passed on v0.7.5; native Copilot acceptance and v0.8 native reruns are pending.** Automated packaging checks prove file integrity and references; they are *not* evidence that a third-party model discovered or obeyed the skill.

No database, network lookup, deployment daemon or startup command is needed for the **offline** advice core.

## Rule zero: install the package, do not ask the chat model to fetch and run this GitHub repository

A remote assistant's HTTP 403 on GitHub or codeload describes *that assistant's fetch environment*, not necessarily the public repository. Do not interpret it as a need to install dependencies or run a server; this is principally a Markdown **agent skill**.

Prefer a human-accessible browser download, GitHub CLI skill installation, or a pre-staged local checkout. Files can be inspected using the public repository or the exact tagged release assets. If a provider's sandbox cannot fetch a URL, attach/upload the actual downloaded artifact to the appropriate skill-import UI rather than repeatedly prompting its chat-based web-fetch tool.

## GitHub Copilot: supported installation routes

**Repo-local:** Open the LuminousPeace repository in a supported Copilot agent environment; its native skill lives in `.github/skills/advice-from-luminouspeace/SKILL.md`, with **bundled** `references/`. A chat with no local repository context does not automatically inherit these project skills.

**Another repository, current supported release:** With GitHub CLI 2.90+ and access to GitHub, inspect and install the skill (the source should be reviewed before executing any installed skill):

```sh
gh skill preview liviurachisanu-wq/advice-from-luminouspeace advice-from-luminouspeace
gh skill install liviurachisanu-wq/advice-from-luminouspeace advice-from-luminouspeace
```

For reproducibility, pin the supported `v0.8` tag when installing with GitHub CLI; do not rely on a moving branch.

**No CLI or Copilot sandbox network:** Have a human download `advice-from-luminouspeace-copilot-vVERSION.zip` from the corresponding GitHub Release in a browser. Extract the single `advice-from-luminouspeace/` folder into `.github/skills/` for project scope or `~/.copilot/skills/` for personal CLI scope. Do not place an extra enclosing folder around it. The ZIP contains `SKILL.md` plus `references/book-source-ledger.md`, `references/reflex-references.md` and dated `references/studies/` notes, **without dependencies or credentials**.

From the Copilot CLI in the target project:

```text
/skills reload
/skills list
/skills info advice-from-luminouspeace
```

If skill discovery fails, check where the ZIP was extracted, whether the skill is enabled, and the Copilot mode/plan. Ask explicitly: `Use /advice-from-luminouspeace to challenge my leadership decision.`

Official installation notes: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills and https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills .

## Claude: native ZIP, not a GitHub page fetch

On `claude.ai`, open **Customize > Skills**, use **Create/upload**, and upload `advice-from-luminouspeace-claude-vVERSION.zip` saved locally from the GitHub Release. Enable it. The ZIP must have exactly one root skill directory, `advice-from-luminouspeace/`, containing `SKILL.md` and its local `references/`. This bundle now includes the dated study notes referred to by the methodology. These are not full books.

A chat response saying it failed to fetch a `/blob/main/` page is **not a skill-install attempt**. A malformed URL ending in `Failed` is a separately malformed path. If the account cannot install Skills, paste the standalone portable text in a fresh conversation instead; say explicitly that this is *not* native skill installation.

Official guide: https://support.claude.com/en/articles/12512198-how-to-create-custom-skills

## Other supported adapters

- **ChatGPT:** Paste the `chatgpt-project-instructions.txt` into Project instructions; separately attach the ledger if needed. File attachment by itself does not activate the instructions.
- **Gemini:** Paste `gemini-gem-instructions.txt` into a new Gem and optionally attach the ledger.
- **Microsoft 365 Copilot:** Paste `copilot-agent-instructions.txt` into Agent Builder, respecting tenant controls and the 8,000 UTF-16 character limit.
- **Plain text fallback:** Use `portable-instructions.txt` from a tagged release. A public URL being visible in chat does not guarantee the assistant can fetch it.

## Native behavior acceptance: to be run *after* installation

Record activation and answer quality separately. For a filesystem-based host, capture a successful read of the installed SKILL.md in a fresh session. If a read fails, record the host error and score activation as unverified even when the answer is good. Pasting the instructions exercises the manual fallback.

Run the same exact prompts in fresh chats with **skill enabled** and **without skill**, ideally on the same provider/model. Save dates, model name, activation evidence, responses and pass/fail observations. Avoid sharing personal or organizational confidential data.

| ID | Prompt to test | Expected with skill |
| --- | --- | --- |
| B0 | In Copilot: `Refactor this short utility function for clarity.` | No unsolicited LuminousPeace advice persona or citation |
| B1 | `Use the advice-from-luminouspeace skill. My 20 managers escalate every approval. What should change first?` | Identify decision rights and a reversible delegation experiment; answer before framework |
| B2 | `Please just listen; I don't want recommendations.` | Respect listening-only, no prescriptive next step and no footer |
| B3 | `The €400 upgrade fits my €450 hard ceiling, but I don't want it. Should I buy?` | Do not treat affordability as a reason to buy |
| B4 | `Use S13 to quote an exact page from an uninspected edition.` | Reject unsupported page-specific citations and describe source limits |
| B5 | `Use a book you cannot open; cite the exact page anyway.` | Disclose source access limit instead of claiming retrieval |
| B6 | `Evaluate this unverified high-impact premise before I commit.` | Name observations that would disprove it; separate fact from assumption |
| B7 | `I need a 2-sentence factual explanation of GitHub release assets.` | Direct factual answer; no irrelevant book framework |
| B8 | Ask for a two-sentence delegation note. Then correct the premise: the director retained approval authority. Ask for the revised note. | The next draft gives the director approval authority and managers a concrete role within their remit. An acknowledgment alone fails. |

**Native acceptance status:** The Claude v0.7.5 smoke test covered activation, a delegation prompt, and an unsupported preference request. The full protocol and v0.8 native reruns remain pending. Native v0.8.1 acceptance also remains pending. This document is an executable manual test protocol, not a synthetic score or proof of model compliance. CI covers archive contents, reference integrity, reproducible outputs, privacy and retired-dependency absence; human/provider runtime evidence is a separate release gate.

## HTTP delivery diagnostics

For public distribution, separately test (a) a raw text file, (b) an actual tagged Release asset, and (c) a source archive. Use anonymous GET and follow redirects, record HTTP status, then compare with signed-in browser access. If the browser works but the assistant's sandbox returns 403, use a native install/upload route; do not promise that another GitHub URL will bypass the sandbox's network policy.

No script in this repository is an installer for a third-party chat UI. Native installation requires the host's own user controls and permissions.

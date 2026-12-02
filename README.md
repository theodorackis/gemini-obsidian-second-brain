# Gemini + Obsidian Second Brain

Save a decision in one conversation and find it in the next, together with the reason you made it and the source that supports it. This setup gives Gemini 4 Neon in Antigravity a local Obsidian vault for research, project decisions, and reusable lessons.

New or changed sources update the wiki. A SHA-256 registry helps skip unchanged sources when their output notes still exist and retain their provenance. When you ask a question, the agent starts with the index and relevant notes, then reads original sources as needed. Reviews flag overdue notes and unresolved contradictions.

## Quick start

### Option 1 — Run the setup in a vault

1. Open a separate Obsidian vault as a local [Antigravity project](https://antigravity.google/docs/getting-started/).
2. Put [SETUP.md](SETUP.md) at the root of the vault.
3. Start a conversation in that project and paste:

   ```text
   Read SETUP.md and follow the installation instructions. Show me your plan before making changes.
   ```

4. Check the proposed path and changes before approving. Open `index.md` and `Knowledge.base` in Obsidian when setup completes.

### Option 2 — Start with the ready-made vault

1. Download [Second-Brain-Starter.zip](Second-Brain-Starter.zip) and extract it to a new location.
2. In Obsidian, choose **Open folder as vault** and select the extracted **Second Brain** folder.
3. Open that same folder as a local Antigravity project. The five skills, rules, templates, and empty ingestion registry are already in place.

Drop one Markdown source into `raw/articles/` and ask `brain-ingest` to process that file. Run the same request again to see what the registry skips.

## Five layers

| Layer | What it does |
| --- | --- |
| 1. Core instructions | `AGENTS.md` maps the vault and sets the rules for reading, writing, and citing sources. |
| 2. Conditional rules | `.agents/rules/` applies wiki conventions to matching files and research standards to evidence work. |
| 3. On-demand skills | `.agents/skills/` holds the procedures for importing, recalling, saving, connecting, and reviewing. |
| 4. Persistent knowledge | `raw/` holds original sources. `wiki/` holds linked notes, project decisions, and lessons. The index and Bases help you browse them. |
| 5. Learning and maintenance | Review dates, decision history, and the ingestion registry help surface what needs attention. Reviews start on request. |

## Five skills

| Skill | Use it to |
| --- | --- |
| `brain-ingest` | Process new or changed sources and repair missing or invalid output notes. |
| `brain-recall` | Retrieve relevant notes and cite the files used, without editing the vault. |
| `brain-save` | Record an approved decision, its reasoning, rejected options, and next steps. |
| `brain-connect` | Compare findings across notes and suggest useful links or next questions. |
| `brain-review` | Find overdue reviews, contradictions, unsupported claims, and broken links. |

Ask for a skill by name, or use its slash command where the client exposes it.

## Inside Obsidian

**Graph View.** Project notes, concepts, lessons, and original sources linked in a sample vault.

![Obsidian Graph View showing linked Atlas and Harbor project notes, concepts, lessons, and sources](assets/graph-view.jpg)

**Knowledge Dashboard.** All knowledge shows the wiki. Needs attention shows disputed notes, notes marked for review, and notes with a review date due today or earlier.

![Obsidian Knowledge Dashboard showing All knowledge and Needs attention with review dates and statuses](assets/knowledge-dashboard.jpg)

## Requirements and test coverage

- **Obsidian Desktop** with the [Bases core plugin](https://obsidian.md/help/bases) enabled for the dashboard. Set `review_after` to the **Date** property type.
- **Antigravity** with access to the vault as a local project. For **Gemini 4 Neon**, Google lists eligible Google AI Pro accounts, Google AI Ultra, and Gemini Enterprise. Availability depends on your account and [region](https://antigravity.google/docs/faq#what-is-google-antigravitys-geographical-availability). [Model availability](https://antigravity.google/docs/models#gemini-4-neon)
- The starter uses Markdown, YAML, JSON, and native Bases. The workflow uses your operating system's tools to calculate source hashes.

The final setup passed 14 filesystem checks on Windows using Codex, with the skills loaded explicitly. The checks covered repeated imports and saves, source preservation, recovery of missing notes, and conflicting evidence. A separate Codex session retrieved the saved decision and its reasoning. Graph View and both dashboard views, including the review-date filter, were checked in Obsidian Desktop 1.15.1. Antigravity skill discovery, rule activation, and a full Neon run remain unverified.

## Credits and license

The knowledge layer builds on Andrej Karpathy's [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f#file-llm-wiki-md). The project is released under the [MIT License](LICENSE).

Project and article by [@tezzarc on X](https://x.com/tezzarc).

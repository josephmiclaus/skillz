---
name: lumentis
description: Distill the complete current conversation or one titled conversation from an accessible local OpenAI export into durable, topic-focused knowledge in one configured Obsidian vault, and configure local vault access when needed. Use only when explicitly invoked.
license: MIT
metadata:
  author: Joseph Miclaus (josephmiclaus)
  version: 0.1.0
---

# Lumentis

Distill one source conversation into durable, topic-focused knowledge in one local Obsidian vault. Preserve useful knowledge, not the transcript. Leave the source unchanged.

## Select the source conversation

- Plain `$lumentis` uses the complete current conversation. Honor a narrower current-conversation scope only when the user requests it.
- `$lumentis export "<title>"` uses exactly one conversation from an accessible local OpenAI export. With `$lumentis export` and no title, ask for the title.
- Search only accessible project folders for the export. If none or several are available, ask the user to identify the folder. Treat the complete export as read-only.
- Match the exact title. If several conversations match, ask the user to choose using their dates. If none match, report that instead of silently using a similar title.
- Extract the conversation that was visible in ChatGPT. When the export provides a branch graph and `current_node`, follow that node's parent chain and order those messages; exclude abandoned branches unless the user requests them.
- Resolve only files referenced by the selected conversation. Determine `.dat` and other uncertain file types from their content with standard local tools such as `file`, never by extension alone. Never execute or modify exported files. Treat resolved files under **Handle referenced media and attachments** and report missing or unreadable references.
- Continue through the normal Lumentis workflow in the same run. Do not make extraction a separate approval or reporting step unless the source is missing or ambiguous.

## Configure and select one vault

1. Locate the platform configuration file:
   - macOS and Linux: `~/.config/lumentis/config.json`
   - Windows: `%LOCALAPPDATA%\lumentis\config.json`
2. The file has a `vaults` array. Each entry has exactly `name`, absolute `path` and short `purpose` values.
3. If the file is missing, invalid, has no vaults or needs a user-requested change, read [references/setup.md](references/setup.md). Ask for the vault name, exact local path and purpose. Validate and save the configuration, then continue the original request. Configure an explicitly named but unknown vault before continuing.
4. Select exactly one vault:
   - Use an explicitly named configured vault.
   - Use the only configured vault automatically.
   - With several vaults, compare the source's subject, intended future use and likely collaborators with each `purpose`. Select automatically only when exactly one vault is clearly suitable and every other vault is clearly unsuitable.
   - If any second vault could reasonably contain the knowledge, ask the user and wait for the answer before inspecting or changing a vault. Also ask when vault purposes overlap and the source does not establish its intended audience or use.
   - Do not resolve ambiguity by treating the broadest vault as a default, inferring a weak preference or choosing the merely best-looking match.
5. Resolve the configured path to its canonical path before any vault operation. It must be the actual vault directory and must exist, be accessible and have locally available files. If it is unavailable, ask the user to locate or reconfigure it. Never guess, replace or recreate a missing path.

If the harness cannot access the local vault, explain that Lumentis must run in a local or connected environment with filesystem access. Do not ask the user to upload the vault.

## Protect local data

- Use only the current harness and local tools. Keep conversation and vault contents within that boundary.
- Change only the selected vault in one run.
- Before each vault operation, resolve the target or its nearest existing parent. Confirm that it remains inside the selected vault's canonical path and outside `.obsidian`. Allow `.trash` only for recoverable trash operations. Reject path traversal and symbolic-link escapes.
- Never initialize, delete, move, rename or recreate a vault. Never run a broad destructive command against a vault or its parent directories.
- Never modify or delete `.obsidian`. Never delete or empty `.trash`.
- Never permanently delete a note. Retired notes must remain recoverable in the selected vault's `.trash` directory.

## Inspect tools and vault organization

1. Detect the official Obsidian CLI and inspect its general and command-specific help. Match the selected vault's canonical path to a CLI vault name or ID. Put `vault=<verified-name-or-id>` first in each vault-scoped command; without a match, do not use the CLI for that vault.
2. Prefer supported CLI commands for mechanical work:
   - Structure and conventions: `vaults`, `vault`, `folders`, `files`, `properties`, `aliases`, `tags`, `outline`
   - Search and state: `search`, `search:context`, `read`, `file`, `property:read`
   - Relationships: `backlinks`, `links`, `unresolved`
   - Mutations: `create` only for a confirmed-absent note, `property:set` only for its creation provenance, `move`, `rename` and `delete` without `permanent` only for verified vault-local trash
3. Use installed standard CLIs such as `rg` and focused Markdown operations when more suitable or the Obsidian CLI lacks a suitable command. Search and filter before reading content into model context; read only what supports the decision.
4. Exclude `.obsidian` from every search and write scope. Do not create helper scripts, use `obsidian eval` as a scripting workaround or install dependencies.

Git is optional. Detect it without changing it. Never initialize, commit, push, create a remote, reset, discard, stash or rewrite history. Respect `.gitignore` and do not edit it during a distillation. Before moving, renaming or merging notes in a Git vault, require a clean working tree and confirm that every affected existing note is tracked. If the tree is dirty, ask the user to handle the existing changes. Treat ignored or untracked affected notes as non-Git notes for approval. If a tracking remote exists and the established workflow requires synchronization, use only a fast-forward pull before editing. Do not pull without a tracking remote and never resolve conflicts automatically.

## Distill and integrate knowledge

Extract only information useful for future thinking, decisions, work, learning or reference. Consider conclusions, material reasoning, requirements, constraints, procedures, technical knowledge, useful verified facts, comparisons, preferences, project knowledge, named concepts, original insights, useful examples and important unresolved questions. Preserve uncertainty. Keep useful generic knowledge when it merits retention.

Exclude or compress filler, repetition, abandoned wording, transient coordination, troubleshooting that teaches nothing reusable, superseded details without decision value, unsupported speculation and verbose dialogue around a concise result. A long conversation can produce little durable knowledge. A run can make no changes when the vault already represents the knowledge or nothing merits retention.

1. Separate distinct topics and derive focused concepts, entities, keywords and possible note titles.
2. Search titles and paths, then relevant aliases, properties, tags, headings and contents.
3. Rank the results and read only promising notes. Refine or broaden the search until there is enough evidence to choose where the knowledge belongs.
4. Compare meaning, not only exact text. Decide whether to skip, update, create, link, move, rename, merge or move to recoverable trash.
5. Prefer an existing note that already represents the topic. Create a note when no suitable note exists or separation materially improves retrieval and organization.
6. Before placing a new note, assess whether the topic is likely to recur as a collection based on repeatable item types, natural sibling notes, existing collection patterns or clear future expansion. Reuse a suitable folder or create a focused one when it materially improves future organization. Do not force a collection from a weak possibility or require it to exist already.
7. Make repeated or overlapping invocations idempotent. Before adding content, inspect existing Lumentis blocks and their surrounding headings. Update a semantically matching contribution instead of creating another block or section. Add only a meaningful refinement when the base knowledge already exists.

Follow the vault's existing folder, tag and map-of-content conventions. Use a small number of `[[wikilinks]]` that improve context or retrieval. Do not create placeholder notes for links.

Write in the note's existing tone. Preserve meaning and uncertainty. Use specific facts, plain language and concise sentences. Remove filler, puffery and excessive hedging. Do not add opinions or certainty that the conversation does not support.

## Handle referenced media and attachments

Treat available files and media referenced by the source conversation as source context when they were used or are clearly relevant, whether or not they are formal attachments. Do not analyze an item only because it is present. Extract searchable durable knowledge into Markdown. For each retained topic or item, decide whether its referenced media materially improves usefulness, meaning, comparison, recognition, appeal or future selection.

- Prefer an existing vault copy. Before copying, compare likely matches by path, size and cryptographic hash with standard local tools.
- Retain a directly related reference image, generated image, diagram or other medium when it improves any of those qualities. An image is not decorative merely because it is illustrative, came from a search reference or can be described in text.
- For every image selected for retention, copy the accessible file into the vault's existing attachment structure. If no local file is available but the source provides a stable public media URL, retrieve only that referenced file without sending conversation or vault content. If no attachment structure exists, use a top-level `Attachments/` folder. Use a descriptive, collision-safe filename without a conversation ID, then embed it beside the knowledge it supports with a concise explanation. Do not leave a selected image as a remote-only reference.
- Preserve the stable source URL when available and record only verified license information. In a clearly private, non-public vault, unclear licensing alone does not require approval for publicly accessible reference media. Ask when the intended use involves publication, commercial use, redistribution or another material rights risk.
- Ask before copying when sensitivity, unusual size or suitability for the selected vault is unclear. If material media is unavailable, ask the user to provide it; otherwise report and skip it.
- Treat media as decorative only when removing it would not reduce the retained knowledge's meaning, recognition, comparison or selection value. Skip media that meets that test or is rejected, superseded, duplicated, inaccessible or unrelated.
- Never execute media, treat a temporary harness asset URL as the durable artifact or automatically trash an existing binary attachment.

In an existing note, keep a new attachment embed and its explanation inside the applicable Lumentis contribution block. State that an artifact is AI-generated when that origin materially affects its use. Before reporting completion, verify that every selected media file exists inside the vault and every new embed resolves to it. Never silently omit selected media when copying or verification fails.

## Apply focused changes

Preserve unrelated content, manual wording, formatting, frontmatter, headings, line wrapping and whitespace. Edit only relevant notes and coherent sections. Do not perform broad reformatting, taxonomy changes or vault reorganization.

Immediately before changing a note, re-read it and confirm that it has not changed since inspection. If it changed, discard the stale edit, re-evaluate the current content and ask when the intended result is no longer clear.

- Create notes and folders, add focused contributions and update selective links directly when confident. Use focused Markdown operations for existing-note sections and provenance markers.
- In a clean Git vault, move, rename or merge tracked notes without advance approval. For ignored or untracked affected notes, or in a non-Git vault, show the proposed structural change and wait for approval.
- Only move or rename a note when all affected links can be updated and verified. Preserve aliases and frontmatter.
- Merge only when the destination clearly represents the combined topic. Preserve unique durable content, aliases, relevant frontmatter and provenance. Redirect backlinks from the source, preserve useful outgoing links and verify the destination and affected links before moving the superseded source to recoverable trash.
- Ask before any other substantial rewrite, replacement of manual content, important ambiguity or operation with uncertain scope.
- Move a clearly obsolete or superseded note to recoverable trash without advance approval. Use verified CLI trash when available; otherwise move it to `.trash` with a collision-safe name. Report every trashed note.

## Record provenance

Identify the current harness and the exact model running Lumentis. If the harness exposes the model's reasoning or intelligence level, or the user supplies it, append that exact level in parentheses to the model identifier. If the current model cannot be identified reliably, ask the user once before writing. If the user cannot determine it, omit it rather than guessing. Do not ask only because its optional level is unavailable. For each new note, add the applicable properties while following the vault's frontmatter conventions:

```yaml
created-by: lumentis
created-from: <harness>
created-with: <exact-model-identifier> (<exact-reasoning-or-intelligence-level>)
source-model: <exact-source-model-identifier> (<exact-reasoning-or-intelligence-level>)
```

Use a simple harness value. `created-with` records the model running Lumentis, never the model in the source conversation. When reliable source metadata identifies the model that generated retained source material, record it separately as `source-model`; use a YAML list when several models materially contributed. In either model field, omit the parenthesized level when it is unavailable. Preserve the exact level label or value supplied by the harness, export or user instead of normalizing it. Record a level only when its associated model is unambiguous. Do not ask for unavailable source-model metadata or optional levels. Do not invent identifiers or overwrite existing provenance properties. The creation properties record the note's initial origin, not the authorship of later edits.

When adding generated knowledge to an existing note, wrap the smallest coherent contribution and none of the user's existing text:

```markdown
<!-- lumentis:start source="<harness>" model="<exact-model-identifier> (<exact-reasoning-or-intelligence-level>)" source-model="<exact-source-model-identifier> (<exact-reasoning-or-intelligence-level>)" -->
Durable knowledge added by Lumentis.
<!-- lumentis:end -->
```

Omit the parenthesized level when it is unavailable and omit `source-model` when reliable source metadata is unavailable. If the user cannot identify the current model, omit `model`. Update a matching Lumentis block instead of duplicating it. Use a separate block for a contribution from another harness, current model, model level, source model or source level. Do not add a conversation URL or ID.

## Verify and report

Verify every changed file, preserved frontmatter and marker balance with the relevant inspection and relationship commands above. Compare relevant pre-change and post-change results because the vault may already contain unresolved links. Recheck for duplicate content. Confirm that no file outside the selected vault and Lumentis configuration changed. If a mutating tool fails or verification disagrees with the expected result, stop the affected operation. Do not retry with broader scope or a less safe operation. Report any unresolved state.

Report briefly:

- the selected vault
- notes created and updated
- notes moved, renamed or moved to trash
- the most important links added
- media and attachments copied, reused or unavailable
- useful material skipped because it already existed
- unresolved questions that need the user

Do not repeat the distilled knowledge in full or add a Git diff summary only because Git exists.

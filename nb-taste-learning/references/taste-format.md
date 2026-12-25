# Taste format and storage

Taste is an ordinary Backlog Doc. Paths, labels, and IDs are managed by the CLI.

## Storage

| State | Folder | Labels |
|---|---|---|
| Proposed | `knowledge/taste/proposed` | `taste,proposed` |
| Active | `knowledge/taste/active` | `taste,active` |
| Archived | `backlog/archive/docs` via `backlog doc archive` | unchanged |

- ID is the Backlog document ID (`doc-N`). Do not create `TASTE-001` IDs. Use the title as the slug.
- The CLI owns the YAML frontmatter (`id`, `title`, `created_date`, `labels`). Do not add a second frontmatter block to the body. Status comes from the folder and labels; other metadata lives in the body sections.
- Keep the title as the Taste name. One Taste per document.

## Record body

Use `templates/taste-record.md`: Metadata, Trigger, Rule, Why, Evidence, Exceptions, History.

## Commands

Run from the project root. Multi-line content needs real newlines (`$'...'` in Bash); a literal `\n` is stored as text. `--content` replaces the whole body, so read the current body first.

### Check existing Taste

```bash
backlog doc list --labels taste --plain
backlog doc list --labels taste,active --plain
backlog doc list --labels taste,proposed --plain
backlog doc list --search "<topic>" --plain
backlog doc view doc-N --json
```

### Create active Taste (after explicit approval)

```bash
backlog doc create '<Taste title>' -p knowledge/taste/active -l taste,active -c $'<full body>' --plain
```

### Keep pending proposal (only if the user asks)

```bash
backlog doc create '<Taste title>' -p knowledge/taste/proposed -l taste,proposed -c $'<full body>' --plain
```

### Activate a proposal

```bash
backlog doc view doc-N --json
backlog doc edit doc-N -p knowledge/taste/active --remove-label proposed --add-label active --content $'<full body with History entry>' --plain
```

### Update an active Taste (after explicit approval)

```bash
backlog doc view doc-N --json
backlog doc edit doc-N --title '<title>' --content $'<full body with updated metadata and History appended>' --plain
```

### Archive and restore

```bash
backlog doc archive doc-N
backlog doc list --archived --plain
backlog doc view doc-N --plain
backlog doc restore doc-N
```

`archive` and `restore` take no `--plain`. Archived documents stay viewable read-only and keep their ID. Use archive instead of a hand-made `archived/` folder.

### Verify every write

```bash
backlog doc view doc-N --json
```

Check ID, title, `path`, `labels`, `archived`, and `content`. Report the ID and what changed.

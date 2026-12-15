# DuckLake Documentation Site

## Project Overview

This is the documentation website for [DuckLake](https://github.com/duckdb/ducklake), a lakehouse format built on DuckDB. It's a Jekyll site hosted on GitHub Pages.

## Documentation Pull Requests

Every documentation PR follows four rules:

1. Keep new documentation short and direct.
2. Match the text style of the existing pages.
3. Make every code snippet self-contained and test it.
4. Verify every claim against the code base.

### Short and Direct

- Document what a reader needs to use the feature: what it does, how to call it, its defaults, and its limits.
- Extend the page that already covers the topic. Create a new page only when no existing page fits.
- Change only what the task requires. Do not rewrite text that is already correct.
- Do not add motivation, summaries, or text that repeats another page. Link to that page instead.

### Text Style

Before writing, read the page you are editing and a few of its neighbors in `docs/stable/`. New text should be indistinguishable from theirs. The existing pages share these habits:

- A page opens with one to three short paragraphs that describe the feature, with no heading above them.
- Each sentence is on its own line. Sentences are short and in the present tense: the median is 13 words, and few exceed 25.
- The subject is DuckLake or the feature, as in "DuckLake tables can be partitioned by a user-defined set of partition keys." and "The `write_deletion_vectors` option is disabled by default."
- "You" appears in instructions and conditions ("If you want to avoid this style of partitions, ..."). "We" is mostly limited to walk-throughs: the guides, the introduction, and the specification.
- Examples sit under an `## Examples` or `## Usage` heading, or under a heading that names the task. One sentence introduces each code block and ends with a colon or a period.
- Limits and edge cases are plain statements, as in "Setting a constraint that is already present is a no-op."
- A plain `>` block is a note. `> Warning` marks experimental features, known limitations, and risks.
- Identifiers, options, SQL keywords, and file names are formatted as code. Placeholders are wrapped in `⟨` and `⟩`.
- The usual catalog alias is `my_ducklake` and the usual table name is `tbl`.
- Query results are Markdown tables. Error messages are `console` blocks with the error type on the first line and the message on the second.

In addition:

- Do not use em dashes, en dashes, or semicolons in prose. Write two sentences, or use a comma, a colon, or parentheses.
- Do not use promotional or filler words such as "easily", "powerful", "seamless", or "robust".
- CONTRIBUTING.md has the formatting rules (code block languages, SQL style, spelling). Where the page you are editing deviates from them, for example with `-` lists in the specification, stay consistent with the page.

### Code Snippets

A snippet is self-contained when it runs in a new DuckDB session in an empty directory, either on its own or after the earlier snippets on the same page. It creates the tables and inserts the data it uses.

- Reuse the `ATTACH` statement, the catalog alias, and the tables the page already has before introducing new ones.
- Test every snippet you add or change. Copy the page's snippets in order into a file in an empty directory outside the repository, then run it with the DuckDB CLI:

    ```bash
    DUCKDB_AGENT_MODE=0 duckdb < snippet.sql
    ```

- If the page does not attach a catalog, start the file with `ATTACH 'ducklake:my_ducklake.ducklake' AS my_ducklake;` and `USE my_ducklake;`. Otherwise the statements run against an in-memory DuckDB database and not against DuckLake.
- Check the exit code. The CLI continues after a failed statement and exits with code 1. Only statements that the page documents as errors may fail.
- `DUCKDB_AGENT_MODE=0` turns off the agent mode of the CLI, which adds types to the result headers and prints errors as JSON.
- Output shown on a page must be pasted from a real run. Start the file with `.mode markdown` and `.nullvalue NULL` to get the table format the docs use.
- `docs/stable/` describes the released extension, so test with it. For a feature that is not released yet, run `FORCE INSTALL ducklake FROM core_nightly;` or use a local build of `duckdb/ducklake`, and restore the release afterwards with `FORCE INSTALL ducklake;`.
- If a snippet cannot be run locally, for example because it needs S3 or a PostgreSQL catalog, say so in the PR description.

### Verifying Claims

The code base is [`duckdb/ducklake`](https://github.com/duckdb/ducklake). The extension source is in `src/` and the SQL tests are in `test/sql/`.

- For an issue titled `[ducklake/#NNN]`, start with the core PR: `gh pr view NNN --repo duckdb/ducklake` and `gh pr diff NNN --repo duckdb/ducklake`.
- Check every option name, default value, function signature, parameter type, error message, and version requirement in the source or in a test. The PR description, other documentation pages, and your memory are not evidence.
- Then confirm the behavior by running it. The `main` branch of `duckdb/ducklake` can be ahead of the released extension, so code on `main` does not prove that a feature is released.
- Leave out what you cannot verify and list it in the PR description.

### Opening the PR

1. Branch from the latest `main` of `duckdb/ducklake-web`. Keep each PR to one topic.
2. Edit `docs/stable/` unless the task names another docs version. Leave the archived versions (the numbered directories such as `docs/1.0/`) alone.
3. For a new page, add an entry to the matching `_data/menu_docs_<version>.json`.
4. Run `scripts/lint.sh`. On every PR, CI builds the site with Jekyll and runs markdownlint, Vale, and black.
5. Search the lines you added for em dashes, en dashes, and semicolons outside code.
6. Keep the PR description short: what changed, the issue it closes, the core PR it documents, and how it was verified. Give the DuckDB and `ducklake` versions used for testing (`SELECT version(), extension_version FROM duckdb_extensions() WHERE extension_name = 'ducklake';`) and the source files or tests that back the claims.

## Repository Structure

```
docs/
  stable/                       # Published docs for current release
  preview/                      # In-progress docs for next release (not always present)
  (both share the same subdirectory layout below)
    ├── index.md                # Landing page
    ├── specification/          # DuckLake format specification
    │   ├── introduction.md
    │   ├── data_types.md
    │   ├── queries.md
    │   └── tables/             # Catalog table definitions
    └── duckdb/                 # DuckDB extension user guide
        ├── introduction.md
        ├── usage/              # Core usage docs (connecting, storage, config, etc.)
        ├── advanced_features/  # Partitioning, views, constraints, encryption, etc.
        ├── maintenance/        # Checkpointing, cleanup, snapshots, file merging
        ├── metadata/           # Adding/listing files
        ├── guides/             # Tutorials (access control, backups, object storage)
        └── migrations/         # Migration guides (e.g., duckdb_to_ducklake)
_data/
  menu_docs_stable.json         # Navigation sidebar for stable docs
scripts/                        # Utility scripts (Python, Bash)
CONTRIBUTING.md                 # Style guide and contribution rules
```

## Key Conventions

### Documentation Style (see CONTRIBUTING.md for full details)

- **Front matter**: Every doc page needs `layout: docu` and a `title` property. Do not repeat the title as an h1.
- **Headers**: Use h2 (`##`), h3 (`###`), h4 (`####`) only. Chicago-style headline capitalization.
- **Cross-references**: Use Jekyll link tags: `{% link docs/<version>/path/to/page.md %}` (match the docs version you're editing).
- **SQL style**: UPPERCASE keywords, lowercase functions, snake_case names, 4-space indent, semicolons.
- **Code blocks**: `sql` for SQL, `python` for Python, `batch` for shell with `$` prompt, `bash` for shell without prompt, `text` for output, `console` for errors.
- **Callout boxes**: `> Note`, `> Warning`, `> Tip`, `> Bestpractice`, `> Deprecated`.
- **Lists**: Use `*` for unordered lists, 4-space indent for nesting.
- **File naming**: `snake_case.md`.
- **New pages**: Create the `.md` file and add an entry to the matching `_data/menu_docs_<version>.json`.

### Python Scripts

- Formatted with `black --skip-string-normalization` (single quotes preferred).
- Virtual environment at `venv/` — activate with `source venv/bin/activate`.

### Linting

Run `scripts/lint.sh` to check everything:
- `markdownlint` for Markdown files
- `black` for Python scripts
- `vale` for prose style

## Common Tasks

### Automated Doc Updates

`scripts/update_docs.py` automates documentation updates from merged PRs in duckdb/ducklake:

```bash
python scripts/update_docs.py 277                           # single issue (preview)
python scripts/update_docs.py 277,286                       # multiple issues
python scripts/update_docs.py --full-batch                  # all matching open issues
python scripts/update_docs.py 277 --dry-run                 # print prompt only
python scripts/update_docs.py 277 --docs-version stable     # target stable docs
python scripts/update_docs.py 277 --model opus              # use a different model
```

## GitHub Repos

- **This repo**: `duckdb/ducklake-web` (documentation site)
- **DuckLake core**: `duckdb/ducklake` (the lakehouse format + DuckDB extension)
- Issues with `[ducklake/#NNN]` in the title link to PRs in the core repo that need doc updates.

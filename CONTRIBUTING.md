# Contributing

Thanks for helping keep `awesome-rattle` accurate and high-signal!

## Scope

This list focuses strictly on **Rattle (`.rt`)** and **AnTT (`.antt`)** projects.

### Include
- Projects that contain actual `.rt` (Rattle) and/or `.antt` (AnTT) source code.
- Forks, ports, and tooling directly built for Rattle/AnTT that include `.rt` or `.antt` code or fixtures.

### Exclude
- Rust-only (`#![dialect(Rattle)]` or `rustc`-only) prototypes without `.rt` or `.antt` files.
- Empty repositories, placeholders, or 1–3 file stubs.
- Projects affiliated with token launches or promotional spam.
- General commentary or link-only posts.

## Add or update a project

[`projects.json`](projects.json) is the source of truth. The website reads it directly, and [the generator](scripts/generate_readme.py) builds `README.md` from it. Hand edits to the README disappear the next time it is generated.

1. Search the `projects` array for the repository's `owner/repo` to avoid duplicates. For a new entry, copy a nearby object in the same category and replace all its values with the new project's details.
2. Set `id` and `repo` to `owner/repo`, use the public GitHub URL for `url`, and choose a `category` from the IDs in `categories`. Keep entries alphabetical by name within each category.
3. Check the repository metadata and tracked file counts. Include `rattle` in `kinds` for `.rt` files and `antt` for `.antt` files. Update the top-level `updated_at` timestamp in UTC.
4. From the repository root, regenerate the README and check that it matches the data.

   ```sh
   python3 scripts/generate_readme.py
   python3 scripts/generate_readme.py --check
   ```

5. Review the diff and commit both `projects.json` and `README.md` for new listings. Metadata-only changes may leave the README unchanged.

## Entry Guidelines

1. Write a concise, one-line `description` ending with a period. The generator adds the repository link automatically.
2. Describe current features you can verify in the repository.
3. Note relevant caveats such as `research prototype`, `experimental`, or `work in progress`.
4. Keep star counts out of descriptions so they don't go stale.

## Pull Request Checklist

- [ ] Link resolves and points to a public repository.
- [ ] Repository contains real `.rt` and/or `.antt` files.
- [ ] Placed in the right section in alphabetical order.
- [ ] Description is concise, factual, and checked against the repo.
- [ ] Updated `projects.json` and included any generated README changes.
- [ ] `python3 scripts/generate_readme.py --check` passes.

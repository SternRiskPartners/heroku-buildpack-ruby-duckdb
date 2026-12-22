# heroku-buildpack-ruby-duckdb

This buildpack installs the DuckDB native library (`libduckdb.so`) into a Heroku slug so the `duckdb` Ruby gem can compile and run. It serves `stern-etl` and `stern-liability`, which both build from `#master` (Heroku apps, review apps via `app.json`, and both CI workflows).

Global preferences in `~/.claude/CLAUDE.md` (writing style, commit/PR conventions) apply here too.

## When to make changes

**Only when an app moves its `duckdb` gem to a version `bin/compile` has no `case` entry for.** No other work happens in this repo. `bin/compile` reads the gem version from the app's own `Gemfile.lock` (`duckdb (2.0.1.0)` → `2.0.1`) and installs the matching libduckdb, so each app moves when its own lockfile bump deploys. Land the new entry here before the app's gem bump.

## Upgrade checklist

1. Take the libduckdb version from the gem version: its first three parts (gem `2.0.1.0` → `2.0.1`).

2. Find the Linux amd64 shared-library asset and its digest:
   ```bash
   gh release view v<VERSION> -R duckdb/duckdb --json assets \
     --jq '.assets[] | select(.name | test("linux-amd64")) | "\(.name) \(.digest)"'
   ```
   From 2.0 the asset is `duckdb-shared-libs-linux-amd64.tar.gz`; through 1.x it was `libduckdb-linux-amd64.zip`. Confirm the digest by downloading the asset and running `sha256sum` on it.

3. Add a `case` entry in `bin/compile` setting `ASSET` and `EXPECTED_SHA256`. Keep every entry an app still pins; drop one only when no app's lockfile uses it.

4. Commit, push, open a PR. The PR title must begin with the ClickUp ticket ID (from the branch name).

5. After merging, bump the gem in the app. Its next CI run and deploy pick up the new entry.

## How the buildpack works

`bin/compile` runs during `heroku build`:

- Reads the `duckdb` gem version from `$BUILD_DIR/Gemfile.lock` and fails the build if there is no `case` entry for it.
- Downloads that version's asset (`.zip` or `.tar.gz`) from the DuckDB GitHub releases.
- Verifies the SHA256 before extracting (build fails hard on mismatch).
- Installs `libduckdb.so` and the `duckdb*` headers into `$BUILD_DIR/vendor/duckdb/`.
- Caches the install in `$CACHE_DIR` per version, so subsequent deploys skip the download.
- Copies the library to `$HOME/vendor/duckdb/` at runtime.

Each app points `BUNDLE_BUILD__DUCKDB` at this vendor path:
```
--with-duckdb-include=/app/vendor/duckdb/include --with-duckdb-lib=/app/vendor/duckdb/lib
```

## Files

- `bin/compile`: the only file that ever changes. The per-version asset and checksum live in its `case`.
- `bin/detect`: always returns true (no detection logic needed).
- `bin/release`: empty; no runtime config exported.

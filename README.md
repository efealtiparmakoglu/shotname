# shotname

**Rule-based screenshot renamer for macOS — templates, ordered rewrite rules, an undo log you can read, and a launchd agent template. Swift, Foundation only.**

```
$ shotname run --dir ~/Pictures/Screenshots --template 'shot-{date}-{app}-{index}'
Screenshot 2026-09-27 at 14.05.09.png -> shot-2026-09-27-Screenshot-001.png
IMG_0001.png                           -> shot-2026-09-27-unknown-002.png

renamed: 2 file(s), 2 changed
undo log: ~/.shotname-undo.log (2 entries)

$ shotname undo
undid 1 rename(s)
```

The Downloads folder full of `Screenshot 2026-09-27 at 14.05.09.png` is
the macOS equivalent of the Windows `Screenshot (7).png` problem. shotname
renames them on a schedule, by rules you can read, with a log that lets
you put anything back.

## Why shotname

- **Templates with real placeholders.** `{name}` `{ext}` `{date}`
  `{time}` `{index}` `{size}` `{app}` — and unknown placeholders are left
  alone instead of silently vanishing. A template that forgets `{ext}`
  gets the original extension back rather than stripping it.
- **Rules that read like rules.** `Screenshot => screen`, and
  `IMG (\d+) => capture-$1 (regex)` for the rest. The first matching rule
  wins; unmatched names pass through untouched.
- **App inference.** English and Turkish macOS screenshot names, plus Chrome, Safari,
  Slack, Discord, Terminal — from the file name, no metadata APIs
  required, and `unknown` rather than a guess when nothing matches.
- **Undo that keeps its promises.** Every run appends JSON lines
  (`old -> new`, directory, timestamp) to a log; `undo` reverses the
  newest entries first. If the renamed file is missing or its original
  name is occupied, undo stops with exit code 1. The blocked entry and
  all older entries stay in the log. Resolve the conflict and retry.
- **LaunchAgent template.** `shotname launchagent` writes a plist with
  `StartInterval`, `RunAtLoad` and log paths, and prints the
  `launchctl load` line — the scheduled version is one command away.
- **Dry run by default for planning.** `plan` prints the whole mapping
  and touches nothing; `run` moves files and writes the log.

## Turkish screenshot names

A name such as **Ekran Resmi 2026-12-01 09.05.07.png** maps to the same Screenshot label as the English format. When a template keeps the original stem, the dots in the time stay in the name and the image extension is preserved.

## Usage

```sh
shotname plan --dir ~/Pictures/Screenshots            # print, change nothing
shotname run  --dir ~/Pictures/Screenshots --template 'shot-{date}-{index}'
shotname run  --dir ~/Pictures --rules rules.txt      # ordered rewrite rules
shotname undo --count 3
shotname launchagent --dir ~/Pictures/Screenshots --interval 3600 \
    --out ~/Library/LaunchAgents/com.shotname.agent.plist
```

Exit codes: 0 ok, 1 runtime error (nothing to undo, unreadable
directory), 2 usage error.

## Development

```sh
make test    # XCTest cases + a CLI end-to-end run
```

The suite covers rule parsing (including the regex form), template
rendering, app inference, dry-run versus real runs, collision
uniquification, the undo log's newest-first bookkeeping, and the generated
plist.

## License

MIT — see [LICENSE](LICENSE).

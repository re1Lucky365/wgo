Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done

[![tests](https://github.com/bokwoon95/wgo/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/bokwoon95/wgo/actions)
[![Coverage Status](https://coveralls.io/repos/github/bokwoon95/wgo/badge.svg?branch=main)](https://coveralls.io/github/bokwoon95/wgo?branch=main)

<div align="center"><h1>wgo – watcher-go</h1></div>
<div align="center"><h4>Live reload for Go apps (and more)</h4></div>
<hr>

## Installation

You can [download](#download-the-latest-release) binaries from [the release page](https://github.com/bokwoon95/wgo/releases/latest), or use the Go command:

```shell
go install github.com/bokwoon95/wgo@latest
```

If you are on macOS, you may install it with [Homebrew](https://brew.sh).

```shell
brew install wgo
```

```text
Usage:
  wgo [FLAGS] <command> [ARGUMENTS...]
  wgo gcc -o main main.c
  wgo go build -o main main.go
  wgo -file .c gcc -o main main.c
  wgo -file=.go go build -o main main.go

  wgo run [FLAGS] [GO_BUILD_FLAGS] <package> [ARGUMENTS...]
  wgo run main.go
  wgo run -file .html main.go arg1 arg2 arg3
  wgo run -file .html . arg1 arg2 arg3
  wgo run -file=.css -file=.js -tags=fts5 ./cmd/my_project arg1 arg2 arg3

Pass in the -h flag to the wgo/wgo run to learn what flags there are i.e. wgo -h, wgo run -h

Core documentation resides at https://github.com/bokwoon95/wgo#quickstart
```

## Why this exists

Too many file watchers either force you to wrap your commands into strings, require config files or log tons of noisy output to your stdout. In contrast, `wgo` is [dead simple](#quickstart) and silent by default. The implementation is also really short, most of it resides in just two files ([wgo\_cmd.go](https://github.com/bokwoon95/wgo/blob/main/wgo_cmd.go) and [main.go](https://github.com/bokwoon95/wgo/blob/main/main.go)). You can read the entire codebase in one sitting, [start here](https://github.com/bokwoon95/wgo/blob/main/START_HERE.md).

It can be used like [`go run`](#wgo-run).

## Quickstart

*You already know how to use wgo*. Simply slap `wgo` in front of any command in order to have it rerun whenever a file changes.

```shell
# Run gcc.
$ gcc -Wall -o main main.c

# Run gcc whenever a file changes.
$ wgo gcc -Wall -o main main.c
```

### wgo run

`wgo run` behaves exactly like `go run` except it runs again the moment any Go file changes. This can be used to live-reload Go servers. `wgo run` accepts the same flags as `go run`.

By default `wgo run` only watches .go files. To include additional file types such as .html, use the [-file flag](#including-and-excluding-files).

```shell
# Run main.go.
$ go run main.go

# Run main.go whenever a .go file changes.
$ wgo run main.go

# Any flag that can be passed to `go run` can also be passed to `wgo run`.
$ wgo run -tags=fts5 -race -trimpath main.go
```

## Flags

`wgo`/`wgo run` take in additional flags. These flags must be passed in directly after `wgo`/`wgo run`, before invoking your command.

- [-file/-xfile](#including-and-excluding-files) - Include/exclude files.
- [-dir/-xdir](#including-and-excluding-directories) - Include/exclude directories.
- [-cd](#running-commands-in-a-different-directory) - Change to a different directory to run the commands.
- [-root](#specify-additional-root-directories-to-watch) - Specify additional root directories to watch.
- [-exit](#exit-when-the-last-command-exits) - Exit when the last command exits.
- [-stdin](#enable-stdin) - Enable stdin for the last command.
- [-verbose](#log-file-events) - Log file events.
- [-debounce](#debounce-duration) - How quickly to react to file events. Lower debounce values will react quicker.
- [-postpone](#postpone-the-first-execution-of-the-command-until-a-file-is-modified) - Postpone the first execution of the command until a file is modified.
- [-poll](#use-polling-to-detect-file-changes) - How often to poll for file changes. Zero or no value means no polling.

## Advanced Usage

- [Chaining commands](#chaining-commands)
- [Clear terminal on restart](#clear-terminal-on-restart)
- [Running parallel wgo commands](#running-parallel-wgo-commands)
- [Don't stop the application on compile errors](#dont-stop-the-application-on-compile-errors)
- [Debug Go code using GoLand or VSCode with wgo](#debug-go-code-using-goland-or-vscode-with-wgo)

## Including and excluding files

[*back to flags index*](#flags)

To include specific files eligible for triggering a reload, use the -file flag. It takes in a regex, and files whose paths (relative to the root directory) match the regex are included. You can provide multiple -file flags.

Path separators are always forward slash, even on Windows.

If no -file flag is provided, every file is included by default unless it is explicitly excluded by the -xfile flag.

```shell
# Run sass whenever an .scss file changes.
$ wgo -file .scss sass assets/styles.scss assets/styles.css

# Run main.go whenever a .go or .html or .css file changes.
$ wgo run -file .html -file .css main.go

# Run main.go when foo/bar/baz.go changes.
$ wgo run -file '^foo/bar/baz.go$' main.go
```

To exclude specific files, use the -xfile flag. It takes in a regex (like -file) but if it matches with a file path that file is excluded.

The -xfile flag takes higher precedence than the -file flag so you can include a large group of files using a -file flag and surgically ignore specific files from that group using an -xfile flag.

```shell
# `go test` writes to coverage.out, which counts as a changed file which triggers
# `go test` to run again which generates coverage.out again in an infinite loop.
# Avoid this by excluding any file matching 'coverage.out'.
$ wgo -xfile coverage.out go test . -race -coverprofile=coverage.out

# Probably better to specify `-file .go` in order to rerun `go test` only when
# .go files change.
$ wgo -file .go go test . -race -coverprofile=coverage.out
```

## Regex dot literals

The [-file](#including-and-excluding-files) flag takes in regexes like `.html` or `.css`.

```shell
$ wgo run -file .html -file .css main.go
```

Technically the dot `.` matches any character, but file extensions are such a common pattern that wgo includes a slight modification to the regex matching rules:

*Any dot `.` immediately followed by a letter `[a-zA-Z]` is treated as a dot literal i.e. `\.`*

So `.css` really means `\.css`, but `.*` still means `.*` because `*` is not a letter. If you really want to use the dot `.` wildcard followed by a letter, wrap it in (a bracket group) so that it is not immediately followed by a letter i.e. `(.)abc`.

## Including and excluding directories

[*back to flags index*](#flags)

To only watch specific directories, use the -dir flag. It takes in a regex, and directories whose paths (relative to the root directory) match the regex are included. You can provide multiple -dir flags.

Path separators are always forward slash, even on Windows.

```shell
# Run sass whenever an .scss file in the assets directory changes.
$ wgo -dir assets -file .scss sass assets/styles.scss assets/styles.css

# Run main.go whenever something in the foo directory or bar/baz directory changes.
$ wgo run -dir foo -dir bar/baz main.go

# Run main.go whenever something in the foo/bar/baz directory changes.
$ wgo run -dir '^foo/bar/baz$' main.go
```

To exclude specific directories, use the -xdir flag. It takes in a regex (like -dir) but if it matches with a directory path that directory is excluded from being watched.

```shell
# Run main.go whenever a file changes, ignoring any directory called node_modules.
$ wgo run -xdir node_modules main.go
```

In practice you don't have to exclude `node_modules` because it's already excluded by default (together with `.git`, `.hg`, `.svn`, `.idea`, `.vscode` and `.settings`). If you do want to watch any of those directories, you should explicitly include it with the -dir flag.

## Chaining commands

Commands can be chained using the `::` separator. Subsequent commands are executed only when the previous command succeeds.

```shell
# Run `make build` followed by `make run` whenever a file changes.
$ wgo make build :: make run

# Run `go build` followed by the built binary whenever a .go file changes.
$ wgo -file .go go build -o main main.go :: ./main

# Clear the screen with `clear` before running `go test`.
# Windows users should use `cls` instead of `clear`.
$ wgo -file .go clear :: go test . -race -coverprofile=coverage.out
```

### Escaping the command separator

Since `::` designates the command separator, if you actually need to pass in a `::` string an an argument to a command you should escape it by appending an extra `:` to it. So `::` is escaped to `:::`, `:::` is escaped to `::::`, and so on.

### Shell wrapping

Chained commands execute in their own independent environment and are not implicitly wrapped in a shell. This can be a problem if you want to use shell specific commands like `if-else` statements or if you want to pass data between commands. In this case you should explicitly wrap the command(s) in a shell using the form `sh -c '<command>'` (or `pwsh.exe -command '<command>'` if you're on Windows).

```shell
# bash: echo "passed" or "failed" depending on whether the program succeeds.
$ wgo -file .go go build -o main main.go :: bash -c 'if ./main; then echo "passed"; else echo "failed"; fi'

# powershell: echo "passed" or "failed" depending on whether the program succeeds.
$ wgo -file .go go build -o main main.go :: pwsh.exe -command './main; if ($LastExitCode -eq 0) { echo "passed" } else { echo "failed" }'
```

### Clear terminal on restart

You can chain the `clear` command (or the `cls` command if you're on Windows) so that the terminal is cleared before everything restarts. You will not be able to use the `wgo run` command, instead you'll have to use the `wgo` command as a general-purpose file watcher to rerun `go run main.go` when a .go file changes.

```shell
# Clears the screen.
$ clear

# When a .go file changes, clear the screen and run go run main.go.
$ wgo -file .go clear :: go run main.go

# If you're on Windows:
$ wgo -file .go cls :: go run main.go
```

## Running parallel wgo commands

If a [command separator `::`](#chaining-commands) is followed by `wgo`, a new `wgo` command is started (which runs in parallel).

```shell
# Run the echo commands sequentially.
$ wgo echo foo :: echo bar :: echo baz

# Run the echo commands in parallel.
$ wgo echo foo :: wgo echo bar :: wgo echo baz
```

This allows you to reload a server when .go files change, but also do things like rebuild .scss and .ts files whenever they change at the same time.

```shell
$ wgo run main.go \
    :: wgo -file .scss sass assets/styles.scss assets/styles.css \
    :: wgo -file .ts tsc 'assets/*.ts' --outfile assets/index.js
```

### NOTE: It specifically has to be "wgo" directly after "::" for a parallel command to be started

Even if wgo was invoked with `go tool wgo` or its full binary path (e.g. `/usr/local/bin/wgo`), wgo only recognizes the magic string `"wgo"` after the `"::"` as the signal to start a new parallel command (otherwise it is treated as a chained command).


```shell
# ❌ These do not start parallel wgo commands. Do not nest wgo commands like this.
$ go tool wgo        echo 1 :: go tool wgo        echo 2 :: go tool wgo        echo 3
$ /usr/local/bin/wgo echo 1 :: /usr/local/bin/wgo echo 2 :: /usr/local/bin/wgo echo 3

# ✅ These start parallel wgo commands.
$ wgo                echo 1 :: wgo echo 2 :: wgo echo 3
$ go tool wgo        echo 1 :: wgo echo 2 :: wgo echo 3
$ /usr/local/bin/wgo echo 1 :: wgo echo 2 :: wgo echo 3
#                              └┬┘           └┬┘
#                               └──────┬──────┘
# This is not spawning a separate wgo process, it is a placeholder string
# recognized by the wgo binary, which is in turn responsible for running all the
# specified commands in parallel. There is only ever one parent wgo process.
```

## Running commands in a different directory

[*back to flags index*](#flags)

If you want to run commands in a different directory from where `wgo` was invoked, used the -cd flag.

```shell
# Run main.go whenever a file changes.
$ wgo run main.go

# Run main.go from the 'app' directory whenever a file changes.
$ wgo run -cd app main.go
```

## Specify additional root directories to watch

[*back to flags index*](#flags)

By default, the root being watched is the current directory. You can watch additional roots with the -root flag. Note that the [-file/-xfile](#including-and-excluding-files) and [-dir/-xdir](#including-and-excluding-directories) filters apply equally across all roots.

```shell
# Run main.go whenever a file in the current directory or the parent directory changes.
$ wgo run -root .. main.go

# Run main.go whenever a file in the current directory or the /env_secrets directory changes.
$ wgo run -root /env_secrets main.go
```

You may also be interested in the [-cd flag](#running-commands-in-a-different-directory), which lets you watch a directory but run commands from a different directory.

## Exit when the last command exits

[*back to flags index*](#flags)

If the -exit flag is provided, `wgo` exits once the last command exits. This is useful if your program is something like a server which should block forever, so file changes can trigger a reload as usual but if the server ever dies on its own (e.g. a panic or log.Fatal) wgo should exit to signal to some supervisor process that the server has been terminated.

```shell
# Exit once main.go exits.
$ wgo run -exit main.go

# Exit once ./main exits.
$ wgo -exit -file .go go build -o main main.go :: ./main
```

## Enable stdin

[*back to flags index*](#flags)

By default, stdin to wgo is ignored. You can enable it for the last command using the -stdin flag. This is useful for reloading programs that read from stdin.

```shell
# Allow main.go to read from stdin.
$ wgo run -stdin main.go

# Only ./main (the last command) gets to read from stdin, `go build` does not get stdin.
$ wgo -stdin -file .go go build -o main main.go :: ./main
```

## Log file events

[*back to flags index*](#flags)

If the -verbose flag is provided, file events are logged.

Without -verbose:

```shell
$ wgo run ./server
Listening on localhost:8080
Listening on localhost:8080 # <-- file edited.
```

With -verbose:

```shell
$ wgo run -verbose ./server
[wgo] WATCH /Users/bokwoon/Documents/wgo/testdata
[wgo] WATCH args
[wgo] WATCH build_flags
[wgo] WATCH dir
[wgo] WATCH dir/foo
[wgo] WATCH dir/subdir
[wgo] WATCH dir/subdir/foo
[wgo] WATCH env
[wgo] WATCH file_event
[wgo] WATCH hello_world
[wgo] WATCH server
[wgo] WATCH signal
[wgo] WATCH stdin
Listening on localhost:8080
[wgo] CREATE server/main.go~
[wgo] CREATE server/main.go
[wgo] WRITE server/main.go
Listening on localhost:8080
```

## Debounce duration

[*back to flags index*](#flags)

File events are debounced to prevent a command from repeatedly restarting when a string of file events occur in rapid succession. The default debounce duration is 300ms. Change the duration with the -postpone flag. Lower values will react quicker.

```shell
# Wait 10 milliseconds before restarting.
$ wgo run -debounce 10ms main.go

# Wait 1 second before restarting.
$ wgo -debounce 1s go build -o out main.go :: ./out
```

## Postpone the first execution of the command until a file is modified

[*back to flags index*](#flags)

By default, wgo runs the command immediately. If you wish to postpone running the command until a file is modified, use the -postpone flag.

```shell
# Prints hello immediately, and whenever file is modified.
$ wgo echo hello

# Prints hello only when a file is modified.
$ wgo -postpone echo hello
```

## Use polling to detect file changes

[*back to flags index*](#flags)

If you wish to poll for file changes instead of using system's builtin file watcher, use the -poll flag. This may sometimes be necessary if the system file watcher is unable to pick up file changes e.g. for files on a mounted network drive.

```shell
# Polls files every 500ms for changes.
$ wgo run -poll 500ms main.go

# Polls files every 1s for changes.
$ wgo -poll 1s echo hello
```

## Don't stop the application on compile errors

To keep the old application running even while there are compile errors, separate wgo into two [parallel commands](#running-parallel-wgo-commands): one to compile the application, another to rerun the application whenever the application executable file changes. When there is a syntax error, only the compile step will fail (the run step will keep running). When the compile step succeeds, it will rebuild the executable file which retriggers the run step to rerun the executable.

```shell
$ wgo -file .go go build -o my_app.exe ./my_app :: wgo -postpone -file my_app.exe ./my_app.exe
```

## Debug Go code using GoLand or VSCode with wgo

You need to ensure the [delve debugger](https://github.com/go-delve/delve) is installed.

```shell
go install github.com/go-delve/delve/cmd/dlv@latest
```

### Start the delve debugger on port 2345 using wgo.

```shell
$ wgo -file .go go build -o my_binary_name . :: sh -c 'while true; do dlv exec my_binary_name --headless --listen :2345 --api-version 2; done'

# If you're on Windows:
$ wgo -file .go go build -o my_binary_name.exe . :: pwsh.exe -command 'while (1) { dlv exec my_binary_name.exe --headless --listen :2345 --api-version 2 }'
```

You should see something like this

```shell
$ wgo -file .go go build -o my_binary_name . :: sh -c 'while true; do dlv exec my_binary_name --headless --listen :2345 --api-version 2; done'
API server listening at: [::]:2345
2024-12-01T01:18:13+08:00 warning layer=rpc Listening for remote connections (connections are not authenticated nor encrypted)
```

### For GoLand users, add a new "Go Remote" configuration

In the menu bar, Click on Run > Edit Configurations > Add New Configuration > Go Remote. Then fill in these values.

```
Name: Attach Debugger
Host: localhost
Port: 2345
On disconnect: Stop remote Delve process
```

Click OK. Now you can add breakpoints and then click Debug using this configuration. [Make sure the Delve debugger server is first started!](#start-the-delve-debugger-on-port-2345-using-wgo)

### For VSCode users, add a new launch.json configuration

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Attach Debugger",
      "type": "go",
      "request": "attach",
      "mode": "remote",
      "host": "localhost",
      "port": 2345
    }
  ]
}
```

Save the launch.json file. Now you can add breakpoints and Start Debugging using this configuration. [Make sure the Delve debugger server is first started!](#start-the-delve-debugger-on-port-2345-using-wgo)

## Why should I use this over other file watchers?

Nothing! File watchers honestly all do the same things, if you find a file watcher that works for you there's no reason to change. Maybe wgo has a [lower bar to entry](#quickstart)? Or maybe you're allergic to unnecessary config files like I am. Or if you want a feature like [chained commands](#chaining-commands) or [parallel commands](#running-parallel-wgo-commands), consider using `wgo`.

## How do I pronounce wgo?

I've been calling it wi-go or wuh-go inside my head.

## Contributing

See [START\_HERE.md](https://github.com/bokwoon95/wgo/blob/main/START_HERE.md).

## Download the latest release

[Release page](https://github.com/bokwoon95/wgo/releases/latest)

### Linux

[https://github.com/bokwoon95/wgo/releases/latest/download/wgo-linux](https://github.com/bokwoon95/wgo/releases/latest/download/wgo-linux)

```shell
curl --location --output wgo 'https://github.com/bokwoon95/wgo/releases/latest/download/wgo-linux'
```

### Linux (ARM)

[https://github.com/bokwoon95/wgo/releases/latest/download/wgo-linux-arm](https://github.com/bokwoon95/wgo/releases/latest/download/wgo-linux-arm)

```shell
curl --location --output wgo "https://github.com/bokwoon95/wgo/releases/latest/download/wgo-linux-arm"
```

### macOS

[https://github.com/bokwoon95/wgo/releases/latest/download/wgo-macos](https://github.com/bokwoon95/wgo/releases/latest/download/wgo-macos)

```shell
curl --location --output wgo "https://github.com/bokwoon95/wgo/releases/latest/download/wgo-macos"
```

### macOS (Apple Silicon)

[https://github.com/bokwoon95/wgo/releases/latest/download/wgo-macos-apple-silicon](https://github.com/bokwoon95/wgo/releases/latest/download/wgo-macos-apple-silicon)

```shell
curl --location --output wgo "https://github.com/bokwoon95/wgo/releases/latest/download/wgo-macos-apple-silicon"
```

### Windows

[https://github.com/bokwoon95/wgo/releases/latest/download/wgo-windows.exe](https://github.com/bokwoon95/wgo/releases/latest/download/wgo-windows.exe)

```bat
curl --location --output wgo.exe "https://github.com/bokwoon95/wgo/releases/latest/download/wgo-windows.exe"
```

# miniagent harness (standalone)

The ShizoScript agent as a command-line app of its own: the interpreter, the miniagent and only the
packages and libraries it uses, in one folder, no installation. Started, it runs the miniagent the
way `shz miniagent --node --web` does: a node on ShizoNet with the web interface at
http://127.0.0.1:13337/ (issue shizoscript3_source#1067).

ShizoScript itself (the interpreter and the standard library) lives in
[shizotech/shizoscript3](https://github.com/shizotech/shizoscript3). This repository holds the
source of the standalone and publishes the built packages as GitHub Releases.

## Download

| Package | Platform | Checksum |
|---|---|---|
| [`miniagent_windows_x64.zip`](https://github.com/shizotech/miniagent-harness/releases/latest/download/miniagent_windows_x64.zip) | Windows x64 | [`miniagent_windows_x64.zip.sha256`](https://github.com/shizotech/miniagent-harness/releases/latest/download/miniagent_windows_x64.zip.sha256) |
| [`miniagent_linux_x64.tar.gz`](https://github.com/shizotech/miniagent-harness/releases/latest/download/miniagent_linux_x64.tar.gz) | Linux x86_64 | [`miniagent_linux_x64.tar.gz.sha256`](https://github.com/shizotech/miniagent-harness/releases/latest/download/miniagent_linux_x64.tar.gz.sha256) |
| [`miniagent_linux_arm64.tar.gz`](https://github.com/shizotech/miniagent-harness/releases/latest/download/miniagent_linux_arm64.tar.gz) | Linux arm64 | [`miniagent_linux_arm64.tar.gz.sha256`](https://github.com/shizotech/miniagent-harness/releases/latest/download/miniagent_linux_arm64.tar.gz.sha256) |

Every package extracts to one folder (`miniagent_<platform>/`): the interpreter under the app's
name, the project `miniagent/` and the ShizoScript standard library `shizotech/` reduced to what
the miniagent uses. Releases are tagged `v<major>.<minor>.<patch>` (`v1.0.0` is the first); the
release body names the ShizoScript build it bundles (`shizotech/version.json`).

### Windows x64

Extract `miniagent_windows_x64.zip` and start `miniagent.exe` — no arguments, no installation.

```
miniagent_windows_x64\
  miniagent.exe        the interpreter under the app's name
  miniagent\           the project of this folder
  shizotech\           the system scripts (miniagent, docs, mcpdocs, ...), packages and includes
```

### Linux x86_64 / arm64

```
tar -xzf miniagent_linux_x64.tar.gz     # or miniagent_linux_arm64.tar.gz
cd miniagent_linux_x64                  # or miniagent_linux_arm64
./miniagent.out                         # Ctrl+C stops the node
```

### Checksums

Each archive has a `.sha256` beside it on the release, in `sha256sum` format (`<hex>  <file name>`):

```
sha256sum -c miniagent_linux_x64.tar.gz.sha256   # Linux
certutil -hashfile miniagent_windows_x64.zip SHA256   # Windows (compare with the .sha256 file)
```

## Run

Start `miniagent.exe` (Windows) or `./miniagent.out` (Linux) with no argument. The node no longer asks
for a model endpoint in the console: the endpoint files live in `.../Configs/miniagent/modelconfigs/`
(`~/.config/shizoscript/Configs/miniagent/modelconfigs/` on Linux,
`Documents\Shizoscript\Configs\miniagent\modelconfigs\` on Windows), and on a first start without an
endpoint the web interface opens Settings automatically so one can be added and activated. The
interface runs on port 13337; on Windows the default browser opens http://127.0.0.1:13337/
automatically a couple of seconds after the node starts listening. Ctrl+C stops the node.

### Model endpoints

The API endpoint of the model is configured in the **web interface**, not on the command line:
**Settings → Model endpoints** lists, adds, edits, deletes and activates the endpoint files
(`Configs/miniagent/modelconfigs/<name>.json`; tokens are write-only). The active endpoint is
saved in `Configs/miniagent/active_endpoint.json` and loaded again when the node restarts without
a `--config`. A node started without an endpoint refuses sessions with "No model endpoint
configured" until one is added. The JSON API is `GET/POST /api/endpoints`,
`PUT /api/endpoints/active`, `DELETE /api/endpoints/<name>`.

Facts of the bundled exe that this app depends on (measured 2026-12-06):

- **No arguments for the app.** The word after the exe is a script name and `-x` options are
  interpreter flags, so `miniagent.exe --port 9000` does not reach the miniagent. Options of the
  node that are not the defaults need a normal installation (`shz miniagent --node --web --port
  9000 ...`) or a project of their own.
- **`std.argv()` is empty** when the exe runs its app folder by itself; `shz <script>` has the
  script at index 0, and the miniagent reads its options from index 1 on. `miniagent/__init__.shio`
  therefore puts its own path first, then `--node` and `--web`: `std.argv()` returns the argument
  list of the process itself, a `push` reaches `std.argc()` / `std.argvoption()` of every script.
- **The working directory is the app folder** (`<bundle>/miniagent/`): the exe changes into it.
  Workspaces created in the web interface without a path go to
  `<bundle>/miniagent/workspaces/`, and a new build replaces the bundle folder: give such
  workspaces a path of their own, or copy them out before rebuilding. The node's data (registry,
  sessions, goals) is in the user folder (`~/.config/shizoscript/miniagent/`), not in the bundle.
- **Windows hides the console** of an exe started without a script argument (an app with a window).
  The project calls `std.show_console()` (new in #1067; skipped by an older interpreter that does
  not have it).

## The language reference is in the bundle

ShizoScript 3 is a custom language (`.shio`), and the executable is the interpreter: in a bundle
folder, `miniagent.exe docs` prints the reference of every builtin (redirect it to a file),
`miniagent.exe docs json` searches it by one plain keyword, `miniagent.exe --help` shows the
interpreter CLI. The word after the exe is resolved through the search paths, the **current folder
first**: `miniagent.exe miniagent` runs the app folder `miniagent/`, not
`shizotech/system/miniagent` (address that one by its path, `miniagent.exe
shizotech/system/miniagent`). The language guide for agents is
`shizotech/system/miniagent/skills/shizoscript/SKILL.md`.

## Build from source

The standalone is built from a ShizoScript checkout's `release/` folder (the standard library
`release/shizotech` and the interpreters in `release/bundles/<platform>/data/`):

```
shz build.shio --release <shizoscript3>/release [out_root] [--platform <p>]... [--zip] [--tar]
```

`--release` is the path of the ShizoScript `release/` folder (the parent of `shizotech/` and
`bundles/`). `out_root` defaults to `bundles/` in this repository; one folder per platform is
written there: `miniagent_<platform>/` (`windows_x64`, `linux_x64`, `linux_arm64`; also
`macos_arm64` when `release/bundles/macos_arm64/data/shz` exists). `--platform` restricts the build
to one (or more) platform; `--zip` / `--tar` put an archive next to each bundle (the Linux archives
record the executable bit only when they are made on Linux — a tar made on Windows does not, see
`shz bundle`).

`build.shio` uses the library of `shz bundle` (`release/shizotech/system/bundle/bundle_lib.shio`);
a copy is vendored in `shizotech/system/bundle/bundle_lib.shio` so that it compiles without a
ShizoScript checkout. Copy the library back when ShizoScript's bundling changes.

### What build.shio bundles

`shz bundle` only follows the imports and `#include`s of the project's own scripts, and the
miniagent is a system script, so `build.shio` scans `system/miniagent` itself (every `.shio` there
and the system scripts they include) and adds what it finds. An `import x` inside embedded Python
text is no package: only names with a `package.shz` in `release/shizotech/packages/` are taken.

```
miniagent_<platform>/
    miniagent.exe | miniagent.out     the interpreter under the app's name
    miniagent/__init__.shio           the project of this folder
    shizotech/system/                 the system scripts (miniagent, docs, mcpdocs, ...), without bundle
    shizotech/packages/               curl, python, subprocess, tempfile, tgbot, webserver
    shizotech/includes/               mcp, openai
    shizotech/version.json
```

## Repository layout

| File | What it is |
|---|---|
| `miniagent/__init__.shio` | the project: shows the console and opens the browser on Windows, adds `--node --web` to the arguments, loads `shizotech/system/miniagent` of the bundle |
| `build.shio` | makes the standalone of every platform from a ShizoScript `release/` folder, with the library of `shz bundle` |
| `shizotech/system/bundle/bundle_lib.shio` | copy of the library of `shz bundle` (`shizoscript3` `release/shizotech/system/bundle/bundle_lib.shio`) |
| `bundles/` | the output of `build.shio` (not tracked) |

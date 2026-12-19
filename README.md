# BoxD Packages 
Welcome to the BoxD Packages Repo.
This is where we store the build files for BoxD packages that we build ourselves with custom source configs, that don't have to be ripped from a host system.

# Tapepack Documentation
`tapepack` is the packaging utility for building **BoxD** packages (`.tar.zst` archives) from a package directory containing a `build.me` manifest. Each package is named after the directory you run `tapepack` from (`<package-name>.tar.zst`), stages files into a configured output directory, auto-bundles non-core ELF shared library dependencies into `usr/lib`, and compresses the result with `zstd`.

## Where to find
Find tapepack in the tapepack utils repo, at toxichemicals/tapepack-utils

## Usage

Run `tapepack` from inside a package directory (for example, `~/Projects/BoxD-packages/<pkg>`):

Usage: tapepack --deploy user@host [-p port]
    -d HOST, --deploy=HOST           Remote SSH build host
    -p PORT, --port=PORT             SSH port number
        --help                       Show help

### Options

* `-d HOST`, `--deploy=HOST`: Build and archive on a remote SSH host (`user@host`), then download `<package-name>.tar.zst` into the current working directory.
* `-p PORT`, `--port=PORT`: Specify a custom SSH port for remote builds (`ssh -p` and `rsync -e "ssh -p ..."`).
* `--help`: Print the usage message and exit.

## Build Modes

### 1. Local Build (Default)

Omitting `--deploy` runs the build locally in three steps:

1. **`[1/3]` Build**: Executes `build.me` (`inscript` when `exec=inline`, or the command specified by `exec=<cmd>`).
2. **`[2/3]` Auto-bundle shared libraries**: Recreates `<final>/usr/lib`, scans ELF binaries/shared objects outside `/usr/lib/` with `ldd`, and copies non-core shared libraries into `<final>/usr/lib` (skipping `libc`, `libm`, `libdl`, `libpthread`, `librt`, `ld-linux`, and `linux-vdso`).
3. **`[3/3]` Archive**: Packages the contents of `<final>` into `<current-dir-name>.tar.zst` using `tar --zstd`.

``` bash
cd ~/Projects/BoxD-packages/htop
../tapepack
```
### 2. Remote SSH Build (`--deploy`)

Passing `-d user@host` (and optionally `-p <port>`) runs in five steps:

1. **`[1/5]` Prepare remote path**: Creates `~/temp/tapepkg/deploy/<package-name>` on the target host.
2. **`[2/5]` Sync sources**: Copies the current directory to the remote host via `rsync -avz` (excluding `*.cr`).
3. **`[3/5]` Remote build**: Runs the configured build command inside `~/temp/tapepkg/deploy/<package-name>`.
4. **`[4/5]` Remote dependency bundling**: Locates the final directory on the remote host and copies non-core `ldd` shared libraries into `<final>/usr/lib`.
5. **`[5/5]` Archive & fetch**: Creates `<package-name>.tar.zst` via `tar --zstd` on the remote host and `rsync`s the archive back to your current directory.

```bash
cd ~/Projects/BoxD-packages/htop
../tapepack --deploy builder@192.168.1.50 -p 2222
```

FYI: Remote SSH builds are experimental!
## Authoring Packages

See [build-guide.md](build-guide.md) for how to write `build.me`, stage files into your final directory, and avoid common `tapepack` pitfalls.

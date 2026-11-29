# Writing a `build.me` for `tapepack`

Every BoxD package directory needs a `build.me` file in its root. `tapepack` derives the output archive name (`<name>.tar.zst`) from the **current directory name**, parses `build.me`, runs your build, bundles shared libraries, and archives the staged root.

## Directives Reference

| Directive | Default | Description |
| :--- | :--- | :--- |
| `exec=<value>` | `inline` | When `inline`, `tapepack` extracts the `inscript { ... }` block into `.tape_exec_script.sh` and runs it with `bash` (falling back to `sh`). Any other string is executed directly as a shell command. |
| `final=<dir>` | `dist` | Name of the staging directory whose contents become the root of `<package-name>.tar.zst`. `tapepack` checks `./<final>` first, then `./*/<final>`. |
| `inscript { ... }` | *(empty)* | Shell commands executed during the build step when `exec=inline`. |

## Anatomy of a `build.me`

```ini
exec=inline
final=finaldir

inscript{
set -e

echo "==> Downloading source..."
curl -L -O https://example.com/pkg-1.0.0.tar.xz
tar -xf pkg-1.0.0.tar.xz
cd pkg-1.0.0

echo "==> Configuring & building..."
./configure --prefix=/usr
make -j$(nproc)

echo "==> Staging into final directory..."
mkdir -p ../finaldir
make DESTDIR="../finaldir" install
}
```

### Important Parser & Staging Rules

* **Closing `inscript` cleanly:** The parser closes the `inscript` block on a line whose stripped text is `}`. Avoid unindented standalone `}` lines inside your script body.
* **Keep `final` outside or clean before archiving:** Avoid creating `<final>` inside a directory that gets deleted before step 2/3, and make sure only files meant for the target rootfs are placed inside `<final>` (since `tar --zstd -C '<final>' -cf '<pkg>.tar.zst' .` archives everything under `<final>`).
* **Shared library bundling (`<final>/usr/lib`):** `tapepack` clears and repopulates `<final>/usr/lib` with non-core shared libraries reported by `ldd` on ELF files outside `/usr/lib/`. If your package installs custom `.so` files under `/usr/lib/`, stage or copy them carefully around the bundle step, and verify `ldd` output if cross-compiling or building on a different host layout.
* **Avoid `root`-owned files in `<final>` during unprivileged runs:** Because `tapepack` runs as your normal user and reads files in `<final>` during dependency bundling, running `sudo` inside `inscript` to create `0600` root-owned files in `<final>` can cause `Permission denied` errors during bundling. Stage with normal user permissions and apply `chown`/`chmod` (such as `setuid` bits or `0600` configs) during image/root setup or at boot in a service like `permfix.serv`.

## Examples

### Standard Autotools Package (`htop`)

```ini
exec=inline
final=finaldir

inscript{
set -e

echo "==> Downloading htop source..."
curl -L -O https://github.com/htop-dev/htop/releases/download/3.2.2/htop-3.2.2.tar.xz

echo "==> Extracting tarball..."
tar -xf htop-3.2.2.tar.xz
cd htop-3.2.2

echo "==> Configuring htop with multiarch paths..."
export CPPFLAGS="-I/usr/include/x86_64-linux-gnu"
export LDFLAGS="-L/usr/lib/x86_64-linux-gnu"
./configure --prefix=/usr

echo "==> Compiling source..."
make -j$(nproc)

echo "==> Staging files to finaldir..."
mkdir -p ./finaldir
make DESTDIR="./finaldir" install

echo "==> Build staged successfully!"
}
```

### Custom Build Script via `exec=`

If you prefer keeping your build logic in a separate script inside the package directory:

```ini
exec=./scripts/build.sh
final=dist
```

Make sure `./scripts/build.sh` is executable (`chmod +x scripts/build.sh`) and stages all target files under `dist/`.

## Verification Checklist

1. Run `../tapepack` from your package folder and confirm it exits `0` and produces `<pkg>.tar.zst`.
2. Inspect the archive contents with `tar --zstd -tf <pkg>.tar.zst | head -n 40` to verify paths (`usr/bin/...`, `usr/lib/...`, `etc/...`) match your target rootfs layout.
3. Install `<pkg>.tar.zst` into your target rootfs or test environment and verify the binary runs with its bundled libraries.

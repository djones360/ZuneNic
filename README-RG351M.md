# rg351m-lean

A lean fork of [ROCKNIX](https://github.com/ROCKNIX/distribution) tuned for the
Anbernic RG351M. It is based on the upstream stable release tag `20261101`, and
all fork changes live on the `rg351m-lean` branch as a single commit, so it
rebases cleanly onto new ROCKNIX releases.

## What's different from stock ROCKNIX

| Change | Where | Why |
|---|---|---|
| zram swap at 50% of RAM (lz4) | `projects/ROCKNIX/devices/RK3326/options` | The RK3326 image ships with **no swap at all** on a 1 GB device. Compressed RAM swap stops heavier cores and big game lists from running out of memory. It never touches the SD card. |
| Avahi, NFS, ZeroTier, WireGuard, simple HTTP server removed | same file, `rg351m-lean overrides` block | Smaller image, less at boot. Samba and SFTP stay so you can copy ROMs over Wi-Fi. |
| Debug tools (gdb/strace) and btop removed | same block | Not needed on a daily-driver image. `htop` stays. |
| OTA updates off by default | `projects/ROCKNIX/packages/rocknix/config/system/configs/system.cfg` | The updater pulls from `update.rocknix.org`. Accepting an update would replace this fork with stock ROCKNIX. |
| RG351M PPSSPP control mapping fixed | `projects/ROCKNIX/packages/hardware/quirks/devices/Anbernic RG351M/050-game_configs` | Upstream bug: a typo (`/stprage`) made the check always fail, so your PSP button remaps were reset on **every boot**. It is now applied once and remembered with a marker file. |
| One-click CI build for RK3326 only | `.github/workflows/build-rg351m.yml` | Builds just your device's image on free GitHub runners. |

The kernel was left alone on purpose. Upstream's RK3326 config already uses the
performance governor, preemption and no debug info, and it is the part most
likely to stop the device from booting if touched.

These changes apply to the whole RK3326 image, so it still works on the
RG351P/V/MP and the other RK3326 handhelds the image supports.

## Option A: build on GitHub (no local setup)

1. Fork `ROCKNIX/distribution` on GitHub. Make sure the fork is **public**,
   because public repos get free Actions minutes.
2. Create the branch on top of the release tag and apply the patch:
   ```sh
   git clone https://github.com/<you>/distribution.git rg351m-lean
   cd rg351m-lean
   git fetch https://github.com/ROCKNIX/distribution tag 20261101
   git switch -c rg351m-lean 20261101
   git am /path/to/0001-rg351m-lean-lean-RK3326-build-tuned-for-the-Anbernic.patch
   git push -u origin rg351m-lean
   ```
3. On your fork, open **Actions** and enable workflows if GitHub asks. Then
   choose **Build RG351M (RK3326)** → **Run workflow** → branch `rg351m-lean`.
4. Wait. The run chains about 9 jobs (toolchain, 32-bit libs, emulators, image)
   and takes several hours. Without the upstream build cache, the first run is
   the slowest.
5. When it finishes, download the image artifact from the run page.

## Option B: build locally (Windows 11 + WSL2 + Docker)

The clone must sit on the WSL ext4 filesystem (`~/...`), **not** under
`/mnt/c`. On a 16-core desktop, expect a few hours for the first build and much
less for later ones.

```sh
# same clone + git am steps as Option A, but inside ~/ in WSL, then:
cd ~/rg351m-lean
make docker-RK3326
ls target/
```

Later builds reuse the build directory, so only changed packages rebuild.

## Flashing

1. Use a **spare** microSD card. Your stock card stays untouched, so you can
   always swap back.
2. From `target/` or the CI artifact, take the image whose name ends in **`-a`**
   (for example `ROCKNIX-RK3326.aarch64-<date>-a.img.gz`). The `-a` boot script
   reads the board ID and picks the RG351M device tree automatically.
3. Flash it with Rufus, balenaEtcher or `dd`. There's no need to decompress the
   `.gz` first with Etcher.
4. Put the card in slot 1 (TF1) and power on. The first boot expands the
   storage partition and takes noticeably longer than later boots.

If you build again later, copy the new `.tar` from `target/` into the device's
`update` share over Samba and reboot. That updates in place without
re-flashing.

## Checking it on the device

Over SSH (enable it in the menu first; user `root`, password `rocknix`):

```sh
swapon --show                  # should list /dev/zram0, ~490M
rocknix-memory-manager status  # zram size and compression ratio
cat /storage/.config/ppsspp/.rg351m-controls-applied && echo mapping-ok
```

To turn zram off: `echo 'ZRAM_SIZE=0' >> /storage/.config/swap.conf` and reboot.

## Staying current with upstream

```sh
git fetch https://github.com/ROCKNIX/distribution --tags
git rebase --onto <new-tag> 20261101 rg351m-lean
```

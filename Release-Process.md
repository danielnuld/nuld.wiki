# Release process

A release is a git tag `vX`. CI builds everything and leaves a **draft** release; a person publishes it. Publishing
matters: every console that checks for updates reads the latest published release (see [Updates](Updates)).

## Steps

1. **Bump the version** in [`src/launcher.h`](https://github.com/danielnuld/nuld/blob/master/src/launcher.h):

   ```c
   #define NULD_VERSION "vX"
   ```

   `tools/make_update.py` refuses to build the update assets when `NULD_VERSION` differs from the tag.

2. **Write the release notes** as `docs/releases/release-vX.md`. CI uses this file as the release body, so the name
   must match the tag exactly. Follow the earlier notes in
   [`docs/releases/`](https://github.com/danielnuld/nuld/tree/master/docs/releases): a one-line summary, then
   `## New`, `## Fixed`, `## Known issues` as needed, and `## Updating`.

3. **Regenerate the website's changelog**:

   ```sh
   python3 tools/changelog.py
   ```

   It writes `site/changelog.html` from `docs/releases/release-v*.md`, newest first, keeping only what changed
   (sections on updating, checksums and the quick start stay in the notes). A version with no git tag yet is marked
   as not released.

4. **Merge** these changes to `master` through a pull request.

5. **Tag** the merge commit and push the tag:

   ```sh
   git tag vX
   git push origin vX
   ```

6. **CI builds the draft**
   ([`.github/workflows/release.yml`](https://github.com/danielnuld/nuld/blob/master/.github/workflows/release.yml)):
   - in the `ps2dev/ps2dev:v2.0.0` container: `make` and `tools/build_neutrino.sh`;
   - `make nuld_hash`, and downloads the official Neutrino dev build (`neutrino_v1.8.0-61-g7be8de2.7z`);
   - `tools/make_release.py vX ...`: the zip, then `tools/make_update.py`, which writes `update.txt` and signs it as
     `update.sig` with the private key in the repository secret **`NULD_UPDATE_KEY`**, and verifies the signature
     against `tools/update-key.pub.pem`;
   - `gh release create vX --draft --title "NULD vX"` with `docs/releases/release-vX.md` as notes, the zip and the
     update assets (`update.txt`, `update.sig`, `launcher.elf`, `neutrino.elf`, `ee_core.elf`, `raagent.irx`,
     `udpfs_fhi.irx`).

   Without the secret, a tag build fails ("secret NULD_UPDATE_KEY missing").

7. **Check the draft and publish it by hand** on GitHub. Once published, it is the "latest" release that consoles
   update from.

## Dry runs

A pull request that touches `.github/workflows/release.yml`, `tools/**` or `third_party/**` runs the same packaging
with `NULD_UNSIGNED=1`: no signature, no release, and the result is uploaded as the `release-dry-run` artifact. Its
version comes from `NULD_VERSION` in `src/launcher.h`. Unsigned assets must never be published.

## Server files

When `nuld_catalog.py` or `nuld_hash` change, say so in the notes' `## Updating` section, with the restart command
(`systemctl --user restart nuld-catalog`). They are not part of the self-update.

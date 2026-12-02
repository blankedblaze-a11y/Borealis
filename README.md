# Borealis

**Patches and plugins for AuroraOS, installed from your console.** By ThatGirlLeyley.

- **Patches** are fixed builds of Aurora: fixes that haven't reached an official release yet. Install one, and go back to the official Aurora any time.
- **Plugins** are Aurora Menu plugins: add-ons that put pages and overlays in the Aurora Menu. Install as many as you like (Aurora loads up to eight) and remove them any time.

## How to use

1. Copy `Borealis.bin` to `SD:/Aurora/Apps/C/` and open it from the Home Menu.
2. It loads the catalogue (needs Wi-Fi) and shows which Aurora you have: **Official**, one of the patches, or one it doesn't know.
3. **L / R** switch between **Patches** and **Plugins**. Pick one and press **A**, then **A** again to confirm.
   - A patch takes effect after a restart: **A: restart now**.
   - A plugin loads the next time you're on the Home Menu. **A** on an installed plugin removes it; **update** next to one means a newer version is out.
4. To undo a patch: **Restore official** at the bottom of the Patches list.

| Button | Does |
|---|---|
| L / R | Patches / Plugins |
| Up / Down | pick |
| A | install / update / remove / restore |
| Y | reload the catalogue |
| START | quit |

## Safe by design

- Every download is checked by SHA-256 against the catalogue. A plugin must also be a real Aurora Menu plugin (AMNU, ABI 1). If anything doesn't match, nothing on the card changes.
- Every patch is made from the **official** `AURORAOS.BIN` of one Aurora release and checked again after patching. The first install keeps your official file as `Aurora/Apps/C/Borealis/official.bin`; switching patches and **Restore official** start from it.
- New files are written beside the old ones and read back before they replace them.
- If a patched Aurora ever won't start: hold **START** while the console turns on for your boot launcher (or **A** with Aurora's Autoboot on), then copy `official.bin` back to the card's root as `AURORAOS.BIN`.

Needs AuroraOS Beta 8 and 2.4 GHz Wi-Fi.

## The catalogue (for the developer)

Borealis reads `catalog.json` from the public **Borealis-Catalog** repo (`PATCHER_CATALOG_URL` in `src/version.h`).

1. **Patches:** build each patched `AURORAOS.BIN` (with `aurora_patch.py` and `make os`) and test it on a console. Put it in `release-kit/patches/<id>/`.
2. **Plugins:** build with `py <AuroraOS>/sdk/aurcc.py build <plugin>/src --amenu -o <id>.bin` (start from `sdk/examples/amenu_demo`) and test it in `SD:/Aurora/amenu/`. Put it in `release-kit/plugins/`.
3. List them in `release-kit/catalog-src.json`, then: `py tools/make_catalog.py release-kit/catalog-src.json release-kit/upload`
4. Upload `catalog.json` and `aurora_patch.py` to the Borealis-Catalog repo, and the `.bps` and plugin `.bin` files to the release at `url_base`.

AuroraOS is GPL-3.0: publish the source of what the patches change (`aurora_patch.py` does that).

## Building

```
build.bat C:\path\to\AuroraOS      (Windows; devkitARM\bin on PATH)
./build.sh /path/to/AuroraOS       (Linux/macOS)
```

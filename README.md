# MODCODE

Retro-styled Minecraft modpack hub, hosted as a static GitHub Pages site.

## Website

After GitHub Pages is enabled for the `main` branch and repository root, the site should be available at:

https://klumm.github.io/MODCODE/

## MODCODE Studio\n\nOpen [Studio](https://klumm.github.io/MODCODE/app.html) for Hebrew RTL account UI, Firebase email/password auth, private JAR/ZIP uploads, and a browser code editor. Firebase setup is required; follow [SETUP.md](./SETUP.md) and publish the provided security rules.\n\nHebrew homepage: https://klumm.github.io/MODCODE/index-he.html\n\n## Packwiz starter pack

The hosted starter manifest is at:

https://klumm.github.io/MODCODE/packs/modcode-starter/pack.toml

Current target: Minecraft 1.21.1 + Fabric 0.16.10. This starter pack currently contains no mods yet; it is a valid starting manifest and hosting path, not a complete ready-to-play modpack.

## Manage the pack locally

Install Packwiz from its official instructions, then in `packs/modcode-starter`:

- `packwiz modrinth install <mod-slug>` to add a Modrinth mod
- `packwiz update --all` to update the pack's mods
- `packwiz refresh` after manually changing pack files

Commit the updated TOML files to `main`; GitHub Pages will host the latest manifest and installer can pull updates on the next launch.

Official docs: https://packwiz.infra.link/tutorials/creating/getting-started/

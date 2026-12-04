# MC NeoForge Server Pack

Minecraft 1.21.1 / NeoForge 21.1.268 server modpack, managed with [packwiz](https://packwiz.infra.link/).

## Install / update (server)

```bash
java -jar packwiz-installer-bootstrap.jar -g -s server https://raw.githubusercontent.com/Lyrina-ax/mc_mangaer/main/pack.toml
```

The installer is idempotent: it downloads missing/changed mods and removes mods no longer in the pack.

## Local pack editing

```bash
packwiz modrinth add <slug>          # add a Modrinth mod
packwiz curseforge add <slug>        # needs CF_API_KEY
packwiz update --all                 # bump versions
packwiz refresh                      # regenerate index.toml
```

## Notes

- Mods: 19 total; JER is client-side only.
- FTB Library / FTB Ultimine / Twilight Forest come from CurseForge CDN URLs (no CF API key on the server), so `packwiz update` will not bump them automatically.

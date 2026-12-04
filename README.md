# MC NeoForge Server Pack

Minecraft 1.21.1 / NeoForge 21.1.268, managed with [packwiz](https://packwiz.infra.link/).

One metadata source, two install sets selected by `side` in each `mods/*.pw.toml`:

- **server**: 15 mods (12 `both` + QBM / Lithium / Krypton)
- **client**: 27 mods (12 `both` + 15 `client`-only, incl. Sodium, Iris, AppleSkin, JEI, Jade, JourneyMap, JER, IPN, Neat, Prickle, Mouse Tweaks)

## Server install / update

```bash
java -jar packwiz-installer-bootstrap.jar -g -s server https://raw.githubusercontent.com/Lyrina-ax/mc_mangaer/main/pack.toml
```

The installer is idempotent: it downloads missing/changed mods and removes mods no longer in the pack (client-only mods are skipped).

## Client install

Download the `.mrpack` from [Releases](https://github.com/Lyrina-ax/mc_mangaer/releases) and import it into PCL2, Prism Launcher, or Modrinth App. PCL2 does not auto-update the pack; use packwiz-installer if you need launch-time updates.

## Local pack editing

```bash
packwiz modrinth add <slug>          # add a Modrinth mod
packwiz curseforge add <slug>        # needs CF_API_KEY
packwiz update --all                 # bump versions
packwiz refresh                      # regenerate index.toml
```

## Notes

- Mods: 30 total; 15 client-only, 3 server-only, 12 both.
- FTB Library / FTB Ultimine / Twilight Forest come from CurseForge CDN URLs (no CF API key on the server), so `packwiz update` will not bump them automatically.
- `.packwizignore` keeps README / `.github` / `dist` / `.mrpack` out of server/client instances.

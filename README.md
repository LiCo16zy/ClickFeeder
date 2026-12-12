# ClickFeeder

ClickFeeder is a client-side Fabric mod that lets you feed multiple animals with one right-click.

**Supported Minecraft versions** · 26.1, 26.1.1, 26.1.2, 26.2, 26.3, 26.4

## Usage

Download the JAR from [GitHub Releases](https://github.com/Mxlted/ClickFeeder/releases/latest) or [Modrinth](https://modrinth.com/mod/clickfeeder) and place it in your Minecraft instance’s `mods/` folder.

Hold breeding food in your main hand and **right-click into the air**. For example, use wheat near cows or sheep.

- By default, each click feeds up to 20 adult animals in a 5-block radius, nearest first.
- Animals must be visible and within normal interaction reach, even if you increase the search radius. Server rules can still block feeding.
- When a stack runs out, ClickFeeder switches to matching food in another hotbar slot or restocks from your inventory.
- If no animals qualify, the item works as usual.

## Settings

Install [Mod Menu](https://modrinth.com/mod/modmenu) and [Cloth Config](https://modrinth.com/mod/cloth-config) for the in-game settings screen. Both are optional.

You can also create or edit `config/clickfeeder.json` while Minecraft is closed. Saved settings still apply if you remove either mod.

| Setting | JSON key | Default |
| --- | --- | --- |
| Enabled | `enabled` | `true` |
| Search radius (1–8 blocks) | `feedRadius` | `5` |
| Animals per click (1–64) | `maxFeedsPerClick` | `20` |
| Switch hotbar slots | `switchHotbar` | `true` |
| Restock from inventory | `restockInventory` | `true` |
| Feed baby animals | `feedBabies` | `false` |
| Sneak to bypass | `sneakBypass` | `false` |

Enable **Sneak to bypass** to use food normally while sneaking.

## Build from source

With JDK 25 installed, run the Gradle wrapper from the repository root.

- **Windows** `.\gradlew.bat build`
- **macOS and Linux** `sh ./gradlew build`

The mod JAR is written to `build/libs/clickfeeder-<version>.jar`.

---

[Report an issue](https://github.com/Mxlted/ClickFeeder/issues) · [MIT license](LICENSE)

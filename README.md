# Dungeons & Warcraft — Image Library

Published image assets for The DM's Codex Dungeons & Warcraft project. These direct image links can be used in Homebrewery. Art-direction documents, prompts, manuscripts, working files and local reference collections are maintained separately.

## Current assets

| Asset | File | Direct image |
|---|---|---|
| Shaman — selected class illustration | [Class illustration](Images/Classes/Shaman.png) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Classes/Shaman.png) |
| Earth Elemental companion | [Companion](<Images/Monsters/earth elemental companion.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Monsters/earth%20elemental%20companion.png) |
| Fire Elemental companion | [Companion](<Images/Monsters/Fire elemental companion.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Monsters/Fire%20elemental%20companion.png) |
| Storm Elemental companion | [Companion](<Images/Monsters/Storm elemental companion.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Monsters/Storm%20elemental%20companion.png) |
| Warrior battle tapestry — flat colours | [Tapestry](<Images/Classes/Warrior - Battle Tapestry v2 - Flat Colours.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Classes/Warrior%20-%20Battle%20Tapestry%20v2%20-%20Flat%20Colours.png) |
| Warrior — Night Elf, Orc and Pandaren battle at night | [Class illustration](<Images/Classes/Warrior - Night Elf Orc Pandaren Battle v3 - Night.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Classes/Warrior%20-%20Night%20Elf%20Orc%20Pandaren%20Battle%20v3%20-%20Night.png) |
| Night Elf — selected character | [Character](<Images/Races/Characters/Night Elf.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Races/Characters/Night%20Elf.png) |
| Orc — selected character | [Character](<Images/Races/Characters/Orc.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Races/Characters/Orc.png) |
| Pandaren — selected character | [Character](<Images/Races/Characters/Pandaren.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Races/Characters/Pandaren.png) |
| Troll — selected character | [Character](<Images/Races/Characters/Troll.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Races/Characters/Troll.png) |
| Tauren — selected character | [Character](<Images/Races/Characters/Tauren.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Races/Characters/Tauren.png) |
| Draenei — selected character | [Character](<Images/Races/Characters/Draenei.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Races/Characters/Draenei.png) |
| Inner-cover castle — v3, transparent vignette | [Inner cover](<Images/Covers/Inner Cover Castle - Painterly v3.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Covers/Inner%20Cover%20Castle%20-%20Painterly%20v3.png) |
| Moonlit Night Elf cover / style reference | [Cover](<Images/Covers/Moonlit Night Elf Ranger- Front cover.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Covers/Moonlit%20Night%20Elf%20Ranger-%20Front%20cover.png) |
| Sunset watchtower / environment style reference | [Environment](<Images/Environments/Golden Watchtower at Sunset.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Environments/Golden%20Watchtower%20at%20Sunset.png) |
| Existing project logo | [Logo](Images/Logo.png) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Logo.png) |
| Existing The DM's Codex logo | [Logo](<Images/the DM's Codex Logo.png>) | [Raw PNG](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/the%20DM%27s%20Codex%20Logo.png) |

## Folder conventions

- Images/Covers — accepted cover illustrations.
- Images/Environments — accepted environments and landscapes.
- Images/Classes — accepted class illustrations and battle scenes.
- Images/Monsters — user-selected creature and companion illustrations.
- Images/Races — accepted species illustration exports when explicitly published.
- Images/Races/Characters — user-selected race character images, including Night Elf, Orc, Pandaren, Troll, Tauren and Draenei.
- Images/Branding — new branding exports; existing logo paths above remain unchanged.

Use descriptive filenames. Once a file is used by a published brew, keep its path stable. Publish a separately named revision when a new version is accepted; check affected brews before retiring a URL. User curation determines what is accepted and published.

The previous Images/Races/Night Elf.png URL remains retired by user instruction. This setup does not restore other deleted artwork or publish unreviewed local candidates.

## Homebrewery examples

Interior image:

```markdown
![Sunset watchtower](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Environments/Golden%20Watchtower%20at%20Sunset.png){width:100%}
```

Full-page cover image (cropped to fit while keeping its proportions):

```markdown
![Moonlit Night Elf](https://raw.githubusercontent.com/TheDMsCodex/Dungeons-Warcraft/main/Images/Covers/Moonlit%20Night%20Elf%20Ranger-%20Front%20cover.png){position:absolute,inset:0,width:100%,height:100%,object-fit:cover,object-position:center}
```

These files are publication/reference assets at their recorded pixel dimensions; a style reference does not establish a native 300-ppi full-page print master.

## Keeping the repository image-only

The .gitignore allows image files under Images and root README/.gitignore metadata. It is a convenience filter, not an approval system: inspect each staged path before committing. Uploads made through GitHub's website can bypass a local ignore filter. Keep source documents, PDFs, prompts, clip/PSD files and drafts outside this checkout.

# ChattyLittleNPC - Vanilla German (deDE) voiceovers
AI-generated voiceover pack for the [ChattyLittleNPC](https://github.com/mantaskazlauskas/ChattyLittleNpc) addon: German voiceovers (quests, gossip and more) for World of Warcraft: Vanilla. ChattyLittleNPC plays it when your client (or its language setting) is German. Lines this pack has no recording for fall back to the English packs if they are installed ([quests](https://github.com/mantaskazlauskas/ChattyLittleNPC-Vanilla-Voiceovers), [books & gossip](https://github.com/mantaskazlauskas/ChattyLittleNPC-Vanilla-Voiceovers-books-and-gossip)).

This pack used to live in [ChattyLittleNPC-Vanilla-Voiceovers](https://github.com/mantaskazlauskas/ChattyLittleNPC-Vanilla-Voiceovers) and moved to its own repository so it can be published to CurseForge automatically. The addon folder name is unchanged, so an installed copy just keeps updating.

## For players
1. Install ChattyLittleNPC.
2. Get this pack from CurseForge, or download `ChattyLittleNpc_Vanilla_deDE_voiceovers-v<version>.zip` from the [Releases](https://github.com/mantaskazlauskas/ChattyLittleNPC-Vanilla-Voiceovers-deDE/releases) page.
3. Extract it into `World of Warcraft/<version>/Interface/AddOns/`, so that you end up with `Interface/AddOns/ChattyLittleNpc_Vanilla_deDE_voiceovers/`.

## For maintainers

### Layout
```
ChattyLittleNpc_Vanilla_deDE_voiceovers/
    ChattyLittleNpc_Vanilla_deDE_voiceovers.toc   version, title, file list
    VoiceoversList.lua   GENERATED: the pack's global table, file list + durations
    voiceovers/          the .ogg files, directly in this folder
generate_voiceovers_list.py   builds VoiceoversList.lua
deploy.py                     copies the pack into your local WoW install (set WOW_ROOT first)
release.py                    tags the .toc version and creates the GitHub release
pkgmeta.yaml                  CurseForge packaging (moves the pack folder to the top of the zip)
.github/workflows/release.yml builds the GitHub release ZIP
```

The folder and `.toc` names must stay `ChattyLittleNpc_Vanilla_deDE_voiceovers`: ChattyLittleNPC finds packs by that pattern, and players' installs depend on it.

### Releasing
1. Copy new or changed `.ogg` files into `ChattyLittleNpc_Vanilla_deDE_voiceovers/voiceovers/` (the text-generation app's Export tab does this and regenerates the list).
2. Regenerate the list if you copied by hand: `python generate_voiceovers_list.py`. **Commit it**: CurseForge ships the committed `VoiceoversList.lua` as it is.
3. Bump `## Version` in the `.toc`, commit and push `main` (through a pull request, see below).
4. `python release.py` (dry run), then `python release.py --create`. It tags `v<version>` and publishes the GitHub release.

Publishing the release fires the repository's CurseForge webhook (release events only, so pushes to `main` don't build alpha files), and CurseForge packages the tagged commit. The GitHub workflow attaches its own ZIP to the release; it only runs for releases by the repository owner.

### Contributing
`main` is protected: changes go through a pull request, which only the repository owner can merge. Force pushes and deleting `main` are blocked.

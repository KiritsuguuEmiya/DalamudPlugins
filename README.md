# DalamudPlugins

Custom Dalamud plugin repository for [KiritsuguuEmiya](https://github.com/KiritsuguuEmiya) plugins.

## Install

Dalamud → Settings → Experimental → Custom Plugin Repositories, add:

```
https://raw.githubusercontent.com/KiritsuguuEmiya/DalamudPlugins/main/pluginmaster.json
```

## Plugins

| Plugin | Source | Release asset |
|--------|--------|---------------|
| DcNotify | [KiritsuguuEmiya/DcNotify](https://github.com/KiritsuguuEmiya/DcNotify) | `…/releases/latest/download/DcNotify.zip` |
| HuntTrainAuto | [KiritsuguuEmiya/AutoHunt](https://github.com/KiritsuguuEmiya/AutoHunt) | `…/releases/latest/download/HuntTrainAuto.zip` |

Both plugins publish **GitHub Releases** with asset `{InternalName}.zip`. After tagging `v*`, each repo’s Release workflow uploads that zip; then bump `AssemblyVersion` / `LastUpdate` here if needed.

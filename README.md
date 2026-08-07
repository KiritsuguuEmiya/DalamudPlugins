# DalamudPlugins

Custom Dalamud plugin repository for [Kiri12121212](https://github.com/Kiri12121212) plugins.

## Install

Dalamud → Settings → Experimental → Custom Plugin Repositories, add:

```
https://raw.githubusercontent.com/Kiri12121212/DalamudPlugins/main/pluginmaster.json
```

## Plugins

| Plugin | Source | Release asset |
|--------|--------|---------------|
| DcNotify | [Kiri12121212/DcNotify](https://github.com/Kiri12121212/DcNotify) | `…/releases/latest/download/DcNotify.zip` |
| HuntTrainAuto | [Kiri12121212/AutoHunt](https://github.com/Kiri12121212/AutoHunt) | `…/releases/latest/download/HuntTrainAuto.zip` |

Both plugins publish **GitHub Releases** with asset `{InternalName}.zip`. After tagging `v*`, each repo’s Release workflow uploads that zip; then bump `AssemblyVersion` / `LastUpdate` here if needed.

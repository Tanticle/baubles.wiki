# Datapack Configuration
Baubles 2 provides ways for developers and modpack developers to configure properties of their items via datapacks, specificially tags.

Found under the namespace `baubles`, the mod provides 7 different tags for items to be sorted into, each corresponding to one of the bauble slots:

| Slot Type | Tag | Notes |
|-----------|-----|-------|
| Amulet | `baubles:amulet` | |
| Ring | `baubles:ring` | An item tagged as a ring will fit in both ring slots. |
| Belt | `baubles:belt` | |
| Head | `baubles:head` | Not to be confused with the vanilla helmet slot. |
| Body | `baubles:body` | Not to be confused with the vanilla chestplate slot. |
| Charm | `baubles:charm` | |
| Trinket/Any | `baubles:any` | An item tagged as a trinket can be put into any of the bauble slots. |

For reference, the folder structure for baubles tag has to look like the following tree:
```
data/
└── baubles/
    └── tags/
        └── item/
            ├── amulet.json
            ├── ring.json
            ├── belt.json
            ├── head.json
            ├── body.json
            ├── charm.json
            └── any.json
```
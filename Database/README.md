# Database

New database folder for the Unity game project.

Store game data files here (e.g. JSON/ScriptableObject exports, item/level definitions,
save schemas, etc.). This folder replaces the previous Cardano token-metadata registry that
lived in `mappings/`.

> Note for Unity: assets that need to be loaded at runtime via `Resources.Load` must live
> under an `Assets/Resources/` path. If this database is meant to be imported by the Unity
> editor, consider placing it under `Assets/` (e.g. `Assets/Database/`).

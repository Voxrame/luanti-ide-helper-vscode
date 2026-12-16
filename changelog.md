# Change Log

## [1.0.11](https://github.com/Voxrame/luanti-ide-helper-vscode/releases/tag/1.0.11)
 - Update `library` submodule.
   * library 2c3b240...aac43f2 (2):
     > Add `MoveResult`, `CollisionInfo`(`NodeCollisionInfo|ObjectCollisionInfo`) for precise `EntityDefinition.on_step()` annotation; provide docs matching actual engine behavior.
     > `core.is_protected()`: types annotation, precise doc.
 - Update `library` submodule.
   * library aac43f2...d9354d9 (1):
     > Add fogotten `end` to close function.
 - Update `library` submodule.
   * library d9354d9...17bf9a6 (5):
     > Add `WearBarParams` classes, add `ItemStack:get_wear_bar_params()`, `ItemDefinition.wear_color`.
     > ItemStack: precise `:add_item()`, `:get_name()`.
     > ItemStack: add `:set_metadata()`, `:equals()`.
     > ItemStack: add `:add_wear_by_uses()`, `:get_description()`, `:get_short_description()`.
     > Add `ColorTable` and use as variant of `ColorSpec`.
 - Update `library` submodule.
   * library 17bf9a6...67033e1 (1):
     > Add `ToolCapabilities` classes, precise annotations and use in `ItemDefinition`, `ItemStack` and `ItemStackMetaRef`.
 - Update `library` submodule.
   * library 67033e1...2b19b86 (2):
     > ItemStack: precise `clear()`, `replace()`, `to_table()` and use `integer` types.
     > ItemStack: precise `set_name`, set_count`, `add_wear`, `set_wear`.

## [1.0.10](https://github.com/Voxrame/luanti-ide-helper-vscode/releases/tag/1.0.10)
 - Update `library` submodule.
   * library 8c5af6f...2db1fe9 (1):
     > Annotations: `EntityDefinition.on_punch()`: `damage` is `integer` (per engine 5.18).
 - Update `library` submodule.
   * library 2db1fe9...d427887 (1):
     > Annotations: `hash_node_position` & `get_position_from_hash`
 - Update `library` submodule.
   * library d427887...2c3b240 (5):
     > Precise `NodeDefinition`: use `MapVector`, `NodeTable`, `NodeMetaTable`, `ItemStackTable`, rewrite doc for `after_place_node` as in engine.
     > Precise `core.register_on_punchplayer` & `core.register_on_player_receive_fields` return types.
     > Precise `environment_access`: use `MapVector`, exactly `Entity?` for `core.add_item`
     > Add `MetaDataTable`, `NodeMetaTable` & `NodeMetaTableInput` classes for precise annotating.
     > Improve annotations for `ItemStack` & `ObjectRef`.

## [1.0.9](https://github.com/Voxrame/luanti-ide-helper-vscode/releases/tag/1.0.9)
 - Update `library` submodule.
   * library 6168e26...8c5af6f (2):
     > Annotations: entities — optional callbacks, typed `self` via `LuaEntity<T>`, `RegisteredEntityDefinition`.
     > Annotations: types for `core.registered_*` & other global tables; remove nonexistent `core.registered_schematics`.
 - `release`: pull (with rebase, autostash & submodules) before bumping the version.
 - Entities: `self` in `EntityDefinition` callbacks is now typed — inherit your entity class from `LuaEntity<YourClass>`
   (`---@class mymod.Entity: LuaEntity<mymod.Entity>`) to get its fields in `self`; all callbacks are optional now.
 - LuaLS: fields inherited through generic classes may not be visible (EmmyLua is recommended).

## [1.0.8](https://github.com/Voxrame/luanti-ide-helper-vscode/releases/tag/1.0.8)
 - Update `library` submodule.
   * library c9f3085...d19edc2 (1):
     > Annotations: `Settings(filename)` constructor.
 - Update `library` submodule.
   * library d19edc2...6168e26 (1):
     > Annotations: `core.get_player_information()` & `core.get_player_window_information()` return types (per engine source).

## [1.0.7](https://github.com/Voxrame/luanti-ide-helper-vscode/releases/tag/1.0.7)
 - Fix: annotations (library) were missing from packages since 1.0.2

## [1.0.6](https://github.com/Voxrame/luanti-ide-helper-vscode/releases/tag/1.0.6)
 - Update `library` submodule.
   * library 92cf1c4...ea41411 (1):
     > Annotations: `core.registered_nodes` returns `RegisteredNodeDefinition` with non-nil defaults
 - Update `library` submodule.
   * library ea41411...c9f3085 (14):
     > Move "Global objects" & "Global tables" into `core_namespace/global_objects.lua` & `core_namespace/global_tables.lua`. Relates #1.
     > Move "Misc." into `core_namespace/misc.lua`. Relates #1.
     > Move "Storage API" into `core_namespace/storage_api.lua`. Relates #1.
     > Move "HTTP Requests" into `core_namespace/http_requests.lua`. Relates #1.
     > Move "Schematics" into `core_namespace/schematics.lua`. Relates #1.
     > Move "Particles" into `core_namespace/particles.lua`. Relates #1.
     > Move "Bans" into `core_namespace/bans.lua`. Relates #1.
     > Move "Server" into `core_namespace/server.lua`. Relates #1.
     > Move "Async environment" into `core_namespace/async_environment.lua`. Relates #1.
     > Move "Timing" into `core_namespace/timing.lua`. Relates #1.
     > Move "Sounds" into `core_namespace/sounds.lua`. Relates #1.
     > Move "Defaults for the `on_punch` and `on_dig` node definition callbacks" into `core_namespace/defaults_for_nodes.lua`. Relates #1.
     > Move "Defaults for the `on_place` and `on_drop` item definition functions" into `core_namespace/defaults_for_items.lua`. Relates #1.
     > Move "Rollback" into `core_namespace/rollback.lua`. Relates #1.
 - Exclude demo gif, library changelog & `.gh-release` from VSIX.

## [1.0.5](https://github.com/Voxrame/luanti-ide-helper-vscode/releases/tag/1.0.5)
 - Update `library` submodule.
   * library 4dafb68...d075813 (1):
     > Move "Global callbacks" into `core_namespace/registration/global.lua`. Relates #1.
 - Update `library` submodule.
   * library d075813...a5022b7 (4):
     > Move "Environment access" into `core_namespace/registration/environment_access.lua`. Relates #1.
     > Move "Chat" into `core_namespace/registration/chat.lua`. Relates #1.
     > Move "Authentication" into `core_namespace/registration/authentication.lua`. Relates #1.
     > Move "Setting-related" into `core_namespace/registration/settings.lua`. Relates #1.
 - Update `library` submodule.
   * library a5022b7...de20880 (4):
     > Move "Item handling" into `core_namespace/registration/item_handling.lua`. Relates #1.
     > Move "Formspec" into `core_namespace/registration/formspec.lua`. Relates #1.
     > Move "Inventory" into `core_namespace/registration/inventory.lua`. Relates #1.
     > Move "Mod channels" into `core_namespace/registration/mod_channels.lua`. Relates #1.
 - Update `library` submodule.
   * library de20880...92cf1c4 (1):
     > Improve `core_namespace/authentication.lua` annotations; add missed func.
 - Improve `./release` script.

## [1.0.4](https://github.com/Voxrame/luanti-ide-helper-vscode/releases/tag/1.0.4)
 - CI: add creating GH release step. VX-18.
 - CI: add `update-library.yml` wf for up submodule by event trigger (from another repo). VX-18.
 - CI: ability to manual run - for run and **wait** result from another repository wf. VX-18.
 - CI: grant permissions for built-in token in `update-library.yml`. VX-18.
 - Update `luanti-ide-helper` 3056f1e...ec2f352 (1):
    > CI: add notifing another repos about changes for update submodule. VX-18.
 - Update `luanti-ide-helper` ec2f352...51cacb4 (1):
    > CI: `notify-changes.yml`: check results every 10s instead 1m. VX-18.
 - Update `luanti-ide-helper` 51cacb4...aad23d2 (2):
    > Add space-lines between functions in `core_namespace.lua`.
    > Deprecate `minetest.` ns. Fix `NodeDefinition.after_place_node()` annotation.
 - Update `luanti-ide-helper` aad23d2...4dafb68 (1):
    > Precise `MapPosition` -> `MapVector` where it needed.

## [1.0.3](https://github.com/Voxrame/luanti-ide-helper-vscode/releases/tag/1.0.3), [1.0.2](https://github.com/Voxrame/luanti-ide-helper-vscode/releases/tag/1.0.2), [1.0.1](https://github.com/Voxrame/luanti-ide-helper-vscode/releases/tag/1.0.1), [1.0.0](https://github.com/Voxrame/luanti-ide-helper-vscode/releases/tag/1.0.0)
 - [View Changes `1.0.0` - `1.0.3`](https://github.com/Voxrame/luanti-ide-helper-vscode/commits/1.0.3)

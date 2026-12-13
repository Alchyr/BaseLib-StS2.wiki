Wiki is currently being built [here](https://alchyr.github.io/BaseLib-Wiki/)

If you're looking for a guide for getting started making a mod, see [here](https://github.com/Alchyr/ModTemplate-StS2/wiki)

For installation, download the `.zip` or three separate files (.dll, .json, .pck) from the latest [release](https://github.com/Alchyr/BaseLib-StS2/releases) and place them in the `mods` folder. If you download the zip, extract the files.

You will have to make the mods folder yourself if you have not already.

Windows/Linux: `steamapps/common/Slay the Spire 2/mods`

Mac: `SlayTheSpire2.app/Contents/MacOS/mods`

### Changelog
v3.4.10
* minimum game version is now 0.111.1
* fixes
* option to serialize config properties instead of using string conversion (ConfigSerializeAttribute)
* CustomResourceSpentEntry for combat history
* ignore null message service when unregistering messages (when continuing run from menu)
* change compatibility to remove compatibility helper mod
* adjust config menu to prevent crashes due to duplicate names
* arabic loc
* show keyboard hotkey in mod config menu
* allow PoolAttribute to specify pool by full type name and skip if not found
* add default position method for custom pile transitions when no card model is provided
* make using selection screen prompt not crash for custom card models missing this loc
* exclude duplicate potions in character pools from potion lab

v3.4.6-9
 - mostly small fixes and compatibility updates

v3.4.5
 - linked rewards
 - custom credits
 - common reward fixes
 - beta compat
 - other small fixes

v3.4.1-3.4.4
- additional beta compatibility cleanup

v3.4.0
- Beta compat
- card type text modifiers
- show multiple starting relic in char select
- add custom chars to stats screen
- smaller fixes



v3.3.7
- Card play destination patch fixes
- Japanese loc

v3.3.6
- beta compat
- what mod
- healthbar forecast features/fixes
- scry
- mod config save/load adjustments
- wip custom resources

v3.3.5
* small bugfixes
* restore CustomCardPool card reward serialization on main branch

v3.3.4
- Compatibility for CustomTemporaryPower on main branch when compiling against beta branch

v3.3.3
- Beta compat
- option to auto-clone spirefields on models. Call `.CopyOnClone` on the SpireField when instantiating it.
- fix custom target autoplay
- bugfixes
- Temporary issue: patch fixing CustomPool serialization for card rewards is disabled, due to this property being removed entirely on beta branch.

v3.3.1, v3.3.2
 - Bugfixes

v3.3.0
 - New update compatibility
 - additional common rewards types
 - CustomCalculatedVars work on additional types
 - additions to CardModifier
 - improve log window performance
 - bugfixes

v3.2.1
- ITrashHeapCard/ITrashHeapRelic
- MultiPileCardSelect
- IAfterCardDowngraded
- ConfigOverrideLocalizationAttribute
- Bugfixes

v3.2.0
- Async patch fix
- Character select sorting utility
- Fix custom calculated var calculation in relics/powers to take into account base and mult vars

v3.1.9
- Rewrite AsyncMethodCall to fix some issues
- Add extension on ModelDb to get CardModifier instance (requires language level 14 to use, otherwise can call `CardModifier.Get`
- MoveBuilder helper for defining monster moves
- Bugfixes/additional model type support for temporary power model
- Add uid:// and user:// path support to some methods
- SeenByDefault property on custom pools
- Fix scene conversion registration for CustomMonsterModel

v3.1.8
- main branch compatibility
- LockedOption shortcut in CustomEventModel

v3.1.7
- Small change, adds back death animation playback + wait but with cancellation token added

v3.1.6
- Bugfixes (mp save loading, ModAudio sfx default volume)

v3.1.5
- fix some stuff
- add IRunState support for SavedSpireField
- some additions to CommonActions

v3.1.4
- beta compat
- Custom run save data
- barebones CardModifier class
- CustomLocTableManager.Register to load additional loc files

v3.1.3
 - basic two amount powers
 - custom targeting (CustomTargetType)
 - basic CustomRestSiteOption for setting custom image path
 - fixes/improvements to godot animation support
 - adjust node conversion to fix some issues
 - fix maxhandsize patch on beta
 - calculated var defining shortcuts (MakeCalculated methods in CustomCardModel; see comments)
 - card reward serialization (for options currently unsupported by basegame serialization)
 - swap customancient can spawn to check a custom method

v3.1.2
 - beta compat
 - Scrolling for custom run char selection
 - Fix AnyPlayerCardTargeting for main

v3.1.1
 - ModAudio
 - char selection scroll (Enabled if at least 8 options)
 - CustomReward, custom messages (networking)
 - ITomeCard (set specific card for dusty tome instead of default any random non-tooth ancient card)
 - any-player targeting patch
 - Fixes: CustomBannerMaterial, simpleloc pluralization, `/` to disable * and $ highlighting in simpleloc, add IsAllowed check on relics options of CustomAncients, content lists are sorted, multiplayer hands renamed (placeholder fix), placeholder transition sfx, placeholder icon outline, StaticHoverTip enum functionality, fix AddedNode when multiple types are added to one node type, add some more convenience methods to ConstructedCardModel

v3.1.0
 - CustomActModel
 - AsyncMethodCall + AfterCardPlayedPatch rework
 - inverted temp powers
 - [ConfigIgnoreRestoreDefaults]

v3.0.9
 - Compatibility update.
 - Console autocomplete adjustment patch

v3.0.8
 - Fix desync caused by after card play postfix
 - fix to scene constructor of AddedNode
 - allow nullable cardplay in CommonActions.CardBlock
 - fixes to NodeFactory unique node generation and NEnergyCounterFactory
 - other small fixes/adjustments

v3.0.7
 - AddedNode SpireField variant for adding a node to a scene
 - relic image overrides (+yummy cookie)
 - remove baselib singleton (replace with patches, to avoid affecting modeldb hash)
 - add modeldb hash display
 - global card description modifiers (`DescriptionOverrides.CustomizeDescription += delegate`)
 - DisplayVar

v3.0.6
 - Log window fixes

v3.0.5
 - Purge
 - IMaxHandSizeModifier
 - \#\# to disable simplified loc
 - config attributes rework
 - bugfixes

v3.0.4
 - Purge
 - IMaxHandSizeModifier
 - \#\# to disable simplified loc
 - config attributes rework
 - bugfixes

v3.0.3 - Small one
 - Adjustments/additions to SimpleLoc
 - Additional enum gen methods for dynamic enum generation
 - Sort common actions selection when from draw

v3.0.2
 - Bugfixes
 - Mod config updates
 - zhs
 - IAddDumbVariablesToPowerDescription
 - character selection/randomization enable/disable for custom character
 - simplified loc
 - NRestSiteCharacterFactory
 - Generate enums using hashes for consistent value generation
 - CustomCalculatedVar classes for arbitrary numbers of calculated variables

v3.0.1
 - Exists to avoid version issues with version 3.0.0 on nuget

v0.2.9 + v0.3.0 (adjustment)
 - CustomEventModel, CustomEnchantmentModel
 - rus loc (Nitablade)
 - fix missing exceptions in showlog
 - Archaic Tooth interface (ITranscendenceCard)
 - ConstructedCardModel improvements
 - hp overlay bugfix

v0.2.8
 - Changed and increased logging of patch process.
 - Health bar previews

v0.2.7
 - Minor fixes

v0.2.6
 - Compatible with both main branch and beta
 - Config features
 - Logger uses Godot log to properly get same text as normal log file
 - CustomSingletonModel
 - Harmony Patch Dump
 - csproj setup adjustments

v0.2.5
 - Hotfixes for 0.2.4

v0.2.4
 - New custom models
 - bitflag custom enums
 - ancient path outline method patch
 - per-card frame material, 
 - add publicizer
 - fix healing hook patch for beta 
 - mod config updates
 - custom potion model method name changes

v0.2.3
 - small hotfix for portrait images

v0.2.2
- log window scaling/zoom, ultrawide/hidpi
- SavedSpireField
- ILocalizationProvider allows models to provide localization in code - needs update to analyzer to not complain about classes that do this
- log window improvements
- mod config improvements
- fix custom asset path loading and ANY loc loading for CustomAncientModel
- Use custom portrait for portrait as well as png portrait
- semi-automated scene conversions; scenes registered to be converted to a specific type will automatically be converted when instantiated
- add NMerchantCharacter conversion, supports same animations as NCreatureVisuals
- CustomTemporaryPower/CustomTemporaryPowerWrapper

v0.2.1
 - Compatibility for beta branch update.
 - CommonActions.CardAttack will use CalculatedDamageVar if it exists
 - SavedProperty checker will use GetProperties instead of GetDeclaredProperties and adjusted warning
log and config improvements

v0.2.0
 - Rewrite node gen into NodeFactory
 - Energy orb factory
 - CustomOrbModel
 - showlog polish
 - More config improvements

v0.1.9
 - More mod config work by exscape, looks very nice now
 - Another small patch for character compatibility with epoch code
 - Added method in GodotUtils to generate NCreatureVisuals from a png
 - Added `ConstructedCardModel` as an alternative way to define cards (can be used as base instead of `CustomCardModel`)
 - Godot AnimationPlayer used for visuals will have animation stopped before trying to play it again on animation trigger

v0.1.8
 - Fix error with relic ui addition code
 - `showlogs` console command to open log window
 - Properties marked with [SavedProperty] will automatically be registered to function properly
 - Mod config save/load reworked
 - Mod config hovertips and other fixes

v0.1.7
 - Missing localization keys will generate a log warning instead of crashing.
 - Cards, relics, and potions can implement `ICustomUiModel` to add custom UI.
 - Dynamic variable `WithTooltip` method can now receive any desired localization key.

v0.1.6
 - Custom enum generation is sorted for consistent ordering for multiplayer compatibility

v0.1.5
 - Added [mod interop](https://alchyr.github.io/BaseLib-Wiki/docs/utilities/mod-interop.html)

[v0.1.4](https://github.com/Alchyr/BaseLib-StS2/pull/40)
 - Mod configuration fixes/features (https://github.com/Alchyr/BaseLib-StS2/pull/41)
 - Add ICustomPowerModel interface to be used with basegame classes that inherit from PowerModel
 - Additive and multiplicative heal modifier hooks
 - Godot AnimationPlayer support for NCreatureVisuals
 - Self-applied turn based debuffs will decay on the same turn if they were applied by a CustomModel

v0.1.3
 - Custom ancient dialogues
 - Helper for energy in card text/icons
 - Refund and Exhaustive keywords

v0.1.1
 - Auto-add card text keywords (Add `KeywordProperties` annotation on a custom keyword along with the `CustomEnum` annotation)

Older changes not logged.
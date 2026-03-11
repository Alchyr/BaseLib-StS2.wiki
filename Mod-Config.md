Mods that want customizable config options can register a config with BaseLib.

First, the config options must be defined. Create a class inheriting `ModConfig` or `SimpleModConfig`. If using `ModConfig` you will need to set up the UI for it yourself (explained later).

<img width="374" height="60" alt="image" src="https://github.com/user-attachments/assets/41f0cbce-cbe7-427d-81c4-4158f5cea827" />

Inside this class, define a public static property for each config value you desire. The value assigned to it will be the default value.

<img width="403" height="95" alt="image" src="https://github.com/user-attachments/assets/4b620951-6e66-41c0-92b1-30e9a421664c" />

Lastly, register the config. This is done in your main mod file's initializer, preferably as soon as possible so that config values will be loaded before the rest of your code runs.

<img width="429" height="56" alt="image" src="https://github.com/user-attachments/assets/f80d9b7c-0862-4f71-a170-bf6ef71407e8" />

These config values are saved locally to `%localappdata%/.baselib` on Windows. While it is intended to work on other operating systems, this has not yet been tested.

## Localization

Add detail - entries in `settings_ui.json`, key `MOD-PROPERTY_NAME.title`

## Config UI

The config can be found in game Settings -> Mod Settings -> Click a mod -> Gear button on top right. The button will not be visible if a mod does not have a config.

<img width="971" height="141" alt="image" src="https://github.com/user-attachments/assets/ff6ec6ea-0895-4f3f-a906-9a3b9b62e300" />

If you do not use `SimpleModConfig`, you will need to override `SetupConfigUI`. This method receives a `Control`, and must set up the UI to be displayed by adding it as a child/children of this `Control`.

SimpleModConfig currently only supports `bool` and `enum` values. This should be changed relatively soon.
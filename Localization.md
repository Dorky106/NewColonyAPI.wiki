CallbackType: AfterWorldload

DependsOn: "pipliz.server.localization.waitforloading"

ProvidesFor: "pipliz.server.localization.convert"

Function: PhentrixGames.NewColonyAPI.Managers.LocalizationManager.Localize(string, string)

Args: ModName, FullPathToLocalizationFolder
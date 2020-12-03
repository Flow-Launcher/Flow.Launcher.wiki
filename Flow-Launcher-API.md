API is located [here](https://github.com/Flow-Launcher/Flow.Launcher/blob/master/Flow.Launcher.Plugin/IPublicAPI.cs)

## API List

- `Flow.Launcher.ChangeQuery`: change flow launcher query
- `Flow.Launcher.RestartApp`: restart Flow Launcher
- `Flow.Launcher.SaveAppAllSettings`: save all Flow Launcher settings
- `Flow.Launcher.CheckForNewUpdate`: check for new Flow Launcher update
- `Flow.Launcher.ShellRun`: run shell commands
- `Flow.Launcher.CloseApp`: close flow launcher
- `Flow.Launcher.HideApp`: hide flow launcher
- `Flow.Launcher.ShowApp`: show flow launcher
- `Flow.Launcher.ShowMsg`: show messagebox
- `Flow.Launcher.GetTranslation`:  get translation of current language
- `Flow.Launcher.OpenSettingDialog`: open setting dialog
- `Flow.Launcher.GetAllPlugins`: get all loaded plugins
- `Flow.Launcher.StartLoadingBar`: start loading animation in flow launcher
- `Flow.Launcher.StopLoadingBar`: stop loading animation in flow launcher
- `Flow.Launcher.ReloadAllPluginData`: reload all flow launcher plugins

## JSON RPC Formating

```JSON
{
    "method": "Flow Launcher API Name",
    "parameters": []
}
```

### `Flow.Launcher.ChangeQuery`

- `query`, string
- `requery`, bool

```JSON
{
    "method": "Flow.Launcher.ChangeQuery",
    "parameters": [query, requery]
}
```

### `Flow.Launcher.ShellRun`

- `cmd`, string

```JSON
{
    "method": "Flow.Launcher.ShellRun",
    "parameters": [cmd]
}
```

### `Flow.Launcher.ShowMsg`

- `title`, string
- `sub_title`, string
- `ico_path`, string(path)

```JSON
{
    "method": "Flow.Launcher.ChangeQuery",
    "parameters": [title, sub_title, ico_path]
}
```
Old ROUNDS mods need [DuctTape](https://github.com/KieranK07/DuctTape) on the current game. Until it's on Thunderstore, one command installs it into Crosswind for you.

[Install Crosswind](https://github.com/KieranK07/crosswind/releases/latest) first. Each command downloads DuctTape and adds it to the ROUNDS profile you last had open in Crosswind. Crosswind then opens with DuctTape in your mod list.

## Mac

Paste into Terminal:

```sh
curl -fsSL -o /tmp/DuctTape-1.1.1.zip https://github.com/KieranK07/DuctTape/releases/download/v1.1.1/DuctTape-1.1.1.zip && open -n -a Crosswind --args --game rounds --install /tmp/DuctTape-1.1.1.zip
```

## Windows

Paste into PowerShell:

```powershell
$ProgressPreference = 'SilentlyContinue'; $z = "$env:TEMP\DuctTape-1.1.1.zip"; Invoke-WebRequest https://github.com/KieranK07/DuctTape/releases/download/v1.1.1/DuctTape-1.1.1.zip -OutFile $z; $exe = (Get-ChildItem "$env:LOCALAPPDATA\Crosswind\*.exe" | Where-Object Name -notlike 'uninstall*')[0].FullName; Start-Process $exe -ArgumentList "--game rounds --install `"$z`""
```

For another profile, add `--profile "Name"` after `--game rounds`.

Once DuctTape is on Thunderstore, remove this copy and install it from there, so Crosswind can update it.

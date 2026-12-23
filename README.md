# Tessera's Scoop bucket

[Tessera](https://tessera-emu.github.io/tessera/) for Windows, through
[Scoop](https://scoop.sh):

```powershell
scoop bucket add tessera-emu https://github.com/tessera-emu/scoop-bucket
scoop install tessera
```

Adding a bucket needs git: `scoop install git` if you don't have it. Tessera
goes in the Start menu, and `tessera` starts it from a terminal.

- **Update:** `scoop update tessera`. A new release gets here within 6 hours
  or so.
- **Uninstall:** `scoop uninstall tessera`. Your settings and saves stay in
  `%APPDATA%\tessera`.

Report problems in [Tessera's issues](https://github.com/tessera-emu/tessera/issues).

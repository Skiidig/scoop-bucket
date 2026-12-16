# Scoop Bucket

Scoop bucket for [SIGNAL](https://github.com/Skiidig/SIGNAL) and other Skiidig Windows utilities.

## Install SIGNAL

```powershell
scoop bucket add skiidig https://github.com/Skiidig/scoop-bucket
scoop install skiidig/signal
```

SIGNAL installs from the portable archive and runs with `--portable`, keeping profiles beside the executable in `data\profiles` (persisted across `scoop update`).

## Update

```powershell
scoop update
scoop update signal
```

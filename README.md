# OneDroid Scoop bucket

Kept for [OneDroid Indie](https://github.com/OneDro1d/onedroid-indie) on Windows. **There is no
manifest here yet:** Indie v0.1.0 supports Linux and macOS only, and native Windows support is
still to come. On Windows, use WSL and the Linux build (see the Indie README).

Once Windows is supported, the release workflow writes `onedroid.json` here, and then:

```powershell
scoop bucket add OneDro1d https://github.com/OneDro1d/scoop-bucket
scoop install onedroid
```

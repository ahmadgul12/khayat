# Downloads served by GitHub Pages

Drop release artifacts in this folder. GitHub Pages will serve them at
`https://<your-pages-host>/downloads/<filename>`.

## Windows installer

The site's "Download for Windows" button links to `KhayatAppSetup.exe`
in this folder (stable filename — no version suffix), so you can ship
new releases by overwriting the file without touching the HTML.

To publish a new build:

1. Build the installer from the repo root:

   ```cmd
   windows\installer\build_installer.bat
   ```

   This produces `windows\installer\Output\KhayatAppSetup_<version>.exe`.

2. Copy that file here and rename it:

   ```cmd
   copy windows\installer\Output\KhayatAppSetup_1.0.6.exe docs\downloads\KhayatAppSetup.exe /Y
   ```

3. Commit and push. GitHub Pages will serve the new installer at the
   same URL within a few minutes.

If you want users to be able to download a specific version
(`KhayatAppSetup_1.0.6.exe`) as well, copy it here under its versioned
name in addition to the stable one — both URLs will work.

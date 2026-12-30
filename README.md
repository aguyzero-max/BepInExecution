# BepInExecution

Test repository for **BepInDump**, a browser tool that opens BepInEx / Unity mod DLLs and Thunderstore ZIP packages.

## Live app

https://aguyzero-max.github.io/BepInExecution/

Open the live page and drop in `BlueGutterTank.dll` (in this repository) to see its plugin card, C# signatures, IL and embedded `.bundle` texture file. Everything runs in the browser. Files are not uploaded.

## Repository layout

- `BlueGutterTank.dll` - ULTRAKILL test mod used to check BepInDump.
- `site/` - compressed BepInDump source archive. The deploy workflow rebuilds the app from it.
- `.github/workflows/deploy.yml` - builds the app and publishes it to GitHub Pages.

To run the app locally, decode `site/source.b64.*` into a ZIP, unzip it, then run `npm install` and `npm run dev` inside `app/`.
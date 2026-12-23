# Publishing Red Browser releases

This repository is the public GitHub Releases update channel for Red Browser.

## One-time setup for the publisher

Create a fine-grained personal access token on GitHub with:
- Repository access: **Only select repositories** → `red-browser-updates`
- Repository permissions: **Contents: Read and write**

Keep the token private. Do not commit it, put it in the app, or send it in chat.

## Build and publish from Windows

In PowerShell, from the Red Browser source project folder:

```powershell
$env:GH_TOKEN = Read-Host "Paste your GitHub release token"
npm ci
npm run check
npm run publish:win
Remove-Item Env:GH_TOKEN
```

The token is read from the current PowerShell session only. Do not save it in `package.json`, `.env`, a batch file, or source control.

The app project must have this electron-builder publisher configuration:

```json
{
  "provider": "github",
  "owner": "HSF11414",
  "repo": "red-browser-updates",
  "private": false,
  "releaseType": "release"
}
```

For the first public release, prefer creating a test release such as `v0.1.9` and verifying it from an installed test copy before announcing it.

## Expected release assets

The Windows NSIS build should upload:
- `latest.yml`
- `Red-Browser-Setup-<version>-x64.exe`
- the matching `.blockmap` file if electron-builder generates one

All assets and `latest.yml` must come from the same exact build. Do not manually edit the generated YAML file.

## Release checklist

1. Increase `package.json` version; never reuse an already published version.
2. Run `npm ci` and `npm run check`.
3. Test the installer locally.
4. Set `GH_TOKEN` only in the publishing terminal session.
5. Run `npm run publish:win`.
6. Open the GitHub Releases page and verify that the release is **published**, not Draft.
7. Verify all expected assets are attached.
8. Test update detection using an installed older version.

## Security and reliability

- The app uses a public GitHub Releases feed and must not contain a token.
- The release token has write permission only for this updates repository.
- Keep the repository public so installed clients can check public releases anonymously.
- A public installer should be code-signed before broad distribution where feasible.
- Do not publish a release until the update path has been tested end-to-end.

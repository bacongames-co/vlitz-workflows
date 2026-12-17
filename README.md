# Vlitz workflows

Reusable GitHub Actions workflows for games that use [Vlitz](https://vlitz.co).

## Recording conformance

`recording.yml` checks a game's experience recording: the manifest, the recorded fixtures and the replay worker. From the
default branch it also registers the manifest and the worker in Vlitz, so Vlitz can replay a session with the rules of the
build that the player had.

Vlitz writes the calling file for you. Open the game's **Builds** page in Vlitz, connect GitHub, and select **Add replay
conformance**. It opens a pull request with this file:

```yaml
name: Vlitz recording

on:
  push:
    branches: ["main"]
  pull_request:
  workflow_dispatch:

permissions: {}

jobs:
  recording:
    uses: bacongames-co/vlitz-workflows/.github/workflows/recording.yml@v1
    permissions:
      contents: read
      id-token: write
    with:
      game: "your-game"
      build: dotnet publish tools/replay-worker -c Release -o recording/worker
```

| Input | Default | Meaning |
| --- | --- | --- |
| `game` | | The game's slug in Vlitz. |
| `build` | | The command that builds the replay worker to the path that the manifest names. |
| `studio` | | The studio's slug in Vlitz. Necessary when the game's **Builds** page shows no **Connect GitHub**, and when two studios connected the repository. |
| `manifest` | `recording/manifest.json` | With no file there, the jobs are skipped. A skipped run checked nothing. |
| `fixtures` | `recording/fixtures/*.json.gz` | One shell pattern. |
| `dotnet-version` | `10.0.x` | The .NET SDK that builds the worker. |
| `suite-version` | the version this release was tested with | `Vlitz.Recording.Conformance` on nuget.org. A manifest on contract 0.4 needs 0.6.37 or later. |
| `portal` | `https://portal.vlitz.co` | The Vlitz Portal. |

**What it can reach.** The checks have read access to the repository and no access to Vlitz. The register job proves which
repository it runs in with GitHub's identity token, and gets a key that lives one hour and reaches one game. A pull
request registers nothing. No repository secret is necessary.

## Versions

`v1` moves forward with compatible changes. Pin a commit when you want none of them.

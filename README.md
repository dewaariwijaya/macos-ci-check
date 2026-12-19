# macos-ci-check

Free macOS CI on GitHub Actions: a standard `macos-latest` runner with
Xcode and the iOS Simulator preinstalled. In a public repository, standard
GitHub-hosted runners are free and unlimited.

## What it does

The `macOS check` workflow (`.github/workflows/macos-check.yml`) runs on
demand from the Actions tab and prints:

- macOS version, CPU, and RAM of the runner
- Xcode and Swift versions
- Available iOS Simulator devices

## Building real code

Uncomment one block at the bottom of the workflow file:

- Swift package: `swift test`
- iOS app: `xcodebuild test` against an iOS Simulator destination with
  `CODE_SIGNING_ALLOWED=NO` (Simulator builds need no Apple account)

## Notes

- No interactive desktop: commands and logs only, fresh machine per run.
- Private repositories are billed for macOS minutes; larger runner labels
  (`macos-latest-large`, `-xlarge`) are billed even in public repositories.

## License

MIT

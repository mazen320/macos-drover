# Changelog

## direct-mode-macos-fix (based on upstream v0.1.13)

- Add camera and microphone usage descriptions to the launcher so macOS does
  not terminate the Discord renderer when a call starts.
- Launch the real Discord runtime (stable, PTB or Canary) with the shim
  instead of Discord's lightweight launcher. Fixes "No Route" in Direct mode.
- Document a manual Krisp workaround for a renderer crash at startup.

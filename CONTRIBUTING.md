# Contributing

Thanks for helping. This fork focuses on keeping Direct mode voice calls
working with Discord on macOS. Bug reports, fixes and test results on other
Macs and Discord versions are all welcome.

## Reporting a bug

Open an issue and include:

- Mac model and chip (for example, M1 or Intel)
- macOS version
- Discord channel and version (stable, PTB or Canary, for example 0.0.425)
- Drover mode (Direct, HTTP or SOCKS5)
- What happened, and what you expected
- Whether the Krisp workaround in [DIRECT-MODE-FIX.md](DIRECT-MODE-FIX.md)
  was applied

Short log excerpts are fine. Remove usernames, tokens, server or channel IDs,
IP addresses and anything else personal before pasting.

**Never attach** Discord binaries, full raw logs, account data or credentials.

"It works on my setup" reports are useful too. Add your versions to an issue
so the tested list can grow.

## Pull requests

1. Fork the repo and branch from `direct-mode-macos-fix`.
2. Keep changes small and focused on one problem.
3. Build and run the checks on a Mac:

   ```sh
   bash Scripts/build-app.sh
   ```

   This builds the app and runs `Scripts/test-shim.sh` and
   `Scripts/test-discord-launch.sh`.
4. For anything that touches launching, injection or networking, test a
   **live voice call** in Direct mode. The Discord log should show
   `RTC_CONNECTING => CONNECTED`.
5. In the PR description, say what you changed, why, and the Mac, macOS and
   Discord versions you tested on.

If you change behavior, update [DIRECT-MODE-FIX.md](DIRECT-MODE-FIX.md) and
[CHANGELOG.md](CHANGELOG.md).

## Upstream

This is a fork of
[hosxam/discord-drover-macos](https://github.com/hosxam/discord-drover-macos).
Fixes that aren't specific to this fork are best sent upstream as well.

## License

The upstream project has not published a license yet, so this fork does not
have one either. Until it does, contributions are accepted on the
understanding that they may be relicensed to match whatever license upstream
adopts.

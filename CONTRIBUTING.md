# Contributing

Thanks for helping. These rules apply to every project under this account.

## Report a bug

Use the bug form in the repo. Include the version, your device and Android version, ROM or kernel if not stock, the root manager and its version (for modules), steps to reproduce, expected and actual behavior, and a log. Reports without these are hard to act on.

**Capture a log.** Right after the problem happens, run `adb logcat -d > log.txt` on a computer connected to the phone, or use the app's or module's own log export if it has one. Attach the file to the issue instead of linking to another site. Reports that only contain guesses and no original log may be closed.

## Suggest a feature

Use the feature form. Describe the problem first, then the solution you have in mind.

## Send a change

1. Open an issue first for anything bigger than a small fix.
2. Fork, branch from `main`, keep the change focused.
3. Use Conventional Commit messages (`feat:`, `fix:`, `docs:`, `chore:`).
4. Add an entry under `[Unreleased]` in `CHANGELOG.md`.
5. Test on a real device and say which device and Android version in the PR.
6. Do not commit keys, tokens or personal data.

## Code of conduct

Be respectful and constructive. Harassment is not tolerated.

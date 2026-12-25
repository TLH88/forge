# The Forge: release packages

This branch holds only the packages that Kodi and Forge Helper download. The code and history live on `main`.

- `repo/` is the Kodi add-on repository (`repository.forge` 1.0.2 and later reads it from here).
- Each add-on folder keeps the current release and the one before it (for Roll back), plus a small update
  (`*.patch.zip`) that holds only the files changed since the release before. Forge Helper uses the small update
  when it can and falls back to the full package.
- The branch is replaced with each release rather than added to, so it never grows.

## Breaking changes


* `electron-forge start` previously always returned `0` regardless of the exit code of Electron. In 3.0, Forge passes through the Electron exit code.

* The maker API changed to be an `Object` of parameters instead of positional parameters. Third party maker modules are affected.

* Artifacts produced by `electron-forge make` now contain the app version in the artifacts' filenames.
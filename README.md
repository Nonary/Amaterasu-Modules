# Amaterasu core modules

For the application and its source, visit [Amaterasu](https://github.com/Nonary/Amaterasu).
This repository serves the built-in updater. Select **Stable** or **Pre-Release** in Amaterasu.
The updater checks a signed catalog, module signatures and file hashes.

[Core module releases](../../actions/workflows/module-releases.yml) checks main daily.
Only changed files get new versions. The **verify** action rebuilds on fresh runners
and compares every file against the current Pre-Release without publishing.

To promote a tested [Pre-Release](../../releases/tag/modules-pre-release), copy its numeric
Pre-Release ID. Run the workflow on main, choose **stable**, then enter that ID.
The publisher verifies the current Pre-Release and copies the tested bytes to
[Stable](../../releases/tag/modules-stable). A different ID stops the promotion.

See the [shared publishing guide](https://github.com/Nonary/Streaming-SDK/blob/main/modules/release/README.md).

# Third-Party Components

This repository is licensed under the Apache License 2.0 (see [LICENSE](LICENSE)). It includes or derives from the third-party components below, each under its own license.

## Xiaomi-GUI-0 (`xiaomi-gui-0/`)

| Component | Path | Upstream | License |
|---|---|---|---|
| AndroidWorld | `android_world_eval/` | [google-research/android_world](https://github.com/google-research/android_world) | Apache-2.0 — see `android_world_eval/LICENSE` |
| AndroidEnv (Accessibility Forwarder, MiniWoB app) | `android_world_eval/android_world/google/`, `android_world_eval/apps/` | [google-deepmind/android_env](https://github.com/google-deepmind/android_env) | Apache-2.0 — DeepMind copyright headers on the files that carry them |
| MiniWoB++ HTML assets | `android_world_eval/apps/java/com/google/androidenv/miniwob/app/assets/html/` | [Farama-Foundation/MiniWoB-plusplus](https://github.com/Farama-Foundation/MiniWoB-plusplus) | MIT — see `android_world_eval/apps/java/com/google/androidenv/miniwob/app/assets/html/LICENSE` |
| scrcpy server | `guiness/vendor/scrcpy/scrcpy-server.jar` | [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | Apache-2.0 |
| uiautomator2 on-device agent | `guiness/tools/u2_init/u2.jar` | [openatx/uiautomator2](https://github.com/openatx/uiautomator2) | Apache-2.0 |

Notes:

- `scrcpy-server.jar`: the version is recorded as 3.3.4 in `guiness/.gitignore`; the jar's embedded build revision is `06fd3b47860374350ef2bd8b62dc8dfac5c28720`.
- `u2.jar` bundles third-party libraries (for example JUnit); their license texts are inside the jar.

## Not redistributed

- **Android platform-tools (`adb`)**: downloaded by `guiness/build.sh` from `dl.google.com` at build time; not committed.
- **Python dependencies** (PySide6, uiautomator2, PyAV, and others): installed from PyPI; see `guiness/requirements.txt` and `android_world_eval/requirements.txt`.

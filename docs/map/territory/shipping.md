# shipping

## What it is
Publishing the package to pub.dev: the package metadata and version, what the published archive includes, the release notes, and the CocoaPods spec the macOS build reads.

## Governing decisions
**None.**

## Design model
From the source:
- `pubspec.yaml` holds the published version (4.1.0) and the constraints consumers resolve against: `sdk >=3.0.0 <4.0.0`, `flutter >=3.0.0`, `plugin_platform_interface ^2.0.2`, dev `flutter_lints: ^6.0.0`. No root lockfile is committed.
- `.pubignore` *replaces* `.gitignore` for publishing, so it repeats build excludes and adds repo/agent metadata (`docs/`, `CLAUDE.md`) — this map is never published (commits 4de85b5, 386484a).
- `CHANGELOG.md` is the release record; each version lists user-visible changes by platform.
- `macos/flutter_alone.podspec` — `version` and `homepage` mirror `pubspec.yaml` by hand; `source_files = 'Classes/**/*'`, platform `osx 10.11`; the privacy manifest's resource bundle is commented out.
- Windows sources must stay ASCII-only: consumer MSVC builds on non-UTF-8 code pages (CP949) fail with C4819 promoted by `/WX` (CHANGELOG 4.0.3).
- Publishing is a tag push. `.github/workflows/publish.yml` runs dart-lang's reusable publish workflow (`dart-lang/setup-dart/.github/workflows/publish.yml@v1`) on a `v<version>` tag, in the `pub.dev` GitHub environment, whose required reviewer is the maintainer; pub.dev's admin page holds the matching tag pattern `v{{version}}` and requires that environment. pub.dev accepts an Actions publish only from a tag push (dart.dev, *Automated publishing*, read 2026-12-10). Before a release, run `pub-ready`; its hand-over is the tag push alone, since nobody runs `pub publish` by hand. The environment is the guard: any session with push access, Claude's included, can push a tag (maintainer, 2026-12-10).

## Code
- `pubspec.yaml`, `.pubignore`, `CHANGELOG.md`, `LICENSE`, `README.md`, `GUIDE.md`
- `macos/flutter_alone.podspec`, `macos/Resources/PrivacyInfo.xcprivacy`
- `.github/workflows/publish.yml`

## Reference behaviour
**None.**

## Cross-cutting invariants
**None.**

## Blast radius
- [dart-api](dart-api.md), [configuration](configuration.md) — published API; a change here is a version decision.
- [plugin-registration](plugin-registration.md) — sources listed in CMake/podspec are what consumers compile.
- [ci](ci.md) — CI pins its own Flutter version; the `environment` floor here is not what CI tests.

## Known holes / open
- Nothing keeps the podspec's `version` in step with `pubspec.yaml`; it had drifted to 3.2.4 and a stale homepage until 2026-10-24 (not intentional — maintainer, 2026-10-24).
- Windows ASCII-only rule is enforced by nothing but review.
- Whether pub.dev rejects a tag whose version differs from `pubspec.yaml` is not stated in the docs; the reusable workflow publishes the pubspec version (dart.dev, read 2026-12-10).

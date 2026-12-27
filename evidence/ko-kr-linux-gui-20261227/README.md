# Korean store localization — Linux GUI verification (2026-12-27)

The actual `rustyfiles` binary was built and run on Debian 13 x86_64, Rust 1.101.0, an authenticated Xvfb 1600×1000 display with XTEST input and Mesa llvmpipe (software Vulkan). These are captures of the running program, cropped only to its window. No physical GPU or Windows-specific behavior is claimed. The settings and download fixtures were isolated; no real user settings or installed add-ons were changed.

## Exact inputs

- Upstream base `dcadf7af11daf74f89d0120882071ca6da0ab0bb`.
- #6712 `b0ab843c1122e55db85e75f70f8f3877a34870f0` (Turkish source correction, single template).
- #6713 `49cfd6d7f9b24ff40ea3b8081671fc93cace10e0` (17 hand-written descriptions).
- #6715 `e7a214e23309af0659299ac53bcd33abf8669eae` (18 source-side diagnostics).
- The integration checkout combines these three changes and imports the Korean fragments from #6710 and #6714 into a private test locale; #6711 add-on data is already on the base. 4,467 of the refreshed 4,469 UI entries are present in the test locale. No managed locale file is changed in any PR.

## Results

| Check | Result |
|---|---|
| `cargo build --locked -p rf-app --bin rustyfiles` | PASS |
| Existing settings-source test (previous CI failed on English in Turkish source) | 1/1 PASS |
| `cargo test --locked -p rf-i18n` | 7/7 PASS |
| `themes_market::tests` including new Turkish and English fallback test and catalog hashes | 9/9 PASS |
| `addons::tests` | 30 PASS, 1 existing platform failure, 1 existing ignored network test |
| `addons_page::tests` | 13/13 PASS |
| Full local catalog (1,968 themes) rendered in Korean, hand-written descriptions visible | PASS |
| Theme search returns the two 0 Protan Prism variants; exact author shown with one Korean template | PASS |
| Same generated description in Turkish and English (separate local catalog subset) | PASS |
| Local theme with deliberately wrong SHA-256, click Install | Korean error visible; no install or temporary file remains |
| Local valid theme, click Install / Apply / Remove | File bytes identical; theme palette and isolated settings changed; then folder removed and default palette restored |

55 targeted application tests: 53 passed, one failed, one ignored. The one failure, `addons::tests::a_start_entry_follows_the_add_on_and_leaves_other_shortcuts_alone`, was previously reproduced with the same result on clean upstream `988f388d`. This unchanged test uses Windows-style backslashes, which Linux `std::path::Path` does not interpret as Windows path components. The new tests pass; no test was removed or disabled.

## Previous CI and follow-up

The previous #6712 CI failed the Settings source-text test on the English literal. The new Turkish key `{author} tarafından yapılan Zed teması` and matching English pair solve that failure; its Korean import key is now `d5b62b44`. The English and Turkish source lookup test, settings-text check and Korean GUI all passed locally. Earlier Windows x64/ARM64 builds and Linux jobs succeeded. Earlier `cargo deny` jobs flagged RUSTSEC-2026-0724 in base `zbus` 5.19.0 and 6.6.0. The new upstream base updates 6.6.0 to 6.9.0; 5.19.0 remains in upstream's lockfile. These PRs do not alter dependencies or suppress the advisory. The GitHub CI reruns for the current three heads are separate from this local verification.

## Screenshots

- `curated-ko.png` — hand-written descriptions; full list count 1968.
- `zed-ko.png`, `zed-tr.png`, `zed-en.png` — same generated description in three languages.
- `checksum-ko.png` — visible localized checksum rejection.
- `applied-ko.png`, `removed-ko.png` — valid theme applied and removed from isolated config.

The screenshots are kept in this evidence-only branch of the contributor fork, not in any of the three PR file changes. The review timing remains after 1.3.5 as discussed by the maintainer.

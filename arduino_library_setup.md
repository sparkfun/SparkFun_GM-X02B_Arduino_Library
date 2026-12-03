# Arduino Library Setup - State

Written by the `/sparkfun:arduino-library-setup` skill. It records the answers and results of each run, so a re-run only asks about what changed. Safe to commit (it is not part of the Doxygen `INPUT`), or delete once the library is set up.

Based on: SparkFun_Arduino_Library_HowTo `33f5720`, doxygen-awesome-css `v2.4.2`

## Identity

- Repository (OWNER_REPO): sparkfun/SparkFun_GM-X02B_Arduino_Library
- Local path / branch: ~/Documents/Arduino/libraries/SparkFun_GM-X02B_Arduino_Library / library-setup (from main)
- Library name (library.properties name=, fixed by the Library Manager index): SparkFun Qwiic Gas Sensor GM-X02B
- Docs name (Doxygen PROJECT_NAME, header.html og/twitter title): SparkFun GM-X02B Arduino Library
- One-line description (SENTENCE / PROJECT_BRIEF / GitHub About): An Arduino library for the SparkFun Qwiic MEMS gas sensor breakouts built on the Winsen GM-x02B sensor family
- Paragraph: library.properties paragraph= (unchanged)
- Products:
    - SparkFun Nitrogen Dioxide Gas Sensor - GM-102B (Qwiic) - SEN-32064 - https://www.sparkfun.com/sparkfun-nitrogen-dioxide-gas-sensor-gm-102b-qwiic.html
    - SparkFun Ethanol & Smoke Gas Sensor - GM-202B (Qwiic) - SEN-32065 - https://www.sparkfun.com/sparkfun-ethanol-smoke-gas-sensor-gm-202b-qwiic.html
    - SparkFun Alcohol/Ethanol Gas Sensor - GM-302B (Qwiic) - SEN-32066 - https://www.sparkfun.com/sparkfun-alcohol-ethanol-gas-sensor-gm-302b-qwiic.html
    - SparkFun Combustible Gas Sensor - GM-402B (Qwiic) - SEN-32067 - https://www.sparkfun.com/sparkfun-combustible-gas-sensor-gm-402b-qwiic.html
    - SparkFun VOC Gas Sensor - GM-502B (Qwiic) - SEN-32068 - https://www.sparkfun.com/sparkfun-voc-gas-sensor-gm-502b-qwiic.html
    - SparkFun Bad Breath Gas Sensor - GM-512B (Qwiic) - SEN-32069 - https://www.sparkfun.com/sparkfun-bad-breath-gas-sensor-gm-512b-qwiic.html
    - SparkFun Hydrogen Sulfide Gas Sensor - GM-602B (Qwiic) - SEN-31734 - https://www.sparkfun.com/sparkfun-hydrogen-sulfide-gas-sensor-gm-602b-qwiic.html
    - SparkFun Carbon Monoxide Gas Sensor - GM-702B (Qwiic) - SEN-32070 - https://www.sparkfun.com/sparkfun-carbon-monoxide-gas-sensor-gm-702b-qwiic.html
    - SparkFun Ammonia Gas Sensor - GM-802B (Qwiic) - SEN-32071 - https://www.sparkfun.com/sparkfun-ammonia-gas-sensor-gm-802b-qwiic.html
- Docs URL (DOCS_URL): https://docs.sparkfun.com/SparkFun_GM-X02B_Arduino_Library/
- Copyright year (YEAR): 2026
- Main header / class: SparkFun_GMX02B.h / SfeGMX02BArd (+ per-part SfeGM102BArd ... SfeGM802BArd)
- Vendored / third-party folders (left alone): none

## Status

| Area | Before | After | Notes |
|---|---|---|---|
| repo | ~ | ~ | Working branch `library-setup` from main. No `develop` (by choice); local `development` is stale (deleted on origin) |
| license | ~ | ✓ | LICENSE.md replaced with plain MIT (was SparkFun dual CC BY-SA hardware + MIT code; GitHub detected NOASSERTION); SPDX line added to the 5 examples |
| skeleton | ~ | ✓ | maintainer URL, `includes=` added. arduino-lint (update): 0 errors; LS004/LP015 expected, LP010/LS008 accepted (name is indexed) |
| readme | ~ | ✓ | Leftover template comment removed (splash first); Products table filled |
| banner | ~ | ✓ | 1200 x 600 accepted by user (spec 1280 x 640) |
| doxygen | ✗ | ✓ | Theme submodule added at v2.4.2 (was in .gitmodules but never committed - live docs unstyled); EXCLUDE added; brief/header updated; kGMParts documented |
| workflows | ~ | ✓ | build-deploy: checkout@v4, `git describe --tags --always`. Compile workflow kept as test-compile-sketch.yml |
| github | ~ | ✓ | About description = sentence; topics + environmental, dev-board. Social preview ✓ |

Legend: ✓ done · ~ differs · ✗ missing · ? unknown · – skipped

## Check Report

Run 2026-12-03, after fixes:
- repo: ✓ name · ~ no develop (user choice) · ✓ default main
- license: ✓ LICENSE.md MIT (plain, GitHub-detectable) · ✓ README section · ✓ SPDX 8/8
- skeleton: ✓ library.properties keys/url/author/maintainer/includes/depends/category · ✓ keywords.txt · ✓ 5 examples · ✓ arduino-lint 0 errors
- readme: ✓ splash first · ✓ title/sentence · ✓ badges · ✓ description · ✓ contents · ✓ documentation · ✓ products (9) · ✓ license · ✓ no leftover template text
- banner: ✓ customized · ✓ 1200 x 600 (accepted) · ✓ README uses it
- doxygen: ✓ config · ✓ submodule v2.4.2 · ✓ header/css/logo · ✓ docs/html ignored · ✓ 0 undocumented · ✓ local build (0 warnings; MARKDOWN_ID_STYLE = GITHUB, doxygen-action v1.12)
- workflows: ✓ build-deploy · ✓ trigger push main + manual · ✓ compile (test-compile-sketch.yml) · ✓ add-issue
- github: ✓ Pages Actions + HTTPS · ✓ description · ✓ website · ✓ topics · ✓ public · ✓ release v1.0.0 · ✓ social preview (user)

## Decisions

- Branch → library-setup from main (no develop branch)
- Docs PROJECT_NAME → "SparkFun GM-X02B Arduino Library"
- Use sentence= for PROJECT_BRIEF, header.html, GitHub About → yes
- Product SKUs/URLs → taken from sparkfun.com product pages (store names used in the Products table)
- Banner 1200 x 600 → leave, manual item
- Compile workflow name → keep test-compile-sketch.yml
- Extra topics → environmental, dev-board
- GitHub About description + topics → applied 2026-12-03
- GM-202B / GM-302B gas names → use the store names (Ethanol & smoke / Alcohol/ethanol) in README, library.properties, examples and source comments
- Social preview → uploaded by user
- Banner 1200 x 600 → fine as is
- License → MIT (default); replaced the SparkFun dual hardware/code LICENSE.md with plain MIT, copyright 2026
- README in-page anchor → MARKDOWN_ID_STYLE = GITHUB, doxygen-action bumped v1.9.5 → v1.12 (needs doxygen ≥ 1.10)

## Manual Checklist

- [x] Banner size - 1200 x 600 accepted by user
- [x] Upload the banner as the social preview (done by user 2026-12-03)
- [x] Merged into main and pushed 2026-12-03; docs redeployed with the theme
- [x] Deleted stale local `development` and merged `library-setup` branches; pruned origin/development (2026-12-03)

## Open Items


## Run Log

- 2026-12-03 - fix - all areas - 1 ✗ and 17 ~ fixed or recorded; docs build, 5/5 examples compile (arduino:avr:mega), arduino-lint 0 errors

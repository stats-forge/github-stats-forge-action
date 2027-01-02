# Changelog

## 0.22.1

### 🔨 Build

- Render with [`@stats-forge/github-stats-forge-core@0.22.1`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.22.1) ([#236](https://github.com/stats-forge/github-stats-forge-action/pull/236) by [@marcalexiei](https://github.com/marcalexiei))

## 0.22.0

### 💥 Breaking changes

- Render with [`@stats-forge/github-stats-forge-core@0.22.0`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.22.0) ([#230](https://github.com/stats-forge/github-stats-forge-action/pull/230) by [@marcalexiei](https://github.com/marcalexiei))

  - Follow core's minor version, so 0.21.0 is skipped.

### ✨ Features

- Add the `include-private` input, counting private repositories on the stats, top-langs, org-activity and org-calendar cards; core 0.22.0 counts only public ones otherwise ([#231](https://github.com/stats-forge/github-stats-forge-action/pull/231) by [@marcalexiei](https://github.com/marcalexiei))

## 0.20.0

### ✨ Features

- Render with [`@stats-forge/github-stats-forge-core@0.20.0`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.20.0) ([#203](https://github.com/stats-forge/github-stats-forge-action/pull/203) by [@marcalexiei](https://github.com/marcalexiei))

## 0.19.0

### ✨ Features

- Render with [`@stats-forge/github-stats-forge-core@0.19.0`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.19.0) ([#197](https://github.com/stats-forge/github-stats-forge-action/pull/197) by [@marcalexiei](https://github.com/marcalexiei))

## 0.18.0

### ✨ Features

- Render with [`@stats-forge/github-stats-forge-core@0.18.0`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.18.0) ([#184](https://github.com/stats-forge/github-stats-forge-action/pull/184) by [@marcalexiei](https://github.com/marcalexiei))

- Add the `wakatime-hosts` input, listing the WakaTime hosts the wakatime card's `wakatime_host` may name; core 0.18.0 fetches from `wakatime.com` alone otherwise. ([#185](https://github.com/stats-forge/github-stats-forge-action/pull/185) by [@marcalexiei](https://github.com/marcalexiei))

## 0.17.0

### ✨ Features

- Render with [`@stats-forge/github-stats-forge-core@0.17.0`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.17.0) ([#179](https://github.com/stats-forge/github-stats-forge-action/pull/179) by [@marcalexiei](https://github.com/marcalexiei))

  - Draw the organization card for large organizations, which GitHub timed out on.
  - Count up to 1000 repositories on the top languages card, the most recently pushed first.
  - Show a language's real bytes on the top languages card with `value_format=bytes`, not its weighted size.
  - Draw the donut's ring when one language rounds to 100%.
  - Treat `card_width=300` on the top languages card as asked for, like any other width.

## 0.16.0

### ✨ Features

- Render with [`@stats-forge/github-stats-forge-core@0.16.0`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.16.0) ([#170](https://github.com/stats-forge/github-stats-forge-action/pull/170) by [@marcalexiei](https://github.com/marcalexiei))

  - Follow core's major and minor version from this release on, so action 0.16.x renders with core 0.16.x; 0.15.0 is skipped.
  - Lay the stats card's rows out in two columns with `layout=columns`.
  - Pick the WakaTime card's window with `range`, from the last 7 days to all time.

- Draw cards from a GitHub Enterprise Server's API when the action runs on one, instead of always from github.com. ([#171](https://github.com/stats-forge/github-stats-forge-action/pull/171) by [@marcalexiei](https://github.com/marcalexiei))

## 0.14.0

### ✨ Features

- Render with [`@stats-forge/github-stats-forge-core@0.15.0`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.15.0) ([#163](https://github.com/stats-forge/github-stats-forge-action/pull/163) by [@marcalexiei](https://github.com/marcalexiei))

  - Accept the standard locale codes `ko`, `zh-cn`, `ne` and `sv`, plus `zh` and `uk`; `kr`, `cn`, `np` and `se` still work.
  - Write a figure's decimals with the locale's separator, as `1,2k` for `locale=de`.
  - Translate the percentile ring's `Top`, and title a rank-only stats card with its rank in every locale.
  - Update the language colors from GitHub's linguist.

## 0.13.4

### 🐛 Fixes

- Render with [`@stats-forge/github-stats-forge-core@0.14.0`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.14.0) ([#159](https://github.com/stats-forge/github-stats-forge-action/pull/159) by [@marcalexiei](https://github.com/marcalexiei))

  - Draw the organization card when the token may not read its members, rather than reporting the organization not found.

- Report the whole error when a card fails, including the line that says what to fix, and word the token and rate-limit hints for the action's `token` input instead of a server's `PAT_*` variables. ([#154](https://github.com/stats-forge/github-stats-forge-action/pull/154) by [@marcalexiei](https://github.com/marcalexiei))

- Bundle `undici` 6.29.1, which fixes [GHSA-2m5v-pch6-74hx](https://github.com/advisories/GHSA-2m5v-pch6-74hx), [GHSA-xjj6-f33q-929c](https://github.com/advisories/GHSA-xjj6-f33q-929c), [GHSA-qrxm-fqhp-jwvm](https://github.com/advisories/GHSA-qrxm-fqhp-jwvm), [GHSA-4qv8-2p9j-2685](https://github.com/advisories/GHSA-4qv8-2p9j-2685) and [GHSA-9fm3-97px-rjf6](https://github.com/advisories/GHSA-9fm3-97px-rjf6). ([#160](https://github.com/stats-forge/github-stats-forge-action/pull/160) by [@marcalexiei](https://github.com/marcalexiei))

## 0.13.3

### 🐛 Fixes

- Render with [`@stats-forge/github-stats-forge-core@0.13.3`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.13.3) ([#151](https://github.com/stats-forge/github-stats-forge-action/pull/151) by [@marcalexiei](https://github.com/marcalexiei))

  - Accept GitHub logins with a leading, trailing or doubled hyphen, as older accounts have.
  - Write each top-languages slice's share as the valid `data-size` attribute rather than `size`.

## 0.13.2

### 🐛 Fixes

- Render with [`@stats-forge/github-stats-forge-core@0.13.2`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.13.2) ([#148](https://github.com/stats-forge/github-stats-forge-action/pull/148) by [@marcalexiei](https://github.com/marcalexiei))

  - Keep the stats card's rank ring and the bars' glowing tips sharp in Safari on retina screens, over a fainter glow.

## 0.13.1

### 🐛 Fixes

- Render with [`@stats-forge/github-stats-forge-core@0.13.1`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.13.1) ([#145](https://github.com/stats-forge/github-stats-forge-action/pull/145) by [@marcalexiei](https://github.com/marcalexiei))

  - Draw card titles, the stats rank letter and the org-calendar and WakaTime totals in one solid color, so Safari no longer blurs them on retina screens.
  - Calm the cards: a fainter corner glow and title band, and a tighter glow on the rank ring and bar tips.

## 0.13.0

### ✨ Features

- Render with [`@stats-forge/github-stats-forge-core@0.13.0`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.13.0) ([#141](https://github.com/stats-forge/github-stats-forge-action/pull/141) by [@marcalexiei](https://github.com/marcalexiei))

  - Give every card the forge look: a heat-gradient title and trail, a corner glow and a 14px radius.
  - Take one theme, or a `light,dark` pair that follows the viewer's color scheme, as the only color option; the color options and `theme_light`/`theme_dark` are gone.
  - Replace the themes with `ember`, `cobalt`, `verdigris`, `magma` and `brass`, each `_light` and `_dark`, plus `transparent`, `github_light`, `github_dark`, `github_dark_dimmed` and seven quiet palettes (`default` is now `classic`). The default is `ember_light,ember_dark`.
  - Draw the organization activity card's pull requests and issues as one row each, over a bar comparing what was done with what was opened.
  - Lead the WakaTime card with the range's total time and daily average.

- Add the `org-calendar` card, an organization's weeks as a row of heat; `org` defaults to the repository owner ([#142](https://github.com/stats-forge/github-stats-forge-action/pull/142) by [@marcalexiei](https://github.com/marcalexiei))

## 0.12.0

### ✨ Features

- Render with [`@stats-forge/github-stats-forge-core@0.12.0`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.12.0) ([#135](https://github.com/stats-forge/github-stats-forge-action/pull/135) by [@marcalexiei](https://github.com/marcalexiei))

  - Accept `1`/`0` and `on`/`off` for boolean options, beside `true`/`false`.
  - Refuse a gradient in any color but the background as an invalid option, rather than failing the whole request.
  - Update the emoji map.

## 0.11.1

### 🐛 Fixes

- Render with [`@stats-forge/github-stats-forge-core@0.11.1`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.11.1) ([#131](https://github.com/stats-forge/github-stats-forge-action/pull/131) by [@marcalexiei](https://github.com/marcalexiei))

  - Draw every row, bar and rank ring where CSS animations do not run.
  - Follow the background for a progress bar's empty track, so a dark card no longer gets a light one.

## 0.11.0

### ✨ Features

- Render with [`@stats-forge/github-stats-forge-core@0.11.0`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.11.0) ([#116](https://github.com/stats-forge/github-stats-forge-action/pull/116) by [@marcalexiei](https://github.com/marcalexiei))

  - Add `notebooks=code` to the top-languages card, counting notebooks' code cells as their kernel's language.

## 0.10.0

### ✨ Features

- Render with [`@stats-forge/github-stats-forge-core@0.10.0`](https://github.com/stats-forge/github-stats-forge/releases/tag/%40stats-forge/github-stats-forge-core%400.10.0) ([#112](https://github.com/stats-forge/github-stats-forge-action/pull/112) by [@marcalexiei](https://github.com/marcalexiei))

  - Draw a repository's topics on the pin card with `show=topics`.
  - Fold the languages `langs_count` cuts into an Other row on the top-languages card.
  - Shrink a card title too long for its card instead of cropping it.
  - Widen the compact top-languages card, its pie and vertical donut, and the compact WakaTime card to fit their longest label.
  - Fail an expired or revoked token as a token to replace, not a rate limit to wait out.
  - Count 0 for a search GitHub will not run for the user, instead of failing the stats card.

## 0.9.0

### ✨ Features

- Render with `@stats-forge/github-stats-forge-core@0.9.0`, which makes card options stricter and more consistent ([#105](https://github.com/stats-forge/github-stats-forge-action/pull/105) by [@marcalexiei](https://github.com/marcalexiei))

  - A malformed or unknown option value now fails the step instead of being ignored.
  - Renamed options: `custom_title` → `title`, `role` → `affiliation`, `api_domain` → `wakatime_host`, `contribs_include_own_repos` → `include_own_repos`, `stats_format` and `display_format` → `value_format` (`percentages` → `percent`), and the top-languages and WakaTime cards' `hide` → `hide_langs`.
  - Renamed stats: `contribs` → `contributed_to`, `all_time_contribs` → `contributed_to_all_time`, `prs_authored` → `prs_opened`, `issues_authored` → `issues_opened`, and org-activity's `discussions` → `discussions_started`.
  - The stats card's `repo` and `owner` become one `scope` list of `owner/name` and `owner/*` entries.
  - Removed `browser_rendering`, `line_height` and `text_bold`.

## 0.8.5

### 👷 CI

- Release commits are now signed by GitHub, so each `vX.Y.Z` tag points at a verified commit. Nothing changes for the action itself. ([#99](https://github.com/stats-forge/github-stats-forge-action/pull/99) by [@marcalexiei](https://github.com/marcalexiei))

## 0.8.4

### 🐛 Fixes

- Render with `@stats-forge/github-stats-forge-core@0.8.5` ([#95](https://github.com/stats-forge/github-stats-forge-action/pull/95) by [@marcalexiei](https://github.com/marcalexiei))

  - Keep the top-languages donut inside the card, centred on its list.
  - Stop the repo card's `show` stats running into their values.

## 0.8.3

### 🐛 Fixes

- Render with `@stats-forge/github-stats-forge-core@0.8.3`. A language spelled with different casing than linguist uses now gets its brand color instead of the default gray, and language colors are regenerated from upstream linguist. The repository pin card now fades in like the other cards, and `disable_animations` turns the animation off on the pin and gist cards too. ([#84](https://github.com/stats-forge/github-stats-forge-action/pull/84) by [@marcalexiei](https://github.com/marcalexiei))

## 0.8.2

### 🐛 Fixes

- Render with `@stats-forge/github-stats-forge-core@0.8.1`. The stats card's rank ring and the wakatime compact bar are centred properly, and a transport failure is retried with the same token after a backoff instead of failing the card at once. ([#77](https://github.com/stats-forge/github-stats-forge-action/pull/77) by [@marcalexiei](https://github.com/marcalexiei))

## 0.8.1

### 📝 Docs

- Pin `actions/checkout` in the usage example ([#71](https://github.com/stats-forge/github-stats-forge-action/pull/71) by [@marcalexiei](https://github.com/marcalexiei))

## 0.8.0

### ✨ Features

- Render with `@stats-forge/github-stats-forge-core@0.8.0`. Cards no longer carry a bottom padding that grew with `line_height` — the space under the last row is a fixed 18px, so regenerated cards come out slightly shorter — and the all-time contributions walk now recovers from gateway timeouts, `RESOURCE_LIMITS_EXCEEDED` and empty responses instead of failing the card. ([#66](https://github.com/stats-forge/github-stats-forge-action/pull/66) by [@marcalexiei](https://github.com/marcalexiei))

## 0.7.1

### 👷 CI

- Release automation moved from release-please to Changesets. Nothing changes for the action itself. ([#59](https://github.com/stats-forge/github-stats-forge-action/pull/59) by [@marcalexiei](https://github.com/marcalexiei))

## [0.7.0](https://github.com/stats-forge/github-stats-forge-action/compare/v0.6.2...v0.7.0) (2026-09-14)

### ⚠ BREAKING CHANGES

- `path` is required. Steps that relied on the default have to name their output file.

### Features

- make the `path` input required ([#51](https://github.com/stats-forge/github-stats-forge-action/issues/51)) ([26ffe1f](https://github.com/stats-forge/github-stats-forge-action/commit/26ffe1f972b2e8c9961bad10d681771b880898bf))

## [0.6.2](https://github.com/stats-forge/github-stats-forge-action/compare/v0.6.1...v0.6.2) (2026-09-13)

### Bug Fixes

- report the default `path` output with forward slashes on Windows ([#45](https://github.com/stats-forge/github-stats-forge-action/issues/45)) ([51df532](https://github.com/stats-forge/github-stats-forge-action/commit/51df53254a03f6a4f110e9aac894560033c2005d))

## [0.6.1](https://github.com/stats-forge/github-stats-forge-action/compare/v0.6.0...v0.6.1) (2026-09-13)

### Bug Fixes

- update `@stats-forge/github-stats-forge-core` to 0.7.1 ([#41](https://github.com/stats-forge/github-stats-forge-action/issues/41)) ([53421b4](https://github.com/stats-forge/github-stats-forge-action/commit/53421b47961be73861c25bfd85f9576cfe261df1))

## [0.6.0](https://github.com/stats-forge/github-stats-forge-action/compare/v0.5.0...v0.6.0) (2026-09-13)

### Features

- update `@stats-forge/github-stats-forge-core` to 0.7 ([#20](https://github.com/stats-forge/github-stats-forge-action/issues/20)) ([ad93114](https://github.com/stats-forge/github-stats-forge-action/commit/ad93114b34563b94b2083d9ce952ac82276c2096))

### Bug Fixes

- classify card errors by code, not by `retryable` ([#21](https://github.com/stats-forge/github-stats-forge-action/issues/21)) ([3b72642](https://github.com/stats-forge/github-stats-forge-action/commit/3b72642552221fffbf1d0a1e1289ac8b82664e68))
- default the `token` input to `github.token` ([#23](https://github.com/stats-forge/github-stats-forge-action/issues/23)) ([8e60bcc](https://github.com/stats-forge/github-stats-forge-action/commit/8e60bccf4261aad9dfc1aebcbb0a40829d22492a))
- log the repository-owner default instead of warning about it ([#26](https://github.com/stats-forge/github-stats-forge-action/issues/26)) ([310e190](https://github.com/stats-forge/github-stats-forge-action/commit/310e190d3296e13c7fbd30f335995e44a68f3e71))
- read each card's account option off the identities core declares ([#24](https://github.com/stats-forge/github-stats-forge-action/issues/24)) ([b920a9f](https://github.com/stats-forge/github-stats-forge-action/commit/b920a9f2e6c3d37eb929ea23d9d830bfde728331))
- reject nested option values instead of sending `[object Object]` ([#25](https://github.com/stats-forge/github-stats-forge-action/issues/25)) ([f676e68](https://github.com/stats-forge/github-stats-forge-action/commit/f676e68cb20fbe9cd39a128ce127e06b06fe40d6))

### Documentation

- document the path and token defaults in action.yml ([#31](https://github.com/stats-forge/github-stats-forge-action/issues/31)) ([8aeef81](https://github.com/stats-forge/github-stats-forge-action/commit/8aeef81f064bceec6a093f68937453f8cb030f4b))
- drop the Contributing section from the README ([#29](https://github.com/stats-forge/github-stats-forge-action/issues/29)) ([6d92f7e](https://github.com/stats-forge/github-stats-forge-action/commit/6d92f7e32f80f419c936cf3baddee4ec990ab194))
- note pinning the action to a commit SHA ([#27](https://github.com/stats-forge/github-stats-forge-action/issues/27)) ([d331ab6](https://github.com/stats-forge/github-stats-forge-action/commit/d331ab6523ecfde91b0692f9c16b7ef443842a25))
- simplify CONTRIBUTING ([#30](https://github.com/stats-forge/github-stats-forge-action/issues/30)) ([c7856d5](https://github.com/stats-forge/github-stats-forge-action/commit/c7856d5417cc707f6c645212b35550adbb80c7cf))
- simplify the README prose ([#28](https://github.com/stats-forge/github-stats-forge-action/issues/28)) ([7eac748](https://github.com/stats-forge/github-stats-forge-action/commit/7eac748598a4cbbbe4ab34a170b839c0077ec2a6))

## [0.5.0](https://github.com/stats-forge/github-stats-forge-action/compare/v0.4.0...v0.5.0) (2026-09-11)

### Features

- update `@stats-forge/github-stats-forge-core` to 0.6 ([#15](https://github.com/stats-forge/github-stats-forge-action/issues/15)) ([be917b1](https://github.com/stats-forge/github-stats-forge-action/commit/be917b16221aa73566ca061581c328048ecf981b))

## [0.4.0](https://github.com/stats-forge/github-stats-forge-action/compare/v0.3.0...v0.4.0) (2026-09-08)

### Features

- update `@stats-forge/github-stats-forge-core` to 0.4 ([#12](https://github.com/stats-forge/github-stats-forge-action/issues/12)) ([15ddb76](https://github.com/stats-forge/github-stats-forge-action/commit/15ddb7661ce9c40d26e299f818aa5c2feb11c6e9))

## [0.3.0](https://github.com/stats-forge/github-stats-forge-action/compare/v0.2.0...v0.3.0) (2026-09-06)

### Features

- update `@stats-forge/github-stats-forge-core` to 0.2 ([#10](https://github.com/stats-forge/github-stats-forge-action/issues/10)) ([4f8c30f](https://github.com/stats-forge/github-stats-forge-action/commit/4f8c30f184063ba77782691487a2c1f97ab0d789))

## [0.2.0](https://github.com/stats-forge/github-stats-forge-action/compare/v0.1.1...v0.2.0) (2026-09-05)

### Features

- update `@stats-forge/github-stats-forge-core` to 0.10 ([#7](https://github.com/stats-forge/github-stats-forge-action/issues/7)) ([d299639](https://github.com/stats-forge/github-stats-forge-action/commit/d299639770c5573cd3dea8db9ced19853dbae59d))

### Bug Fixes

- stop blaming the network for a rejected option ([#3](https://github.com/stats-forge/github-stats-forge-action/issues/3)) ([9e30baa](https://github.com/stats-forge/github-stats-forge-action/commit/9e30baa639e37d609b6bcc2b487a0f2aeed03ee3))

## [0.1.1](https://github.com/stats-forge/github-stats-forge-action/compare/v0.1.0...v0.1.1) (2026-09-01)

### Bug Fixes

- **ci:** move the major tag with git, using the release app token ([52f0012](https://github.com/stats-forge/github-stats-forge-action/commit/52f0012aa794bdf3e45b89c83b16e3a0a5fc15b9))

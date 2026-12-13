# Security review log

This fork builds a YouTube IPA with YouMod and optional tweaks injected into it
(`.github/workflows/ipa.yml`). Tweaks run inside the YouTube app with access to
the signed-in Google account, so each one is reviewed before it is trusted, and
the workflow builds only the reviewed commit.

Components marked **(verified)** in `ipa.yml` are listed below with the commit
that was reviewed. Everything else in the workflow is **not verified**: it is
fetched at its latest commit on every build.

## Verified components

| Component | Repository | Pinned commit | Reviewed |
|---|---|---|---|
| YouMod | FireBite/YouMod (fork of Tonwalter888/YouMod) | `1460e3402a1e264b123b9924903063a8819a1089` | 2026-12-13 |
| YouPiP | PoomSmart/YouPiP | `7d4fbb5a12c3726ee4c59f6af48f3f3880e4f48c` | 2026-12-13 |
| ↳ YTVideoOverlay | PoomSmart/YTVideoOverlay | `161f2b634f1632738f817915f6fdd15afbc7ed90` | 2026-12-13 |
| Return-YouTube-Dislikes | PoomSmart/Return-YouTube-Dislikes | `5661e9399f80a44a053a700fde2217677bad35dd` | 2026-12-13 |
| youtube-native-share | jkhsjdhjs/youtube-native-share | `5490699e048ab7627711df20c685990cfde5bdb8` | 2026-12-13 |
| ↳ protobuf (headers only) | protocolbuffers/protobuf | `b8764f0941a6a5d500c48671716f0de81eb1dcaf` (submodule pin of youtube-native-share) | not reviewed, see notes |
| YouGroupSettings (always included) | PoomSmart/YouGroupSettings | `4697fb3e277303e0d611362982d9ddaea0424485` | 2026-12-13 |
| UncappedAVPlayer (always included) | PoomSmart/UncappedAVPlayer | `d3a64ff35cb4af9046ded3f2864d236cbeef9681` | 2026-12-13 |
| YouTubeHeader (build headers, all components) | PoomSmart/YouTubeHeader | `77d67145285067304ac810ff5f2fa0fb66fcb4e5` | 2026-12-13 |
| PSHeader (build headers, all components) | PoomSmart/PSHeader | `e550353cee1bda80884e38b31204133a7048118d` | 2026-12-13 |

The YouMod pin is the `branch` input default in `ipa.yml`. Tweak and header
pins are the `env:` block above `jobs:` in `ipa.yml`; the header pins are
repeated in `build.yml` and must be kept identical.

### YouMod @ 1460e34

- Reviewed all source in `Files/`, the full git history of `main` (including
  the vaguely named commits such as "Bruh"), and all workflows. No malicious
  code, obfuscation, analytics or tracking found.
- Network: YouTube/Google, `sponsor.ajay.app` (SponsorBlock, video ID),
  `translate.googleapis.com` (only text you choose to translate), GitHub links.
- Captures the YouTube OAuth token and youtube.com cookies
  (`Files/Download.x`, `SSOAuthorization` hooks) and attaches them only to
  on-device download requests for YouTube stream URLs. **Re-check this on every
  update**: a small change could send them elsewhere.
- Optional "server" download method sends the video URL to third-party
  servers run by contributors (`waterserver.freeddns.org`,
  `appropriatenet2928.tail6a9ca7.ts.net`). The server-supplied filename is not
  sanitised. **Keep this download method off.**
- `Files/Sideloading.x` reads only the app's own keychain access group (the
  standard sideloading fix); nothing is read out or sent.

### YouPiP @ 7d4fbb5

- Picture-in-picture for YouTube. Files: `Tweak.x`, `Settings.x`,
  `LegacyPiPCompat.x`, `Captions.x` (subtitles drawn over the PiP window, added
  2026-12-13).
- No network access, keychain, cookies/tokens, clipboard, file writes or
  process spawning. Loads only YouTube's own `Module_Framework.framework` from
  the app bundle.
- External code: **YTVideoOverlay** (its `Init.x`/`Init.h`/`Header.h` are
  compiled *into* YouPiP, and it also ships as its own tweak), plus 162
  YouTubeHeader headers and `PSHeader/Misc.h`/`PAC.h`. All reviewed, see below.

### YouGroupSettings @ 4697fb3 (v1.0.11)

- Adds a "Tweaks" group to YouTube's grouped settings screen and lists known
  tweak settings IDs in it (including YouMod's). Single file, `Tweak.x`
  (101 lines), plus a localisation bundle.
- No network access or other sensitive APIs; loads only its own bundle.
- Recent commits are small pull requests by the YouMod developer that only
  add settings IDs to the list.

### YTVideoOverlay @ 161f2b6 (v2.3.12)

- Helper that adds tweak buttons to the player overlay and their settings.
  Files: `Tweak.x` (642 lines), `Init.x`, `Init.h`, `Header.h`.
- `Init.x` (compiled into YouPiP) `dlopen`s only `YTVideoOverlay.dylib` from
  the app's `Frameworks/` folder or the jailbreak tweak folder, and registers the
  tweak's button. `NSSelectorFromString` is used only for the button action
  selector that the registering tweak supplies.
- No network access, keychain, cookies/tokens, clipboard or file writes.
- Pulled whenever YouPiP, YTUHD or YouQuality is on; YTUHD and YouQuality
  themselves are not verified.

### YouTubeHeader @ 77d6714 and PSHeader @ e550353

- Compile-time headers used by YouMod and every tweak. Headers can hide code
  (inline functions, macros, constructors), so both repositories were scanned
  in full.
- YouTubeHeader (513 `.h` files): declarations only (interfaces, properties,
  enums). No functions, constructors, URLs or hooks.
- PSHeader: `PAC.h` has two pointer-signing helpers for arm64e; `Misc.h` has
  path and string-compare macros; `CameraMacros.h` `dlopen`s system camera
  frameworks (unused here); `PS.h` holds donate/Twitter URL strings only.
  `generateHeaders.sh` is never run by the workflows.
- The workflows delete any cached copy and fetch these exact commits on every
  run.

### Return-YouTube-Dislikes @ 5661e93

- Shows dislike counts from returnyoutubedislike.com.
- All network goes to the single `API_URL` set in the `Makefile`:
  `https://returnyoutubedislikeapi.com`. It sends the ID of every video you open
  (to fetch counts). This is the expected privacy cost of the tweak.
- Vote submission (sends your like/dislike, a random anonymous 36-character
  user ID and a proof-of-work answer) is **off by default**. A one-time prompt
  asks whether to enable it. No Google account data is sent.
- Commit 5661e93 (2026-12-13) adds `Shorts.x` and `Video.x`, which only
  alter UI elements and call the existing fetch function.

### youtube-native-share @ 5490699

- Replaces YouTube's share sheet with the iOS share sheet; builds the share URL
  locally from the share data, so YouTube's `si=` tracking identifier is not
  requested.
- Single source file (`Tweak.x`), no network access or other sensitive APIs.
- Uses protobuf only for header files at compile time (`protobuf/objectivec/*.h`);
  the Objective-C classes come from YouTube itself at runtime. protobuf is
  fetched at the exact commit youtube-native-share pins, not at its latest.

### UncappedAVPlayer @ d3a64ff

- About 35 lines: hooks two MediaToolbox functions so playback faster than
  2x keeps normal video and audio. No network or other sensitive APIs.
- `layout/DEBIAN/postinst`/`postrm` (restart `mediaserverd`) apply only on
  jailbroken installs; they are not run for an injected IPA.

## Not verified (fetched at latest on every build)

- Optional, **off by default** and labelled `(not verified)` in `ipa.yml`:
  YTUHD, YTABConfig, YouQuality, DontEatMyContent, YTweaks, Gonerino,
  VolumeBoostYT.
- Build toolchain: roothide/theos (pinned `2a9e884`), Tonwalter888/iOS-16.5-SDK
  (pinned `7f010ce`), Homebrew packages (unpinned). Pinned for
  reproducibility, not reviewed. roothide/theos rewrote its history on
  2026-12-13, so older commit SHAs may disappear; pin a current one when
  bumping. That sync also brought a Theos make bug for targets below iOS 9.0
  (the `LEGACYFLAGS` line after the new 32-bit `before-…-all` rule in
  `makefiles/targets/_common/iphone.mk` is parsed as a recipe), so
  youtube-native-share is built with `TARGET=iphone:clang:latest:14.0`. Actions and cyan are pinned to commits
  but their code was not reviewed.
- The source YouTube IPA supplied at build time. Use an IPA you decrypted
  yourself, or compare it against a known-good copy.

## Removed from the workflow

- **YouSlider**: injected a prebuilt `alderis.deb` that cannot be audited.
- **OpenYouTubeSafariExtension**: the repository ships a prebuilt `.appex`
  (compiled binary plus JavaScript that runs on Safari pages). The workflow
  downloaded it but never passed it to `cyan`, so it was not injected.

Leave unverified options off, or review them with the procedure below and
add them to this file. When one is verified, change its input `default:` and
label in `ipa.yml` together with pinning it.

## Pinning policy

- **Pin to full commit SHAs, not tags or branches.** A tag can be deleted and
  re-pointed at different code by anyone with push access to the upstream repo;
  a commit SHA always means the exact code that was reviewed.
- **Prefer release commits.** Most of these repositories publish no git tags
  (only youtube-native-share does: `v0.2.7` = the pinned commit). A release is
  instead the commit that bumps `Version:` in `control`. Pin such commits and
  note the version in a comment next to the SHA.
- **Never use GitHub release assets** (prebuilt `.deb`/`.dylib`). Always build
  from reviewed source.
- **Let new commits age.** When updating, prefer a release that is at least
  about 7 days old, so a compromised or broken push has time to be noticed and
  reverted upstream. Note: the YouPiP, Return-YouTube-Dislikes and
  YouTubeHeader pins above were only hours old when reviewed.

## Review procedure for updates

Do this for each component whose upstream has moved. Never review in a
directory you then build or run from, and do not run scripts from the clone.

1. **Fetch and list what changed**

   ```sh
   git clone https://github.com/<owner>/<repo>.git /tmp/review/<repo>
   cd /tmp/review/<repo>
   OLD=<pinned commit from the table>
   NEW=<commit to adopt: preferably a Version bump in control, ~7+ days old>
   git log --format='%h %ad %s' --date=short -- control | head   # release commits
   git log --format='%h %an <%ae> %ad %s' --date=short $OLD..$NEW
   git diff --stat $OLD $NEW
   cat .gitmodules 2>/dev/null; git ls-tree -r $NEW | grep '^160000'   # submodule pins
   ```

2. **Read the whole diff** (`git diff $OLD $NEW`). Pay attention to:
   - new authors or maintainers, force-pushes (does `$OLD` still exist on the
     default branch: `git merge-base --is-ancestor $OLD $NEW`?), and large
     commits with vague messages;
   - `Makefile`, `control`, `layout/`, any scripts: these run in CI or ship in
     the IPA;
   - new binary files (`git diff --numstat $OLD $NEW | grep '^-'`): `.deb`,
     `.dylib`, `.a`, `.framework`, archives, or very large blobs.

3. **Search the new tree for sensitive behaviour**

   ```sh
   git grep -nE 'https?://|NSURLSession|NSURLConnection|dataTaskWithRequest|HTTPMethod' $NEW
   git grep -nE 'SecItem|kSecClass|Keychain|Cookie|accessToken|authToken|Authorization|SAPISID|oauth' $NEW
   git grep -nE 'UIPasteboard|identifierForVendor|advertisingIdentifier|CLLocation|Contacts' $NEW
   git grep -nE 'dlopen|dlsym|NSTask|posix_spawn|system\(|popen|exec[lv]|JSContext|evaluateJavaScript' $NEW
   git grep -nE 'base64|initWithBase64|NSSelectorFromString|NSClassFromString\(\[|0x[0-9a-fA-F]{2},\s*0x' $NEW
   git grep -nE 'curl|wget|pip install|npm |brew install' $NEW -- Makefile '*.mk' '*.sh' '*.yml'
   ```

   Every network endpoint must be one already listed in this file, or be
   explained and added. Tokens, cookies or keychain data must never reach a
   non-Google host.

4. **For YouMod itself**, additionally re-check:
   - `YouModGlobalAuthHeader` and `YouModYouTubeCookiesString` in
     `Files/Download.x`: still only applied to YouTube stream URLs;
   - `serverEndpoint` in `Files/Download.x`: no new hosts;
   - `.github/workflows/*.yml` from upstream: new downloads, unpinned actions,
     `${{ inputs.* }}` or `${{ env.* }}` written directly into `run:` scripts.
     If you merge upstream, keep this fork's hardening (pinned actions, env
     passing, version validation).

5. **Update the pins**
   - Tweaks: change the commit (and version comment) in the `env:` block of
     `ipa.yml`.
   - Theos / SDK: change `THEOS_COMMIT`/`SDK_COMMIT` in both `ipa.yml` and
     `build.yml` (the Theos cache key includes both).
   - Headers: change `YOUTUBEHEADER_COMMIT`/`PSHEADER_COMMIT` in both
     `ipa.yml` and `build.yml`. A new YouTubeHeader may be required by newer
     tweak commits; re-run the full-repo scan from the YouTubeHeader section.
   - YouMod: merge or rebase the reviewed upstream commit into this fork, then
     set the `branch` input default in `ipa.yml` to the new commit SHA.
   - Actions: resolve the tag with
     `git ls-remote https://github.com/<owner>/<action>.git 'refs/tags/<tag>*'`
     (use the `^{}` line for annotated tags) and update the `uses:` SHA.

6. **Record it here**: update the table (commit, date), add the findings
   under the component, and move anything newly reviewed out of "Not
   verified". Mark the new component `(verified)` in `ipa.yml` (input
   description and Clone step name), and pin it in the `env:` block.

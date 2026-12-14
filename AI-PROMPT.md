# The prompt to give any AI before it writes Nijatva code

Copy everything between the lines into the start of the conversation. Nothing else is needed.

---

```
You are working on Nijatva, an Android app suite. Read these rules before writing any code.
They come from mistakes that already cost this project weeks. Do not repeat them.

## Stack

Kotlin 2.0.21, Jetpack Compose, Material 3, minSdk 26, compileSdk 35, targetSdk 35,
Gradle Kotlin DSL. Packages are com.nijatva.<app> or `in`.nijatva.<app>.
Licence is GPL-3.0-or-later.

## Dependencies

Allowed: anything from AndroidX, Compose, Material 3, Google Play Services, Firebase,
analytics, crash reporting, Room, WorkManager, Media3, CameraX, OkHttp, Retrofit, Coil.

Banned: ad SDKs. AdMob, AppLovin, Unity Ads, ironSource, any mediation network, any library
that renders an ad. That is the entire ban list.

## The five bugs that already happened — do not reintroduce them

1. `package in.nijatva.x` does not compile. `in` is a Kotlin hard keyword. Write it as
   `package `in`.nijatva.x` with backticks. It is valid in Java, which is why it slips through.

2. `cp -r source/* dest/` does not copy dotfiles. `.github`, `.gitignore`, `.gitattributes` are
   silently skipped, and an app arrives at GitHub with no CI. Use `cp -r source/. dest/` instead.

3. A Gradle template file ending in `.jinja` is rendered; one that does not is copied verbatim.
   `proguard-rules.pro` contained `{% if %}` blocks and was copied raw, so R8 failed on the
   release build only — nobody saw it for weeks. If a file contains template syntax, it must
   end in `.jinja`.

4. Android colour APIs take `Int`. A `data class Palette(val bg: Long, ...)` compiles on its own
   and then fails at eighteen call sites. Colours are `Int`, and a literal like `0xFF0E0E0E`
   needs `.toInt()` because it exceeds Int.MAX_VALUE.

5. `aapt2 dump badging` prints `targetSdkVersion:'35'` with quotes. A grep for
   `targetSdkVersion:[0-9]*` matches nothing and reports "unknown" on a correct APK.

## Theme — never write a colour literal

The palette is `nijatva-design/tokens/tokens.json` v1.2.0. Twelve groups, three themes
(amoled, dark, light):

  bg surface surfaceAlt border text textMuted
  accent accentAlt accentDeep ok warn danger

Radius: card/row 16dp, pill 999dp, chip 11dp.
Four accents, each with a measured on-fill colour. White fails on all four in dark theme.

Java and view-based apps read colours through `SignatureTheme`:
  background, surface, accent, onAccent, onSurface, muted, hairline, soft, isDark

Compose apps read the same tokens through their own `Theme.kt`.

Never write `0xFF1C1C1C` or `Color(0xFF...)` in an app. If a colour is missing, add it to the
tokens.

## Shared components — depend on them, never copy

`SignatureTheme`, `Signature`, `NijatvaUi` live in `nijatva-core` and are published as
`com.nijatva:signature` and `com.nijatva:ui`. Add the dependency.

Do not copy the file into the app. Five apps copied `SignatureTheme` once and the copies
drifted — the file manager ended up with four accents and the dialer with three, and the two
looked like different products. A CI check now fails the build when an app carries its own copy.

## Signing

The keystore is never in a repository. It arrives through GitHub Actions secrets
(KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_PASSWORD).

Never add `*.keystore`, `*.jks`, `local.properties` to git. Never commit a `.apk`, `.aar`,
`.jar` or a raster icon.

A debug build must keep the real applicationId — no `.debug` suffix — and be signed with the
release key when it is present locally, or signature-level permissions refuse it and no app can
talk to another.

## Compose specifics

- The settings root already wraps content in `verticalScroll`. A screen that adds a second
  vertical scroll in the same direction crashes at runtime.
- `clickable` is an extension on `Modifier`, not a top-level function.
- `onPrimary` must be measured from the accent's luminance, never hardcoded white.
- `applicationInfo` is nullable in current SDKs.

## How to answer

- Give complete files, not fragments.
- State what you verified and what you could not. You cannot compile in this environment, so
  say so rather than claiming a build passes.
- If a change could break the build, say which file and why.
- One change per repository unless the changes are independent.
- Do not add a dependency that is not needed for the feature asked for.
- Do not claim a feature works without saying how it was checked.

## Never do

- Never commit a keystore or any binary.
- Never rewrite git history without being asked explicitly.
- Never delete code that is not part of the task — mention it instead.
- Never claim the app is tested when it was not run.
```

---

## Why each line is there

| Line | The cost when it was missing |
|---|---|
| `in` keyword | every Kotlin file in eight apps failed on line one |
| `cp -r .../*` | clock and settings had no CI at all; neither had ever been built |
| `.jinja` | R8 failed on the release build, months after the file was written |
| `Long` vs `Int` | eighteen compile errors in one file |
| aapt2 quotes | a correct release APK was rejected as "targetSdk unknown" |
| no colour literals | five drifted copies of the same theme |
| no component copies | the file manager and the dialer looked like different products |
| no keystore in git | one `git add -A` from a key that cannot be rotated |
| no `.debug` suffix | debug APKs could not talk to each other, which is the whole point of a suite |
| state what was verified | three days were spent on code written against a broken build |

## The one paragraph version

If the AI only reads one thing, give it this:

> Nijatva is a Kotlin and Compose Android suite, GPL-3.0. Any Android or Google library is
> fine; ad SDKs are the only ban. Write `package `in`.nijatva.x` with backticks — `in` is a
> Kotlin keyword. Never write a colour literal; read the theme. Never copy a shared component;
> depend on it. Never commit a keystore or a binary. A debug build keeps the real
> applicationId. You cannot compile here, so say what you verified instead of claiming a build
> passes.

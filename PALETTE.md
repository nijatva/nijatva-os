# The Nijatva palette

Material 3's baseline colour scheme, in full, and how Nijatva uses it.

The suite has one palette and one name for it. It is built on Material 3's published baseline, but
it is Nijatva's palette — the values are a starting point that belongs to a public design system, and
the product that ships them is ours. Nothing in the suite is named after another company's phone.

## The rule

```
Android 12 and later    Material You. The wallpaper supplies every role.
Below Android 12        Material 3's baseline, exactly as published.
Never                   a colour invented for this suite.
```

A colour that differs from the baseline is a colour that will disagree with every other app on the
phone. The seed is `#6750A4`, the tone Material 3 generates its own baseline from.

## Light

| Role | Value | Role | Value |
|---|---|---|---|
| `primary` | `#6750A4` | `onPrimary` | `#FFFFFF` |
| `primaryContainer` | `#EADDFF` | `onPrimaryContainer` | `#21005D` |
| `secondary` | `#625B71` | `onSecondary` | `#FFFFFF` |
| `secondaryContainer` | `#E8DEF8` | `onSecondaryContainer` | `#1D192B` |
| `tertiary` | `#7D5260` | `onTertiary` | `#FFFFFF` |
| `tertiaryContainer` | `#FFD8E4` | `onTertiaryContainer` | `#31111D` |
| `error` | `#B3261E` | `onError` | `#FFFFFF` |
| `errorContainer` | `#F9DEDC` | `onErrorContainer` | `#410E0B` |
| `background` | `#FEF7FF` | `onBackground` | `#1D1B20` |
| `surface` | `#FEF7FF` | `onSurface` | `#1D1B20` |
| `surfaceVariant` | `#E7E0EC` | `onSurfaceVariant` | `#49454F` |
| `outline` | `#79747E` | `outlineVariant` | `#C4C7C5` |
| `inverseSurface` | `#322F35` | `inverseOnSurface` | `#F5EFF7` |
| `inversePrimary` | `#D0BCFF` | `scrim` | `#000000` |

### The container steps

Material 3 raises a card by moving to the next container tone, **not by drawing a shadow**. Without
these five, every `Surface` in the app looks flat.

| Role | Light | Dark |
|---|---|---|
| `surfaceContainerLowest` | `#FFFFFF` | `#0F0D13` |
| `surfaceContainerLow` | `#F7F2FA` | `#1D1B20` |
| `surfaceContainer` | `#F3EDF7` | `#211F26` |
| `surfaceContainerHigh` | `#ECE6F0` | `#2B2930` |
| `surfaceContainerHighest` | `#E6E0E9` | `#36343B` |

## Dark

| Role | Value | Role | Value |
|---|---|---|---|
| `primary` | `#D0BCFF` | `onPrimary` | `#381E72` |
| `primaryContainer` | `#4F378B` | `onPrimaryContainer` | `#EADDFF` |
| `secondary` | `#CCC2DC` | `onSecondary` | `#332D41` |
| `secondaryContainer` | `#4A4458` | `onSecondaryContainer` | `#E8DEF8` |
| `tertiary` | `#EFB8C8` | `onTertiary` | `#492532` |
| `tertiaryContainer` | `#633B48` | `onTertiaryContainer` | `#FFD8E4` |
| `error` | `#F2B8B5` | `onError` | `#601410` |
| `errorContainer` | `#8C1D18` | `onErrorContainer` | `#F9DEDC` |
| `background` | `#141218` | `onBackground` | `#E6E0E9` |
| `surface` | `#141218` | `onSurface` | `#E6E0E9` |
| `surfaceVariant` | `#49454F` | `onSurfaceVariant` | `#CAC4D0` |
| `outline` | `#938F99` | `outlineVariant` | `#49454F` |
| `inverseSurface` | `#E6E0E9` | `inverseOnSurface` | `#322F35` |
| `inversePrimary` | `#6750A4` | `scrim` | `#000000` |

## Where it lives in the code

`NijatvaPalette.kt` in `nijatva-settings`, and it is the file every app copies as it migrates.

```kotlin
val scheme = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
    if (systemDark) dynamicDarkColorScheme(ctx) else dynamicLightColorScheme(ctx)
} else {
    NijatvaPalette.scheme(systemDark)
}
```

That is the whole theme. Four lines, no accent picker, no theme picker, no preference.

## What this replaced

An earlier twelve-group palette with three themes and four accents. It is still in `Theme.kt` as
`nijatvaScheme`, marked dormant, so that the day the suite wants its own colours back the four
accents and the measured on-colour logic are still there rather than in a git history.

It is not used, and nothing should use it until Material You has been in place long enough to know
what the suite actually wants to be different.

## Typography and shape

| | |
|---|---|
| Card radius | **28dp** — Material 3's container radius |
| Row height | 56dp, 72dp with a subtitle |
| Divider inset | 72dp from the start |
| Press scale | 0.96 over 90ms |
| Screen transition | 220ms, in the direction of travel |

## The rule for a new colour

If a screen needs a colour that is not here, the screen is wrong, or Material 3 has a role that has
not been used yet. Read the role list again before adding a literal.

A colour literal in an app is a colour that will not follow the wallpaper, and will not follow the
next palette change either.

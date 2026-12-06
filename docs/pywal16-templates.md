# Pywal16 Template Support

When Pywal integration is enabled (`pywal = True` in the configuration), KDE Material You Colors passes the active Material You light or dark scheme to Pywal16. User templates placed in `~/.config/wal/templates/` are rendered to `~/.cache/wal/` whenever Pywal colors are updated. These are Pywal16's default paths; `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, and `PYWAL_CACHE_DIR` can change them.

## Semantic colors

Alongside Pywal's usual variables, the complete Material You scheme is available to templates with the `material_` prefix. The prefix avoids collisions with Pywal's own variables; for example, `{material_background}` is the Material You background role, while `{background}` remains Pywal's terminal background.

The suffix is the case-sensitive Material You role name. The exact set depends on the installed Material Color Utilities version; the current roles are:

- **Background and surfaces:** `background`, `onBackground`, `surface`, `surfaceDim`, `surfaceBright`, `surfaceContainerLowest`, `surfaceContainerLow`, `surfaceContainer`, `surfaceContainerHigh`, `surfaceContainerHighest`, `onSurface`, `surfaceVariant`, `onSurfaceVariant`.
- **Outlines and effects:** `outline`, `outlineVariant`, `inverseSurface`, `inverseOnSurface`, `shadow`, `scrim`, `surfaceTint`.
- **Primary:** `primary`, `primaryDim`, `onPrimary`, `primaryContainer`, `onPrimaryContainer`, `inversePrimary`, `primaryFixed`, `primaryFixedDim`, `onPrimaryFixed`, `onPrimaryFixedVariant`.
- **Secondary:** `secondary`, `secondaryDim`, `onSecondary`, `secondaryContainer`, `onSecondaryContainer`, `secondaryFixed`, `secondaryFixedDim`, `onSecondaryFixed`, `onSecondaryFixedVariant`.
- **Tertiary:** `tertiary`, `tertiaryDim`, `onTertiary`, `tertiaryContainer`, `onTertiaryContainer`, `tertiaryFixed`, `tertiaryFixedDim`, `onTertiaryFixed`, `onTertiaryFixedVariant`.
- **Error:** `error`, `errorDim`, `onError`, `errorContainer`, `onErrorContainer`.
- **Palette key colors:** `primaryPaletteKeyColor`, `secondaryPaletteKeyColor`, `tertiaryPaletteKeyColor`, `neutralPaletteKeyColor`, `neutralVariantPaletteKeyColor`, `errorPaletteKeyColor`.

The existing `{material_<role>}` variables always represent the scheme currently exported to Pywal, whether that is Light or Dark.

## Tonal palette variables

KDE Material You Colors also exports every generated tone from its six Material You tonal palettes. Use the variable format `{material_palette_<palette>_<tone>}`. The current implementation generates tone indices from `0` through `99` (inclusive).

Available palette names:

- `primary` — for example, `{material_palette_primary_40}`
- `secondary` — for example, `{material_palette_secondary_40}`
- `tertiary` — for example, `{material_palette_tertiary_40}`
- `neutral` — for example, `{material_palette_neutral_95}`
- `neutralVariant` — for example, `{material_palette_neutralVariant_40}`
- `error` — for example, `{material_palette_error_40}`

The tonal palette values are shared by the Light and Dark exports; the semantic Material You roles above change with the active scheme.

## Light and Dark schemes

Templates can access both schemes independently of the active Plasma mode using `{material_light_<role>}` and `{material_dark_<role>}`. These variables use the same case-sensitive role names listed in the [Semantic colors](#semantic-colors) section.

## State colors

The Breeze text-state colors (`link`, `visited`, `negative`, `neutral` and `positive`) follow the same naming as the roles above: `{material_state_<role>_<variant>}` for the active scheme, and `{material_light_state_<role>_<variant>}` / `{material_dark_state_<role>_<variant>}` for a specific mode.

- `<role>` is `link`, `visited`, `negative`, `neutral` or `positive`.
- `<variant>` is `color`, `onColor`, `container` or `onContainer`.

For example, `{material_state_negative_color}` and `{material_dark_state_link_onColor}`.

> These are unrelated to the `custom_colors_list` option, which sets the ANSI colors used for text in Pywal, Konsole and KSyntaxHighlighting.

## Usage example

Create a template file in `~/.config/wal/templates/`, for example `my-theme.conf`:

```ini
background = {material_surface}
foreground = {material_onSurface}
accent = {material_primary}
accent_text = {material_onPrimary}
surface_container = {material_surfaceContainer}
light_primary = {material_light_primary}
dark_primary = {material_dark_primary}
link_light = {material_light_state_link_color}
link_dark = {material_dark_state_link_color}
link_active = {material_state_link_color}
primary_tone_40 = {material_palette_primary_40}
secondary_tone_80 = {material_palette_secondary_80}
neutral_tone_95 = {material_palette_neutral_95}
```

## Modifiers

Modifiers are a Pywal16 template feature, not variables added by KDE Material You Colors, but they work with every `material_` variable:

```ini
primary_hex = {material_primary}
primary_rgb = {material_primary.rgb}
primary_rgba = {material_primary.rgba}
primary_without_hash = {material_primary.strip}
```

Pywal16 renders user templates to its cache directory when colors are updated. Refer to the [Pywal16 documentation](https://github.com/eylles/pywal16) for general template syntax and configuration.

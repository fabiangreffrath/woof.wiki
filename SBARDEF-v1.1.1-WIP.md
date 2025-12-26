## JSON lump
The version has been updated to "1.1.1".

## Selecting status bars to render
Woof supports unlimited number of `statusbar`  definitions.

## HUD fonts
The Doom HUD font contains a total of 95 glyphs, which represent the ASCII characters from `!` to `_` .

`root`
| Name | Type | Description
|--|--|--|
| `hudfonts` | array of `hudfont`| An array of HUD fonts. Must not be null; must contain at least one entry.

`hudfont`
| Name | Type | Description
|--|--|--|
| `name` | string | An identifier used to resolve this HUD font.
| `type` | integer | One of the values matching the type enumeration described in the number font section.
| `stem` | string | A string representing the first few characters of each glyph’s name in the WAD dictionary.

## Status bar elements alignment
Alignment flags were undocumented in SBARDEF 0.99.2 spec.

`alignment`
| Flag | Description
|--|--|
| `0x00` | Horizontal left
| `0x01` | Horizontal middle
| `0x02` | Horizontal right
| `0x00` | Vertical top
| `0x04` | Vertical middle
| `0x08` | Vertical bottom
| `0x10` | Ignore left patch offset
| `0x20` | Ignore top patch offset

### New alignment flags: 
Align elements according to the widescreen layout offset.

| Flag| Description
|--|--|
| `0x40` | Move the element to the left in widescreen mode.
| `0x80` | Move the element to the right in widescreen mode.

## Element translucency
The new `translucency` boolean field enables rendering elements with a global transparency map defined by the Boom standard.

## Support for "image cropping" on graphical elements (WIP)
The `graphic`, `face` and `facebg` element types can have an optional `crop` object with the following optional fields:

`crop`
| Name | Type | Description
|--|--|--|
| `width` | integer | The width, in pixels, of the crop rectangle.
| `height` | integer | The height, in pixels, of the crop rectangle.
| `left` | integer | The horizontal offset from the patch left edge to begin cropping.
| `top` | integer | The vertical offset from the patch top edge to begin cropping.
| `center` | boolean | The `left` and `top` offsets are calculated from the center of the patch.

## New element conditions
Add new optional parameters to `condition` object:

`condition`
| Name | Type | Description
|--|--|--|
| `"condition"` | enum | The type of condition to resolve, as described by the table in the "Element conditions" section.
| `"param"` | integer | A parameter as described for each condition type.
| `"param2"` | integer | Optional parameter for some conditions.
| `"param_string"` | string | String parameter.

New conditions:
| Type | Description
|--|--|
| `19` | Whether the automap mode is equal to the flags defined by **param**.
| `20` | Whether widget type is enabled defined by **param_string**.
| `21` | Whether widget type is disabled defined by **param_string**.
| `22` | Whether the weapon defined by **param** is not owned.
| `23` | Whether health is greater than or equal to value defined by **param**.
| `24` | Whether health is less than the value defined by **param**.
| `25` | Whether health percentage is greater than or equal to the value defined by the **param**.
| `26` | Whether health percentage is less than the value defined by **param**.
| `27` | Whether armor is greater than or equal to value defined by **param**.
| `28` | Whether armor is less than the value defined by **param**.
| `29` | Whether armor percentage is greater than or equal to value defined by **param**.
| `30` | Whether armor percentage is less than the value defined by **param**.
| `31` | Whether selected weapon's ammo is greater than or equal to the value defined by **param**.
| `32` | Whether selected weapon's ammo is less than the value defined by **param**.
| `33` | Whether selected weapon's ammo percentage is greater than or equal to value defined by **param**.
| `34` | Whether selected weapon's ammo percentage is less than the value defined by **param**.
| `35` | Whether ammo is greater than or equal to the value defined by **param**. The ammo type is defined by **param2**.
| `36` | Whether ammo is less than the value defined by **param**. The ammo type is defined by **param2**.
| `37` | Whether ammo percentage is greater than or equal to value defined by **param**. The ammo type is defined by **param2**.
| `38` | Whether ammo percentage is less than the value defined by **param**. The ammo type is defined by **param2**.
| `39` | Whether widescreen mode is enabled or disabled defined by **param**.
| `40` | Whether current episode is equal the value defined by **param**.
| `41` | Whether current level is greater than or equal to value defined by **param**.
| `42` | Whether current level is less than value defined by **param**.
| `43` | Whether the patch is empty. The patch name is defined by the **param_string**.
| `44` | Whether the patch is not empty. The patch name is defined by the **param_string**.

Automap mode flags:
| Flag | Description
|--|--|
| `0x01` | Automap is enabled.
| `0x02` | Automap overlay is enabled.
| `0x04` | Automap is disabled.

## Component element
The concept of a separate HUD no longer exists. All HUD elements are now defined in the SBARDEF lump, including the classic Doom "message line". HUD components always use 320x200 fullscreen virtual resolution.

`component`
| Name | Type | Description
|--|--|--|
| `type` | string | String matching the type described in the component section.
| `x` | integer | The virtual x position of this element.
| `y` | integer | The virtual y position of this element.
| `alignment` | bitfield | The alignment of this element’s rendered graphics.
| `vertical` | boolean | Optional vertical layout.
| `font` | string | The name of the `hudfont` font to render this widget with.
| `tranmap` | string | The name of a transparency map lump to resolve. Can be null.
| `translation` | string | The name of a translation to resolve. Can be null.
| `translucency` | boolean | Enable global translucency.
| `conditions` | array of `condition`| A series of conditions to meet to render both this and all child elements. Can be null; an array length of 0 is considered an error condition.
| `children` | array of `sbarelem`| An array of child elements. Can be null; an array length of 0 is considered an error condition.

The component type has following values:
| Type | Description
|--|--|
| `"stat_totals"` | Kills/Secrets/Items totals from DSDA-Doom
| `"time"` | Level time
| `"coordinates"` | Player coordinates from Boom
| `"fps_counter"` | FPS counter
| `"render_stats"` |" IDRATE" cheat from PrBoom+
| `"command_history"` | Command history from DSDA-Doom
| `"speedometer"` | Speedometer
| `"message"` | Message line
| `"announce_level_title"` | Level name announce line
| `"chat"` | Multiplayer chat
| `"level_title"` | Level title line

## Carousel element
This is a weapon carousel HUD element compatible with Unity and KEX ports.

`carousel`
|Name|Type|Description
|--|--|--|
| `x` | integer | Ignored. Carousel element is always centered.
| `y` | integer | The virtual y position of this element.
| `alignment` | bitfield | The alignment of this element’s rendered graphics.
| `tranmap` | string | The name of a transparency map lump to resolve. Can be null.
| `translation` | string | The name of a translation to resolve. Can be null.
| `translucency` | boolean | Enable global translucency.
| `conditions` | array of `condition`| A series of conditions to meet to render both this and all child elements. Can be null; an array length of 0 is considered an error condition.
| `children` | array of `sbarelem`| An array of child elements. Can be null; an array length of 0 is considered an error condition.

## Version history

* v1.1.1
  - Add two missed alignment flags that ignore patch offsets. Changed values for widescreen alignment flags.
  - Rewrite the experimental "image cropping" feature. Introduce the `crop` object.
  - Clarify that HUD components always use the fullscreen virtual resolution.
  - Add conditions 43 and 44 to check whether the patch is empty.
  - Update conditions 20 and 21.
* v1.1.0 Initial version


<div align="center">

# 🎨 hue

**Extract the main colors from an image, all in Jabu.**

![Jabu](https://img.shields.io/badge/Jabu-1.12.1%2B-2BD67B)
![Version](https://img.shields.io/badge/version-0.1.0-7A3CE0)
[![License](https://img.shields.io/badge/license-MIT-FF8A3D)](LICENSE)

</div>

A package to extract the main colors from an image, with dominant colors, text contrast, and color parsing from text. Uses `jabu/image`, no other external dependencies.

## Installation

```bash
jabu install hue
```

Requires Jabu 1.12.1 or newer.

## Quick start

```jabu
import hue

fn main() {
    let colors = hue.extract("photo.png", 5) catch e {
        print("couldn't open: {e}")
        return
    }
    for color in colors {
        print("{color.hex}  {color.percentage}%  text: {hue.text_color(color.hex)}")
    }
}
```

Output for a photo with a blue background, a red stripe, and a yellow square:

```
#e63228  40%  text: #ffffff
#151f78  25%  text: #ffffff
#fadc28  22%  text: #000000
#eeeeef  11%  text: #000000
```

## Functions

| Function | Description |
|---|---|
| `extract(path, how_many)` | Opens the image and returns up to `how_many` colors, most common first |
| `dominant(path)` | Just the most common color |
| `from_image(photo, how_many)` | Same as `extract`, but with an image already opened with `image.load` |
| `from_pixels(pixels, how_many)` | Same, but with a list of `image.Color` (from `photo.pixels()`, for example) |
| `text_color(background)` | `"#000000"` or `"#ffffff"`, whichever reads better on the background |
| `colors_in_text(text)` | The `#rgb`, `#rgba`, `#rrggbb`, and `#rrggbbaa` colors that appear in a text (CSS, SVG), without duplicates |

## Colors

Each color comes as a `Highlight`:

| Field | What it is |
|---|---|
| `hex` | `"#e63228"` |
| `r`, `g`, `b` | From 0 to 255 |
| `quantity` | How many pixels (of the downscaled image) ended up with that color |
| `percentage` | From 0 to 100 |

## How it works

1. The image is downscaled to 100 pixels per side (fast, and enough to find the colors).
2. Transparent pixels are ignored.
3. Similar pixels are grouped, and the most common groups that are far apart from each other become the palette colors.
4. Each group is assigned to its nearest color, and the final color is the average of its pixels.
5. Colors with less than 1% of the image are discarded, so sometimes fewer colors come back than you asked for.

A 4000 x 3000 photo takes about 300 ms.

## License

[MIT](LICENSE)
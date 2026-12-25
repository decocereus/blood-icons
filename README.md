# Blood Icons

A library of 2,234 animated SVG icons written in [Blood](https://github.com/anomalyco/blood). The collection pairs 2,231 [Lucide](https://lucide.dev) icons with three originals for Blood Code (`agents`, `mac-mini` and `mac-studio`). Blood renders the SVG and CSS handles the animation. No JavaScript or runtime dependencies are required.

![A selection of Blood Icons, including a heart, bell, rocket and folder with red liquid inside their outlines.](docs/blood-icons.png)

The icons in [Blood Code](https://github.com/decocereus/blood-code) respond to hover and keyboard focus. The bell swings, the rocket lifts off and the red fill rises inside each outline. You can turn off the animation and the fill independently.

## Add your first icon

```sh
blood pkg add github:decocereus/blood-icons@v0.1.1 --name=blood_icons
```

Include the stylesheet once per page, either inline with `blood_icons.STYLE` or as [icons.css](style/icons.css). Then pass an icon constant to `blood_icons.svg`.

```blood
"<style>${blood_icons.STYLE}</style>"
blood_icons.svg(blood_icons.art.ROCKET, "size-4")
```

Turn hyphens into underscores and use uppercase for constants. For example, `arrow-left` becomes `blood_icons.art.ARROW_LEFT`. Referencing constants directly includes only those icons in your build, about 800 bytes each.

## Customize an icon

```blood
blood_icons.icon(blood_icons.art.BELL).class("size-4").svg()
blood_icons.icon(blood_icons.art.BELL).still().svg()
blood_icons.icon(blood_icons.art.BELL).dry().svg()
blood_icons.icon(blood_icons.art.BELL).motion(false).blood(false).svg()
blood_icons.icon(blood_icons.art.BELL).weight(.Bold).title("Alerts").svg()
```

Icons inherit the text color and are decorative by default. Use `.title("Alerts")` to give a meaningful icon an accessible name. Set `--blood-icon-ink` to change the liquid color.

| Effect | Blood | SVG class | Parent class |
| --- | --- | --- | --- |
| Stop animation | `.still()` or `.motion(false)` | `blood-icon-still` | `blood-icons-still` |
| Show only the outline | `.dry()` or `.blood(false)` | `blood-icon-dry` | `blood-icons-dry` |
| Show an active state | `.full()` | `blood-icon-full` | — |

For stroke weight, use `.weight(.Light)`, `.weight(.Regular)` or `.weight(.Bold)`. The corresponding CSS values for `--blood-icon-weight` are `0`, `.4` and `.9`.

Animation starts on hover or keyboard focus within a link, button, menu item or tab. Use `data-blood-hover` on another container to give it the same behavior, or add `blood-icon-go` to trigger the animation directly. The stylesheet respects reduced motion preferences.

## Look up icons at runtime

If you store icon names or build a picker, choose how much of the set to load. Each lookup returns an icon row or an empty string if the name is unknown.

| Lookup | What ships |
| --- | --- |
| `blood_icons.find(MINE, "rocket")` | Only the constants in your list, sorted by name |
| `blood_icons.Pack.read(text).named("rocket")` | Load [the icon pack](pack/blood-icons.txt) on demand, about 1.1 MB with Brotli compression |
| `blood_icons.named("rocket")` | The full set in your build, about 1.8 MB |

`NAMES` lists the Lucide icons, `OWN` lists the three originals and `ALSO` maps 324 aliases. Lookups also accept spellings such as `trash2`. Use `SETS` and `MORE` for picker categories and `lucide(name)` for the original Lucide artwork.

## Preview the collection

Build the offline gallery, then open `gallery.html` to search by name, try different weights and copy icon names.

```sh
blood build gallery.main -o icons-page
./icons-page > gallery.html
```

## Build from source

[pen.ts](tools/pen.ts) draws the outlines and liquid. [moves.ts](tools/moves.ts) assigns animations, [icons.css](style/icons.css) defines them and [draw.blood](src/draw.blood) renders the SVG.

```sh
bun tools/lucide.ts /path/to/lucide-static  # Import an updated Lucide set
bun tools/draw.ts                    # Regenerate artwork, motion data, styles and pack
bun tools/draw.ts style              # Regenerate only the embedded CSS
blood test
```

Edit the sources above to regenerate `src/art/`, `src/moves.blood`, `src/style.blood` and `pack/`. The Lucide import generates `src/lucide.blood`.

## Bug reports

[Bug reports](https://github.com/decocereus/blood-icons/issues/new) are welcome. We don’t accept pull requests.

## License

Blood Icons © 2026 decocereus. Released under the [MIT License](LICENSE). The original Lucide and Feather artwork retains its ISC and MIT licenses. Include both [LICENSE](LICENSE) and [NOTICE](NOTICE) when redistributing the icons.

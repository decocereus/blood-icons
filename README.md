# Blood Icons

![Sixty of the icons, each a rough black line with red blood in it](docs/blood-icons.png)

2,234 animated icons, written in Blood. A name goes in and SVG comes out. The package has no state, reads no files, runs no script and has no dependencies.

Every icon Lucide has is here under the same name, so this set can stand in for it. Each one is a torn line with blood in it. Point at an icon and it does what the thing does: bells swing, rockets launch, arrows go their way, lids lift. The blood sloshes and stays higher until you leave.

## Use it

```sh
blood pkg add github:decocereus/blood-icons@v0.1.1 --name=blood_icons
```

Put the stylesheet on the page once. It is `blood_icons.STYLE` in Blood, and `style/icons.css` as a file.

```blood
"<style>${blood_icons.STYLE}</style>"
blood_icons.svg(blood_icons.art.ROCKET, "size-4")
```

Every icon is a constant: `rocket` is `art.ROCKET`, `arrow-left` is `art.ARROW_LEFT`. **Your build holds the icons you name and no others.** One icon is about 800 bytes, and the full set never ships by accident.

## Settings for each icon

```blood
blood_icons.icon(art.BELL).class("size-4").svg()                  // moves, and has blood in it
blood_icons.icon(art.BELL).still().svg()                          // no motion
blood_icons.icon(art.BELL).dry().svg()                            // no blood, the line alone
blood_icons.icon(art.BELL).motion(false).blood(false).svg()       // neither
blood_icons.icon(art.BELL).weight(.Bold).title("Alerts").svg()    // heavier, and announced as "Alerts"
```

| In Blood | As a class on the `<svg>` | For every icon inside an element |
|---|---|---|
| `.still()` or `.motion(false)` | `blood-icon-still` | `blood-icons-still` |
| `.dry()` or `.blood(false)` | `blood-icon-dry` | `blood-icons-dry` |
| `.full()`, for something that is on | `blood-icon-full` | |
| `.weight(.Light)`, `.Regular`, `.Bold` | `--blood-icon-weight`: `0`, `.4`, `.9` | the same |

The line takes the text colour. `--blood-icon-ink` is the colour of the blood, red by default. `blood-icon-go` plays the motion now.

Icons move when you point at them, or at the link, button, menu item or tab around them, and when that has the keyboard focus. `data-blood-hover` makes any other element such an area. Nothing moves for people who ask their system for less motion.

## Icons by name

For a picker, or a name someone saved. Each of these gives a row, like `art.ROCKET`, or an empty string.

| Call | What it costs |
|---|---|
| `blood_icons.find(MINE, "rocket")` | The icons in `MINE`, a list of constants sorted by name |
| `blood_icons.Pack.read(text).named("rocket")` | Nothing in the build. `text` is `pack/blood-icons.txt`, about 1.1 MB with brotli, loaded when you need it |
| `blood_icons.named("rocket")` | Every icon in the build, about 1.8 MB |

`NAMES` lists every icon. `ALSO` lists 324 other names, new and old, that lead to the same drawings, and class-name spelling (`trash2`) works too. `SETS` and `MORE` are sections for a picker. `lucide(name)` gives Lucide's own drawing, for a page that should look like Lucide.

## Work on it

```sh
blood test
blood build gallery.main -o icons-page && ./icons-page > gallery.html # every icon on one page, works offline
bun tools/lucide.ts <lucide-static>                                   # take in Lucide's new icons
bun tools/draw.ts                                                     # draw everything again, about 20 seconds
bun tools/draw.ts style                                               # only the stylesheet
```

| File | What it holds |
|---|---|
| `tools/pen.ts` | How a line drawing becomes a torn line, a vessel and loose pieces |
| `tools/moves.ts` | Which icon does what |
| `style/icons.css` | The moves themselves |
| `src/draw.blood` | From a packed drawing to SVG |

Edit those, then run `draw.ts`. It writes `src/art/`, `src/moves.blood`, `src/style.blood` and `pack/`. `lucide.ts` writes `src/lucide.blood`.

## Licence

Copyright (c) 2026 decocereus, under the MIT licence in `LICENSE`. You may use, change and sell these icons, as long as that notice stays with them.

The shapes start from Lucide's icons, which keep their own ISC licence. Some come from Feather, under MIT. Both are in `NOTICE`. Keep that file too.

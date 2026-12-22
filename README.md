<p align="center">
  <img src="docs/hero-light.png#gh-light-mode-only" alt="rd icons" width="100%">
  <img src="docs/hero-dark.png#gh-dark-mode-only" alt="rd icons" width="100%">
</p>

<p align="center">
  <a href="https://rdicons.vimalbhatt.com/library/rd"><b>Browse online</b></a> ·
  <a href="https://rdicons.vimalbhatt.com/download/desktop">Desktop app</a> ·
  <a href="#6-figma-plugin">Figma plugin</a> ·
  <a href="#use-it">Use it</a> ·
  <a href="#animation">Animation</a> ·
  <a href="#all-icons-by-category">All icons</a>
</p>

<p align="center">
  <img alt="icons" src="https://img.shields.io/badge/icons-1300-4f46e5">
  <img alt="animated" src="https://img.shields.io/badge/animated-1300-4f46e5">
  <img alt="grid" src="https://img.shields.io/badge/grid-24%C3%9724-informational">
  <img alt="stroke" src="https://img.shields.io/badge/stroke-1.5px-informational">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-brightgreen">
</p>

**rd** is a free line-icon library: **1300 icons** on a 24 × 24 grid, drawn with a 1.5 px stroke, round caps and joins, and one signature detail: shapes that hold something (a folder, a window, a card, a calendar) keep a small **open corner at the top right**. Every icon has a built-in animation.

- **Free for everything.** MIT license, personal and commercial, no attribution needed.
- **Adjustable by design.** A light default stroke, so you can make it bolder or thinner in CSS, Figma or code.
- **Alive.** All 1300 icons animate: strokes draw in, lids lift, steam rises, eyes blink. Pure CSS, no JavaScript, reduced-motion aware.
- **Light.** An average of 309 bytes per icon; the whole set is 42.5 KB gzipped.

<p align="center">
  <img src="docs/overview-light.png#gh-light-mode-only" alt="All 1300 rd icons" width="100%">
  <img src="docs/overview-dark.png#gh-dark-mode-only" alt="All 1300 rd icons" width="100%">
</p>

## Animated preview

These icons are looping right now (a CSS animation inside the SVG, no GIF):

<p align="center">
  <img src="docs/animated-light.svg#gh-light-mode-only" alt="rd icons animating in a loop" width="560">
  <img src="docs/animated-dark.svg#gh-dark-mode-only" alt="rd icons animating in a loop" width="560">
</p>

## See it in use

<p align="center"><img src="docs/website.png" alt="The rd library on rdicons.vimalbhatt.com" width="100%"></p>

The library page lets you search, change colour, stroke width and size, then copy or download any icon as SVG, PNG or React.

<p align="center"><img src="docs/icon-page.png" alt="An icon page with its animation and code snippets" width="100%"></p>

## Use it

### 1. Copy an SVG

Every icon is a plain file in [`svg/`](svg). They use `currentColor`, so they take the text colour of the page.

```html
<!-- a static icon -->
<img src="svg/bell.svg" width="24" height="24" alt="">

<!-- or paste the file inline and colour it with CSS -->
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" style="color:#4f46e5"> … </svg>
```

### 2. Copy an animated SVG

The files in [`svg-animated/`](svg-animated) carry their own CSS. Paste one into your page and it plays when you hover it.

```html
<svg viewBox="0 0 24 24" width="24" height="24" class="rd-a-bell" data-rd-animate="hover"> … </svg>
```

### 3. React (npm)

```bash
npm i @rdicons/react-rd
```

```jsx
import { Home, Bell, Rocket } from '@rdicons/react-rd'

<Home size={24} color="#4f46e5" strokeWidth={1.5} />
<Bell animate />                    {/* plays on hover */}
<Rocket animate="loop" speed={1.5} /> {/* repeats, a bit faster */}
```

| Prop | Default | What it does |
| --- | --- | --- |
| `size` | `24` | width and height in px |
| `color` | `currentColor` | stroke colour |
| `strokeWidth` | `1.5` | stroke width |
| `animate` | off | `true` or `"hover"`, `"parent"`, `"play"`, `"loop"` |
| `speed` | `1` | `2` is twice as fast, `0.5` twice as slow |
| `duotone` | off | a soft second tone inside closed shapes: `true`, a strength (0.05 to 0.6), a color, or `{ color, opacity }` |
| `gradient` | off | the line runs from one color to another: `['#ec4899', '#4f46e5']`, with an angle as a third item |
| `className`, … | | any SVG prop is passed through |

### 4. Vue and Svelte (npm)

```bash
npm i @rdicons/vue-rd       # Vue 3
npm i @rdicons/svelte-rd    # Svelte 5
```

Same names and props as the React package: `<Bell animate />`, `<Rocket animate="loop" speed={1.5} />`. Only the rd icons are in these two packages. For all 19 libraries use `@rdicons/vue` and `@rdicons/svelte` (one import path per library, for example `@rdicons/vue/lucide`).

### 5. React Native (npm)

```bash
npm i @rdicons/react-native react-native-svg
```

```tsx
import { Bell } from '@rdicons/react-native/rd'

<Bell size={24} color="#4f46e5" />
```

All 19 libraries, one import path each. The rd icons animate: `<Bell animate />`, `animate="loop"`.

### 6. The command line (npm)

```bash
npx rdicons add rd:bell rd:rocket rd:heart --format tsx --out src/icons
npx rdicons add rd:bell --animated --format tsx   # animated component
npx rdicons migrate                               # preview switching your lucide / tabler / phosphor / heroicons imports to another library
npx rdicons audit src                             # which icon libraries does the project use? (add --strict for CI)
npx rdicons add rd:folder --format rn             # a React Native (react-native-svg) component; --duotone and --gradient work too
```

As a GitHub Action, to keep a project on one icon library:

```yaml
- uses: actions/checkout@v4
- uses: DevHydeOut/rdicons-lib@main
  with:
    path: src      # fails when libraries are mixed, an icon is used twice, or a library needs credit
```

More on the site: [icon collections](https://rdicons.vimalbhatt.com/collections) (dashboard, e-commerce, finance, weather and more), the [pack builder](https://rdicons.vimalbhatt.com/pack) with one-click starter packs, the [consistency checker](https://rdicons.vimalbhatt.com/check) for mixed icon sets, [compare an icon across libraries](https://rdicons.vimalbhatt.com/match), and the [icon of the week](https://rdicons.vimalbhatt.com/icon-of-the-week).

### 7. Figma plugin

Search all 1300 icons (plus 18 other open libraries) inside Figma, change colour and stroke, and drop them on the canvas as editable vectors or components. The plugin is in review for the Figma Community.

<p align="center"><img src="docs/figma-plugin.png" alt="The rdicons Figma plugin" width="100%"></p>

### 8. Desktop app

A small Windows app to search, customise and export icons without the browser: [download](https://rdicons.vimalbhatt.com/download/desktop).

## Animation

Each icon has a short animation chosen for what it is. Four kinds:

| Kind | What moves | Examples |
| --- | --- | --- |
| **Draw-in** | the strokes draw themselves, one after another | arrows, chevrons, text and math glyphs, shapes |
| **Part motion** | one part moves, the rest stays | steam rises off `soup`, a lid lifts on `archive`, eyes blink on `smile`, drops fall from `cloud-rain` |
| **Badge motion** | the mark pops in, the base gives a little | the check in `file-check`, the plus in `cloud-plus`, arrows that slide the way they point |
| **Whole-icon move** | the icon moves as one piece (about 30 icons) | the `plane` flies up and right, the `car` drives, the `disc` spins |

Rules every animation follows (details in [MOTION.md](MOTION.md)): it returns to the exact resting drawing, it stays inside the 24 × 24 grid, it is under a second, and it never runs for people who ask for reduced motion.

**Modes** (set `data-rd-animate` on the `<svg>`):

| Value | When it plays |
| --- | --- |
| `hover` | while the pointer is over the icon |
| `parent` | while the pointer is over its parent (a button, a menu row) |
| `play` | as soon as it appears |
| `loop` | forever |

In plain SVG, change the pace with the CSS variable `--rd-speed` (a duration multiplier): `style="--rd-speed:2"` makes it twice as slow, `0.5` twice as fast.

## Design

| Rule | Value |
| --- | --- |
| Grid | 24 × 24, 2 px safe margin |
| Stroke | 1.5 px (adjustable), round caps and joins |
| Corners | soft, radius 2.5 to 4 on containers |
| Signature | a small open corner at the top right of container shapes |
| Colour | none: strokes only, `currentColor` |
| Names | lowercase-kebab-case, the most common English word |

Full guide: [STYLE.md](STYLE.md).

## Library facts

| | |
| --- | --- |
| Icons | **1300** |
| Animated | **1300** |
| Categories | 98 |
| Average SVG | 309 bytes |
| All SVGs | 391.7 KB (1300 files) |
| `icons.json` | 385.4 KB (42.5 KB gzipped), Iconify format |
| `animations.json` | 1366.0 KB (125.3 KB gzipped) |
| Licence | MIT |
| Last updated | 2026-12-22 |

## What is in this repo

| Path | What it is |
| --- | --- |
| [`svg/`](svg) | 1300 static icons |
| [`svg-animated/`](svg-animated) | 1300 animated icons, one self-contained file each |
| `icons.json` | all icons in the [Iconify](https://iconify.design) format |
| `animations.json` | the animated drawing and CSS of each icon |
| [`docs/`](docs) | the images used on this page |
| [STYLE.md](STYLE.md), [MOTION.md](MOTION.md) | the drawing and the animation rules |

## All icons by category

| Category | Icons | Examples |
| --- | --- | --- |
| Starter | 12 | `home`, `search`, `user`, `sliders`, `mail`, … |
| Arrows and actions | 21 | `arrow-right`, `arrow-left`, `arrow-up`, `arrow-down`, `arrow-up-right`, … |
| Interface | 24 | `settings`, `filter`, `grid`, `list`, `window`, … |
| Files and media | 13 | `file`, `file-text`, `image`, `camera`, `video`, … |
| People and messages | 12 | `message`, `phone`, `send`, `at-sign`, `users`, … |
| Developer | 13 | `terminal`, `git-branch`, `package`, `database`, `server`, … |
| Time, security and more | 19 | `clock`, `history`, `unlock`, `shield`, `sun`, … |
| More arrows and tools | 19 | `arrow-up-left`, `arrow-down-left`, `arrow-down-right`, `arrow-left-right`, `arrow-up-down`, … |
| Forms and text | 16 | `check-square`, `toggle-right`, `toggle-left`, `bell-off`, `thumbs-up`, … |
| People, audio and video | 9 | `user-minus`, `user-check`, `user-circle`, `inbox`, `mic`, … |
| Files and shopping | 10 | `file-plus`, `folder-plus`, `folder-open`, `book-open`, `film`, … |
| Devices and code | 10 | `git-commit`, `git-merge`, `git-pull-request`, `plug`, `battery`, … |
| Weather, time and nature | 9 | `timer`, `hourglass`, `cloud-rain`, `snowflake`, `wind`, … |
| Places and objects | 12 | `building`, `car`, `plane`, `coffee`, `trophy`, … |
| AI, charts and more | 7 | `sparkles`, `bot`, `wand`, `activity`, `trending-down`, … |
| Layout and text formatting | 10 | `panel-right`, `panel-bottom`, `table`, `layout-dashboard`, `bold`, … |
| Communication and emotion | 8 | `message-square`, `mail-open`, `bell-ring`, `phone-call`, `rss`, … |
| Commerce and tickets | 5 | `truck`, `banknote`, `ticket`, `barcode`, `scan` |
| Health and people | 3 | `heart-pulse`, `pill`, `id-card` |
| Travel and places | 7 | `tent`, `mountain`, `umbrella`, `anchor`, `landmark`, … |
| Tech and connectivity | 11 | `bluetooth`, `cast`, `signal`, `wifi-off`, `mouse`, … |
| More weather | 4 | `cloud-snow`, `cloud-lightning`, `sunrise`, `sunset` |
| Food and fun | 6 | `utensils`, `cake`, `wine`, `dice`, `dumbbell`, … |
| Tools and time | 8 | `ruler`, `calculator`, `crop`, `magnet`, `flask`, … |
| Shapes and circle arrows | 11 | `circle`, `square`, `triangle`, `hexagon`, `arrow-up-circle`, … |
| Files and clipboard | 10 | `file-minus`, `file-check`, `file-x`, `folder-minus`, `folder-check`, … |
| Media controls | 9 | `play-circle`, `pause-circle`, `stop-circle`, `skip-forward`, `skip-back`, … |
| Marks and messages | 13 | `bell-plus`, `bell-minus`, `reply`, `forward`, `message-plus`, … |
| Nature, space and weather | 8 | `moon-star`, `tree-pine`, `sprout`, `waves`, `cloud-fog`, … |
| Travel, objects and fun | 16 | `cube`, `crown`, `gem`, `glasses`, `shirt`, … |
| More text and layout | 8 | `indent`, `outdent`, `pilcrow`, `superscript`, `subscript`, … |
| Finance and business | 5 | `coin`, `safe`, `scale`, `candlestick-chart`, `presentation` |
| Health and science | 3 | `dna`, `first-aid`, `test-tube` |
| Transport | 7 | `bike`, `ship`, `fuel`, `traffic-cone`, `signpost`, … |
| Office and learning | 3 | `notebook`, `newspaper`, `signature` |
| Devices and security | 6 | `shield-off`, `webcam`, `speaker`, `radio`, `tablet`, … |
| Nature, food and fun | 13 | `heart-off`, `medal`, `balloon`, `sparkle`, `fish`, … |
| Shapes and faces | 10 | `circle-dot`, `circle-slash`, `octagon`, `octagon-alert`, `diamond`, … |
| Symbols and text | 15 | `grip-vertical`, `grip-horizontal`, `equal`, `asterisk`, `tilde`, … |
| Big and line arrows | 12 | `arrow-big-up`, `arrow-big-down`, `arrow-big-left`, `arrow-big-right`, `arrow-up-to-line`, … |
| Communication and links | 10 | `mail-plus`, `mail-check`, `mail-x`, `message-square-plus`, `message-square-text`, … |
| Charts, data and files | 11 | `chart-area`, `scatter-chart`, `donut-chart`, `radar-chart`, `gauge`, … |
| Layout and frames | 5 | `kanban`, `gantt-chart`, `sliders-vertical`, `grid-3x3`, `frame` |
| Switched off | 3 | `star-off`, `bookmark-off`, `camera-off` |
| Home, music and sport | 6 | `door-closed`, `refrigerator`, `washing-machine`, `basketball`, `piano`, … |
| People and animals | 6 | `user-cog`, `user-search`, `person-standing`, `team`, `user-square`, … |
| Weather and nature | 5 | `cloud-sun`, `cloud-drizzle`, `sun-dim`, `droplets`, `tree-deciduous` |
| Tools and hardware | 10 | `nut`, `router`, `headset`, `flashlight`, `toolbox`, … |
| Money and shopping | 4 | `circle-dollar`, `euro`, `rupee`, `shopping-basket` |
| Squares and security | 8 | `shield-plus`, `shield-x`, `play-square`, `arrow-up-square`, `arrow-down-square`, … |
| Lists and folders | 4 | `list-plus`, `list-minus`, `folder-down`, `folder-up` |
| Messages and sharing | 6 | `message-x`, `message-check`, `message-minus`, `message-question`, `mail-minus`, … |
| Accessibility and text | 5 | `eye-closed`, `contrast`, `captions`, `languages`, `letter-a` |
| Currencies | 3 | `pound`, `yen`, `bitcoin` |
| Home and food | 8 | `sofa`, `microwave`, `glass-water`, `soup`, `cherry`, … |
| Math and code | 7 | `divide`, `plus-minus`, `not-equal`, `approx-equal`, `sqrt`, … |
| More marks | 3 | `sticker`, `bookmark-x`, `bookmark-minus` |
| Developer extras | 7 | `regex`, `variable`, `component`, `workflow`, `memory-stick`, … |
| Keys and devices | 5 | `option`, `backspace`, `space-key`, `devices`, `user-lock` |
| Cloud status | 4 | `cloud-check`, `cloud-x`, `cloud-plus`, `cloud-alert` |
| Clipboard, files and folders | 6 | `clipboard-x`, `clipboard-plus`, `file-search`, `file-warning`, `folder-search`, … |
| Security and access | 7 | `shield-check`, `lock-open`, `log-in`, `log-out`, `door-open`, … |
| Layout and workspace | 11 | `layout-grid`, `layout-list`, `panel-top`, `list-tree`, `sticky-note`, … |
| Creative tools | 4 | `brush`, `pipette`, `pen-tool`, `aperture` |
| Health, food and travel | 8 | `bandage`, `syringe`, `stethoscope`, `pizza`, `hamburger`, … |
| Home and science | 3 | `bath`, `cloud-moon`, `flask-conical` |
| Developer tools | 14 | `git-compare`, `server-off`, `database-plus`, `database-check`, `monitor-check`, … |
| Business and money | 12 | `badge-percent`, `badge-dollar-sign`, `stamp`, `building-2`, `factory`, … |
| Weather and landscape | 8 | `cloud-hail`, `thermometer-sun`, `thermometer-snowflake`, `tornado`, `haze`, … |
| Plants and animals | 12 | `flower`, `cactus`, `palm-tree`, `wheat`, `trees`, … |
| People and fun | 7 | `party-popper`, `radio-tower`, `message-circle-heart`, `football`, `binoculars`, … |
| Learning and time | 5 | `chalkboard`, `highlighter`, `stopwatch`, `calendar-clock`, `calendar-days` |
| More interface | 4 | `move-diagonal`, `fullscreen`, `scan-search`, `list-filter` |
| Edit and design | 8 | `eraser`, `paint-bucket`, `flip-horizontal`, `flip-vertical`, `square-dashed`, … |
| Phone and contacts | 8 | `phone-incoming`, `phone-outgoing`, `phone-missed`, `phone-off`, `contact`, … |
| Places and money | 8 | `piggy-bank`, `hospital`, `school`, `ambulance`, `map-pin-plus`, … |
| Body, nature and tech | 8 | `brain`, `tooth`, `bomb`, `skull`, `audio-lines`, … |
| Files, folders and dates | 15 | `file-audio`, `file-video`, `file-clock`, `file-pen`, `file-heart`, … |
| Media and badges | 8 | `image-minus`, `image-off`, `video-plus`, `badge-alert`, `badge-x`, … |
| Tech and layout | 9 | `binary`, `ethernet-port`, `wifi-low`, `battery-warning`, `panel-left-close`, … |
| Align, signal and symbols | 27 | `align-start-vertical`, `align-center-vertical`, `align-end-vertical`, `align-start-horizontal`, `align-center-horizontal`, … |
| Arrows, treats and sports | 26 | `arrow-up-right-circle`, `arrow-down-right-circle`, `arrow-down-left-circle`, `arrow-up-left-circle`, `arrow-up-right-square`, … |
| Copy, type and objects | 18 | `copy-check`, `copy-plus`, `copy-minus`, `copy-x`, `case-sensitive`, … |
| Arrows, shapes and devices | 19 | `arrow-up-from-line`, `arrow-down-from-line`, `arrow-left-from-line`, `arrow-right-from-line`, `arrow-down-to-dot`, … |
| Chevrons, panels and badges | 24 | `circle-chevron-up`, `circle-chevron-down`, `circle-chevron-left`, `circle-chevron-right`, `square-chevron-up`, … |
| Music, science and tools | 15 | `tie`, `hanger`, `drum`, `music-2`, `metronome`, … |
| Files, places and nature | 12 | `file-archive`, `file-diff`, `folder-code`, `folder-archive`, `castle`, … |
| Screens, marks and scans | 36 | `monitor-x`, `monitor-pause`, `monitor-stop`, `monitor-up`, `monitor-down`, … |
| Layouts, arrows and extras | 24 | `file-type`, `folder-ellipsis`, `folder-dot`, `folder-question`, `message-square-x`, … |
| Devices, dice and arrows | 30 | `pause-square`, `stop-square`, `chevrons-left-right`, `chevrons-right-left`, `corner-right-down`, … |
| Marks, charts and kitchen | 28 | `bell-x`, `bell-check`, `octagon-check`, `octagon-plus`, `triangle-plus`, … |
| Search, phone and off marks | 39 | `search-x`, `search-check`, `search-slash`, `search-code`, `phone-plus`, … |
| Hearts, stars, locks and homes | 22 | `heart-plus`, `heart-minus`, `heart-x`, `heart-check`, `star-plus`, … |
| Cards, gear and notes | 55 | `wallet-plus`, `wallet-minus`, `wallet-x`, `wallet-check`, `id-card-plus`, … |
| Alert, question and arrow marks | 67 | `clock-1`, `clock-2`, `clock-3`, `clock-4`, `clock-5`, … |
| Marks on devices and notes | 87 | `building-alert`, `building-question`, `building-arrow-up`, `building-arrow-down`, `hard-drive-alert`, … |
| Pins, clouds and more marks | 44 | `map-pin-alert`, `map-pin-question`, `map-pin-arrow-up`, `map-pin-arrow-down`, `map-pin-heart`, … |
| Home, kitchen and gear | 25 | `plate`, `cocktail`, `can`, `bed-single`, `lantern`, … |

<details>
<summary>Every icon name, by category</summary>

**Starter** (12)
`home` `search` `user` `sliders` `mail` `heart` `folder` `bell` `calendar` `download` `lock` `code`

**Arrows and actions** (21)
`arrow-right` `arrow-left` `arrow-up` `arrow-down` `arrow-up-right` `chevron-right` `chevron-left` `chevron-up` `chevron-down` `external-link` `refresh` `undo` `redo` `menu` `more-horizontal` `more-vertical` `close` `check` `plus` `minus` `expand`

**Interface** (24)
`settings` `filter` `grid` `list` `window` `sidebar` `eye` `eye-off` `bookmark` `star` `share` `link` `copy` `trash` `edit` `save` `upload` `info` `help` `alert-triangle` `alert-circle` `check-circle` `x-circle` `loader`

**Files and media** (13)
`file` `file-text` `image` `camera` `video` `music` `archive` `paperclip` `clipboard` `play` `pause` `stop` `volume`

**People and messages** (12)
`message` `phone` `send` `at-sign` `users` `user-plus` `login` `logout` `cart` `credit-card` `tag` `gift`

**Developer** (13)
`terminal` `git-branch` `package` `database` `server` `bug` `cpu` `globe` `cloud` `wifi` `key` `command` `braces`

**Time, security and more** (19)
`clock` `history` `unlock` `shield` `sun` `moon` `zap` `map-pin` `compass` `flag` `lightbulb` `layers` `pie-chart` `bar-chart` `trending-up` `briefcase` `book` `printer` `smile`

**More arrows and tools** (19)
`arrow-up-left` `arrow-down-left` `arrow-down-right` `arrow-left-right` `arrow-up-down` `chevrons-left` `chevrons-right` `chevrons-up-down` `repeat` `shuffle` `power` `move` `minimize` `zoom-in` `zoom-out` `plus-circle` `minus-circle` `download-cloud` `upload-cloud`

**Forms and text** (16)
`check-square` `toggle-right` `toggle-left` `bell-off` `thumbs-up` `thumbs-down` `pin` `scissors` `columns` `align-left` `align-center` `align-right` `type` `quote` `hash` `percent`

**People, audio and video** (9)
`user-minus` `user-check` `user-circle` `inbox` `mic` `mic-off` `video-off` `headphones` `megaphone`

**Files and shopping** (10)
`file-plus` `folder-plus` `folder-open` `book-open` `film` `wallet` `shopping-bag` `store` `receipt` `dollar-sign`

**Devices and code** (10)
`git-commit` `git-merge` `git-pull-request` `plug` `battery` `hard-drive` `monitor` `laptop` `smartphone` `qr-code`

**Weather, time and nature** (9)
`timer` `hourglass` `cloud-rain` `snowflake` `wind` `droplet` `flame` `thermometer` `leaf`

**Places and objects** (12)
`building` `car` `plane` `coffee` `trophy` `target` `rocket` `palette` `wrench` `award` `graduation-cap` `map`

**AI, charts and more** (7)
`sparkles` `bot` `wand` `activity` `trending-down` `bar-chart-horizontal` `line-chart`

**Layout and text formatting** (10)
`panel-right` `panel-bottom` `table` `layout-dashboard` `bold` `italic` `underline` `strikethrough` `heading` `list-checks`

**Communication and emotion** (8)
`message-square` `mail-open` `bell-ring` `phone-call` `rss` `frown` `meh` `laugh`

**Commerce and tickets** (5)
`truck` `banknote` `ticket` `barcode` `scan`

**Health and people** (3)
`heart-pulse` `pill` `id-card`

**Travel and places** (7)
`tent` `mountain` `umbrella` `anchor` `landmark` `bed` `bus`

**Tech and connectivity** (11)
`bluetooth` `cast` `signal` `wifi-off` `mouse` `keyboard` `tv` `watch` `file-code` `shield-alert` `battery-charging`

**More weather** (4)
`cloud-snow` `cloud-lightning` `sunrise` `sunset`

**Food and fun** (6)
`utensils` `cake` `wine` `dice` `dumbbell` `gamepad`

**Tools and time** (8)
`ruler` `calculator` `crop` `magnet` `flask` `calendar-check` `calendar-plus` `alarm-clock`

**Shapes and circle arrows** (11)
`circle` `square` `triangle` `hexagon` `arrow-up-circle` `arrow-down-circle` `arrow-right-circle` `arrow-left-circle` `plus-square` `minus-square` `x-square`

**Files and clipboard** (10)
`file-minus` `file-check` `file-x` `folder-minus` `folder-check` `clipboard-check` `clipboard-list` `sort-asc` `sort-desc` `user-x`

**Media controls** (9)
`play-circle` `pause-circle` `stop-circle` `skip-forward` `skip-back` `fast-forward` `rewind` `volume-x` `volume-1`

**Marks and messages** (13)
`bell-plus` `bell-minus` `reply` `forward` `message-plus` `bookmark-plus` `bookmark-check` `calendar-x` `cloud-off` `battery-low` `battery-full` `medical-cross` `infinity`

**Nature, space and weather** (8)
`moon-star` `tree-pine` `sprout` `waves` `cloud-fog` `rainbow` `atom` `planet`

**Travel, objects and fun** (16)
`cube` `crown` `gem` `glasses` `shirt` `route` `navigation` `locate` `train` `sailboat` `parking` `lamp` `luggage` `ghost` `beer` `cookie`

**More text and layout** (8)
`indent` `outdent` `pilcrow` `superscript` `subscript` `rows` `network` `focus`

**Finance and business** (5)
`coin` `safe` `scale` `candlestick-chart` `presentation`

**Health and science** (3)
`dna` `first-aid` `test-tube`

**Transport** (7)
`bike` `ship` `fuel` `traffic-cone` `signpost` `traffic-light` `steering-wheel`

**Office and learning** (3)
`notebook` `newspaper` `signature`

**Devices and security** (6)
`shield-off` `webcam` `speaker` `radio` `tablet` `vr-headset`

**Nature, food and fun** (13)
`heart-off` `medal` `balloon` `sparkle` `fish` `paw-print` `mushroom` `apple` `ice-cream` `egg` `bottle` `martini` `hammer`

**Shapes and faces** (10)
`circle-dot` `circle-slash` `octagon` `octagon-alert` `diamond` `pentagon` `rectangle` `angry` `surprised` `wink`

**Symbols and text** (15)
`grip-vertical` `grip-horizontal` `equal` `asterisk` `tilde` `corner-down-right` `corner-down-left` `corner-up-right` `corner-up-left` `text-cursor` `align-justify` `brackets` `parentheses` `sigma` `pi`

**Big and line arrows** (12)
`arrow-big-up` `arrow-big-down` `arrow-big-left` `arrow-big-right` `arrow-up-to-line` `arrow-down-to-line` `arrow-left-to-line` `arrow-right-to-line` `chevrons-up` `chevrons-down` `maximize-2` `minimize-2`

**Communication and links** (10)
`mail-plus` `mail-check` `mail-x` `message-square-plus` `message-square-text` `voicemail` `link-2` `unlink` `bell-dot` `reply-all`

**Charts, data and files** (11)
`chart-area` `scatter-chart` `donut-chart` `radar-chart` `gauge` `file-spreadsheet` `file-chart` `file-image` `file-lock` `file-down` `file-up`

**Layout and frames** (5)
`kanban` `gantt-chart` `sliders-vertical` `grid-3x3` `frame`

**Switched off** (3)
`star-off` `bookmark-off` `camera-off`

**Home, music and sport** (6)
`door-closed` `refrigerator` `washing-machine` `basketball` `piano` `disc`

**People and animals** (6)
`user-cog` `user-search` `person-standing` `team` `user-square` `cat`

**Weather and nature** (5)
`cloud-sun` `cloud-drizzle` `sun-dim` `droplets` `tree-deciduous`

**Tools and hardware** (10)
`nut` `router` `headset` `flashlight` `toolbox` `brick-wall` `lock-keyhole` `siren` `mouse-pointer` `square-pen`

**Money and shopping** (4)
`circle-dollar` `euro` `rupee` `shopping-basket`

**Squares and security** (8)
`shield-plus` `shield-x` `play-square` `arrow-up-square` `arrow-down-square` `arrow-left-square` `arrow-right-square` `check-check`

**Lists and folders** (4)
`list-plus` `list-minus` `folder-down` `folder-up`

**Messages and sharing** (6)
`message-x` `message-check` `message-minus` `message-question` `mail-minus` `share-up`

**Accessibility and text** (5)
`eye-closed` `contrast` `captions` `languages` `letter-a`

**Currencies** (3)
`pound` `yen` `bitcoin`

**Home and food** (8)
`sofa` `microwave` `glass-water` `soup` `cherry` `citrus` `backpack` `ring`

**Math and code** (7)
`divide` `plus-minus` `not-equal` `approx-equal` `sqrt` `function` `git-fork`

**More marks** (3)
`sticker` `bookmark-x` `bookmark-minus`

**Developer extras** (7)
`regex` `variable` `component` `workflow` `memory-stick` `terminal-square` `code-square`

**Keys and devices** (5)
`option` `backspace` `space-key` `devices` `user-lock`

**Cloud status** (4)
`cloud-check` `cloud-x` `cloud-plus` `cloud-alert`

**Clipboard, files and folders** (6)
`clipboard-x` `clipboard-plus` `file-search` `file-warning` `folder-search` `folder-lock`

**Security and access** (7)
`shield-check` `lock-open` `log-in` `log-out` `door-open` `badge-check` `fingerprint`

**Layout and workspace** (11)
`layout-grid` `layout-list` `panel-top` `list-tree` `sticky-note` `library` `package-check` `package-plus` `puzzle` `crosshair` `radar`

**Creative tools** (4)
`brush` `pipette` `pen-tool` `aperture`

**Health, food and travel** (8)
`bandage` `syringe` `stethoscope` `pizza` `hamburger` `cup-soda` `carrot` `car-front`

**Home and science** (3)
`bath` `cloud-moon` `flask-conical`

**Developer tools** (14)
`git-compare` `server-off` `database-plus` `database-check` `monitor-check` `container` `blocks` `bug-off` `file-json` `file-terminal` `shield-user` `scan-text` `package-x` `cloud-code`

**Business and money** (12)
`badge-percent` `badge-dollar-sign` `stamp` `building-2` `factory` `warehouse` `file-dollar` `target-arrow` `cart-plus` `cart-check` `cart-x` `receipt-check`

**Weather and landscape** (8)
`cloud-hail` `thermometer-sun` `thermometer-snowflake` `tornado` `haze` `mountain-snow` `volcano` `campfire`

**Plants and animals** (12)
`flower` `cactus` `palm-tree` `wheat` `trees` `feather` `bird` `butterfly` `turtle` `snail` `bee` `shell`

**People and fun** (7)
`party-popper` `radio-tower` `message-circle-heart` `football` `binoculars` `popcorn` `ice-cream-cone`

**Learning and time** (5)
`chalkboard` `highlighter` `stopwatch` `calendar-clock` `calendar-days`

**More interface** (4)
`move-diagonal` `fullscreen` `scan-search` `list-filter`

**Edit and design** (8)
`eraser` `paint-bucket` `flip-horizontal` `flip-vertical` `square-dashed` `pointer-click` `shapes` `spray-can`

**Phone and contacts** (8)
`phone-incoming` `phone-outgoing` `phone-missed` `phone-off` `contact` `image-plus` `images` `mails`

**Places and money** (8)
`piggy-bank` `hospital` `school` `ambulance` `map-pin-plus` `map-pin-off` `hotel` `church`

**Body, nature and tech** (8)
`brain` `tooth` `bomb` `skull` `audio-lines` `clapperboard` `satellite-dish` `sword`

**Files, folders and dates** (15)
`file-audio` `file-video` `file-clock` `file-pen` `file-heart` `file-question` `folder-clock` `folder-heart` `folder-pen` `folder-x` `calendar-minus` `calendar-search` `calendar-heart` `mail-search` `mail-warning`

**Media and badges** (8)
`image-minus` `image-off` `video-plus` `badge-alert` `badge-x` `badge-info` `volume-2` `pen-line`

**Tech and layout** (9)
`binary` `ethernet-port` `wifi-low` `battery-warning` `panel-left-close` `panel-left-open` `scan-face` `scan-eye` `archive-restore`

**Align, signal and symbols** (27)
`align-start-vertical` `align-center-vertical` `align-end-vertical` `align-start-horizontal` `align-center-horizontal` `align-end-horizontal` `move-horizontal` `move-vertical` `rotate-cw` `rotate-ccw` `repeat-1` `panel-right-close` `panel-right-open` `signal-low` `signal-medium` `signal-high` `list-x` `text-wrap` `less-than` `greater-than` `less-than-or-equal` `greater-than-or-equal` `slash` `spline` `circle-dashed` `badge-plus` `badge-minus`

**Arrows, treats and sports** (26)
`arrow-up-right-circle` `arrow-down-right-circle` `arrow-down-left-circle` `arrow-up-left-circle` `arrow-up-right-square` `arrow-down-right-square` `arrow-down-left-square` `arrow-up-left-square` `donut` `candy` `lollipop` `milk` `cupcake` `cooking-pot` `baseball` `bowling-ball` `tennis-ball` `golf` `chess-pawn` `chess-rook` `chevron-first` `chevron-last` `fold-vertical` `unfold-vertical` `fold-horizontal` `unfold-horizontal`

**Copy, type and objects** (18)
`copy-check` `copy-plus` `copy-minus` `copy-x` `case-sensitive` `case-upper` `case-lower` `heading-1` `heading-2` `bucket` `ladder` `fence` `circle-ellipsis` `square-ellipsis` `badge-question` `columns-3` `rows-3` `lamp-ceiling`

**Arrows, shapes and devices** (19)
`arrow-up-from-line` `arrow-down-from-line` `arrow-left-from-line` `arrow-right-from-line` `arrow-down-to-dot` `arrow-up-from-dot` `rectangle-vertical` `triangle-right` `parallelogram` `trapezoid` `ellipse` `cone` `cylinder` `sphere` `pyramid` `monitor-play` `smartphone-charging` `backslash` `diameter`

**Chevrons, panels and badges** (24)
`circle-chevron-up` `circle-chevron-down` `circle-chevron-left` `circle-chevron-right` `square-chevron-up` `square-chevron-down` `square-chevron-left` `square-chevron-right` `panel-top-close` `panel-top-open` `panel-bottom-close` `panel-bottom-open` `diamond-plus` `diamond-minus` `diamond-x` `octagon-x` `octagon-minus` `circle-percent` `lamp-floor` `book-marked` `map-pin-check` `map-pin-x` `square-slash` `square-dot`

**Music, science and tools** (15)
`tie` `hanger` `drum` `music-2` `metronome` `cassette-tape` `beaker` `orbit` `paint-roller` `popsicle` `road` `bridge` `stairs` `circle-small` `square-small`

**Files, places and nature** (12)
`file-archive` `file-diff` `folder-code` `folder-archive` `castle` `lighthouse` `tulip` `hexagon-plus` `hexagon-minus` `hexagon-x` `database-x` `database-minus`

**Screens, marks and scans** (36)
`monitor-x` `monitor-pause` `monitor-stop` `monitor-up` `monitor-down` `monitor-dot` `smartphone-x` `smartphone-check` `smartphone-plus` `smartphone-minus` `square-percent` `square-asterisk` `square-equal` `square-divide` `square-power` `square-parking` `circle-power` `circle-parking` `circle-equal` `circle-divide` `hexagon-check` `diamond-check` `octagon-pause` `pentagon-plus` `pentagon-minus` `pentagon-x` `pentagon-check` `shield-minus` `shield-ellipsis` `cloud-minus` `calendar-arrow-up` `calendar-arrow-down` `scan-barcode` `scan-qr-code` `scan-heart` `scan-check`

**Layouts, arrows and extras** (24)
`file-type` `folder-ellipsis` `folder-dot` `folder-question` `message-square-x` `message-square-check` `message-square-minus` `message-square-heart` `message-square-warning` `message-warning` `columns-4` `layout-panel-left` `layout-panel-top` `layout-template` `arrow-big-up-dash` `arrow-big-down-dash` `arrow-big-left-dash` `arrow-big-right-dash` `package-minus` `cart-minus` `map-pin-minus` `clipboard-minus` `badge-euro` `badge-yen`

**Devices, dice and arrows** (30)
`pause-square` `stop-square` `chevrons-left-right` `chevrons-right-left` `corner-right-down` `corner-right-up` `corner-left-down` `corner-left-up` `undo-2` `redo-2` `laptop-x` `laptop-check` `laptop-plus` `laptop-minus` `tablet-x` `tablet-check` `tablet-plus` `tablet-minus` `tv-x` `tv-check` `tv-plus` `tv-minus` `tag-plus` `tag-minus` `tag-x` `dice-1` `dice-2` `dice-3` `dice-4` `dice-6`

**Marks, charts and kitchen** (28)
`bell-x` `bell-check` `octagon-check` `octagon-plus` `triangle-plus` `triangle-minus` `triangle-x` `triangle-check` `square-sigma` `square-pi` `square-menu` `square-activity` `square-kanban` `chart-no-axes-column` `chart-no-axes-column-decreasing` `chart-no-axes-gantt` `arrow-down-narrow-wide` `arrow-up-wide-narrow` `circle-dot-dashed` `spoon` `fork` `knife` `file-eye` `video-minus` `panel-left-dashed` `panel-right-dashed` `panel-top-dashed` `panel-bottom-dashed`

**Search, phone and off marks** (39)
`search-x` `search-check` `search-slash` `search-code` `phone-plus` `phone-minus` `phone-x` `phone-check` `ticket-check` `ticket-x` `ticket-plus` `ticket-minus` `credit-card-plus` `credit-card-minus` `credit-card-x` `credit-card-check` `printer-check` `printer-x` `bluetooth-connected` `bluetooth-searching` `flag-triangle-right` `flag-triangle-left` `alarm-clock-check` `alarm-clock-plus` `alarm-clock-minus` `alarm-clock-x` `battery-plus` `milk-off` `wheat-off` `egg-off` `nut-off` `monitor-off` `tv-off` `smartphone-off` `laptop-off` `tablet-off` `diamond-percent` `hexagon-pause` `pentagon-pause`

**Hearts, stars, locks and homes** (22)
`heart-plus` `heart-minus` `heart-x` `heart-check` `star-plus` `star-minus` `star-x` `star-check` `lock-plus` `lock-minus` `lock-x` `lock-check` `home-plus` `home-minus` `home-x` `home-check` `battery-minus` `battery-x` `battery-check` `droplet-off` `leaf-off` `tag-check`

**Cards, gear and notes** (55)
`wallet-plus` `wallet-minus` `wallet-x` `wallet-check` `id-card-plus` `id-card-minus` `id-card-x` `id-card-check` `briefcase-plus` `briefcase-minus` `briefcase-x` `briefcase-check` `building-plus` `building-minus` `building-x` `building-check` `hard-drive-plus` `hard-drive-minus` `hard-drive-x` `hard-drive-check` `cpu-plus` `cpu-minus` `cpu-x` `cpu-check` `book-plus` `book-minus` `book-x` `book-check` `notebook-plus` `notebook-minus` `notebook-x` `notebook-check` `sticky-note-plus` `sticky-note-minus` `sticky-note-x` `sticky-note-check` `newspaper-plus` `newspaper-minus` `newspaper-x` `newspaper-check` `receipt-plus` `receipt-minus` `receipt-x` `camera-plus` `camera-minus` `camera-x` `camera-check` `image-x` `image-check` `video-x` `video-check` `monitor-plus` `monitor-minus` `printer-plus` `printer-minus`

**Alert, question and arrow marks** (67)
`clock-1` `clock-2` `clock-3` `clock-4` `clock-5` `clock-6` `clock-7` `clock-8` `clock-9` `clock-10` `clock-11` `cloud-download` `cloud-upload` `shield-question` `shield-arrow-up` `shield-arrow-down` `bookmark-alert` `bookmark-question` `bookmark-arrow-up` `bookmark-arrow-down` `folder-alert` `file-alert` `clipboard-alert` `clipboard-question` `clipboard-arrow-up` `clipboard-arrow-down` `calendar-alert` `message-square-alert` `message-square-question` `message-square-arrow-up` `message-square-arrow-down` `hexagon-alert` `hexagon-question` `hexagon-arrow-up` `hexagon-arrow-down` `diamond-alert` `diamond-question` `diamond-arrow-up` `diamond-arrow-down` `octagon-question` `octagon-arrow-up` `octagon-arrow-down` `pentagon-alert` `pentagon-question` `pentagon-arrow-up` `pentagon-arrow-down` `heart-alert` `heart-arrow-up` `heart-arrow-down` `lock-alert` `lock-arrow-up` `lock-arrow-down` `home-alert` `home-arrow-up` `home-arrow-down` `wallet-alert` `wallet-question` `wallet-arrow-up` `wallet-arrow-down` `id-card-alert` `id-card-question` `id-card-arrow-up` `id-card-arrow-down` `briefcase-alert` `briefcase-question` `briefcase-arrow-up` `briefcase-arrow-down`

**Marks on devices and notes** (87)
`building-alert` `building-question` `building-arrow-up` `building-arrow-down` `hard-drive-alert` `hard-drive-question` `hard-drive-arrow-up` `hard-drive-arrow-down` `book-alert` `book-question` `book-arrow-up` `book-arrow-down` `book-heart` `book-search` `notebook-alert` `notebook-question` `notebook-arrow-up` `notebook-arrow-down` `notebook-heart` `notebook-search` `sticky-note-alert` `sticky-note-question` `sticky-note-arrow-up` `sticky-note-arrow-down` `sticky-note-heart` `sticky-note-search` `newspaper-alert` `newspaper-question` `newspaper-arrow-up` `newspaper-arrow-down` `receipt-alert` `receipt-question` `receipt-arrow-up` `receipt-arrow-down` `camera-alert` `camera-question` `camera-arrow-up` `camera-arrow-down` `image-alert` `image-question` `image-arrow-up` `image-arrow-down` `video-alert` `video-question` `video-arrow-up` `video-arrow-down` `monitor-alert` `monitor-question` `monitor-arrow-up` `monitor-arrow-down` `monitor-heart` `monitor-search` `smartphone-alert` `smartphone-question` `smartphone-arrow-up` `smartphone-arrow-down` `smartphone-heart` `smartphone-search` `tablet-alert` `tablet-question` `tablet-arrow-up` `tablet-arrow-down` `tablet-heart` `tablet-search` `tv-alert` `tv-question` `tv-arrow-up` `tv-arrow-down` `tv-heart` `tv-search` `laptop-alert` `laptop-question` `laptop-arrow-up` `laptop-arrow-down` `laptop-heart` `laptop-search` `ticket-alert` `ticket-question` `ticket-arrow-up` `ticket-arrow-down` `clipboard-heart` `clipboard-search` `message-square-search` `bookmark-heart` `bookmark-search` `shield-heart` `shield-search`

**Pins, clouds and more marks** (44)
`map-pin-alert` `map-pin-question` `map-pin-arrow-up` `map-pin-arrow-down` `map-pin-heart` `map-pin-search` `cloud-question` `cloud-heart` `cloud-search` `battery-alert` `hexagon-heart` `hexagon-search` `diamond-heart` `diamond-search` `octagon-heart` `octagon-search` `pentagon-heart` `pentagon-search` `home-heart` `home-search` `lock-heart` `lock-search` `wallet-heart` `wallet-search` `id-card-heart` `id-card-search` `briefcase-heart` `briefcase-search` `building-heart` `building-search` `hard-drive-heart` `hard-drive-search` `camera-heart` `camera-search` `image-heart` `image-search` `video-heart` `video-search` `newspaper-heart` `newspaper-search` `receipt-heart` `receipt-search` `ticket-heart` `ticket-search`

**Home, kitchen and gear** (25)
`plate` `cocktail` `can` `bed-single` `lantern` `candle` `fire-extinguisher` `shovel` `kettlebell` `life-buoy` `vinyl` `oven` `radiator` `light-switch` `hat` `necklace` `bookshelf` `wardrobe` `desk` `faucet` `mirror` `handbag` `paper-bag` `toaster` `soccer-ball`

</details>

## Contribute

**Want an icon that is not here?** [Request it](https://rdicons.vimalbhatt.com/request-icon) (or [open an icon request](../../issues/new?template=icon-request.yml) directly) and press 👍 on the requests you want: the most voted ones are drawn next, and every new icon comes with its own animation. Found an icon that looks off? [Open an issue](../../issues) with the name and a sketch or reference, and keep to [STYLE.md](STYLE.md). The icons are generated from a private source, so accepted changes are applied there and published here. Pull requests that improve the documentation are welcome.

## Roadmap

- Figma Community listing (the plugin is in review)
- a VS Code extension and a project icon audit in the command line
- more icons, driven by what people ask for ([request one](https://rdicons.vimalbhatt.com/request-icon))

## License

MIT. Use the icons in personal and commercial projects, no attribution needed.

Made for [rdicons](https://rdicons.vimalbhatt.com).

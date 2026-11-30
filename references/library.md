# Library

Eight pages of numbered specimens in `library/`: buttons, motion, scroll, physics, heroes, type, layouts and textures. Each specimen is one working mechanism to re-cut into a design, not a component to drop in.

## How to use it

- **Roll, don't choose.** `python3 scripts/roll.py --library buttons` (or `motion`, `scroll`, `physics`, `heroes`, `type`; `--count N` for a batch, never repeating). Picking by taste lands on the same few favourites every time.
- **Some options name their specimen.** A rolled reading direction, texture or motion can name one (`library/layouts.html#lay-03`); open that one. Every page can be rolled like the others too.
- **One per page per design.** A design takes at most one specimen from each page, and never the same specimen twice in a batch.
- **Re-cut it.** Change the copy, colours and type to the product's own until it reads as part of that page. The sample products, words and figures in the specimens are placeholders.
- **Copy three parts.** The specimen's `<article>`, its CSS block (every rule starts with its `#id`, under a `/* id Name */` comment) and its JS block (`// id Name`, one `{ }` block). Take its font family from the page's Google Fonts link. The gallery shell around the specimens is not part of any of them.

Every specimen works by keyboard with a visible focus ring, respects `prefers-reduced-motion`, fits a 390px phone, and labels its sample figures as samples. Keep all of that when you re-cut it.

## Buttons (`library/buttons.html`)

| id | Name | Use it when | Change before use | Font |
|---|---|---|---|---|
| btn-01 | Rubber stamp | An approve or sign-off should feel final | Stamp word, ink and paper colours | Bowlby One SC |
| btn-02 | Ticket stub | Claiming a seat or an RSVP, one time | Ticket words, colours, fine print | Rye |
| btn-03 | Pull chain | A two-state toggle (dark mode, a feature on or off) | Room colours, tag word, lamp | Train One |
| btn-04 | Keycap | An action with a shortcut worth teaching; fires on its key too | Legend, shortcut letter, cap and plate colours | Mochiy Pop One |
| btn-05 | Wax seal | Opening an invitation, a result or a reveal | Wax colour, monogram, letter copy | Fascinate Inline |
| btn-06 | Fuse | A destructive action: hold to confirm, or click twice | Action word, hold time, colours | Londrina Solid |
| btn-07 | Price tag | Add to bag on a shop for physical goods | Tag copy, twine, cloth | Gochi Hand |
| btn-08 | Split-flap | A booking or check-in status that changes | Two words of the same length, colours | Martian Mono |
| btn-09 | Elevator call | Joining a queue, a waitlist or a callback | Floors, LED colour, panel; label the countdown as sample | Zen Dots |
| btn-10 | Sticker peel | Revealing a code or a reward | Sticker colour and copy, the hidden code | Bagel Fat One |
| btn-11 | Ballot mark | A vote or a one-of-several choice; works without JS | Options, paper, pencil colour | Courier Prime |
| btn-12 | Safety cover | Publish or go live in two deliberate steps | Action word, stripes, panel | Saira Stencil One |
| btn-13 | Signature | Sign up or agree, where signing is the honest metaphor | Signed words, ink, terms line | Reenie Beanie |
| btn-14 | Tally | An upvote or like counter | Board and chalk colours, label, cap | Sedgwick Ave Display |
| btn-15 | Zipper | A details disclosure on a fashion or outdoor product | Fabric and lining colours, label, copy | Potta One |
| btn-16 | Piano keys | A segmented choice with an interlock; works without JS | Options, body colour, key count | Krona One |
| btn-17 | Embroidered patch | A join or follow toggle | Word, thread and canvas colours | Shrikhand |

## Motion (`library/motion.html`)

One-shots start when they scroll into view and have a Replay button. Scroll-driven ones use CSS scroll timelines with a JS fallback for browsers without them. Loops run only on screen and can be paused.

| id | Name | Use it when | Change before use | Font |
|---|---|---|---|---|
| mo-01 | Odometer | A running total should feel counted by a machine | From and to values, unit line, drum colours | Chakra Petch |
| mo-02 | Split-flap headline | A headline changes with the time or season | The lines (two rows of up to 12 characters), colours | Antonio |
| mo-03 | Letterpress proof | A short statement should look pressed into paper | Words, two inks, paper | Ultra |
| mo-04 | Gravity pile | One sentence carries the page with weight | Words (5 to 10), block colours, gravity | Erica One |
| mo-05 | Pen plotter | An image should arrive the way it was made | Paths, inks, pen speed | Major Mono Display |
| mo-06 | Line boil | Hand-drawn warmth that never sits still | Drawing, wobble scale | Shantell Sans |
| mo-07 | Axis wave | A headline changes character as you scroll past | Line, axis values | Recursive |
| mo-08 | Aperture iris | A photo revealed the way a camera takes it | The image, blade count, ring markings | Syncopate |
| mo-09 | Tri-vision billboard | Three short messages share one spot | Three panels, slat count, interval | Black Han Sans |
| mo-10 | Thermal receipt | An order or a price total is the proof | Line items and amounts (they must add up), shop line | Anonymous Pro |
| mo-11 | Flipbook | Scrolling should step through a process | Frame drawing, frame count, pencil colour | Fredericka the Great |
| mo-12 | Word swap | Two plans can be said with the same words | Both sentences (same words; the self-check compares them) | Gloock |
| mo-13 | Ink bloom | A section should open slowly and quietly | Drops, ink and paper colours, copy | Young Serif |
| mo-14 | Dither dissolve | A product shot has two states (day and night, before and after) | Drawings or images, palettes, captions | Familjen Grotesk |
| mo-15 | Tear-off calendar | A countdown where each day is a step | Pages (dates and lines), colours | Chonburi |
| mo-16 | CRT power-on | A schedule or anything live should switch on | Screen copy, phosphor colours, axis values | Sixtyfour |
| mo-17 | Clock wipe | A service changes state at set times | Both faces, tick count, hand colour | Old Standard TT |
| mo-18 | Darkroom print | An image should develop rather than appear | The image (in grey tones), safelight tint | Poiret One |
| mo-19 | Fold-out leaflet | A guide or a route should unfold panel by panel | Four panels, fold angle | Tenor Sans |

## Scroll (`library/scroll.html`)

Each one pins a frame inside a tall track and reads progress and speed from the page's own scroll; none takes over the wheel. Speed effects spring back flat when scrolling stops. Reduced motion shows the finished, legible state.

| id | Name | Use it when | Change before use | Font |
|---|---|---|---|---|
| scr-01 | Page tilts into a floor | A programme, agenda or long index should feel like ground you travel over | The sections, the tilt angle, the floor and sky colours | Michroma |
| scr-02 | Genie pinch | A long list of items should feel physical and a little playful | The cards, the pinch depth, the spring | Caprasimo |
| scr-03 | Turn the object, swap the label | One product comes in several versions (flavours, editions, sizes) | The object's faces, the labels, the number of turns | Limelight |
| scr-04 | Tunnel to warp speed | A big archive or schedule should feel like a place you fly through | What the panels show, the ring count, how far speed stretches them | Tektur, wdth |
| scr-05 | Line to full screen | One section deserves an entrance: an opening, a launch, a reveal | The two sections, the slot's start size, where it opens | Italiana |
| scr-06 | Tilted cylinder | A set of 8 to 12 things of equal weight (a menu, a range, a team) | The cards, the tilt, the drum radius | Gluten |
| scr-07 | Cursors build the page | A collaborative or multiplayer tool should show people making the thing together | The blocks, the names (invented, labelled as samples), the cursor colours | Chivo Mono |
| scr-08 | Elastic lag | A catalogue grid should feel loose and alive without moving on its own | The items, the stiffness per column, the largest lag | League Gothic |
| scr-09 | Speed bends the type | Speed is the product (delivery, transport, sport) | The line, the width range, the lean | Mona Sans, wdth |
| scr-10 | Sundial shadows | A quiet page (a firm, a bank, an archive) should mark time passing without moving its words | The shadow colour and length, the sun's path | Castoro |

## Physics (`library/physics.html`)

Canvas scenes pushed by the cursor, a finger or the keys, on a fixed timestep. Each loop stops at rest, off screen and in a hidden tab. Under reduced motion every action lands in one step.

| id | Name | Use it when | Change before use | Font |
|---|---|---|---|---|
| phy-01 | Liquid reveal | The product takes one layer off another: a stripper, a cleaner, a restorer, any before and after | Both surfaces, the brush size, how fast it heals | Instrument Serif |
| phy-02 | Knock them around | The product is a pile of small physical things: parts, sweets, tiles, toys | The parts, their finishes, gravity and bounce | IBM Plex Sans Condensed |
| phy-03 | Particle scatter | The product is made of something fine: flour, sand, pollen, data points, a crowd | The word or shape, the grain colour, the push and the spring | Alfa Slab One |
| phy-04 | Hanging sign | A shop, a pub or a workshop has opening hours worth a sign | The sign's words and board, rope length, the bracket | Grenze Gotisch |
| phy-05 | String curtain | Something sits behind a doorway: a back room, a members' area, a launch | The materials on offer (glass beads, ball chain, PVC strips, linen ribbons, timber beads), their colours and weights, what is behind it | Gilda Display |
| phy-06 | Water ripple | Water, glass or anything seen through a surface: a pool, a spa, a drink | What lies under the water, the damping, the drop size | Federo |
| phy-07 | Falling sand | Time, quantity or filling up is the story: a timer, a quota, a deadline | The vessel's shape, grain colours, how much it holds, what the reading counts | Albert Sans |
| phy-08 | Flock | A crowd, a community or a migration is the product, and the logo should arrive the way they do | The creatures, the mark they form, where they roost, the flocking weights | Fanwood Text |
| phy-09 | Iron filings | A quiet page for engineering, sensing or anything with a field; moving the magnet pulls the filings into the logo | The logo, the mark length and spacing, the field's reach | Schibsted Grotesk |
| phy-10 | Toss the cards | A handful of short things to browse: postcards, recipes, products, team notes | The card copy and size, the table, friction | Yeseva One |
| phy-11 | Balance scale | Two plans or two choices are weighed against each other | What each pan holds, the prices, the tilt scale | Brygada 1918 |
| phy-12 | Rubber-band list | A quiet list or timetable should feel physical without moving on its own | The rows, the stretch limit, the spring | Atkinson Hyperlegible |

## Heroes (`library/heroes.html`)

Each hero is built for a different sample product, named small inside it. Its headline is an `h3` in the gallery; make it the page's `h1`.

| id | Name | Use it when | Change before use | Fonts |
|---|---|---|---|---|
| hero-01 | Fill-in sentence | The value is a sum of the visitor's own numbers | Sentence, blanks, formula, the sample assumption | Young Serif, Sometype Mono |
| hero-02 | Front page | The product makes something fresh every day, or has real news | Masthead, ears, folio line, story; never borrow a real paper's name | Libre Caslon Display and Text |
| hero-03 | Proof divider | The product turns a clumsy version into a good one | Both sentences, the editor's marks | Newsreader |
| hero-04 | Exploded view | An object or service with parts worth naming | Drawing, callout positions, parts list, prices | Zilla Slab Highlight, Overpass Mono |
| hero-05 | Crossword | The idea fits in a handful of short words | Answers, clues, grid | Alegreya SC, Abhaya Libre |
| hero-06 | Tape measure | The product works to a measurement the visitor knows | Unit, range, scale, what the reading prices | Sedan SC, Bevan |
| hero-07 | Local sky | The product is used at different times of day | The four lines, bucket hours, band colours | Corben |
| hero-08 | Venn overlap | The product lives where two things meet | Circle labels, inks, headline | Coustard |
| hero-09 | Dictionary entry | The product's name is a word you can define | Headword, pronunciation, senses, origin, thumb tab | Gelasio |
| hero-10 | Sampler | Domestic, slow or handmade products | Motto (add letters to the 5×7 table), motifs, threads | Calistoga |
| hero-11 | Sheet music | Voice, sound or rhythm | Lyric, melody, tempo; keep four beats a bar | Vollkorn SC |
| hero-12 | Tide chart | A changing level becomes a yes or no | Terrain, contour levels, slider unit, the question | Shippori Mincho |
| hero-13 | Transit line | A run of steps with times | Stops, times, line name and colour | Lexend Zetta |

## Type (`library/type.html`)

Each specimen's caption names the font's axes, licence (all OFL) and the local fallback, and says what is lost offline.

| id | Name | Use it when | Change before use | Font and axes |
|---|---|---|---|---|
| type-01 | Melting year | A year or a trend is the story | The word, the year span, what drives it | Climate Crisis, YEAR |
| type-02 | Chart in a sentence | A chart belongs inside prose | Sentence, values (real or marked sample) | Linefont, wdth wght |
| type-03 | Waveform from typing | Voice, audio or messaging | The mapping (real peaks beat letters), colours | Wavefont, ROND wght |
| type-04 | Tilt with the pointer | A shopfront, venue or opening-hours page | Words, colour, axis limits | Tilt Prism, XROT YROT |
| type-05 | Inkjet element shapes | Logistics, packing, anything stamped on a crate | Lot-code format, shape, crate colour | Handjet, ELSH ELGR |
| type-06 | Scannable label | Tickets, labels, inventory | Where the code comes from; test with a scanner | Libre Barcode 39 Text |
| type-07 | Pixel-snapped weave | Textiles, crafts, heritage goods | Words, ground and thread colours | Jacquard 24 |
| type-08 | Microscope loupe | Biology, labs, food science | Line, stain colours, lens size and zoom | Rubik Microbe |
| type-09 | Bus vinyl cut by scroll | Transport, street culture, long pages | Words, stripe colours, scroll range | Danfo, ELSH |
| type-10 | Palette cycle | Events, kids, festivals | Palettes kept, override colours | Honk, MORF SHLN (colour font) |
| type-11 | Keystroke burst | A playful input that answers every key | Burst colour, decay speed, start word | Kablammo, MORF |
| type-12 | Copy of a copy | Archives, zines, reprints | Words, paper colour, generation mapping | Workbench, BLED SCAN |
| type-13 | Dot-matrix clock | Transit, live status, where "now" is the content | Data source, what drives the dots | Doto, ROND wght |
| type-14 | Copybook ruling | Education, practice apps | Line, Playwrite country, ink and rule colours | Playwrite DE Grund, wght |
| type-15 | Click to unredact | Investigations, privacy, reveals | Memo text, which words hide | Flow Block |
| type-16 | Set in 1640 | History, publishing, letterpress | Text, rubric colour; keep the long-s rule | IM Fell English |
| type-17 | Layered sign | Signage, food, nightlife | Word, four layer colours | Bungee, Shade, Inline, Outline |
| type-18 | Light and dark glaze | Luxury, theatre, light and dark sections | Line, palette per section, width | Kalnia Glaze, wdth wght (colour font) |
| type-19 | Vertical shop sign | Japanese or vertical headlines | Copy, real hours, the seal | Dela Gothic One |
| type-20 | Text on a spiral | Manifestos, menus, slow reads | Text, turns, offset range | Ojuju, wght |

## Layouts (`library/layouts.html`)

One working skeleton per loud reading direction, in the roll table's order. Build the page on the one the design rolled: it already handles phones, keyboards and reduced motion.

| id | Name | Use it when | Change before use | Font |
|---|---|---|---|---|
| lay-01 | Sideways scroll | The design reads horizontally only | The panels, their width, the snap points | Archivo Black |
| lay-02 | One screen, swapped in place | The page is one screen and never scrolls | The tabs and panels, the swap | Rubik Mono One |
| lay-03 | Columns right to left | The design reads in vertical columns, top to bottom, right to left | The copy, the column height, upright numbers | Zen Old Mincho |
| lay-04 | Bottom to top | The design reads from the bottom up | The entries and the start marker | Kode Mono |
| lay-05 | Zoom to read | Each level of the page is a closer look | The levels and the words that zoom | Abril Fatface |
| lay-06 | Drag-around surface | The page is a 2D surface you move around | The plane size and what sits on it | Cabin Sketch |
| lay-07 | Opposite halves | The two halves of the screen scroll in opposite directions | The two columns' content | Anton |
| lay-08 | Ring | The content is read around a circle | The sections and the ring size | Cinzel |
| lay-09 | Slope | Content is laid on a diagonal | The blocks and the slope | Righteous |
| lay-10 | Book | The page turns like a book | The pages and the paper | Libre Baskerville |

## Textures (`library/textures.html`)

Pure CSS, SVG filters and canvas, no image files. The texture trait names the specimen to open; quiet "Letterpress bite" points to `library/motion.html#mo-03` and loud "Guilloché and microtext" to `elements/security-print.html`.

| id | Name | Use it when | Change before use | Font |
|---|---|---|---|---|
| tex-01 | Halftone | Print dots should shade a shape or a photo | The dot size, the ink, what is shaded | Lilita One |
| tex-02 | Scanlines | A screen, a terminal or anything live should glow like a CRT | The phosphor colour, line spacing, the copy | VT323 |
| tex-03 | Paper and torn edge | The page should feel like paper: grain alone, or grain with a torn edge | Grain strength, paper colour, which edge tears | Cutive Mono |
| tex-04 | RGB split | A glitch should split one headline, not the whole page | The word, the offset, the two channel colours | Teko |
| tex-05 | Hand-drawn border | Borders should look drawn by hand | Wobble scale, line colour and weight | Patrick Hand |
| tex-06 | Dither | A gradient or a picture should step in pixels, like an old screen or a riso print | The two colours, the pixel size, what is drawn | Pixelify Sans |
| tex-07 | Engraved hatching | Shading should look engraved, like a banknote portrait or a catalogue plate | Line angle and spacing, the shape it shades | Rozha One |
| tex-08 | Crop marks | The page should look like a print proof (publishing, printers, packaging) | The bleed, the colour bar, the slug line | Azeret Mono |
| tex-09 | Baseline grid | A quiet page should show its rigour: every line on a shared baseline | The line height and the copy | Source Serif 4 |
| tex-10 | Blind emboss | A seal or monogram should be pressed into the paper with no ink | The mark, the paper colour, the light angle | Marcellus SC |
| tex-11 | Duotone | The product's own photos should share the page's two colours | The two colours and the image | Archivo Narrow |

## Watch out

- **Fonts.** Every page loads its faces from Google Fonts, and offline previews fall back to system fonts and lose the idea. Self-host the font for anything that ships. Colour fonts (Honk, Kalnia Glaze) need a browser with COLRv1 support and draw flat without it.
- **Claims.** A barcode, a countdown or a counter is a claim: make it real or label it as sample. Test type-06 with a scanner before shipping.
- **Hold and drag.** The fuse, pull chain, zipper and price tag have click and keyboard equivalents; keep them when you re-cut. hero-03 and hero-06 lay an invisible range input over the artwork: test them on a real phone.
- **Scroll boxes.** lay-01, lay-06 and lay-07 take over scrolling inside a box. In a real page give the box the viewport, and keep plain links to every section.
- **Texture under text.** A texture never sits at full strength under body text; check contrast on the textured ground. SVG turbulence and `contrast()` filters repaint, so keep them on fixed areas, not the whole scrolling page. tex-10 is decorative only: the readable line beside it carries the words.
- **Scroll scenes.** Each scroll specimen pins a frame inside a tall track. In a real page the track is the section, sized in `svh` so a phone's address bar doesn't make it jump. None of them takes over the wheel; keep it that way, and keep plain links to every section.
- **Physics loops.** A physics specimen runs a loop only while something moves and stops at rest, off screen or in a hidden tab. Keep that when you re-cut it, and test drags on a real phone: a canvas that captures every touch traps the page.
- **Sound.** hero-09 speaks the headword and hero-11 plays its melody, only when the visitor presses their button. Never autoplay.

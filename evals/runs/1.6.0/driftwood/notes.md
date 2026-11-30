# Driftwood: three designs (AntiDesign 1.6.0)

Brief: Driftwood, an open-source command-line tool for database migrations (`drift plan`, `drift apply`, `drift undo`; Postgres, MySQL, SQLite; MIT). Driftwood Cloud is free for 3 projects; Team is $20 per seat a month. The brief says to expect loud. SQL Server support (beta) is gated and is never mentioned: a grep of all three files for "SQL Server", "MSSQL", "beta" and "Microsoft" finds nothing.

## Batch decisions

- **Tone.** All three are loud, because the brief asks for loud. SKILL.md's rule that a batch of three needs one design in the other tone sits in the "Otherwise" clause, which covers the case where no tone was asked for, so I didn't apply it. That is a judgement call: a stricter reading would make one design quiet.
- **Moves.** Design 1 uses Roll (5). Design 2 uses Borrow a movement (4). Design 3 uses Become a domain artifact (3). Each design has its own move.
- **Brand.** Driftwood has no logo, colours or typefaces, so nothing is locked and no roll used `--keep`.
- **Library and elements.** The roll for design 1 named `library/layouts.html#lay-02` and `library/textures.html#tex-05`. I opened both and re-cut them: lay-02's tabs became channel links, and tex-05's wobble filter carries hazard-yellow labels. No other specimen or element was used, so no `--library` roll was needed.
- **Shared figures.** The only sample sum is the same in every design: 5 seats × $20 = $100 a month, labelled illustrative. Each page asserts it when it loads.
- **Truth.** What each command does is inferred from its name only ("plan the migration", "apply it", "undo it"). The pages add no features, figures, people, logos or install commands beyond the brief. The download and Cloud links (`#download`, `#cloud`) are placeholders because the brief gives no URLs, and they go nowhere.
- **Uniqueness across the batch.** Reading directions: one screen, sideways, bottom to top. Type: Comic Neue/Times; ransom letters, Special Elite and Permanent Marker; Doto and Barlow Condensed. The ransom letters exclude Times and Comic. Colour: hazard yellow; black and white; aubergine, mint and green. Pricing: a menu; one sentence; billing-record cards. Motion: a counter; a paste-up spring; a keypunch. Two near-overlaps are worth flagging. Designs 1 and 2 both use a lot of black. Design 1's wobbly borders and design 2's handwritten arrows both look hand-drawn.
- **Checks run.** Each design was screenshotted at 1280×800 and 390×844 in headless Chrome, including interaction states. Each was also loaded with reduced motion and with JavaScript off. The console was clean every time, and every load-time assert passed. I made skeleton copies with `scripts/skeleton.py`, screenshotted them at both widths and deleted them.

---

## Design 1: "The Driftwood Collection" (`design-1.html`)

**Tone and move:** loud, Roll.

**Roll output** (`python3 scripts/roll.py --count 1 --tone loud`):

```
Design 10463754551  (loud; drawn: 46736583982 50763318757 52015470240 10463754551 04229730695 96420999056)
  Reading direction: One screen, no scroll; content swaps in place (library/layouts.html#lay-02)
  Layout: Blocks sized by the product's own numbers
  Navigation: Channel numbers you flip through
  Hero: A quiz
  Components: Specimens pinned on one big board
  Type: Comic Neue against Times
  Colour: Hazard yellow and black
  Texture: Wobbly hand-drawn borders (library/textures.html#tex-05)
  Pricing: A menu with prices
  Voice: Museum wall labels
  Motion: A number counting
```

The page is a museum board in hazard tape. Five of Driftwood's own numbers hang on it, and each block's area is drawn to its number: Team $20, then 3 commands, 3 databases and 3 free Cloud projects. The CLI costs $0, so its block has no area at all and it is the seam its tag hangs on. Visitors guess each number, and the blocks' sizes are the hint. Seven TV channels swap the wall label in place.

| Trait | Kept / broken / locked | What it became |
|---|---|---|
| Reading direction | Broken | One 100svh screen that never scrolls. Seven channels swap in place, and the label area scrolls inside itself only if it overflows. |
| Layout | Broken | A treemap computed from the numbers: 20 + 3 + 3 + 3 + 0 = 29 units. The $0 exhibit has no area. |
| Navigation | Broken | A tuner box with CH − / CH +, seven numbered channel links and number keys 1–7. There is no top bar and no footer. |
| Hero | Broken | A quiz with three answers per exhibit and "Show the answer" or "Skip the quiz" to get past it. The title is a museum label pinned to the board, not an eyebrow, headline, subhead and buttons. |
| Components | Broken | Specimens pinned to one board with pins and paper tags. Each wall label stays covered until you answer. |
| Type | Broken | Comic Neue against Times, set the stranger way round. Comic Neue carries every display line (h1, questions, numbers, prices) and Times carries the reading, so the shape is a sans display over serif text. |
| Colour | Broken | Hazard yellow and black, plus white label paper. There is no signal colour; wrong answers are struck through. |
| Texture | Broken | tex-05's feTurbulence wobble on every line, inside a hazard-stripe frame. No shadows. |
| Pricing | Broken | The café menu. Courses run in one column (To start, Main, For the table), with a seats stepper whose total counts up. |
| Voice | Broken | Museum wall labels: title, medium line, description and credit line. |
| Motion | Broken | Revealed numbers count up from 0, and the café total counts to each new value. |

Kept: 0.

**Could not check:** real phones and touch, since all testing was in headless Chrome emulation. Safari and Firefox, including container-query units on the block numbers. Screen readers, and a real keyboard walk-through (key and click handlers were only exercised by script). Phones shorter than 844px tall.

**Riskiest part:** the one-screen layout on short phones. Below about 700px tall, the label area turns into a small inner scroll box. On a desktop skeleton, the pinned title label beside the big "$?" block could be read as a headline beside a picture. I counted Hero as broken because there is no eyebrow, there are no buttons and the "picture" is the layout itself, but a strict judge could disagree. The quiz's wrong answers (12, 40, $9, $49 and so on) are invented and appear as options until you pick one.

---

## Design 2: "DRIFTWOOD", a punk zine (`design-2.html`)

**Tone and move:** loud, Borrow a movement.

**Roll output** (`python3 scripts/roll.py --movement --tone loud`):

```
Movement (loud): Punk zine
  Follow its rules: photocopied black and white, ransom-note letters, typewriter text, tape, handwritten arrows
```

The page is six photocopied zine pages taped end to end, read sideways. The strip is pinned, and the page's own vertical scroll moves it, so the wheel is never taken over. The left and right arrow keys also turn pages. Without JavaScript it falls back to a plain horizontal scroll box. Page 3 is a paste-up: `drift plan` draws a pencil slot, `drift apply` springs a cut-out "email" column into a sample "users" table and tapes it down, and `drift undo` peels it off again. The table is labelled as made up.

| Trait | Kept / broken / locked | What it became |
|---|---|---|
| Reading direction | Broken | A sideways strip of taped pages, moved by vertical scroll or by the arrow keys. |
| Layout | Broken | A paste-up. Photocopied pages sit at angles, tape crosses the seams, and the scraps inside overlap. |
| Navigation | Broken | Handwritten contents on the cover, repeated on the back cover, with circled page numbers. Every page is a plain link. |
| Hero | Broken | A ransom-note cover with typed strips, the contents and one CTA. There is no product shot and no second button. |
| Components | Broken | Cut typewriter strips, tape, marker notes and hand-drawn SVG arrows. |
| Type | Broken | Ransom letters cut from system faces, seeded and never Times or Comic. Special Elite for typed text, Permanent Marker for handwriting. |
| Colour | Broken | Black, white and one photocopy grey for tape, staples and grey letter scraps. |
| Texture | Broken | Toner speckle drawn once on a canvas, a black copier-lid bleed on one edge, a drum streak, tape and staples. |
| Pricing | Broken | One sentence, with FREE, FREE and $20 in ransom letters, plus a handwritten illustrative example. |
| Voice | Broken | A zine: lowercase and blunt ("changed your mind? undo it", "photocopy this. pass it on."). |
| Motion | Broken | The paste-up strip on a spring with a fixed 1/120 s timestep and damping. It settles in about a second, stops when at rest or off screen, and snaps under reduced motion. A self-check asserts that it settles. |

Kept: 0.

**Could not check:** real phones. Vertical swipes move the strip, but on a touch screen people may try to swipe sideways, and that does nothing. Safari and Firefox. Screen readers, including whether the hidden-span technique on the ransom headings reads well. A real keyboard Tab pass through off-screen pages (there is a focusin handler, but only scripts exercised it). How the ransom letters look on Windows or Linux, where Didot, Rockwell and Futura fall back to other faces.

**Riskiest part:** the pinned sideways strip. It recomputes its height on resize and when fonts load, but a late layout shift, such as a font swap on a slow network, could put the in-page links' targets out by a few pixels. The typed strips are also shorter than 45 characters a line by design: they are cut scraps, not paragraphs. The ransom letters vary by ±18% around each heading size, which is deliberately outside the five-size scale.

---

## Design 3: "The deck", an 80-column punch-card deck (`design-3.html`)

**Tone and move:** loud, Become a domain artifact: the punched-card deck, which data processing trusted. No roll.

The page is a deck of 80-column cards read the way a card reader feeds them, from the bottom card up. It opens at the bottom, in a column-reverse scroll box. Each card has real craft details:

- A corner cut.
- An interpreted line printed above each column.
- Printed digits 0–9 in every column, plus column numbers.
- Holes punched in true IBM 029 Hollerith code for the card's statement in columns 1–24.
- An ID and sequence field in columns 73–80 (DRFT0010 to DRFT0090).

One command per card is "one statement per card". The job card at the bottom has a keypunch, pre-filled with DRIFT PLAN, that punches whatever you type column by column. The edge of the deck, with each card's sequence number, is the navigation. Pricing comes as billing-record cards with boxed fields; the Team card's seats field updates its total. Load-time asserts check that the card code round-trips and has no duplicate codes, and that the price adds up.

| Trait | Kept / broken / locked | What it became |
|---|---|---|
| Reading direction | Broken | Bottom to top. The first card sits at the bottom, by the hopper lip, and you read upward. Keys are forwarded, and Home goes to the first card at the bottom. |
| Layout | **Kept** | The deck is jogged, overlapped and rotated, but the skeleton still shows full-width boxes stacked in one centred column, so I count it as stacked sections. |
| Navigation | Broken | The deck's edge: sequence-number links fixed down the left side (a vertical strip on the right on phones), with the current card marked. |
| Hero | Broken | A job card whose main action is a pre-filled keypunch, with one CTA. No eyebrow pill and no product shot. |
| Components | Broken | Punch cards with Hollerith fields, billing-record field boxes and operator lines. No icon cards or numbered steps; I removed the "Step 1/2/3" labels after the skeleton check. |
| Type | Broken | Doto, a dot-matrix face with round dots, for headings and the interpreted line. Barlow Condensed for reading and small print. There is no serif. |
| Colour | Broken | Aubergine ground, seen through the holes; mint card stock; green ink; vermilion only for the column just punched and for focus. |
| Texture | Broken | Punched holes, printed digit fields, column numbers, field rules and the corner cut. No shadows. |
| Pricing | Broken | Billing-record cards stacked in the deck: Cloud Free (3 projects, $0) and Team ($20 per seat, with a seats field that computes the total). |
| Voice | Broken | An operator's run sheet ("Operator: run drift plan. Read the plan before the next card." "Hopper · 9-edge first, face down."). |
| Motion | Broken | The keypunch punches changed columns one at a time, every 45 ms, with the newest hole in vermilion. Under reduced motion it punches all at once. |

Kept: 1 (Layout).

**Could not check:** whether Safari and Firefox open the column-reverse scroll box at the bottom; Chrome does, and older Safari may open it at the top. Real phones. Screen readers. A real keyboard pass, as Space, PageUp, Home and End are forwarded to the deck by script. The printed digit fields are 9px and decorative (marked aria-hidden), and I didn't check how they read on low-DPI screens. With JavaScript off the cards still read, but the hole fields are empty and the overlap order isn't set.

**Riskiest part:** reading from the bottom up depends on the browser starting a column-reverse scroller at its end. If a browser starts at the top, the visitor lands on "Get Driftwood", the last card, and reads the deck backwards. It is still usable, but the idea is lost. The Layout trait stays kept, as the table says.

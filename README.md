# IrisRingr

**A Mac app for making Preston iris marking rings.** Type the millimetre
positions you measured, and it prints the ring — numerals turned a
quarter turn, ticks on the edge, cut lines at both ends — straight to a
Brother P-touch.

**[Download IrisRingr](../../releases/latest/download/IrisRingr.dmg)** · macOS 14
or later · free · [all releases](../../releases/latest)

![The IrisRingr window: lenses on the left, the marks you measured in the
middle, the strip as it will print on the right](docs/window.png)

*One window. The lens list files itself, the middle column is what you
read off the ruler, and the right-hand strip is exactly what comes out of
the printer.*

---

## The problem it solves

Marking up an iris ring by hand goes like this. Print a ruler tape.
Stick it on the ring. Mark each stop with a Sharpie. Read the
millimetres off. Retype all of them into P-touch Editor, nudging every
numeral into place by eye. Drag the ruler object off the canvas so it
does not print. Print the ring.

IrisRingr removes the retyping and the nudging, and once a lens has a saved
ring it removes the measuring too — the next time that lens turns up on
a job, you print its ring and go.

**The part that makes it accurate is that IrisRingr prints the ruler as
well.** Both strips come off the same printer at the same scale, so
whatever the feed error is, it lands on each of them equally and cancels
out. A stop marked at 47 mm on the ruler prints at 47 mm on the ring,
calibrated or not.

---

## What it does

### Lenses

Every lens is a ring, and every ring belongs to a lens — a ring is only
ever the marks of one particular lens, so keeping two lists apart bought
nothing.

Give a lens as much or as little as you know: **make, model, type,
format, focal length, serial number**, and **which motor you marked it
against**. None of it is required. The list files itself as you fill it
in — make, then type, then model, with focal lengths sorted as numbers
so a set reads 21, 35, 100 rather than 100, 21, 35.

**Make is a menu** of manufacturers rather than free text, because a
sidebar that groups by make files "ARRI" and "Arri" as two makers and
splits a set in half. The list is editable, and renaming a manufacturer
rewrites every lens carrying it — which is how two spellings get merged
back into one.

**Search can be pointed at one field.** It matters when "Prime" is a
type on one lens and half the model name on another.

### Collections

Named sets of lenses — a DP's kit, a show, a day — built by dragging
lenses onto a folder. **Membership only:** a lens in a collection is the
same lens still sitting under its make, it can be in several at once,
and deleting the collection leaves every one of them where it was.

### Marks

One row per mark. Stops carry a number; the ticks between them do not.
Arrows on each row nudge a mark by half a millimetre for when the
reading was a hair off.

**Nothing is interpolated.** The thirds on a real lens are rarely evenly
spaced, so every intermediate tick is a reading you took, not a number
the app worked out.

![The marks table: a position in millimetres, an f-stop where there is
one, and whether the mark is a stop or a plain tick](docs/marks.png)

*Stops carry a number, ticks do not. The footer keeps the count and how
far the marks reach around the ring.*

**Or read them off a photograph.** No time for a measuring ring? Put tape
on the lens ring, mark the stops on it by hand, peel it off and lay it
beside a IrisRingr ruler. **Measure Lens ▸ Tape beside a ruler** takes one photograph from
overhead and finds every mark. The codes printed at each end of the ruler
tell it which ruler it is (its length, which way round it runs, which end
is zero), so there is nothing to set. It shows the bench straightened, with
a line from each mark across the ruler so you can see where it lands. One
it missed can be added with a click and one it should not have found
removed. Type the f-stops beside each mark as you go, or leave them for
later. The photograph is kept with the lens, and in backups, in case you
ever need to look at it again.

### Matching lenses

Some lenses in a set share one iris scale — a few of them, or the whole
set. Once you know they match, from the rental house or because you
tested them, say so under **Matching** in the lens, or right-click a set
for **Set Lenses as Matching**. Matching lenses share one set of marks:
fix a stop on one and it is fixed on all of them. Each keeps its own
focal length, serial and label, and prints its own ring.

**IrisRingr never decides two lenses match.** Before linking it shows how far
anybody's stops would move, so a lens that was marked wrong, or that does
not belong, stands out, but the call is yours.

**It travels with what you share.** A shared ring says which others it
matches, and taking one offers to take the rest of its matching lenses
too, lined up the same way.

### Labels and logos

Add text or an image to a ring and drag it where it belongs — the focal
length, a serial, the maker's logo. Resize it, and IrisRingr warns you if it
has landed on top of a stop.

Imported images are turned into the black and white a thermal head can
actually print: one threshold slider decides how much becomes ink, and
transparent stays paper. White-on-clear logos are brought in inverted so
they print at all. **Twenty-five manufacturers' logos are already
included.**

![The strip with a logo, a focal length, the lens name and the serial
code placed on it](docs/labels.png)

*Everything placed on the ring is listed above the preview and outlined
on it. The last two look after themselves: the lens name and the serial
and motor code read straight off the lens, and can be dragged anywhere
you want them.*

### Printing

IrisRingr asks the printer what tape it is holding and **refuses the wrong
one**. It refuses a low battery too — a low-battery warning halts a job
part way through, which wastes the tape and the ring.

Print one **calibration strip**, measure it, type in what you measured,
and every ring after that is corrected for that printer.

Developed against a **PT-D610BT**, over Bluetooth or a USB cable. Over
USB IrisRingr talks to the printer directly — there is no print queue to set
up — and it checks the tape and confirms the finish exactly as it does
over Bluetooth. A P-touch IrisRingr has not met before still prints, and is
asked what it is so the model can be supported properly.

![The print bar: the printer, the quality, what the link is doing, and
Print Ruler beside Print Ring](docs/printing.png)

*The ruler and the ring come off the same printer at the same scale,
which is what makes the numbers on the ring true.*

### Backup

**A `.ringr` file holds your lenses, the images they use, and the
collections they sit in.** Export the whole library, or any set of
collections. Double-click one and IrisRingr opens it.

It is an ordinary zip. Rename it and any Mac can open it — a backup only
its own app can read is not much of a backup.

**Nothing is imported until you have seen what it would do.** The
preview lists what is new, what is already in your library, what has
changed since the backup, and what looks like a lens you already have
under a different id — each with a tick box, so a set can be taken in
part. Images and collection membership follow the ticks. Merge adds,
Replace restores, and either is one ⌘Z.

A collection export carries its lenses and their images but **never the
printer calibration**: that is a correction measured for one particular
printer, and applying it to someone else's would scale their rings by
your feed error.

### Elsewhere

Twenty-five steps of undo on ⌘Z. A delete confirmation that says how
many measured marks are about to go. A preview that stands on end and
zooms from the whole strip to 3×. And a walkthrough of all of it in the
Help menu.

---

## Installing

Download **[IrisRingr.dmg](../../releases/latest/download/IrisRingr.dmg)** — that
link always points at the newest build — and open it. Drag **IrisRingr**
onto the Applications shortcut beside it, then open it from Applications. macOS will ask
for Bluetooth the first time; that is the printer.

The app is signed with a Developer ID certificate and notarised by
Apple, so it opens without warnings and without a network connection.

![The first run: the window dimmed, with one control lit and a card
explaining it](docs/first-run.png)

*The first launch walks through the real window, one control at a time.
It is in the Help menu afterwards, and the page about what IrisRingr may
talk to is a choice, not an announcement.*

---

## Before you spend tape

**Use 18 mm TZe tape.** Not a preference. It matches the ring face
exactly — 24 mm hangs over the edges, and 12 mm leaves bare metal and
costs you numeral height you want on a dark stage. The layout, the
numeral sizes and the printable band are all worked out for 18 mm.

**Tooth pitch differs between motor makers.** A ring marked up against
one brand of motor reads a little off against another, even though both
are driven from the same Preston MDR — a Heden motor on a Preston MDR is
a common enough pairing. They more or less interchange, but not exactly.
Mark up on the motor you will actually be using, and note which one it
was; there is a field for it.

**Make one permanent measuring ring.** Print a ruler, stick it on a
spare ring, and keep it. Mark your stops on it in Sharpie, then when you
are done draw over the marks with a dry-erase pen and lift the lot with
the felt eraser — the dry-erase ink releases the permanent, and the
ruler is clean for the next lens.

**Print the ruler the way round you usually work, or keep one of each.**
Which way a ring closes down depends on the DP. A normal ruler and a
reversed one cover both, and a photograph of either reads correctly,
because the code at each end says which it is.

---

## If something goes wrong

**Help ▸ Report a Problem…** — a box to say what happened and what you
expected instead. An email address is optional, and only worth giving if
you want an answer; there is otherwise no way to write back.

Sent with it: the IrisRingr and macOS versions, the printer in use and what
it last said, how many lenses are in your library, and the last few lines
of the printer log unless you take them out. All of it is listed in the
window before any of it goes, and **nothing about your lenses travels
except how many there are.**

It is the only way to tell anybody. A ring that measures wrong, or a
printer that sits there doing nothing, gets fixed because somebody said
so — the Check Tape hang in 0.15.27 shipped for three weeks because
nobody could.

---

## Known gaps

- **One printer model, proven by printing.** Everything has been printed
  on a PT-D610BT, over Bluetooth and over USB. The PT-P710BT, PT-D460BT
  and PT-D600 have since identified themselves from other people's Macs,
  so IrisRingr knows them and lays out for the 128-pin head they all carry —
  but nobody has yet confirmed that a ring printed on one measured right
  against the ruler. Check Tape and a test strip in Debug Mode will say.
- **Nobody has adopted a shared ring yet.** Rings can be published and
  found, and the half where somebody takes one, prints it and confirms it
  matched has been used by exactly one person.

---

## Trademarks

IrisRingr ships a handful of lens manufacturers' logos so you can put one on
a ring. Those marks belong to their owners and are included only so a
ring can say whose glass it is. No affiliation or endorsement.

## Beer

Made by a DIT who got tired of retyping numbers into P-touch Editor.
IrisRingr is free and always will be. If it saved you an hour at the bench,
and you feel like it, the next one's on you —
[venmo.com/u/Ryan-Kunkleman-1](https://venmo.com/u/Ryan-Kunkleman-1).

---

## Changelog

IrisRingr (formerly Ringr) prints marking rings for Preston iris hand units.

Versions are dated from the work, not from releases — this has been in
daily use since the first one. The build number is the commit count.

### 0.18.18 — 2026-12-19

#### Added
- **The focal length prints by itself**: every ring carries its focal
  length where Add Text used to put it -- "50" prints as "50mm" -- and
  follows the Focal Length field until it is dragged. Turn it off in
  Style, or with the bin on it. Rings that already had it typed on keep
  the one they have rather than printing two, and Add Text now starts
  with plain text instead of a second copy.
- **The walkthrough asks which remote iris system you use**: Preston,
  ARRI SXU-1, ARRI Hi-5 or Cmotion. New lenses start on it, and on its
  ring: 255 mm for the Hi-5, SXU-1 and Cmotion. Any lens can still be
  changed.

### 0.18.17 — 2026-12-19

#### Changed
- **Changing a lens's system makes a copy of it, and asks first**: a
  ring for one system is the wrong ring for another, so the lens stays
  as it was and a copy goes onto the new system, laid out for it --
  evenly in stops on the ARRI Hi-5, by the lens's own spacing on
  Preston. Change This Lens is there too, for a system that was set
  wrong in the first place, and keeps measured marks as they were read.

### 0.18.16 — 2026-12-19

#### Added
- **ARRI Hi-5 lens files, in and out**: File ▸ Import Hi-5 Lens Files…
  makes a lens from each `.tab` file, on the system you choose. Ticks
  between stops come in only when you tick the box, and the knob can
  turn either way. File ▸ Export Hi-5 Lens File… writes a lens back out
  as one. Not yet tried on a Hi-5, so check an exported file there
  before relying on it.
- **A lens keeps its iris scale, so it can change system**: a Hi-5 with
  the lens file loaded turns evenly in stops, so set a lens to ARRI Hi-5
  and its stops are laid out evenly (in true stops: the engraved 11 is
  11.3). Set it back to Preston and they return to where the lens
  itself puts them. A lens you measured yourself is asked about first,
  never changed behind your back, and a stop you move by hand on the
  Preston layout goes with it both ways.
- The knob travel used for all of this is provisional, 8.5 to 204 mm
  on a 209 mm Preston ring, until it is measured off a knob.

### 0.18.15 — 2026-12-18

#### Changed
- **The walkthrough's cylinder picture shows the ruler**: on each
  cylinder the top ring wears it, cut line at the keyway, ticks on the
  edge that meets the marked ring, numbers standing upright.

### 0.18.14 — 2026-12-18

#### Changed
- **The walkthrough shows both two-ring cylinders**: the Preston one and
  the ARRI and Cmotion one side by side, at the same scale, each with two
  rings on it. Its cylinder page says there are two, and that Measure
  Lens gives you the one your lens takes.

### 0.18.13 — 2026-12-18

#### Added
- **A two-ring cylinder for the ARRI and Cmotion ring**: the one focus
  ring that fits the ARRI Hi-5, WCU-4 and SXU-1 and the Cmotion cPRO.
  Measure Lens ▸ Two-ring cylinder exports it for a lens on any of those
  systems, and the Preston cylinder for the rest. Like the Preston one,
  both rings slide on open ends inward and one key goes through both
  notches; it is 0.25 mm clear of the 77 mm bore and 0.15 mm each side
  of the key. Print it standing on one end, with no supports.

### 0.18.12 — 2026-12-18

#### Changed
- **Cmotion lenses start on a 255 mm ring too**, with a 255 mm ruler:
  the Cmotion cPRO takes the same focus ring as the ARRI Hi-5 and SXU-1.
  Their marks are kept as read, never stretched across sizes, the same
  as Hi-5 and SXU-1 lenses.
- Existing Cmotion lenses are put on 255 mm once, with every mark where
  it was. Lenses already moved in 0.18.11 are not moved again, and a
  size set by hand stays.

### 0.18.11 — 2026-12-18

#### Changed
- **ARRI Hi-5 and SXU-1 lenses start on a 255 mm ring**, and their
  rulers print 255 mm long. Both take the same focus ring, 81 mm across
  its face: 254.5 mm round bare and about 255 with tape on it.
- Marks on a Hi-5 or SXU-1 lens are never stretched across ring sizes.
  The ring is that size because the knob is, so marks read off it are
  true millimetres on it. Existing SXU-1 lenses, saved at 207 mm when
  that was the only size, are put on 255 mm once with every mark where
  it was; so is a Hi-5 lens set up at 250 mm in 0.18.10. Shared rings,
  imported lenses and photo and video readings for these systems keep
  their marks as read, and the warning about a ruler printed for another
  size no longer applies to them.
- Changing a lens's system puts it on the new system's size without
  moving its marks. A size set by hand is still left alone.

### 0.18.10 — 2026-12-18

#### Added
- **ARRI Hi-5** is one of the systems a lens can be for, beside Preston,
  ARRI SXU-1 and Cmotion. A Hi-5 lens goes on a 250 mm ring, so its
  ruler prints 250 mm long. Setting a lens to Hi-5 moves it onto 250 mm
  by angle, unless its ring size was set by hand, and setting it back
  moves it back. A shared or imported Hi-5 ring keeps its 250 mm.
- Every reading from video and photo works with a 250 mm ruler.

#### Changed
- Measure Lens says when the two-ring cylinder or the scanning mat will
  not take a lens's ring: the cylinder is made for Preston rings, and
  the mat's lanes take tapes up to 213 mm.
- Put All Lenses on Standard Sizes, in Print Ruler, puts each lens on
  its own system's size: 250 mm for a Hi-5, the library's for the rest.

### 0.18.9 — 2026-12-18

#### Added
- **Each lens has its own ring size.** Ring, in the lens's details, is
  how far round the ring its marks go on. A metal Preston ring is 207 mm;
  a 3D-printed one can be anything, and one kit can have both. Changing
  it moves every stop, and the text and logos beside them, to the same
  place on the knob: a ring further round puts the same stop further
  along. The size in Print Ruler is now only where new lenses start, and
  the ruler is printed for the lens you are measuring.
- Marks are carried across ring sizes by themselves: a shared ring you
  take, lenses imported from a library on another size, and a photo or
  video of a ruler printed for another size. Matching lenses on rings of
  different sizes keep the same stops at the same place on the knob.
  Marks typed or said off a ruler for another size are warned about.
- The walkthrough has pages for ring size, Measure Lens, coloured pen on
  the ruler and the scanning mat.

#### Changed
- The ruler and the ring are stuck on with their cut line right at the
  edge of the keyway, and the walkthrough, Print Ruler and Measure Lens
  now say so: that edge is zero, and a ruler started away from it reads
  every stop out by the gap.
- A shared ring measured on another ring size no longer says the spacing
  "still holds". It is converted, and the numbers shown are for your ring.

### 0.18.8 — 2026-12-17

#### Changed
- **Measure Lens, one place for every way of getting marks in.** The
  Measure Lens button beside Add Mark (and File ▸ Measure Lens…, ⇧⌘M)
  asks how you marked the lens: the two-ring cylinder, coloured pen on
  the ruler, tape beside a ruler, the scanning mat, or saying them. Then
  it walks you through only that way, with its printing and its reading
  together: print the ruler or the mat, export the cylinder, choose or
  drop the photo or video. It opens on the way you used last.
- Read from Photo and Speak Marks are now inside Measure Lens, and the
  Cylinder menu is gone; everything it held is there too. Print Scanning
  Mat stays in the File menu as well.
- The ruler for the cylinder is printed to match the lens's twist, so
  there is no Normal or Reversed to pick.

### 0.18.7 — 2026-12-17

#### Changed
- **IrisRingr downloads as a disk image.** Open it and drag IrisRingr
  onto the Applications shortcut beside it. The disk is named with the
  version, and the file downloaded from the web page is too. The disk
  image is signed and notarised like the app, so it opens without a
  warning. The zip downloads are still there for older links.

### 0.18.6 — 2026-12-17

#### Changed
- **Reading coloured marks from video finds more of them.** A ruler
  number read with the long line beside it ("180 -") now counts, so
  the far end of the ruler reads and the marks there are found. A
  coloured mark needs to be seen clearly in only three frames, so one
  fingers hid for most of the turn is still found. A red-pen video of
  a 36mm reads all thirteen of its marks.
- The line drawn through each mark in the reading's pictures is blue
  when the marks are coloured, so it shows on a red mark.

### 0.18.5 — 2026-12-17

#### Added
- **Private and public notes.** A Notes button beside Close Focus opens
  both. Private notes are the notes you already had: they stay on this
  Mac and are never shared, so jobs, rental houses and dates are safe
  there. Public notes go with the ring when you share it, and whoever
  takes it gets them: what the next person should know about the lens.
  In Browse Shared Rings, a lens with public notes shows a note icon;
  hover over it to read them. Either set can be a column on a lens card.
- **Read coloured marks straight off a ruler.** Mark the stops across a
  ruler ring's own lines in a bright red, green or blue pen, film it
  turning once round, and Cylinder ▸ Read Coloured Marks on a Ruler from
  Video… reads every mark from the ruler's numbers. No second ring and no
  key. Black ink is not read this way: on a black-and-white ruler it is
  lost among the ruler's own lines.

### 0.18.4 — 2026-12-16

#### Added
- **Choose what each lens card says.** Lens Cards… has a line under the
  preview: each field in it is a column on the card, filled in for every
  lens. Add squeeze, make, model, serial, format, motor or notes by
  clicking or dragging them in, drag them along to reorder, and drag them
  out or cross them off to remove. Focal length, close focus and widest
  stop are still the default, and the line you last saved with is
  remembered. Squeeze is only filled in for anamorphic lenses.

#### Changed
- The close focus column on lens cards is headed CF rather than MF.

### 0.18.3 — 2026-12-16

#### Fixed
- **The cylinder ruler ran the wrong way.** Its ring goes on the cylinder
  turned end for end, which reverses the scale as well as standing the
  numbers on their heads, and only the numbers had been turned. A ruler
  for a normal lens now runs reversed and one for a reversed lens runs
  normal, both with their numbers turned round, so the ticks stay on the
  edge that meets the marked ring. Reprint any cylinder ruler stuck on
  with its ticks on the outer edge.

### 0.18.2 — 2026-12-15

#### Changed
- **Start or end a marked tape exactly where the ring starts or ends.**
  Laid with that end on the ruler's 0 or its end line, every stop lands in
  place with nothing to line up afterwards. Said on the printed scanning
  mat, in the mat and photo reading sheets, and in the walkthrough.

### 0.18.1 — 2026-12-15

#### Fixed
- **A scanning mat photo that would not read.** A code Vision misses over
  the whole photograph is looked for again close up: at each end of the
  ruler's slot, and a quarter of the sheet at a time for a corner.
- Each lane opens with its zero level with the ruler's zero, which is how
  a tape is laid beside a ruler, rather than at the lane's arrow ten
  millimetres above it. The mat's printed wording says so.
- The last stop of a long ring, right at the foot of its lane, is read.
- A lane with nothing in it stays empty.

### 0.18.0 — 2026-12-15

#### Added
- **A scanning mat, for reading several rings from one photograph.**
  File ▸ Print Scanning Mat… prints a Letter sheet with six lanes, a slot
  for the IrisRingr ruler down the middle and a code in each corner. Lay
  a peeled-off tape in each lane with its zero at the arrow, write the
  focal length in the box at the foot, and photograph the whole sheet.
- File ▸ Read Scanning Mat Photo… reads every lane at once: how many
  marks, and the focal length written under it. Choose which lanes to
  keep, and whether each makes a new lens or adds to one you have, then
  each lane opens in turn in the reading sheet, its zero already at the
  arrow, to check and label before anything is saved.

### 0.17.11 — 2026-12-14

#### Fixed
- **Reading marks from a video** of a ring pressed right against the
  ruler, with no dark gap between them. The seam is then taken from where
  the ruler's lines end, and which side of the numbers the lines are on
  is found by counting them, so a hand, the flange or a keyboard behind
  the cylinder no longer turns the ruler round.
- A pen line that starts a few millimetres out from the seam, rather
  than at it, is read as a mark.

### 0.17.10 — 2026-12-14

#### Fixed
- **Reading marks from a video in warm light.** Pen ink was only taken to
  be ink when it was grey, so under warm light, where black ink comes out
  brown on a cream ring, most marks were missed. Ink now has to be darker
  than the ring beside it and the ring's own colour, so the red of the
  ruler's ring and the blue of a tape's end are still kept out.

### 0.17.9 — 2026-12-14

#### Added
- **"Tick" in a reading's stop box.** Typing "tick" beside a mark read
  from a video or a photograph brings it in as a tick rather than a stop.

#### Fixed
- **Reading marks from a video** works with a screen or keyboard behind
  the cylinder. Their text is the other way up from the ruler, and the
  ruler's numbers were being read upside down because of it.
- A wide gap between the two rings, or a shadowed end of the cylinder,
  is no longer taken for pen ink, which had added marks that weren't
  there and lost ones that were.
- Tab and Return now go on down every mark in the video reading sheet,
  scrolling as they go, instead of stopping at the bottom of the window.

### 0.17.8 — 2026-12-14

#### Added
- **Read marks from a video of the cylinder.** Film the two-ring cylinder
  turning once round, the marked ring against the cylinder ruler, and
  Cylinder ▸ Read Marks from Video… reads every mark off the ruler.
  - The key is the zero, so positions come out as the ring's own
    millimetres, with no shifting afterwards.
  - The ruler's millimetre lines are counted and named by their lengths,
    each side of where the ruler's ends meet on its own, so marks either
    side of the key read as well as the rest.
  - Each mark is shown in the frame that saw it best, lined in red, with
    how many frames saw it and how much they agreed. Stops written beside
    the marks are offered where the writing clearly says one.
  - Nothing reaches the ring until Use, Add or Replace is pressed.

### 0.17.7 — 2026-12-14

#### Added
- **Two-ring cylinder.** A tube to 3D print that holds two Preston rings
  face to face, one slid on from each end. A single key sits in both
  notches, so both zeros line up and neither ring turns.
  - Cylinder ▸ Export Cylinder STL… saves it. Print it standing on one
    end; it needs no supports.
  - Cylinder ▸ Print Ruler for Cylinder prints the ruler for a normal or
    a reversed ring with only its numbers turned round, so they read the
    right way up on the cylinder.
  - The walkthrough has a page for it.

### 0.17.6 — 2026-12-13

#### Fixed
- The example photograph in the tape-reading guide no longer carries the
  camera's metadata, including where it was taken.

### 0.17.5 — 2026-12-09

#### Added
- **Squeeze.** An anamorphic lens can record its squeeze factor: 1.0x,
  1.25x, 1.3x, 1.5x, 1.65x, 1.8x or 2.0x. Any other lens shows 1.0x,
  greyed out.
  - It travels with a shared ring.
  - Search finds it.
  - Add Next in Set carries it over.

### 0.17.4 — 2026-11-30

#### Added
- **Report or hide somebody else's shared ring or collection.** Right-click
  one in Browse, or use Report or Hide when taking a ring.
  - A report goes to whoever looks after the shared rings, who can take
    it down.
  - Hide Everything from a sharer removes all of their rings and
    collections from this Mac's lists.
  - IrisRingr ▸ Show Hidden Sharers brings them back.

#### Changed
- The Mac App Store copy doesn't come with lens makers' logos. Import
  your own.

### 0.17.3 — 2026-11-30

#### Changed
- **Ringr is now IrisRingr.** The menus, windows, dialogs, backups and
  the app itself all say IrisRingr now. Your library, settings and
  identity carry over untouched.
  - From GitHub, the app now arrives as IrisRingr.app. Once it opens
    with your lenses, you can delete the old Ringr.app.
  - Old download links still work.
- The Mac App Store copy has no Buy Me a Beer. Apple only allows tips
  through its own in-app purchase.

### 0.17.2 — 2026-11-30

#### Changed
- **Ringr makes its own zip files.** Backups, 3D rings and Bambu projects
  used to be made by macOS's `zip`, `unzip` and `ditto`; Ringr now reads
  and writes them itself. Nothing changes in the files: old backups
  still open, and Bambu Studio opens the new ones.
- **Getting ready for the Mac App Store.** The App Store copy, IrisRingr,
  keeps its library in its own sandbox. If you open that copy, it moves
  your library there, and this copy will find it there too. Either way,
  you keep one library.

### 0.17.1 — 2026-11-11

#### Added
- **Rings for any system can be shared.** A shared ring now says which
  system it's for. Browse has a System column, and searching for "arri"
  finds ARRI rings.
  - Taking a ring keeps its system. Taking a ring for another system
    than your copy of that lens warns you that the stops won't line up.
  - Preston rings go up exactly as before. A ring for another system is
    left out by copies of Ringr older than this one, so they never mistake
    it for a Preston ring.
  - Export 3D Ring is still Preston only.

### 0.17.0 — 2026-11-11

#### Added
- **System.** Each lens says which follow-focus system its ring is for:
  Preston, ARRI SXU-1 or Cmotion. Every ring is Preston until you change
  it, including all the ones you already have.
  - Once your library has rings for more than one system, the sidebar
    files them by system first.
  - Search can look at the system, and Add Next in Set carries it over.
  - Export 3D Ring and sharing are Preston only for now: the 3D blank is
    a Preston ring, and the shared database can't yet say which system a
    ring is for.

### 0.16.2 — 2026-10-30

#### Changed
- **Words on a 3D-printed ring are bigger, and none sit in the notch.**
  Only the printed ring changes; tapes print as before.
  - Text the notch would cut, like the focal length, goes under the notch
    and reads round the ring. Where the stops beside the notch are too close
    for that, it stays reading up the ring and moves down out of the notch.
  - The make and model go on two lines, and the serial reads round the
    ring, each in the clearest stretch between stops.

### 0.16.1 — 2026-10-30

#### Fixed
- **Export 3D Ring** no longer says "The marks couldn't be set into the
  ring's face" for a ring whose reference code sits beside the notch.

### 0.16.0 — 2026-10-30

#### Added
- **3D-printed rings.** Export 3D Ring (in the print bar) makes a Preston
  single-channel ring with the tape's ticks, numerals and text wrapped
  round its face, ready for a 3D printer.
  - The notch is zero, and the tick edge is at the open end.
  - The marks are set into the ring, never raised: an upright wall can't
    print the overhangs under raised lettering.
  - **Two Colours, Marks Flush…** fills them in a second filament, level
    with the face. **One Colour, Marks Engraved…** leaves them cut in, with
    no filament changes.
  - **Use My Bambu Settings** puts the ring into a project you saved from
    Bambu Studio, with your printer, filaments and process, so it opens
    ready to slice.
  - Logos aren't printed. Anything the notch would cut through is listed
    when you export.
  - Two colours change filament on almost every layer, so expect about
    three hours on a Bambu X1C, against under half an hour for one.

#### Fixed
- **Speak Marks** no longer drops a phrase after a long one in a
  recording, and reads two marks said without a pause ("one sixty four
  two point eight") as two.

### 0.15.42 — 2026-10-29

#### Added
- **Speak Marks.** Say each stop and where it is: "2 is at 10 mm, 2.8 is
  at 40 mm". Ringr lists each mark as you say it, each with a checkbox.
  Nothing reaches the ring until you press Add.
  - Stops come in the way they're said on set: "five six", "two point
    eight", "T2.8". So do places: "forty", "one fifteen", "fifty nine and
    a half". "Tick at 25" adds a mark with no number.
  - Said at a mark already on the ring (say, one read off a photo), a stop
    names that mark instead of adding another.
  - What was heard is shown as words you can correct by typing.
  - Ticks between the stops are added only if you choose Halves or Thirds.
    It starts at None every time.
  - **Or from a recording.** Open Recording… (or drag a file onto the
    sheet) reads the marks out of a voice memo or any audio file. For
    example, one made on your phone next to the camera.
  - Speech is recognised on your Mac, never sent anywhere. The first time,
    macOS asks to allow the microphone and speech recognition.

### 0.15.41 — 2026-10-29

#### Added
- **Copy and paste text and images on a ring.** Select one and use Copy,
  or Duplicate (⌘D). Paste shows up once something is copied, on any ring.
  Each copy goes in the widest clear stretch between stops, so duplicating
  a focal length a few times spreads it down the ring. Then you can read
  it whatever stop the lens is set to.
- **Any font on your Mac.** Every piece of text has a font menu, with the
  family's styles (bold, condensed and so on) in a submenu. Style's
  numeral font uses the same menu. If a ring was shared from a Mac with a
  font yours doesn't have, it prints in the ring's font.
- **Removing several marks at once.** The photo sheet has Select All,
  Remove Selected, Put Back Selected, Remove All and Keep All. Shift- or
  ⌘-click marks in the list and press Delete.
- **A line at zero.** Draw a line at the top of the tape where the ring's
  zero is, before marking any stops. First Mark Is Zero then puts that
  line at 0 and leaves it off the ring. The help guide now says to do
  this.
- **Telling us when the printer has the tape wrong.** Third-party
  cassettes are often read as another width, as "incompatible", or as no
  tape at all. Ringr now asks when the printer calls a tape incompatible
  or gives a width no TZe tape has. A "Tape not what's loaded? Tell us"
  link under the tape check does the same whenever you like. Say what's
  really loaded (the name, the real width, whether it's third-party, what
  went wrong) and it's sent to us, with nothing that identifies you.

#### Changed
- The text controls are on three rows, so the bar no longer runs off the
  sides of a narrow window.

### 0.15.40 — 2026-10-29

#### Added
- **Stops written on a tape are read for you.** If you wrote the stop
  beside each mark, the f-stop boxes in the photo sheet now fill in
  by themselves a second or two after the marks appear. They show in blue
  until you type over one, so you can see which you haven't checked.
  - Handwriting reads roughly. An "11" can come back as "II", or a "16" as
    "Ib", so Ringr doesn't trust any single number. It finds the run of
    standard stops (whole, half or third stops, either way along the tape)
    that agrees with most of what it read, and uses that run for the ones
    it couldn't read.
  - Ticks with nothing written beside them stay blank, and notes on the
    tape, such as a lens's name, are ignored.
  - If fewer than two stops can be read, the boxes stay empty for you to
    type, as before.

### 0.15.39 — 2026-10-27

#### Fixed
- **Reading a photo no longer finds marks that aren't there.** A user's
  hand-marked cloth tape read all of its real stops, plus a few that were
  never drawn:
  - **A mark on the bench past each end of the tape.** When you click a
    row of marks, Ringr reads the whole length of the ruler, so the wood
    beyond a tape shorter than the ruler was read too. Ringr now works out
    where the tape starts and stops, and ignores anything off it.
  - **A mark at every grey smudge.** One tape is marked with one pen, so
    real stops come out about equally black. A thumbprint on cloth comes
    out grey, and is no longer counted. A thin real mark in a
    low-resolution photo still counts, even though the blur makes it look
    grey.

### 0.15.38 — 2026-10-26

#### Fixed
- **Over USB, the whole job is sent at once, the way Brother's software
  sends it.** Ringr used to spread a job out over several seconds, with
  pauses of up to a second, to match the pace the tape prints at. That is
  needed over Bluetooth, where a printer's buffer can overflow, and still
  happens there. Over USB it gained nothing, and it was one of the last
  ways Ringr's job still differed from Brother's for the PT-P710BT.
- **A wrong "it printed" in one alert.** When Quality was switched to
  180 × 180 and the print then failed, the alert still said it printed.

### 0.15.37 — 2026-10-26

#### Fixed
- **PT-P710BT: sent the job Brother's own software sends it.** Ringr's jobs
  are now checked against the ones Brother's Print SDK (inside P-touch
  Editor) builds for each model. For the P710BT that turned up one byte
  that Brother itself changes by model: a one-label job is marked as the
  *first* page on the P710BT, where the D610BT is told it is the *last*.
  Ringr was telling every printer "last", and a P710BT that hears that may
  wait for a first page that never comes. That fits what it did, though it
  is not yet confirmed on one. The P710BT's job now matches Brother's byte
  for byte, compression and command order included, and fine quality
  (180 × 360) is allowed again, because Brother prints it. Switch the
  printer off and on once first.
- **The same page byte on other models.** The PT-D600, PT-E550W and PT-P750W
  are first-page models too, and are now told so. Nothing changes for the
  PT-D610BT or PT-D460BT.
- **PT-D600: fine quality could print rings twice as long.** Brother's software
  never prints the D600 at 180 × 360, so Ringr doesn't either. A fine job is
  caught before anything is sent, Quality switches to 180 × 180, and Ringr
  says so, as it already does for the D460BT.

### 0.15.36 — 2026-10-26

#### Fixed
- **PT-P710BT: still not printing.** 0.15.34 removed one command it would
  not take, and it still took the job in silence and never started. It is
  now sent exactly the job another app is known to have printed on a
  PT-P710BT: 180 × 180, and print settings that check only the tape width,
  not its type. A fine-quality job is switched to 180 × 180 before anything
  is sent, and Ringr says so. Switch the printer off and on once first.

### 0.15.35 — 2026-10-26

#### Fixed
- **PT-D460BT: fine quality could print rings twice as long.** Brother lists
  only 180 × 180 for this model, and Ringr's default is 180 × 360. A fine
  job is now caught before anything is sent: Quality switches to 180 × 180,
  the job prints at that, and Ringr says so.
- **PT-D600: every USB print could have been called "never started".**
  0.15.34 began treating a USB printer that never reports starting as one
  that did not print. Brother's driver data suggests the D600 has no
  progress reports at all, so it is no longer asked for them or held to
  them, the same as the PT-E550W and PT-P750W.

### 0.15.34 — 2026-10-26

#### Fixed
- **PT-P710BT: printing hung the printer.** Its light would blink, nothing
  printed, Ringr said the label had printed anyway, and the printer had to
  be switched off and on. Ringr was sending blank lines in a short form
  that Brother's manual allows only for compressed jobs. The D610BT let it
  pass; the P710BT does not. Blank lines are now sent in full. Switch the
  printer off and on once after updating.
- **A print that never started is no longer called printed.** Over USB a
  printer says when it starts; one that took the job, said nothing and went
  back to ready printed nothing. Ringr now says so and tells you to switch
  the printer off and on, rather than reporting the label as printed.
- **Two commands are no longer sent to printers that do not have them.**
  Brother's manual says the PT-E550W and PT-P750W have no status
  notifications, and the PT-P710BT has no "cut every N labels" setting.
  Neither is sent to those models any more.
- **Print Ruler says it is printing.** It used to just go grey for the
  minute a job takes, which looked like a button that would not work.

### 0.15.33 — 2026-10-26

#### Added
- **Matching lenses.** Some lenses in a set share one iris scale — a few
  of them, or the whole set. Say which under **Matching** in the lens, or
  right-click a set for **Set Lenses as Matching**. Matching lenses share
  one set of marks: change a stop on one and it changes on all of them,
  and one undo takes it back off all of them. Each keeps its own focal
  length, serial and label, and prints its own ring. Before linking, Ringr
  shows how far anybody's stops would move, but it never decides for you
  that two lenses match.
- **The shared lens database knows about matching.** A ring you share
  says which of your other shared rings it matches. The shared rings table
  has a **Matches** column, and taking a ring offers to take its matching
  lenses too, lined up the same way.

#### Fixed
- **Your Lenses could not be closed with lenses ticked.** With lenses
  picked, the extra buttons could crowd **Done** out of the window. The
  count now gives way instead, and **Done** stays put.

### 0.15.32 — 2026-10-25

#### Fixed
- **A security fix for importing backups. Please update.** A `.ringr` file
  made on purpose to do it could make an import overwrite or delete a file
  outside Ringr's own folder. Backups that Ringr wrote itself never did
  this; it took a deliberately crafted file. Images in a backup can now
  only ever be written inside Ringr's own image folder, whatever the file
  says. Until you have updated, only import backups you made yourself or
  got from somebody you trust.

### 0.15.31 — 2026-10-25

#### Added
- **Type the f-stops while reading the photo.** Each mark in the reading
  sheet has a field for its stop, so stops written on the tape can be copied
  across while it is in front of you. Blank is fine; the editor takes them
  later. While you type, that mark's line on the picture turns yellow, so
  you can see which mark you are on.
- **The photo is kept with the lens.** Once a reading's marks are used, a
  small copy of the photograph is saved with the lens, for the day somebody
  asks why a stop sits where it does. **Scan Photo** in the marks toolbar
  opens it. A newer scan replaces the last. It stays on this Mac and is never
  sent to the shared lens database.
- **Backups carry the photos.** A `.ringr` backup includes each lens's scan,
  and restoring it on another Mac puts the photo back. Older backups still
  open as before.

### 0.15.30 — 2026-10-25

#### Added
- **Read from Photo**, in the marks toolbar: the stops read off a photograph
  of a marked tape, for when there is no time to mark up a measuring ring.
  Put tape on the lens ring, mark it by hand, peel it off, lay it beside a
  Ringr ruler and take one photograph from overhead. The photograph is shown
  straightened, with zero at the top and the ruler down one side. Click the
  first mark you drew and the whole row is read. Each mark found gets a red
  line running across the ruler, so you can see where it lands on the scale.
- **Put right what the reading got wrong.** Add Mark, then click where a
  missed mark is; Remove Mark, then click one that is not a mark. The
  pointer turns into a plus or a minus so the mode is obvious. Any single
  mark moves half a millimetre at a time, Shift All Marks moves every one
  together to line the tape up with the ring, and *Marks run the other way*
  turns them round for a tape laid down from the ruler's far end.
- **A code at each end of the ruler.** It says which ruler this is, how long
  it is, which way round it runs and which end is zero, so a photograph of
  it needs no setting up. A reversed ruler is recognised as reversed and
  read in the numbers printed on it.
- **A tour of the reading sheet**, lighting each control in turn. The click
  on the first mark is part of it, and the tour moves on by itself once the
  marks are read. It opens the first time a photograph is read and stays
  behind *How This Works*. The main walkthrough has a page about it too.

#### Changed
- **Rulers take 15.5 mm more blank tape at each end**, which is where the
  codes go.

#### Before you rely on it
- **Print a new ruler for this.** Rulers printed by earlier versions carry no
  codes and cannot be read off a photograph. They still work, as always, for
  marking by hand and typing the readings in.
- **Both codes have to be in the photograph**, whole. With one, Ringr cannot
  place the far end, and says so rather than guessing.
- **Print the ruler the way round you usually work, or keep one of each.**
  Which way a ring closes down depends on the DP. A normal ruler and a
  reversed one in the kit cover both, and a photograph of either reads
  correctly, because its code says which it is.

### 0.15.29 — 2026-10-21

#### Changed
- **The walkthrough says there is somewhere to report a problem**, near the
  end, with what the report carries and what it leaves out. The front page
  says it too. A way to tell somebody that nobody knows about collects
  nothing.

### 0.15.28 — 2026-10-21

#### Added
- **Help ▸ Report a Problem…** — a box to say what went wrong, and what you
  expected instead. An email address is optional and only worth giving if
  you want an answer; there is otherwise no way to write back. Sent with it:
  the Ringr and macOS versions, the printer in use and what it last said,
  how many lenses are in your library, and the tail of the printer log
  unless you take it out. All of it is listed in the window before any of it
  goes, and nothing about your lenses travels except how many there are.

### 0.15.27 — 2026-10-21

#### Fixed
- **Check Tape answers straight away again.** Since 0.15.21 Ringr asked
  every two-way printer what it was whenever the printer list refreshed,
  paired Bluetooth printers that are switched off included — and each of
  those takes seconds to give up, one after another, with Check Tape
  waiting behind them. With two paired printers switched off, the first
  check after launch sat on "Waking the printer…" for half a minute. Ringr
  now asks only printers that are actually connected, and asks a skipped
  one as soon as it turns up.

### 0.15.26 — 2026-10-21

#### Fixed
- **The PT-D600 is recognised**, from a report somebody sent after plugging
  one in. It reports model code 0x6A, which is in none of the published
  tables. Nothing about printing changes: it takes tape up to 24 mm, but
  the whole TZe family shares one 128-pin head — 18 mm uses the middle 112
  pins and 24 mm uses all of them — and Ringr lays out 18 mm either way.
  The tape check now names it, and it stops asking its owner about it.

### 0.15.25 — 2026-10-07

#### Fixed
- **The PT-D460BT is recognised**, from a report sent by somebody who
  plugged one in. It reports model code 0x7B, which is in none of the
  published tables. Nothing about printing changes — it was already being
  laid out for the 128-pin head every TZe handheld carries, and its own
  status reply confirms that — but the tape check now names it, and it
  stops asking its owner about it.

### 0.15.24 — 2026-09-18

#### Added
- **Ringr asks what a tape is when the printer can't say.** Every printer
  reports the kind of tape loaded as a number, and only six of those
  numbers are documented — a PT-P710BT reports one that isn't, so the tape
  check could only call it "Unknown (0x14)". Load a tape like that and Ringr
  now asks for the name on the cassette, like TZe-FX231. It calls the tape
  that from then on, on this Mac, whether or not you pass the answer on —
  Save Here Only keeps it local, Save & Send tells the shared database so
  nobody else has to be asked. Asked once per tape per printer, and never
  if you have turned printer reports down.

### 0.15.23 — 2026-09-18

#### Fixed
- **A printer plugged in while Ringr is open is noticed straight away.** The
  printer list was only rebuilt when something asked for it — at launch, from
  the refresh button, from the Printers menu — so plugging a P-touch in with
  the window already open did nothing at all: it was not in the list, and a
  model Ringr has no measurements for was never asked what it was. It now
  appears on its own, and is asked about a moment after macOS finishes
  setting it up.

### 0.15.22 — 2026-09-17

#### Fixed
- **The PT-P710BT is recognised properly.** The first printer report sent
  through 0.15.21 was a PT-P710BT, and it reports model code 0x76 — not the
  0x6F that is quoted for it nearly everywhere. Ringr now knows 0x76, and
  0x6F has been taken out of the table: whatever it is, it is not a
  PT-P710BT, and one published source calls it a PT-P900W, which carries a
  wide head rather than the 128-pin one. A printer reporting 0x6F now asks
  rather than being assumed. Nothing is refused either way — an unknown
  printer still prints.

### 0.15.21 — 2026-09-17

#### Added
- **A P-touch Ringr doesn't recognise is asked what it is.** Plug one in and
  Ringr sends it the same status question the tape check uses, then says so
  in the print bar: the printer still prints, laid out for the standard
  128-pin head, and what it said about itself can be sent so the model gets
  measured and supported properly. Show Report prints the whole thing first,
  and the answer is remembered — No Thanks is final, on this Mac, for every
  printer.
- The report carries the model code, the USB product name and revision, the
  raw status reply, and the tape that was loaded. It carries no serial
  number — the USB serial is read to find the printer and deliberately
  dropped — nothing about your lenses, no name and no identifier. A
  Bluetooth name has the serial digits Brother appends trimmed off.

### 0.15.20 — 2026-09-16

#### Changed
- **The lens name prints inside the ring, along the tape.** It used to print
  in the lead-in — the blank tape cut off when the ring goes on the lens —
  so it was ink nobody would ever read. It now starts inside the ring, on
  the edge away from the ticks, in the first stretch of tape clear of the
  numerals, the ticks, the datum and seam lines, your logos and the serial
  code. On a ring with stops all the way down it is set smaller rather than
  printed over one, but never smaller than the code prints at.
- **The name is the make and the model** — "Caldwell Chameleon". It used to
  add the focal length and the serial as well, which are already on the
  tape: the focal length is what Add Text starts with, and the serial is in
  the code at the seam. Turned across the tape a name that long shrinks to
  about five dots tall, which is the smudge that gave this away.
- **The name is a placed item like the serial code.** Drag it, nudge it with
  the arrow keys, resize it, or Turn it to 90° to read across the tape the
  old way. Back to the Start puts it back. It never travels with a shared
  ring, since the make and model go as fields anyway.

#### Fixed
- **Text set along the tape is no longer shrunk to fit across it.** Any line
  of text turned lengthwise was sized as though it had to fit an 18 mm tape
  edge to edge, so it came out far smaller than asked for.
- **The box you grab text by now lies the way the text does.** It was always
  shaped as though text were turned across the tape, so around a lengthwise
  line it sat at right angles to the words. The warning about printing over
  a stop now covers the tape the text really covers.
- **Style says when a name is too small to read** rather than printing a
  smudge.

### 0.15.19 — 2026-09-15

#### Changed
- **Ringr now tells the sharing service which version is asking** —
  the version, the build and the macOS, and nothing that identifies the
  Mac or the person. A release nobody installed looked exactly like a
  release everybody installed, so there was no way to tell whether a fix
  had reached the people it was for. The service keeps a daily count per
  version and nothing else: no identifier, and no record of who was
  working when.

### 0.15.18 — 2026-09-15

#### Changed
- **The serial and motor code can be moved.** It is listed with your text
  and logos: select it and drag it on the preview, or nudge it with the
  arrow keys. Until it is moved it stays on the seam line and follows it;
  Back on the Seam Line puts it there again. Its words always come from
  the lens, so correcting a serial corrects the code, and it never goes up
  with a shared ring.
- **Moved text or logos are a cosmetic change, not out of date.** A shared
  ring whose stops are unchanged now says "cosmetic changes" instead of
  "out of date" — a ring printed from the shared copy still lands on the
  right stops. Update Shared Copy sends the new layout either way.

### 0.15.17 — 2026-09-14

#### Added
- **Every ring now carries its serial and motor**, printed small across the
  tape right on the seam line: "AP00148 · H" for a Heden, "· P" for a
  Preston. Once a tape is on a lens it is the only record left, and a ring
  marked on one maker's motor looks exactly like one marked on the other's.
  It never makes a strip longer. On by default; Style ▸ Tape ▸ Print the
  Serial and Motor at the End turns it off for a ring.

### 0.15.16 — 2026-09-14

#### Added
- **Help ▸ Buy Me a Beer…** opens the same code the tour ends on, for
  anyone who goes looking for it rather than waiting for the last page. A
  code to point a phone at if you feel like it; the app does not care
  either way.

### 0.15.15 — 2026-09-14

#### Changed
- **The walkthrough is now a tour of the real window.** The window dims and
  the control being explained stays lit, with a card beside it saying what
  it is for: Add Lens, Add Next in Set, search, collections, the motor and
  twist pickers, the marks table and its half-millimetre arrows, Add Text,
  Add Image, the printer, Print Ruler and Print Ring. Pages about an idea —
  the tape, marking by hand, what Ringr connects to — keep their drawings.
  It still opens once, on the first launch, and stays in the Help menu.
- **The name question is part of the tour**, beside the choices about what
  Ringr connects to, instead of a separate window straight after it. Leave
  it empty to stay Anonymous; a name typed there is not sent anywhere until
  the tour closes.
- **A first launch with no lenses gets an example lens** for the tour to
  point at. It is removed when the tour ends, unless you choose to keep it.

### 0.15.14 — 2026-09-14

#### Fixed
- **Ringr remembers its window size and position.** It opens where and
  how big you last left it, including after an update — some updates used
  to put the window back at its default size. A first launch opens at
  1207 × 882. A window last left on a display that is no longer connected
  opens on the screen you have instead of somewhere you cannot see.

### 0.15.13 — 2026-09-14

#### Changed
- **The window stops shrinking at 1175 × 752.** Any smaller and the text
  and logo controls, the print bar and the marks table no longer all fit,
  so parts of them were cut off. It can still be made as large as you
  like.

### 0.15.12 — 2026-09-14

#### Added
- **Share or update a whole group of lenses at once.** Right-click a
  maker, a type or a model under All Lenses for "Share 6 Lenses in
  Caldwell…" or "Update 2 Shared Copies in Caldwell…". Every lens under
  the group is included, whether its folder is open or not. Update covers
  shared copies you have changed since sharing, and skips ones already
  current. Anything short of a detail a shared ring needs is named in the
  confirmation rather than uploaded half-filled.
- **Text and logos at either end of the strip.** A Start | End switch,
  beside the position of whatever is selected, moves it to the matching
  spot at the other end of the tape. New text and logos land wherever you
  chose last, so it only has to be set once. Start is where the ring
  begins: the datum on a normal ring, the far end on a reversed one.

#### Fixed
- **Selecting a logo far down the strip scrolls to it.** The preview went
  to the top of the strip whatever was selected, so anything placed near
  the far end had to be found by hand.

### 0.15.11 — 2026-09-14

#### Added
- **Thirteen more makers' logos:** Canon, Laowa, Leitz Cine (the round
  badge, and the script on its own), Masterbuilt, Nikon, P+S Technik,
  Schneider, Servicevision, Sigma, Todd-AO, Tokina and Vantage. They
  appear among your images the next time Ringr opens. An image of your
  own that happens to share one of those names is never replaced.
- **Flipping a ring takes its text and logos with it.** Switch Twist
  between Normal and Reversed and each one moves to the matching spot at
  the other end, instead of staying put and needing to be dragged two
  hundred millimetres down the preview. Flipping back puts everything
  exactly where it was.

#### Changed
- **New images start bigger** — 15 mm across instead of 6, which left
  most logos a sliver on 18 mm tape. The size slider now reaches the edge
  of what the tape can print (15.8 mm on 18 mm tape) instead of stopping
  at 14.
- **New text lands in the same place every time:** just under the datum,
  where a lens name goes, rather than wherever the first gap between stops
  happened to be. On a reversed ring, new text and new images go to the
  far end, where that ring starts.

### 0.15.10 — 2026-09-11

#### Added
- **Nudge a logo or a line of text with the arrow keys.** Select it in the
  preview and press an arrow: half a millimetre a press, a tenth with
  Option, five with Shift. It stops at the edge of the tape, the same as
  dragging. A drag gets something roughly in place; this is for the last
  half millimetre that decides whether a logo sits square.
- **Masterbuilt** in the list of makes.

#### Changed
- **A P-touch Ringr hasn't been checked against still prints, and says
  so.** It is laid out for the standard 128-pin head that every TZe
  handheld uses, and the printer log now records that assumption instead
  of making it silently. Nothing is refused on the model a printer
  reports, because those codes are too loosely documented to trust.

### 0.15.9 — 2026-09-11

#### Added
- **Fold a sidebar section away.** Collections, All Lenses and Online
  Lenses each have a chevron beside the title; click it, or the title,
  to fold the section up. Ringr remembers which were folded. All Lenses
  opens again while a search is running, so its answers are never hidden.

#### Changed
- **Section headings sit at the left edge, with what is in them indented.**
  Collection folders and the online folders used to poke out further left
  than the headings they belonged under. A collection's folder now opens
  or shuts wherever you click on it, as the groups under All Lenses do.

### 0.15.8 — 2026-09-11

#### Added
- **Printing over a USB cable.** Plug a P-touch in and it appears in the
  printer list beside the Bluetooth one — no print queue to set up, no
  Terminal, no password. It is two-way, so Check Tape, the low-battery
  guard and the check that a label finished all work over the cable,
  exactly as over Bluetooth. Proven on a PT-D610BT. macOS no longer
  allows the kind of print queue the old USB path needed, so on a
  current Mac it could never have worked; it is kept, as "USB queue",
  only for anybody who made one before.
- **One printer, whichever way it is connected.** The same PT-D610BT over
  Bluetooth and over USB is one printer: its calibration and the ruler
  you printed on it follow the printer, not the cable.
- **Debug Mode**, in the Ringr menu. It adds a Test Strip menu beside
  Print Ring that prints only 20, 40 or 60 mm of the ring, from the end
  it starts at — for checking a printer, a cable or a layout without a
  whole ring's worth of tape.
- **Pinch the preview to zoom** on a trackpad. It drives the same zoom as
  the slider, and holds whatever is under your fingers where it is.

#### Fixed
- **Short labels feed out and cut.** Every job told the printer it was
  the *first* page of several rather than the only one, and a PT-D610BT
  took that literally: it printed the picture, kept it, sat on "Printing,
  please wait", and cut it at the start of the next job. A whole ring
  mostly comes out regardless, which hid it; a short strip did not. Now
  each job is marked as its last page, asks to be cut after every label,
  and asks the printer to report as it goes. With thanks to DITools'
  Labelz, whose notes named the cause.
- **Ringr knows when a label has finished.** It used to wait a guess and
  then ask — and a short strip, which still has to feed the 24 mm to the
  cutter, finished after it had stopped listening, so Ringr said the
  printer "didn't report back". It now listens for the printer saying it
  is done, over USB and over Bluetooth alike.

### 0.15.7 — 2026-09-10

#### Added
- **A shared ring carries what you placed on it.** Text goes up as
  typed, with its position, size and angle. Ringr's own logos go up as
  the name of the file they shipped as — "Caldwell", "Angenieux" — plus
  where they sit, and never as a picture: every copy of Ringr has the
  same files, so whoever takes the ring gets the logo from their own
  copy, in the same place. A logo their copy does not have is left off
  rather than guessed at. Taking a ring with alignment moves the text
  and logos along with the stops.

  Images you imported yourself do not go up, and nor do your notes or
  your printer calibration. **Anything typed onto the ring face does**,
  so a show or a rental house written there becomes public when the
  ring is shared. The share dialogs say so.

#### Changed
- A ring you had already shared with text or a logo on it reads as out
  of date until you share it again, because the copy up there genuinely
  lacks them. Tick them in the lens list and press Share.
- Rings with nothing placed on them go up exactly as before, and older
  copies of Ringr can still read everything — they ignore the new part
  and take just the stops.

### 0.15.6 — 2026-09-10

#### Changed
- **Clicking between lenses does less work.** The preview drew the whole
  ring three times over every time it was shown — once for the picture,
  once for the zoom that fits it, once for its length — and now draws it
  once and keeps it until something that affects it changes. The
  shared-database badges checked every published ring's signature for
  every row of the list, on every click; that now happens once, when the
  database is fetched. Measured clicking between lenses in a collection:
  a little under half the work it was. Some of the delay is the list
  itself redrawing its rows, and that part is not fixed here.

#### Added
- **You can see what you are dragging.** Dragging a lens shows a card
  with its name and mark count, rather than nothing at all until the
  pointer reached somewhere it could land.
- **Drop a lens anywhere on an open collection.** Its name, any lens
  listed in it, the gaps between them, or the "Drag lenses here" line in
  an empty one — the plus shows the whole way, and the collection's name
  lights up so you can see which one it is going into. Before, only the
  name took a drop.

#### Fixed
- Running the test suite no longer writes imaginary print jobs into the
  Bluetooth log in your Caches folder — the one file worth reading when a
  real print goes wrong.

### 0.15.5 — 2026-09-10

#### Added
- **Ringr asks before it talks to anything.** A page of the walkthrough
  names the two places it reaches — GitHub, to see whether there is a
  newer version, and the shared lens database — says what each is for,
  and carries a switch for both. Until that page has been through,
  nothing connects at all: a first launch opens no sockets. Neither
  place is told who you are, and nothing about your lenses leaves the
  Mac unless you share a ring on purpose. The shared-database switch
  now sits in the Ringr menu beside the update one.

#### Changed
- **Both browsers measure their columns instead of guessing them.**
  Widths come from what is actually in the column, so a serial, a date
  or a lens name no longer clips because the constant was picked before
  that value existed. The lens name takes the room it needs; the
  collection or the contributor gives way when the window is narrow.
- One download link that keeps working:
  `releases/latest/download/Ringr.zip` always fetches the newest build,
  rather than landing you on a page to go looking.

#### Fixed
- The first page of the walkthrough no longer runs down through the
  divider and into the buttons. The text area was a fixed height that
  the opening paragraph and its caution overran.

### 0.15.4 — 2026-09-10

#### Added
- **Delete and duplicate in the browse window.** Right-click a row for
  both — that is about the row under the pointer, and duplicating is
  nearly always one lens. Ticked rows get their own Delete in the
  footer, because clearing out six at once is what the ticks are for.

  Either way it is one undo step for the lot. The dialog says how many
  measured marks go with it and that undo brings them back, and it says
  what does not go: a lens in the shared database stays there. Deleting
  your own copy of a contribution is not a retraction — unshare is.

### 0.15.3 — 2026-09-10

#### Added
- **Type down a column in the browse window.** A padlock in the header
  turns the lens list into something you can fill in: serial, motor,
  close focus, and type and format together in one menu. It is where you
  notice a field is blank across the whole shelf, so it should be where
  you fix it — close focus in particular, which until now meant opening
  each lens in turn.

  A mode rather than always-on editing, because the table has already
  spent its clicks: one selects a row and two open the lens. While it is
  unlocked, double-click belongs to the word under the caret and Return
  commits the cell instead of closing the window. It starts locked every
  time. The lens name stays read-only — it is three fields and it is how
  you know which row you are on.

#### Fixed
- **Typing in a close focus asks you to share the lens again.** It
  travelled with a contribution but was not compared against the copy
  already published, so filling one in never turned the ring orange and
  the blank version stayed in the shared database for good. That
  comparison now lives in RingKit with a case for every field that
  travels, so the next one added and forgotten fails a test rather than a
  database.

### 0.15.2 — 2026-09-10

#### Added
- **Share the lenses you have ticked.** The browse window could already
  tick rows and file them into a collection; the one thing it could not
  do with a handful of lenses was publish them, which meant opening each
  in turn. Now there is a Share button on the same ticks. Each lens still
  goes up as its own signed contribution, but you are asked once — how
  many are new, how many replace a copy already up there — and told once
  at the end, by name, if anything did not go. Lenses short of what a
  shared ring needs are counted out rather than uploaded half-filled.

#### Changed
- **The lens list shows the iris and the close focus instead of the mark
  count and the tape width.** Marks was a number you already trust, and a
  lens with none is caught by "not ready to share" in the same window.
  Tape has said 18 mm on every row since the width stopped being a
  choice. Iris is read off the marks, so it cannot drift from them; close
  focus is shown as engraved.

#### Fixed
- **Three buttons no longer offer to add "1 Len".** Inflection reads the
  noun it is given, and a capitalised one defeats it: `1 Lens` came out
  "1 Len" and `2 Lens` came out "2 Lens", wrong in both directions where
  the same markup on a lowercase word is right in both. The three
  title-case buttons — filing, adopting and importing — say their own
  plural now.

### 0.15.1 — 2026-09-10

#### Added
- **The lens cards are shown before they are written.** A sheet carries
  the same show name twelve times, so a typo found after the guillotine
  is a wasted sheet. The card is drawn from the same code that draws the
  PDF, the name can be edited there and redraws as you type, and it says
  how many lenses have no close focus typed in — three blank cells in the
  MF column is worth knowing before the paper is cut.
- **The shared list shows the iris and the close focus.** The widest stop
  is read off the marks, so it appears for every ring in the database
  including ones shared long before the column existed. Close focus
  travels with a contribution now and comes back when one is adopted.

#### Changed
- **A second measurement of the same lens is a disagreement, not a vote
  of confidence.** Nobody measures a lens that already has a shared ring
  unless they think the shared one is wrong — otherwise they would take
  it. The column is called Remeasured, it is orange, and it says to go
  and look. The adopt sheet already lines the two up stop by stop, and
  now says why that is worth reading. It is not always somebody's
  mistake: tooth pitch differs between motor makers, so the same lens
  measured against a different motor honestly reads a little off.
- The count no longer includes you. Every ring with a serial used to tell
  its own measurer that one person had measured it.
- The mark count is gone from the shared list. It said how many rows a
  ring has, which is not a reason to take one or leave it.

### 0.15.0 — 2026-09-10

#### Added
- **Lens cards for a set.** Right-click a collection and choose Lens
  Cards: a PDF of the whole set on a business card, twelve to a Letter
  sheet, to cut up and hand round. A ruled table with the focal lengths,
  how close each one focuses and how wide it opens — primes first, zooms
  at the end, sorted as numbers so a set reads 25, 32, 100. The
  collection's name goes at the top, so naming it for the show names the
  cards.

  The widest stop is read off the marks, which already know it. Close
  focus is a new field beside Serial Number, typed exactly as it is
  engraved — 2' 6" or 0.75m — and never converted.

#### Changed
- The walkthrough covers the twist, the single tape width and the lens
  cards. The twist step sits before the ruler on purpose: the ruler
  follows the ring, and marking a reversed ring against a normal ruler
  puts every stop on backwards.

### 0.14.4 — 2026-09-09

#### Fixed
- **Rings you have already shared stop saying they are out of date.**
  Adding the twist and the moment-of-sharing to a contribution made every
  ring already up read as behind, overnight, without anybody touching
  one. What is compared now is the measurement — the lens, the motor, the
  circumference, the twist, the marks — rather than the bytes around it.
- **Updating a shared ring clears it.** The flag is worked out against
  this Mac's copy of the shared database, and nothing refreshed that copy
  after an upload, so an update went up and then went on saying it was
  behind.
- **Updating says it is an update.** Publishing a ring nobody has seen
  and correcting one people may already have taken are different things,
  and the confirmation said the same words for both.

### 0.14.3 — 2026-09-09

#### Changed
- **One tape width.** The picker offered all six the printer supports,
  which is a list of what the machine can hold rather than what a ring
  wants: 18 mm matches the ring face, 24 hangs over the edges, and 12
  leaves bare metal and costs numeral height worth having on a dark
  stage. It is a fixed label now, and any ring stored under another width
  is put on 18 mm when the library loads.

#### Added
- **Print onto the wrong tape when that is all there is.** Out of 18 mm at
  five in the morning is a real situation, and refusing outright meant no
  ring at all. The refusal now offers **Print Anyway**, once, for that
  job — it is not remembered.

  The strip still comes out at 18 mm, so the stops land where the ruler
  said they would: they run along the tape, and how wide the tape is has
  nothing to do with it. A line prints down each long edge of the strip;
  cut along whichever one has tape outside it and you have an 18 mm ring.

  Check the first one before you trust it to a lens. The lines are where
  the arithmetic says they should be, but what comes out on 24 mm stock
  has not been printed yet.

### 0.14.2 — 2026-09-09

#### Changed
- **Sharing says when it was shared.** The shared database now refuses a
  contribution older than the one it already holds — which is what stops
  a copy of your ring, captured off the wire, being posted back to undo a
  correction or bring a withdrawn ring back. Both signed payloads carry
  the moment of sharing so the database has something honest to compare.
  Nothing shared before this stops working.
- **"Already up to date" is no longer reported as a failure.** If the
  database is holding something at least as new as what was just sent,
  the ring you pressed Share for is shared, and saying otherwise was
  simply wrong.

### 0.14.1 — 2026-09-09

#### Added
- **The stop series can lay in the ticks between the stops.** A Preston
  is marked in thirds as often as not, and every one of those tick rows
  had to be added by hand. Each series now offers *Stops Only*, *With
  Half-Stop Ticks* or *With Third-Stop Ticks*. Like the stop positions
  they are a scaffold — rows to type your readings into, evenly spaced so
  they come out in the right order with room between them.

#### Changed
- **The Sort button is gone, and the marks keep themselves in order.** It
  sorted the rows by position, which the printed strip never depended on
  and which was almost always already true — marks are added at the end,
  and the series lays them in ascending. The one time the order does
  drift is typing a smaller number into a row already down the list, and
  that is exactly when nobody thinks to press a button for it. The list
  puts itself right when you finish editing, without moving a row out
  from under the cursor.

### 0.14.0 — 2026-09-09

#### Added
- **Rings can twist the other way.** Some DPs want the iris closing down
  counter-clockwise. **Twist** sits on the main row beside Type, Format
  and Motor: *Normal* is a Preston as it comes, *Reversed* lays the same
  measurements out mirrored, so a stop read at 47 mm prints at
  (circumference − 47). Nothing about the measuring changes — you read the
  lens against the ruler exactly as before — and the numerals stay
  upright. What changes is the order the stops come in as the barrel
  turns, which is the whole point.

  The ruler follows, and says so. Marking a reversed ring against a normal
  ruler puts every stop on backwards and the two strips look identical on
  the bench, so changing the twist warns you there and then, and a ruler
  printed for the other twist is called out ahead of the printer and
  calibration warnings.

  It travels with a contribution too. The shared database shows it in all
  three places you meet a ring — a column in the browser, a flag on the
  row in the sidebar, and a line in the sheet you decide from — and
  adopting a ring keeps the twist it was measured with rather than
  applying yours.

#### Changed
- The preview goes to whichever end of the tape the ring begins at.
  Reversing moves every stop to the far end, so staying at the top would
  leave you looking at blank tape.

#### Fixed
- **A lens with nothing on it can be deleted.** Lenses are filed by make,
  then type, then model; one with none of them fell into the blank group
  at the bottom, one fold down, where the row is a folder rather than a
  lens — and a folder has no menu to delete from. A lens with nothing to
  group by is now a row of its own at the top of the list. **Delete
  Lens** joins the File menu on ⌘⌫ as well, acting on whatever is
  selected.

### 0.13.6 — 2026-09-09

#### Changed
- **Add Text and Add Image start at the top of the tape**, however many
  stops the ring has. A new overlay used to go in the widest clear run
  between stops, which on a long ring can be anywhere — measured on a
  ring with stops every six millimetres to ninety and one at two hundred,
  it landed at 145 mm, far past anything the preview was showing. Add
  Text looked like it had done nothing. It now goes fifteen millimetres
  in, using a clear run near the top when there is one and sitting over a
  stop when there is not. The ring still says which stops an overlay is
  printing over, and "Move to widest gap" is there for the old placement.

### 0.13.5 — 2026-09-09

From an outside QA pass over the whole codebase. Two of these lose data.

#### Fixed
- **A library that will not load no longer becomes an empty one that
  saves.** If `library.json` failed to decode for any reason, Ringr
  started empty — and the first write of the launch, seeding the starter
  logos, saved that empty library over the top of the file it could not
  read. Every measured lens was gone and the app looked freshly
  installed. The unreadable file is now moved aside as
  `library-damaged-<date>.json` before anything is written, you are told
  where it went, and if it cannot even be moved then Ringr refuses to
  save at all until somebody has looked. There is a rolling
  `library.json.bak` behind every save as well, which turns this whole
  class of failure into "lost the last edit".
- **Restoring a backup keeps its logos.** A restore matches images by
  what they contain, so a logo already on the new Mac is recognised
  rather than duplicated, and every ring is pointed at the copy that is
  there. The list of images was not following the rings through that
  step, so the two ended up naming different things and every logo
  overlay in a restored library came back blank. This is what "new Mac,
  restore my backup" did, every time, because the bundled logos are
  seeded per machine.
- **A new bundled logo cannot overwrite one of yours.** Seeding matched
  existing images by substring, so an image you had named after the same
  maker — "Hawk V-Lite sticker" contains "hawk" — would have been
  replaced by ours the first time a release shipped a new starter file.
- **Sharing a collection remembers which lenses went up** even when the
  collection itself fails to upload. They were on the server with the
  library unaware, so there was no way to see them and no way to take
  them down.
- **Exporting no longer deletes the old backup before writing the new
  one.** It is built beside it and moved into place, so a failure costs
  nothing. Overwriting yesterday's backup is what backups are for.
- **A library survives a field it has never seen.** Marks — and the
  library itself — required every field they knew about, so the next one
  added would have failed to decode every library already measured, and
  the bug above would then have erased them.

#### Changed
- The ruler sheet no longer says "plus 0 mm to lap over the seam".

### 0.13.4 — 2026-09-09

#### Changed
- **One way to make a collection, not two.** The bar along the bottom of
  the sidebar carried a New Collection button that did exactly what the +
  beside the Collections title does, two rows above it — same action,
  same prompt. The bar keeps what it was really for, the number of
  lenses, which now says so in words.

### 0.13.3 — 2026-09-09

#### Changed
- **Every button whose label is a glyph and nothing else now says what it
  does** when you rest on it: clearing either search box, taking an
  overlay off a ring, removing a mark, and the overlay chips, whose
  selection is a toggle that a chip does not look like.
- The buttons that already say what they do say **how to reach them**
  instead — Add Lens, Add Next in Set, Add Mark. A shortcut nobody can
  find is a shortcut nobody has. Check Tape and Print Ring say what they
  will do rather than restating their own labels.
- **"Add Next in Set" looks like a button.** Borderless and caption
  sized, it read as a note about the button above it. It is bordered and
  full width now, under the prominent one and plainly secondary to it.

### 0.13.2 — 2026-09-08

#### Added
- **A list view of your own library**, next to the titles of both
  Collections and All Lenses — the window the shared database already
  had, pointed at your own shelf. The sidebar files lenses by make and
  model, which is right for finding one you can already name and wrong
  for every other question: which of these still has no type on it,
  which went up before the marks were checked, what is actually in that
  set. Sortable columns, because those questions are all orderings. Tick
  rows to file several into a collection at once; double-click a lens to
  open it, or a set to see what is in it.

#### Changed
- Section titles in the sidebar, and the buttons beside them, are twice
  the size they were, and now come from one place — three sections had
  been carrying their own sizes in three files and had already drifted.
- The shared section is called **Online Lenses**. At the new size the old
  name did not fit beside its three buttons: measured, it wants 199
  points in a space with 148, and came out as "Online Le…". Named for
  what it lists rather than what it lists from.

#### Fixed
- **The Keychain question is answered by Ringr rather than by the
  system.** A Mac with no default Keychain is unusual but not
  impossible, and on one the first attempt to store an identity handed
  the problem to macOS, which put up its own alert — "a keychain cannot
  be found to store contributor" — offering **Reset To Defaults**. A
  destructive button, on a first run, about a keychain, with no
  explanation of what it would reset, and the app sat behind it with no
  window. Ringr asks first now, without letting anything on screen, and
  explains it in its own words. A merely locked Keychain still asks to be
  unlocked, which is the one time prompting is right.
- **Sharing says why it cannot.** All four signing actions used to give
  up in silence when there was no identity — press Share, nothing
  happens, no reason. On a Mac with no Keychain that was the whole
  experience of trying to share.
- **Counts read as English.** `^[9 lens](inflect: true)` is read where the
  literal is written, so five alert messages, the adopt sheet and the
  shared browser's footer were printing the markup exactly as typed
  rather than "9 lenses". One of them hid a second fault: it would have
  said "2 lenses is short of something" even had the markup worked.

### 0.13.1 — 2026-09-08

#### Fixed
- **The walkthrough stays where it is put.** On one machine the whole
  first-run panel drifted around under an animation meant for a drawing
  inside it — "like the dvd player screen saver bouncing on the corners".
  The illustrations loop by sweeping a value from nought to one, and that
  sweep was animated into place with `withAnimation` from `onAppear`.
  `withAnimation` sets the animation for the entire update, not the part
  that asked for it, and `onAppear` arrives while the sheet is still
  working out where its own contents go. Lose that race and the panel's
  layout is caught by the same animation — which, being set to repeat for
  ever, never finishes. The content spent the whole time travelling
  toward where it belonged and never got there. Whether you lose the race
  is a matter of timing, which is why it appeared for one person and
  never on the machine it was written on. The sweep is read off a clock
  now, so there is no animation to be caught by.
- Illustrations are clipped to their card, so nothing one of them draws
  can end up outside the box it belongs in.

### 0.13.0 — 2026-09-08

#### Fixed
- **The logo printed.** It appeared in the preview and came off the
  machine blank: the printer built its own renderer and left the overlay
  images out of it. Text overlays were fine, which is what made it look
  like an image problem rather than a missing argument. There is one
  renderer now, and the preview and the printer both use it — two call
  sites building the same thing are two chances to leave something out,
  and only one of them tells you.
- **A second label prints without power-cycling the printer.** After
  sending a job the app slept a second and then asked "have you
  finished?" every couple of seconds for twenty seconds. Measured on a
  nine-millimetre label: fifteen requests, no reply to any, and the
  printer would not answer the *next* job either. Being talked at while
  it feeds and cuts leaves it deaf. It now waits out the tape and the
  cutter and asks twice, quietly.
- The link is handed back properly when a job ends, and the app waits for
  it to be gone rather than assuming. If the channel still refuses, the
  link underneath is rebuilt rather than the channel retried on top of
  it.
- **A whole row in the lens list is clickable.** The tree was built from
  nested disclosure groups, so every lens sat inside a container that
  indented it, and the row highlighted was not the view being clicked.
  The tree is flat rows now, with the indent drawn inside them.
- The marks table follows you to the bottom instead of leaving a new mark
  off the end of the list.
- Angénieux has its accent back in the image library. Its file had to
  lose one — a non-ASCII name inside a signed bundle breaks the
  signature — but what an image is called is not what it is named on
  disk.

#### Added
- **Add Next in Set.** Entering a set is the same five fields over and
  over with two changing: make, model, type, format, motor and the ring's
  style come across, and focal length, serial and marks do not.
  Deliberately not a duplicate — a set of rings all carrying the first
  lens's measurements would look right and be wrong on every lens but
  one.
- The Caldwell logo.
- A record of what the Bluetooth link does, written to
  `~/Library/Caches/ringr-bluetooth.log`. Five fixes went in on argument
  alone before this existed and none of them were the fault; one made it
  worse.

### 0.12.0 — 2026-09-08

#### Added
- **Images can be turned**, in eighths of a turn, on a slider beside the
  size. Anything finer is a nudge nobody asked for on a strip 15.8 mm
  across, where a logo three degrees off reads as a mistake rather than a
  choice.
- **A shared lens keeps its type.** Every shared ring had been filing
  itself under a folder called "—", because the payload never carried
  one. Type and format travel now.
- **A standard for sharing, not for existing.** A ring goes up with
  marks, make, model, focal length, type and motor, or not at all —
  somebody downloading it cannot ask you what it was. Motor is on the
  list because it is the one field that changes what the numbers mean.
  Serial is not: plenty of lenses turn up without a legible one, and
  losing real measurements to a formality is the wrong trade. Your own
  list stays exactly as forgiving as it was.
- **A shared lens says when the copy up there has fallen behind** the one
  here. A shared ring is a signed snapshot and cannot follow later edits,
  which was right and also invisible.

#### Fixed
- **A turned image was being cut off.** The box was sized from the
  unrotated picture and the picture turned inside it, so at anything but
  a quarter turn the corners went outside it. The turn also now happens
  in millimetres before anything maps to dots — dots are not square at
  180 × 360, so turning in dot space sheared a logo on the way round.
- A grouping level nobody filled in is no longer a level. Where every
  lens at a step leaves the field blank, the step is skipped rather than
  showing an empty folder — but only when *all* of them are blank, or an
  unmarked lens would appear to be a prime.

### 0.11.0 — 2026-09-08

#### Added
- **The shared database is kept on this Mac.** A signed ring is about
  three hundred bytes, so the whole thing fits locally with room to
  spare. It is fetched on launch and whenever you press refresh, which
  says how old the copy is.
- **Shared lenses are listed, not searched for.** Filed by make, then
  type, then model, exactly like your own — the box at the top narrows
  the tree rather than being a search you have to run. Nothing to wait
  for; it is a copy on this Mac, so it works on a cart with no signal.
- **A lens you own says when somebody else has measured it**, right in
  the list. That is the difference between a feature you have to remember
  and one that tells you.
- Taking a shared ring asks the server about that ring first. A local
  copy cannot know about a withdrawal — a retraction is an absence, not a
  record — so a stale copy would otherwise go on offering exactly the
  ring somebody had already pulled.

#### Changed
- Groups start collapsed, in both lists, and open again while you are
  searching. A search that leaves its answer inside a closed folder is
  worse than a list that was too long.
- **The walkthrough opens once, on the first run**, and then only from
  the Help menu. It used to open every launch until somebody ticked a box
  to stop it.
- New icon: a hand unit with a marked ring on the motor. It keeps a
  silhouette at the sizes the Dock actually uses, which the wordmark
  never did.

### 0.10.4 — 2026-09-07

#### Fixed
- **"Ringr is damaged and can't be opened", the other cause.** Found by
  the same person who spotted the first one, still seeing it after that
  was fixed — because this was a second, unrelated fault behind it.

  One bundled logo was named `Angénieux.png`. macOS stores that name
  decomposed — `e` plus a combining acute — while the zip carried it
  composed, as a single `é`. Archive Utility, which is what double-clicking
  a download uses, writes it back decomposed. The signature had sealed the
  composed form, so codesign reported the same file both added and
  missing, and the seal broke. Same name on screen; different bytes.

  The file is plain ASCII now. It is still called Angénieux in the image
  library, because what an image is *called* is data, while what it is
  *named on disk* has to survive being unzipped by four different tools.
  Accents are folded when matching starter images, so anybody who already
  had it keeps the one they have rather than acquiring a second.

  Releasing now refuses to publish if any name inside the bundle is not
  plain ASCII.

### 0.10.3 — 2026-09-07

#### Changed
- New icon, drawn larger in its frame so it holds together at the sizes
  the Dock and Finder actually use.

#### Added
- **Every release is now checked after it is published**, not only after
  it is built. The file GitHub serves is downloaded, extracted with plain
  `unzip`, and refused if a stray file lands inside the bundle, the
  signature stops verifying, Gatekeeper says no, the ticket is missing,
  either architecture is absent, or the version inside disagrees with the
  tag. A local archive that passes proves the build, not what came back
  down the wire.

### 0.10.2 — 2026-09-07

#### Fixed
- **"Ringr is damaged and can't be opened."** Reported by somebody who
  had seen it before and knew why, which is the only reason it was found.

  macOS stores extended attributes, and a zip carries them as AppleDouble
  side files — `._Ringr`, `._CodeResources`. Every release so far wrote
  those *inside* the bundle's own paths. `ditto -x` puts them back where
  they belong and everything is fine; Finder's Archive Utility, The
  Unarchiver, Keka and plain `unzip` write them out as real files inside
  the app, and a file the signature does not know about breaks the seal.
  What the downloader sees is that the app is damaged and should be
  binned.

  Downloads are now zipped from a staged copy with its attributes
  stripped and the rest sequestered beside the bundle rather than in it.

  Every check before this used `ditto` to extract, which reassembles
  those files and so passes on an archive that breaks for anybody using
  anything else. Releasing now extracts with plain `unzip` and refuses to
  publish if a single stray file lands inside the bundle or the
  signature stops verifying. Testing with the friendliest possible tool
  is how this shipped four times while every check said it was fine.

### 0.10.1 — 2026-09-07

#### Added
- **Ringr asks what to call you** on the first launch that has no name.
  The name beside a shared ring is the one part of this app other people
  read, and it was set in a panel nobody had a reason to open — so the
  likely outcome was a database full of Anonymous. Never on top of the
  walkthrough, and "Not now" means this launch, not never.
- **Your name is in the toolbar**, reading "Set a name" until there is
  one. Clicking it opens the identity panel either way.

### 0.10.0 — 2026-09-07

#### Added
- **"This ring printed and matched."** The strongest thing anybody can
  say about a measurement they did not take, and the only claim in the
  shared database that is not itself another measurement. Signed, one per
  person per ring, and never your own — vouching for your own
  contribution is a claim about a ring by the only person already known
  to believe it.
- Confirmed counts show wherever a ring is being judged: a column in the
  browse window and a line on the ring itself.

- **Shared collections.** A set somebody assembled — "the Cooke S4s at
  Panavision Woodland Hills" is a day of work that should not have to be
  repeated by the next person on that stage. Sharing one puts its lenses
  up as rings in their own right first, because a collection is
  membership and nothing else. Browse them under Collections in the
  browse window; taking one brings its rings in and makes a collection of
  your own holding them.
- Membership stays a **reference, not a copy**. A ring belongs to whoever
  measured it: withdraw it and it leaves every collection naming it,
  rather than living on where nobody can take it down.
- A shared collection is **marked in the sidebar** — coloured, badged and
  labelled "(shared)" — because being public is worth seeing without
  opening a menu.
- **Add Lens** is a proper button at the top of the sidebar rather than a
  small one at the bottom.

#### Changed
- Deliberately **not** a rating. An average over two people means very
  little, and a low score would be ambiguous in the way that matters
  here: a ring that does not match your lens may be a bad ring, or your
  32 mm may simply not be their 32 mm. So there is no negative, and a
  ring nobody has confirmed shows a dash rather than a zero — nobody has
  said it is right yet, which is not the same as somebody saying it is
  wrong.

### 0.9.1 — 2026-09-07

#### Fixed
- The two buttons in the Online Lens Database header jumped as the
  pointer arrived. A sidebar section header carries a collapse control
  that AppKit draws on hover at the trailing edge — exactly where they
  were — and it reflows the header rather than overlaying it, so holding
  its width open moved them twice instead of not at all. The title is an
  ordinary row now, and there is no section header for anything to
  appear in.
- "Measured by" printed a bare "1" beside "3 people", so the one number
  that says whether a ring has been corroborated read as a different
  kind of number. One person, three people.

### 0.9.0 — 2026-09-07

#### Added
- **The online lens database.** A section under the lens list that looks
  up rings other people have measured — by serial first, because rental
  houses re-rent the same glass and a ring off *this* lens is worth far
  more than one off another copy of the model.
- **Nothing arrives without being asked for, and nothing of yours leaves
  unless you go and share it.** No upload on save, no prompt after
  measuring. Sharing is its own action, and it is the claim that the ring
  is right.
- **A shared ring is never pasted in at its own numbers.** Where zero sits
  depends on where that person stuck their tape and what they lined the
  end line up against; the spacing between stops is what belongs to the
  iris. So you pick a stop, say where it sits on your ring, and the rest
  follows at the spacing they measured.
- **A ring you already own gets a comparison instead**, lined up on the
  first stop you both have and shown stop by stop. Not averaged — that
  would invent a third ring nobody measured.
- **An adopted ring is yours immediately**: its own id, edited freely, and
  resharing it replaces *your* contribution rather than theirs. It keeps
  a credit line saying whose measurement it began as, and the credit
  stays with whoever measured it however many hands it passes through.
- **An identity, not an account.** A key made on this Mac signs
  everything you share, so a ring cannot be posted under somebody else's
  name. Your display name sits beside its fingerprint — two people are
  allowed to choose the same name — and changing it re-labels everything
  you have ever shared, because a contribution records the key and not
  the name.
- **Unshare.** A ring shared before it was tested, or found wrong since,
  can be taken back down. Signed, so only the identity that put one up
  can remove it. Copies anybody already took stay where they are: that
  ring became theirs when they adopted it, and reaching into somebody's
  library to remove a lens they may be working with today would be worse
  than leaving a bad one up.
- **A ring knows which shared ring it is a version of** — the reference,
  not a credit line, since a name can change and two people are allowed
  to pick the same one. Recorded when a ring is adopted, when a working
  copy is made of one already shared, and kept pointing at the original
  through however many hands it passes.
- Notes, overlays, style and printer calibration do not travel. A serial
  plus a rental house plus a date says which lenses were on which job,
  and a calibration is one machine's feed error.

### 0.8.1 — 2026-09-07

#### Fixed
- **Ringr now runs on Intel Macs.** Every release until this one was
  built for Apple silicon only, because that is what it was built on and
  nothing said otherwise. On an Intel Mac such an app does not merely
  refuse to start — macOS reports it as *damaged, move it to the Trash*,
  which reads as a broken download rather than the wrong architecture.
  Builds are universal now, and a release that is missing either slice
  is refused before it can be published.

### 0.8.0 — 2026-09-07

#### Added
- **Ringr checks for a newer release.** Once when it opens, and every
  couple of days after that if it is left running — it lives on a cart
  for a week at a time. Until now a copy downloaded in September would
  have stayed on that version forever, because the only place a new one
  is announced is a page nobody revisits.
- The notice appears **only when there is something newer**: no
  interruption to say nothing has changed, and a failed check on a
  location with no signal is silence rather than an alert. *Check for
  Updates* in the Ringr menu answers either way, since a check you asked
  for should say something.
- **Skip This Version** stops it mentioning that release again while
  still offering later ones, and *Check Automatically* turns the whole
  thing off. The check sends nothing but the request — no identifier,
  nothing about the library or the machine.
- Ringr does not install anything. It opens the release page; you drag
  the new one into Applications over the old, and your lenses, images
  and collections are untouched.

### 0.7.0 — 2026-09-07

#### Added
- **Backup and restore.** A `.ringr` file holds the lenses, the images
  they use and the collections they sit in. It is an ordinary zip, so it
  can be renamed and opened by anything — the point of a backup is that
  it outlives the app that wrote it. Double-clicking one opens Ringr.
- **Collections export on their own** — one, several, or the whole
  library, chosen in the export sheet. They carry their rings rather than
  just naming them, so a collection arrives on somebody else's Mac as a
  working set of lenses, and a lens in two of the chosen collections
  travels once with both folders still naming it. Deliberately *without* the printer calibration: that is
  a correction measured for one particular printer, and applying it to
  someone else's would scale their rings by our feed error.
- **Nothing is imported until you have seen what it would do.** The
  preview says what is new, what is already there, what has changed since
  the backup and what looks like a lens you already have — and each one
  has a tick box, so a set can be taken in part. Images and collection
  membership follow the ticks. Merge adds, Replace restores, both are one
  Cmd-Z.
- Images are matched by content rather than by id, so the same logo
  arriving in two collections does not become two logos, each with its
  own threshold.
- **Make is a menu** of manufacturers, with the list editable. Renaming
  one rewrites every lens carrying it, which is how "ARRI" and "Arri" —
  two folders in a sidebar that groups by make — get merged back into one.

### 0.6.0 — 2026-09-07

#### Added
- **The walkthrough covers the whole app**, not just the core job. Six
  new steps: the grouped, field-searchable list; collections; the
  half-millimetre nudges, twenty-five undo steps and the delete
  confirmation; placing text and logos on a ring; what the threshold
  slider does to an imported logo; and what the printer is asked before
  a job goes near it. Still drawn rather than screenshotted, so it
  cannot go stale when a control moves.

#### Changed
- The package, the executable and the source folder are called Ringr
  too. The Application Support folder and the bundle identifier
  deliberately keep the old name: one holds every measured lens, the
  other holds the Bluetooth permission.
- Builds now happen outside iCloud. The file provider re-stamped
  `com.apple.FinderInfo` onto the bundle moments after it was cleared,
  and codesign will not sign over it.

#### Fixed
- **The test suite had not run in full for some time.** It aborted four
  tests in, and the abort read as a pass. Behind it, ninety-nine tests
  had not been running, and the accuracy tests that had been running
  were measuring nothing: they scanned the edge of the tape the ticks
  used to be on, found no ink, and every assertion that counted or
  zipped its way through the empty result passed. The bands are derived
  from the style now. The renderer was correct throughout — measured
  directly, the ruler's numerals sit within 0.12 mm of their ticks.
- **Releases were signed with the wrong certificate.** The identity was
  picked by a regex alternation, which is not precedence: it took
  whichever certificate the keychain listed first, and so ignored the
  Developer ID one. codesign also ran with its output discarded, so a
  failure left the linker's ad-hoc signature in place and looked built.
- Ringr is notarised and stapled, so a download opens without warnings
  and without a network.

### 0.5.0 — 2026-09-06

Named **Ringr**, with an icon.

#### Added
- **Collections.** Named sets of lenses — a DP's kit, a job — built by
  dragging lenses onto a folder. Membership only: a lens in a collection
  is the same lens as the one still grouped under its make, can be in
  several at once, and is untouched when a collection is deleted.
- **Motor** field, recording which motor a ring's marks were taken
  against, since tooth pitch differs a little between makers.
- **Grouped, searchable lens list.** Make, then Type, then Model, with
  focal lengths sorted as numbers so a set reads 21, 35, 100. Search can
  be aimed at one field, which matters when "Prime" is a type on one lens
  and part of a model name on another.
- **Undo and redo**, 25 steps, on Cmd-Z and in the toolbar.
- **Delete confirmation**, saying how many measured marks are about to go.
- **Animated walkthrough**, in the Help menu and on launch until told
  otherwise. Opens with the two things that cost tape if missed: 18 mm
  tape, and that a ring marked against one motor reads slightly off
  against another.
- **Model** and **Format** fields, and Type as a dropdown.
- Half-millimetre nudge arrows on each mark.
- Version and build number, from one place in the source.

#### Changed
- Lenses and rings merged into one list. A ring is only ever the marks of
  one lens, so keeping two lists let a ring point at the wrong lens or at
  none.
- Preview stands on end, so the numerals — which are turned a quarter
  turn on the tape — read the right way up.
- Preview zoom runs from the whole strip to 3x, opening a third along.
- Ticks and numerals moved to the far edge of the tape.
- Ring circumference is one remembered number, 207 mm, sizing both the
  ruler and the ring strip.
- Fine mode (180 x 360 dpi) by default, with a check that catches a
  printer ignoring it.

#### Fixed
- **Crash** when a text field finished editing after its row was deleted.
  Marks were addressed by array position; they are addressed by identity
  now, which also stops an edit landing on the wrong mark after a sort.
- **Undo appearing to do nothing** after adding a mark and deleting it.
  Both were named the same and folded into one step, which restored the
  state already on screen.
- **Cmd-Z ignored** immediately after a change — a focused text field
  keeps its own undo, and menu items validate lazily.
- The Bluetooth permission prompt returning on every launch: the app is
  signed with a development certificate rather than ad-hoc, so its
  identity survives a rebuild.

### 0.4.0 — 2026-09-05

#### Added
- **The ruler is printed by the app.** Both strips now come off the same
  printer at the same scale, so the printer's feed error lands on each
  equally and cancels — a stop marked at 47 on the ruler prints at 47 on
  the ring, calibrated or not.
- Full-width datum line at each end of both strips, to register and cut
  against.
- Calibration strip and per-printer feed correction.
- Printers panel: what is here, what tape it holds, and remove.
- Low battery is refused before tape is spent, with the option to go
  ahead. A low battery warning halts the printer mid-job, which is why a
  ring once printed without cutting.

#### Fixed
- **Jobs hanging on "Receiving, please wait".** The whole job went out in
  ninety milliseconds while the tape takes eight seconds; anything past
  the printer's buffer was lost and it waited forever for lines it had
  been promised. Raster is now fed at the speed it prints.
- **A silent printer reported as a successful print.** Writes to a paired
  but sleeping printer are accepted and discarded, and the status read was
  wrapped in `try?`, so the job vanished and the app said it had printed.
- Completion is confirmed by polling the phase byte, since this printer
  sends no automatic status at all.

### 0.3.0 — 2026-09-05

#### Changed
- **Bluetooth goes over IOBluetooth RFCOMM.** The `/dev/cu.*` serial node
  never carried a byte to this printer — it exists for any paired device,
  accepts writes and discards them, connected or not. Tested directly:
  still discarded after the baseband link was up and the device reported
  connected.
- Replies are waited for where they arrive. IOBluetooth delivers channel
  data on the main run loop, not the thread that opened the channel: the
  same request that timed out after 26 s came back in 1.3 s once the main
  loop was kept turning.

### 0.2.0 — 2026-09-04

#### Added
- macOS app: lens list, marks table, live preview, printing.
- USB support by way of a raw CUPS queue — untested, and write-only, so
  it loses the tape check and the battery guard. See `Docs/usb-testing.md`.

### 0.1.0 — 2026-09-04

#### Added
- RingKit: marks, layout, and the Brother raster protocol.
- **Ticks are stamped at whole-dot positions.** A 0.8 mm tick is 5.67
  dots at 180 dpi, and anti-aliasing a fractional-width bar then
  thresholding it leaned every mark 0.088 mm the same way — far too small
  to see, quite large enough to matter.
- 18 mm tape geometry from Brother's raster reference: 128 pins, 16 bytes
  a line, 8 dots of offset and 112 printable, on exact byte boundaries.
- PackBits verified against the manual's own worked example.

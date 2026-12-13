# Waystation

![Waystation bins holding trading cards, mailers and supplies](images/waystation.jpg)

Modular 3D-printed bins for trading cards in transit.

Waystation is a temporary home for cards on their way somewhere else: going out in the mail for a
TCDB trade or an eBay sale, stashed after you buy them at a show or shop, or waiting while you
rearrange your collection boxes. Cards stand upright where you can see them, flip through them and
pull one out quickly. Each bin is sized for a specific kind of holder, and the bins key together
into whatever layout suits the job, then come apart again when the job changes.

## What makes it work

- **Cards stay upright.** Each pocket is sized front to back for the shortest item it holds, so a
  card that tips over comes to rest leaning on the far rim with its top still showing, instead of
  lying flat in the bottom of the bin.
- **Any bin joins any other.** Every bin is built on the same 97 × 73 mm grid, with a key slot
  centred on each grid unit along every side. A small tapered key drops into the slot between two
  bins and wedges them together.
- **Supplies stay with the cards.** The Team bags bin has a trough behind the bags for pens, tape,
  penny sleeves and spare toploaders. The Envelopes bin has an open step behind the envelopes and
  a holder for the key pusher tool.
- **Easy to print.** No supports on any part, in PLA and PETG.

## The bins

| Bin | Grid units | Footprint | Holds |
|---|---|---|---|
| Standard | 1 × 1 | 97 × 73 mm | Raw and sleeved cards, 3 × 4 toploaders, magnetic holders and semi-rigid holders |
| Two-mini | 1 × 1 | 97 × 73 mm | Two stacks of minis side by side |
| Slabs | 2 × 1 | 194 × 73 mm | Graded slabs (PSA, BGS, CGC, SGC, TAG) and magnetic holders, standing on their long side |
| Team bags | 2 × 3 | 194 × 219 mm | Two stacks of team bags with the flap open, lying flat, plus a supply trough behind them |
| Envelopes | 1 × 3 | 97 × 219 mm, 150 mm tall | Mailers and envelopes standing on edge (see below), plus the supply step |

All bins except Envelopes are 54.5 mm tall.

The Envelopes bin takes anything that can stand on an edge up to about 7 in (182 mm) long:

- Pocket card mailers, single and double pocket
- #10 envelopes, on their short edge
- Bubble mailers #000 (4 × 8 in), #00 (5 × 10 in) and #0 (6 × 10 in), on their short edge

## Putting a layout together

1. Set the bins side by side or front to back, lining up their edges.
2. Drop a key into each slot where two bins meet, narrow end first. An arrow on the key points to
   that end. Push it down by hand until it stops.
3. To take a layout apart, lift the keys out. If one is stuck, push the key pusher's pin up
   through the small hole under the slot to free it.

Every bin is wider (97 mm per grid unit) than it is deep (73 mm), so all bins sit with their long
side running left to right. You can turn a bin around to face backward, but not a quarter turn: its
key slots would no longer line up with its neighbours. Keep the tall Envelopes bin at the back or
side of a layout so it doesn't block the bins behind it.

Waystation is meant to be set up and taken down where you need it, not moved around assembled. The
keys hold the bins together on the table, but they won't hold a bin that's lifted by its neighbour.

## Printing

### Materials

Waystation was tested in PETG. PLA should work fine too, so use whichever you have.

- **PLA** prints easily and comes out a little stiffer and crisper, which helps the keys hold their
  taper.
- **PETG** is a little tougher, so the thin walls around the key slots and the key pusher's pin
  flex instead of cracking.

Whichever you use, seat the keys by hand without forcing them.

**Colour-coding.** Consider printing each bin type in its own colour, with the keys in a contrasting
colour, so you can tell the bins apart at a glance.

| Part | Orientation | Filament (Lightning / gyroid) | Cost[^cost] (Lightning / gyroid) |
|---|---|---|---|
| Standard | Upright, as modelled | 45 g / 47 g | $0.68 / $0.71 |
| Two-mini | Upright | 56 g / 71 g | $0.84 / $1.07 |
| Slabs | Upright | 90 g / 119 g | $1.35 / $1.79 |
| Team bags | Upright | 227 g / 237 g | $3.41 / $3.56 |
| Envelopes | Upright | 212 g / 222 g | $3.18 / $3.33 |
| Connector key | Standing on its narrow end | 1.3 g each | $0.02 each |
| Key pusher | Lying flat | 4 g | $0.06 |

Filament figures are estimates for the settings below; your slicer's numbers will differ a little.
One of each bin, ten keys and the key pusher come to about $9.50 in filament with Lightning
infill, or $10.50 with gyroid.

[^cost]: Costs are for filament only, at $15/kg: a typical price for a 1 kg spool of basic PLA or PETG
    in late 2026. Multipacks often cost about half that. Prices vary by brand and sale, and these
    figures leave out electricity, failed prints and waste.

### Printer size

The two largest parts set the minimum printer size:

| Part | Size (L × W × H) |
|---|---|
| Envelopes | 219 × 97 × 150 mm |
| Team bags | 219 × 194 × 54.5 mm |

A 220 × 220 mm bed fits both, but each leaves only about 1 mm to spare, so turn off the skirt and
brim for those two parts. Printers under about 200 mm in both directions can print every bin except
Team bags and Envelopes. The rest of the bins are 97 or 194 mm wide and 54.5 mm tall.

### Settings for the bins

| Setting | Value |
|---|---|
| Layer height | 0.28 mm (with a 0.4 mm nozzle) |
| Walls (perimeters) | 2 |
| Top / bottom layers | 3 / 4 |
| Infill pattern | Lightning for light home use, gyroid for heavy use |
| Infill density | 15% |

Lightning infill only fills in under top surfaces, so it uses the least filament and prints fastest.
That's fine for light home use. For heavy use, such as every day in a card shop, at shows or while
packing orders, use gyroid: it braces the walls in every direction, including around the key slots,
where the keys push outward. If your slicer doesn't offer Lightning, use gyroid. Setting names vary a little between slicers (walls are "perimeters" in some, "wall loops" in others).

### Settings for the keys

Print keys with fine layers (0.12–0.16 mm) and 100% infill, so the taper comes out
accurate. Print one key first and try it: if it sticks up above the rim or sinks below it, the keys
can be made slightly smaller or larger. Only the keys need reprinting.

Print the key pusher at 100% infill.

## Files

| File | Part |
|---|---|
| `waystation_standard.stl` | Standard bin |
| `waystation_two_mini.stl` | Two-mini bin |
| `waystation_slabs.stl` | Slabs bin |
| `waystation_team_bags.stl` | Team bags bin |
| `waystation_envelopes.stl` | Envelopes bin |
| `waystation_connector_key.stl` | Connector key (print one per joint, plus a few spares) |
| `waystation_key_pusher.stl` | Key pusher tool |

## Known limits

- #1 and larger bubble mailers don't fit the Envelopes bin. Outside sizes vary by brand, so check
  yours against the 182 mm limit.
- Finger windows only work on sides that aren't joined to another bin.

## Trademarks

Brand names appear in this project only to describe which card supplies fit. Waystation isn't
affiliated with or endorsed by any of these companies.

- Magnetic holders include ONE-TOUCH holders from Ultra PRO.
- Pocket card mailers include Armalope mailers from Card Shellz, LLC.
- PSA, SGC and BGS (Beckett Grading Services) are grading brands of Collectors.
- CGC is a brand of Certified Guaranty Company, part of the Certified Collectibles Group.
- TAG is a brand of Technical Authentication & Grading, LLC.
- TCDB is the Trading Card Database, run by Trading Card Database LLC.
- eBay is a trademark of eBay Inc.

All other trademarks are the property of their respective owners.

## License

Copyright © 2026 Aaron Kuhn.

Waystation is licensed under
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
(CC BY-NC-SA 4.0). You may print, use, share and remix these files with credit. You may not sell
the files, printed bins or remixes of them, and remixes must be shared under the same license. When you share or remix it, credit it as
"Waystation by Aaron Kuhn".

**Additional permission:** businesses and anyone selling cards, including card shops, card show
sellers, eBay and other online sellers, and breakers, may print Waystation bins and use
them to run their business, whether in a shop, at a show table or while packing orders. This doesn't allow the sale of bins from the Waystation system. The intent is that the bins don't become a product of their own. If customers ask about them,
please point them to this project so they can print their own.

The NonCommercial license on its own is unclear for businesses: it allows only uses "not
primarily intended for or directed towards commercial advantage or monetary compensation", which
could be read as stopping a card shop or seller from using the bins at all. This permission removes
that doubt.

# Mechanical Keyboards & Accessories

**Revision 55 · December 12, 2026 · 97 US Letter pages**

[Open Ryan Musante’s illustrated guide](Mechanical_Keyboards_and_Field_Guide.pdf) or [read the two-page audit](Keyboard_Guide_Audit.pdf).

The US buying guide covers 180 accessory profiles, 32 assembled keyboards and three configurable builds. The owner’s field guide covers the Dry Studio Mecha 65, including factory controls and a repeatable key-event test for Arch Linux and CachyOS.

## Find a page

| Task | Page or range |
|---|---:|
| Open the contents | 2 |
| Browse accessory chapters by purpose | 3 |
| Learn how to use the illustrated profiles | 4 |
| Find an accessory by name | 5–13 |
| Compare accessories, keycaps, switches and tools | 14–62 |
| Find an assembled keyboard or build by name | 63–64 |
| Compare assembled keyboards | 65–81 |
| Configure a KBDfans TOFU65 3.0, Athena 1800 or Agar | 82–84 |
| Choose a layout and check keycap and switch fit | 85–87 |
| Interpret specifications and polling rates | 88 |
| Connect a Mecha 65 and use its lighting controls | 89–91 |
| Test a key and inspect a switch | 92–93 |
| Print the Mecha 65 desk card and factory map | 94 |
| Record a key-event test | 95 |
| Check price conventions, sources and attribution | 96 |
| Find a subject across chapters | 97 |

Select an index row to reach its profile. Select the profile ID to return to the row. Footer links on pages 2–97 lead to the contents, both product indexes, the buying reference, the field guide and the subject index. The printed number on each page matches its position in the PDF.

## Compare offers

The December 12, 2026 review covers 213 seller offers and three configurable builds. Page 51 compares two offers for switch pads, A086 and A204. Each price links to its seller.

- Select the price for its source. A collection may show a starting price or range that differs from the kit selected by default.
- Use the product link for specifications. Reselect the named size, color, switch, bundle and quantity before comparing prices.
- Prices use US dollars except for A043, quoted in pounds sterling. Some sellers displayed prices for unavailable options. Check stock, tax, shipping and the final cart total.
- Photographs can show a different finish, a related product or one part of a kit. Use the seller’s parts list and layout diagram to confirm what ships.

## Use the desk card and test log

Open the PDF in a form-capable reader. Save your entries in a separate copy. Print pages 94 and 95 at actual size on US Letter paper. Use one log per connection and switch. Only type test keys while capturing input. End capture before entering sensitive text.

## Archive contents

All five files are in the same directory.

| File | Contents |
|---|---|
| [Mechanical_Keyboards_and_Field_Guide.pdf](Mechanical_Keyboards_and_Field_Guide.pdf) | 97-page buying guide, Mecha 65 instructions, desk card and fillable test log |
| [Keyboard_Guide_Audit.pdf](Keyboard_Guide_Audit.pdf) | Two-page review of corrections, supporting evidence, limitations and final checks |
| README.md | Page finder, price conventions and file verification |
| [CHANGELOG.md](CHANGELOG.md) | Revision 55 changes and earlier release history |
| [LICENSE](LICENSE) | Creative Commons Attribution 4.0 International legal code |

## Attribution

Original guide © 2026 Ryan Musante. Original text, tables, illustrations and layout are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This revision updates the catalog, indexes and field instructions. Third-party photographs, trademarks and fonts retain their respective rights.

[Project repository](https://github.com/ryanmusante/mechanical-keyboards-and-accessories)

## Verify the files

Run this command in the extracted directory before filling in the guide. It reads the four SHA-256 checksums below and checks both PDFs, the changelog and the license. Each file should report `OK`.

```fish
grep --extended-regexp '^[0-9a-f]{64}  ' README.md | sha256sum --check
```

```text
9d4874f135d9aa18df85d135c85e1f9a38b5d204d382aaa7c2fe93ef37c437bb  Mechanical_Keyboards_and_Field_Guide.pdf
d5e8784491fa68337e7ea776d236d5caf5dc34debee672965fd8232d7d13cd31  Keyboard_Guide_Audit.pdf
983f4706c8d2e1f8ba120e649697ef63fdc419cfd3dfa724784bbcb7520170e0  CHANGELOG.md
9ba9550ad48438d0836ddab3da480b3b69ffa0aac7b7878b5a0039e7ab429411  LICENSE
```

### Check the guide in Poppler

```fish
pdfinfo Mechanical_Keyboards_and_Field_Guide.pdf
pdfimages -list Mechanical_Keyboards_and_Field_Guide.pdf
pdffonts Mechanical_Keyboards_and_Field_Guide.pdf
```

The guide has 97 pages at 612 × 792 points. The 227 raster placements measure at least 300.2 pixels per inch on both axes at actual size. Poppler rounds the displayed resolution. Static text uses six embedded font faces. Form fields use the reader’s standard Helvetica resource.

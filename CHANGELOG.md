# Changelog

Changes to *Mechanical Keyboards & Accessories* appear in reverse chronological order. Dates use US Pacific time. Page references and prices belong to the edition described. Retired product numbers stay retired. Revisions 44–46 and 50 were drafts and are covered by the following editions.

## Revision 59 - 2026-12-29

### Changed

- Revised the guide to 115 pages. The accessory catalog now covers 143 profiles in 14 sections. All 32 assembled keyboards and three builds remain.
- Placed the two keyboard-strap pages at the start of Reference (pages 103–104), ahead of the glossary (pages 105–107), product index (pages 108–112), subject index (pages 113–114) and sources (page 115).
- Replaced the delivered-cost example with a comparison of two keyboard cases. The shipping amounts illustrate how to compare checkout totals.
- Kept keyboard specifications, compatibility checks, testers, storage, tools and repair instructions.
- Raised muted gray-green, bronze and cover-caption text colors to WCAG 2.2 AAA contrast (at least 7.06:1 against paper, table tint and dark banners), darkened the page 19 schematic’s reference and witness strokes (3.89:1) and the page 103 Royal Kludge RK84 removable upper-frame schematic fill (3.33:1 against paper and 3.40:1 against the lower case wall) to WCAG 2.2 SC 1.4.11 contrast, supersampled 174 cover, product and tool images so all 198 raster placements print above 403 ppi (404–970 ppi) and shifted the product index’s gutter letters clear of 0.25 in printer margins.
- Aligned print-production and accessibility architecture with ISO 15930-7 (`PDF/X-4`, linearized PDF 1.6) and ISO 14289-1 (`PDF/UA-1`): added 0.125 in (`9 pt`) four-sided commercial press bleed across all 115 US Letter pages (`MediaBox = CropBox = BleedBox [0 0 630 810]`, `TrimBox [9 9 621 801]`, no `/ArtBox`, `/ViewerPreferences` clipped to `/TrimBox` and all 119 full-bleed cover, part-divider and paper fills extended to `BleedBox`), embedded the 300%-TAC `Coated FOGRA39` (`ISO 12647-2:2004`) CMYK `/GTS_PDFX` `OutputIntent`, mapped all page `/DefaultRGB` and `/DefaultGray` resources plus primary raster images to embedded ICC v2 `sRGB` (`IEC 61966-2.1`) and `sGray` profiles with explicit `/Range` bounds and zero uncalibrated device color, added `(3, 0)` Microsoft Symbol Format 4 `cmap` subtables alongside `(1, 0)` across all six embedded TrueType fonts, attached normal `/AP /N` Form XObject appearance streams to all 2,879 borderless link annotations and synchronized `/Trapped /False`, `pdfxid:GTS_PDFXVersion` (`PDF/X-4`), `pdfuaid:part` (`1`), `pdfaExtension:schemas` and `xmpMM` identifiers across `/Info` and uncompressed XMP `/Metadata` while retaining interactive links, bookmarks and `/StructTreeRoot` tags for dual screen and print use.

### Removed

- Removed standalone switches and sample packs (A176 and A179–A186).
- Removed A023, A051, A070 and A078 because available customer ratings averaged below 4 out of 5. Review counts were small. Some products had no public score.
- Removed 24 other profiles and the secondary offer A204 after checking availability, fit, conflicting specifications and evidence supporting a recommendation.

### Fixed

- Replaced the Chocolatier Choco-Heart picture (A069, pages 48 and 78) with KBDfans’ high-resolution rendering (`Image: KBDfans`) and updated its screen-reader `/Alt` descriptions on both pages (`on a white background.`).
- Expanded all seven keyboard-strap schematic `/Alt` descriptions on pages 103–104 into self-contained visual descriptions for screen readers.
- Updated US import-duty guidance on pages 21 and 44 for the suspended US$800 *de minimis* exemption, added the Akko 5075 V5 TMR’s 0.005 mm Rapid Trigger step and 10,000 mAh battery (page 33), noted Angry Miao’s USB browser configurator alongside desktop AM Master and pointed its download link to `ammaster.angrymiao.com/en/am-master/` (page 94), normalized the B&H JJC ST-CP1 product link and black Latenpow Take Control strap price (page 103), unified `Tars × Kailh` multiplication symbols (pages 24 and 38), clarified the K032 connection note (page 24) and aligned the ten-tap pass probability on page 100 (`about 35%`).
- Moved the plug-diameter arrow onto the USB plug housing (page 19), added the missing `1u` key label and matching `/Alt` detail to the TOFU65 3.0 7u bottom-row drawing (page 45), added `(pinout)` and `(ESD)` on page 4, updated the VIA QMK URL’s trailing slash (page 16) and pointed the glossary’s `40s kit` entry to page 9.
- Corrected fit, USB connection, power, firmware and troubleshooting advice. Clarified when to stop a repair.
- Updated the contents, illustrations, cross-references, links, bookmarks and both indexes: corrected five subject-index page citations (`3u spacebars` to 76, `Cables, internal` to 87, `Linear switches` to 37, `Stream controllers` to 69 and `Tactile switches` to 36), ordered `Switches, choosing` ascending (`11, 13`), reordered the `A007` bookmark on page 60 and all seven strap-link tab positions (including `Straps, decorative` on page 114) into exact front-to-back reading order across all 115 pages, normalized 16 link tooltips across the contents, builds, layout editor and subject index, snapped 52 subject-index link hit-boxes to exact two-digit widths (eliminating 14 adjacent hit-box overlaps), closed 30 link-underline overshoots, callout/footer spacing gaps and 16 subject-index spacing offsets and added 363 trailing spaces across wrapped or adjacent tagged text runs so screen-reader and copied words never concatenate. Preserved the surviving product IDs and marked earlier price quotes.
- Rebuilt the linearized PDF and repository archive and updated the file checksums and reading guide in `README.md`.

## [Revision 58] - 2026-12-28

### Added

- A two-page keyboard strap guide (124–125) for the Keychron K2 HE, Dry Studio Mecha 65 and Royal Kludge RK84. It compares two sellers and shows how to check the mounting surface, loop a cord and fasten a ribbon.
- Links from the contents, measuring guide, K2 HE profile, accessories overview, Mecha 65 setup, subject index and sources.

### Changed

- The guide has 125 pages. Pages 1–123 and all catalog identifiers retain their numbering.
- The two strap examples use December 28 US prices and sit outside the numbered catalog. The catalog retains its December 22 review date and earlier marked quotes.

### Fixed

- Rebuilt the PDF’s fast web view data to correct page, shared-object and bookmark offsets.

## [Revision 57] - 2026-12-22

### Added

- Pages on firmware and key assignment and on connecting a split keyboard, and a chart of the layouts’ widths.
- A safety page for batteries, power, cables, static electricity, firmware, magnets and typed secrets, and labeled cautions beside the steps they protect.
- Glossary of 76 terms inside the guide, and a subject index with 209 entries for the whole book. The old index had 50 and did not cover pages 98–115.
- Comparison tables for bags, cables, keycap storage, keycap profiles, number pads, tools, and the case sizes of 75% and tenkeyless keyboards.
- The same specification table in every keyboard profile, and KBDfans’ terms for returns, cancellation, damage, warranty and duty (page 44).
- Priced examples for the three KBDfans builds, which Revision 56 listed without a price, and key layouts for the TOFU65 3.0 and Athena 1800.
- Drawings: ANSI and ISO keys and two bottom rows to scale; stem positions, force curves, plugs, clearances and the path of a letter as schematics.
- Factory functions of the Mecha 65 that its manual omits: F1 to F12, Windows or Mac layout, and battery status.
- Descriptions of what each picture shows, for screen readers. Most of the old ones repeated the product name.

### Changed

- The guide has 123 pages instead of 115 and runs in this order: choosing, keyboards, accessories, Mecha 65, reference. The worked examples of the old pages 98–115 are now in Parts I, II and IV. The 49 accessory chapters are now 14 sections. Profile numbers are unchanged.
- The keyboard finder fits on one page instead of two and now compares key count, connection and switches.
- Layouts and keycap widths are redrawn: every key of six layouts at one scale, and nine widths instead of four.
- The Tars Works Tars T1 (K030) stands with the tenkeyless keyboards. Its back is marked 80%.
- Prices were read on December 22, 2026. Of 213 offers, 200 were read again; 37 prices have changed since December 12. A151 is now quoted in the 80% size, and A043 in US dollars, not pounds. Regular prices stand beside sale prices again.
- Profiles state the size, mount, material or limit that decides fit, from the maker or, where it gives no value, from the seller’s listing.
- Pictures fill their frames or stand whole on a plain ground. Known renderings, drawings and montages are marked “Image”. Pictures that showed another finish, kit or quantity were replaced or say so in the caption. All 235 pictures print above 300 ppi on US Letter paper.
- The README is shorter. Its glossary, option codes, cost example and Mecha 65 notes moved into the guide.

### Removed

- The December 16 price table and the note on the December 17 price check.
- Evidence labels such as “[high]”, the link to the ManualsLib copy of the Mecha 65 manual, and the advice about a “Not connected” message that belongs to another keyboard.

### Fixed

- Stock is shown again: 17 offers were sold out and one was a pre-order. Offers of B&H Photo, Best Buy and Keebio, 13 in all, could not be read and keep a dated price with a dagger.
- Option codes in price links, 20 of which Revision 56 had removed. 126 of 213 links carry one, against 27 in Revision 56.
- Switch advice for the Keychron K2 HE, which is sold in three versions, and for the Q1 HE and Q1 HE 8K, which take different switches.
- Name of the MMD EIF68 (K027), printed as ELF68.
- Profiles A037, A066 and A023: the Keychron pouch for the K3 is 346 × 142 mm, not 346 × 118 mm; the Keychron LSA V2 set also excludes the K3, K5, K5 SE and K7; and Angry Miao, not Dry Studio, makes the Hover wrist rest.
- Color shortcut of the Mecha 65. Fn + slash changes the light color, as the Chinese half of the manual and the maker’s editor say.
- Return terms for the Mecha 65, which differ between the Dry Studio and Angry Miao stores.

## [Revision 56] - 2026-12-17

### Added

- Worked examples on pages 98–115 for layouts and keycap fit, switches and build parts, ordering and delivery, and Mecha 65 diagnostics.
- December 16 prices for nine listings on pages 24, 55, 56 and 73, shown with the December 12 prices.
- Warnings on pages 93 and 109 to stop using the keyboard if the case bulges or the battery may be damaged.
- Mecha 65 behavior when the computer shuts down (page 90) and the limit of seven layers (page 91).
- Buying glossary, delivered-cost comparison and product-option checks in the README.

### Changed

- Price columns and catalog footers now give the price date, December 12, 2026.
- Citations of the Mecha 65 manual now open the maker’s PDF instead of the ManualsLib copy.
- The PDF now passes the automated PDF/UA-1 checks in veraPDF. Revision 55 failed four rules.
- Introductions to the 49 accessory chapters and 17 keyboard pages were rewritten.

### Removed

- The ten fillable fields on pages 94 and 95. Page 95 shows a completed test example instead of a blank log.
- Option codes in 22 price links. Some product pages open on a different size, color or material, so select the quoted option.

### Fixed

- Nineteen price links that opened a collection or a home page instead of the product.
- Links for A052, A069, A160, A163, K004 and K008, which now open the quoted option.

## [Revision 55] - 2026-12-12

### Added

- Subject index with 50 topics on page 97, linked from the page footers.
- Prices for A010, A052, A154, A160, A175 and K033, which Revision 54 listed without one.

### Changed

- Prices were rechecked on December 12, 2026. A012, A013, A162 and K006 have new prices, and A174 and A177 are marked as starting prices.
- Product notes give more sizes, kit contents and fit limits. The seller is named separately from the photo credit.
- Notes on JTK Hyperfuse R2, the X-Bows wrist rest, Cub Guardian Duo and Mecha Owl point out conflicting or incomplete seller details.

### Removed

- “Sold out” labels on 11 profiles. Page 96 has a general note on stock.

### Fixed

- Caption on page 68. The second Ducky Matcha photograph shows the undersides of the keycaps, not a switch.

## [Revision 54] - 2026-12-10

### Fixed

- Chance string in the format of a HashiCorp Vault token, which secret scanners can flag. It came from the text encoding of a photograph in Revision 53. Images and page data are now stored in binary form, and the file is 3.9 MB smaller.

## [Revision 53] - 2026-12-10

### Fixed

- Eleven images that printed below 300 ppi. Eight were replaced by larger originals and three are printed smaller. All 227 images now exceed 300 ppi on US Letter paper.

## [Revision 52] - 2026-12-10

### Added

- Pictures left out of Revision 51: the KBDfans 68% wooden wrist rest, the Ducky Matcha keycaps, the assembled Athena 1800 and the Agar hot-swap layout drawing.

### Changed

- The buying reference moved from pages 91–94 to pages 85–88, ahead of the Mecha 65 guide. The guide has 96 pages.

### Removed

- The delivered-price example and the purchase worksheet with its 18 fillable fields.

### Fixed

- Photographs of the Wooting 80HE+. Revision 51 showed the original 80HE.

## [Revision 51] - 2026-12-10

### Changed

- The guide was rebuilt with 98 pages instead of 119. Printed page numbers now match the PDF.
- Prices were rechecked on December 10, 2026. Separate sale prices are no longer shown.
- One profile now compares the CannonKeys and Mino Keys switch pads (A086 and A204).
- One Mecha 65 desk card replaces two cards and a shortcut map.

### Removed

- The Unicomp New Model M and 33 accessories, mostly for soldering, lubing and tuning switches. The catalog now has 180 accessories, 32 keyboards and three builds.
- The seller directory, glossary, trade-off notes and itemized totals for the KBDfans builds.

### Fixed

- Capacity of the Feng Studio 3×3 DS V3 (A178). It holds 36 switches, 18 on each plate.
- Switch compatibility of the Keychron Q0 HE (A049). The Gateron Double-Rail and Ultra-Fast Lime versions each accept only their own switches.

## [Revision 49] - 2026-12-06

### Added

- License terms and image credits on printed page 99.

### Changed

- Text in the fillable fields now shrinks to fit.

### Fixed

- Actuation and bottom-out forces of both HMX Xinhai switches (A181).
- Polling rates of the Lemokey P1 HE: 1 kHz over USB and 2.4 GHz, 125 Hz over Bluetooth.
- Luminkey60 Pro description. The keyboard detects Windows and macOS automatically instead of using a toggle.
- Receiver steps on the compact Mecha 65 desk card. Hold Fn + T for the first connection and tap it to return.

## [Revision 48] - 2026-12-06

### Added

- Keycap fit, a worked cart and a map of the Mecha 65 factory shortcuts on printed pages 116–118.
- 23 fillable fields in the purchase worksheet, test log and compact desk card.

### Changed

- Layout diagrams on printed page 110 were redrawn.

### Fixed

- Fit of the Wooting 60HE plate (A090). It does not accept the screw-in stabilizers of the factory 60HE v2.
- Specifications of the Akko 5075 V5 TMR, Keychron V6 Max, MoErgo Glove80 and Tars T1.
- USB test for the Mecha 65. It starts with the receiver removed and Bluetooth disconnected.

## [Revision 47] - 2026-12-06

### Added

- Reference appendix on printed pages 110–115 with layout diagrams, compatibility checks, a purchase worksheet, a test log, illustrated terms and a compact Mecha 65 desk card.
- Links from all 214 accessory IDs back to the index.

### Removed

- The PDF/UA-1 declaration, which returned in Revision 56.

## [Revision 43] - 2026-12-04

### Added

- First published edition, dated December 3 on the cover. Its 110 pages cover 214 accessories, 33 assembled keyboards, three KBDfans builds and the Dry Studio Mecha 65. Prices date from November 21 to December 3, 2026.
- Creative Commons Attribution 4.0 International license for the original text, tables, figures and layout.

[Revision 58]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/03e8258d21f4d7018fd5b986388a18a88225f45b
[Revision 57]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/3653dc8bbc02613216d372ddec97f44dbd7d5dd4
[Revision 56]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/75b337c6d1ba8e624cdb8ca1da7e65207e47a482
[Revision 55]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/abb9b2fcb97b493437fe148efb9bcc1c2bf03751
[Revision 54]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/70908fd436cce5040031e2e6842e30e2032fb54a
[Revision 53]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/dc359055718dff2f98735e5f338feb77b624fa2b
[Revision 52]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/30050eb0206b7d9146fe671afaa7cf504ab2f7d3
[Revision 51]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/38dfe61f966e03f1fbe0434f665b7f73a0ffa5df
[Revision 49]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/8f0c728117d233462b980b6e7fdfd079f4e811ec
[Revision 48]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/e9844b11d52a8ff6df8668f998e5b727d33cce29
[Revision 47]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/e0976af6295765941d72347966c1b60c06855675
[Revision 43]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/517df5ce78328aeb6fcabeb9a8abfb1f11c12316

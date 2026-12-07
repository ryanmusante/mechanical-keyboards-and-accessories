# Changelog

This guide uses numbered PDF revisions and ISO release dates. Entries use the change categories in [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). The available history begins at Revision 43. Page references use printed labels unless marked as file pages.

## Unreleased

No pending changes are recorded.

## Revision 49 — 2026-12-06

119 pages · PDF SHA-256 `13d19411c07f893123b782e65cf78439542c5b867645d11d36ad29f8892b1f1c` · [Open the PDF](Mechanical_Keyboards_and_Field_Guide.pdf) · [Release checks](#revision-49-checks)

### Added

- Page 99 credits Ryan Musante, identifies the CC BY 4.0 license for the guide’s original material, and identifies third-party imagery, marks and fonts separately. The PDF includes links to the license deed and source repository. Its metadata carries the same rights statement. [CC BY 4.0 deed](https://creativecommons.org/licenses/by/4.0/) · [Guide repository](https://github.com/ryanmusante/mechanical-keyboards-and-accessories)

### Changed

- All 23 worksheet fields size text to fit the available width. The diagnostic log and README recommend spelling out arrow-key names for consistent printing.
- On pages 112, 113 and 115, the underlying order of interactive controls now follows the form fields before the navigation links. Product and source links have more specific accessible names, including model and generation where relevant.
- The ZIP contains four files: `Mechanical_Keyboards_and_Field_Guide.pdf`, `README.md`, `CHANGELOG.md` and `LICENSE`. The README identifies the 16 historical Keebio quotes with no stock record and gives printing guidance for completed forms.

### Fixed

| Printed page | Correction | Source or cross-reference |
|---|---|---|
| 1 | Removed the cover’s blanket description of the prices as US quotes. Accessory A043 is a UK quote in GBP. | Accessory index and profile A043 |
| 49 | Attributed the Oil King A179 figures to the quoted seller. Ringer Keys lists 55 g actuation and 65 ± 5 g bottom-out. Gateron lists 80 g bottom-out. | [Ringer Keys](https://ringerkeys.com/products/oil-kings-by-gateron) · [Gateron](https://www.gateron.co/products/gateron-oil-king-switch-set) |
| 49 | Separated operating and bottom-out force for both HMX Xinhai A181 options. The heavy switch is 55 g / 62.5 g and the light switch is 37 g / 45 g. | [UniKeys switch specifications](https://unikeyboards.com/collections/linear-switches/products/hmx-xinhai-linear-switch-factory-lubed-edition-10pcs) |
| 71, 77, 81, 83, 99, 104–107 | Corrected two finder section dividers, the tagged reading order in seven two-column layouts and the table-cell assignment of five text fragments. The latter include a Bluetooth pairing duration and the legends beside the comma and period keys. | Tagged finder, profile and owner-guide pages |
| 84 | Distinguished the Lemokey P1 HE’s 1 kHz USB and 2.4 GHz polling from its 125 Hz Bluetooth polling. | [Lemokey specifications](https://www.lemokey.com/products/lemokey-p1-he-wireless-magnetic-switch-custom-gaming-keyboard) |
| 89 | Replaced the reference to a Win/Mac toggle. The Luminkey60 Pro detects the operating system automatically. Hold Fn + M for three seconds to switch manually. | [Luminkey quick-start guide](https://www.luminkey.com/blogs/luminkey60-pro-quick-start-guide/luminkey60-pro-quick-start-guide) |
| 95 | Distinguished the November vendor survey from Keyspresso’s US shipping pause as checked on December 6, 2026. | [Keyspresso](https://keyspresso.ca/) |
| 106, 113 | The USB-only test explicitly connects a data cable, removes the receiver and disconnects Bluetooth on the host. The diagnostic log points to that procedure. | Connection guide, page 104 |
| 115 | Clarified the receiver sequence on the desk card. Hold Fn + T for first connection. After unplugging USB, hold Fn and tap T to switch. White indicates active Bluetooth pairing for up to 60 seconds. | [Manufacturer’s manual directory](https://store.angrymiao.com/pages/user-manual) |
| 117 | The introduction now describes the example actually shown: two switch-pack costs and one delivered cart total of $202 for a 68-key build with two spare switches. | Purchase worksheet, page 112 |

## Revision 48 — 2026-12-06

119 pages · PDF SHA-256 `62b224b1f1f5251f74200091dd161e5e82ba0271e2b4e42a95fcb47ac071e484` · [Release checks](#revision-48-checks)

### Added

- Three reference pages on keycap fit (116), switch-pack costs and a complete cart (117), and the 68-key factory shortcut map (118). The keycap diagram compares the Mecha 65’s 6.25u spacebar with the wired Agar’s 7u bar and checks stabilizer positions, Enter, Shift and row profile. [Agar](https://kbdfans.com/products/ready-to-use-agar-wired-hotswap-version-with-pbtfans-target) · [PBTfans kit guide](https://kbdfans.com/blogs/news/pbtfans-keycap-compatibility-guide)
- 23 labeled, printable form fields for the purchase worksheet (112), diagnostic log (113) and compact desk card (115).

**Worked cart, page 117.** A 68-key build with two target spares needs 70 switches. A181 requires seven ten-packs at $3.50, totaling $24.50. A182 requires two 36-packs at $9, totaling $18. The example carries the $18 option into a $202 delivered cart and identifies the illustrative figures. The purchase worksheet on page 112 lets the reader repeat the calculation with their own prices.

### Changed

- Redrew the six keyboard silhouettes in the layout atlas on page 110 and updated the compatibility guidance on page 111.
- Enabled fast web viewing and added bookmarks for all three new appendix pages.
- Consolidated the verification instructions in the README and the audit findings, sources and testing limits in this changelog. The four files in the ZIP are `Mechanical_Keyboards_and_Field_Guide.pdf`, `README.md`, `CHANGELOG.md` and `LICENSE`.

### Removed

- The standalone audit report (`AUDIT.md`), external-link register (`LINKS.csv`) and checksum manifest (`SHA256SUMS`) from the ZIP.

### Fixed

#### Buying guide corrections

| Printed pages | Change | Sources |
|---|---|---|
| 19 | Clarify when to use a palm rest. Keep the hands free while typing and lightly support the heels of the palms during pauses. | [OSHA workstation guidance](https://www.osha.gov/etools/computer-workstations/components/wrist-palm-support) |
| 34 | Distinguish the Keychron Q0 Max’s full-height mechanical switches, the Q0 HE’s supported magnetic switches and the K0 Max’s low-profile mechanical switches. | [Q0 Max](https://www.keychron.com/products/keychron-q0-max-qmk-custom-number-pad) · [Q0 HE](https://www.keychron.com/products/keychron-q0-he-qmk-wireless-custom-number-pad) · [K0 Max](https://www.keychron.com/products/keychron-k0-max-qmk-wireless-custom-number-pad) |
| 49–50, 67 | Identify operating force and bottom-out force separately. Explain the two plastic locating posts on five-pin MX switches and the plate latches to release during removal. | [Gateron replacement guide](https://www.gateron.com/blog/detail/keyboard-switch-replacement) · [Keychron puller](https://www.keychron.com/products/keychron-2-in-1-switch-and-keycap-puller) |
| 57 | Flag the conflict between the A090 plate’s plate-mounted stabilizers and the Wooting 60HE v2’s factory screw-ins. Distinguish the prebuilt 60HE+ from its standalone module. | [KBDfans plate](https://kbdfans.com/products/compatible-plate-for-wooting-60he-v2?variant=46864966713483) · [Wooting revision comparison](https://wooting.io/post/the-difference-between-the-60he-and-the-60he-v2) |
| 71, 73–75, 90 | Correct the finder’s quote dates and identify the Tars T1 as an 84-key board. Link the low-profile Node75 to the quoted Lunar White, Red Nano, ANSI option and the maker’s compatible switch families. Identify the reviewed configuration where it differs from the catalog entry. | [Tars T1](https://clickclack.io/products/in-stock-tars-1) · [NuPhy product option](https://pay.nuphy.com/products/nuphy-node-series-low-profile?variant=43791048835181) · [NuPhy switch support](https://support.nuphy.com/hc/en-us/articles/28472781288732-Which-switches-are-compatible-with-the-Air-Kick-and-Node-series) |
| 84, 86–87 | Separate Akko’s magnetic Rapid Trigger setting from its polling rate and from conventional mechanical actuation. State the backlight condition for Keychron’s V6 Max battery rating and the soldering requirement for the Glove80’s Choc V1 options. | [Akko specifications](https://en.akkogear.com/product/5075-v5-tmr-magnetic-switch-keyboard/) · [Keychron V6 Max](https://www.keychron.com/products/keychron-v6-max-qmk-via-wireless-custom-mechanical-keyboard) · [MoErgo switch options](https://docs.moergo.com/glove80-user-guide/appendix-glove80-with-switches-not-soldered-option/) |
| 89 | Identify the Zoom64’s dedicated arrows and 2u left Shift and the Luminkey60 Pro’s arrow layer. | [Zoom64](https://mech.land/products/zoom64-fully-assembled-in-stock) · [Luminkey60 Pro](https://divinikey.com/products/luminkey60-pro-keyboard) |

#### Mecha 65 owner’s guide

- **Board identification, page 103.** The caption identifies the Calico shell pictured in the Strike Yellow bundle. [Manufacturer’s listing](https://store.dry---studio.com/products/dry-studio-petbrick-65?variant=52833881096465)
- **Connections and reset, pages 104–109 and 115.** The USB test now removes the receiver and disconnects the keyboard’s Bluetooth connection. The pairing instructions distinguish holding a key to pair from tapping it to select a saved slot. The reset procedure explains when to save the layout JSON or record custom layers. Four citations now open the relevant pages of the manufacturer’s manual. [Manual directory](https://store.angrymiao.com/pages/user-manual) · [AM Master software](https://store.angrymiao.com/pages/software)
- **Missed and doubled taps, pages 106–108 and 113.** The Linux procedure identifies the physical input device and key code. It distinguishes visible metal pins and socket openings from the solder joints underneath the PCB. The log records the control key, connection and event counts for each test. [Arch evtest manual](https://man.archlinux.org/man/extra/evtest/evtest.1.en) · [Linux input events](https://docs.kernel.org/input/event-codes.html#ev-key) · [Socket inspection guidance](https://docs.splitkb.com/product-guides/aurora-series/build-guide/switches)
- **Factory shortcuts, pages 109, 115 and 118.** The map labels Fn and the keys for lighting, wireless slots, power and reset. The cards distinguish taps from holds. The English manual describes the slash control as an effect and gives a 15-minute Bluetooth standby interval. The Chinese manual describes color and gives 10 minutes. Both accounts appear in the guide. [Manufacturer’s layout, manual page 46](https://cdn-www.dry---studio.com/pdf/Mecha65%E7%94%A8%E6%88%B7%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C.pdf#page=46)

## Revision 47 — 2026-12-06

116 pages · PDF SHA-256 `a6d03798c29120cf44b76fd1a24d04236ab197dc2c9941c0e1cc839583aeed87` · [Release checks](#revision-47-checks)

### Added

- Underlined return links from all 214 accessory IDs to their exact alphabetical index rows. Each link is nested in its original paragraph and has matching marked-content, annotation and parent-tree references.

### Changed

- Explained bidirectional navigation in the Part I opener while preserving the existing pagination and text flow.
- Shortened the README and retained the audit details in the changelog. The uncompressed ZIP contained the integrated PDF, README.md, CHANGELOG.md and LICENSE.

### Fixed

- Retargeted 116 appendix-index links and the appendix group bookmark to the index heading on printed page 3. The six individual appendix bookmarks and all external URLs were retained.

## Revision 46 — 2026-12-06

116 pages · PDF SHA-256 `7c2fd407f994aa7aecabc8ef1a45c0723b90129c8e0890c392af6a9c8cbec09d` · [Release checks](#revision-46-checks)

### Added

- Practical prompts for layout selection, checkout, repeatable tests and configuration in the existing six-page appendix.
- 19 contextual internal links, including two from the first contents page and direct routes to the three custom builds. Existing destinations and all 359 bookmarks were retained.
- 31 marked-content references with matching structure elements and parent-tree mappings.

### Changed

- Replaced 12 generic appendix footer captions with descriptive labels. Enlarged 109 main-guide appendix targets and 12 appendix footer targets to 29 pt high.
- Kept the integrated PDF, README.md, CHANGELOG.md and LICENSE as the four release files, with the checksum and earlier revision history in the changelog.

### Removed

- Two unused, unembedded Helvetica resources and their empty text objects.

## Revision 45 — 2026-12-06

116 pages · PDF SHA-256 `081c1afd3e834cacca34a57cf05cee660545e541ea755bb61702f08824c4b7da` · [Release checks](#revision-45-checks)

### Added

- Five buying and field-reference pages plus a compact printable desk card on printed pages 110–115. The 110 previous physical pages retained their logical labels.
- 132 new internal links across the appendix contents (six), finder (four), cover (one), running footers (109) and appendix return links (twelve). A seven-entry bookmark group opens the appendix.
- Accessibility tags for appendix headings, paragraphs, figures, tables, row and column headers, and link annotations.

### Changed

- Refined table typography and section labels in the established ivory, forest and bronze palette. The appendix retained vector figures and two white-background desk cards.
- Consolidated the distribution to the integrated PDF, README.md, CHANGELOG.md and LICENSE. The changelog retained the earlier entries and recorded the release checksum.

### Fixed

- Repaired ten duplicated empty-cell references across four table rows. This cleared the corresponding Poppler structure warnings while preserving the rendered pages and parent-tree mappings.

## Revision 44 — 2026-12-06

110 pages · PDF SHA-256 `c99b503aa516f1baa3a3e383acf0277804a0ae1c22dc8117e173b3783f1f9565` · [Release checks](#revision-44-checks)

### Added

- A five-page vector buying and field companion and a standalone printable desk card.
- Seven quick-reference bookmarks.
- Exports of 214 accessory records, 36 finder records, 264 image placements and 390 unique external URLs.
- The source baseline, reproducible patch, companion scripts, audit records and SHA-256 manifest.

### Changed

- Enlarged the cover byline and 545 footer navigation labels. The clickable areas for those 545 footer links also grew.
- Adjusted 141 image placement matrices to keep effective resolution strictly above 300 ppi. All 260 original JPEG streams were retained.
- Streamlined the README.

### Removed

- The unverified PDF/UA declaration pending independent revalidation. The original PDF tags were retained.

## Revision 43 — 2026-12-03

110 pages · PDF SHA-256 `149f88d2f8f3baa1ca5004376d6e564037af0465998b592195bf7121eb4d3b3e` · [Release checks](#revision-43-checks)

### Added

- README.md, CHANGELOG.md and a CC BY 4.0 LICENSE for the GitHub distribution on 2026-12-04.

### Changed

- Replaced ten catalog entries in the 2026-12-03 audit and recorded replacement quotes dated 2026-12-03 on file pages 51, 75, 79 and 85–88.

## Release checks

Checks and testing limits below describe the named revision at the time of its release.

### Revision 49 checks

| Check | Recorded result |
|---|---|
| Catalog and arithmetic | All 214 accessory IDs, index prices, profile prices and return destinations matched. All 94 sale prices were below their listed regular prices. All 36 finder rows and 52 seller rows reconciled. Regular parts subtotals were $231.20 for the TOFU65 3.0, $304.00 for the Athena 1800 and $165.00 for the Agar. |
| Photograph preservation | The encoded bytes of all 260 distinct JPEGs matched Revision 48. All 264 placements retained their dimensions, scale and position. Minimum effective resolution at published size was **300.15 ppi**. The archive stores the PDF without another compression pass. |
| Page rendering | All 119 pages rendered in MuPDF at 144 dpi and Poppler at 96 dpi. At 144 dpi, 96 pages matched Revision 48 pixel for pixel. Differences on the remaining 23 pages were confined to the edition labels, corrected text and publication credits. |
| Navigation | All 362 bookmark records and all 2,283 existing link targets and rectangles matched Revision 48. Two new credit links bring the total to 2,285, comprising 1,373 internal links and 912 external links to 401 distinct URLs. |
| External links | On December 6, 2026, 395 of 401 PDF URLs returned HTTP 200 directly. A second retrieval confirmed four more. Two Keebio variant addresses returned HTTP 403 to the automated checker. Both underlying product pages opened, and seller data confirmed the two variant IDs. Manual links to different pages of the same PDF count separately. |
| Product selection | All 122 explicit option IDs matched the seller’s product data or selected option. For the two blocked Keebio addresses, select **Black - 30cm** on the cable page or the single offered jack on the jack page. [TRRS cable](https://keeb.io/products/trrs-cable) · [3.5 mm TRRS jack](https://keeb.io/products/trrs-jack-3-5mm) |
| Form behavior | The distribution contains 23 blank, labeled, printable fields. Realistic and maximum-length entries were exercised with two form-writing engines. All 92 field comparisons passed after simulated printing. Dense entries can shrink to about 6 pt. The README recommends concise notes and spelled-out key names. |
| PDF structure | Verified 7,862 reachable structure elements, 7,363 marked-content IDs, 278 figures with alternative text and 271 scoped table headers. All 35 page fonts are embedded and Unicode-mapped. Syntax and linearization checks passed. |

Testing used the supplied PDF and software renderers. The 300.15 ppi measurement describes the placed images in the guide. Optical sharpness against camera originals, physical printing, keyboard hardware behavior, hands-on screen-reader use and independent PDF/UA certification were outside the available tests.

### Revision 48 checks

**Catalog reconciliation.** All 214 accessory index prices match their profiles, and each accessory link returns to its own index row. All 36 keyboard and build finder rows match their profile pages and quotes. The 52 seller rows account for all 250 priced entries. Page 92 lists $231.20 for the TOFU65 3.0, page 93 lists $304.00 for the Athena 1800 and page 94 lists $165.00 for the Agar. Each regular parts subtotal equals its component sum.

| Check | Recorded result |
|---|---|
| Photographs | All 260 distinct embedded JPEGs match the supplied Revision 47 byte for byte. All 264 placements retain their pixel dimensions and printed size. Minimum effective resolution is **300.15 ppi**. The new diagrams are vectors. |
| Rendering and layout | All 119 pages rendered in MuPDF at 144 dpi and Poppler at 96 dpi without rendering warnings. Of the 116 previous page positions, 84 were pixel-identical at 144 dpi. The layout checks found no substantial text intersections, text outside the tested margins or overlapping interactive controls. |
| Navigation | All 1,373 internal links resolved. The 362 bookmarks include all 359 earlier bookmark titles and the three new appendix pages. The PDF has 910 clickable external links. |
| External destinations | On December 6, 2026, 397 of 399 distinct URLs returned HTTP 200 directly. An independent retrieval confirmed the Alexotos vendor list and B&H’s Trustpilot page after initial HTTP 502 and 403 responses, respectively. Links to different pages of the same manual count separately. |
| Product options | All 122 explicit seller variant IDs matched. Seller product data confirmed 121. The iFixit page confirmed the selected Glass Fiber spudger option. Prices and stock in the catalog retain their original quote dates. |
| Forms | The 23 labeled fields comprise 16 budget entries on page 112, five diagnostic entries on page 113 and two desk-card entries on page 115. Each field retained a distinct test value after save and reopen. Two readers recovered the values, and each entry appeared in the rendered test copy. The distributed forms are blank. |
| Accessibility and file structure | All 35 fonts are embedded and have Unicode maps. Structural checks covered 278 figures with alternative text, 271 scoped table headers, tab order, form labels and page labels. The PDF passed qpdf syntax and linearization checks for fast web viewing. |

**Scope of verification.** The review used the supplied PDF, manufacturer documentation and software-based tests. Original layout files and supplier photo masters were unavailable. Effective ppi measures pixel density at the printed size. Optical sharpness, physical print quality, device behavior and screen-reader usability require separate hands-on checks. Independent PDF/UA conformance remains unverified.

### Revision 47 checks

- All 214 historical index prices matched their profiles, including the GBP quote. Forward and reverse destination coordinates matched each ID.
- Checked 7,751 reachable structure nodes, 7,279 marked-content references, 2,256 link annotations (1,354 internal and 902 external), 359 bookmarks, page labels and text bounds. Explicit numeric link labels matched the logical page labels. Internal destinations resolved and link rectangles did not overlap. The document retained 276 figure descriptions and 259 scoped table headers.
- All 260 JPEGs decoded and matched their hashes in Revisions 43 and 46. The 264 placements retained a minimum effective resolution of 300.15 ppi without image resampling or recompression.
- All 116 pages rendered in MuPDF at 144 dpi and Poppler at 72 dpi. Across 71 changed pages, comparison with Revision 46 found no changed pixels outside the intended edits. Poppler reported no rendering or structure warnings. Fonts were embedded and Unicode-mapped.
- Open at release were original layout and photo masters, complete body typography reflow, full-resolution optical assessment, live product and URL checks, manual screen-reader and print checks, independent PDF/UA validation and linearization.

### Revision 46 checks

- Inspected 7,536 reachable structure nodes, 7,278 marked-content references, 2,042 link annotations, 276 figure descriptions and 259 table-header scopes. All 1,140 internal destinations, 902 external annotation records, page labels, text bounds, link rectangles and archive integrity passed the release checks. External URL reachability was untested.
- The enlarged link targets did not overlap. Remaining font resources were embedded and Unicode-mapped.
- Every original JPEG decoded and was screened on contact sheets. The 260 image streams matched Revision 43 byte for byte. All 264 placements retained a minimum effective resolution of 300.15 ppi.
- All 116 pages rendered in MuPDF at 144 dpi and Poppler at 72 dpi. Comparison with Revision 45 found no changed pixels outside the intended edit regions across 16 changed pages. Poppler reported no structure warnings or rendering errors.
- Original layout files and supplier photo masters were unavailable. Body typography reflow, original-photo replacement, full-resolution optical assessment, live product and URL checks, manual screen-reader and print checks, independent PDF/UA conformance and linearization remained open.

### Revision 45 checks

- The 260 original JPEG streams matched Revision 43 byte for byte. All 264 placements from Revision 44 were retained, with a minimum effective resolution of 300.15 ppi.
- Verified 359 bookmarks, 1,121 internal links, 902 external links, 7,247 marked-content references and 2,023 mapped link annotations. Checks covered original links, all destinations, logical labels and text bounds.
- All 116 pages rendered in MuPDF and Poppler. The 110 previous page positions were compared with Revision 44 at 144 dpi. All changed pixels fell within the intended edit regions, and Poppler reported no structure warnings.
- Native source recovery, complete body typography reflow, independent optical sharpness inspection, live product and URL fact-checking, manual screen-reader and physical print checks, independent PDF/UA validation and PDF linearization remained open.

### Revision 44 checks

- All 110 pages were compared at 144 dpi. The check covered original links, bookmarks and build subtotals.
- The historical prices, product descriptions and printed page references were carried forward. This revision included no new live price or product audit.
- The PDF was distributed without linearization. The release’s source directory retained the original Revision 43 PDF.

### Revision 43 checks

The surviving PDF records the ten updated entries and their quote dates. It provides no further change or testing history for this revision.

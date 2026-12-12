# CLAUDE.md

HALSPA (Hat Labs Spaghetti Board) is the test jig interface board between a bed-of-nails fixture and a Raspberry Pi. This repo holds its KiCad 10 design: `HALSPA.kicad_pro`, the root schematic `HALSPA.kicad_sch` with its sub-sheet files (anamux, cls and ina199 are used four times, ads1115, efuse and sp3485 twice, so an edit to one reaches every instance), `HALSPA.kicad_pcb` and the custom rules in `HALSPA.kicad_dru`. Licensed CERN-OHL-S v2; record design changes in `CHANGES.txt`.

## Git workflow

Work on a feature branch and merge through a pull request with a merge commit.

Make schematic and PCB edits in the main checkout, on a branch switched there, never in a git worktree: the user watches the design in the KiCad instance open on the main checkout. Before checking out main, compare local main with origin/main, since a stale local main puts an old tree on disk under files KiCad has open. KiCad does not reload a file changed on disk, and saving overwrites the change: after a file changes underneath it, revert the open files in KiCad before editing.

`HALSPA-protos.*` are local, untracked files. Leave them out of commits.

## Libraries

Symbols and footprints come from KiCad's standard libraries and from hatlabs/HL-KiCad: its `HL_*` libraries, and `Electroniceel`, whose pads fill the prototyping area. All are configured in the global library tables. New symbols and footprints go into HL-KiCad, never into a project-local library.

## Fabrication

`./prepare_assembly.sh` panelizes the board with KiKit and writes the JLCPCB gerbers, BOM and placement file to `assembly-panel/` (git-ignored). Rerun it after every schematic or PCB change before ordering; `jlcpcb-cli submit` warns when the files are older than the schematics. `jlcpcb.toml` is the jlcpcb-cli order config, and the README gives the stackup the order needs.

- The script needs a KiKit with the bottom-side placement correction fix, the `fix/bottom-correction-frame` branch of `mairas/KiKit`. The `JLCPCB_CORRECTION` values of bottom-side parts are written for it; with released KiKit, J42 and J60 land off their pads.
- KiKit reads `JLCPCB_CORRECTION` only from schematic symbols. The field on a footprint is ignored.
- Parts that are not assembled stay out of the BOM and placement file: `in_bom no` on the schematic symbol, and Exclude from BOM and Exclude from position files on the footprint. Unfitted headers are also DNP. The test pad TP1 and the 2.00 mm calibration and configuration headers (J6-J16 even, J23-J26, J28-J31, J47-J50) are set this way.

## DRC

`kicad-cli pcb drc` silently drops a `.kicad_dru` it cannot parse and still exits 0. After editing `HALSPA.kicad_dru`, tighten one rule so it must fire, check that DRC reports it, then restore the rule.

## Adapter symbol pin rules

`kitfg-pin-rules.toml` is the kitfg config that generates the `HALSPA_v0.5.0` symbol in HL-KiCad, the symbol adapter (sandwich) boards place to connect to HALSPA. HL-KiCad's README, section "DUT parts", has the commands.

- Its `[[unit]]` tables map schematic sheet paths, such as `^/Control Header/$`, to symbol units. kitfg reads sheet names from the saved `HALSPA.kicad_pcb`. It stops when a selected non-power pad sits on a sheet no pattern matches, or when a `[[unit]]` table gets no pins, so after adding, renaming or removing a sheet, save the board and update the patterns.
- kitfg numbers the pins by sorting them: rails first, grounds last, power pins by net, then all by reference and net name. The footprint's pad numbers follow. Changing the rail or ground rules, renaming a back-side net, re-annotating a back-side connector or adding or removing a back-side PTH pad renumbers the pins, so regenerate the footprint with the symbol, and adapter boards need updating.

## Review

Do not flag:

- silkscreen, until the user says it is finished;
- edge connector or adapter header moves in a major board revision, since adapters get a new HALSPA footprint anyway;
- spacings that meet the fab's clearance rules only because the old layout had more;
- pad adjacency for jumpers: adapter boards connect pads such as RS-485 A to TERM with traces;
- `JLCPCB_CORRECTION` values that depend on the KiKit fix above;
- power trace widths judged by width alone. A width finding must trace a narrow segment onto a high-current path; eFuse and DUT currents run in zones and wide tracks.

Concrete, checkable drift is a useful finding, such as PCB footprint fields that were not synced from the schematic.

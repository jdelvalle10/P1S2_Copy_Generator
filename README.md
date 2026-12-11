# P1S2 Copy Generator (step 2)

Builds every copy of every original for the Distance-vs-Accuracy experiment (protocol steps 4–7:
partition, catalogues, generation, QA sheets). It reads **only** the output folder of step 1
(`P1S1_COCO_Dataset_Retriever`) and writes the copies to disk.

## Where this script sits in the experiment

The 21 steps of the experiment protocol (version 4.5, 10 December 2026; design approved 29 October 2026). Each script reads only the output of the scripts before it.

```mermaid
flowchart TB
  subgraph G0["Fix the protocol"]
    direction LR
    S1["<b>1. Criteria table</b><br/>literature, document"]
    S2["<b>2. Pre-register protocol</b><br/>document"]
    S1 --> S2
  end
  subgraph G1["Build the dataset"]
    direction LR
    S3["<b>3. Originals</b><br/>2,000 COCO images"]
    S4["<b>4. Partition</b><br/>1,000 / 1,000 groups"]
    S5["<b>5. Catalogues</b><br/>24 benign + 15 altering"]
    S6["<b>6. Copies</b><br/>generate and store all"]
    S7["<b>7. Visual QA</b><br/>contact sheets"]
    S3 --> S4 --> S5 --> S6 --> S7
  end
  subgraph G2["Hash and measure"]
    direction LR
    S8["<b>8. Hashing</b><br/>aHash, dHash, pHash, wHash"]
    S9["<b>9. Distances</b><br/>copy to original, unrelated pairs"]
    S10["<b>10. Checks</b><br/>sanity checks, counts per cell"]
    S9b["<b>9b. Pinned photo</b><br/>distance to every original"]
    S8 --> S9 --> S10 --> S9b
  end
  subgraph G3["Ceiling, distances, separation"]
    direction LR
    S11["<b>11a. Ceiling</b><br/>axis ceiling, 32 bits"]
    S11b["<b>11b. Describe</b><br/>copy distances"]
    S11c["<b>11c. Benign</b><br/>per original: hashes, distances"]
    S11d["<b>11d. Altering</b><br/>same, plus mask share"]
    S12["<b>12. Separation</b><br/>Wilcoxon, AUC"]
    S11 --> S11b --> S11c --> S11d --> S12
  end
  subgraph G4["Error curves"]
    direction LR
    S13["<b>13. Curves</b><br/>FPR, FNR, BER"]
    S14["<b>14. Intervals</b><br/>bootstrap, beta-binomial"]
    S15["<b>15. Cell check</b><br/>check each cell"]
    S17["<b>17. Error vs t</b><br/>four hashes, τ_high"]
    S17b["<b>17b. FNR vs α</b><br/>false-alarm budget"]
    S13 --> S14 --> S15 --> S17 --> S17b
  end
  subgraph G5["Break down and compare"]
    direction LR
    S19["<b>19. Breakdown</b><br/>by edit, area, cell"]
    S20["<b>20. Compare</b><br/>hashes, paired"]
    S19 --> S20
  end
  subgraph G6["Still to do"]
    direction LR
    SQ4["<b>Q4 features</b><br/>image characteristics"]
    SB["<b>β study</b><br/>vary β (τ_low)"]
    S21["<b>21. Report</b><br/>per hash"]
    SQ4 ~~~ SB ~~~ S21
  end
  G0 --> G1 --> G2 --> G3 --> G4 --> G5 --> G6
  classDef this fill:#0b5cad,stroke:#0b5cad,color:#ffffff,stroke-width:3px
  classDef other fill:#cfe3f7,stroke:#0b5cad,color:#0b2a4a
  classDef manual fill:#eeeeee,stroke:#888888,color:#333333
  classDef pending fill:#ffffff,stroke:#999999,color:#555555,stroke-dasharray:4 3
  class S4,S5,S6,S7 this
  class S3,S8,S9,S10,S9b,S11,S11b,S11c,S11d,S12,S13,S14,S15,S17,S17b,S19,S20 other
  class S1,S2 manual
  class SQ4,SB,S21 pending
```

**Dark blue:** this repository (P1S2), protocol steps 4–7. **Light blue:** the other finished scripts (P1S1 · P1S1_COCO_Dataset_Retriever, step 3; P1S3 · P1S3_Hash_Distances, steps 8–10; P1S3b · P1S3b_Pinned_Reference, step 9b; P1S4 · P1S4_Analysis_P1_Error_curves, steps 11a, 11b and 12–15; P1S4b · P1S4b_Benign_Transformation_Analysis, steps 11c and 11d; P1S5 · P1S5_Analysis_P2_Hash_Comparison, steps 17, 17b, 19 and 20). Steps 16 (not used) and 18 (dropped in protocol v4.2) are not drawn. Each box names the step by what it does; the script codes are in this list. **Grey:** protocol documents, not scripts. **Dashed:** steps not started yet.

## Usage

    python3 -m venv .venv && source .venv/bin/activate
    python3 -m pip install -r requirements.txt
    python3 -m unittest discover -s tests -v                                   # self-test, no network
    python3 generate_copies.py --in ~/COCOSubset --out ~/DVA_pilot --limit 100  # pilot
    python3 generate_copies.py --in ~/COCOSubset --out ~/DVA_copies             # full run

Options: `--seed` (master seed, default 20261029, the same as step 1), `--limit N` (first N originals
of the seeded order, for a pilot; their halves match the full run), `--workers` (default: all cores;
the output does not depend on it), `--qa` (contact sheets, default 50), `--no-verify` (skip re-reading
each PNG).

**`--limit` and splice copies.** Because the partition is computed over all originals before `--limit`
is applied, the half each original lands in always matches the full run. Removal and copy-move copies
also match the full run, since they only use the image's own objects. **Splice** copies are the
exception: a splice draws its donor object from the other originals processed in the same half, so
under `--limit N` the donor pool is only those `N` originals and a splice copy need not be byte-for-byte
identical to the one a full run would produce. To reproduce splice copies exactly, use the same
`--limit` (or no `--limit`) that created them.
An interrupted run resumes when started again with the same settings and output folder.

## Input (step-1 output)
`images/*.jpg` (original COCO bytes) and `annotations/instances_<split>2017.json`. Object outlines,
crowd flags and licences are read from the JSON, not from `labels/*.txt`: the YOLO files split an
object with several polygon parts into several lines and carry no crowd flag. For a train+val pool
(step 1 `--split trainval`) both annotation files are read and merged. When step 1 wrote
`images_manifest.csv` (version 1.1), every JPEG is checked against its SHA-256 before use and the run
stops on any mismatch; the checksums of step 1's records are stored in `run_metadata.json`.

## Output
| Path | Content |
| --- | --- |
| `originals/<id>.png` | JPEG decoded once to 8-bit RGB, stored lossless. The reference for every distance |
| `copies/<id>/<cell>.png` | One copy per catalogue cell (24 benign, 15 content-altering) |
| `manifest_originals.csv` | Half, size, licence id, SHA-256 of the JPEG and of the PNG |
| `manifest_copies.csv` | Status (`ok` / `not_applicable` + reason), parameters, target and measured area, changed-pixel share, donor/source object, attempts, seed, SHA-256 |
| `qa/contact_<id>.png` | Original plus all its copies, for the visual check |
| `run_metadata.json` | Settings, full catalogue, every parameter, Python/library/codec versions, SHA-256 of the annotations, the selection log and this script |

## Rules implemented
* **Partition:** seeded shuffle of the sorted image ids, alternating calibration/test (exact 50/50). Since protocol v4
  the two labels only keep splice donors (and step 3's reference pairs) within a group; every analysis uses all originals.
* **Seeds:** every copy's random choices use SHA-256(master seed, image id, cell), so results do not
  depend on run order or the number of processes.
* **Splice:** donor object from another original in the same half; donor and copy-move objects cover
  1–20% of their own image; scaled to the target area; Gaussian feather σ = 0.8 px.
* **Copy-move:** object from the same image, scaled to the target area, pasted where it does not overlap itself.
* **Removal:** mask dilated twice (3×3); the 0.6–1.6× target window applies **after** dilation; the
  object closest to the target is erased with OpenCV Telea inpainting (radius 3).
* **Not applicable:** up to 30 placement attempts, then the cell is recorded as not applicable.
* **Sharpening:** unsharp mask, radius 2, 100%, threshold 0.

## Author and license
Author: Jose Luis del Valle (joseluisdelvalle@gmail.com). MIT License; see `LICENSE`.

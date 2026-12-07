# OpenTactileAbacus

A collection of 3D-printable tactile abacus designs supporting accessible mathematics instruction, including learners who are blind or visually impaired and students developing foundational number sense.

This repository brings together the original 23-digit abacus design by **Takumi Okamoto** and the 4×9 counting abacus and 13-column abacus contributions by **Michael Ryan Hunsaker, M.Ed., Ph.D.** The separate attributions and licensing for these contributions are recorded in the [LICENSE](LICENSE) file.

## Product Images

### 23-Digit Abacus

<img src="image_for_readme/23digits.png" alt="Completed 23-digit abacus" width="400">
<img src="image_for_readme/23digits_print.png" alt="3D-printed 23-digit abacus" width="400">

### 4×9 Simplified Counting Abacus

<img src="image_for_readme/9x4_abacus.png" alt="Completed 4 by 9 simplified counting abacus" width="400">
<img src="image_for_readme/9x4_print.png" alt="3D-printed 4 by 9 simplified counting abacus" width="400">

### 13-Column Cranmer-Style Abacus

<img src="image_for_readme/13digits_abacus.png" alt="Completed 13-column Cranmer-style abacus" width="400">
<img src="image_for_readme/13digits_print.png" alt="3D-printed 13-column Cranmer-style abacus" width="400">

## Available Models

This project includes designs for different stages of tactile numeracy and abacus instruction. The models are intended to provide an instructional progression rather than require every learner to begin with a traditional soroban layout.

### 23-Digit Abacus

The 23-digit model is a tactile place-value abacus for representing numbers and performing calculations by touch. Its bead arrangement follows the familiar soroban convention: four lower beads represent one each, and an upper bead represents five.

### 4×9 Simplified Counting Abacus

The 4×9 model is intended for students who need an abacus as a concrete counting tool but may not yet be ready to use a five-value bead. It uses four rows of nine beads, with **every bead representing one**.

#### Why Start with a Simplified 1-Value Abacus?

A simplified, single-value abacus provides a concrete starting point for students in special education and learners with mathematical learning disabilities. Before learners can use calculation shortcuts, they need secure one-to-one correspondence: moving one bead should match one spoken number and one unit of quantity. With every bead representing one, what the learner sees and feels corresponds directly to the count.

On a standard soroban or Cranmer-style abacus, each column combines four lower beads worth one each with an upper bead worth five. For students still developing subitizing, unitizing, or benchmark-number skills, the change from one-value beads to a five-value bead can introduce an additional abstraction. The 4×9 design removes that mixed-value demand and reduces cognitive load, allowing learners to focus on counting, tracking quantities, coordinating fine-motor movements, and understanding one-to-one correspondence.

The uniform-value layout also supports early work with comparing quantities and simple addition and subtraction. Learners can move beads one at a time and experience quantities increasing or decreasing in a consistent way. It offers a tactile bridge toward place value and more advanced abacus strategies without requiring the five-bead convention at the outset.

Once a learner understands five as a group of five ones, a standard soroban can be introduced. At that stage, the upper five-bead is easier to understand as an efficient representation of a quantity the learner already knows, rather than as an unfamiliar value introduced before the underlying quantity is secure.

### 13-Column Cranmer-Style Abacus

The 13-column model is designed as a tactile analog to the Cranmer abacus, a format widely used by people who are blind or visually impaired. Its thirteen columns provide a compact place-value workspace for tactile number representation and calculation.

The Cranmer-style layout uses the conventional bead values within each column: four lower beads represent one each, and the upper bead represents five. This gives users a familiar tactile arrangement for working with place value and arithmetic. The 13-column version extends the project's model range beyond the 23-digit design and is intended for users who want a Cranmer-like form factor.

## Features

- **Protective Lids**: All newly made abacus models include protective lids to help prevent bead and frame damage from backpacks, bumps, and the rough handling that can occur when children transport them.
- **Tactile-Optimized Design**: Beads and frame designed for fingertip operation by visually impaired users
- **Multiple Learning Pathways**: Includes a single-value counting design as well as traditional five-and-one bead layouts
- **Print-in-Place Model**: Where supported by the model, the frame and beads are printed together, so the beads do not need to be installed separately
- **3D-Printable**: Compatible with standard 3D printers

## File Structure

The repository is organized as follows:

```text
OpenTactileAbacus/
├── 3mf/
│   ├── 13digits_abacus.3mf
│   ├── 23digits_abacus.3mf
│   └── 9x4_abacus.3mf
├── LICENSE
├── README.md
├── autodesk_fusion/
│   ├── 13digits_abacus.f3z
│   ├── 13digits_abacus.step
│   ├── 23digits_abacus.f3z
│   ├── 23digits_abacus.step
│   ├── 9x4_abacus.f3z
│   └── 9x4_abacus.step
├── image_for_readme/
│   ├── 13digits_abacus.png
│   ├── 13digits_print.png
│   ├── 23digits.png
│   ├── 23digits_print.png
│   ├── 9x4_abacus.png
│   ├── 9x4_print.png
│   └── assembly.jpg
└── stl/
    ├── 13digits_abacus.stl
    ├── 23digits_abacus_left.stl
    ├── 23digits_abacus_right.stl
    └── 9x4_abacus.stl
```

**Directory contents:**
- `3mf/`: Slicer-ready 3MF projects for all three abacus models.
- `autodesk_fusion/`: Editable Fusion 360 archives (`.f3z`) and neutral STEP exports (`.step`) for all three models.
- `image_for_readme/`: Model renders, print images, and the bead-release assembly photo used in this README.
- `stl/`: STL mesh files for the 13-column and 4×9 models, plus the left and right components of the 23-digit model.

## Print Specifications

### Tested Print Environment

- **3D Printer**: Bambu Lab X1 Carbon
- **Other Compatible Printers**:
  - Standard FDM 3D printers with a 0.4 mm nozzle
  - Printers with a sufficient build volume

### Recommended File Format

- **3MF File (Recommended)**: Includes print settings and supports optimized for Bambu Lab printers
  - The included profile uses **Bambu Support For PLA/PETG as filament 2 for the support interfaces** and sets the top Z distance to `0 mm`. Map filament 2 to the specified support material and use an AMS or an equivalent multi-material setup.
  - Do not map both filament slots to the same PLA spool without first adding a removable interface gap; the zero-gap interfaces may bond to the print-in-place parts.
- **STL Files**: For other printers or custom slicer settings
  - **Important (Bambu Studio)**: Set **Slice gap closing radius** (`slice_closing_radius`) to `0.02 mm` before slicing

### Recommended Settings

- **Layer Height**: 0.2 mm
- **Infill**: 15–20%
- **Supports**: May be required (refer to the layout and settings in the 3MF file)
- **Print Time and Filament Usage**: Vary by model and printer; consult the individual model files and slicer estimates
- **Material**: PLA recommended (ABS and PETG are also supported)

Print time and filament usage are estimates and depend on the selected model, printer, and slicer settings.

### Post-Processing

1. Carefully remove the support material.
2. For print-in-place bead models, insert a flat-head screwdriver with an approximately 3 mm-wide tip into the hole at the bottom of each bead. Move the bead back and forth several times to break the bonds formed during printing.

   <img src="image_for_readme/assembly.jpg" alt="Using a flat-head screwdriver in the hole at the bottom of a bead to release print bonds" width="400">

3. Check that each bead moves along its rod.
4. If a bead is tight, move it back and forth repeatedly to wear in the sliding surfaces. If it remains tight, lightly sand the rod.
5. Make sure all beads move smoothly and provide comfortable tactile operation.

> **Caution**: Work carefully and do not apply excessive force, as the screwdriver could damage the printed parts or cause injury.

## Usage

### Basic Operation

For the standard five-and-one layout:

1. **Five-value bead (upper bead)**: Each upper bead represents 5.
2. **One-value beads (lower beads)**: Each lower bead represents 1; four lower beads are provided per column.
3. Move beads toward or away from the reckoning bar according to the model's operating convention to represent numbers and perform calculations.

For the simplified 4×9 counting layout:

1. **Every bead represents 1**.
2. Move one bead at a time while counting aloud or matching the bead movement to another counting activity.
3. Use the rows to organize counts, compare quantities, and practice simple addition or subtraction.

## Learning Guide (mdBook)

The instructional guide is maintained in [`my-book/src`](my-book/src/). It currently provides a curriculum map for Abacus I and Abacus II and is intended to be expanded with original lessons and activities.

- **Published book:** [OpenTactileAbacus Learning Guide](https://mrhunsaker.github.io/OpenTactileAbacus/)
- **Build locally:** Install [mdBook](https://rust-lang.github.io/mdBook/), then run `cd my-book && mdbook serve`.
- **Publishing:** A GitHub Actions workflow builds `my-book` and deploys it to GitHub Pages when changes are pushed to the default `main` branch or manually triggered. Set the repository's Pages source to **GitHub Actions** if it is not already configured.

See [the source and development note](my-book/src/source-and-development.md) for attribution and licensing boundaries around the Hadley course material.

## Contributions and Improvements

Contributions to this project are welcome:

- **Issues**: Report bugs or suggest improvements
- **Pull Requests**: Submit design improvements or documentation updates
- **Discussions**: Share user feedback and examples of educational use

## Support and Contact

- **Issues**: Please use the GitHub Issues tab for questions and reports
  - Examples:
    - Requests for different size variations
    - Surface textures that improve tactile identification
    - Better assembly methods
    - Expanded educational guides
- **Discussions**: Exchange information through GitHub Discussions

## Credits and Authorship

- **Original 23-digit abacus design:** Takumi Okamoto.
- **4×9 simplified counting abacus and 13-column abacus designs/contributions:** Michael Ryan Hunsaker, M.Ed., Ph.D.

The repository contains work by both contributors. Please preserve the applicable attribution when sharing or adapting files. The [LICENSE](LICENSE) file identifies the respective copyright attribution and applies the Creative Commons Attribution 4.0 International License (CC BY 4.0) to the described contributions.

This project supports accessible mathematics education, tactile numeracy learning, and the education of people who are blind or visually impaired.

## License

The repository includes contributions attributed separately to Takumi Okamoto and Michael Ryan Hunsaker, M.Ed., Ph.D. The [LICENSE](LICENSE) file records those attributions and the applicable Creative Commons Attribution 4.0 International License (CC BY 4.0). When reusing or adapting material, identify the specific contribution used, credit its listed author, link to the license, and indicate any changes.

---

**We hope this project makes a meaningful contribution to the learning and daily lives of people who are blind or visually impaired, as well as students developing foundational numeracy skills.**

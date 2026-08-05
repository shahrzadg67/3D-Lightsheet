# Light-sheet data handoff guide — nf-core/lsmquant (NuMorph)

Two parts:
- **Part 1** — send this to the person acquiring the images. It says what to export and what to write down.
- **Part 2** — for me/you: how each pipeline parameter is derived from what they send back.

---

# Part 1 — For the imaging / wet-lab scientist

## The short version

The analysis pipeline needs the **raw, unprocessed image series exactly as the microscope wrote it** — not a rendered 3D file. Please do **not** stitch, fuse, convert, or clean anything up first; the pipeline does all of that, and it needs the individual raw tiles to do it correctly.

If your acquisition software already saves a folder of numbered `.tif` files, the ideal answer is: **just give me that folder, untouched.**

## What to export

| Requirement | Value |
|---|---|
| File format | **TIFF** (`.tif` / `.ome.tif`), uncompressed |
| Dimensionality | **2D — one file per z-plane** (not a 3D stack, not a multi-page TIFF) |
| Channels | **One channel per file** (not RGB, not composite) |
| Bit depth | **16-bit** grayscale |
| Tiles | **Separate, unstitched** — one file per tile position per plane per channel |
| Filenames | **Unchanged** from the acquisition software |

So for a 2×3 tile scan, 2 channels, 1500 z-planes, that is 2 × 3 × 2 × 1500 = 18,000 TIFF files. That is expected and correct.

## Please do NOT

- ❌ Export as **Imaris `.ims`**, `.czi`, `.lif`, `.nd2`, `.h5`, or a single multi-page/3D OME-TIFF
- ❌ **Stitch or fuse** tiles (in ImSpector, Zen, Imaris Stitcher, Fiji, Arivis, etc.)
- ❌ Convert to **8-bit**, or apply brightness/contrast/gamma/LUT changes that get baked in
- ❌ Apply **compression** (LZW, JPEG, ZIP) — leave TIFFs uncompressed
- ❌ **Downsample, bin, crop, or max-project**
- ❌ Apply flat-field / shading / background correction, deconvolution, or denoising
- ❌ **Rename or renumber the files**, or strip spaces/brackets out of the names

The filenames carry the tile coordinates, channel, and z index — the pipeline reads them to reassemble the volume. Renaming breaks it. A typical valid name looks like:

```
raw_RawDataStack[01 x 02]_C00_xyz-Table Z0001_UltraII Filter0001.ome.tif
```

Here `[01 x 02]` is the tile row/column, `C00` the channel/sheet, `Z0001` the z-plane index.

## Folder layout

**One folder per sample/brain**, containing all its TIFFs (flat is fine — no subfolders needed). Name the folder with the animal/sample ID:

```
/data/lightsheet/
├── ANIMAL_28/
│   ├── raw_RawDataStack[00 x 00]_C00_xyz-Table Z0000_UltraII Filter0000.ome.tif
│   ├── ...
├── ANIMAL_26/
│   └── ...
```

Please also include any **metadata / settings file** the software writes alongside the images (e.g. ImSpector's `.txt` / `_meta.txt`, Zen's `.xml`, or the OME-XML sidecar). It contains most of the numbers below.

## Information to send with the data

Please fill this in per sample (or per session if identical). Most of it is in the acquisition settings.

| Item | Your answer |
|---|---|
| Sample / animal ID | |
| Experimental group (e.g. WT / KO, genotype, replicate #) | |
| Age of animal at perfusion | |
| Clearing method (iDISCO / CUBIC / SHIELD…) | |
| **Voxel size X, Y (µm/pixel)** | |
| **Z step size (µm)** | |
| Objective + zoom / total magnification | |
| **Number of channels**, and for each: laser (nm), filter, and what it labels (e.g. TO-PRO-3 = nuclei, cFos = signal) | |
| Which text in the filename identifies each channel (e.g. `C00`, `Filter0000`) | |
| **Tile grid** (e.g. 2 × 3) and **tile overlap (%)** | |
| Single-sided or double-sided light sheet? | |
| Light-sheet width setting (%) | |
| Sample orientation: which anatomical direction is +X, +Y, +Z? (i.e. was the brain imaged dorsal-up, anterior-first, etc. — a photo of the mount is fine) | |
| Whole brain or one hemisphere? If one, left or right? | |
| Camera dark/offset value, if known | |
| Acquisition software + version | |
| Total data size (GB) and how you'll transfer it | |

## Transfer

Raw light-sheet data is typically **0.5–3 TB per brain**. Please do not email/Dropbox it — transfer to the cluster directly (Globus, `rsync`, or a hand-carried drive), and **generate checksums** (`md5sum`) before and after so we can confirm nothing was corrupted in transit.

---

# Part 2 — Mapping their answers onto the lsmquant parameter file

Each sample gets a row in the samplesheet and its own parameter CSV:

```csv
sample_id,img_directory,parameter_file
ANIMAL_28,/hpf/projects/msalter/sghazis/Imaging/ANIMAL_28/,/hpf/.../params_ANIMAL_28.csv
```

The parameter template is `assets/params_template_lsmquant.csv` in the pipeline repo (~110 fields — **all of them must be present**, even if blank). Only a handful actually depend on the imaging session:

| Parameter | Template value | Where it comes from |
|---|---|---|
| `group` | `TEST;WT;R1` | Your experimental design — group;genotype;replicate |
| `channel_num` | `C01;C00` | The literal token in the filename that identifies each channel. Read it off one filename. **Order must match `markers`.** |
| `markers` | `topro;ctip2` | What each channel labels (nuclear stain first, by convention) |
| `position_exp` | `[\d*;\d*];Z\d*` | Three semicolon-separated regexes matching the **x tile**, **y tile**, and **z index** in the filename. The default matches `...[01 x 02]..._Z0001...`. If their filenames differ, adjust these three patterns. |
| `resolution` | `1.2100;1.2100;4` | X;Y;Z in µm — X/Y from voxel size, Z from step size |
| `orientation` | `ail` | 3 letters, one each from {a/p}, {s/i}, {l/r}, describing what the +X,+Y,+Z image axes correspond to anatomically. Derive from their mounting description. |
| `hemisphere` | `both` | `both` / `left` / `right` / `none` |
| `overlap` | `0.20` | Tile overlap as a **fraction**, not a percent (20% → `0.20`) |
| `single_sheet` | `true` | One-sided vs. two-sided illumination |
| `ls_width` | `50` | Light-sheet width setting |
| `darkfield_intensity` | `101` | Camera offset. If unknown, take the median of a dark/blank frame. |
| `resample_resolution` | `25` | Atlas resolution in µm — your choice, must match the atlas files |
| `atlas_file` / `annotation_file` | `3Drecon-ADMBA-P4_*` | Pick the atlas matching the **animal age** (template is ADMBA P4; use an adult CCF for adults) |
| `count_method` / `model_file` / `gpu` | `3dunet` / blank / `0` | 3D-U-Net nuclei counting; `model_file` = absolute path to the trained `.h5` |

Everything else (`adjust_intensity`, `channel_alignment`, `stitch_images`, `sift_refinement`, `blending_method`, `rescale_intensities`, `register_images`, …) is processing behaviour and can stay at template defaults for a first run.

Sanity checks before launching:
- Count files: `ls ANIMAL_28/*.tif | wc -l` should equal tiles × channels × z-planes.
- Confirm bit depth and that it's single-plane: `python -c "import tifffile,sys; a=tifffile.imread(sys.argv[1]); print(a.shape, a.dtype)"` → expect `(H, W) uint16`.
- Test `position_exp` against a real filename before running the full pipeline.

## Run command

```bash
nextflow run nf-core/lsmquant -r dev \
  -profile singularity \
  --input samplesheet.csv \
  --outdir results \
  -work-dir /path/with/several/TB/free
```

---

*Sources: [nf-core/lsmquant usage docs](https://nf-co.re/lsmquant/dev/docs/usage/), the pipeline's `assets/params_template_lsmquant.csv` and `assets/numorph_params_schema.json`, and the underlying [NuMorph](https://pmc.ncbi.nlm.nih.gov/articles/PMC8530274/) toolbox. Filename convention example from [BrainPipe's file-formatting notes](https://github.com/PrincetonUniversity/BrainPipe/blob/master/FILE-FORMATTING.md) for LaVision/ImSpector exports.*

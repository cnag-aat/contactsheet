# contactsheet

Publication-ready Hi-C contact maps from a chromosome-level genome assembly and
paired Hi-C reads, in one command. No workflow manager needed.

```
assembly.fa.gz + Hi-C reads
  └─ chromap (Hi-C preset, PCR-duplicate removal)      → <prefix>.pairs.gz
       ├─ cooler cload / zoomify / balance             → <prefix>.mcool   (5 kb … 10 Mb)
       ├─ PretextMap / PretextSnapshot                 → <prefix>.pretext + png
       └─ contactsheet-plot                            → whole-genome + per-chromosome png/pdf
```

![Whole-genome contact map of ibLobDeci3.2 (GCA_964662295.2) at 1 Mb, --cmap fall](docs/example_genome_fall.jpg)

*Loboptera decipiens ibLobDeci3.2 (GCA_964662295.2), 1 Mb bins, `--cmap fall`.*

## Features

- **Readable sequence names.** ENA/NCBI headers are simplified while the
  assembly is decompressed: `CHR_1_OZ212012.1`, `MT_OZ212029.1`,
  `Chloroplast_<acc>` (also from NCBI's `plastid:chloroplast`),
  `scaffold_68_CBAAFG020000022.1`. Pre-publication names (`SUPER_1`, `CHR_1`,
  `Chr_1`, `chr_1`) are kept as they are. Characters other than letters,
  digits, `.`, `_` and `-` become `_`, since a `:` is read as a region by
  cooler and other tools. An old → new table is written to `<prefix>.names.tsv`.
- **Chromosomes labelled, everything else not.** Chromosome numbers run along
  the top and accessions down the left (`--label-style split`, as in genome-note
  figures). Unplaced and unlocalised sequences are drawn but not labelled, or
  left out with `--chroms-only`. If no sequence is named like a chromosome, a
  warning is printed and sequences ≥ 1 Mb are labelled instead.
- **True-to-scale whole-genome maps.** Maps are drawn in base-pair coordinates,
  not bins, so sequences shorter than a bin aren't inflated to a full bin. There
  is an Mbp scale along the bottom.
- **Several zoom levels.** Whole-genome maps at about 1000, 2500 and 4000 bins
  across, plus one map per chromosome. Output is 600 dpi PNG plus vector PDF
  (with a rasterised matrix).
- **Colour schemes.** `fall` (cooltools; default), `higlass` and `juicebox`.
- **Resumable.** Re-running skips mapping if the pairs file already exists.

## Install

Requires conda (or mamba).

```bash
git clone https://github.com/cnag-aat/contactsheet.git
cd contactsheet
./install.sh                         # named env "contactsheet"
./install.sh /shared/conda/contactsheet   # or an env at a prefix path
```

`install.sh` creates the env from `environment.yml` and copies `contactsheet`,
`contactsheet-plot` and `contactsheet-rename` into its `bin/`, so they're on
`PATH` once the env is activated. Re-run it after `git pull`: the env is only
updated if `environment.yml` changed.

On Apple Silicon, some bioconda packages have no native build; prefix the
install with `CONDA_SUBDIR=osx-64`.

## Usage

```bash
conda activate contactsheet
contactsheet ASSEMBLY.fa[.gz] HIC_READ_DIR [OUTDIR]
```

Read pairs are found in `HIC_READ_DIR` by mate suffix: `X.1.fastq.gz`/`X.2.fastq.gz`,
`X_1.fq.gz`, `X_R1.fastq.gz`, `X_R1_001.fastq.gz`, … All pairs are mapped together.

On SLURM, activate the env and submit the wrapper. `sbatch` passes your `PATH`
on to the job. The wrapper only sets resources, so copy it and adjust the
`#SBATCH` lines for your cluster. `install.sh` also puts a copy in
`$CONDA_PREFIX/share/contactsheet/`.

```bash
conda activate contactsheet
sbatch contactsheet.sbatch ASSEMBLY.fa.gz HIC_READ_DIR [OUTDIR]
sbatch --export=ALL,PLOT_OPTS="--cmap juicebox" contactsheet.sbatch ASSEMBLY.fa.gz HIC_READ_DIR
```

### Pipeline options (environment variables)

| Variable | Default | Meaning |
|---|---|---|
| `BINSIZE` | 5000 | finest mcool resolution (bp) |
| `MAPQ` | 1 | minimum MAPQ for chromap pairs |
| `RENAME` | 1 | simplify ENA/NCBI headers (0 = keep names as they are) |
| `LABEL_MIN` | 1000000 | size fallback for labelling when no chromosome names are found |
| `PLOT_OPTS` | | extra options for `contactsheet-plot` |
| `PRETEXT_SORT` | nosort | PretextMap `--sortby` (nosort keeps assembly order) |
| `THREADS` | SLURM / nproc | threads |
| `KEEP_TMP` | 0 | keep the uncompressed reference and chromap index |

### Re-plotting

`contactsheet-plot` works on any `.mcool`, so you can redraw figures without
remapping:

```bash
contactsheet-plot hic_maps/asm.mcool -o figs --chroms-only --formats pdf
```

Useful options:

- `--label-style split|combined|number|accession`. `combined` gives `1 (OZ212012.1)`.
- `--insdc-fasta GCA_xxx.fasta`: after INSDC submission, label the chromosomes
  with their accessions, without remapping the reads. Give it the FASTA of the
  submitted assembly from ENA or NCBI (gzipped is fine; a file of just the
  headers also works). Accessions are read from headers such as
  `>ENA|OZ596658|OZ596658.1 ... chromosome: 1`. A chromosome is matched by its
  number (`SUPER_1` is chromosome 1), other sequences by name (`contig:
  scaffold_25`), and if sequences are present their lengths are checked. With
  the default `--label-style split`, the accessions go down the left side.
- `--cmap fall|higlass|juicebox` (default `fall`).
- `--vmin-pct` / `--vmax-pct`: the colour-scale range as percentiles of non-zero
  pixels. The defaults are 5 (juicebox) or 50 (fall/higlass), and 99.5.
- `--genome-bins` / `--genome-resolutions`: the whole-genome zoom levels.
- `--chrom-max-bins`: per-chromosome resolution.
- `--fontsize max|auto|N` (default `max`). With `max`, whole-genome maps get the
  largest chromosome labels that fit inside their own chromosome, and the scale,
  axis name, colour bar and caption are enlarged too, so the figure stays
  readable when shrunk into a multi-panel figure. `auto` gives smaller text;
  `N` sets a fixed label size in points.
- Labels that don't fit inside their chromosome become **callouts**: placed in an
  outer row (top) or column (left) and joined to the chromosome by a leader line.
  With `max`, only microchromosomes (under 10% of the largest chromosome) and the
  smallest 15% of the others may become callouts; every other label sets the size.
- If the chromosomes are numbered consecutively (1, 2, 3, …, optionally followed
  by sex chromosomes), a run of small ones that don't fit is labelled as a range,
  such as **22–24**, with a bracket over the run, instead of separate callouts.
  Otherwise (numbering not in order) each gets its own callout.
- Unplaced sequences (each run of sequences not named as chromosomes) are
  labelled **Un**, as in UCSC's chrUn.
- `--size`, `--dpi`, `--title`, `--no-scale`, `--no-chrom-plots`, `--raw`.
- `--keep-mad-filter`: use the stored balancing weights as they are. By default,
  if those weights leave out bins, the figures are re-balanced in memory without
  cooler's MAD filter: whole-genome maps from the whole genome, per-chromosome
  maps from each chromosome's own contacts. The MAD filter leaves out
  repeat-rich blocks of normal coverage, which show as blank crosses. The
  `.mcool` itself is not changed.

See `contactsheet-plot --help` for the full list.

## Output

```
OUTDIR/
  <prefix>.pairs.gz          chromap pairs (deduplicated)
  <prefix>.mcool             balanced, 5 kb … 10 Mb
  <prefix>.pretext           for PretextView
  <prefix>.names.tsv         new name → original header
  <prefix>.chrom.sizes
  ref/                       .fai (plus reference and index with KEEP_TMP=1)
  plots/
    <prefix>.genome.<res>.{png,pdf}
    chromosomes/<prefix>.<chrom>.<res>.{png,pdf}
    pretext/                 PretextSnapshot images
  *.log
```

## License

MIT, see [LICENSE](LICENSE).

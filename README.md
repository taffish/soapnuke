# SOAPnuke

SOAPnuke filters sequencing reads and reports quality statistics for FASTQ, BAM and CRAM data.

SOAPnuke is developed by the [SOAPnuke project](https://github.com/BGI-flexlab/SOAPnuke). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `soapnuke` · `2.1.9-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/soapnuke/2.1.9-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/soapnuke) and [GHCR](https://github.com/taffish/soapnuke/pkgs/container/soapnuke).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**SOAPnuke 2.1.9** provides `SOAPnuke` and the lowercase alias `soapnuke`. Put the program name before a module such as `filter` for FASTQ or `filterHts` for BAM and CRAM. CRAM needs an external reference.

- `samtools` handles alignment files.
- `Rscript` runs the bundled plotting scripts in `/opt/soapnuke/Rscripts`, including `Q20Q30.R`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install soapnuke 2.1.9-r1
```

## Quick Start

Use single-end `reads.fq.gz` and a new output directory.

```sh
taf-soapnuke-v2.1.9-r1 SOAPnuke filter  -1 reads.fq.gz  -C clean.fq.gz  -o soapnuke_out  -T 4  -l 5  -q 0.5  -n 0.05  -4 30
```

Look for `clean.fq.gz` in `soapnuke_out/`.

## Usage

Show TAFFISH app help:

```sh
taf-soapnuke --help
```

Show the TAFFISH package version:

```sh
taf-soapnuke --version
```

Show the upstream SOAPnuke version:

```sh
taf-soapnuke SOAPnuke -v
taf-soapnuke soapnuke -v
taf-soapnuke -- -v
```

Show upstream module help:

```sh
taf-soapnuke SOAPnuke filter -h
taf-soapnuke SOAPnuke filterHts -h
taf-soapnuke SOAPnuke filterStLFR -h
taf-soapnuke SOAPnuke filtersRNA -h
taf-soapnuke SOAPnuke filterMeta -h
```

Run paired-end FASTQ filtering:

```sh
taf-soapnuke SOAPnuke filter \
  -1 reads_1.fq.gz \
  -2 reads_2.fq.gz \
  -C clean_1.fq.gz \
  -D clean_2.fq.gz \
  -o soapnuke_out \
  -T 8 \
  -l 5 \
  -q 0.5 \
  -n 0.05 \
  -4 30
```

Run single-end FASTQ filtering:

```sh
taf-soapnuke SOAPnuke filter \
  -1 reads.fq.gz \
  -C clean.fq.gz \
  -o soapnuke_out \
  -T 4 \
  -l 5 \
  -q 0.5 \
  -n 0.05 \
  -4 30
```

Run BAM/CRAM preprocessing through the htslib-enabled module:

```sh
taf-soapnuke SOAPnuke filterHts \
  -1 input.bam \
  -2 clean.bam \
  -o soapnuke_hts_out \
  -T 4 \
  -l 5 \
  -q 0.5 \
  -n 0.05 \
  -4 30
```

For CRAM input or CRAM output, pass the reference with `-E` as described by
upstream help:

```sh
taf-soapnuke SOAPnuke filterHts \
  -E reference.fa \
  -1 input.cram \
  -2 clean.cram \
  -o soapnuke_hts_out
```

Run the upstream plotting scripts after SOAPnuke writes statistics files:

```sh
taf-soapnuke Rscript /opt/soapnuke/Rscripts/Q20Q30.R \
  soapnuke_out/Distribution_of_Q20_Q30_bases_by_read_position_1.txt \
  soapnuke_out/Distribution_of_Q20_Q30_bases_by_read_position_2.txt \
  q20_q30.png
```

### TAFFISH Command Mode

This is a normal TAFFISH tool app with `command_mode = true`.

SOAPnuke itself uses module names such as `filter`, `filterHts`,
`filterStLFR`, `filtersRNA`, and `filterMeta`. Prefer the explicit executable
form:

```sh
taf-soapnuke SOAPnuke filter ...
taf-soapnuke SOAPnuke filterHts ...
```

Do not rely on:

```sh
taf-soapnuke filter ...
```

In command mode, a non-option first argument can be interpreted as a container
executable name rather than as a SOAPnuke module. The explicit
`taf-soapnuke SOAPnuke ...` form is unambiguous.

For option-leading arguments to the default upstream command, this also works:

```sh
taf-soapnuke -- -v
taf-soapnuke -- filter -h
```

The container also provides a lowercase `soapnuke` symlink to the same upstream
binary. It is a convenience alias, not a separate implementation.

### Functional Surface

Packaged upstream modules:

```text
filter       normal FASTQ preprocessing
filterHts    BAM/CRAM preprocessing, built with htslib support
filterStLFR  stLFR FASTQ preprocessing
filtersRNA   small RNA FASTQ preprocessing
filterMeta   metagenomic FASTQ preprocessing
```

The upstream `-v` option prints the runtime version but exits non-zero. Smoke
tests and examples capture the version text through `grep`; this is upstream
behavior, not a TAFFISH wrapper change.

FASTQ inputs may be plain text or gzip-compressed. Paired-end inputs must use
matching compression formats, and paired clean outputs must both be `.gz` or
both be plain text, matching upstream validation.

### TAFFISH help

```sh
taf-soapnuke-v2.1.9-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/soapnuke/2.1.9-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

FASTQ files may be plain or gzip-compressed. Both input mates must use the same compression format, and both cleaned outputs must match each other. CRAM input or output also requires a reference genome.

## Technical Details

Release: [v2.1.9-r1](https://github.com/taffish/soapnuke/tree/v2.1.9-r1) · [Package manifest](https://github.com/taffish/soapnuke/blob/8efbef4a5d95ee22cb0ddec65e318181ef4cb823/taffish.toml) · Image: `ghcr.io/taffish/soapnuke:2.1.9-r1`

<details>
<summary>Package overview</summary>

TAFFISH app for SOAPnuke, BGI's integrated quality control and preprocessing
tool for high-throughput sequencing data.

This package builds upstream SOAPnuke `2.1.9` from source and exposes the
upstream `SOAPnuke` executable through the versioned `taf-soapnuke` command.
The TAFFISH package name is lowercase `soapnuke`; the upstream project and
primary binary keep the original `SOAPnuke` capitalization.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install soapnuke
```

Install the exact release:

```sh
taf install soapnuke 2.1.9-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: soapnuke
command: taf-soapnuke
version: 2.1.9-r1
kind: tool
image: ghcr.io/taffish/soapnuke:2.1.9-r1
upstream: BGI-flexlab/SOAPnuke
upstream tag: SOAPnuke2.1.9
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, downloads the official upstream `SOAPnuke2.1.9` source
archive from GitHub, verifies the SHA256 checksum, and builds the binary with
`USEHTS=true`.

The image includes these user-facing commands:

```text
SOAPnuke
soapnuke
samtools
Rscript
```

`SOAPnuke` is the upstream executable. `soapnuke` is a lowercase symlink for
typing convenience. `samtools` and the htslib runtime are included for the
`filterHts` BAM/CRAM module and for small local BAM/CRAM checks. `Rscript` is
included so the upstream plotting scripts under `/opt/soapnuke/Rscripts` can
be used directly.

The runtime also contains the upstream README, ChangeLog, and GPLv3 license
text under `/opt/soapnuke/share`.

This app intentionally does not bundle reference genomes, adapter databases,
contaminant databases, sequencing platform presets beyond upstream defaults,
or downstream workflow orchestration. SOAPnuke's own modules and options are
available as-is through the upstream command.

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

</details>

<details>
<summary>Smoke Coverage</summary>

The smoke tests are independent and run without network access. They check:

- command presence for `SOAPnuke`, lowercase `soapnuke`, `samtools`,
  `Rscript`, `gawk`, `gzip`, `ldd`, and `sh`
- upstream runtime version `2.1.9`
- help banners for `filter`, `filterHts`, `filterStLFR`, `filtersRNA`, and
  `filterMeta`
- dynamic linkage to htslib and zlib
- a tiny paired-end `filter` run that writes clean FASTQ plus statistics
- tiny `filtersRNA` and `filterMeta` FASTQ runs, including gzip input/output
- a tiny `filterHts` BAM run generated with bundled `samtools`
- availability of all three upstream R plotting scripts

These tests verify packaging, command availability, and small real execution
paths. They are not a substitute for biological validation on production read
sets, platform-specific adapter schemes, or full downstream QC review.

</details>

<details>
<summary>Maintainer Notes</summary>

Useful checks before publishing:

```sh
taf check
docker build -t ghcr.io/taffish/soapnuke:2.1.9-r1 -f docker/Dockerfile .
taf build
TAFFISH_CONTAINER_BACKEND=docker target/taf-soapnuke-v2.1.9-r1 -- -v
TAFFISH_CONTAINER_BACKEND=docker target/taf-soapnuke-v2.1.9-r1 SOAPnuke filter -h
taf publish --dry-run
```

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0-only.

### Upstream

- Upstream repository: <https://github.com/BGI-flexlab/SOAPnuke>
- Release: <https://github.com/BGI-flexlab/SOAPnuke/releases/tag/SOAPnuke2.1.9>
- Upstream license: GPL-3.0-only
- Citation: Chen et al. 2018, Gigascience
- DOI: `10.1093/gigascience/gix120`
- PMID: `29220494`

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.

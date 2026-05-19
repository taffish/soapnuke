soapnuke 2.1.9-r1

TAFFISH wrapper for upstream SOAPnuke 2.1.9.

Usage:
  taf-soapnuke --version
  taf-soapnuke SOAPnuke <module> [options]
  taf-soapnuke soapnuke <module> [options]
  taf-soapnuke -- <upstream options>
  taf-soapnuke --compile [args...]

Wrapper options:
  -h, --help       Show this TAFFISH help
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Pass following arguments to the .taf program

Examples:
  taf-soapnuke SOAPnuke -v
  taf-soapnuke SOAPnuke filter -h
  taf-soapnuke SOAPnuke filterHts -h
  taf-soapnuke SOAPnuke filter \
    -1 reads_1.fq.gz -2 reads_2.fq.gz \
    -C clean_1.fq.gz -D clean_2.fq.gz \
    -o soapnuke_out -T 8 -l 5 -q 0.5 -n 0.05 -4 30
  taf-soapnuke SOAPnuke filter \
    -1 reads.fq.gz -C clean.fq.gz \
    -o soapnuke_out -T 4 -l 5 -q 0.5 -n 0.05 -4 30
  taf-soapnuke SOAPnuke filterHts \
    -1 input.bam -2 clean.bam -o soapnuke_hts_out -T 4
  taf-soapnuke Rscript /opt/soapnuke/Rscripts/Q20Q30.R \
    raw_q20q30_1.txt raw_q20q30_2.txt q20_q30.png

Important command-mode note:
  SOAPnuke uses module names such as filter, filterHts, filterStLFR,
  filtersRNA, and filterMeta. Because this TAFFISH app keeps command_mode=true,
  write the executable name:

    taf-soapnuke SOAPnuke filter -1 reads.fq.gz -C clean.fq.gz -o out

  Do not use the ambiguous form:

    taf-soapnuke filter -1 reads.fq.gz -C clean.fq.gz -o out

  The ambiguous form may try to run a container executable named filter.

Commands and aliases:
  SOAPnuke   upstream executable
  soapnuke   lowercase symlink to SOAPnuke
  samtools   bundled helper/runtime companion for BAM/CRAM work
  Rscript    bundled to run upstream plotting scripts

Packaged SOAPnuke modules:
  filter       normal FASTQ preprocessing
  filterHts    BAM/CRAM preprocessing, built with htslib support
  filterStLFR  stLFR FASTQ preprocessing
  filtersRNA   small RNA FASTQ preprocessing
  filterMeta   metagenomic FASTQ preprocessing

Input and output:
  FASTQ inputs may be plain text or gzip-compressed.
  Paired input files must use matching compression formats.
  Paired clean outputs must both be gzip or both be plain text.
  BAM/CRAM processing is available through filterHts.
  CRAM processing needs the upstream -E reference option.

Container contents:
  SOAPnuke, soapnuke, samtools, Rscript, gawk, gzip, file, htslib/zlib
  runtime libraries, upstream README, ChangeLog, GPLv3 license text, and
  upstream plotting scripts in /opt/soapnuke/Rscripts.

Not bundled:
  reference genomes, adapter databases, contaminant databases, platform-
  specific presets beyond upstream defaults, or downstream workflow tools.

Smoke coverage:
  command presence, version text, module help, htslib/zlib linkage, paired-end
  filter, filtersRNA, filterMeta, filterHts on a tiny BAM, gzip IO, and R
  plotting script availability.

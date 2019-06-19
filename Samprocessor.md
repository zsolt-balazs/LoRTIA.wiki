This page describes the usage of the Samprocessor.py module.

The Samprocessor module takes an aligned `SAM` or `BAM` file (ATTENTION: If you use `minimap2` to align the files, either remove the secondary alignments, or run `minimap2` using the `-Y` flag). 

### Sorting
The alignment file is first sorted by read name. The alignments with the same read name are compared to each other. This step is necessary in order to analyze the multiple alignments of each read.

### Dealing with multiple alignments of the same read
If two alignments with the same read name are overlapping, the longest alignment is kept. The non-overlapping alingments of the same read are renamed according to the following: the read name of the alignment will change from `readname` to `readname_1`, `readname_2` and so on. This step is necessary to make sure that each alignment has a unique name and and also to make sure that one nucleotide fragment is only represented once at a given genomic locus.

### Creating the out_put `BAM` file
Each kept and mapped alignment file is processed which includes:
* the identification of adapters
   * 3' and 5' adapters are searched for at both ends of the reads
   * 3' and 5' adapter statuses for both the left and the right ends of each alignment can either be "missing", "correct", "potential template switching", "false exon" or "out of place". For more information on this read the Wiki page of the [outputs].
* determining read orientation based on the adapters
   * At least one adapter has to be determined, and no contradicting adapter information is allowed, otherwise the mapping quality is set to 0 and the alignment is marked as QC_FAIL (but as no alignment can stay without read strand in the `SAM` file, the original alignment of the mapping is kept.
* the identifying introns
   * potential introns are identified based on the presence of the cigar `N`. An intron must not be preceded by an insertion longer than specified by the `--insert_before_intron` argument. Furthermore, introns cannot be flanked by "false exons", otherwise they will not be classified as an intron, but as "gaps". "False exons" are defined as first or last exons not longer than that specified by the `--first_exon` argument which contain an adapter that is suspicious of template switching.
* Finally the output `BAM` file is sorted (by read start positions) and indexed.

Explanation of constants for adapter search: 
```txt
S: softclip      M: Match (alignment)

 SSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM
    |____________ADAPTER________|
    -----------------------------: CHECK_IN_SOFT
    how many nucleotides are checked from the softclip

 SSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM
                                 ADAPTER\
                  CHECK_IN_MATCH:-----
how many nucleotides are checked from the beginning of the alignment

 SSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM
        |______ADAPTER______|
        CHECK_FROM_ALIGNMENT:---
how many bases are allowed between the start of the alignment and the adapter

 SSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM
                      FIRST_EXON:--------------------------------------
if an intron starts in this region, the adapter will be classified as 'out of place',
```

### Creating dictionaries
Read ends where adapters were identified (either with or without template-switching) as well as introns are listed in `TSV` files.

### Create the coverage `TSV` files
The script runs `bedtools genomecov` three times, to generate coverage files for the + and - strands and also one that contains reads from both strands and the reads that do not have a strand.

### Help menu
`Samprocessor.py --help`
```txt
usage: Samprocessor.py [-h] [--match_score [float]] [--mismatch_score [float]]
                       [--gap_open_score [float]] [--gap_extend_score [float]]
                       [-3 [string]] [-5 [string]] [--five_score [float]]
                       [--three_score [float]] [--check_in_soft [integer]]
                       [--check_in_match [integer]]
                       [--check_from_alignment [integer]]
                       [--shs_for_ts [integer]] [--first_exon [integer]]
                       [--match_in_first [integer]]
                       [--insert_before_intron [integer]]
                       input_file output_path

This is the first module of LoRTIA: a Long-read RNA-Seq Transcript Isofom
Annotator

positional arguments:
  input_file            Input file. Both .sam and .bam files are accepted.
  output_path           Output folder. Multiple output files are going to be
                        created using the input file's prefix (ie. the part
                        that precedes '.bam' or '.sam')

optional arguments:
  -h, --help            show this help message and exit
  --match_score [float]
                        The alignment scores for each match when searching for
                        adapters. Penalty scores should be supplied as
                        negative vaules. The default is: 2
  --mismatch_score [float]
                        The alignment scores for each mismatch when searching
                        for adapters. Penalty scores should be supplied as
                        negative vaules. The default is: -3
  --gap_open_score [float]
                        The alignment scores for each gap opening when
                        searching for adapters. Penalty scores should be
                        supplied as negative vaules. The default is: -3
  --gap_extend_score [float]
                        The alignment scores for each gap extension when
                        searching for adapters. Penalty scores should be
                        supplied as negative vaules. The default is: -3
  -3 [string], --three_adapter [string]
                        The 3' adapter to look for, the default is a polyA
                        tail of 30 adenines
  -5 [string], --five_adapter [string]
                        The 5' adapter to look for. The default is the
                        TeloPrime cap adapter: TGGATTGATATGTAATACGACTCACTATAG
  --five_score [float]  The minimum score that the adapter alignment should
                        reach to be recognized as a 5' adapter. The default
                        score is 20.0
  --three_score [float]
                        The minimum score that the adapter alignment should
                        reach to be recognized as a 3' adapter. The default
                        score is 20.0
  --check_in_soft [integer]
                        The number of nucleotides from the start of the soft
                        clip where the adapter sequence is searched for. It is
                        not advisable to search for adapters too deep into the
                        soft clip not only because it may increase running
                        time, but also because it increases false positive
                        hits. The default is 30.
  --check_in_match [integer]
                        The number of nucleotides from the start of the soft
                        clip where the adapter sequence is searched for. This
                        lets adapters be discovered even if they resemble some
                        genomic segments and therefore align to the genome.
                        The default is 10.
  --check_from_alignment [integer]
                        The maximum distance of the adapter from the
                        alignment. Some bases may be inserted or miscalled
                        between the adapter and the mapping part of the read,
                        This parameter allows those adapters to be considered
                        'correct' which do not start exactly at the end of the
                        mapped part but are a few bases off. The default value
                        is 3.
  --shs_for_ts [integer]
                        The minimum length of agreement (Short Homologous
                        sequence, SHS) between the start of the match part of
                        the alignment and the adapter that raises a suspicion
                        of template switching. Putative template switching
                        artefacts are listed in a separate file and are
                        excluded form further statistics. The value has to be
                        lesser than the value set by --check_in_match. If
                        greater or equal value is set, the program will not
                        look for signs of template switching. The default
                        value is 3 nucleotides.
  --first_exon [integer]
                        Alignment ends are often placed far away from from the
                        rest of the read if the adapter maps to a nearby part
                        of the genome. This option sets the length of the
                        first exon, under which the matching part of of the
                        alignment should be checked for the presence of the
                        adapters. The default is 30.
  --match_in_first [integer]
                        Alignment ends are often placed far away from from the
                        rest of the read if the adapter maps to a nearby part
                        of the genome. With this option, the user can set how
                        many nucleotides from the matching part of the
                        alignment should be aligned to the adapter if at least
                        half of the nucleotides match to the adapter, the exon
                        will be considered false. The default is 15.
  --insert_before_intron [integer]
                        The maximum allowed insert length immediately before
                        an intron. Triple-chimeric reads are often as an exon,
                        a long insert and another exon. In these cases the
                        inserts are usually several hundred nts long and are
                        unmapped because they stem from another contig or
                        would be mapped to the complementary strand. The
                        default value is 20 nts.
```
[outputs]: https://github.com/zsolt-balazs/LoRTIA/wiki/Outputs
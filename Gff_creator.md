This page describes the Gff_creator module.

The Stats module takes an aligned requires a coverage file and a tab-separated value (TSV) file listing the positions of the detected features. The output files will contain the statistics of a given feauture in a TSV format. If the features of interest are introns, the reference FASTA file also has to be specified using the --reference argument. The LoRTIA pipeline runs the Stats.py script for the l3, l5, r3, r5 and in feature files separately.

This module gathers coverage information about each potential feature, also determines the number of potential features in a given window (specified by the --window[50] argument) and picks the feature with the highest number of supporting reads in a smaller window (specified by the --wobble[10] argument). If there are peaks of the same height, the outermost (the most upstream if the feature is a TSS or the most downstream if the feature is a TES) peak will be picked. The Poisson or the negative binomial distribution is determined based on the number of potential features in a larger window (101 nt wide per default) around the feature of interest. A feature is only qualified if it is a local maximum, if it passes the minimum number of supporting reads (--minimum[2]) filter and the minimum ratio of coverage filter (--ratio[0.001]). The significance of all qualified features is tested against the Poisson or the negative binomial distributions. The p-value is corrected using the Bonferroni method.


## Help menu

`Gff_creator.py --help`
```txt
usage: Gff_creator.py [-h] [-o [file]] [-s [string]] [-f [bool]]
                      prefix feature

This is the third module of LoRTIA, a Long-read RNA-Seq Transcript Isofom
Annotator. This module creates gff files from the feature statistics.

positional arguments:
  prefix                The path and the prefix of the statistics, which are
                        to be used for the gff.
  feature               The type of feature for which the gff is generated.
                        Options include 'tss' for transcriptional start sites,
                        'tes' for transcriptional end sites and 'intron' for
                        introns.

optional arguments:
  -h, --help            show this help message and exit
  -o [file], --output_gff [file]
                        The output file that is to be generated.
  -s [string], --significance [string]
                        The method which should be used to filter the TSS and
                        TES features. A single features significance can be
                        evaluated compared to the Poisson [poisson] or the
                        Pólya-Aeppli [polya-aeppli] distributions. The default
                        is that every qualified feature is selected.
  -f [bool], --force_consensus [bool]
                        Accept only those introns which have the GTAG, GCAG,
                        ATAC consensus sequences. Type True to enable this. By
                        default every qualified intron is selected.
```txt


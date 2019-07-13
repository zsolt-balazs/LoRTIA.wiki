This page describes the usage of the Stats.py module.

The Stats module takes an aligned requires a coverage file and a tab-separated value (`TSV)` file listing the positions of the detected features. The output files will contain the statistics of a given feauture in a `TSV` format. If the features of interest are introns, the reference `FASTA` file also has to be specified using the `--reference` argument. The LoRTIA pipeline runs the Stats.py script for the `l3`, `l5`, `r3`, `r5` and `in` feature files separately.

This module gathers coverage information about each potential feature, also determines the number of potential features in a given window (specified by the `--window[50]` argument) and picks the feature with the highest number of supporting reads in a smaller window (specified by the `--wobble[10]` argument). If there are peaks of the same height, the outermost (the most upstream if the feature is a TSS or the most downstream if the feature is a TES) peak will be picked. The Poisson or the negative binomial distribution is determined based on the number of potential features in a larger window (101 nt wide per default) around the feature of interest. The size of this window is defined by the `--window[50]` argument by determining the number of nucleotides that should be taken into consideration both upstream and downstream of a given nucleotide. A feature is only qualified if it is a local maximum, if it passes the minimum number of supporting reads (`--minimum[2]`) filter and the minimum ratio of coverage filter (`--ratio[0.001]`). The significance of all qualified features is tested against the Poisson or the negative binomial distributions defined by the `--significance` argument. The p-value is corrected using the Bonferroni method.

### Introns
In case of introns, the number of reads supporting a given intron divided by the number of reads supporting the peak intron in its small window vicinity has to be higher than the rare intron ratio defined by the `--rare-intron[0.05]` argument (the +/- wobble is calculated both from the donor and the acceptor sites, and only those other introns count whose donor and acceptor sites are both inside these two windows). The genomic sequences flanking the introns are also extracted from the `--reference` file and are used to determine consensus usage and the possibility of template switching. The orientation of introns is determined based on the presence of a consensus sequence, therefore introns with GT/AG flanking sequences are considered +, while those with CT/AG are -. Otherwise the `--minimum[2]` argument works the same way as it does in case of the other features.

## Help menu
`Stats.py --help`

```
usage: Stats.py [-h] [-w [integer]] [-r [reference_fasta]] [-m [integer]]
                [-f [string]] [-b [integer]] [-i [integer]]
                [--rare_intron [float]] [--match_score [float]]
                [--mismatch_score [float]] [--shs_for_ts [int]] [-t [float]]
                [-d [integer]] [-s [integer]]
                coverage_file feature_file

This is the second module of LoRTIA, a Long-read RNA-Seq Transcript Isofom
Annotator. This module calculates the statistics of transcript features.

positional arguments:
  coverage_file         The tsv file which contains the coverages. The tsv
                        file should contain 3 columns: contig, position and
                        coverage.
  feature_file          A tab-separated values file containing feature
                        statistics produced by the Samprocessor.

optional arguments:
  -h, --help            show this help message and exit
  -w [integer], --window [integer]
                        The window that is examined when calculating the
                        Poisson and negative binomial distributions. Setting
                        low values finds false positives in a noisy data,
                        while setting high values leads to false negatives
                        due to the different transcriptional activity of
                        different genomic regions. The default value is 50,
                        which translates to a 101 nt bin (examined nucleotide
                        +/- 50 nucleotides).
  -r [reference_fasta], --reference [reference_fasta]
                        The reference fasta file. Template-switching in the
                        case of putative introns is going to be checked
                        according to this file.
  -m [integer], --minimum [integer]
                        The minimal number of reads for the feature to be
                        accepted.
  -f [string], --feature [string]
                        The feature that is examined. Options are 'r5' for
                        reverse strand 5' ends, 'l3' for reverse strand 3'
                        ends, 'l5' for forward strand 5' ends, 'r3' for
                        forward strand 3' ends and 'in' for introns. By
                        default the tsv file's last two characters before the
                        .tsv extension are considered.
  -b [integer], --wobble [integer]
                        The window, in which only one of each feature is
                        expected, and locations with lesser support are
                        considered to be derivatives of the major. The default
                        value is 10, which means that only one feature of a
                        kind can be described in a 21 nt bin (location +/-10
                        nt). This only applies to TSSs and TESs.
  -i [integer], --intron_wobble [integer]
                        This option is only important for error-prone reads.
                        Sequencing errors can disrupt the mapping of introns.
                        Rare splice juntions can be detected in the close
                        vicinity of more frequently utilized splice junctions.
                        The rare splice junctions are likely to be results of
                        sequencing errors of the more frequent version. This
                        option regulates the window in which a rare intron
                        will be considered to have stemmed from a sequencing
                        error. The default value is 15 nt. That means that the
                        rare introns which are no further than 15 nt away from
                        more frequent introns, will be considered to be
                        sequencing errors.
  --rare_intron [float]
                        This option is only important for error-prone reads.
                        Sequencing errors can disrupt the mapping of introns.
                        Rare splice juntions can be detected in the close
                        vicinity of more frequently utilized splice junctions.
                        The rare splice junctions are likely to be results of
                        sequencing errors of the more frequent version. This
                        option determines how much rarer an should be than the
                        most frequent intron in its +/- 'intron_wobble'
                        vicinity, in orderd to be discarded as a sequencing
                        error. The default value is 0.05.
  --match_score [float]
                        The alignment scores for each match when searching for
                        adapters. Penalty scores should be supplied as
                        negative vaules. The default is: 2
  --mismatch_score [float]
                        The alignment scores for each mismatch when searching
                        for adapters. Penalty scores should be supplied as
                        negative vaules. The default is: -3
  --shs_for_ts [int]    The minimum length of agreement (Short Homologous
                        sequence = SHS) between the start of the match part of
                        the alignment and the adapter that raises a suspicion
                        of template switching. Putative template switching
                        artefacts are listed in a separate file and are
                        excluded form further statistics. The value has to be
                        lesser than the value set by --check_in_match. If
                        greater or equal value is set, the program will not
                        look for signs of template switching. The default
                        value is 3 nucleotides.
  -t [float], --ratio [float]
                        The minimal ratio of the coverage that a feature has
                        to reach to be accepted. The default value is 0.001.
  -d [integer], --distance [integer]
                        The distance from the feature position where coverage
                        should be calculated. The default value is 15. A
                        positive value should be given, the inward direction
                        is calculated by the program automatically.
  -s [integer], --cov_sample [integer]
                        The number of nucleotides where the coverage should be
                        averaged. This many consecutive nucleotides will be
                        considered from the 'distance' towards the feature.
                        Its absolute value has to be smaller than or equal to
                        the value of 'distance'. The default value is 5.
```
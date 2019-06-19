This page describes the Gff_creator module.

The Gff_creator module takes a `prefix` of `Stats.py` output files and a `feature`, where the `prefix` is generally the same as the `prefix` in the `prefix.sam` file that was processed by the LoRTIA toolkit and `feature` can either be `tss`, `tes` or `intron`. Please note that if you are not running the script from the same directory where the files are located, the whole path to the files has to be specified with the `prefix` argument. If `tss` is specified, the module looks for files with names of `prefix_l5_tss.tsv` and `prefix_r5_tss.tsv`. If the `feature` is `tes` then `prefix_l3_tes.tsv` and `prefix_r3_tes.tsv` files are searched for. If the `feature` argument is `intron`, then the `prefix_intron.tsv` file is used.

This module gathers selects those transcript features that have passed the qualification criteria specified in the Stats module and outputs them into a `prefix_feature.gff3` file. The `--significance` argument can be specified to only include TSS or TES features that significantly differ from the given distribution. Options include `poisson` and `negative binomial`. If `--significance` is not specified, all the qualified features are included in the output `GFF` file. The `--force_consensus` argument specifies whether only those introns should be written into the output `GFF` file which have a consensus splice site (GT/AG, GC/AG or AT/AC).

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
```


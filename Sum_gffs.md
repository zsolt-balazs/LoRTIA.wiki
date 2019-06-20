This page describes the Sum_gffs module.

The `Sum_gffs.py` module sums the feature counts among a list of files specified by the `listfile` and outputs a merged table that contains the feature counts for each file. This module can be used to summarize the LoRTIA outputs of multiple samples. This module is not part of the LoRTIA pipeline, it can only be run separately.

The module regards features that are no further than `--wobble[10]` nucleotides away from each other as one feature. The `--wobble[10]` argument is not used when characterizing introns.

## Help menu

`Sum_gffs.py --help`

```txt

usage: Sum_gffs.py [-h] [-b [integer]] list_file outpath feature

This is a module that merges gffs.

positional arguments:
  list_file             The file that lists the folders from where the feature
                        files are to be merged.
  outpath               The folder where the merged files should be placed.
  feature               The feature that is examined. Options are 'intron' for
                        introns, 'tes' for transcriptional end sites and 'tss'
                        for transcriptional start sites.

optional arguments:
  -h, --help            show this help message and exit
  -b [integer], --wobble [integer]
                        The wobble that is to be used to merge TSS and TES
                        feature positions. The default is +/- 10nt.
```
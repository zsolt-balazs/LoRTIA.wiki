This page describes the Sum_gffs module.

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
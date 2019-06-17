The LoRTIA toolkit produces several output files in the output directory. All files will have the same prefix that the `prefix.sam` input file had.

- [`out.bam`](#bam)
- [`stranded_only.bam`](#stranded)
- [coverage `TSV` files](#coverage)
- [adapter `TSV` files](#tsv)
- [feature `TSV` files](#feature)
- [feature `GFF` files](#gff)
- [`tr.bam`](#tr_bam)
- [`tr.gff3`](#tr_gff)
- [`tr.tsv`](#tr_tsv)

## <a name="bam"></a>`out.bam`
This is a sorted and indexed `BAM` file that can be further processed by tools such as `samtools` or viewed by browsers such as IGV. The read directions are set based on adapter information. Only "correct" and "potential template switching" adapters are used to set read strand. The adapter information is added to the alignment as read tags `r3` for 3' adapter on the right end, `r5` for 5' adapter on the right end, `l3` for 3' adapter on the left end and `l5` for 5' adapter on the left end. The identified introns are listed at the `in`, the gaps are listed at the `ga` tag. Those alignments whose strandedness could not be determined, are marked as "QC_FAIL" and have a mapping quality of 0. This means that standard browser settings may not display these reads, check your view settings if you want to view these alignments as well! These processed reads also contain a `re` tag that marks the end of the read, which is otherwise not included in the `SAM` file.

## <a name="stranded"></a>`stranded_only.bam`
The same as the `out.bam` file, but it does not contain the alignments whose orientation could not be determined. This file is used for the creation of the stranded coverage files.

## <a name="coverage"></a>coverage`TSV` files
The stranded and non-stranded coverages as determined by `bedtools` based on the `stranded_only.bam` and the `out.bam` files.

## <a name="tsv"></a>adapter `TSV` files
A list of genomic coordinates for adapters (`l3`,`l5`,`r3`,`r5`) and introns (`in`) and the number of alignments in which they found.

## <a name="feature"></a>feature `TSV` files
The statistics of each potential feature (for coordinates listed in the above detailed `TSV` files. The features are transcriptional start sites (TSS), transcriptional end sites (TES) and introns.

## <a name="gff"></a>feature `GFF` files
The list of transcript features that have passed the filters. The score column of the file contains the number of alignments that supported the given feature. The last column of the `intron.gff3` file specifies the consensus sequence (GT/AG, GC/AG or AT/AC) utilized by the intron.

## <a name="tr_bam"></a>`tr.bam`
Same as the `stranded_only.bam` file, but contains additional information about whether an alignment determined a transcript (`tr` tag) and the alignments only contain annotated introns under the `in` tag. Unannotated introns which are longer than that specified by the `--gap` argument are classified as gaps. An alignment that contains a gap cannot determine transcripts

## <a name="tr_gff"></a>`tr.gff3`
A `GFF` listing the transcripts annotated by the LoRTIA toolkit. The score column of the file contains the number of alignments that supported the given transcript.

## <a name="tr_gff"></a>`tr.tsv`
As `GFF` files do not allow certain characters, the unique (descriptive) transcript name  is given in this file, with the corresponding transcript name that is displayed in the `GFF` file. This file is produced to facilitate the comparison of multiple samples, since the same transcript has the same name in these files, but not in the `GFF` files.
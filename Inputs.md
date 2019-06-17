The LoRTIA toolkit requires the following input files:
- [An alignment (`SAM` or `BAM` file)](#alignment)
- [A reference file](#reference)

## <a name="alignment"></a>An alignment (`SAM` or `BAM` file)
Any `SAM` or `BAM` file is accepted, regardless of the platform that produced the reads. As long as the reads contain adapters which mark the two ends of the full-length transcripts, a complete isoform annotation is possible. The reads should not be trimmed. Error correction can be beneficial as long as it does not conceal adapter information. Please note that error correction can take away valuable "single-molecule" information. The `SAM` or `BAM` files can be produced by any mapper, however when mapping with `minimap2`, either run `minimap2` with the `-Y` option or filter out secondary alignments before using the LoRTIA toolkit.

## <a name="reference"></a>A reference file
The reference file should be the same as the reference file used for the mapping. The reference file is only used to look up genomic sequences flanking potential exons in order to determine consensus usage and to state whether the potential intron could have been a result of template switching.
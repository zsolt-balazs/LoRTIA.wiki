This page describes the usage of the Transcript_Annotator.py module.

The Transcript_Annotator module takes an input `BAM` file, and a `gff_prefix` that has to be the same `prefix` shared by the `prefix_tss.gff3`, `prefix_tes.gff3` and `prefix_intron.gff3` files, which define the annotated transcript features. The transcripts are annotated based on the reads in the `input_file` which connect unique sets of transcript features. The output files are the `output_prefix_tr.bam` and its index file as well as the `output_prefix_tr.tsv` and `output_prefix_tr.gff3` files which contain the transcript annotation. The input `BAM` file has to be a `BAM` file that was created by the `Samprocessor.py` module, because the Transcript_Annotator script checks the adapter statistics that were output the `Samprocessor.py` module. Ideally the `prefix_stranded_only.bam` file is used as `input_file `. The `prefix_out.bam` files lead to the same results, but are processed slower, as they contain many reads that cannot specify transcripts. The `--wobble[10]` argument should be the same value that was used when running the `Stats.py` module. This argument specifies the range in which the reads should start in relation to annotated TSSs (and the same for TESs) in order for them to be considered as transcripts. The `wobble[10]` argument is not considered when looking for annotated introns in the reads. Only exact intron matches are accpeted. Only reads that have correct adapters on both of their ends,  and these ends fall in the range around annotated TSSs and TESs are considered as transcripts. The `--gap[1]` argument defines the largest length for a gap to be allowed in a read that defines a transcript. A gap is defined as a non-annotated intron. Large gaps often arise from chimeric reads that can be ligation or template-switching artifacts, while shorter gaps are often inaccurate mappings of real introns, multinucleotide-deletions due to sequencing errors or template-switching artefacts. The `--mintr_count[1]` argument specifies the number of full-length reads that have to support a given transcript in order for it to be annotated.


## Help menu

`Transcript_Annotator.py --help`

```txt
usage: Transcript_Annotator.py [-h] [-b [integer]] [-g [integer]]
                               [--mintr_count [integer]]
                               input_file gff_prefix output_prefix

This is the last module of LoRTIA: a Long-read RNA-Seq Transcript Isofom
Annotator

positional arguments:
  input_file            Input file. Both .sam and .bam files are accepted.
  gff_prefix            The prefix of the gff files. Endings such as _tes,
                        _tss and _intron will be assumed.
  output_prefix         Output prefix used for the .bam and the .gff files
                        which are created by the program.)

optional arguments:
  -h, --help            show this help message and exit
  -b [integer], --wobble [integer]
                        The window, in which only one of each feature is
                        expected, and locations with lesser support are
                        considered to be derivatives of the major. The default
                        value is 10, which means that only one feature of a
                        kind can be described in a 21 nt bin (location +/-10
                        nt). This only applies to TSSs and TESs.
  -g [integer], --gap [integer]
                        The largest allowed gap in the alignment with which it
                        still constitutes as a transcript. Gaps are deletions
                        which are not found in the gff of accepted introns.
                        Such gaps can be present in chimeric reads which are
                        often artefactual. Only the introns as defined by the
                        mapper count, deletions do not. The default value is
                        1.
  --mintr_count [integer]
                        The minimum number of reads that has to support a
                        transcript isoform for the isoform to be reported. The
                        default is 1.
```
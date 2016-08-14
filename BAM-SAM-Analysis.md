# Analysis of BAM/SAM files

## Introduction

The SAM (Sequence Alignment/Map) file format is a common file format output by standard nucleotide alignment programs. It is a tab-separated file with multiple sections. Of particular interest are:  
 1. The header section, which can contain information about the reference sequences/genome to which the sequencing reads were aligned.  
 2. The alignment section, which contains information about the alignments of sequencing reads to reference sequences. Refer to the [SAM Format Specification](https://samtools.github.io/hts-specs/SAMv1.pdf) page for more details.

SAM files are jam-packed with information about sequence alignments. They can be parsed easily from the command line using awk coupled with pattern-matching. In addition, a number of individuals have designed various tools specifically to parse these files and extract commonly-searched information. A few important tools to be familiar with are:  

### [SAMtools](https://github.com/samtools/samtools)
SAMtools is designed to quickly and easily process SAM and BAM files utilizing a variety of different commands. I will summarize common commands here. Further information can be found from Ethan Cerami's [BioBits blog](http://biobits.org/samtools_primer.html#UnderstandingtheSAMFormat) post and Dave Tang's [SAMtools Wiki](http://davetang.org/wiki/tiki-index.php?page_id=50) post. Basic usage comprises a samtools command and any pertinent options:  

     samtools <command> [options]

Common samtools commands are:
 + **view** - Extract/print alignments from SAM or BAM format. Default is to output all alignments, but can also specify subregions and output alignments that overlap the specified regions.
 + **mpileup** - Generate BCF or pileup for BAM files. Records are grouped by read group sample identifiers.
 + **sort** - Sort alignments by left-most alignment coordinate.
 + **index** - Index a *sorted* alignment file. Allows for faster access to sequences and is required for many other tools
 + **idxstats** - Print index stats - ref seq, sequence length, number mapped/unmapped reads
 + **faidx** - Index reference FASTA sequences (required for BWA MEM alignment)
 + **flagstat** - Calculates statistics based on FLAG values

### [Picard](http://broadinstitute.github.io/picard/)
Picard is another set of command-line tools, created by the Broad Institute for manipulating NGS sequence data. It can handle a greater variety of files than SAMtools, but I will limit my discussion to SAM/BAM files. Their github page, linked above, has a wealth of information about tool utilization and output as well as a number of other resources. Basic picard usage comprises a call to the desired jar file and any options. This post assumes installation of picard and an environment variable $PICARD set to the directory containing all .jar files.

     java -jar $PICARD/desired.jar [options]

Common picard tools are:
 + **SortSam.jar** - Sort a SAM/BAM file. Can sort by coordinate or queryname. Sorting with coordinates first sorts by reference sequence name and then by leftmost mapping position.
 + **BuildBamIndex.jar** - Generates *.bai index file. Requires input to be sorted by coordinate
 + **BamIndexStats** - Generates index stats from BAM file. Output identical to `samtools idxstats`
 + **CollectAlignmentSummaryMetrics** - Summary of alignment metrics detailing quality of read alignments

### [bedtools](http://bedtools.readthedocs.io/en/latest/)
I'm less-familiar with bedtools and will have to update this section in the future. According to the docs, bedtools is a "swiss-army knife" of genomics analysis tasks. It allows "genome arithmetic" to be performed on alignment results: intersect, merge, count, complement, and shuffle genomic intervals from common alignment files. They provide a [tutorial](http://quinlanlab.org/tutorials/bedtools/bedtools.html) to help get started. Command usage follows the samtools format:

     bedtools <command> [options]

Tools I have used so far:
 + **intersect** - Screen for overlaps between two sets of genomic features
 + **getfasta** - Extract sequences from a FASTA file for each of the intervals defined in a BED/GFF/VCF file

### Sample Usage
Below I will outline how these tools can be used for genomic analysis, in the context of my current TCR-sequencing project. 
#### Summary of Project
As part of this project, we produce FASTQ files containing sequences from t-cell beta receptor genes or synthetic templates. We currently align these sequences using a program called [MiXCR](http://mixcr.readthedocs.io/en/latest/), but would like to check the quality of these alignments using a standard alignment tool, BWA MEM. Our sequencing reads are aligned to either the human genome, mouse genome, and artificial "genome" of VDJ sequences, or an artificial "genome" of synthetic template sequences. There are a number of ways in which we need to check the alignments:

 1. Overall alignment quality
  a. How many total reads aligned to each of the genomes?
  b. How many reads aligned with their proper pairs?
  c. What are the alignment qualities in terms of mapping scores?

#### Sample data
One of our qc issues is determining how well BWA MEM can properly align our reads. An easy way to do this is to check the alignments of our synthetic templates. We know the exact sequence of the synthetic templates that we spike into our samples prior to PCR and sequencing. With this information we can create a reference genome of the exact sequences we expect to find in our FASTQ files and align to them. We can also align to our VDJ "genome" (insert reason). Not only will this give us information about alignment quality, but we can also determine the mutation rate of our sequences.

#### Pipeline

Sequence files in FASTQ format are already generally large files, but SAM files are even larger. SAM files not only contain more information than just header and sequence, they also can contain multiple alignments for each read. Because of their size, SAM files are usually stored and manipulated in the binary format, or BAM file. SAMtools can easily convert between the two:

     samtools view -bS -o 







### References
http://biobits.org/samtools_primer.html#UnderstandingtheSAMFormat

https://samtools.github.io/hts-specs/SAMv1.pdf
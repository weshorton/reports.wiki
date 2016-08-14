## Analysis of BAM/SAM files

### Introduction

The SAM (Sequence Alignment/Map) file format is a common file format output by standard nucleotide alignment programs. It is a tab-separated file with multiple sections. Of particular interest are:  
 1. The header section, which can contain information about the reference sequences/genome to which the sequencing reads were aligned.  
 2. The alignment section, which contains information about the alignments of sequencing reads to reference sequences. Refer to the [SAM Format Specification](https://samtools.github.io/hts-specs/SAMv1.pdf) page for more details.

SAM files are jam-packed with information about sequence alignments. They can be parsed easily from the command line using awk coupled with pattern-matching. In addition, a number of individuals have designed various tools specifically to parse these files and extract commonly-searched information. A few important tools to be familiar with are:  
 1. [SAMtools](https://github.com/samtools/samtools)  
  a. [Intro tutorial](http://biobits.org/samtools_primer.html#UnderstandingtheSAMFormat)  
  b. [Common commands](http://davetang.org/wiki/tiki-index.php?page_id=50)
 2. [Picard](http://broadinstitute.github.io/picard/)
 3. [bedtools](http://broadinstitute.github.io/picard/)

### SAMtools
SAMtools is designed to quickly and easily process SAM and BAM files utilizing a variety of different commands. Basic usage comprises a samtools command and any pertinent options:  

     samtools <command> [options]

Common samtools commands are:
 1. view  
   Extract/print alignments from SAM or BAM format. Default is to output all alignments, but can also specify subregions and output alignments that overlap the specified regions.
 2. mpileup
   Generate BCF or pileup for BAM files. Records are grouped by read group sample identifiers.
 3. sort
   Sort alignments by left-most alignment coordinate.
 4. index
   Index a *sorted* alignment file. Allows for faster access to sequences and is required for many other tools
 5. idxstats (similar to picard tool...update with name)
   Print index stats - ref seq, sequence length, number mapped/unmapped reads
 6. faidx
   Index reference FASTA sequences (required for BWA MEM alignment)



Sequence files in FASTQ format are already generally large files, but SAM files are even larger. SAM files not only contain more information than just header and sequence, they also can contain multiple alignments for each read. Because of their size, SAM files are usually stored and manipulated in the binary format, or BAM file. SAMtools can easily convert between the two:

     samtools view -bS -o 







### References
http://biobits.org/samtools_primer.html#UnderstandingtheSAMFormat

https://samtools.github.io/hts-specs/SAMv1.pdf
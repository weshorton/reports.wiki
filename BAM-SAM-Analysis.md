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

## Sample Usage
Below I will outline how these tools can be used for genomic analysis, in the context of my current TCR-sequencing project. 
### Summary of Project
As part of this project, we produce FASTQ files containing sequences from t-cell beta receptor genes or synthetic templates. We currently align these sequences using a program called [MiXCR](http://mixcr.readthedocs.io/en/latest/), but would like to check the quality of these alignments using a standard alignment tool, BWA MEM. Our sequencing reads are aligned to either the human genome, mouse genome, and artificial "genome" of VDJ sequences, or an artificial "genome" of synthetic template sequences. There are a number of ways in which we need to check the alignments:

 1. Overall alignment quality
  a. How many total reads aligned to each of the genomes?
  b. How many reads aligned with their proper pairs?
  c. What are the alignment qualities in terms of mapping scores?

### Sample data
One of our qc issues is determining how well BWA MEM can properly align our reads. An easy way to do this is to check the alignments of our synthetic templates. We know the exact sequence of the synthetic templates that we spike into our samples prior to PCR and sequencing. With this information we can create a reference genome of the exact sequences we expect to find in our FASTQ files and align to them. We can also align to our VDJ "genome" (insert reason). Not only will this give us information about alignment quality, but we can also determine the mutation rate of our sequences. To follow along, clone this repo or download the alignment file. This file consists of synthetic template sequences in FASTQ format aligned to synthetic template reference sequence.

### Pipeline

#### Pre-processing
1. Sequence files in FASTQ format are already generally large files, but SAM files are even larger. SAM files not only contain more information than just header and sequence, they also can contain multiple alignments for each read. Because of their size, SAM files are usually stored and manipulated in the binary format, or BAM file. SAMtools can easily convert between the two:

     `samtools view -bS -o spikes_spike_1.sam spikes_spike_1.bam`

     + `-b` means output will be in BAM format
     + `-S` means that input is in SAM format
     + `-o` specifies the output file name

2. From now on, if we want to use `awk` or other command line output tools (such as `head` or `more`), we will have to prepend those commands with `samtools view spikes_spike_1.bam | <command>`

3. Many of the samtools and picard tools require the alignment files to be sorted by coordinates:
     ```
     java -jar -Xms36g -Xmx54g $PICARD/SortSam.jar SO=coordinate I=spikes_spike_1.bam O=spikes_spike_1_sortsam.bam CREATE_MD5_FILE=true
     ```

MD5 files are created so that we can check them at any time while we transfer these files. Larger files are more likely to become corrupted during file transfer.

4. In addition to sorting, we also need to index the file, which will create a .bai file:
     ```
     java -jar $PICARD/BuildBamIndex.jar I=spikes_spike_1_sortsam.bam
     ```
All of these pre-processing steps are required to delve into the alignment results more deeply.

#### Analysis

##### Sorting by FLAG values  
1. The second column in an alignment line from a BAM file is the FLAG entry. This is a bitwise value that includes a lot of information about the read used in the alignment and its read pair. See [here] for an explanation of how to read/compose FLAG values and [here](http://broadinstitute.github.io/picard/explain-flags.html) for a handy tool that will tell you exactly what a particular flag value means.  
2. `samtools view` is an easy way to sort by different FLAG values  
 * `-f INT` will output only alignments with all bits in INT present.  
 * `-F INT` will fail to output any alignments with bits present in INT.  
 * INT can either be in decimal or in hex (/^0x[0-9A-F]+/)
3. Filter successfully aligned reads:  
   `samtools view -b -F 4 -o spikes_spike_1_pos_align.bam spikes_spike_1_sortsam.bam`
4. Filter reads with both pairs aligned, regardless of position, orientation, etc.:  
   `samtools view -b -F 12 -o spikes_spike_1_both_align.bam spikes_spike_1_sortsam.bam`
5. flag value of 4 means "read unmapped", flag value of 8 means "mate unmapped", and a value of 12 means "read unmapped or mate unmapped"
6. I filtered using a flag value of 12 because we want reads who mapped with their pairs

##### Collecting Alignment Statistics
1. BAM index stats (picard)
 * `java -jar $PICARD/BamIndexStats.jar I=spikes_spike_1_sortsam.bam > spikes_spike_1.stats.txt`
 * This provides us with the numbers of aligned and unaligned for each "chromosome" in the reference genome.
 * For the VDJ and synthetic template reference "genomes", these stats are not super useful - there are too many "chromosomes" to visually compare.
 * One way to use these data is to compare aligned counts with spike counts generated during our pipeline with count.spikes.R

2. Alignment Summary Metrics (picard)
 * `java -jar $PICARD/CollectAlignmentSummaryMetrics.jar R=$SPIKES I=spikes_spike_1_sortsam.bam O=spikes_spike_1_summarymetrics.txt`
 * `R` refers to the reference genome, in this case the synthetic template reference I constructed
 * There are many metrics recorded in this file:
    * **PF_READS** - number of reads that passed Illumina filter.  
    * **PCT_PF_READS** - PF_READS as a percentage of total reads.  
    * **PF_READS_ALIGNED** - number of PF_READS aligned to reference sequence (including ambiguous alignments).  
    * **PCT_PF_READS_ALIGNED** - above as percentage of PF_READS.  
    * **PF_ALIGNED_BASES** - total number of aligned bases in all PF_READS that are aligned to reference sequence.  
    * **PF_MISMATCH_RATE** - rate of bases mismatching reference for all bases aligned to reference.  
    * **PF_INDEL_RATE** - number of indel events per 100 aligned bases. Number of events (not number of bases) is numerator.  
    * **MEAN_READ_LENGTH** - mean read length of set of reads examined.  
    * **READS_ALIGNED_IN_PAIRS** - number of aligned reads whose mate pair was also aligned to reference.  
    * **PCT_READS_ALIGNED_IN_PAIRS** - above as percent of PF_READS_ALIGNED.  

3. samtools flagstat (samtools)
 * `samtools flagstat spikes_spike_1_sortsam.bam`
 * Summary of metrics:
    * QC-passed reads
    * duplicates
    * Mapped reads
    * Paired reads (in sequencing)
    * Count of read1
    * Count of read2
    * Count properly paired
    * Count read and mate mapped
    * Singletons
    * Mate mapped to different chromosome
    * Mate mapped to different chromosome and mapq >= 5



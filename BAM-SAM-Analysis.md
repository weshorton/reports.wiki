# Analysis of BAM/SAM files

## Introduction

The SAM (Sequence Alignment/Map) file format is a common file format output by standard nucleotide alignment programs. It is a tab-separated file with multiple sections. Of particular interest are:  
 1. The header section, which can contain information about the reference sequences/genome to which the sequencing reads were aligned.  
 2. The alignment section, which contains information about the alignments of sequencing reads to reference sequences. Refer to the [SAM Format Specification](https://samtools.github.io/hts-specs/SAMv1.pdf) page for more details.

SAM files are jam-packed with information about sequence alignments. They can be parsed easily from the command line using awk coupled with pattern-matching. In addition, a number of individuals have designed various tools specifically to parse these files and extract commonly-searched information. A few important tools to be familiar with are:  

### [SAMtools](https://github.com/samtools/samtools)
SAMtools, created as part of the 1000 Genome Project (see [here](http://www.ncbi.nlm.nih.gov/pubmed/19505943)), is designed to quickly and easily process SAM and BAM files utilizing a variety of different commands. I will summarize common commands here. Further information can be found from Ethan Cerami's [BioBits blog](http://biobits.org/samtools_primer.html#UnderstandingtheSAMFormat) post and Dave Tang's [SAMtools Wiki](https://github.com/davetang/learning_bam_file) post. Basic usage comprises a samtools command and any pertinent options:  

     samtools <command> [options]

Common samtools commands are:
 + **view** - Extract/print alignments from SAM or BAM format. Default is to output all alignments, but can also specify subregions and output alignments that overlap the specified regions.
 + **mpileup** - Generate BCF or pileup for BAM files. Records are grouped by read group sample identifiers.
 + **sort** - Sort alignments by left-most alignment coordinate.
 + **index** - Index a *sorted* alignment file. Allows for faster access to sequences and is required for many other tools
 + **idxstats** - Print index stats - ref seq, sequence length, number mapped/unmapped reads
 + **faidx** - Index reference FASTA sequences (required for BWA MEM alignment)
 + **flagstat** - Calculates statistics based on FLAG values
 + **stats** - Collects statistics from BAM files (more info than flagstat)

(Above paraphrased from the online [samtools manual](http://www.htslib.org/doc/samtools.html), which also contains additional information about these tools and other tools not listed here)

### [Picard](http://broadinstitute.github.io/picard/)
Picard is another set of command-line tools, created by the [Broad Institute](https://www.broadinstitute.org/) for manipulating NGS sequence data. It can handle a greater variety of files than SAMtools, but I will limit my discussion to SAM/BAM files. Their github page, linked above, has a wealth of information about tool utilization and output as well as a number of other resources. Basic picard usage comprises a call to the desired jar file and any options. This post assumes installation of picard and an environment variable $PICARD set to the directory containing all .jar files.

     java -jar $PICARD/desired.jar [options]

Common picard tools are:
 + **SortSam.jar** - Sort a SAM/BAM file. Can sort by coordinate or queryname. Sorting with coordinates first sorts by reference sequence name and then by leftmost mapping position.
 + **BuildBamIndex.jar** - Generates *.bai index file. Requires input to be sorted by coordinate
 + **BamIndexStats** - Generates index stats from BAM file. Output identical to `samtools idxstats`
 + **CollectAlignmentSummaryMetrics** - Summary of alignment metrics detailing quality of read alignments

(Above paraphrased from online [Picard tools Documentation](http://broadinstitute.github.io/picard/command-line-overview.html), which contains information about many more tools in this suite.)

### [bedtools](http://bedtools.readthedocs.io/en/latest/)
I'm less-familiar with bedtools and will have to update this section in the future. According to their [documentation](http://bedtools.readthedocs.io/en/latest/), bedtools is a "swiss-army knife" of genomics analysis tasks. It allows "genome arithmetic" to be performed on alignment results: intersect, merge, count, complement, and shuffle genomic intervals from common alignment files. They provide a [tutorial](http://quinlanlab.org/tutorials/bedtools/bedtools.html) to help get started. Command usage follows the samtools format:

     bedtools <command> [options]

Tools I have used so far:
 + **intersect** - Screen for overlaps between two sets of genomic features

(Above paraphrased from online BEDTools Suite [documentation](http://bedtools.readthedocs.io/en/latest/content/bedtools-suite.html))

## Sample Usage
Below I will outline how these tools can be used for genomic analysis, in the context of my current TCR-sequencing project. 

### Summary of Project
As part of this project, we produce FASTQ files containing sequences from t-cell beta receptor genes or synthetic templates. We currently align these sequences using a program called [MiXCR](http://mixcr.readthedocs.io/en/latest/), but would like to check the quality of these alignments using a standard alignment tool, BWA MEM. Our sequencing reads are aligned to either the human genome, mouse genome, and artificial "genome" of VDJ sequences, or an artificial "genome" of synthetic template sequences. There are a number of ways in which we need to check the alignments:

 1. Overall alignment quality
  a. How many total reads aligned to each of the genomes?
  b. How many reads aligned with their proper pairs?
  c. What are the alignment qualities in terms of mapping scores?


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
All of these pre-processing steps are required to delve into the alignment results more deeply. Additionally, when subsets are taken of the data, those new files will need to be indexed in order for certain tools to operate on them.

#### Analysis

##### Subsetting by FLAG values  
1. The second column in an alignment line from a BAM file is the FLAG entry. This is a bitwise value that includes a lot of information about the read used in the alignment and its read pair. See [here](https://ppotato.files.wordpress.com/2010/08/sam_output.pdf) for a summary of common FLAG values, and [here](http://broadinstitute.github.io/picard/explain-flags.html) for a handy tool that will tell you exactly what a particular flag value means.  
2. `samtools view` is an easy way to sort by different FLAG values  
 * `-f INT` will output only alignments with all bits in INT present.  
 * `-F INT` will fail to output any alignments with bits present in INT.  
 * INT can either be in decimal or in hex (/^0x[0-9A-F]+/)
3. Filter successfully aligned reads:  
   `samtools view -b -F 4 -o spikes_spike_1_pos_align.bam spikes_spike_1_sortsam.bam`
4. Filter reads with both pairs aligned, regardless of position, orientation, etc.:  
   `samtools view -b -F 12 -o spikes_spike_1_both_align.bam spikes_spike_1_sortsam.bam`
5. flag value of 4 means "read unmapped", flag value of 8 means "mate unmapped", and a value of 12 means "read unmapped or mate unmapped"
6. I filtered using a flag value of 12 because we want reads who mapped with their pairs. A more stringent flag set could be 99/147 and 83/163. These require both reads to be mapped, in the correct orientation, and within the insert size.

##### Collecting Alignment Statistics
1. BAM index stats (picard)
 * `java -jar $PICARD/BamIndexStats.jar I=spikes_spike_1_sortsam.bam > spikes_spike_1.stats.txt`
 * This provides us with the numbers of aligned and unaligned for each "chromosome" in the reference genome.
 * For the VDJ and synthetic template reference "genomes", these stats are not super useful - there are too many "chromosomes" to visually compare.
 * One way to use these data is to compare aligned counts with spike counts generated during our pipeline with count.spikes.R

2. Alignment Summary Metrics (picard)
 * `java -jar $PICARD/CollectAlignmentSummaryMetrics.jar R=$SPIKES I=spikes_spike_1_sortsam.bam O=spikes_spike_1_summarymetrics.txt`
 * `R` refers to the reference genome, in this case the synthetic template reference I constructed
 * There are many metrics recorded in this file, below are a subset taken from the [Picard Metrics Definitions](http://broadinstitute.github.io/picard/picard-metric-definitions.html) page:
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

4. samtools stats (samtools)
 * `samtools stats spikes_spike_1_sortsam.bam > spikes_spike_1_samstats.txt`
 * In order to extract just the metrics, append `| grep ^SN | cut -f 2-` before writing to output
 * Summary of notable metrics
    * Raw sequences
    * Forward and reverse sequences
    * Mapped reads
    * Reads properly paired according to flags
    * Non-primary alignments
    * Total length of alignment (ignores clipping)
    * Bases mapped (ignores clipping)
    * Bases mapped, cigar (uses clipping)
    * Mismatches
    * Error rate (mismatches / cigar bases mapped)
    * Average and max length
    * read pair orientation counts
 * One application I used from this output is to calculate the average percent of aligned bases out of a read:

    ```shell
    cat spikes_spike_1_samstats.txt \
    awk -F "\t" '{if ($1 == "total length:" || $1 == "bases mapped (cigar):" || $1 == "average length:") print $2}' \
    > spikes_spike_1_pct_aligned_input.txt

    cat spikes_spike_1_pct_aligned_input.txt | \
        awk 'BEGIN{RS="";FS="\n";OFS="\t"} \
        {avg_bases=$2/$1*$3}{pct_bases=$2/$1*100} \
        {print "Total_bases", $1; \
        print "Mapped_bases",$2; \
        print "Avg_length", $3; \
        print "Avg_aligned_bases", avg_bases; \
        print "Avg_aligned_pct", pct_bases}' > \
        spikes_spike_1_pct_aligned_output.txt
    ```

 * There is most likely a much better way to extract this information, but I'm unaware of it.

There is a lot of redundancy in the stats files. I should pick one and stick with it for future analyses.

##### Subset Alignment by region

Another application is to subset all of your alignments based on a region in the reference to which they align. Specifically for this project, we can subset by the mouse TRB genes (V, D, and J) so that we can determine how much of our input was what we wanted it to be, i.e. CDR3 reads that map to TRB genes.

1. The bedtools intersect is the "workhorse" of the bedtools suite. It can compare two or more alignment files and identify regions where features overlap.
2. We can use this to subset TRB alignments from our overall alignments:

    `bedtools intersect -abam DNA160609LC_mouse_56_sortsam.txt -b target_region.bed > intersect.bam`

3. `-abam` specifies that the input file is a bam file
4. `-b target_region.bed` is the file that our input will be compared against
  * In this case, it's all of the TRB genes (V, D, and J)
  * BED files are tab-separated files that can have various columns as long as the first three are:
    * Location (chromosome)
    * Start (base-pair)
    * End (base-pair)

### References
 * Sequence Alignment/Map Format Specification [PDF(http://samtools.github.io/hts-specs/SAMv1.pdf)]  
 * SAMtools [Github](https://github.com/samtools/samtools) and [Man page](http://www.htslib.org/doc/samtools.html)  
 * Li, Heng, et al. "The Sequence Alignment/Map Format and SAMtools." Bioinformatics. Oxford University Press, 15 Aug. 2009. [link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2723002/)  
 * Cerami, Ethan. "SAMtools: Primer / Tutorial." _BioBits_. [link](http://biobits.org/samtools_primer.html)  
 * Dave Tang [GitHub](https://github.com/davetang) and [BAM link](https://github.com/davetang/learning_bam_file)  
 * Picard [home](http://broadinstitute.github.io/picard/), [tool documentation](http://broadinstitute.github.io/picard/command-line-overview.html), [metric specifications](http://broadinstitute.github.io/picard/picard-metric-definitions.html), [Flag decoder tool](http://broadinstitute.github.io/picard/explain-flags.html)  
 * BEDTools [home](http://bedtools.readthedocs.io/en/latest/), [tool suite](http://bedtools.readthedocs.io/en/latest/content/bedtools-suite.html), [tutorial](http://quinlanlab.org/tutorials/bedtools/bedtools.html)  
 * Quinlan AR and Hall IM, 2010. BEDTools: a flexible suite of utilities for comparing genomic features. Bioinformatics. 26, 6, pp. 841–842.  
 * Bolotin, D. A. et al. MiXCR: software for comprehensive adaptive immunity profiling. Nature Methods 12, 380–381 (2015). [docs](http://mixcr.readthedocs.io/en/latest/)  
 * Pico. "SAMtool Bitwise Flag Meaning Explained: How to Understand Samflags without Pains." A Pillow Diary of an Expatriate Scientist. 25 Aug. 2010. [article link](https://ppotato.wordpress.com/2010/08/25/samtool-bitwise-flag-paired-reads/) [pdf link](https://ppotato.files.wordpress.com/2010/08/sam_output.pdf)  

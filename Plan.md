# Project Plan 0.1

# What is the aim of your project? What question(s) do you want to answer with your
research?

The primary aim of this project is to re-analyze the genomic, transcriptomic, and functional datasets of Enterococcus faecium E745 to identify the specific genes and metabolic pathways required for this pathogen to survive and grow in the human bloodstream.

The research intends to answer the following key questions:

Which genes are differentially expressed when E. faecium is grown in human serum compared to a nutrient-rich medium?

Which specific metabolic pathways—such as de novo nucleotide biosynthesis and carbohydrate uptake systems—are functionally essential for the bacterium's fitness in the nutrient-poor environment of the bloodstream?

Do the genes identified as essential for growth in serum also contribute significantly to the overall virulence and pathogenesis of the organism in vivo?

What is the genetic architecture of the E745 strain, particularly the structure of its plasmids and the localization of antibiotic resistance determinants like the vanA cluster?

# What type of analyses will you perform in order to answer these questions? And in
which order? Which softwares will you use? Are there any time bottlenecks? If so,
can you identify any analyses that will require longer times?

### Analyses and Workflow Order
Reads Preprocessing: Trimming and quality checking to ensure data integrity.
Genome Assembly: Creating a draft genome from long and short reads.
Genome Polishing: Correcting errors in the long-read assembly using short reads.
Assembly Evaluation: Checking the completeness and quality of the assembly.
Annotation: Identifying genes and their functions.
Synteny Comparison: Comparing the assembly to closely related genomes.
RNA-seq Mapping: Aligning expression data to the newly assembled genome.
Read Counting: Quantifying gene expression levels.
Differential Expression Analysis: Comparing expression between rich medium and human serum.
Grade 5 Extras: Plasmid identification, SNP calling, and Tn-seq analysis


### Analysis Type | Recommended Software
-- | --
Quality Control | FastQC
Preprocessing | Trimmomatic
DNA Assembly | Flye, Canu, or Spades
Polishing | Pilon
Evaluation | Quast, BUSCO, and MUMmerplot
Annotation | Prokka and eggNOGmapper
Mapping | BWA
Read Counting | HTSeq or featureCounts
Differential Expression | DESeq2 (R library)
SNP Calling | BCFtools

### Time Bottlenecks and Long Analyses
eggNOGmapper: Estimated to take approximately 13 hours (at 2 cores).
HTSeq: Counting paired-end reads can take between 2 to 7 hours.
Genome Assembly (Spades): Requires "A LOT of memory and LONG running times". The manual estimates roughly 2 hours for bacterial genomes, but warns against certain parameters to avoid further delays.Canu 
Assembly: Estimated at 2.5 hours for Paper I data.
SNP Calling (BCFtools): Estimated at 90 minutes.
Trimmomatic: Can take roughly 50 minutes per file.
DESeq2 Installation: The manual warns that installing this R package can "take a while" and should be done in advance


# What is the time frame for your project? Can you define some time checkpoints for
when you should have finished certain analyses? When do you need to have finished
running all the softwares so you can start to analyse the data?

Project Time Frame
Total Duration: The project spans approximately two months, concluding with presentations on May 26, 2026.
Analysis Checkpoints
The following deadlines ensure the project remains on track:
April 10: Project plan submission.
April 15–16: Completion of Genome Assembly.
April 21: Completion of Assembly Evaluation.
April 28: Completion of structural and functional Annotation.
May 11: Completion of RNA mapping.
May 13: Completion of Read counting.
May 19: Completion of Differential Expression (DE) analysis.

Software Completion Deadline
Deadline: You must finish running all software and upload all results (including Grade 5 extra analyses) to GitHub by Friday, May 22, 2026.
Purpose: This allows the teaching staff to check your GitHub Wiki and confirm you are ready for your presentation

# What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)

Types of Data
DNA Sequences: Long-reads (PacBio and Oxford Nanopore) and short-reads (Illumina) used for hybrid genome assembly.
RNA Sequences: Paired-end Illumina reads used to measure gene expression in different growth conditions.
Functional Data: Tn-seq reads used to identify which genes are essential for survival in serum.
Metadata: Structured information (CSV/TSV) regarding sample identifiers, tissue types, and sequencing parameters.
Intermediate/Output Files: Assembled genomic FASTA files, structural annotations (GFF), and heavy alignment files (BAM).

Space Requirements & Management

Home Directory Quota: Your personal home directory on UPPMAX is limited to 32 GB.
Project Storage: Large data, such as raw sequencing reads and BAM alignment files, should be stored in the project's nobackup directory to save home space.
Compression: All FASTQ and SAM files must be kept compressed (.gz) or converted to binary formats (BAM) to stay within storage limits.
Monitoring: You can check your remaining space at any time using the command uquota -u <your_username> .


# How will you organise your data? (see “Project Organization”)

To ensure my project remains manageable and reproducible, I will organize my data following these guidelines from the student manual:
Metadata Management 
Structured Storage: I will use a spreadsheet (Excel or Google Sheets) to record information about how and where data was collected. 
Format Rules: Each sample will have its own row, with variables in columns. 
Data Integrity: I will avoid merging cells and using spaces in names (using "-" or "_" instead). 
Output: I will save the final metadata as a plain text file, such as a .csv or .tsv. 

Directory Hierarchy
Separation: I will keep code and data in distinct directories. 
Numerical Ordering: I will prefix folder and file names with numbers (e.g., 01_preprocessing, 02_assembly) so they appear in chronological order. 
Symbolic Links: To save space, I will keep raw data in the project folder and use symbolic links (ln -s) to access them from my home directory. 

Storage and Version Control
Compression: I will keep large files, like FASTQ and SAM, compressed to stay within the 32 GB quota. 
GitHub: I will use GitHub to store all code and small result files (like final figures or text reports). 
Exclusion: I will never upload large data files to GitHub. 
Example Structure/analyses: Contains subfolders for each step of the pipeline. /code: Contains all bash scripts and R code used. /data: Contains metadata, raw data links, and processed results.
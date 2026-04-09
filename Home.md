# Project Plan

## **Comprehensive Analytical Framework and Strategic Project Plan for the Genomic and Functional Investigation of Enterococcus faecium E745 Fitness Determinants in Human Serum**

## **Clinical and Evolutionary Context of Vancomycin-Resistant Enterococci**

The emergence of *Enterococcus faecium* as a primary nosocomial pathogen represents a paradigm shift in clinical microbiology, moving from a benign commensal of the human gastrointestinal tract to a significant cause of hospital-acquired bloodstream infections.1 The evolutionary trajectory of this organism is marked by the divergence of specific sub-populations, most notably clade A-1, which has become specialized for the hospital environment through the acquisition of multi-drug resistance and virulence factors.1 These strains, including the clinical isolate E745, are characterized by their ability to survive the transition from the nutrient-dense gut to the relatively nutrient-poor and immunologically hostile environment of the human bloodstream.1 To address the underlying biological mechanisms of this survival, a robust multi-omic approach is required, integrating high-resolution genome assembly, transcriptomic profiling (RNA-seq), and functional genomics (Tn-seq).1

*Enterococcus faecium* E745 was isolated during a VRE outbreak in a Dutch hospital in 2000, specifically from a nephrology ward.1 This strain serves as an ideal model for studying fitness determinants due to its well-characterized resistance profile, including resistance to ampicillin and vancomycin.1 The vancomycin resistance is mediated by the ![][image1] gene cluster, which is typically carried on mobile genetic elements such as plasmids.1 The clinical significance of E. faecium is exacerbated by its ability to colonize indwelling devices and translocate into the bloodstream, where it must evade the complement system and adapt its metabolism to thrive in serum.1

The proposed project aims to re-analyze the genomic and functional datasets associated with E. faecium E745 to validate and extend the findings of Zhang et al. (2017). By leveraging state-of-the-art bioinformatics tools within a high-performance computing environment, the study will delineate the metabolic pathways—specifically de novo nucleotide biosynthesis and carbohydrate uptake systems—that are essential for survival in the bloodstream.1

| Strain Characteristic | Parameter | Value/Description |
| :---- | :---- | :---- |
| Isolation Source | Clinical Outbreak | Rectal swab, Dutch hospital (2000) 1 |
| Phylogenetic Lineage | Core Clade | Clade A-1 (Hospital-associated) 1 |
| Chromosome Size | Nucleotides | 2,765,010 nt 1 |
| Extrachromosomal DNA | Plasmids | 6 (sizes 9.3 kbp to 223.7 kbp) 1 |
| Resistance Genotype | Glycopeptide | ![][image1] type (pE745-2) 1 |
| Resistance Genotype | Trimethoprim | ![][image2] (pE745-6) 1 |
| Resistance Genotype | Macrolide | ![][image3] (Chromosomal) 1 |

## **Strategic Research Objectives and Hypotheses**

The fundamental aim of this project is to identify the conditional essentiality of genes required for E. faecium E745 to proliferate in human serum.1 The research is built upon the hypothesis that E. faecium adapts to the nutrient-poor environment of the bloodstream by inducing specific metabolic pathways, particularly those involved in carbohydrate uptake and de novo nucleotide biosynthesis.1

Specific objectives include:

1. Reconstructing a high-quality, polished genome assembly using a hybrid approach combining long-read (PacBio/Nanopore) and short-read (Illumina) data.1  
2. Identifying the differential expression landscape of E745 in human serum compared to rich media (BHI) to pinpoint transcriptional responses to nutritional stress.1  
3. Mapping the functional fitness landscape using Tn-seq to determine which genes, when disrupted, lead to a significant growth defect in serum.1  
4. Characterizing the "mobilome" of E745, including the identification and circularization of six plasmids and the localization of antibiotic resistance determinants.1  
5. Investigating the microevolutionary variations through SNP calling to evaluate genomic stability and potential signatures of selection.1

The integration of these objectives allows for a comprehensive understanding of the pathogen's survival strategy. For example, while RNA-seq identifies which genes the bacterium "chooses" to express, Tn-seq identifies which genes the bacterium "cannot live without" in the serum environment.1 The convergence of these two datasets provides the highest confidence for identifying potential therapeutic targets.

## **High-Performance Computing and Infrastructure Management**

The computational work for this project is conducted on the UPPMAX Pelle cluster, the specialized high-performance computing (HPC) environment for genomic analysis at Uppsala University.1 This environment provides the necessary memory and processing power for demanding tasks such as *de novo* assembly and large-scale RNA-seq mapping.1

Management of the technical stack is governed by the Linux operating system and a hierarchical directory structure. To prevent the 32 GB home directory limit from becoming a bottleneck, large data files—including raw FastQ reads, BAM alignments, and intermediate assembly files—are stored in the project's nobackup folder (/proj/uppmax2026-1-61/).1 Symbolic links are utilized to point to these large files from within the working directory, ensuring that code and metadata remain accessible while physical storage remains within quotas.1

| Software Category | Tool Selection | Primary Purpose |
| :---- | :---- | :---- |
| Quality Control | FastQC | Initial read quality assessment 1 |
| Pre-processing | Trimmomatic | Adapter removal and quality filtering 1 |
| DNA Assembly | Flye / Canu | Long-read *de novo* assembly 1 |
| Assembly Polishing | Pilon | Error correction with short reads 1 |
| Evaluation | QUAST / BUSCO | Contiguity and completeness assessment 1 |
| Annotation | Prokka / eggNOG | Functional feature identification 1 |
| Mapping | BWA / SAMtools | RNA-seq and DNA-seq alignment 1 |
| DE Analysis | DESeq2 (R) | Transcriptomic statistical modeling 1 |
| Variant Calling | BCFtools | SNP and Indel identification 1 |

Computational tasks are submitted to the cluster via SLURM scripts. Interactive sessions using salloc are restricted to two cores per investigator during scheduled laboratory hours to maintain cluster availability, while intensive batch jobs are submitted via sbatch to run asynchronously.1 The project utilizes specific reservation codes (e.g., uppmax2026-1-61\_1 through \_12) to ensure priority access during critical analytical windows.1

## **Data Acquisition and Metadata Governance**

The datasets utilized in this investigation are derived from the NCBI Sequence Read Archive (SRA) and represent a diverse array of sequencing technologies.1 The genomic data includes PacBio RS II SMRT technology and Oxford Nanopore's MinION system, which provide the long reads necessary to resolve repetitive structures and close circular chromosomes.1 Short-read Illumina HiSeq data (100 bp paired-end) serves as the "ground truth" for polishing and variant calling.1

Effective metadata governance is critical for reproducibility. Metadata for the samples—including tissue type, growth phase, and library preparation—is organized in a structured CSV/TSV format where each row represents a unique sample and each column represents a specific variable.1 This structure prevents parsing errors during automated analysis pipelines and facilitates the integration of transcriptomic and functional data.1

| Sample Identifier | Growth Condition | Medium | Sequencing Technology |
| :---- | :---- | :---- | :---- |
| E745\_Genomic\_P | Steady State | BHI | PacBio / Nanopore 1 |
| E745\_Genomic\_I | Steady State | BHI | Illumina HiSeq 1 |
| E745\_RNA\_BHI | Exponential | BHI | Illumina (RNA-seq) 1 |
| E745\_RNA\_Serum | Exponential | Human Serum | Illumina (RNA-seq) 1 |
| E745\_Tn\_Library | Selection | Serum / BHI | Illumina (Tn-seq) 1 |

The RNA-seq libraries were constructed using the ScriptSeq Complete Kit (Bacteria), which includes a specific ribo-depletion step to remove highly abundant rRNA, thereby increasing the sequencing depth for low-abundance transcripts.1 The Tn-seq libraries utilize the ![][image4] restriction enzyme to generate 16-nucleotide genomic fragments adjacent to transposon insertion sites, providing high-resolution mapping of the fitness landscape.1

## **Phase I: Genomic Pre-processing and Quality Assurance**

The initial phase of the project focuses on ensuring the integrity of the raw sequence data. FastQC is employed to generate quality profiles for the Illumina short reads and the RNA-seq data.1 Common "fails" in FastQC, such as per-base sequence content or k-mer overrepresentation, are analyzed to determine if they are biological (e.g., highly repetitive regions) or technical (e.g., adapter dimers).1

Trimmomatic is used to process the short-read data, implementing a logic that follows the order of parameters specified in the command.1 The strategic use of a sliding window (e.g., 4:15) ensures that regions of the read where quality drops below an average of 15 are discarded.1 The LEADING and TRAILING parameters are set to 3 to remove low-quality bases from the ends of the reads, which are common in Illumina sequencing.1 After trimming, a secondary FastQC check is performed to confirm that the issues identified in the raw data have been resolved and to quantify the number of reads discarded.1 A loss of more than 5-10% of reads during trimming may indicate poor library quality and could negatively impact assembly contiguity or transcript quantification.1

## **Phase II: Hybrid Genome Assembly and Polishing**

The reconstruction of the E. faecium E745 genome requires resolving a \~2.77 Mbp chromosome and six plasmids.1 A hybrid assembly approach is prioritized. The primary assembly is performed using Flye or Canu, which utilize long PacBio or Nanopore reads to span repetitive elements such as rRNA operons and insertion sequences.1 Canu, specifically, employs an overlap-layout-consensus (OLC) algorithm and includes a read-correction step that is vital for high-error-rate long reads.1

To reach high consensus accuracy, the long-read scaffolds are "polished" using Pilon.1 Pilon maps high-accuracy Illumina short reads back to the assembly to identify and correct single-nucleotide errors and small indels that are common in PacBio and Nanopore data.1 This step is critical for functional annotation, as uncorrected indels can cause frame-shifts in predicted genes, leading to "fragmented" or incorrectly identified proteins.1

The assembly is evaluated using two primary tools:

1. **QUAST**: This utility provides statistics on assembly contiguity, including the N50 (the length of the shortest contig such that 50% of the assembly is in contigs of that length or longer) and the total number of contigs.1  
2. **BUSCO**: Benchmarking Universal Single-Copy Orthologs (BUSCO) assesses genome completeness by searching for highly conserved genes expected in the taxonomic group (Bacteria/Enterococcaceae).1

| Assembly Metric | Expected Value (E745) | Rationale |
| :---- | :---- | :---- |
| Total Length | \~2.8 \- 2.9 Mbp | Chromosome \+ Plasmids 1 |
| Contig Count | \~7 \- 15 | 1 chromosome \+ 6 plasmids \+ fragments 1 |
| N50 | \>1 Mbp | Indicates a high-quality, long-read assembly 1 |
| BUSCO Score | \>98% | High completeness of conserved genes 1 |

Evidence of plasmid circularity is sought within the assembly logs. Assemblers often identify circular contigs by detecting overlaps at the ends of the sequence; identifying these Tig numbers is essential for characterizing the E745 mobilome.1

## **Phase III: Structural and Functional Annotation**

Annotation serves as the bridge between raw sequence and biological function. Prokka is utilized for the rapid structural annotation of the polished E745 assembly.1 Prokka identifies coding sequences (CDS), ribosomal RNA (rRNA), and transfer RNA (tRNA) by integrating several tools like Prodigal and RNAmmer.1 A common issue in prokaryotic annotation is the identification of "hypothetical proteins," which are predicted CDS with no known function.1 These are tackled through subsequent homology searches against the NCBI database or specialized databases like eggNOG-mapper.1

Functional annotation is refined using eggNOG-mapper, which assigns genes to orthologous groups and KEGG pathways.1 This is particularly important for the study of metabolic adaptations, as it allows the researcher to evaluate the completeness of pathways like de novo purine biosynthesis.1

If a predicted metabolic pathway is incomplete (e.g., missing one enzyme in a multi-step reaction), the project involves targeted BLAST searches of the missing gene's sequence from related Enterococcus species against the E745 assembly.1 This "annotation refinement" step ensures that the biological conclusions regarding nutrient synthesis are based on the most accurate genetic inventory possible.1

## **Phase IV: Comparative Transcriptomics in Serum Conditions**

The transcriptomic response of E. faecium E745 is assessed by comparing growth in rich medium (BHI) to growth in heat-inactivated human serum.1 The use of heat-inactivated serum is a deliberate choice to ensure reproducibility by inactivating the complement system, which otherwise exhibits complex and sometimes unpredictable interactions with Gram-positive bacteria.1

The RNA-seq pipeline involves:

1. **Mapping**: Aligning RNA-seq reads to the polished E745 assembly using BWA-MEM.1 High mapping percentages (typically \>90%) are expected if the assembly is accurate.1  
2. **Counting**: Quantifying the number of reads mapped to each annotated gene using HTSeq-count or featureCounts.1 The distribution of these counts is plotted to ensure that a significant portion of the genome is expressed under the tested conditions.1  
3. **Differential Expression**: Using the DESeq2 package in R to model count data and identify genes with significant changes in expression.1

The statistical power of this analysis is enhanced by using biological replicates (![][image5]) for each condition.1 A normalization step is handled by DESeq2 to account for library size differences and compositional bias.1 Genes are considered differentially expressed (DEGs) if they exhibit a q-value of ![][image6] and a fold-change of ![][image7] or ![][image8].1

Historical data from Zhang et al. (2017) indicate that 27.8% of the E745 genome (860 genes) is differentially expressed in serum.1 A major prophage-like cluster of 58.4 kbp is notably upregulated, as are genes involved in the synthesis of purine and pyrimidine nucleotides.1 This transcriptional shift suggests that the bacterium faces extreme starvation for these precursors in the bloodstream.1

## **Phase V: Functional Genomics and Tn-seq Essentiality Mapping**

Tn-seq provides the functional validation required to separate "expressed" genes from "essential" genes.1 The E. faecium E745 transposon library, containing approximately 15 million reads, is used to identify genes where mutations lead to reduced fitness in serum.1

The essentiality analysis involves calculating the ratio of viable counts for specific mutants compared to the wild-type before and after 24 hours of growth.1 The results are normalized to RPKM (Reads Per Kilobase per Million input reads) to allow for comparisons across libraries.1 Statistical significance is determined using Bayesian frameworks like Cyber-T to calculate q-values.1

| Essential Gene Cluster | Specific Loci | Biological Function |
| :---- | :---- | :---- |
| Purine Biosynthesis | *purD, purH, purA, guaB* | De novo synthesis of adenine and guanine 1 |
| Pyrimidine Biosynthesis | *pyrF, pyrK\_2, pyrE* | De novo synthesis of uracil and cytosine 1 |
| Carbohydrate Metabolism | *manY\_2, manZ\_3, ptsL* | Glucose uptake via PTS systems 1 |
| Regulatory Systems | *algB* | Putative transcriptional regulator 1 |

The identification of ![][image9] and ![][image10] as essential for fitness in serum was further validated in a zebrafish infection model.1 Transposon mutants in these genes showed significantly attenuated virulence, with 88% and 83% survival in zebrafish embryos compared to 53% for the wild-type strain at 92 hours post-infection.1 This intravenous model mimics systemic infection and demonstrates that metabolic adaptations are not only required for growth in vitro but are critical for pathogenesis in vivo.1

## **Advanced Analyses for Grade 5 Achievement**

To satisfy the criteria for a grade of 5, the project incorporates additional analyses that delve deeper into the genomic architecture and clinical potential of the E745 strain.1

### **Plasmid Characterization and Resistance Localization**

The researcher will identify and characterize the six predicted plasmids using BLAST searches against the Enterococcus database.1 A critical task is to prove if fragmented contigs in the assembly actually belong to the same plasmid.1 For example, if Tig numbers 12 and 15 show overlapping terminal sequences and consistent read coverage, they may be joined into a single circular representation.1 The ![][image1] cluster, responsible for vancomycin resistance, is confirmed to reside on pE745-2 (32.4 kbp), while the trimethoprim resistance gene ![][image2] is on pE745-6.1

### **Microevolutionary Variation via SNP Calling**

SNP calling is performed using BCFtools to identify variations between the experimental reads and the reference assembly.1 The project includes an analysis of the VCF (Variant Call Format) file structure, which contains information on chromosome location, reference/alternate alleles, and quality scores.1 The transition/transversion (Ts/Tv) ratio is calculated; a ratio deviating significantly from the expected values in bacteria could indicate sequencing bias or regions of high selective pressure.1 The SNP distribution across the genome is mapped to identify "hotspots" of variation, which may correlate with surface proteins or pathogenicity islands.1

### **Resistome and Virulence Potential**

ResFinder is employed to predict the full resistome of E745.1 Beyond vancomycin, the strain is analyzed for mutations in ![][image11] and ![][image12] that confer resistance to fluoroquinolones like ciprofloxacin.1 The importance of evaluating resistance potential is paramount for clinical management, as Enterococci frequently acquire new resistance genes through horizontal gene transfer within the hospital environment.1

## **Strategic Project Timeline and Deliverables**

The project is governed by a strict schedule to ensure all analyses—from pre-processing to biological interpretation—are completed by the final deadline of May 22, 2026\.1

| Milestone Date | Task Description | Deliverable |
| :---- | :---- | :---- |
| April 10 | Project Plan | Comprehensive Research Design 1 |
| April 15-16 | Genome Assembly | Flye/Canu raw scaffolds 1 |
| April 21 | Assembly Polishing | Pilon-corrected consensus 1 |
| April 28 | Annotation | Prokka GFF3/GBK outputs 1 |
| May 11 | RNA-seq Mapping | Sorted BAM and coverage tracks 1 |
| May 13 | Count Extraction | HTSeq gene-level count tables 1 |
| May 19 | DE Analysis | DESeq2 results and volcano plots 1 |
| May 22 | Final Repository | GitHub Wiki and Presentation Slides 1 |

The GitHub repository acts as the primary record of research. It must include all used code (bash scripts, R code), the project plan, explanations of each analysis phase, and the ultimate biological conclusions.1 A "daily log" is highly recommended to track the iterative troubleshooting steps that are a standard part of bioinformatics research.1

## **Resource Management and Technological Bottlenecks**

Bioinformatic workflows are prone to significant time and resource bottlenecks. Genome assembly using SPAdes, for instance, is notorious for high memory consumption and long running times; as a mitigation strategy, the researcher will limit k-mer sizes and avoid the "careful" option in time-sensitive scenarios.1

| Analysis | Estimated Time | Core Allocation |
| :---- | :---- | :---- |
| Trimmomatic | \~50 min / file | 1 core 1 |
| DNA Assembly (Flye) | \~2 h | 1-4 cores 1 |
| Pilon Polishing | \~12 h | 2 cores 1 |
| RNA Mapping | \~30 min | 1 core 1 |
| Count features | \~2-7 h | 1 core 1 |

Storage space on UPPMAX is finite. The project limits home directory usage to 32 GB, necessitating the compression of large FASTQ and SAM files.1 Files are uncompressed "on the fly" using zcat or similar commands to serve as standard input to analytical tools, thereby preserving disk space without compromising workflow efficiency.1

## **Conclusion: Synthesis of Pathogenic Mechanisms in E. faecium**

The investigation of E. faecium E745 through this multi-omic framework provides definitive insights into the metabolic requirements for bloodstream infection. The integration of genomic assembly, RNA-seq, and Tn-seq allows for a nuanced understanding of how this multi-drug resistant pathogen adapts its physiology to survive nutritional stress and immune pressure.1 The consistent identification of purine and pyrimidine biosynthesis, alongside glucose-specific PTS systems, as essential fitness determinants highlights these pathways as primary vulnerabilities in the organism's clinical success.1

The successful execution of this project plan will not only validate the previous findings by Zhang et al. (2017) but will also provide high-resolution data on plasmid stability, resistome potential, and microevolutionary variations.1 These findings contribute to the broader goal of developing novel anti-infective strategies—such as compounds targeting guanine riboswitches—to combat the rise of vancomycin-resistant enterococci in global healthcare settings.1

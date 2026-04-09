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

#### **Works cited**

1. Paper1 (2).pdf

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAC4AAAAZCAYAAABOxhwiAAACgElEQVR4Xu2WS6hOURTH/7gkuTJwDXSJ5FHEgCh1Ux4DJKYM5BFlJgkJI6IQJWHAgEKIlPII3TxSKBGZYCbkkfIsz///W2t/Z32777sTk3tv51e/7tl77bPP3vusde4HlJR0G8bRHXlnV+A2/ZJ3dgX+uv3yQGdmF30IW/jULNZpGUMf0Uuwhc+vDRsj6Vn6lK73vgX0LZ2VBgWWwE7iDj1B14VYf3qKvqb7aU+6BraAx/RMMbRDLtPZ9Dhs4Stqw0Bv2AJG0e30B+zhm2E37C6GVthGX9GJ3l5JnxfhysaX0rWw++/RVbSX+6E6sjELYQcp9sLm2VSEjUWwBYub9B3sAdrQM7rRY0K71iS6JzGEHgvt+7B7t8LGbggxETdZj770CR3m7XSA+6ojnNF0EB1K/9DDIaY0mOHX2swbWPpElHvL/VppkYroOv0Euy/RAntGR2jDF+k8Oocegi38ZBwU0SvWgJjTd2kfv54Ji58uwhWUSqqRiO75BltARLWhORoxnL6AHViyHXaPDqIu7fQrbfL2NHqwGgV2wiZYHfrEA//bHPraYGNj0QoV6GfYM5ROOedh+R3ROjSXPhx10U5VSImjdHJoL4NNEPsG099+rfpIi98CGzvJ22Ig/Qk7xSN0eoiJufRK1ieUyprrfR5I7KEvYXkqUsEmVAOaYLG39eW54X2a/Jz3i2v0I4q5RDo51YP+jSeUVspnfW3ytynSwuWALFZBeXqLXoWddkqZiOpAxalv6wU6BfZ69c0dG8apiA+EtlCR6osjR3jfBNjvENWDPsO/UJtePeh3j+uvxjTMdb3+ujtz9JthPGzSRJ6vrVk7khZdUlJSUvL//APXNYi/O4ycwAAAAABJRU5ErkJggg==>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAC4AAAAZCAYAAABOxhwiAAACuUlEQVR4Xu2XS6hNURzGP2+S8sirSBJCeQ0x8SxRDKQokeQxMUDKQF0TkSQTIhMGXiUU8opkhhCRPDLyfsSEvH3f/a99zjp/a+9zt6g7OL/61b7rv/Y+66z1rbXPBRo0+Ce0p31pP19wqM9M2tEX/pJ2dDidS7tE7RrHwOjvJEfpr+B+V/M8oqfpZV8oiSZqFX1B39BT9CpdTfvTB3R8pXcBy2EDX+YLEePoPPqePqdtasstZjpsAp7AVi+jE71A39KPsNWoyy3YYIq46RtKMhY2IA26p6tl9KI/6FpfSNED1vmgL0Qo0199YwkUjcewVVWei3iGgphMpGfoPboJ9kDFxTOBXqd3YX1uwDIeM4deC46BxUl7QJnNWAy7X9ltG7WnaEJOn0X0C50Py2m2MYfFnQLa6UPoBlgfXWvzxHXlsissm5/oATqA3o/63YbdvzFqK4U2mGKxJ2p7iPr53gn7YM9Suh72Bb7DVkSzNZl+C30UM13r/qmhrTSXYA8YGbXVy7e4Qj/4RjIKtqE0UD13TVTLzuURofaTdquWK0yiO+gWupVuozPiDr1hD3gVN4a2VL4zFCedBsptHk2w5+jk8Cg2qmlzp7I7mi6B9VHUFEu9lCpMCcUjcWNoU741Q9r9HuVafbb7QoS+1DukBya0WnqGZj8P1f3Gb2YwrLjOtWf51jLVLFFAp4TuW+gLAb04PtPjvhCxC+nPjims6yzdG64VAW26s7QD7NhLzfhmVFclhTKqul7XeSjbT2EbWBPhUVT1DB0eSabRl/QwPUkXwJbxGPJn9Dx9jfxX/ErYHlCkiuhDD8EGqLfnbtgk3gnXF5EftWb0G0CnSrbrdSp0r5b/QNnd5xsjOsM2fksZRGfTFbB9V+beumjpNNihsBmaVVtuvZyAnd3nkJ/tVov+aWjQoMF/5jczQJSGKmr8qgAAAABJRU5ErkJggg==>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACwAAAAWCAYAAAC7ZX7KAAACUklEQVR4Xu2WS0hVURSGV1aWRZFQSGhNahAOCpMizGrqg5AQgqJGDZRmpuAgIhCEHpAU0bSooEEEGoGCUIMGljrpCQUOQkcahRqhFdT/u9bWdbZHxYnc4Hzwce9ee+1z9vtekYyMjJVgG6yGzXFFrrEFXoGTcBDeTlbnFifgE7gmrshFjsEpuCmu8BTAVVE5bXSb40AKbLcxDqbAZ/l3knw4Av9G8QRnYR/8Bo/CvfApHIbXLec4fAWfw7ewzuKeItgJ38OXcMBigRvwNdwNr8JuK+9zOY2ineU7UuEoe0VnhSNjJ59Z3TnRxo9hm+joCffWR/seyIP98I6LvYA37fsheEv0edPwNKyCP2C75RAOljktLpagAV6A6+EvOAQLre6kaOOHVg7cs7hf9jKLnbJyCfwCa6z8CO63nGsW43u/wkorc0L+WA73cSq7RK8PJsQj44MZK3Ux8hl+imKhM79hj+jS+v1Zbp/MYW6AKxPge1hPlzwrl0UTD7gYl3jUlQn3H/PCUgfYubtWF+xIZCjfJdlJT3g2Z3mhnFl4mCbgaivzSmFD7l/PJdGHVojmcvvwk7PGThfDM6JLzbyd2myGdbDLlWN4jsZkfrt5cO/8lLnDRvhTyIbnXYy8ET2c7Bw7xgE8EM096PJaJTkB5AhscuU0eJPwWYv+DB8WTeIhCPDaYWyPi3EGeMLvw7WiV9JW+EH0iuLBJRtEr7W4cxdFD+dicO++g+NRnBM0Owi+iH8wPNwSXMI0tkv6odghWrcQHNxyqBdd4VrRScjI+O/5B2O0dgud7y0yAAAAAElFTkSuQmCC>

[image4]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADkAAAAZCAYAAACLtIazAAAC9klEQVR4Xu2WWahOURiGX3NmMk+JMiVDhqIMJy7cmGVOEolyYUwiKTdSSjIls0SGZEyhDJGIMiYpcWPIWKbI8L6+tZy117+3c9z8udhPPf17f9/aa695/0BOTs7/zh36lr6jK6NcTE16j76nr+miZLpoNIK9/wV95tR137BQTBf6kx6NExGr6SM6nFaMcsWmAqzN6qA6XWZ7NtO79EOccFSiR2gvWMX/C2rLlDiYhZbgCdhDjaOcWECH0tkoXic1U3/Dz2SLOJFGE3qLroc91CeZRmu6w10fQHon29GTsKUzldaiG1xMy1srQfUcpxfodTrj95OFrILlr9JLKGyPpxt9GAezGEfXwWZLHZiYTGMvbQobOW1uHTox6nwbegi25C/SAS7Xle6hB2krF1vmytV1957e9Cyt4e4HwlZZGnPpljiYxSY6mo6BdXJpkBtPZ7rrzrC8lnVIW3rKXZ+n32j/P1mgGWzE6wWxWbC6SoJYc/qSNghik5F9GCo+KQ5mcR9WcQ/Yi7e6eH3Y6Pu9McflF7p7j/ZwR1qNfkbhIGgv+4Hy7KQ/aMMgppNb9Y+l8+k+eoa2DMp4dJLqs6eBKRONsvajUKf0knPufiOs8Z7DsHzPIBai5al8/O1cQzsE92qg9u61ICa0LPX8NDqEtk+mE/gJKReabu1Hj/4QPKaD6PIgrtl85fI6RNJQeb1Y+yrkRnQ/GFZOZ4Co4361VNP2exrz8A+d3A7bi56bsD2lJVc1iHeHVarTMQutgHgQtA+/B/dC32TVpUNIM+z3nAbjqS8UoAGPOYZydFINKYE1alQQ1+movdIviAk/S0uiuKcK/YTCQ2IYChtzhT5w17tRevjotAzLVqfb6K4gJjRwmvG43gSdYP/71Cj5ld52uRV0rbsW+2EV+rJfYAMToxnRjE2I4ovpmyg2nT6BzbyWnacybOuoY6fpZToyyI+AbZmPKG3Pc9iBVzTSTkGtGB1oMfo+6k9IGvqu1o6DOTk5OTk5ReAXpWWpN3b/N4QAAAAASUVORK5CYII=>

[image5]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAC8AAAAZCAYAAAChBHccAAABuUlEQVR4Xu2USyiEURTHj0eexYIFsvLYSImtx0YeRXllRZliMStFShYsLGSJDUs7G4oNGzKl7FiIEvJYyEYeEVb4H+fMzJ2vGTOzYL7F/dWvmXvumbn3++45l8hisbiNNDgDe2GxY87VNMM92A7X4QccDMlwKfzG3+CXjpPgq47r/ElupgUO6fcKko3fwZRABmiDF/AUVsEyuA0PoNfISxTJcAF+whFzIhP6YD68h2dwU+fG4DvM0/FvTMbhKEkZxEI6Sd0/kPRACAMkf8ZJ3BDXJA/CeEiOio8vGj0R7Fa7YCfsgE36m1hIhX0kD7ACC8xJrqVc2ECyUfNYFjVWZMQSRTa8hc+w0jFHUyQbrdExH+sNPApkJJ5Vkj2uOSd24RNJczC1JIkTOs7Sz0jMxuE0BdeJBK9/QsH1mSWSPR0asZ9658bcMGJzJIklsBxuGXPhaI1DLtFozJOsf2XEfBrjmydAvQaHjdgOvCQpn2UK0+l/TCPJBcJNz/CN9whfYLU/ifGSNAK/ZT/9JNfTPhw34v8J34Tcd9yPx/CcpJxCyKDg9WiSAwudwX+GS9oDSx1xi8VisUTnG29+XgphwzkWAAAAAElFTkSuQmCC>

[image6]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEEAAAAXCAYAAABUICKvAAACzklEQVR4Xu2WR4gVQRCGy5zwZsKAqCcDBgQxXDyI4SZeBLM3ETEfDODNdDVhFlEQA4iuYgJBERMmTCCoIHgwrKggKCLq/1M1Q0/Ne2/ePMOpP/jZrb97t6ure7pbJBKJRP4fA6HV0EFolWsrYiF0ANoADXZtCa2hGdAWaLJr83SE1nrzX8Ok3okOPALaKtUn4+kH7YNGQiuh99DMTA+RDlATdAWaDj2DdmR6iPQUXYTL0DfoV7a5PJ2hFdAdaIhr88wTHXC08+lxYrXoD/10HncU/5bjkxbQS+h82kN5K1qYSuySPyhCD2gT9AhaIrqtijglOuAA59Nb4zzPMskn28W8ixZzZzE+lPZQHkNfoDbOJw0VgRPYCd0XXdlK/7gat0QHZAFD6O11nmez5JNl4ek9t3iKxcwv5Lb5vZ1PShfhCHQDmga1dG31wK3KAbs6n95J53n2Sz7ZduZ9tHiOxdvTHgpzpj/M+aTuIoyDzkATfENJmkUH5DYOoXfJeZ4Tkk+2rXnfLV5k8ba0h3LdfM7DU1gEnqJXoXPQKNfWCNy2HLCb8+kdc56Hn4tPtr15vG3ILIv9bXDT/EHOJ4VF4HXDA4sHy9+4S5Nt2cv5lRL3bJR8sryZ6D21eJLFe9Ieyl3zffFJYRESWIzFooeTP9TKwMcRB/TvAnq8YWoxX/LJ9jEvOU/4jmB8PO2hvIA+SOVzrO4iJMwVrSpXjQOWZarogDzFQ+j1DeJO0ALJnuY8R34EMRkr+rc8EBMeiN5CCa2gr6IHayVKF4HwQcLJXIMOS/EDKYTf8EPJrhSvWO6QkPWiifFFF7JbdFcm8PXIT5WfRQKfyyzWUItnQ5+h4WmPLEdFx2KxGmI8dFb0ETQm21QVru4r6AK0FLon+QQmQq+h5c5nwThp+qehJ1D3TA9lHfRG9KrkT+6YEC4cPw+KBfpkv3NhI5FIJBKpwW+wwqo0MB3NAwAAAABJRU5ErkJggg==>

[image7]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAB4AAAAXCAYAAAAcP/9qAAABMklEQVR4Xu3UPSiFURjA8cdHiigsynAzkCQxyMJswGI2iGRSVolFlGK3UhYDBqtSN8lNKB8lOxabRQh/96Gec1zdc64sev/1G855Tvftdt57RZKSflcrFjCPDm/2Z43gEKM4xyvmnBPUIHpoGjXuqKCG8YZrs7f5ubdt9rKVYQwnSHmz2LrxhIzZmxR98IHZcyoW/fZrondUaLUoMesV0QfPmr2c9WIXO+jxZrFV4hbPaPZmP9Ylei9p9Hmz0BZFX65xfxBSC9ZxijZvlq9H0RcuunJM4ALLovcXWicG/M18VWMGl6IvRexPrRFXZv3xeVtm/a16LOFM9JtWuOOg6rAv7rX0Y9WsnZpwhCGUerPQqnCMB9zgDvd4wZQ5l60dG9hDkTeL7evPIpdBcy4p6R/1DqGuORuikplCAAAAAElFTkSuQmCC>

[image8]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAC0AAAAXCAYAAACf+8ZRAAACA0lEQVR4Xu2VzytlYRjHH0JY+DUlv7ulEDbjx5I0RUlI7ExJQlbIYmbIYvZjYyYWFjJJipVpiIWNRPIjjR8ppShJlL8A36fn3tt7nnvuvefcmt351KfueZ73nvc573ve5xB5eHi4oRyOwwX4BWZa02GZgIPwA6yDo7DfMuI/0Qwf4TdYBWfhg2VEeK7gm+ElLLOMcEgG/AoPYbHKaXpJJqtV8RFYoWJ2cJEFOuiGPPgDnsIhmGxN27JGUrRPxbtJtjoa5xRj0SVwDh7BzzDBmo7IAUnR2SreAX+pmB1cNM8/Q/KQvMtR+Qh3YRuMUzkn3JAUzQfJhO+3pGJ2/PPbQLJrfBb4UNvCJ3UdbumES55Jis5S8VaSIqIxDSv9v5PgE7yA8cERIB/uwL+wxkzEyDXZr3Q7SftzyzbJ/RrNYApJbzwjaVHpZjIG9kkmyVXxLjilYpo02ELWA79Ccr9hIxYklaQtcfH6ELnhN8kkurf2kXw0IsH9nP87acT++GM9RiyERHgCf8IilXMCdwmepEnFv8Mc49oHB0h2OgB3rHv4yYhxu32FpUbMFn7pO+EenKfQVYsEby2f/mUjxgeK33UTvjc/HH/qA9STvF6BB+FrHsML6Ao+AJtwFVarXDgK4S3cIOm1vFqLlhFS7B1J1zIZg8ckq/5C0k2cfNQ8PDw8IvAOoIRdm3y46a4AAAAASUVORK5CYII=>

[image9]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEoAAAAZCAYAAACWyrgoAAADh0lEQVR4Xu2XaYiOURTHj32JyFrWRLImW0iJJPsXfDIhilCWErJTCmWJsiTLlOIDSUL2XSgiS7Ima5ayLyXL/z/n3mfOc+ed13jnnQ+T51f/puec8zz3vnc554xIQkJCQkIm7IXeQM+gJ+7va6ieDQJvoeei/hdQ67i7SDSBpkOroCmBr1RQDboI/YZ2QeXi7jzOQrehQVD1wFcURkBXoVnQfNFNmRiLKCXUhL6LLla/wNcFqh/Y/oVRot+9Ethpyw1spQJeQ05+u7E1he6Y50zoC/2Crgd2jnUysOUxFLoE3RPdpd3QYfe80MV0hU64OB73wc5uaQhtg25CF6CR0Biou/MPEP3mfdHvMTdwrKOik53t4kKGiU7+A1QFqgFdg/rYoAzhHCoFNo5VYC5VRReAE2BCfAi1dL6xoi9tgjaKXgOyE3oAlXHPpBH0FFon+k0Ozh/P95kgK4sucB3opeg4xyQ+Fne3hXu28FvvRL/F68L5cgNKAubFH1Dz0MEJzoEqQF9FK4dniOjkeLpsIl3r7A3cM5PoDeguVNEHiVYRxnUS/YEzofLQZ9Fx/PvEj1XYAmwR9TNfLY67sspyaEJoJG1Fd7mH6ETmGd8iZ+tmbOSyaKn2J2qSaBxLrOW06EkoC7URPZG8huE4ZKmzdwzsnhxR//HQkUUGim5EWuaKTqSnsZ2CPoqeAg+rzE9oh7GdEX23g7HxunyD9hsb4ekNxyHMObyS9jpbVkv+NS4JOkOvRPN1WphQv0j+1WFO4eoeiiKUqaIT9smcuY25hY2f/ZG9ReNmGBs5IvFxCJtExq4xthD2OoxpFzqyAPMRK6jfPB6G3MhrYH5i3uCP8LCicGLMK5ZzoteJ77DJI48l/i5ZJvo+q5uveqnGIays/orXDnyklugpZqde2InLFC7Keai9sQ2HNpjnCJ+f2J16ljhbmDNYoveJ5h1eObIZehRFaBvgm0RWwPXOnmocsgd6L1owVgQ+Mk70vYOho5iwwvGkMr2wI/f/KrHqTTNxEeOhT1ArY2N/c0sK7iCrAu3sp9jfEPYizDHMaQdEF7mX6KLyO1tdXKpxCPMCF4oLz0rpWSl6elmNKeY8xk02McWBxYcbkEr9TVwEE2/dwMbVZp5KBY+r76kszST+LwW/y/7KPofjeHjyGofGDBkNLfiLeOr/e9i38d+TdPKNbkJCQkJCQkKMP/Kd1E2B7hbtAAAAAElFTkSuQmCC>

[image10]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEEAAAAZCAYAAABuKkPfAAADXUlEQVR4Xu2XWahNURjHP/NUhhAP4paZEhkz5IE8eEN4EC9ceRHCg5BCMkQeZEiRoZQXY8iYDCVKeDBEN/M8zzL9/+dba/vOOvvee8695+jE/tevzvqvtfdaa69vfWsdkUSJEiUqDvUATx2PHfx9A9RybbaCJ+A+eADugrquLhf1BwvACtAwqCsKzQG/wBHJHGBP8EP0YwwA9dKrs9JKcBRMB6vBI9A3rUURiKvMj9A98A+AFoGXq7aIvpsfwuuD8yYYr1zVCI0CqL3ogBjyXoyGHaCm8aqqxaLvX2O8Y86bZ7yURoAT4BroDfaBm2AzaGraTQOnwFnQ0fgzRV9aR3QCt0U7bgnWgfNgb9T6jyaLDmiXK3cSHcPcqEX11SEol4n2yXlG4sCPg/rgCngJGolGAifML0cxuXBvNgBfwSrnNxfdt5tE991EMEO0Iya6gc7nM6F2irabCsaI7leW99tGeRbffys0x4MlouH3Blw2dWvBN9AYnAFtwTDRFzHbUmNdmZPnKjJ5+TBkHXUIPHS/reix3R6wEXQR/aCkEOLCvhVNuGlix61AL9EBLTV1B53H0BnkPIY3PR9mG1y5BAxx3knwXjTKKB55/rdXZ9HnPoFJxudWpF8ILRedZ7maJdo5V9qLmZur4o8uTuYZuBi10NxRZso8xzkxrn5FYn5hf8zgVsOdz+2ZT7G/O6EZiivAfcs9TzFCOBiuqhfzAr1FxgsnMth5lSW33aLtbBR4XRdNmvnSKHAJtDZl5qE0MR+8BueMtwx8EQ1bL56tHPhI44UTme+8PsYLxb35XLQd80woJtKroVlFcYsyuTcx3now2pRT4p7ngBj+DH3eqD6LHn1W/cBPMMWVeXzyuTZRC72dMcH6q2+cODA+x6twnHhUsn6cVO++wAsYF5cfnFfue6KnH+fQzbRLyV9dt4MLonueYR0n3r44eLblVZc5wYoZn8dlnPhRX4nmDMJI4w2O7/IqBR9FszjbcBLhdTpb+SQb8l1i/oMwiXFATEbNQO306kjeZ94oET1quG2sbFQUQu3AwizI6X8Gjy4eZ6fDikBDwTsw23iHJf1G+TfE/niCVUZF2zFD3CMvRMMu4yZl1FX0RrlNNNFwK9D778SsXiIx+ylRokSJ/hX9BsAAz+7X8/zkAAAAAElFTkSuQmCC>

[image11]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACsAAAAZCAYAAACo79dmAAACfklEQVR4Xu2UW4hOURTHl2uk0JhhkvQ9DKV5oMgoopkpNeOBkkuJYjwwNdKQWyIJRdO8zKRJjUsRHkUU8cDb1MglEykpefA4ueb6/7fW/mad/Z1v5kFN5+H86tf3rbX3PmeffdZZIjk5maY1TmSVafBJnMwqnfBNnMwiD+Fq+BdOisYyxSZ43f5zs3PdWCq74WN4A9bDPW5sF3wkWk/zXH4vPGz/j8KX8DacCfeLXo8nNhxT4ACcYzE3u2RoOMkEeEt0AWkXXfDU4jp4EU6GP+A5y8+Av2EPXAgv2C/XfoFtcAX8ZPPLcQYedDHXr3FxgpOSfBqeHOMui3k6fC2NlucJkg0Wb4WX4TLYYLlum3NAdOPl4L2eiR5YgOu3u7hINfwF+11um+iCjRYvt19unvkai89bzAdZCcfAY5bjxgN8I+W4CztET7IJNouuP+QnBbghDp5wOb5y5ma53DjR19nncq/hOxeTB3AQjo/yaayDz+G1SN6bLawEJjm41uXew1cuJqxbzjvucox7XTwRfoV3XK4cPG3eoxDlCa/LTZewQ3Sw1uJFFoeaC2yxPF9TgDFLJsByYY5dYCROSfLBPbxGagepgD9hi8UfRSevL85QlsI/cKfF00XnhXZDjlhuscvFTBVtd/xOeDBp8BpvRUuvhM2i9fdCtJdyU2xLMWfhB3gF3hNd47kq2v7GRvkA+zjLhLIF8pD4YQbmi9Y7x7/DbzLUkVLhZkJ/9YQPhrVWED2V08VRpVKG//L/i9lwnyRPka+AfdezSvSJOTfAlsNSGDXYeD/DS/AmvC96OjELRBs3Gz/nsASYG3VYX/xIquKBCDb8gmh7ysnJGYF/uqmMCpjGWTQAAAAASUVORK5CYII=>

[image12]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACwAAAAZCAYAAABKM8wfAAACk0lEQVR4Xu2WS6hNURzGP+RNdPNIGHi7EoWQgTIxIgMDeY5kICY3SkpdCpkZKAaeA/JIoTwSuYVSUiSJMqBQHiF5ROL7+tY6Z51ln5Nb6tzB/tWvzvqvddZej/9aewMlJV2ewXQeXZHFZ2flpjORnqE/6QN6iJ6nU+g6eqPatLn0ofvpD3qUDknq5tK39DfdkcSbxmF4MFvzioSd9Ds8sYZ0ywP/mTXwYO+i8bOW0448uJBepw/pDDqHPqUH6KCknehH2+kjehNeAXUamUAv0md0NZ1Gz9FbdHto0wPuXwNeFWL10GFblAZ60WvwkmvA7+lxeNYa0OVqU/SE2+oAjAixI3D7yEk6Fh6k8vI+HUZPh7JYAg/2M/z8TrEMTuju9BO9B6+A2Afnz4BQPhbK40NZLKXrw28NNE5Qk1XbkfBiqO8roa4dHrDadJrJdDicCvlp1AMUmw5fL/p9NqkXu0Od0Eq20t70G70UG5G+yW/tgvram8SK0ERH58FIG9zJgiT2Gr4XNQBNRPUbknpxOyuL+XDbTXlF4ARcvy2vyNDtkT+vwgXUXh9T4U6vhvKdUFY80h/VvByYxDUQtZ2ZxFLi4ujl0IgXqO23gnL2I2pzag/9imq+Kn9VTq+gxfCDleO6BSI6mB/gc1GEUkcTfQlPuggdcJ2PQmbBD9aMYq4pBzdWWgAr4TajQnkcfR5iur62hLge9AXesUashf+r2yNfxTEoTrUKm+E/axW19ToU+gBJUaoo/oSeogfhw/gYPlxxpfRN8At/f7wUoZfHK/oGzutd8ES1QzoHddFVFPO3hU6qra5hKLy6kaJtj7vwL+hFpMFpxfUSiTdOXbSFusA7sniXRW+2d/Ah0XaXlJSUVPkDYsOL7dlUtM4AAAAASUVORK5CYII=>

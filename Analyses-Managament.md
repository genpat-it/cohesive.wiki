COHESIVE offers a wide range of analyses that can be performed on data, organized into three primary categories: **Single Sample**, **Multi Sample**, and **Pipeline** analyses. Each type serves a different purpose, depending on the nature and complexity of the data being processed.

# Types of Analyses

## 1. **Single Sample Analyses**
Single Sample analyses are designed to process individual datasets. These analyses handle the data of a single sample at a time and can be used for workflows such as data trimming, filtering, or generating summary statistics. They are ideal for simpler tasks where the analysis focuses on a single unit of data.

**Use Case Example**: Analyzing a single bacterial genome to identify mutations or assess quality control.

## 2. **Multi Sample Analyses**
Multi Sample analyses are used when you need to process and compare multiple datasets simultaneously. This type of analysis allows for cross-sample comparisons, such as clustering, comparative genomics, or phylogenetic tree generation. Multi Sample analyses help in drawing conclusions from larger datasets where relationships between different samples are critical.

**Use Case Example**: Comparing genomes from multiple strains of bacteria to understand their evolutionary relationships.

## 3. **Pipeline Analyses**
Pipeline analyses represent a more complex, integrated workflow that combines multiple stages of analysis into a single streamlined process. Pipelines automate data processing through various steps such as data preprocessing, assembly, annotation, and visualization. Pipelines are often used for more in-depth and comprehensive analyses.

**Use Case Example**: Running a complete pipeline that takes raw sequencing reads, processes them through trimming, assembly, annotation, and outputs final genomic insights.

# Understanding the Naming Convention in COHESIVE

Each analysis is categorized and assigned a specific execution level, summarized by a short code used as a prefix in the analysis name. Below is a summary of the most common prefixes:

- **1PP**: Pre-processing analyses
- **2AS**: Assembly tools
- **2MG**: Metagenomic analyses
- **3TX**: Taxonomic classification (Taxa)
- **4TY**: In silico typing
- **4AN**: Genome annotation

## **1PP** - Preprocessing
Analyses starting with `1PP` are focused on data **Preprocessing**. This typically includes steps like trimming, filtering, and preparing raw data for further analysis. Preprocessing is an essential first step to clean and organize data before more advanced analyses can take place.

**Example**:  
- `1PP_downsampling`: Downsampling large datasets to reduce complexity.
- `1PP_trimming`: Trimming low-quality bases from sequencing reads.

## **2AS** - Assembly
Analyses starting with `2AS` are related to **Assembly**, which involves piecing together sequences to form a more complete genome or dataset. This step is crucial for tasks such as genome assembly and reconstructing DNA sequences from raw reads.

**Example**:  
- `2AS_denovo`: De novo genome assembly, which builds genomes without reference data.
- `2AS_mapping`: Assembling sequences by mapping them to a reference genome.

## **3TX** - Taxonomy
The prefix `3TX` represents analyses focused on **Taxonomy**. These analyses aim to classify data into specific taxonomic groups, helping users identify and categorize species within a dataset.

**Example**:  
- `3TX_class`: Taxonomic classification of the dataset.
- `3TX_species`: Determining the species from genomic data.

## **4TY** - Typing
Analyses with the prefix `4TY` are related to **Typing**, typically involving the identification of specific strains or subtypes within a dataset. Typing is often used to distinguish between closely related strains of pathogens or bacteria.

**Example**:  
- `4TY_MLST`: Multilocus sequence typing (MLST) for identifying bacterial strains.
- `4TY_flaA`: Typing based on the flaA gene, often used in microbial typing.

## Other Common Prefixes
- **SNP**: Analyses focused on identifying Single Nucleotide Polymorphisms (SNPs), which are variations in a single nucleotide within a genome.
  - Example: `SNP_kSNP3`: A tool used for rapid SNP identification.
- **Pang**: Refers to analyses dealing with **Pangenomes**, where all genes from a population are studied.
  - Example: `Pang_Panaroo`: A tool used for generating and analyzing pangenomes.

# Conclusion

By following the naming convention, users can quickly identify the type of analysis and its focus. This structure also allows for easy navigation and organization of workflows within COHESIVE. Whether you're processing single samples, multiple datasets, or running complex pipelines, COHESIVE provides the tools you need to manage and analyze your data efficiently.

# Example Workflow
If you're performing a simple SNP analysis on bacterial samples, you might first use a `1PP` preprocessing step to clean the data, followed by a `2AS` assembly process to map the reads, and finish with a `SNP` analysis to identify variants.

By using this structured approach, COHESIVE ensures that analyses are both organized and efficient, providing comprehensive tools for a wide range of genomic research needs.

# Final Note

In the COHESIVE Wiki, pages are structured to guide users through a logical workflow. This structured order ensures that you can easily follow the necessary steps for single sample, multi-sample, or pipeline analyses. Each page provides detailed instructions, allowing users to progress smoothly through the setup and execution of their analyses.
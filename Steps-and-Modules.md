In **COHESIVE**, data processing is structured around **Steps** and **Modules**, each of which is associated with specific **Nextflow scripts**. These scripts are crucial for defining the actions that will be executed during each phase of the analysis.

The **Nextflow** framework provides flexibility and scalability in running scripts for genomic data analysis, ensuring that complex workflows can be easily executed and managed.

# Steps
- **Steps** represent individual tasks or stages within a workflow.
- Each step performs a specific action, such as trimming, filtering, or mapping.
- The corresponding **Nextflow script** for a step should be located in the **`steps/`** directory within the script repository.

## Understanding the Naming Convention

Each analysis is categorized and assigned a specific execution level, summarized by a short code used as a prefix in the analysis name. Below is a summary of the most common prefixes:

- **1PP**: Pre-processing analyses
- **2AS**: Assembly tools
- **2MG**: Metagenomic analyses
- **3TX**: Taxonomic classification (Taxa)
- **4TY**: In silico typing
- **4AN**: Genome annotation

### **1PP** - Preprocessing
Analyses starting with `1PP` are focused on data **Preprocessing**. This typically includes steps like trimming, filtering, and preparing raw data for further analysis. Preprocessing is an essential first step to clean and organize data before more advanced analyses can take place.

**Example**:  
- `1PP_downsampling`: Downsampling large datasets to reduce complexity.
- `1PP_trimming`: Trimming low-quality bases from sequencing reads.

### **2AS** - Assembly
Analyses starting with `2AS` are related to **Assembly**, which involves piecing together sequences to form a more complete genome or dataset. This step is crucial for tasks such as genome assembly and reconstructing DNA sequences from raw reads.

**Example**:  
- `2AS_denovo`: De novo genome assembly, which builds genomes without reference data.
- `2AS_mapping`: Assembling sequences by mapping them to a reference genome.

### **3TX** - Taxonomy
The prefix `3TX` represents analyses focused on **Taxonomy**. These analyses aim to classify data into specific taxonomic groups, helping users identify and categorize species within a dataset.

**Example**:  
- `3TX_class`: Taxonomic classification of the dataset.
- `3TX_species`: Determining the species from genomic data.

### **4TY** - Typing
Analyses with the prefix `4TY` are related to **Typing**, typically involving the identification of specific strains or subtypes within a dataset. Typing is often used to distinguish between closely related strains of pathogens or bacteria.

**Example**:  
- `4TY_MLST`: Multilocus sequence typing (MLST) for identifying bacterial strains.
- `4TY_flaA`: Typing based on the flaA gene, often used in microbial typing.

### Naming Convention for NextFlow

COHESIVE follows a specific **naming convention** for the **Nextflow** script files associated with steps:

- The filename should follow this format:
  `step_CLASS_EXAM_METHOD.nf`

- This format helps to identify the class of analysis (e.g., assembly, preprocessing), the specific method or tool, and the workflow step it represents.

**Example**:
- `step_2AS_denovo__flye.nf`  
  (Step for de novo assembly using the Flye method)

## Example Workflow
If you're performing a simple SNP analysis on bacterial samples, you might first use a `1PP` preprocessing step to clean the data, followed by a `2AS` assembly process to map the reads, and finish with a `SNP` analysis to identify variants.

## Conclusion

By following the naming convention, users can quickly identify the type of analysis and its focus. This structure also allows for easy navigation and organization of workflows within COHESIVE. Whether you're processing single samples, multiple datasets, or running complex pipelines, COHESIVE provides the tools you need to manage and analyze your data efficiently.
By using this structured approach, COHESIVE ensures that analyses are both organized and efficient, providing comprehensive tools for a wide range of genomic research needs.

# Modules

- **Modules** are reusable components that represent a broader set of actions or functionalities. A module may encompass several tasks that can be reused across different workflows.
- Modules help modularize the workflow, making it easier to maintain and reuse in different analyses.
- The corresponding **Nextflow script** for a module should be located in the **`modules/`** directory.

# Default Steps and Modules in COHESIVE

By default, COHESIVE includes several pre-installed steps and modules that can be used in workflows. These can be found in the **COHESIVE-NGSManager** repository on GitHub:

- GitHub Repository: [COHESIVE-NGSManager](https://github.com/genpat-it/cohesive-ngsmanager)

In this repository, you will find various **Nextflow** scripts organized into folders such as **steps**, **modules**, **multi**, and **pipelines**.

# Example Structure

- **`steps/`**: This directory contains Nextflow scripts that represent individual tasks or steps within the workflow.
  - Example: `steps/trimming.nf` — A Nextflow script for trimming reads.
  
- **`modules/`**: This directory contains Nextflow scripts that represent reusable modules, which can be combined into different workflows.
  - Example: `modules/assembly.nf` — A Nextflow script for genome assembly.

- **`multi/`**: This directory is used for scripts that handle **multi-sample analyses**. These are scripts designed to process and analyze multiple samples simultaneously, such as clustering or comparative genomics.
  - Example: `multi/clustering.nf` — A Nextflow script for clustering multiple samples.

- **`pipelines/`**: This directory contains more complex scripts that aggregate multiple steps or modules to form a complete **pipeline**.
  - Example: `pipelines/wgs_pipeline.nf` — A pipeline script that may include preprocessing, assembly, and annotation.

> **Note**: In **Cohesive**, only **steps** and **modules** are recognized as key components of workflows. The other directories, such as **multi** and **pipelines**, are created to logically organize Nextflow scripts and improve folder management but are not directly recognized by the system.

# Organizing Nextflow Scripts with Symlinks

One of the key benefits of using **symlinks** in **Nextflow** workflows is that it allows for better organization and reuse of scripts. Instead of duplicating scripts across different directories, you can create symbolic links (symlinks) to reference the same script in different contexts.

## How to Use Symlinks

For example, a pipeline might include steps that are reused across multiple workflows. Instead of duplicating the script files, you can create a symlink to the relevant **steps** or **modules**:

- **Linking a Step to Multiple Pipelines**:  
  If a trimming step is used in several pipelines, you can create a symlink to `steps/trimming.nf` in the `pipelines/` directory, allowing it to be reused without duplication.
  
  ```bash
  ln -s ../steps/trimming.nf pipelines/my_pipeline/trimming.nf
  ```

- **Linking a Module for Multi-Sample Analyses**:  
  If a specific module is reused across multiple multi-sample workflows, you can create a symlink from `modules/` to `multi/`.
  
  ```bash
  ln -s ../modules/assembly.nf multi/multi_assembly.nf
  ```

Using symlinks allows you to manage scripts efficiently, ensuring that any updates to the core scripts are automatically reflected in all pipelines and workflows that reference them.

# Conclusion

The **Steps** and **Modules** in **COHESIVE** provide a modular approach to genomic data analysis. By defining individual steps and reusable modules, and leveraging symlinks, you can create organized, scalable workflows. This approach ensures that scripts are easy to maintain, reuse, and combine in different analyses. Whether you're working with single-sample tasks, multi-sample workflows, or complex pipelines, COHESIVE's structure supports flexibility and efficiency in Nextflow-based analyses.
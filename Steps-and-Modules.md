In **COHESIVE**, data processing is structured around **Steps** and **Modules**, each of which is associated with specific **Nextflow scripts**. These scripts are crucial for defining the actions that will be executed during each phase of the analysis.

The **Nextflow** framework provides flexibility and scalability in running scripts for genomic data analysis, ensuring that complex workflows can be easily executed and managed.

## Steps vs. Modules

### Steps
- **Steps** represent individual tasks or stages within a workflow.
- Each step performs a specific action, such as trimming, filtering, or mapping.
- The corresponding **Nextflow script** for a step should be located in the **`steps/`** directory within the script repository.

### Naming Convention for Steps
COHESIVE follows a specific **naming convention** for the **Nextflow** script files associated with steps:
- The filename should follow this format:  
  `step_CLASSE_ACCERTAMENTO_METODO.nf`
- This format helps to identify the class of analysis (e.g., assembly, preprocessing), the specific method or tool, and the workflow step it represents.

**Example**:
- `step_2AS_denovo__flye.nf`  
  (Step for de novo assembly using the Flye method)

### Modules
- **Modules** are reusable components that represent a broader set of actions or functionalities. A module may encompass several tasks that can be reused across different workflows.
- Modules help modularize the workflow, making it easier to maintain and reuse in different analyses.
- The corresponding **Nextflow script** for a module should be located in the **`modules/`** directory.

## Default Steps and Modules in COHESIVE

By default, COHESIVE includes several pre-installed steps and modules that can be used in workflows. These can be found in the **COHESIVE-NGSManager** repository on GitHub:

- GitHub Repository: [COHESIVE-NGSManager](https://github.com/genpat-it/cohesive-ngsmanager)

In this repository, you will find various **Nextflow** scripts organized into folders such as **steps**, **modules**, **multi**, and **pipelines**.

### Example Structure

- **`steps/`**: This directory contains Nextflow scripts that represent individual tasks or steps within the workflow.
  - Example: `steps/trimming.nf` — A Nextflow script for trimming reads.
  
- **`modules/`**: This directory contains Nextflow scripts that represent reusable modules, which can be combined into different workflows.
  - Example: `modules/assembly.nf` — A Nextflow script for genome assembly.

- **`multi/`**: This directory is used for scripts that handle **multi-sample analyses**. These are scripts designed to process and analyze multiple samples simultaneously, such as clustering or comparative genomics.
  - Example: `multi/clustering.nf` — A Nextflow script for clustering multiple samples.

- **`pipelines/`**: This directory contains more complex scripts that aggregate multiple steps or modules to form a complete **pipeline**.
  - Example: `pipelines/wgs_pipeline.nf` — A pipeline script that may include preprocessing, assembly, and annotation.

## Organizing Nextflow Scripts with Symlinks

One of the key benefits of using **symlinks** in **Nextflow** workflows is that it allows for better organization and reuse of scripts. Instead of duplicating scripts across different directories, you can create symbolic links (symlinks) to reference the same script in different contexts.

### How to Use Symlinks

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

## Conclusion

The **Steps** and **Modules** in **COHESIVE** provide a modular approach to genomic data analysis. By defining individual steps and reusable modules, and leveraging symlinks, you can create organized, scalable workflows. This approach ensures that scripts are easy to maintain, reuse, and combine in different analyses. Whether you're working with single-sample tasks, multi-sample workflows, or complex pipelines, COHESIVE's structure supports flexibility and efficiency in Nextflow-based analyses.
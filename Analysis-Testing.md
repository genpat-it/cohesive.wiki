# Analysis Testing

**`Data Management`**  
This task should be performed after configuring the steps and ensuring that the Nextflow scripts are properly set up for each step.

In this section, we will guide you through the process of testing your analysis workflow. This involves uploading the necessary input files, running the analyses, and verifying the results.

## Steps for Testing the Workflow

Now that you have configured your steps and ensured that the Nextflow scripts are associated with each step, it's time to run the tests. This testing process will confirm that the steps execute correctly and produce the expected results.

### 1. Upload Input Data

Before running any analyses, you need to upload the input data (in this case, FASTQ files).

- **Navigate to**:  
  Go to **Samples** → **Upload**.
  
- **Upload the FASTQ Files**:  
  Select your **FASTQ** files (raw sequencing reads) and upload them. These files will serve as input for **Analysis 1**.

### 2. Run Analysis 1

- **Navigate to Run Analyses**:  
  Go to **Run analyses** from the main menu and select **My Collection** → **MyStep1**.

- **Select the Input**:  
  Choose the FASTQ files you just uploaded as the input for **Analysis 1**.

- **Launch the Analysis**:  
  Once the input is selected, launch **Analysis 1**. This analysis corresponds to **Step 1**, which uses the **tool_1.nf** script associated with **My Tool 1**.

- **Wait for Results**:  
  After launching, the system will process the analysis based on the Nextflow script. Wait for the analysis to complete and ensure that it generates the expected output (files with the `.tool1` extension).

### 3. Run Analysis 2

Once **Analysis 1** has completed, you will use its output as the input for **Analysis 2**.

- **Navigate to Run Analyses**:  
  Go to **Run analyses** from the main menu and select **My Collection** → **MyStep2**.

- **Select the Input**:  
  Use the output from **Analysis 1** (files with the `.tool1` extension) as the input for **Analysis 2**.

- **Choose Version**:  
  Depending on your needs, you can choose between the two versions of **Tool 2**:
  - **Step 2 Version 1**: Uses **tool_2_ver_1.nf**.
  - **Step 2 Version 2**: Uses **tool_2_ver_2.nf**.

- **Launch the Analysis**:  
  After selecting the input, launch **Analysis 2**. The system will process the step using the selected version of **Tool 2**.

- **Wait for Results**:  
  Once again, wait for the system to complete the processing and verify that the correct output is generated (files with the `.tool2` extension).

### 4. Verify Results

- **Check Output**:  
  For both steps, ensure that the outputs generated match the expected file formats:
  - **Analysis 1**: Files with the `.tool1` extension.
  - **Analysis 2**: Files with the `.tool2` extension, based on the selected tool version.

- **Review Logs**:  
  Review the logs from the execution to ensure that the analyses ran successfully without errors.

## Notes

- Ensure that the **Nextflow** scripts are correctly written and placed in the appropriate directories (`steps/` for Step 1 and Step 2 scripts).
- The output from **Analysis 1** must match the input format required by **Analysis 2** for the workflow to proceed without issues.

## Conclusion

By following these steps, you can verify that the analysis workflow you configured is functioning as expected. This process ensures that your data is processed correctly and that each step is executed using the appropriate tools.

If any errors occur during the execution of either analysis, review the Nextflow scripts and logs for troubleshooting.

Good luck with your testing!

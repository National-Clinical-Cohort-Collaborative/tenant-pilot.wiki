Welcome to the tenant-pilot wiki! See below for a summary of the N3C Enclave submission process. Additional links relevant to specific enclaves can be found in the navigation bar to the right.
 
**Step 0**: For the purposes of Privacy Preserving Record Linkage (PPRL), you will need to create linkage tokens for the patients that will be identified in Step 1, below. Brandy Phalora (Regenstrief) will send you a separate email with instructions for creating these tokens. Sending the token files to Regenstrief as described in Brandy’s instructions is a separate but necessary component of this process.
 
**Step 1**: The phenotyping and extraction process for N3C Clinical works just like N3C COVID, with separate phenotyping and extraction steps. [The GitHub repository is separate from N3C COVID and can be found here](https://github.com/National-Clinical-Cohort-Collaborative/tenant-pilot/tree/main). As with N3C COVID, you can choose to use one of our R or Python-based export utilities, or run the extract script manually in SQL. Note: Depending on the size of your data, the R exporter may struggle. If you find this to be the case, our best advice at this point is to switch to Python or SQL. [Detailed documentation for submission can be found here](https://github.com/National-Clinical-Cohort-Collaborative/tenant-pilot/wiki/Detailed-Submission-Instructions).
 
**Step 2**: Once you have your extract, log into your N3C SFTP folder and create a new directory called “clinical” (if it does not yet exist). This new directory is where your tenant payload will go. You will only need to do this once, before the first time you submit.
 
**Step 3**: The naming convention for N3C Clinical payloads is: <site abbreviation>_clinical_<cdm name>_<data submission date yyyymmdd>.zip. So, as an example, the UNC payload would be named unc_clinical_pcornet_20241121.zip. Important: Remember to add the word “_clinical_”! This will serve as extra insurance for us to differentiate this payload from your N3C COVID data.
 
If you use the R or Python exporters, it has been updated in the tenant GitHub to reflect this new naming convention. If you want to keep using the version of the exporter than you use for N3C COVID, please make sure to change your filename accordingly.
 
**Step 4**: SFTP your data, but (important!) please put it in the new “clinical” directory that you created in your SFTP folder. Do not put it in the top level of your SFTP directory, where you upload N3C COVID files. 
 
Please send Emily Pfaff an email when you have submitted, as we sometimes miss the automated notifications that come through. We will do our standard data quality review in the near future, and will get back to you when your site’s data has been reviewed.
 
A caveat: If you use the Oracle version of the scripts, please be aware that we used Chat GPT to translate the code from Microsoft SQL Server. We did a manual check and everything seems to be in order, but we don’t have a way to test. If you find bugs in those scripts (or any of the scripts), please let Emily Pfaff know and we will get them fixed ASAP. Thanks!
 

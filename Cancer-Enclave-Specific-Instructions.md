If your site is participating in the Cancer Enclave, you may be asked to submit your NAACCR-format cancer registry data along with your EHR data. Instructions and helper files for compiling and submitting your NAACCR data [can be found here](https://github.com/National-Clinical-Cohort-Collaborative/tenant-pilot/tree/main/EnclaveSpecificFiles/CancerEnclave). A key to the function of each of those files follows:

* **Project Plan.docx**: Read this first! This goes over the entire process of compiling and submitting your NAACCR data.
* **FilePro FINAL OUTPUT NO PHI.fld**: This file works with the FilePro software. Its use is described in the Project Plan document.
* **FilePro Output Column List.fld**: This file works with the FilePro software. Its use is described in the Project Plan document.
* **V23V24_NAACCR_PHI_columns.csv**: This is a list of NAACCR items that we identified as having a risk to contain PHI via manual review. You should ensure that you are not sending these columns in your extract. In addition to removing these columns, you should do your own manual review of your extract to ensure that there are not columns beyond those listed here that should be removed. We cannot guarantee that this list of fields is complete or valid for every site.
* **v24_NAACCR_schema_011625.csv**: This file contains a header row only, as a demonstration of the format we are expecting for your final NAACCR file. Note that the first column is intended to contain the N3C person ID--the same person ID used in your EHR data submission.
* **naaccr_manifest.csv**: When you submit your NAACCR data, we ask that you also fill in this table with information specific to your site and your data extract. You will submit this manifest table as a separate file alongside your NAACCR file. This file is just a sample. Please replace the UNC information with your own information before submitting. Here is some code to help produce the NAACCR manifest csv:
>--MANIFEST TABLE: CHANGE PER YOUR SITE'S SPECS   
>--OUTPUT_FILE: SiteAbbrev_NAACCR_manifest_yyyymmdd.csv\
 select\
 '@siteAbbrev' as site_abbrev, --ex: UNC\
 '@siteName'    as site_name, --ex: University of North Carolina\
   '@contactName' as contact_name, --ex: Emily Pfaff\
   '@contactEmail' as contact_email, --ex: epfaff@email.unc.edu\
   '@naaccrVersion' as naaccr_version, -- ex: v24\
   '@dataLagMonths' as data_lag_months, --report cancer registry data lag in months. ex: 6 for 6months\
   '@naaccrExtractDate' as naaccr_extract_date --YYYYMMDD
  

  


**How to submit:**
* You will submit your NAACCR files to the same SFTP directory where you put your N3C Clinical EHR data. 
* We are expecting two files: the NAACCR data file, formatted as per the instructions, as well as the manifest file. Please do not zip these files--just upload them to the directory as they are.
* Naming convention for NAACCR data file: SiteAbbrev_NAACCR_yyyymmdd.csv (_ex: unc_NAACCR_20250122)
* Naming convention for manifest: SiteAbbrev_NAACCR_manifest_yyyymmdd.csv (_ex: unc_NAACCR_manifest_20250122)

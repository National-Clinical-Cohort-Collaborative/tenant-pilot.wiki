<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.375 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Mon Feb 20 2023 08:03:43 GMT-0800 (PST)
* Source doc: Untitled document
* Tables are currently converted to HTML tables.
----->


**Tenant Model Pilot: Important Information and Phenotype Description**

**Links to Technical Documentation**

N3C Clinical will use the exact same payload extract and submission process used by N3C. For that reason, we are not replicating all technical documentation in this Wiki–but the links below will take you to the relevant information on the N3C GitHub:

* [OMOP site submission instructions](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/wiki/Instructions-for-Sites:-OMOP-Data-Model)
* [PCORnet site submission instructions](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/wiki/Instructions-for-Sites:--PCORnet-Data-Model)
* [Python exporter documentation](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/blob/master/Exporters/PythonExporter/README.MD)
* [R exporter documentation](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/blob/master/Exporters/RExporter/README.MD)

**Payload Naming Convention**

The naming convention for N3C Clinical payloads is: <site abbreviation>_clinical_<cdm name>_<data submission date yyyymmdd>.zip. So, as an example, the UNC payload would be named unc_clinical_pcornet_20241121.zip. It is important for you to include the word "clinical" in the file name! This will serve as extra insurance for us to differentiate this payload from your N3C COVID data.

**New Directory**

If this is your first time submitting to N3C Clinical, you will need to create a new directory named "clinical" in your existing N3C SFTP folder. This is a one-time step, and creates the location where you will submit all N3C Clinical payloads.

**Phenotype Description**

N3C Clinical uses a different phenotype than N3C–the phenotype is non-disease specific, and is intended to instead capture all patients who have been seen in person at least twice with at least 30 days of longitudinal data available.

Once qualifying patients are identified, those patients’ CDM data from 1/1/2018 through the payload run date is extracted for submission.




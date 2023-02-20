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

The Tenant Model Pilot (TMP) will use the exact same payload extract and submission process used by N3C. For that reason, we are not replicating all technical documentation in this Wiki–but the links below will take you to the relevant information on the N3C GitHub:



* [OMOP site submission instructions](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/wiki/Instructions-for-Sites:-OMOP-Data-Model)
* [PCORnet site submission instructions](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/wiki/Instructions-for-Sites:--PCORnet-Data-Model)
* [Python exporter documentation](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/blob/master/Exporters/PythonExporter/README.MD)
* [R exporter documentation](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/blob/master/Exporters/RExporter/README.MD)

**Payload Naming Convention**

Convention coming soon.

**Phenotype Description**

The TMP uses a different phenotype than N3C–the TMP phenotype is non-disease specific, and is intended to instead capture all patients who have been seen in person at least twice with at least two years of longitudinal data available.

The logic is very simple: we look for patients who have at least two measurements (body weight or diastolic blood pressure), at least two years apart, between 1/1/2018 and the present. PCORnet stores body weight and blood pressure in specific columns in the VITAL table. OMOP stores both body weight and blood pressure records in the MEASUREMENT table. Relevant rows are identified by the concept_ids shown in the table below.

Once qualifying patients are identified, those patients’ CDM data from 1/1/2018 through the payload run date is extracted for submission.

_Concept IDs for OMOP Measurements_


<table>
  <tr>
   <td><strong>Concept ID</strong>
   </td>
   <td><strong>Measurement Type</strong>
   </td>
  </tr>
  <tr>
   <td>4154790
   </td>
   <td>Diastolic BP
   </td>
  </tr>
  <tr>
   <td>4236281
   </td>
   <td>Diastolic BP
   </td>
  </tr>
  <tr>
   <td>4248524
   </td>
   <td>Diastolic BP
   </td>
  </tr>
  <tr>
   <td>3034703
   </td>
   <td>Diastolic BP
   </td>
  </tr>
  <tr>
   <td>4268883
   </td>
   <td>Diastolic BP
   </td>
  </tr>
  <tr>
   <td>3019962
   </td>
   <td>Diastolic BP
   </td>
  </tr>
  <tr>
   <td>3012888
   </td>
   <td>Diastolic BP
   </td>
  </tr>
  <tr>
   <td>36304130
   </td>
   <td>Diastolic BP
   </td>
  </tr>
  <tr>
   <td>4099154
   </td>
   <td>Body weight
   </td>
  </tr>
  <tr>
   <td>3025315 
   </td>
   <td>Body weight
   </td>
  </tr>
</table>



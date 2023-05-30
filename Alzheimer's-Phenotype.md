<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 3.723 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Tue May 30 2023 09:47:32 GMT-0700 (PDT)
* Source doc: Untitled document
* Tables are currently converted to HTML tables.
----->


**Alzheimer’s and Related Dementias (ADRD) Phenotype Documentation, Version 1.0 (Last updated 5/30/2023)**

**Objective**: To identify patients associated with one or more diagnosis codes for Alzheimer’s disease and/or related dementias.

#########################################

**Phenotype Inclusion Criteria:**



* No age or demographic restrictions.
* Use 10/1/2015 as the start date. 
* Patient must have ONE or more of the diagnosis codes in the table below, between 10/1/2015 and the run date of the query.

#########################################

**Code Table**

This table contains standard OMOP concept IDs for ADRD, which can be copied directly into an OMOP query. (Additionally, ready-to-run OMOP code for this phenotype [is available here](https://github.com/National-COVID-Cohort-Collaborative/tenant-pilot/blob/main/EnclavePhenotypes/ADRDPhenotype.sql).) For users without OMOP, ICD-10 codes are shown in the third column. Note that not all OMOP codes map to an ICD-10 code; this is expected. Finally, codes have been divided into an Alzheimer’s group and an “other dementias” group, in the event you would like to query only Alzheimer’s and exclude the other codes.

Credit for creation of this concept set goes to: Johanna Loomba, UVA; Amy Abramowitz, UNC; Carol Manning, UVA; Karen Johnston, UVA; John Van Horn, UVA

<table>
  <tr>
   <td><strong>OMOP concept_id</strong>
   </td>
   <td><strong>concept_name</strong>
   </td>
   <td><strong>ICD-10</strong>
   </td>
   <td><strong>Dementia Type</strong>
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
378419</p>

   </td>
   <td>Alzheimer's disease
   </td>
   <td>G30.X
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
603149</p>

   </td>
   <td>Autosomal dominant Alzheimer disease due to mutation of presenilin 1
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
608051</p>

   </td>
   <td>Autosomal dominant Alzheimer disease due to mutation of amyloid precursor protein
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
608060</p>

   </td>
   <td>Autosomal dominant Alzheimer disease with mutation of presenilin 2
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
762578</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, senile onset, with behavioral disturbance
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4019705</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, presenile onset, with depression
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4043241</p>

   </td>
   <td>Familial Alzheimer's disease of early onset
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4043242</p>

   </td>
   <td>Non-familial Alzheimer's disease of early onset
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4043243</p>

   </td>
   <td>Familial Alzheimer's disease of late onset
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4043244</p>

   </td>
   <td>Non-familial Alzheimer's disease of late onset
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4043377</p>

   </td>
   <td>Focal Alzheimer's disease
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4043379</p>

   </td>
   <td>Progressive aphasia in Alzheimer's disease
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4097384</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, senile onset, with depression
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4167839</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, senile onset, with delirium
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4182539</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, presenile onset, with delusions
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4204688</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, senile onset, with delusions
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4218017</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, presenile onset
   </td>
   <td>G30.0
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4220313</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, senile onset
   </td>
   <td>G30.1
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4277444</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, presenile onset, uncomplicated
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4277746</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, presenile onset, with delirium
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4278830</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, senile onset, uncomplicated
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
36716558</p>

   </td>
   <td>Non-amnestic Alzheimer disease
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37117145</p>

   </td>
   <td>Behavioral disturbance co-occurrent and due to late onset Alzheimer dementia
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37204495</p>

   </td>
   <td>ABri amyloidosis
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37204554</p>

   </td>
   <td>ADan amyloidosis
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37395572</p>

   </td>
   <td>Alzheimer's disease co-occurrent with delirium
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37396532</p>

   </td>
   <td>Logopenic progressive aphasia
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
43530664</p>

   </td>
   <td>Dementia of the Alzheimer type with behavioral disturbance
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44782432</p>

   </td>
   <td>Early onset Alzheimer's disease with behavioral disturbance
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44782726</p>

   </td>
   <td>Delusions in Alzheimer's disease
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44782727</p>

   </td>
   <td>Depressed mood in Alzheimer's disease
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44782940</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, senile onset in remission
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44782941</p>

   </td>
   <td>Primary degenerative dementia of the Alzheimer type, presenile onset in remission
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44784643</p>

   </td>
   <td>Altered behavior in Alzheimer's disease
   </td>
   <td>
   </td>
   <td>Alzheimers
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
372610</p>

   </td>
   <td>Postconcussion syndrome
   </td>
   <td>F07.81
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
374326</p>

   </td>
   <td>Arteriosclerotic dementia with depression
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
374341</p>

   </td>
   <td>Huntington's chorea
   </td>
   <td>G10.X
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
374888</p>

   </td>
   <td>Dementia associated with another disease
   </td>
   <td>F02.X
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
375791</p>

   </td>
   <td>Uncomplicated senile dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
376085</p>

   </td>
   <td>Uncomplicated presenile dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
376094</p>

   </td>
   <td>Arteriosclerotic dementia with delirium
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
376095</p>

   </td>
   <td>Drug-induced dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
376946</p>

   </td>
   <td>Senile dementia with delirium
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
377254</p>

   </td>
   <td>Multi-infarct dementia, uncomplicated
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
377527</p>

   </td>
   <td>Presenile dementia with depression
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
377788</p>

   </td>
   <td>General paresis - neurosyphilis
   </td>
   <td>A52.17
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
378125</p>

   </td>
   <td>Presenile dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
378726</p>

   </td>
   <td>Dementia associated with alcoholism
   </td>
   <td>F10.27, F10.97
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
379778</p>

   </td>
   <td>Multi-infarct dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
379784</p>

   </td>
   <td>Senile dementia with depression
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
380986</p>

   </td>
   <td>Senile dementia with delusion
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
381832</p>

   </td>
   <td>Presenile dementia with delirium
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
439276</p>

   </td>
   <td>Uncomplicated arteriosclerotic dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
439795</p>

   </td>
   <td>Minimal cognitive impairment
   </td>
   <td>G31.84
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
441002</p>

   </td>
   <td>Dementia of frontal lobe type
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
443605</p>

   </td>
   <td>Vascular dementia
   </td>
   <td>F01.X
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
443790</p>

   </td>
   <td>Multi-infarct dementia with delusions
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
443864</p>

   </td>
   <td>Multi-infarct dementia with depression
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
444091</p>

   </td>
   <td>Multi-infarct dementia with delirium
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
606974</p>

   </td>
   <td>Dementia due to deficiency of folic acid
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
762497</p>

   </td>
   <td>Mild dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
762704</p>

   </td>
   <td>Moderate dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
765653</p>

   </td>
   <td>Severe dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
3654434</p>

   </td>
   <td>Cortical vascular dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
3654598</p>

   </td>
   <td>Amyotrophic lateral sclerosis, parkinsonism, dementia complex
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
3654920</p>

   </td>
   <td>Dementia due to carbon monoxide poisoning
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
3654921</p>

   </td>
   <td>Dementia due to iron deficiency
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4009647</p>

   </td>
   <td>Psychoactive substance-induced organic dementia
   </td>
   <td>F19.17, F19.27, F19.97
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4043378</p>

   </td>
   <td>Frontotemporal dementia
   </td>
   <td>G31.09, G31.0, G31.01
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4043381</p>

   </td>
   <td>Juvenile onset Huntington's disease
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4044049</p>

   </td>
   <td>Pick's disease with Pick cells and no Pick bodies
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4044050</p>

   </td>
   <td>Frontotemporal degeneration
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4044051</p>

   </td>
   <td>Frontal lobe degeneration with motor neurone disease
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4046084</p>

   </td>
   <td>Progressive aphasia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4046085</p>

   </td>
   <td>Non-Alzheimer's progressive dysphasia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4046088</p>

   </td>
   <td>Punch drunk syndrome
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4046089</p>

   </td>
   <td>Vascular dementia of acute onset
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4046090</p>

   </td>
   <td>Mixed cortical and subcortical vascular dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4046091</p>

   </td>
   <td>Semantic dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4046095</p>

   </td>
   <td>Akinetic-rigid form of Huntington's disease
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4047744</p>

   </td>
   <td>Pick's disease with Pick bodies
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4047747</p>

   </td>
   <td>Subcortical vascular dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4047748</p>

   </td>
   <td>Patchy dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4047752</p>

   </td>
   <td>Late onset Huntington's disease
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4048875</p>

   </td>
   <td>Senile dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4098163</p>

   </td>
   <td>Presenile dementia with paranoia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4100250</p>

   </td>
   <td>Senile dementia with paranoia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4100252</p>

   </td>
   <td>Arteriosclerotic dementia with paranoia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4101137</p>

   </td>
   <td>Senile dementia with depressive or paranoid features
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4139421</p>

   </td>
   <td>Inhalant-induced persisting dementia
   </td>
   <td>F18.97, F18.17, F18.27
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4159643</p>

   </td>
   <td>Senile dementia with psychosis
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4180284</p>

   </td>
   <td>Dementia due to Creutzfeldt Jakob disease
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4182210</p>

   </td>
   <td>Dementia
   </td>
   <td>F03.X
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4196433</p>

   </td>
   <td>Senile dementia of the Lewy body type
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4224240</p>

   </td>
   <td>Presenile dementia associated with AIDS
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4224860</p>

   </td>
   <td>Organic dementia associated with AIDS
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4228133</p>

   </td>
   <td>Dementia associated with AIDS
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4234089</p>

   </td>
   <td>Subcortical leukoencephalopathy
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4244346</p>

   </td>
   <td>Dialysis dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4245766</p>

   </td>
   <td>Sedative, hypnotic AND/OR anxiolytic-induced persisting dementia
   </td>
   <td>F13.97, F13.27
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4307791</p>

   </td>
   <td>Dementia paralytica juvenilis
   </td>
   <td>A50.45
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
4314734</p>

   </td>
   <td>Dementia associated with Parkinson's Disease
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
35610096</p>

   </td>
   <td>Presenile dementia with psychosis
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
35610098</p>

   </td>
   <td>Predominantly cortical dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
35610099</p>

   </td>
   <td>Predominantly cortical vascular dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
36674472</p>

   </td>
   <td>PRKAR1B-related neurodegenerative dementia with intermediate filaments
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
36716795</p>

   </td>
   <td>Dementia co-occurrent and due to neurocysticercosis
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
36716796</p>

   </td>
   <td>Dementia due to metabolic abnormality
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
36716797</p>

   </td>
   <td>Dementia due to chromosomal anomaly
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
36717248</p>

   </td>
   <td>Ischemic vascular dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
36717598</p>

   </td>
   <td>Dementia caused by toxin
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37017247</p>

   </td>
   <td>Presenile dementia co-occurrent with human immunodeficiency virus infection
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37017549</p>

   </td>
   <td>Dementia co-occurrent with human immunodeficiency virus infection
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37018608</p>

   </td>
   <td>Epileptic dementia with behavioral disturbance
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37018688</p>

   </td>
   <td>Vascular dementia with behavioral disturbance
   </td>
   <td>F01.51
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37109056</p>

   </td>
   <td>Vascular dementia without behavioral disturbance
   </td>
   <td>F01.50
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37109222</p>

   </td>
   <td>Hallucinations co-occurrent and due to late onset dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37109635</p>

   </td>
   <td>Rapidly progressive dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37110513</p>

   </td>
   <td>Dementia due to disorder of central nervous system
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37110677</p>

   </td>
   <td>Epilepsy co-occurrent and due to dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37111242</p>

   </td>
   <td>Delirium co-occurrent with dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37116464</p>

   </td>
   <td>Dementia caused by heavy metal exposure
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37116465</p>

   </td>
   <td>Dementia due to primary malignant neoplasm of brain
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37116466</p>

   </td>
   <td>Dementia due to chronic subdural hematoma
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37116467</p>

   </td>
   <td>Dementia due to herpes encephalitis
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37116468</p>

   </td>
   <td>Dementia with progressive multifocal leukoencephalopathy
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37116469</p>

   </td>
   <td>Dementia with Down syndrome
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37119154</p>

   </td>
   <td>Dementia due to infectious disease
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37311665</p>

   </td>
   <td>Disinhibited behavior due to dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37311998</p>

   </td>
   <td>Dementia due to pellagra
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37311999</p>

   </td>
   <td>Dementia caused by volatile inhalant
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37395562</p>

   </td>
   <td>Multi-infarct dementia due to atherosclerosis
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37396063</p>

   </td>
   <td>Parkinsonism with dementia of Guadeloupe
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37396465</p>

   </td>
   <td>Primary progressive non fluent aphasia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37397762</p>

   </td>
   <td>Altered behavior co-occurrent and due to Pick's disease
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
37399020</p>

   </td>
   <td>Behavioral variant of frontotemporal dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
40483103</p>

   </td>
   <td>Dementia due to Huntington chorea
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
42535731</p>

   </td>
   <td>Dementia following injury caused by exposure to ionizing radiation
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
42538609</p>

   </td>
   <td>Dementia due to prion disease
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
42538610</p>

   </td>
   <td>Dementia due to and following injury of head
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
42538857</p>

   </td>
   <td>Subcortical dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
43020422</p>

   </td>
   <td>Dementia due to Rett's syndrome
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
43020444</p>

   </td>
   <td>Primary degenerative dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
43021816</p>

   </td>
   <td>Mixed dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
43530666</p>

   </td>
   <td>Dementia with behavioral disturbance
   </td>
   <td>F03.91, F02.81
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44782422</p>

   </td>
   <td>Dementia due to Parkinson's disease
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44782559</p>

   </td>
   <td>Dementia due to multiple sclerosis with altered behavior
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44782710</p>

   </td>
   <td>Dementia due to Pick's disease
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44782771</p>

   </td>
   <td>Presenile dementia with delusions
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44782934</p>

   </td>
   <td>Vascular dementia in remission
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44782935</p>

   </td>
   <td>Dementia in remission
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44784472</p>

   </td>
   <td>Dementia associated with cerebral lipidosis
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44784473</p>

   </td>
   <td>Dementia associated with normal pressure hydrocephalus
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44784474</p>

   </td>
   <td>Dementia associated with multiple sclerosis
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44784521</p>

   </td>
   <td>Post-traumatic dementia with behavioral change
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44784559</p>

   </td>
   <td>Dementia associated with neurosyphilis
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44784560</p>

   </td>
   <td>Dementia associated with viral encephalitis
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44784607</p>

   </td>
   <td>Dementia associated with cerebral anoxia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
44784620</p>

   </td>
   <td>Altered behavior in Huntington's dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
  <tr>
   <td><p style="text-align: right">
45771254</p>

   </td>
   <td>CHMP2B-related frontotemporal dementia
   </td>
   <td>
   </td>
   <td>Other dementia
   </td>
  </tr>
</table>


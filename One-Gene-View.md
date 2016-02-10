*Analyze the expression levels of a single gene within a dataset *

**[Back to the list of tutorials](/wiki/R2_Wiki_Tutorials "R2 Wiki Tutorials")**

## Scope

* Use R2 to investigate the expression levels of all samples from a specific dataset.
* In this example the expression levels of the MYCN gene will be used. 
* Adjust several parameters in the advanced settings panel to get a better insight in the expressions levels or adapt your graphic layout.
* In R2, the samples are annotated with e.g clinical data, each group of annotated data is called a “Track” in R2. These tracks can be used to filter data in all types of analyses R2 is offering.
* A separated info panel in the one-gene expression level screen provides different types of analyses based on the expression level of the chosen gene.
* Most of the mRNA expression datasets are generated with Affymetrix profiling arrays. In general these arrays use more than one so called probeset to measure the expression level of one single gene. With a separated module “Transcript view”, the details of the probesets can be studied.

## Tutorial step 1

1. Use “Single Dataset” in field 1 and make sure that the “Tumor Neuroblastoma public - Versteeg - 88 - MAS5.0 - u133p2” dataset is selected in field 2.
2. Choose “View a gene” in field 3.
3. Type MYCN and click ‘next’.

## Tutorial step 2

1. In many cases more than one probeset is reported for each gene. In this example, there are 5 probesets annotated for the MYCN gene. By default, the probeset with the highest average present signal (APS) is selected. This APS signal is simply the average of all samples that are considered to express a selected gene (have a present call). Occasionally other probesets assigned to the same gene could be of interest depending on the structure of the gene (for example a potential splice variant). Also realize that the most informative probeset is re-determined in every dataset, sometimes resulting in a different probeset as the choice of R2. The expression levels are by default converted to log2 values.
2. :
3. It could be that for a specific graphical representation not all the (default) tracks need to be represented in a graph. To add or skip tracks, click on the Track Display section and select the appropriate tracks.
4. In the adjustable settings screen use the pre-defined default settings and click ‘next’.

## Tutorial step 3

1. R2 generates a YY-graph Figure 3 from the MYCN expression levels of all samples with expression levels ordered from left (low) to right (high). Hovering over the dots reveals additional annotation that R2 has stored for the focused sample.
2. Underneath the X-axis, colored boxes are depicted, representing clinical information of the samples in so called "tracks". Again, hovering over them will reveal underlying data. For MYCN there is a clear relation between the expression levels and the tracks for “MYCN amplification” and “INSS-stage“. So these tracks underneath the image give a quick glance at some of the clinical parameters, defined for the dataset. It is also possible to define your own custom made tracks, or disable/adapt the settings for default tracks (further explained in “Adapting R2 to your needs").
3. :
4. Sometimes you get more insight by reviewing the expression levels with other transformations. Scroll down and transform the data (Figure 4), choosing “none”, in the ‘transformation’ pulldown menu and click adjust settings. In the “adjustable settings” panel, there are several other settings to adapt the graph R2 generates (like changing font sizes, or adding labels to the datapoints). To mark specific samples in the graph you can enter the sample ID’s in the ‘adjustable settings’ field, several marking options can be selected (e.g: ‘epicenter’ and ‘arrow’). To generate a graph of a subgroup of samples use the subset Select pulldown to select a specific group. Click ‘'*confirm’*' and the redraw button. 
5. :

1. :

## Tutorial step 4

Figure 5 lists for the various reporters of MYCN whether they are in agreement with the genome position of MYCN reference sequence (RefSeq). If all are stating “YES” then everything appears alright (from the perspective of an automated assessment). For the MYCN reporters “NO” indications indicate there may be an issue with it. Scroll down the page and click on the “Tview” link in the reporter table.

1. A new screen (or TAB in the browser) appears with TranscriptView. The Transcript view application depicts the alignment of expressed sequence tags (EST) and mRNA sequences to the human reference genome sequence (Fig 5). The strand orientation of these sequences are indicated by a color (green = positive strand, red = negative strand, blue = strand information is missing). The structure of the reference sequence has also been indicated. Furtermore, it has also aligned the sequences used to generate the reporters on the array (in the case of Affymetrix microarrays). This view can be used to inspect the quality of a reporter. Note that the reporter “242046_at” is aligned to the genomic region of the MYCN reference sequence, but that it’s color is different from the rest (colored in red). In addition in this particular case the reporter is also located in the intronic (light shaded color) region which is also a reason not to pick a certain probeset. Indeed, if we compare the gene expression values of this reporter, then its expression is 60 fold lower than R2's standard pick (22 vs 1,369). Below the ESTs the average gene expression of the individual probesets is illustrating that for this example the correct probeset is selected for analysis. NB: Currently probeset verification is only provided for various human Affymetrix array types. 

## Tutorial step 5.

1. Close the TranscriptView TAB or go back to the MYCN 1-gene-view expression screen. 

In the left upper menu-panel several options are available to provide you with additional information sources of the MYCN gene and additional analyses. KaplanScan and Time Series analyses will be discussed in separate tutorials. GeneCards will redirect you to an overview on your gene of interest composed of many different resources. ProbePlus, will provide the sequences probed by the U133 Affymetrix platforms (Will not be shown in other platforms).   
 Across datasets will generate an overview showing the average expression of the gene of interest within all datasets of the same platform/normalization scheme (provided that the normalization supports dataset additions).

Clicking on pubsniffer opens a new screen showing a list of how times your gene of interest is found within the NCBI Pubmed database in combination with dataset keywords. Clicking on “outlink” redirects you **to Pubmed Pub-reminer** which is a tool for PubMed query building and literature mining.

## Tutorial step 6

To investigate the values R2 uses for graph generation click on “Datatable” to unfold a table with the expression levels for all samples.

The “track display selection” section can be opened by clicking on it. In here, you are able to toggle which tracks to display and/or hide within the YY-plots. Do note that these selections are non-persistent and will be forgotten as soon as you leave the xgeneview. Persistent, changes to the tracks can be made via the ‘my settings’ menu item, which is present in the main screen. Note that the adjustable settings panel including the customize track parameters are available throughout R2. 

Other convenient options are revealed by clicking the “more settings” section. An extra panel unfolds which allows you to adapt your graph to meet for example the requirements of a journal. The appearance of this section will change depending on the kind of graph that you are selecting.

In Figure 12 sample annotation (“Annot Graph”) and legend (“Draw Legend”) were added. The “Annot Graph” option, adds the information of a selected track to the YY-plot. This can be helpful for the addition of Sample labels, or cell line names etc. Annotations can be shown in 3 ways; just below/on top of the expression value, as a series below the annotation tracks or at the values for those samples that haven been marked. The size of the annotation scales with the setting of the dotsize.The adjustable settings menu is available in most of the R2 modules where a one-or two gene view is generated. 

## Final remarks / future directions

Some of these functionalities have been developed recently. If you run into any quirks or annoyances don't hesitate to contact r2 support (r2-support@amc.uva.nl).

We hope that this tutorial has been helpful,The R2 support team.


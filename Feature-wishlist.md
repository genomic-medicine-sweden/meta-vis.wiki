# Introduction

At the [upstart meeting](https://github.com/genomic-medicine-sweden/meta-vis/wiki/Meeting-notes#2023-09-29-upstart-meeting) we decided that the Stockholm node creates an initial feature wish-list based on previous discussions at Stockholm clinical microbiology.

This list were to be divided into initial, intermediate and long-term needs to try to already identify what a MVP should contain.

## Initial Stockholm wishlist
### Initial
> Features an MVP should have
- 1: QC: 
  - Total bases
  - The number of raw reads
  - Trimmed reads
  - Filtered reads
  - Reads mapped to the host genome (human)
  - Input reads to profilers
  - Unclassified reads
  - Reads assigned to Homo sapiens, fungi, archaea, bacteria and virus respectively. 
 
- 2: visualisation of classification results
  - Individual Krona plot for each classifier.
  - Pretty table of number reads per hit of different classifiers based on the Taxpasta outputs. 

- 3: Validation
  - Run post-processing in a separate repository to validate the interesting species. 
     - KrakenTools used to extract reads from Kraken2 report. Custom scripts will be needed to extract reads from other classifiers reports. 
     - Run BLASTA separately for the species you are interested.
     - Mapping: Map the extracted reads against the target genome and human genome.
     - Visualisation of mapping results, could consult **Scout** group. 

### Intermediate
> Features which can wait until follow-up releases
- Krona plot for each sample across different classifiers. 
- Flag known pathogens and contaminants. Supply a list of pathogens and contaminants.

### Longterm
> Features which would be nice/interesting to explore long-term
- Compare same organisms across samples, which could be done by Taxpasta in the near future, displayed as a table?


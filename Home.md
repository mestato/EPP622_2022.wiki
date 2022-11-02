Welcome to EPP622, Fall 2022!
--------------------------------------

The purpose of this site is to provide a resource for students and instructors participating in the course. It's easier for me to update and build labs than Canvas.

[Syllabus Version 1](https://docs.google.com/document/d/112MHRfJkrDq7rMdel3uHD2ycjcwPnCu5/edit?usp=sharing&ouid=117671002449312371819&rtpof=true&sd=true)

## Quick Log In
```
ssh username@sphinx.ag.utk.edu
```

## Quick Schedule
Day | Date | Topic | Format
-- | -- | -- | --
Thursday | August 25 | Command Line I | Online Only. Consider attending PRC.
Tuesday | August 30 | Command Line II | In person.
Thursday | September 1 | Command Line III | Online Only. Football parking mess.
Tuesday | September 6 | Command Line IV | In person.
Thursday | September 8 | Command Line V | In person.
Tuesday | September 13 |   | No class. Work on Test 1.
Thursday | September 15 | Short Read Variation I | In person.
Tuesday | September 20 | Short Read Variation II | In person.
Thursday | September 22 | Short Read Variation III | In person.
Tuesday | September 27 | Short Read Variation IV | In person.
Thursday | September 29 |   | No class. Work on Test 2. Consider attending PRC.
Tuesday | October 4 |   | No class. Work on Test 2.
Thursday | October 6 |   | No class. UTK Holiday.
Tuesday | October 11 | Long Reads I | In person.
Thursday | October 13 | Long Reads II | In person.
Tuesday | October 18 | Long Reads III | In person.
Thursday | October 20 | Long Reads IV | In person.
Tuesday | October 25 | ISAAC | In person.
Thursday | October 27 |   | No class. Work on Test 3. Consider attending PRC.
Tuesday | November 1 |   | No class. Work on Test 3.
Thursday | November 3 | RNA I | In person.
Tuesday | November 8 | RNA II | In person.
Thursday | November 10 | RNA III | In person.
Tuesday | November 15 | RNA IV | In person.
Thursday | November 17 | FAIR I | Online Only. Consider attending PRC.
Tuesday | November 22 | FAIR II | In person.
Thursday | November 24 |   | No class. UTK Holiday.
Tuesday | November 29 |   | No class. Work on Test 4.
Thursday | December 1 |   | No class. Work on Test 4.


## Course Materials

[[Class 1 - 6]] - Linux CLI Intro

[[Class 7 - 12]] - Short reads and variation


### Class 13. Tuesday, October 11, Long Reads I (In person.)
* Slides: [Long Reads](https://docs.google.com/presentation/d/1S6e2Cb_78EYZCTGVQHkHcVDFgfhA0Ef7nLzr2whW6Lc/edit?usp=sharing)
* Reading: [Opportunities and challenges in long-read sequencing data analysis](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-020-1935-5) - Amarasinghe 2020
* Lab: Long Reads I - [[QC and Assembly]]
* [Class & Lab Recording](https://utk.instructuremedia.com/embed/48b16912-bb2b-40f4-a320-837e65f29e32)

### Class 14. Thursday, October 13, Long Reads II (In person.)
* Slides: [Reference Genomes](https://docs.google.com/presentation/d/1RTfdotb2wcKT8WCw2w7s5hnaa24TYDuCIhKQR30YNfw/edit?usp=sharing)
* Reading
  * [Haplotype-resolved de novo assembly using phased assembly graphs with hifiasm](https://www.nature.com/articles/s41592-020-01056-5) Cheng et al 2021
  * [BUSCO: Assessing Genome Assembly and Annotation Completeness](https://pubmed.ncbi.nlm.nih.gov/31020564/) - Mathieu Seppey et al 2019
  * [The Human Pangenome Project: a global resource to map genomic diversity](https://www.nature.com/articles/s41586-022-04601-8) - Wang et al. 2022
* Lab: Long Reads II - [CONDA](https://github.com/mestato/EPP622_2022/wiki/CONDA) ; [[BUSCO, Dot Plots, SyRI]]
* [Class Recording](https://utk.instructuremedia.com/embed/dcf0462e-9adc-4285-9405-cdff4507ab22)
* [Lab Recording](https://utk.instructuremedia.com/embed/4d169fa8-20ba-4e06-b523-0381ca11be0c)

### Class 15. Tuesday, October 18, Long Reads III (In person.)
* Slides: [Pangenomes](https://docs.google.com/presentation/d/1xd9xaXHPeH5OMiKUOeIw32tmIc_qsHU3zz7ptWrIU5g/edit?usp=sharing)
* Reading
  * [Computational pan-genomics: status, promises and challenges](https://academic.oup.com/bib/article/19/1/118/2566735) - The Computational Pan-Genomics Consortium, 2018
  * [Plant pan-genomes are the new reference](https://www.nature.com/articles/s41477-020-0733-0) - Bayer et al 2020
  * [Super-Pangenome by Integrating the Wild Side of a Species for Accelerated Crop Improvement](https://www.sciencedirect.com/science/article/pii/S136013851930281X) - Khan et al 2020
* Lab: Long Reads III - [[Mapping, Structural Variants]]
* [Class & Lab Recording](https://utk.instructuremedia.com/embed/ac57357a-9841-45fa-b64f-c750b86c1e7c)

### Class 16. Thursday, October 20, Long Reads IV (In person.) 
* [Slides](https://docs.google.com/presentation/d/1wwiQCzOaLaMm-ALyIrNUnKMvnXuPmc1jOnDKuPpyHG0/edit?usp=sharing)
* Reading: 
  * [Inferring synteny between genome assemblies: a systematic evaluation](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2026-4) - Liu et al 2018
  * [A comparative genomics multitool for scientific discovery and conservation](https://www.nature.com/articles/s41586-020-2876-6)- Zoonomia Consortium 2020
* Software:
  * Orthofinder: [OrthoFinder: phylogenetic orthology inference for comparative genomics](https://link.springer.com/article/10.1186/s13059-019-1832-y) - Emms and Kelly 2019
  * MCScanX: [MCScanX: a toolkit for detection and evolutionary analysis of gene synteny and collinearity](https://academic.oup.com/nar/article/40/7/e49/1202057) - Wang et al 2012
  * GeneSpace: [GENESPACE tracks regions of interest and gene copy number variation across multiple genomes](https://elifesciences.org/articles/78526) - Lovell et al 2022
  * SyRI: [SyRI: finding genomic rearrangements and local sequence differences from whole-genome assemblies](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1911-0) - Goel et al 2019
  * Plotsr: [plotsr: visualizing structural similarities and rearrangements between multiple genomes](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1911-0] - Goel et al 2022
* [Test 3](https://docs.google.com/document/d/1E-tdL7H1pcb_eNfBi0nw-kM8cEHduloJCTd99XQeqCQ/edit?usp=sharing) - Due midnight Nov 3
* Lab: Long Reads IV - [[Comparing other genomes with Syri and RIdeogram]]
* [Class & Lab Recording](https://utk.instructuremedia.com/embed/d99df712-34d6-4826-b531-bf29ec1d7a8f)
* Screen
  * [Screen instructions](https://www.gnu.org/software/screen/manual/html_node/index.html) - the FULL docs
  * [Screen cheatsheet](https://gist.github.com/jctosta/af918e1618682638aa82) - one of many out there, more convenient for casual use

### Class 17. Tuesday, October 25, ISAAC (In person.)
* No Slides
* Lab: [[ISAAC Intro]]
* Recordings - [Part 1](https://utk.instructuremedia.com/embed/cbc07df2-4b15-4e01-93f3-d832de6457f8) and [Part2](https://utk.instructuremedia.com/embed/716696db-f7a3-4fbd-ab14-eb1753eee31b)
* [Lots more instructional videos from OIT](https://oit.utk.edu/hpsc/overview/workshop-recordings/)

### Class 18. Thursday, October 27, (No class. Work on Test 3. Consider attending PRC.) 
* ASSIGNMENT 3

### Class 19. Tuesday, November 1 (No class. Work on Test 3.)

### Class 20. Thursday, November 3, RNA I (In person.)
* Slides: [RNASeq Intro](https://docs.google.com/presentation/d/1dROizqBVwxJrB8RtyK0qsOFRnSy-t5Y2/edit?usp=sharing&ouid=117671002449312371819&rtpof=true&sd=true) 
* Lab: [[RNASeq I - QC, Mapping w/ STAR]]
* Readings
  * [RNA Sequencing Data: Hitchhiker’s Guide to Expression Analysis](https://www.annualreviews.org/doi/abs/10.1146/annurev-biodatasci-072018-021255) - Van den Berge 2019
  * [RNA sequencing: the teenage years](https://www.nature.com/articles/s41576-019-0150-2) - Stark et al 2019

### Class 21. Tuesday, November 8, RNA II (In person.)
* Slides: Project Design, GFF (Meg)
* Lab: RNASeq II - Salmon, tximport
* Readings
  * [Alignment and mapping methodology influence transcript abundance estimation](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-020-02151-8)- Srivastava et al 2020
  * [Differential analyses for RNA-seq: transcript-level estimates improve gene-level inferences](https://f1000research.com/articles/4-1521/v2)- Soneson et al 2016


### Class 22. Thursday, November 10, RNA III (In person.) 
* Slides: Normalization, Data Exploration (Meg) 
* Lab: RNASeq III - DESeq2, EdgeR

### Class 23. Tuesday, November 15, RNA IV (In person.)
* Slides: ABD3: Biological databases and types of data (Beant)
* Lab:  RNASeq IV - Functional enrichment

### Class 24. Thursday, November 17, FAIR I (Online Only. Consider attending PRC.)
* Slides: ABD4: Finding and obtaining data (Meg or recording)
* Lab: FAIR I

### Class 25. Tuesday, November 22, FAIR II (In person.) 
* Slides: ABD5: Submitting data, DMPs (Meg or recording) 
* Lab: FAIR II

### Thursday, November 24, No class. UTK Holiday. 

### Class 26. Tuesday, November 29, (No class. Work on Test 4.)
ASSIGNMENT 4

### Class 27. Thursday, December 1 (No class. Work on Test 4.)


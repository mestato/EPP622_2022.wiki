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


### Class 7. Thursday, September 15, Short Read Variation I (In person.) 
* Lecture: NGS Intro
  * [Slides](https://docs.google.com/presentation/d/1bsWqlUG8I8OXatGz49d3zsKJJzSJ47YbFsC0ahNPzEs/edit?usp=sharing)
  * Short YouTube Videos
    * [Illumina Sequencing By Synthesis](https://youtu.be/fCd6B5HRaZ8)
    * [MGI DNA Nanoball Sequencing](https://www.youtube.com/watch?v=xUVdJN0m38c)
    * [MGI CoolMPS](https://www.youtube.com/watch?v=0bqIBtMS3xw)
  * [A $100 genome? New DNA sequencers could be a ‘game changer’ for biology, medicine](https://www.science.org/content/article/100-genome-new-dna-sequencers-could-be-game-changer-biology-medicine) - Pennisi, News article, Science 6/15/22
* Trimming. (Ryan)
  * [Slides](https://docs.google.com/presentation/d/1Co2M061yhi37T20DA2JAZLRRBWsCWl0rpBNs5CmZ21Q/edit?usp=sharing)
  * [An Extensive Evaluation of Read Trimming Effects on Illumina NGS Data Analysis](https://journals.plos.org/plosone/article/authors?id=10.1371/journal.pone.0085024) - Del Fabbro et al 2013
  * [Trimming of sequence reads alters RNA-Seq gene expression estimates](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-016-0956-2) - Wiliams et al 2016
* [Slides: Ant data (Allyson)](https://drive.google.com/file/d/1hefCypJnRuTUE8Vob9ghvRnz4cODJX74/view?usp=sharing)
* [[Lab: DNA I - Read QC and trimming]]
* [Class and Lab Recording](https://utk.instructuremedia.com/embed/bd9efd86-512a-4df8-a4fe-b4970f86ffa1)

### Class 8. Tuesday, September 20, Short Read Variation II (In person.) 
* Read Mapping and SCP - [Slides](https://docs.google.com/presentation/d/1yudck9OB-04D8aGgRJEYsxPIZTobkuoPPT7NlIxcVyg/edit?usp=sharing)
  * [Technology dictates algorithms: recent developments in read alignment](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-021-02443-7) - Alser 2021
* [[Lab: DNA II - Read mapping and loops]]
* [Class & Lab Recording](https://utk.instructuremedia.com/embed/898e65be-5c05-41ff-b46c-19b85f97312f)

### Class 9. Thursday, September 22, Short Read Variation III (In person.) 
* Variant Calling- [Slides](https://docs.google.com/presentation/d/15GFUjBB0_KLy_hnn_IbnZyuQCuNUmxeJL77n4HeUc1g/edit?usp=sharing)  
* Lab: DNA III - [[GATK]]
* Resources
  * [More about the GATK pipeline we used in class](https://gatk.broadinstitute.org/hc/en-us/articles/360035535932-Germline-short-variant-discovery-SNPs-Indels-)
  * [More about HaplotypeCaller](https://gatk.broadinstitute.org/hc/en-us/articles/360035531412)
  * New option - [DeepVariant](https://github.com/google/deepvariant)
* [Class & Lab Recording](https://utk.instructuremedia.com/embed/21fb7271-d803-4efa-9ac4-6fab52495e0d)

### Class 10. Tuesday, September 27, Short Read Variation IV (In person.) 
* ABD2: FAIR and databases (Meg or recording)
* Lab: DNA IV - Finsh GATK and IGV, lab linked above
* [Lab Recording - Finish GATK and IGV](https://utk.instructuremedia.com/embed/2e64925e-df99-44ca-b5c4-79a389be2d8a)
* Reading
  * [Variant Review with the Integrative Genomics Viewer (Robinson et al. 2017)](https://aacrjournals.org/cancerres/article/77/21/e31/662624/Variant-Review-with-the-Integrative-Genomics)

### Class 11. Thursday, September 29 (No class. Work on Test 2. Consider attending PRC.) 
* ASSIGNMENT 2 
* Github Wiki How-to
  * [Creating a repo](https://docs.github.com/en/get-started/quickstart/create-a-repo)
  * [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
  * [Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

### Class 12. Tuesday, October 4 (No class. Work on Test 2.)

### Thursday, October 6 (No class. UTK Holiday.)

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
* Slides: Pangenomes (Meg)
* Lab: Long Reads III - [[Mapping, Structural Variants]]

### Class 16. Thursday, October 20, Long Reads IV (In person.) 
* Slides: Comparative Genomics (Meg)
* Lab: Long Reads IV - [[Comparing other genomes with Syri and RIdeogram]]

### Class 17. Tuesday, October 25, ISAAC (In person.)
* Slides: ISAAC (Meg)
* Lab: ISAAC

### Class 18. Thursday, October 27, (No class. Work on Test 3. Consider attending PRC.) 
* ASSIGNMENT 3

### Class 19. Tuesday, November 1 (No class. Work on Test 3.)

### Class 20. Thursday, November 3, RNA I (In person.)
* Slides: RNASeq 
* Lab: RNASeq I - QC, Mapping w/ STAR

### Class 21. Tuesday, November 8, RNA II (In person.)
* Slides: Project Design, GFF (Meg)
* Lab: RNASeq II - Salmon, tximport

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


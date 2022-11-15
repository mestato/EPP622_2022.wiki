Get files
```
scp -r isaac:/lustre/isaac/proj/UTK0208/rnaseq/analysis/mstaton1/3_salmon/\*quant .
```
You really only need quant.sf for each sample but this keeps directory structure in order which makes R code easier

Fix problem with "blomming"
```
 mv EarlyBlommingRep1_quant EarlyBloomingRep1_quant
```
Get gff3 file to build your transcript to gene conversion data:
```
scp -r isaac:/lustre/isaac/proj/UTK0208/rnaseq/raw_data/Ppersica_298_v2.1.gene_exons.gff3 .
```

Move over into R
```
# folder with counts file
setwd("/Users/margaretstaton/Desktop/PrunusDormancy/salmon")
#BiocManager::install("tximport")
library("tximport")
library("GenomicFeatures")
library( "DESeq2")
library("pheatmap")
library("RColorBrewer")
library("ggplot2")

##-------------------------------------------------
##------- get tx2gene
##-------------------------------------------------

txdb <- makeTxDbFromGFF("Ppersica_298_v2.1.gene_exons.gff3",
                "gff3",
                "Phytozome",
                "Prunus persica")
k <- keys(txdb, keytype = "TXNAME")
tx2gene <- select(txdb, k, "GENEID", "TXNAME")

##-------------------------------------------------
##------- import salmon counts
##-------------------------------------------------

files <- c("./EarlyBloomingRep1_quant/quant.sf", 
           "./EarlyBloomingRep2_quant/quant.sf",
           "./LateBloomingRep1_quant/quant.sf",
           "./LateBloomingRep2_quant/quant.sf")
txi <- tximport(files, type = "salmon", tx2gene=tx2gene, countsFromAbundance = "lengthScaledTPM")

# set up sample table
sampleFiles <- grep("Rep",list.files(),value=TRUE)
sampleGenotype <- sub("(.*ming).*","\\1",sampleFiles)
sampleName <- sub("(.*mingRep[0-9]+).*","\\1",sampleFiles)
sampleTable <- data.frame(sampleName = sampleName,
                          fileName = sampleFiles,
                          genotype = sampleGenotype)
sampleTable$genotype <- factor(sampleTable$genotype)

# then below...
dds <- DESeqDataSetFromTximport(txi, sampleTable, ~genotype)

##-------------------------------------------------
##--------- now we can get to deseq2, similar code as we used before for STAR
##-------------------------------------------------

##Prefiltering very lowly expressed reads, which will make everything else run faster

keep <- rowSums(counts(dds)) >= 10
dds <- dds[keep,]
dds
# Do the differential expression analysis (we'll learn more about this in the next lab, right now we just want the software to accept all the data so we can explore the data a bit).

dds <- DESeq(dds)
res <- results(dds)
res

# Check dispersion plot

plotDispEsts(dds)

#Now we actually need to transform the data again. From the vignette: "In order to test for differential expression, we operate on raw counts and use discrete distributions as described in the previous section on differential expression. However for other downstream analyses – e.g. for visualization or clustering – it might be useful to work with transformed versions of the count data."

# Lets go with rlog.

rld <- rlog(dds, blind=FALSE)

#Sample to sample distances

sampleDists <- dist(t(assay(rld)))
sampleDistMatrix <- as.matrix(sampleDists)
colors <- colorRampPalette( rev(brewer.pal(9, "Blues")) )(255)
pheatmap(sampleDistMatrix,
         clustering_distance_rows=sampleDists,
         clustering_distance_cols=sampleDists,
         col=colors)
#PCA

plotPCA(rld, intgroup=c("genotype"))

# Lets go back to investigating our results

summary(res)

# For easy access to the genes of interest, let's create a dataframe with only the genes with an adjusted p value less than 0.05.

res_sig <- as.data.frame(res[ which(res$padj < 0.05),])
head(res_sig)
dim(res_sig)

#Lets sort the dataframe so we can see the most significant genes:

res_sig <- res_sig[order(res_sig$padj),]

#To see the 10 most significant genes, we can do a head and request 10 lines:

head(res_sig, n=10)

#Add gene annotation
# You can add gene annotation to your data frame, making it easier to see what each gene is. You'll need to download the annotation file

# read annotation info file in
annotat <- read.csv("Ppersica_298_v2.1.annotation_info.txt", header = TRUE, comment.char = '', sep='\t')

# keep first row for each unique gene in locusName, removing transcript isoforms
annotat <- annotat[!duplicated(annotat[,2]),]
head(annotat)

# remove '.v2.1' in the gene name to match the locus name in the annotation file
rownames(res_sig) <- gsub('.v2.1','',rownames(res_sig))

# Merge annotation content to DEGs
res.anno <- merge(res_sig, annotat, by.x = "row.names", by.y = "locusName", all.x = TRUE, all.y = FALSE)
## write annotated results to table
write.table(res.anno, file="DEG_sig.txt", sep = "\t", row.names = F)









## set up a dataframe with our important information: filename, sample name, condition (in this case, genotype). Conditions need to be factors, not character type

sampleFiles <- grep("Rep",list.files(),value=TRUE)
sampleGenotype <- sub("(.*ming).*","\\1",sampleFiles)
sampleName <- sub("(.*mingRep[0-9]+).*","\\1",sampleFiles)
sampleTable <- data.frame(sampleName = sampleName,
                          fileName = sampleFiles,
                          genotype = sampleGenotype)
sampleTable$genotype <- factor(sampleTable$genotype)

## You could alternatively import a spreadsheet, again be sure experimental variables are factors
## sampleTable <- read.table("sampleTable.txt", header=TRUE, colClasses=c("character", "character", "factor"))

## import count data into a DESeqDataSet 
dds <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable, directory = '.', design = ~ genotype)
dds

##Prefiltering very lowly expressed reads, which will make everything else run faster

keep <- rowSums(counts(dds)) >= 10
dds <- dds[keep,]
dds
# Do the differential expression analysis (we'll learn more about this in the next lab, right now we just want the software to accept all the data so we can explore the data a bit).

dds <- DESeq(dds)
res <- results(dds)
res

# Check dispersion plot

plotDispEsts(dds)

#Now we actually need to transform the data again. From the vignette: "In order to test for differential expression, we operate on raw counts and use discrete distributions as described in the previous section on differential expression. However for other downstream analyses – e.g. for visualization or clustering – it might be useful to work with transformed versions of the count data."

# Lets go with rlog.

rld <- rlog(dds, blind=FALSE)

#Sample to sample distances

sampleDists <- dist(t(assay(rld)))
sampleDistMatrix <- as.matrix(sampleDists)
colors <- colorRampPalette( rev(brewer.pal(9, "Blues")) )(255)
pheatmap(sampleDistMatrix,
         clustering_distance_rows=sampleDists,
         clustering_distance_cols=sampleDists,
         col=colors)
#PCA

plotPCA(rld, intgroup=c("genotype"))

# Lets go back to investigating our results

summary(res)

# For easy access to the genes of interest, let's create a dataframe with only the genes with an adjusted p value less than 0.05.

res_sig <- as.data.frame(res[ which(res$padj < 0.05),])
head(res_sig)
dim(res_sig)

#Lets sort the dataframe so we can see the most significant genes:

res_sig <- res_sig[order(res_sig$padj),]

#To see the 10 most significant genes, we can do a head and request 10 lines:

head(res_sig, n=10)

#Add gene annotation
# You can add gene annotation to your data frame, making it easier to see what each gene is. You'll need to download the annotation file

# read annotation info file in
annotat <- read.csv("Ppersica_298_v2.1.annotation_info.txt", header = TRUE, comment.char = '', sep='\t')

# keep first row for each unique gene in locusName, removing transcript isoforms
annotat <- annotat[!duplicated(annotat[,2]),]
head(annotat)

# remove '.v2.1' in the gene name to match the locus name in the annotation file
rownames(res_sig) <- gsub('.v2.1','',rownames(res_sig))

# Merge annotation content to DEGs
res.anno <- merge(res_sig, annotat, by.x = "row.names", by.y = "locusName", all.x = TRUE, all.y = FALSE)
## write annotated results to table
write.table(res.anno, file="DEG_sig.txt", sep = "\t", row.names = F)
```
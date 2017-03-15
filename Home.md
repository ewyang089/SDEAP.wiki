**Welcome to the SDEAP wiki!**

Differential expression analysis without predefined biological conditions is critical to biological and clinical studies on population data. For example, it can be used to discover biomarkers to classify cancer samples into subtypes such that better diagnosis and therapy methods can be developed for each subtype, or individual cells into cell types.

Although several methods have been introduced recently for performing such differential expression analysis at the gene level, there is no method in the current literature for performing the analysis at the transcript level (i.e., differential transcript expression or DTE analysis). This document describes the installation and usage of the first DTE analysis method for population RNA-Seq data without predefined biological conditions, called SDEAP.

# Table of contents
  * [Installation](#installation)
  * [Usage](#usage)
  * [Output](#output)

# Installation

This software was developed on Linux and it has been tested with g++ 4.4.5. To install it, perform the following steps:

1. Install scikit-learn (http://scikit-learn.org/stable/).
   SDEAP has been tested with scikit-learn-0.16.1.
2. Install R.
3. Download SDEAP 0.1
    * From UCR: http://www.cs.ucr.edu/~yyang027/sdeap_0.1.tar.gz
    * From Github: `git clone https://github.com/ewyang089/SDEAP.git`
4. Extract the `tar.gz` archive: `$ tar zfxv sdeap_0.*.tar.gz`
5. After extracting the tar.gz file, users will find the two subdirectories `EXPR` and `MERGE`. Please, step into each directory and execute:

```bash
  $ make clean
  $ make
```

Afterwards, the `EXPR` and `MERGE` binary executable files will be created in the `EXPR` and `MERGE` directories, respectively.
  
# Usage

SDEAP is a differential transcript/gene expression analysis tools which identify informative expression features across the given samples. The expression feature can be read counts (the numbers of reads mapped to genes/exons), or the FPKMs of full-length/partial transcripts as described in the paper. To use SDEAP to conduct differential transcript expression (DTE) analysis on population RNA-Seq data, the user needs to (1) convert the input RNA-Seq samples to a table of normalized expression features, where every row represents an expression feature and every column is the expression profile of a sample, and then (2) run the pipeline of SDEAP on the input table for differential expressed features. In the input table, the ids of samples are given in the first row and the name of the expression features are listed in the first column. Every column (other than the first one) is the expression profile of samples and every row (other than the first one) represents the normalized numbers of reads mapped to a gene among all the samples. An example of the input table “normalized_mtx.txt” from single-cell Drop-Seq experiments is provided with the source codes. In the following tutorial, we will go through each step using this example file and demonstrate how we identify cell types using the predicted results by SDEAP. 

## 1.	Selecting informative expression features:

In this step, informative features (rows) in the input table are selected by the regression model as explained in our paper. There are two user-defined parameters. The first is the minimal fold-change rate of the observed CV2 value over the expected CV2 and the second is the minimal mean value of an informative feature. The input file is the given table of expression features and users must specify the name of the output file which contains the informative features. At the same time, the result of the regression based on the input instances of expression features are illustrated in an output PDF file, Rplot.pdf, as in Fig.1, where every data point is an expression feature, the X-axis is the log2(mean) values, the y-axis is the observed CV2 values, and the red regression line shows the expected CV2 values.

$Rscript  IF.r  <input_file> <output_file> <fold_chage_CV2> <mean>

<input_file> = the name of the input file 

<output_file> = the name of the output file

<fold_chage_CV2> = the cut-off value of the CV2 fold-change ratio
<mean> = the minimum of the mean values to be considered as an informative feature

Ex:
 $Rscript  IF.r  normalized_mtx.txt  if.txt  2  0.5


![Fig.1 The observed and expected CV2 values over mean values](http://www.cs.ucr.edu/~yyang027/reg.png)

 Fig.1 The observed and expected CV2 values over the mean values

## 2.	Clustering by the Dirichlet infinite mixture model

The instances of each informative feature are clustered by the Dirichlet infinite mixture model (DPMM_new.py) as illustrated in the paper. The input file is the selected informative features in the last step and the output file are the cluster labels for each instance. All instances with the same cluster label are in the same cluster. The python script is run by the following command line.

$ Python DPMM_new.py <informative_features> ifs.txt

<informative_features> = the file name of the informative features

EX:
Python DPMM_new.py ifs.txt

In this case, the cluster labels will be generated in the output file, “ifs.txt.cluster”, in the same directory of the input file.

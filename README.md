# Predicting splice-disrupting variants with machine learning

**Malik Abdullah Naeem** · NUST · Machine Learning Semester Project

Can a model trained on variants from many genes predict which single-base changes disrupt RNA splicing? I tested this on new sites in familiar exons, entirely unseen exons and entirely unseen genes.

The [MFASS study](https://pmc.ncbi.nlm.nih.gov/articles/PMC6599603/) labelled 1,050 of 27,733 variants (3.79%) as strongly disruptive. After mapping exons to genes, I retained 26,990 variants across 1,532 genes. Because positives were rare, I used average precision (AP) to compare how well models ranked disruptive variants.

## Results

Random forest led the five baseline classifiers. Adding a short DNA window around the variant improved ranking in all three tests. Adding splice junction windows helped further only for familiar exons.

| Test | DNA windows added to Set B | Mean tuned forest AP |
|---|---|---:|
| Familiar exons | Variant and both junctions | 0.3807 |
| Unseen exons | Variant only | 0.3491 |
| Unseen genes | Variant only | 0.2997 |

Set B combines six original features with five derived features describing the base change and its location. Each score averages five held-out splits. I used three-fold cross-validation within each training split to select tree depth and minimum leaf size.

## Running the notebooks in Google Colab

1. Save the [MFASS variant table](https://raw.githubusercontent.com/KosuriLab/MFASS/master/processed_data/snv/snv_data_clean.txt) as `snv_data_clean.txt` in `MyDrive/BRCA1_Splicing_Project/datasets/raw/`.
2. Start with notebook 01 for data exploration and 02 for logistic regression. A CPU runtime is sufficient.
3. Before notebook 03, run `exon_gene_mapping.ipynb` to create `results/MFASS/Gene_mapping/exon_to_gene.csv` under the same project folder.
4. Use notebook 03 for the classifier comparison, 09 (`All_Tests`) for ordered DNA windows and 10 for the tuned results above. Notebooks 13 and 15 report precision, recall and F1 at the selected cutoffs.

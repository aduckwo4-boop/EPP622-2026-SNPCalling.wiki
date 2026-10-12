## Step 6: Evaluation Against the Truth Set

### Commands

Link to the provided evaluate_snps_v4.py and truth_snps.vcf. Find the precision, recall and F1 for gently filtered and stringently filtered SNP sets.

Example of how to run evaluate_snps_v4.py:

```bash
python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls <yourvcffile> \
    --all-samples --tag strict --outdir outdir
```

```
mkdir -p 06_evaluate_snps
cd 06_evaluate_snps
ln -s ../check/evaluate_snps_v4.py .
ln -s ../check/truth_snps.vcf .
ln -s ../04_bcftools/all_samples.gentle.vcf.gz .
ln -s ../04_bcftools/all_samples.stringent.vcf.gz .
ln -s ../04_bcftools/all_samples.raw.vcf.gz .

python3 evaluate_snps_v4.py \
  --truth truth_snps.vcf \
  --calls all_samples.gentle.vcf.gz \
  --all-samples \
  --tag gentle \
  --outdir gentle_results

python3 evaluate_snps_v4.py \
  --truth truth_snps.vcf \
  --calls all_samples.stringent.vcf.gz \
  --all-samples \
  --tag stringent \
  --outdir stringent_results

python3 evaluate_snps_v4.py \
  --truth truth_snps.vcf \
  --calls all_samples.raw.vcf.gz \
  --all-samples \
  --tag raw \
  --outdir raw_results
```

## Directory structure

From `this folder` that holds all my analysis, here is the directory structure (paste the output of: `tree .`):

```
#output of tree command:
├── all_samples.gentle.vcf.gz -> ../04_bcftools/all_samples.gentle.vcf.gz
├── all_samples.raw.vcf.gz -> ../04_bcftools/all_samples.raw.vcf.gz
├── all_samples.stringent.vcf.gz -> ../04_bcftools/all_samples.stringent.vcf.gz
├── evaluate_snps_v4.py -> ../check/evaluate_snps_v4.py
├── gentle_results
│   ├── Sample_A_gentle_false_negatives.tsv
│   ├── Sample_A_gentle_false_positives.tsv
│   ├── Sample_A_gentle_genotype_confusion.tsv
│   ├── Sample_B_gentle_false_negatives.tsv
│   ├── Sample_B_gentle_false_positives.tsv
│   ├── Sample_B_gentle_genotype_confusion.tsv
│   ├── Sample_C_gentle_false_negatives.tsv
│   ├── Sample_C_gentle_false_positives.tsv
│   ├── Sample_C_gentle_genotype_confusion.tsv
│   ├── Sample_D_gentle_false_negatives.tsv
│   ├── Sample_D_gentle_false_positives.tsv
│   ├── Sample_D_gentle_genotype_confusion.tsv
│   └── summary_all_runs.tsv
├── raw_results
│   ├── Sample_A_raw_false_negatives.tsv
│   ├── Sample_A_raw_false_positives.tsv
│   ├── Sample_A_raw_genotype_confusion.tsv
│   ├── Sample_B_raw_false_negatives.tsv
│   ├── Sample_B_raw_false_positives.tsv
│   ├── Sample_B_raw_genotype_confusion.tsv
│   ├── Sample_C_raw_false_negatives.tsv
│   ├── Sample_C_raw_false_positives.tsv
│   ├── Sample_C_raw_genotype_confusion.tsv
│   ├── Sample_D_raw_false_negatives.tsv
│   ├── Sample_D_raw_false_positives.tsv
│   ├── Sample_D_raw_genotype_confusion.tsv
│   └── summary_all_runs.tsv
├── stringent_results
│   ├── Sample_A_stringent_false_negatives.tsv
│   ├── Sample_A_stringent_false_positives.tsv
│   ├── Sample_A_stringent_genotype_confusion.tsv
│   ├── Sample_B_stringent_false_negatives.tsv
│   ├── Sample_B_stringent_false_positives.tsv
│   ├── Sample_B_stringent_genotype_confusion.tsv
│   ├── Sample_C_stringent_false_negatives.tsv
│   ├── Sample_C_stringent_false_positives.tsv
│   ├── Sample_C_stringent_genotype_confusion.tsv
│   ├── Sample_D_stringent_false_negatives.tsv
│   ├── Sample_D_stringent_false_positives.tsv
│   ├── Sample_D_stringent_genotype_confusion.tsv
│   └── summary_all_runs.tsv
└── truth_snps.vcf -> ../check/truth_snps.vcf


```

### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw | 4,875 | 0 | 125 | 1.0000 | 0.9750 | 0.9873 |
| A | gentle | 4,864 | 0 | 136 | 1.0000 | 0.9728 | 0.9862 |
| A | strict | 4,772 | 0 | 228 | 1.0000 | 0.9544 | 0.9767 |
| B | raw | 4,422 | 23 | 578 | 0.9948 | 0.8844 | 0.9364 |
| B | gentle | 4,419 | 0 | 581 | 1.0000 | 0.8838 | 0.9383 |
| B | strict | 4,347 | 0 | 653 | 1.0000 | 0.8694 | 0.9301 |
| C | raw | 4,871 | 2 | 129 | 0.9996| 0.9742 | 0.9867 |
| C | gentle | 4,865 | 0 | 135 | 1.0000 | 0.9730 | 0.9863 |
| C | strict | 4,772 | 0 | 228 | 1.000 | 0.9544 | 0.9767 |
| D | raw | 4,859 | 15 | 141 | 0.9969 | 0.9718 | 0.9842 |
| D | gentle | 4,851 | 1 | 149 | 0.9998 | 0.9702 | 0.9848 |
| D | strict | 4,761 | 0 | 239 | 1.0000 | 0.9522 | 0.9755 |

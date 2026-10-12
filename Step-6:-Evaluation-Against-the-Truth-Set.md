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
```

### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw | \- | \- | \- | \- | \- | \- |
| A | gentle | \- | \- | \- | \- | \- | \- |
| A | strict | \- | \- | \- | \- | \- | \- |
| B | raw | \- | \- | \- | \- | \- | \- |
| B | gentle | \- | \- | \- | \- | \- | \- |
| B | strict | \- | \- | \- | \- | \- | \- |
| C | raw | \- | \- | \- | \- | \- | \- |
| C | gentle | \- | \- | \- | \- | \- | \- |
| C | strict | \- | \- | \- | \- | \- | \- |
| D | raw | \- | \- | \- | \- | \- | \- |
| D | gentle | \- | \- | \- | \- | \- | \- |
| D | strict | \- | \- | \- | \- | \- | \- |

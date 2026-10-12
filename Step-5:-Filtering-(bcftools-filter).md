## Step 5: Filtering (bcftools filter)

### Commands

I am going to try a gentle filtering and more stingent filtering. (WARNING: These are different filters than what we have seen in class.)

Gentle: exclude variants with a QUAL less than 20 or less than 5 total read depth across all samples.

Stringent: exclude variants with a QUAL less than 30 or less than 10 total read depth across all samples or a site level mapping quality (root mean square) of less than 40

```
bcftools view -h all_samples.raw.vcf.gz > header.txt
sed -i '/^##INFO=<ID=MQ,/s/Type=Integer/Type=Float/' header.txt
bcftools reheader \
  -h header.txt \
  -o all_samples.raw.fixed.vcf.gz \
  all_samples.raw.vcf.gz
```

```bash
#filtering gentle
bcftools filter \
  -e 'QUAL<20 || INFO/DP<5' \
  -Oz \
  -o all_samples.gentle.vcf.gz \
  all_samples.raw.fixed.vcf.gz

#filtering stringent
bcftools filter \
  -e 'QUAL<30 || INFO/DP<10 || INFO/MQ<40' \
  -Oz \
  -o all_samples.stringent.vcf.gz \
  all_samples.raw.fixed.vcf.gz
```

```bash
# bcftools stats on gentle
bcftools stats all_samples.gentle.vcf.gz > all_samples.gentle.stats.txt
# bcftools stats on stringent
```

### Results

bcftools stats report path and name for gentle filtering: `_______`

bcftools stats report path and name: for stringent filtering: `_______`

| VCF | number of SNPs |
| --- | --- |
| raw | 4920 |
| gentle | 4869 |
| stringent | 4774 |


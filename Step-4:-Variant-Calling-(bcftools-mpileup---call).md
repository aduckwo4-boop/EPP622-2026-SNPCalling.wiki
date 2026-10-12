## Step 4: Variant Calling (bcftools mpileup + call)

### Commands

Comments 

```
mkdir 04_bcftools
cd 04_bcftools
ln -s ../03_bwamem2/*bam > bam_list.txt
nano run_bcftools.sh
```

```
bcftools mpileup \
  -Ou \
  -q 5 \
  -b bam_list.txt \
  -f ../ref/sacCer3.fa \
  -a AD,ADF,ADR,DP,SP | \
bcftools call \
  -m \
  -v \
  -Oz \
  -o all_samples.raw.vcf.gz

bcftools stats all_samples.raw.vcf.gz > all_samples.raw.stats.txt
bcftools filter -i 'TYPE="snp" & INFO/MQ>=40 & FORMAT/DP>=10' -o all_samples.filteredMQ40DP10.vcf.gz all_samples.raw.vcf.gz
bcftools stats all_samples.filteredMQ40DP10.vcf.gz > all_samples.filteredMQ40DP10.stats.txt
```

```
ln -s ../ref
bash run_bcftools.sh
```

### Results

bcftools stats report path and name: `_______`

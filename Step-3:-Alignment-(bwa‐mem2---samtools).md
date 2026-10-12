## Step 3: Alignment (bwa-mem2 + samtools)

### Commands
Comments 

```
mkdir 03_bwamem2
cd 03_bwamem2
ln -s /lustre/isaac24/proj/UTK0505/aduckwo4/622_test2/ref
ln -s ../02_fastp/fastp_trimmed/*trimmed.fastq.gz .
nano run_bwa.sh
```

```

#!/bin/bash

# Loop over every trimmed R1 file
for R1 in *_R1.trimmed.fastq.gz
do
    R2="${R1/_R1/_R2}"

    # Extract sample name
    SAMPLE="${R1##*/}"
    SAMPLE="${SAMPLE%_R1.trimmed.fastq.gz}"

    echo "$R1"
    echo "$R2"
    echo "$SAMPLE"

    # Align reads and create sorted BAM
    bwa-mem2 mem \
        -t 2 \
        ref/sacCer3.fa \
        "$R1" \
        "$R2" \
    | samtools sort \
        -@ 2 \
        -o "$SAMPLE.sorted.bam" \
        -

    # Build BAM index
    samtools index "$SAMPLE.sorted.bam"

done

```

```
bash run_bwa.sh
nano run_sam.sh
```

```
set -euo pipefail

for bamfile in *.sorted.bam
do
    # Extract sample name
    SAMPLE="${bamfile%.sorted.bam}"

    echo "$SAMPLE"

    # Generate alignment statistics
    samtools stats -@ 2 "$bamfile" > "$SAMPLE.stats.txt"

    samtools flagstat -@ 2 "$bamfile" > "$SAMPLE.flagstat.txt"

    samtools coverage "$bamfile" > "$SAMPLE.coverage.txt"

done
```
```
bash run_sam.sh
multiqc .
cp multiqc_report.html multiqc_bam_report.html
scp aduckwo4@login1.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/aduckwo4/622_test2/03_bwamem2/multiqc_bam_report.html ~/Downloads/
```

### Results

MultiQC report path and name: `_______`

| Sample | % mapped | % properly paired | Mean depth |
| --- | --- | --- | --- |
| A | 100% | 100% | 20.0 x |
| B | 100% | 100% | 4.0 x |
| C | 100% | 100% | 16.4 x |
| D | 100% | 100% | 19.1 x|


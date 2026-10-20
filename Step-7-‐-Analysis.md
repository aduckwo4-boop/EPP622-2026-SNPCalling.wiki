## Assignment Analysis - Questions to answer

Minimum one paragraph each.

How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?
> The samples differed in both read count and sequencing quality, which affected SNP calling in different ways. Samples A, C, and D all started with 804,650 reads per file, while Sample B had only 160,930 reads per file, resulting in much lower sequencing coverage (approximately 4× compared to 20× for Sample A). In terms of read quality, Sample A had no major issues, Sample C had adapter contamination and poly G tails, and Sample D had lower overall sequencing quality. Sample C also lost some reads and read length during trimming, reducing its coverage to approximately 16.4×. Read count matters because higher coverage provides more evidence at each genomic position, making it easier to confidently identify SNPs. This was especially evident in Sample B, which had the lowest raw recall (0.8844) and missed 578 true SNPs. Read quality matters because sequencing errors and contamination can affect the accuracy of base calls and potentially lead to false positive SNPs. For example, Sample D had 15 false positives in its raw calls compared to none in Sample A. Overall, the results suggest that low coverage had a greater impact on SNP detection than the quality issues observed in the other samples, particularly since Sample C performed nearly as well as Sample A after trimming.



What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.
> Filtering can improve SNP calling by removing false positives, but it can also remove true SNPs, increasing the number of false negatives. In these results, gentle filtering generally improved precision while only slightly reducing recall, whereas stringent filtering removed more true SNPs and lowered F1 scores across all four samples. Sample A, which had no major quality issues, already had zero false positives in the raw calls, so filtering provided no benefit and instead increased false negatives from 125 to 228 with stringent filtering. Sample B, which had low coverage, had the lowest recall and the most false negatives even before filtering. Gentle filtering removed all 23 false positives while only losing three true positives, making it beneficial, but stringent filtering increased false negatives to 653. Sample C, which had adapter and poly-G contamination, performed similarly to Sample A after trimming, with only two false positives in the raw calls. Filtering removed those false positives but also removed true SNPs, slightly decreasing its F1 score. Sample D, which had lower sequencing quality, had 15 false positives in the raw calls, and gentle filtering reduced that number to one while only increasing false negatives from 141 to 149. This made gentle filtering beneficial for Sample D as well. Overall, filtering is useful when it removes a meaningful number of false positives without sacrificing too many true SNPs, particularly in samples with sequencing quality issues. However, it can be harmful when the original calls are already accurate or when stricter thresholds remove too many true variants. In this dataset, gentle filtering provided the best balance for Samples B and D, while raw calls performed best for Samples A and C.


Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.
>False Negative 1 — Sample B
Chromosome: NC_001133.9 (Chromosome I)
Position: 23,715
Expected SNP: A to G

<img width="994" height="516" alt="Screen Shot 2026-10-20 at 6 53 43 PM" src="https://github.com/user-attachments/assets/d2471886-cb2c-41ed-bfa7-ce8d5d26719d" />

>The evaluation identified a false negative at position 23,713 in Sample B, where the truth set contained an A-to-G SNP but the pipeline did not make a variant call. The JBrowse alignment showed relatively limited read coverage in this region, with no visible reads supporting the expected G allele at the SNP position. This suggests that insufficient sequencing coverage contributed to the missed call. Sample B had the lowest overall sequencing depth of the four samples, which likely made it more difficult to identify this variant.

>False Negative 2 — Sample A
Chromosome: NC_001133.9 (Chromosome I)
Position: 220,026
Expected SNP: T to C

<img width="988" height="358" alt="4170A16E-9791-43A6-B8DC-78E089ECD721" src="https://github.com/user-attachments/assets/5e9fe023-ffca-4949-b50c-18c027eec468" />


>The evaluation identified a false negative at position 220,026 in Sample A after stringent filtering. In JBrowse, there are numerous reads showing the alternate C allele at this position, indicating that the true SNP has strong support in the sequencing data. Despite this, the SNP was not identified in the stringent-filtered results. This suggests that the false negative may have resulted from the filtering process rather than a lack of sequencing coverage. The stringent filtering criteria could have removed a true SNP that failed one of the quality thresholds, even though the aligned reads supported the variant.

>False Negative 2 — Sample A
Chromosome: NC_001133.9 (Chromosome I)
Position: 220,026
Expected SNP: T to C
<img width="1242" height="633" alt="4170A16E-9791-43A6-B8DC-78E089ECD721_1_105_c" src="https://github.com/user-attachments/assets/747794d7-aed5-4b2b-ab39-f1f6eef7c28b" />

>The evaluation identified a false negative at position 220,026 in Sample A after stringent filtering. In JBrowse, there are numerous reads showing the alternate C allele at this position, indicating that the true SNP has strong support in the sequencing data. Despite this, the SNP was not identified in the stringent-filtered results. This suggests that the false negative may have resulted from the filtering process rather than a lack of sequencing coverage. The stringent filtering criteria could have removed a true SNP that failed one of the quality thresholds, even though the aligned reads supported the variant.


>False Positive 1 — Sample D
Chromosome: NC_001136.10 (Chromosome IV)
Position: 13,644
Called SNP: C to T

<img width="988" height="358" alt="Screen Shot 2026-10-20 at 6 58 11 PM" src="https://github.com/user-attachments/assets/eb919cdf-d84c-4585-a29f-7fdab6b3b228" />

>The pipeline identified a C to T SNP at position 13,644 in Sample D, but the evaluation classified it as a false positive. In JBrowse, I could see a T mismatch at this position, showing that the alternate allele was present in the aligned reads. However, the variant had a very low quality score of 3.9 and a reported depth of only 1. This suggests that the variant was called based on insufficient sequencing evidence, potentially reflecting a sequencing error rather than a true SNP. The limited read support and low variant quality likely contributed to the false positive call.

>False Positive 2 — Sample B
Chromosome: NC_001136.10 (Chromosome IV)
Position: 139,214
Called SNP: T to A

<img width="982" height="512" alt="Screen Shot 2026-10-20 at 7 00 57 PM" src="https://github.com/user-attachments/assets/becc0b83-8c3b-490f-b47f-fec936e38638" />


>The pipeline identified a T-to-A SNP at position 139,214 in Sample B, but the evaluation classified it as a false positive. In JBrowse, two reads showed the alternate A allele, while other reads supported the reference T allele. The variant had a low quality score and a reported depth of 6, indicating that the call was based on limited and inconsistent sequencing evidence. Since Sample B had low overall sequencing coverage, the small number of reads supporting the alternate allele may have caused the variant caller to incorrectly identify a SNP. This suggests that limited coverage and weak alternate allele support contributed to the false-positive call.

## AI Analysis - Pipeline Audit

This is an evaluation of the pipeline you generated at the beginning of the learning module. Provide full sentences and thoughtful rationale.

Model used: UT Verse AI Assistant

Date generated: 9/14/2026

Exact prompt: “Write a complete short read SNP
calling pipeline for a haploid fungal genome, starting from paired FASTQ and ending at a filtered VCF.”

Minimum one paragraph each.

Three things it got right.
> The AI generated pipeline got several important parts of SNP calling correct. First, it organized the workflow in a logical order, beginning with FastQC and MultiQC to assess read quality, followed by fastp for trimming, BWA for alignment, and variant calling. This was similar to the overall structure of the pipeline we used in class. Second, it included quality control at multiple stages rather than only checking the raw sequencing reads. For example, it recommended running FastQC again after trimming and using samtools flagstat and stats to evaluate alignment quality. This is important because quality issues can affect downstream results, so checking each step helps identify where problems might occur. Third, it included filtering after variant calling to remove potentially unreliable SNPs and used bcftools stats to summarize the final results. This was consistent with what we learned in class about evaluating variant calls rather than assuming every identified SNP is accurate. Overall, the AI correctly identified the major steps needed for SNP calling and included several useful quality control measures, even though some of its specific commands and filtering thresholds would need to be checked before using them.

Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.
> There were several parts of the AI-generated pipeline that I would want to understand better before using it. First, it included Picard tools to add read groups and mark duplicate reads, which we did not use in our class pipeline. I understand that duplicate reads can potentially affect variant calling, but I would want to know when these additional steps are necessary and how they might change the results. Second, the AI used GATK HaplotypeCaller instead of bcftools, which we used in class. I would want to understand the differences between these tools and whether one would be more appropriate for a particular dataset. Third, the AI recommended several filtering metrics that we did not use in class, including QD, FS, SOR, MQRankSum, and ReadPosRankSum. While I understand the general purpose of filtering, I would need to learn what each of these measures represents and how to determine appropriate thresholds before applying them. After seeing how stringent filtering affected our results in Test 2, I would be hesitant to use additional filtering criteria without understanding their potential effects on SNP accuracy.

How specifically would you assess the results of this pipeline for accuracy?
> I would assess the accuracy of the AI-generated pipeline using a similar approach to what we did in Test 2. First, I would examine the FastQC and MultiQC reports before and after trimming to determine whether sequencing quality improved and whether contamination was successfully removed. I would then use samtools statistics to evaluate alignment rates and sequencing depth to identify potential problems with mapping. After variant calling, I would use bcftools stats to examine the number and types of variants identified. Most importantly, I would compare the SNP calls against a known truth set, like the 5,000 SNPs provided in Test 2, to calculate precision, recall, and F1 scores. This would show how many true SNPs were correctly identified, how many false positives were reported, and how many true SNPs were missed. I would also compare results before and after filtering to determine whether the filtering improved accuracy or simply removed more true variants. If possible, I would examine questionable SNP positions in IGV to investigate whether errors were associated with low coverage, poor sequencing quality, or alignment issues. I think evaluating these different measures would provide a much better assessment of accuracy than simply looking at the total number of SNPs identified.

What did the labs teach you that turned out to matter for evaluating the AI-generated code?
> The labs helped me better understand what each step of the pipeline was actually doing and why it mattered for the final results. One of the biggest things I learned was the importance of checking the output at each stage instead of assuming that a command worked correctly just because it ran without an error. For example, we learned how to use FastQC and MultiQC to identify quality issues, how trimming can affect read length and coverage, and how to interpret alignment statistics. The bcftools filtering portion was especially useful because I learned the difference between including and excluding variants and how important the filtering expressions are. In Test 2, stringent filtering removed all false positives but also increased the number of false negatives, resulting in lower F1 scores for every sample. This showed me that applying stricter filtering criteria does not automatically produce better results. The labs also helped me recognize that the AI-generated pipeline included some commands and settings that would need to be checked before running. Without that experience, I probably would have been more likely to trust the code without questioning whether it was appropriate for the dataset.

What is the value of learning about a computational genomics task before using AI for it — or is there none?
> I think there is a lot of value in learning about a computational genomics task before using AI to complete it. AI can be useful for generating code, explaining commands, and helping troubleshoot errors, but it does not necessarily know which methods or settings are most appropriate for a particular dataset. For example, the AI generated pipeline provided a fairly complete workflow, but it also included additional tools and filtering criteria that I did not fully understand and would have needed to investigate before using. Working through the class labs helped me understand how read quality, coverage, alignment, and filtering can affect SNP calling, which made it easier to evaluate the AI-generated code instead of simply trusting it. I also learned that a pipeline can run successfully without necessarily producing accurate results. I think AI is a valuable tool for computational genomics, especially when learning unfamiliar commands or troubleshooting, but having a basic understanding of the methods is important for recognizing mistakes and validating the results. Ultimately, I would still use AI in the future, but I would want to understand what the code is doing and be able to explain and defend the decisions made throughout the analysis.


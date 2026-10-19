## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?
>> The samples differed in both read count and sequencing quality, which affected SNP calling in different ways. Samples A, C, and D all started with 804,650 reads per file, while Sample B had only 160,930 reads per file, resulting in much lower sequencing coverage (approximately 4× compared to 20× for Sample A). In terms of read quality, Sample A had no major issues, Sample C had adapter contamination and poly G tails, and Sample D had lower overall sequencing quality. Sample C also lost some reads and read length during trimming, reducing its coverage to approximately 16.4×. Read count matters because higher coverage provides more evidence at each genomic position, making it easier to confidently identify SNPs. This was especially evident in Sample B, which had the lowest raw recall (0.8844) and missed 578 true SNPs. Read quality matters because sequencing errors and contamination can affect the accuracy of base calls and potentially lead to false positive SNPs. For example, Sample D had 15 false positives in its raw calls compared to none in Sample A. Overall, the results suggest that low coverage had a greater impact on SNP detection than the quality issues observed in the other samples, particularly since Sample C performed nearly as well as Sample A after trimming.

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.
>> Filtering can improve SNP calling by removing false positives, but it can also remove true SNPs, increasing the number of false negatives. In these results, gentle filtering generally improved precision while only slightly reducing recall, whereas stringent filtering removed more true SNPs and lowered F1 scores across all four samples. Sample A, which had no major quality issues, already had zero false positives in the raw calls, so filtering provided no benefit and instead increased false negatives from 125 to 228 with stringent filtering. Sample B, which had low coverage, had the lowest recall and the most false negatives even before filtering. Gentle filtering removed all 23 false positives while only losing three true positives, making it beneficial, but stringent filtering increased false negatives to 653. Sample C, which had adapter and poly-G contamination, performed similarly to Sample A after trimming, with only two false positives in the raw calls. Filtering removed those false positives but also removed true SNPs, slightly decreasing its F1 score. Sample D, which had lower sequencing quality, had 15 false positives in the raw calls, and gentle filtering reduced that number to one while only increasing false negatives from 141 to 149. This made gentle filtering beneficial for Sample D as well. Overall, filtering is useful when it removes a meaningful number of false positives without sacrificing too many true SNPs, particularly in samples with sequencing quality issues. However, it can be harmful when the original calls are already accurate or when stricter thresholds remove too many true variants. In this dataset, gentle filtering provided the best balance for Samples B and D, while raw calls performed best for Samples A and C.




> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

## AI Analysis - Pipeline Audit

This is an evaluation of the pipeline you generated at the beginning of the learning module. Provide full sentences and thoughtful rationale.

Model used:

Date generated:

Exact prompt:

Minimum one paragraph each.

> Three things it got right.

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.

> How specifically would you assess the results of this pipeline for accuracy?

> What did the labs teach you that turned out to matter for evaluating the AI-generated code?

> What is the value of learning about a computational genomics task before using AI for it — or is there none?


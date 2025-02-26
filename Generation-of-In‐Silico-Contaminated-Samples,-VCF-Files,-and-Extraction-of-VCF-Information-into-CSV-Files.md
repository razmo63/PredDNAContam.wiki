**The image below illustrates how the in-silico samples were generated, following the steps described in the pipeline**

<img width="550" alt="image" src="https://github.com/user-attachments/assets/336bcae6-c5fb-49e0-8ead-c1e192622a30" />


**Scripts:**
* [run_extract_chr2.sh](https://github.com/razmo63/PredDNAContam/tree/main/scripts/in_silico_samples/run_extract_chr2.sh): Extracts chromosome 2 from Cram files (all 30 initial samples).
* [run_count_reads.sh](https://github.com/razmo63/PredDNAContam/tree/main/scripts/in_silico_samples/run_count_reads.sh): Counts the number of reads in each sample.
* [generate_samples.sh](https://github.com/razmo63/PredDNAContam/tree/main/scripts/in_silico_samples/generate_samples.sh): The main script that generates in-silico BAM files
* [run_generate_samples.sh](https://github.com/razmo63/PredDNAContam/tree/main/scripts/in_silico_samples/run_generate_samples.sh): A SLURM job script that runs generate_samples.sh and schedules the generation of contaminated samples across various contamination levels.


**VCF Files Generation:**

* Once the contaminated samples are generated, the next step involves creating Variant Call Format (VCF) files that store variant information for each sample.

    * [run_generate_VCF_files.sh](https://github.com/razmo63/PredDNAContam/tree/main/scripts/in_silico_samples/run_generate_VCF_files.sh): Uses the HaplotypeCaller from GATK to generate VCF files, which store variant information for each sample.

* Extracting Key fields, calculating variant allele frequency (VAF), and plotting VAF distribution for heterozygous sites::

    * [extract_vcf_info.py](https://github.com/razmo63/PredDNAContam/tree/main/scripts/in_silico_samples/extract_vcf_info.py): Extracts key variant fields (CHROM, POS, REF, ALT, GT, GQ, DP, AF), calculates the Variant Allele Frequency (VAF), and outputs the data as a CSV file. It also plots the VAF distribution for heterozygous sites.

    * [run_vcf_to_csv_with_vaf.sh](https://github.com/razmo63/PredDNAContam/tree/main/scripts/in_silico_samples/run_vcf_to_csv_with_vaf.sh): Runs extract_vcf_info.py.

**1. Dcon: [run_dcon.sh](https://github.com/razmo63/PredDNAContam/blob/main/scripts/run_dcon.sh)**

**-Method:**
* Uses BAM & VCF files to identify SNPs
* Calculates allele frequencies and filters out low-quality reads
* Estimates contamination using Maximum Likelihood Estimation (MLE)

**-Time for Detection:**
* Approximately 14 hours

**-Result:** ❌
* Dcon was tested on 5 non-contaminated patient samples.
* 4 samples showed 50% contamination, and 1 showed 23% contamination

**2. Haplocheck: [run_haplocheck.sh](https://github.com/razmo63/PredDNAContam/blob/main/scripts/run_haplocheck.sh)**

**-Method**
* use VCF file as input
* Finds haplotypes in mtDNA 
* Compares haplotypes to a reference database
* Uses patterns & MLE to detect contamination

**-Time for Detection:**
* Approximately 10 minutes

**Result:** ⚠️
Haplocheck mainly focuses on mitochondrial DNA. It doesn’t do a great job with within-family contamination. If a variant is only in one person, the others just show dots, meaning missing data, and Haplocheck struggles to analyze it properly.

**3. VerifyBamID: [run_verifyBamID.sh](https://github.com/razmo63/PredDNAContam/tree/main/scripts/verifyBamID/biological_samples)**

**-Method**
* Input files:
  * BAM or CRAM file
  * SVD results (UD, BED, Mean files) from a reference dataset
  * Reference genome
* Uses BAM/CRAM files to identify SNPs
* Calculates allele frequencies using SVD results
* Estimates contamination with Maximum Likelihood Estimation (MLE)
* Compares sample data to reference genome to estimate contamination

**-Time for Detection:**
* 2 to 3 minutes

**-Result:** ✅
Tested on 400 biological samples known to be uncontaminated, and VerifyBamID results confirmed that all of the samples had 0% contamination 


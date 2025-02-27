PredDNAContam is a machine-learning tool designed to estimate within-species DNA contamination in genomic data. It processes input data in CSV format, where each file contains genomic features like genotype quality (GQ), depth of coverage (DP), allele frequency (AF), and variant allele frequency (VAF). 

Each sample in the data has a different contamination level ranging from 0% to 45%, which is used as the label during training. The model learns to recognize patterns in the features (GQ, DP, AF, VAF) for each contamination level. By learning from this data, the model is able to predict the contamination level of new samples.

For those interested in seeing the full details of how the model is trained, you can check out the script used to train PredDNAContam [here] (https://github.com/razmo63/PredDNAContam/tree/main/scripts/PredDNAContam).

This page aims to demonstrate how the analyses in our article were run (using this pipeline). 

## Locating the data 

We used two sources of phased genetic data for our analyses:

1) SGDP: [found here]
2) HGDP

We will start with the SGDP data. We will create the relevant folder for the analysis by simply downloading the data and renaming the files:

```sh
git clone https://github.com/Chris1221/ancient_african_admixture.git
cd ancient_african_admixture/pipelines/real_data

# Make a directory for the SGDP
mkdir SGDP 
cd SGDP
wget --no-parent --no-directories -r https://sharehost.hms.harvard.edu/genetics/reich_lab/sgdp/phased_data.knownbugs.not_recommended.please_use_newer_dataset_instead/PS3_multisample_public/

# Get rid of hanging index files
rm index.html*

# Rename the phased haplotypes 
for CHROM in `seq 1 22`; do
    mv cteam_extended.v4.PS3_phase.public.chr${CHROM}.vcf.gz chr${CHROM}.vcf.gz
    mv cteam_extended.v4.PS3_phase.public.chr${CHROM}.vcf.gz.csi chr${CHROM}.vcf.gz.csi
done

# Download mask files into a mask subdirectory
mkdir -p mask; cd mask
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/supporting/accessible_genome_masks/20140520.strict_mask.autosomes.bed

# Split the mask by chromosome 
python <<EOF
import pandas as pd 

all_autosomes = pd.read_table("20140520.strict_mask.autosomes.bed", header = None)
all_autosomes.columns = ["CHR", "START", "STOP", "MASK"]

for chrom, chrom_df in all_autosomes.groupby("CHR"):
    chrom_df.to_csv(f"{chrom}.bed.gz", sep = "\t", index = False, header = False)
EOF
```

All of the included pipelines use the idea of an "analysis" file to describe configuration options. We can create a simple example to run: 

`analyses/test_new.json` looks like: 

```json
{
	"name": "test",
	"description": "A run with lower initial migration.",
	"source": {
		"S_French-1": "SGDP"},
	"sink" : { 
		"S_Yoruba-1": "SGDP"},
	"sink_segs" : { 
		"S_Yoruba-1": "SGDP"},
	"Np": 10,
	"EM": 2,
	"seed": 1,
	"replicates": 1
}
```


# NanoFG
NanoFG is a fusion detection pipeline made for Oxford Nanopore Sequencing data. NanoFG uses the ENSEMBL database to find structural variations (SVs) that produce fusions between two genes. It remaps these SVs using LAST to increase the breakpoint accuracy and reports fusions. It produces a default of 4 output files:
- .vcf file containing all candidate fusion genes
- .txt file containing information on all correct fusion genes
- .pdf file containing a visual overview of the detected fusion genes
- .primers text file containing primers for fusion validation

# Required tools
Samtools &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://samtools.sourceforge.net/

Minimap2 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; https://github.com/lh3/minimap2 (Only if using fastq as input)

Wtdbg2 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; https://github.com/ruanjue/wtdbg2 (Only if consensus creation (-cc) is activated)

LAST &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://last.cbrc.jp/doc/last.html

NanoSV (1.2.4) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; https://github.com/mroosmalen/nanosv

# Installation
1. Download [NanoFG](https://github.com/SdeBlank/NanoFG) from github
2. From the NanoFG directory, run:
```
virtualenv venv -p </path/to/python>
. venv/bin/activate
pip install -r requirements.txt
```
# How to run
```
bash NanoFG.sh -f </path/to/fastq> [-n sample_name ] [-s selection] [-cc] [-df] [-dc]
```
or
```
bash NanoFG.sh -b </path/to/bam> [-v </path/to/vcf>] [-n sample_name ] [-s selection] [-cc] [-df] [-dc]
```
# Main parameters

### REQUIRED

---

**-f|--fastq**

Path to fastq

### or

**-b|--bam**

Path to bamfile

---

### OPTIONAL

---

**-v|--vcf**

Path to vcf

---

**-n|--name**

Name of the sample to give to output files

---

**-s|--selection**

Regions to select from the bamfiles (separated by ',')

Accepted formats:
- Direct region (e.g. 17:7565097-7590856 )
- Ensembl identifier (e.g. ENSG00000141510)
- Common gene name (e.g. TP53)

---

**-cc|--consensus_calling**

Creates a consensus of all supporting reads for a breakpoint before calling fusions. Increases the accuracy of breakpoint detection, which is especially important for exon-exon fusions. Only activate if there is sufficient coverage to create a consensus.

---

**-df|--dont_filter**

When activated, NanoFG does not filter breakpoints before and during its steps.

---

**-dc|--dont_clean**

When activated, NanoFG does not remove any intermediate files created during its process. Important if you want to keep the consensus sequences of the fusion gene after running NanoFG.







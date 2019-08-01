# NanoFG
NanoFG is a fusion detection pipeline made for Oxford Nanopore Sequencing data. NanoFG uses the ENSEMBL database to find structural variations (SVs) that produce fusions between two genes. It remaps these SVs using LAST to increase the breakpoint accuracy and reports fusions. It produces a default of 4 output files:
- .vcf file containing all candidate fusion genes
- .txt file containing information on all correct fusion genes
- .pdf file containing a visual overview of the detected fusion genes
- .primers text file containing primers for fusion validation

# Required tools
#### Samtools (1.7) - http://samtools.sourceforge.net/

#### Minimap2 (2.6) - https://github.com/lh3/minimap2 

#### Wtdbg2 (2.2) - https://github.com/ruanjue/wtdbg2 

#### LAST (921) - http://last.cbrc.jp/doc/last.html

#### NanoSV (1.2.4) - https://github.com/mroosmalen/nanosv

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

# Steps

#### 1. Minimap2 mapping

Mapping of the reads in the fastq file using default settings '-x map-ont -a --MD'

#### opt. Region selection

Selection of regions from BAM file with samtools if parameter **-s|--selection** is given

First, 'samtools -L region_bedfile BAM'  is used to select all read names that span a certain region. These read names are then used to select all reads (primary and supplementary alignments) that are partly located in the selected region using 'samtools view BAM | grep -f file_with_read_names'.

#### 2. SV calling (NanoSV or Sniffles)

By default, NanoSV is used to detect SVs from the minimap2 mapped reads. It uses 

#### 3. Fusion candidate extraction

Using the .vcf file created by NanoSV, the ENSEMBL database is used to annotate all breakpoints with genes the are located in. If a breakpoint overlap with 2 different genes, it is flagged as a possible fusion gene. Using pysam, all reads that support the breakpoint are extracted.

#### opt. Consensus calling

Perform consensus calling on the extracted read for every SV if parameter **-cc|--consensus_calling** is given

Consensus calling is done by wtdbg2 using the parameters '-x ont -g 3g'

#### 4. LAST mapping

All extracted reads are mapped with LAST, as LAST produces a more accurate breakpoint position than minimap2. 

#### SV calling (NanoSV)

SV calling is performed by NanoSV.

#### Checking the candidate fusion genes and adding additional flags

We first link breakpoints that are on the same read to produce a representation of that area of the genome. If the intermediate small SVs are smaller than 1 kb, we link the first and last SV in the read as a separate SV, giving the possibility to find a complex fusion gene. After this step we check if any SV can produce a correct fusion and flag them by using information of ENSEMBL and NanoSV and produce a pdf overview of all the fusions in the sample.

#### Producing output

NanoFG produces a default of 4 output files:
- .vcf file containing all candidate fusion genes
- .txt file containing information on all correct fusion genes
- .pdf file containing a visual overview of the detected fusion genes
- .primers text file containing primers for fusion validation


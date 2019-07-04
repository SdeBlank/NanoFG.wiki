# NanoFG
NanoFG is a fusion detection pipeline made for Oxford Nanopore Sequencing data. NanoFG uses the ENSEMBL database to find structural variations (SVs) that produce fusions between two genes. It remaps these SVs using LAST to increase the breakpoint accuracy and reports fusions in the vcf and produces a visual overview of the fusion and possibly affected protein domains.

# Required tools
Samtools &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://samtools.sourceforge.net/

Wtdbg2 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; https://github.com/ruanjue/wtdbg2

NanoSV &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; https://github.com/mroosmalen/nanosv

# Installation
1. Download [NanoFG](https://github.com/SdeBlank/NanoFG) from github
2. Located in the NanoFG directory, run:
```
virtualenv venv -p </path/to/python>
. venv/bin/activate
pip install -r requirements.txt
```
# How to run
```
bash NanoFG.sh -b BAM [-v VCF] [-s SELECTION] [-cc] [-df] [-dc]
```
# Parameters


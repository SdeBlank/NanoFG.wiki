# NanoFG
NanoFG is a fusion detection pipeline made for Oxford Nanopore Sequencing data. NanoFG uses the ENSEMBL database to find structural variations (SVs) that produce fusions between two genes. It remaps these SVs using LAST to increase the breakpoint accuracy and reports fusions in the vcf and produces a visual overview of the fusion and possibly affected protein domains.

# Installation
1. Download the [NanoFG diorectory](https://github.com/SdeBlank/NanoFG)
2. Located in the NanoFG directory, run:

`virtualenv venv -p </path/to/python> 

. venv/bin/activate

pip install -r requirements.txt
`


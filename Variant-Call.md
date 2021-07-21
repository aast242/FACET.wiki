# Module Overview
the `vc` module takes a VCF file and a genome file as input. It performs a genome self-comparison using BLASTn 
(or takes an outfile) and utilizes those alignments to identify variants that are called in repetitive regions
of the genome. Any SNP call in a repetitive region is considered false.

Usage: `FACET vc <snps.vcf> <genome.fasta> [options]`

Acceptable Module Aliases: `vc`, `vcf`, `v`

### **_IMPORTANT:_**
FACET does not perform any filtering other than determining whether provided SNPs are in repetitive regions
of the genome.
This module follows one of the basic tenants of computational biology: crap in, crap out. If the VCF file 
provided to FACET contains poor quality SNPs, the SNPs that FACET determines are in unique regions will also be poor 
quality!


# Positional Arguments
### `vcf_file`
A VCF file containing SNPs called by aligning reads to a genome.

### `genome`
This is a FASTA file of the reference genome that reads were aligned to when generating the VCF file.


# Optional arguments
### `--help`\\`-h`
Prints a help message with brief descriptions of each option and exits the program

### `--outfile <str>`
If the user has a BLASTn/FACET output file that they would like to define repetitive regions with, they can provide a
file using this option. The outfmt option must match the outfmt of the provided outfile!

### `--outfmt <str>`
This option allow users to specify an outformat for CSV files. This option functions similarly to BLASTn's 
`-outfmt` flag (see more [here](https://www.metagenomics.wiki/tools/blast/blastn-output-format-6)). Any outfmt can be 
used in any order as long as it contains the necessary flags for FACET to run (see `--outfmt facet` below). 
The two pre-defined outfmts are `facet` and `6`

Specifying `--outfmt 6` in FACET is the same as specifying `-outfmt 6` in BLASTn

Specifying `--outfmt facet` in FACET (this is the default behavior) is the same as specifying
`-outfmt "6 sseqid sstart send qseqid qstart qend sstrand pident"` in BLASTn 

If the user is defining a custom outfmt, the flag is used like so:
`--outfmt "6 sseqid sstart send qseqid qstart qend"`. The quotation marks and 6 must be present for FACET to properly
interpret the outfmt string!

### `--force`
By default, FACET exits if running the given command will overwrite existing user files. 
Using this flag forces the program to overwrite those files.

### `--cov_depth <int> [default: 2]`
The depth of coverage needed for a base to be considered repetitive. Any base that has a coverage >= the provided value
will be considered a repetitive region of the genome. Any SNPs called in these repetitive regions will be considered 
false. The default value is 2 because a self-comparison will always generate an alignment that covers each contig
(from the contig having an exact match to itself). 

Some important notes:
* If you are trying to define **_known_** repetitive elements in a genome (e.g., searching a genome for known repetitive
  elements using FACET and using the resulting CSV file as an input), this value should be set to **1**.
* If the genome you are performing a self-comparison with is diploid, this value should be set to **3**, as a chromosome
  will align to itself and its homologous chromosome
  
### `--num_threads <int> [default: 2]`
The number of threads used for the BLASTn process.  This flag is the same as BLASTn's `-num_threads` option. 
Speeds up BLASTn searches by using more CPUs 

### `--evalue <float> [default: 1e-15]`
Sets the evalue cutoff for BLASTn alignment consideration.
Any alignments with an evalue <= this value will be considered by FACET.

### `--overwritedb`
FACET's default behavior is to create a database using the subject FASTA file. 
If a database with the same name is present, FACET will not overwrite it unless this option is specified. 
This reduces the number of times FACET has to create a database and decreases runtime in future runs.

### `--verbose`\\`-v`
Prints more information to stdout while FACET is running

### `--rplot`\\`-r`
Generates a tab-separated file with statistics about RIP, BLASTn coverage, and VCF coverage in a sliding window for each
chromosome in the genome. This file can be loaded into R to generate a plot comparing RIP density 
and BLASTn/VCF coverage.
#### _IMPORTANT:_
This option **_requires_** the input VCF file to the `AD` (allele depth) format flag.
Only SNPs with no alignments that agree with the reference allele are considered for rplot windows.

### `--rp_window_size <int> [default: 20]`
Modifies the window size of the sliding window used to generate rplot statistics

### `--rp_step_size <int> [default: 2]`
Modifies the number of SNPs the rplot sliding window moves after generating statistics for a given window
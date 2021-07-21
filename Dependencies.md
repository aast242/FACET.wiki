## *BLASTn*
FACET runs off a BLAST base for most of its modules (with the exception of the outfile module).
As such, it requires BLAST+ to be installed and reachable in the PATH.

Using `apt-get install ncbi-blast+` installs an older version, so BLAST+ should be installed from
[NCBI's website](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)


## *BioPython*
FACET uses BioPython for interpreting FASTA files. BioPython can be found [here](https://biopython.org/wiki/Download)
and can also be easily installed by using the command:

`pip install biopython`

If you already have BioPython installed it can be updated to the latest version by using the command:

`pip install biopython --upgrade`


## *Samtools*
FACET uses samtools to convert SAM files to BAM files and generate BAM index files (.bai)

The github page for samtools can be found [here](https://github.com/samtools/samtools) 
and the software can also be easily installed by running the following command:

`apt-get install samtools`
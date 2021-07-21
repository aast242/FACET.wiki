# Searching a fungal genome using the outfile module
The files used to perform this example can be found in `bin/examples/`

All example commands assume the subject and query files are in the same directory.

### Inputs
* Our subject file will be `LpKY97.fasta`
  * This is a fungal genome which has been resolved to the chromosome level. It can also be downloaded 
    [here](https://www.ncbi.nlm.nih.gov/assembly/GCA_012272995.1/).
* Our query file will be `MoTeRs_MAGGY.fasta`
  * This file contains the sequences of the `MoTeR1`, `MoTeR2`, and `MAGGY` transposable elements
    
### The Goal
Our goal in this example is to generate a CSV file containing non-redundant locations of `MoTeR` and `MAGGY`
transposable elements in the LpKY97 genome using FACET's outfile module. 

### The Command
To search the LpKY97 genome for MoTeR and MAGGY elements using the outfile module, we first need to generate an outfile!
The following BLASTn command could be used to generate a raw output file:

~~~
blastn -subject LpKY97.fasta -query MoTeRs_MAGGY.fasta -outfmt 6 -out LpKY97_MoTeRs_MAGGY.out
~~~

This will generate an output file called `LpKY97_MoTeRs_MAGGY.out` which we can now feed into FACET. 
It should be noted that any command could be used to generate a BLASTn output file,
so long as the final output contains tab-separated alignment information.

Now that we have an output file, we can run FACET using the following command (note the `--outfmt 6` flag!):
~~~
FACET outfile LpKY97_MoTeRs_MAGGY.out LpKY97.fasta MoTeRs_MAGGY.fasta -v --outfmt 6
~~~

FACET will then clean up the BLASTn output file and generate a file containing non-redundant alignments.
Because we used the verbose flag (`-v`), information about what FACET is doing will be printed to the stdout.
That information should look something like this:

[[facet_outfile_example.png]]

#### _NOTE:_
If you've looked at the other examples, you may have noticed that the outfile module retained more alignments than
the database/db-free modules (148 in db/dbf vs 151 in outfile)

This occured because we ran the BLASTn command without specifying an evalue cutoff.
When we fed the outfile into FACET, we also did not specify an evalue cutoff. 
Because there was no evalue filtering, 3 additional alignments with evalues > 1e-15 made it into the final output of
the outfile module. These alignments were automatically filtered out in the db/dbf modules.

### The Output
Once FACET has finished (this should take less than five seconds), there will be a new directory present in 
`bin/examples/`! This contains the output. Let's take a peek at it:

[[facet_outfile_example_file.png]]

We can see right away that there are truncated MoTeR elements and a few full-length MAGGY elements! 
If the user wants other file formats, these can be output using various flags 
(e.g., `-b` for a BAM file, `-g` for a GFF file, etc.)
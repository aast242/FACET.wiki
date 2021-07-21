# Searching a fungal genome using the database-free module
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
transposable elements in the LpKY97 genome using FACET's database-free module. 

### The Command
To search the LpKY97 genome for MoTeR and MAGGY elements using the dbf module, 
the following FACET command should be used: 

~~~
FACET dbf LpKY97.fasta MoTeRs_MAGGY.fasta -v
~~~

FACET will then use `LpKY97.fasta` as the subject and search it using `MoTeRs_MAGGY.fasta` as the query.
Because we used the verbose flag (`-v`), information about what FACET is doing will be printed to the stdout.
That information should look something like this:

[[/images/facet_dbf_example.png]]

### The Output
Once FACET has finished (this should take less than five seconds), there will be a new directory present in 
`bin/examples/`! This contains the output. Let's take a peek at it:

[[/images/facet_db_example_file.png]]

We can see right away that there are truncated MoTeR elements and a few full-length MAGGY elements! 
If the user wants other file formats, these can be output using various flags 
(e.g., `-b` for a BAM file, `-g` for a GFF file, etc.)

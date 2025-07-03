# What is <code style="color : red">Some Name</code>
SN is a template for creating your own bioinformatics workflows to be used with High Performance Computing (HPC). 
Currently, more and more research in biological fields is being done in silico rather than experimentally. Therefore it is extremely important for workflows to have a system for consolidation and management, to ensure reproducibility.

# What problem does SN solve?
Although there are other methods for creating workflows, such as Nextflow and Snakemake, 🟧 they still require the user of a workflow to have some familiarity with the command line and it is difficult for HPC beginners to tailor the scripts or run them.🟧
Additionally, even for practiced command line users, Nextflow and Snakemake require learning new domain-specific languages (DSLs) based on Groovy and Python respectively.

# How does SN solve these problems?
SN generates a simple Urwid Console User Interface (CUI) so that the user of your workflow never needs to use the command line to run scripts, change their command parameters, or view/cancel running jobs.
Additionally, SN is very simple to use, and only requires that you have a basic understanding of the Linux command line. 
While it’s true that Nextflow and Snakemake may have more options for customization, 🟧 most users do not require all of these complex options, and only require some simple method of workflow management. This is where SN comes in.🟧 
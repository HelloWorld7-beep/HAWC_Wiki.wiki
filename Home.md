**Welcome to the 'Some Name (SN)' wiki!**

# What is `Some Name (SN)`
SN is a template and toolkit for building your own bioinformatics workflows to be used with High Performance Computing (HPC) systems.  
As more biological research shifts to computational (in silico) methods rather than experimental work, it's increasingly important to have organized, reproducible workflows.

# What problem does SN solve?
While there are established workflow managers like Nextflow and Snakemake, these tools generally require users to be comfortable with the Linux command line and can be challenging for HPC beginners to adapt or run.  
Additionally, even experienced command-line users must learn new domain-specific languages (DSLs), such as Groovy for Nextflow and Python for Snakemake in order to fully utilize these tools.

# How does SN solve these problems?
SN generates a simple Urwid Console User Interface (CUI) so that the user of your workflow never needs to use the command line to run scripts, change their command parameters, or view/cancel running jobs.
Additionally, SN is very simple to use, and only requires that you have a basic understanding of the Linux command line. 
While it's true that Nextflow and Snakemake may have more options for customization, most users do not require all of these complex options, and only require some simple method of workflow management. This is where SN comes in.
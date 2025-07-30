# How to Use SFTP

SFTP (Secure File Transfer Protocol) is a secure method for transferring files between computers. In this workflow, you will need to use SFTP to transfer files from your local computer to Anvil, or to whichever HPC cluster you are using.

## Steps:

1. Open your command line interface (Terminal, Command Prompt, etc.).
2. Connect to your HPC cluster using SFTP. For example:
   ```
   sftp x-username@anvil.rcac.purdue.edu
   ```
   Replace `x-username` and the address with your actual username and the address of your HPC cluster (the same one you use for SSH).
3. To transfer a file from your local machine to the HPC cluster, use the `put` command:
   ```
   put /local/file/path /remote/file/path
   ```
4. To transfer files from the HPC cluster to your local machine, use the `get` command:
   ```
   get /remote/file/path /local/file/path
   ```
## Tips:
   - `/local/file/path`: The complete (absolute or relative) path to the file on your local machine. You can get this in Windows by right-clicking a file and choosing the option 'Copy as path'
   - `/remote/file/path`: The desired destination path on the HPC cluster. You can use the `pwd` command within the SFTP prompt to display the current directory you're in, on the remote system.

   - Type `help` within the SFTP prompt to see available commands.

# How to Git Clone:
Git clone is when you "clone" or make a copy of some GitHub repository into your local system. It is used so that you can use and modify code without needing permissions for the original repository.

## Steps:
1. Go to the command line window.
2. Go to your in HPC this is reached by doing `ssh x-yourusername@anvil.rcac.purdue.edu.`
3. Change to whichever folder you would like to keep this repository in, by using `cd <some/folder/path>`
4. Type `git clone <githublink>`, where <githublink> is the link you get by going to the GitHub page, clicking the green Code button, then copying the HTTPS link. See below:
<img width="959" alt="image" src="https://github.com/user-attachments/assets/9eb2ccd9-6d7e-4546-87b2-da048a4fdadc" />
5. Done!

# How to Check if Your Module Exists

To check if the module (package) you want to use exists in your HPC system, run the command `module spider <somename>`. For example, if you wanted to use the Nanoplot module, you would go to the command-line and write `module spider nanoplot`.

This will then either give you a list of existing versions of your package, or tell you that it doesn't exist. If it doesn't exist as a module in the system then you cannot `ml` or `module load` it into your environment. In this case, see below for how to use Apptainer (i.e. Singularity) for containers.

# How to Use Apptainer (with Biocontainers)

1. To begin, download (pull) the container image. We suggest that you use Biocontainers to find an image to pull, since it's a convenient open-source resource for bioinformatics related containers. In this case, go to the website and find the package you want to use. For nanoplot, you would go to this page: https://biocontainers.pro/tools/nanoplot. 

2. On the page, go to the section shown in the image:
<img width="524" height="114" alt="image" src="https://github.com/user-attachments/assets/fc935fc2-1edc-44dc-a92c-2c71decf1115" />

3. Then, we would use this command: `apptainer pull docker://quay.io/biocontainers/nanoplot:1.44.1--pyhdfd78af_0`, replacing `nanoplot:1.44.1--pyhdfd78af_0` with your image name.

   1. And this would download that image to whichever folder you're in currently.

4. Now, you can write a command using this container like the example below, with `apptainer exec <imagepath>` appended in front. And this will run your code without needing a pre-made module!
```
#Run NanoPlot using Apptainer from BioContainers
apptainer exec \
  ./images/nanoplot_1.44.1--pyhdfd78af_0.sif \
  NanoPlot \
    --threads "${SLURM_CPUS_ON_NODE}" \
    --verbose \
    --outdir "${raw_data_folder}" \
    --prefix "${curr_ID}_" \
    --plots "${a_plots}" \
    --N50 \
    --dpi "${a_dpi}" \
    --fastq "${raw_data_file}"
```
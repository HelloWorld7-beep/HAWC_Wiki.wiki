# Overall Steps:
1. To begin, first write your bash scripts. For instance, see the example here `(Link to example? Or maybe add an image of script below)` Divide your workflow in separate scripts, and the user will run one script at a time.
1. Next, fill in the excel template provided. See below for further instructions.
1. SFTP your modified excel spreadsheet into the configs folder. [SFTP Instructions](https://github.com/HelloWorld7-beep/Wiki_Test/wiki/Miscellaneous#how-to-use-sftp)
1. Rename each of your scripts to correspond to the script names from the excel spreadsheet. For instance “A_some_script.sh”.
1. Run the CUI_Make.py in order to make the CUI for your workflow, as well as the batch scripts depending on your values in the excel spreadsheet.
1. Place your scripts within the bash_scripts folder, as seen in the directory structure below.

# Structure:
As you can see below, our template is divided into six main folders. 
1. **configs**
   1. The folders that will store the config.sh file (will be automatically written when you run CUI_Make.py) as well as utilities for the Console User Interface (CUI).
2. **input**
   1. This folder currently contains an example folder called testRun, because our workflow asks the user to give an ID called “curr_ID” (modified by the workflow user in the CUI.py) 
   1. This ID will be used to make folders to organize each run through of the workflow, in case the user wants to run the pipeline multiple times with different datasets or configurations.
   1. The user will place their original data within the folder of their “currID”. What is meant by “original” data is the data that starts the whole workflow, before the output from any script.
3. **output**
   1. This folder will be used to contain all output.
   1. As you can see, once again the “curr_ID” is used to denote the current runthrough and have all the output for “curr_ID” in one place.
   1. Then within the “curr_ID” folder, there will be a folder for each script (A, B, C, etc…) that will contain the output that results from that script.
   1. The error and output logs (ex. run_A.e1234567) will be written into the logs folder.
4. **references**
   1. [Optional]
   1. This is the folder that you can use to contain any reference files, for instance a human reference genome.
5. **scripts**
   1. This is the folder that will contain all the scripts, both bash and batch.
   1. In this folder, you will only need to place each of your bash scripts (A_some_script.sh, B_some_script.sh, etc…)
   1. The batch scripts will be automatically generated from CUI_Make.py and the excel file.
6. **tools**
   1. [Optional]
   1. This is the folder that you can use to contain any tools/packages that need to be downloaded.

# `Tentative` File Structure:
<img width="250" alt="image" src="https://github.com/user-attachments/assets/fe374ce9-c036-467f-9b19-4957ca86979d" />

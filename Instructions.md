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

# _Tentative_ File Structure
<img width="300" alt="image" src="https://github.com/user-attachments/assets/fe374ce9-c036-467f-9b19-4957ca86979d" />

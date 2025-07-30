# What is the purpose of the CUI?
The Console User Interface (CUI) is implemented to help users of a workflow avoid command-line and coding. 

# Visual Walkthrough

This is a walkthrough of the console user interface that's generated from the excel spreadsheet when you run `CUI_Make.py`. It is from the example_workflow provided.

**1. First is the Main Menu page, which the user will see when they run the command `python CUI.py`**

<img width="937" height="470" alt="image" src="https://github.com/user-attachments/assets/ce283693-30e6-45da-b4e6-0d5e911d9874" />

_[Image showing the main menu page and all the options]_  
   
**2. Next, once the user clicks the 'Modify Script Variables' button, it will bring them to this 'Variable Configuration Menu'. This is where they choose a script to customize, i.e. changing the variables within the config file.**

<img width="937" height="470" alt="image" src="https://github.com/user-attachments/assets/81aa3802-6022-4f0c-86d3-5a5f2b1b6098" />

_[Image showing the menu with all the variable configuration page choices]_

**3. Once the user clicks on a script, for example "General Variables", they will be taken to a page where they can enter values for each changeable variable. In order to change a variable, the user should type something into the input box, then hit enter. If the user needs help, there is a [Help] button for each option. They can hit the [Back] button below to return to the previous page, or hit `q` to quit the CUI completely.**

<img width="936" height="470" alt="image" src="https://github.com/user-attachments/assets/07404a61-4cc3-4555-8a05-2542563fec1e" />

_[Image showing what happens after typing in "testing123" into a input box then hitting enter. As well as clicking on a help button]_

<img width="938" height="469" alt="image" src="https://github.com/user-attachments/assets/c3d736ad-3a47-4590-aad6-0216d95dca4a" />

_[Image showing another page that has dropdown options, opened by clicking the < ▼ > button]_

**4. If the user selects "View Current Config Choices" instead, they will be able to view the entire config.sh file with all the modifiable variables, chosen by the workflow creator via the Excel spreadsheet.**

<img width="937" height="469" alt="image" src="https://github.com/user-attachments/assets/02a4d6e7-cf49-4818-9084-847a3e29b901" />

_[Image showing the page for viewing the config.sh page, i.e. showing all the currently selected options]_

**5. If the user selects "Run Batch Jobs", they will be brought to a page with buttons that lists all the steps for the workflow. By clicking on a button, it will automatically start running a slurm job via an automatically generate batch script. The user can also click the [Help] buttons on the side for more information about each script, again controlled by the Excel spreadsheet.**

<img width="938" height="470" alt="image" src="https://github.com/user-attachments/assets/672aa348-fd1b-4617-b207-4348e346aac4" />

_[Image showing what happens after a user clicks on one button to run a batch job, as well as clicking on a help button]_

**6. If the user selects "View/Cancel Job Runs", then they will be brought to a page of buttons with job information displayed on them, where they can press an `[x]` button to cancel the respective job (equivalent of scancel command) or else click the `Update` button to update the running job information (equivalent of squeue --me command).** 

<img width="935" height="470" alt="image" src="https://github.com/user-attachments/assets/60c4bf6c-45e7-4c8f-bbd5-40780637af45" />

_[Image showing the page with example running jobs.]_

**7. If the user selects "View Output Files", they will be brought to a page where they can see a list of all the output files that have been generated for each part of the pipeline, based on their currently selected `curr_ID`.

<img width="935" height="465" alt="image" src="https://github.com/user-attachments/assets/dc2d99e8-bcda-4647-9b9e-4656ad95e485" />

_[Image shows the page with some output already generated. Notice how the `curr_ID`, which is 'testRun' in this case, is appended as an ID for the output of the testRun run through the pipeline.

**8. Finally, if the use selects "View Error/Log Files", they will instead be brought to page where they can see all the run logs that have been generated, part by part.

<img width="937" height="469" alt="image" src="https://github.com/user-attachments/assets/37723fe3-703f-4bc0-900e-c9af3824e0b5" />

_[Image of what the popup looks like if logs have been generated for this part]_

<img width="935" height="470" alt="image" src="https://github.com/user-attachments/assets/8ab376ed-65b1-4596-9930-eb356392478c" />

_[Image of the message that shows up if no logs have yet been generated for this part]_

<img width="939" height="472" alt="image" src="https://github.com/user-attachments/assets/064cee30-9d6c-4c02-80e9-ffadd6acb8d3" />

_[Image showing an example of viewing a log, i.e. what shows up after you click on one from the dropdown.]_


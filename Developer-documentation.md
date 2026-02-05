## Introduction

SlateSorter is made using four files, two batch files and two python files. This document will discuss each of these files, showing its primary function, how it is executed and how these could be changed for your personal needs.

***
## slate_sorter_install.bat

This is a batch/.bat file, meaning that it will perform a set of pre-determined actions when executed.  
  
In our case, this will simply create a shortcut to "sort_by_slate.bat", and place this shortcut in your Send-To Shell. This will allow the user to quick-access the tool by right-clicking a folder and navigating to "Send to -> sort_by_slate"  

Although this is very easy to do manually, this just enables the tool to be installed slightly quicker and with less system navigation.

***

## sort_by_slate.bat

This is a batch/.bat file, meaning that it will perform a set of pre-determined actions when executed.  
When we right-click on a folder and send it to "sort_by_slate", this is the file that is executed.

This file performs two tasks. First, it defines the shoot_path variable. Second, it calls sort_by_slate.py.

While the .py file alone is responsible for performing the sorting process, using this .bat file allows us to quickly and dynamically specify the file path to process. This removes the need to manually open the Python script and copy/paste a file path.  
<img width="899" height="65" alt="full_script" src="https://github.com/user-attachments/assets/a2f1b060-6089-4981-950e-e4c775c8aaa8" />


***
## sort_by_slate.py
This is the main file where our processing happens, everything else simply enables this tool to operate in a user-friendly manner.  
  
### --Imports--
At the top of our script, we have a few imports to call. This script requires os, shutil, sys, and generate_report.  
* **os** and **sys** enable us to navigate through our system, walking through folder structures, rename items and create new file-paths.  
* **shutil** is a very handle module that allows us to easily manipulate files and perform operations like copy/move, we will be using it later to move our files to their new destinations.  
* **generate_report** is a 3rd party module that I created. At the end of the sorting process, user input will determine if we call the generate_report.py file and create a report of the files we just sorted.  

<img width="308" height="125" alt="imports" src="https://github.com/user-attachments/assets/984d6a79-52a9-40cc-8202-6c17f0877046" />

### --Constants--
In our constants, there are 9 lines of code that dynamically gives us our shoot_path and does some basic checks before moving forward.  
The first 5 lines of code use "sys.argv" to feed us the folder we right-clicked on, which is brought it as sys.argv[1]. However, if it doesn't see that this argument has been provided, it will exit the script.  
  
The 2nd half of this section checks if the shoot path that we provided is a directory folder, and if not, will exit the script. The sorting script assumes that it is operating on a folder, using this check method means that people can't accidentally select something by accident like a JPG file.  

<img width="563" height="223" alt="dynamic_file_variable" src="https://github.com/user-attachments/assets/7a4d25af-534a-4f35-9b74-5980a603ca18" />

The only other constant we have is actually an empty list called "SLATE_LIST". This element will eventually become populated with all of the slates used throughout the shoot-day folder, we will use this constant later on to create our new folder structure.  

<img width="559" height="95" alt="slate_list_constant" src="https://github.com/user-attachments/assets/60cd1321-d091-4ab1-a5ca-3a535b66d37a" />


### --Functions--
The functions section is the bulk of our code. Although these functions include doc strings, discuss them in more depth here.  
  
**1. define_shoot_data()**  

This function takes a look into your shoot-day folder and looks for folders, not files. These folders are expected to be our main shoot-data types:  
(HDRI, PANO, SET-REF, LIDAR, WIT-CAM, ETC)  

This function allows us to know the full extent of the all shoot-data types we recorded and create those folders later where necessary.  
 
**2. update_slate_list()**  
This function will walk through a specified data folder such as "HDRI", and begin to look through each folder name. The first part of the folder name is assumed to be the slate ID, with any descriptions coming after an underscore seperator. For each folder, it will look at the slate ID and add it to our SLATE_LIST constant if it isn't there already. This lets us establish the total amount of unique slate ID's are present in a single data set and add them to our slate list.  
  
**3. get_slates()**  
This is a very straight forward function. This calls "define_shoot_data()", and then tells us to use the update_slate_list function on each of the data folders:  
(HDRI, PANO, SET-REF, LIDAR, WIT-CAM, ETC)  

**4. make_slate_folders()**  
With our other functions, our SLATE_LIST should now be fully populated, our next step is to create those new folders so we can move data into them. Inside of the main shoot-folder, we use the mkdir method create new folders for each of the items in the SLATE_LIST.

**5. sort_data()**  
This section is a little more complex than the others but this is where the actual moving of data happens.  
We start with an empty list called "moves". This list will eventually contain a set of key-value pairs for each folder with data, a source path, and then a destination path.  
  
We go through each shoot-data folder and find all elements that are directories, knowing that we want to move this item, we use its file-path as the "source_path" variable.  
For the desination path, each item has a new path created based on SHOOT-FOLDER/SLATE/DATA-TYPE/ITEM, an example would look like this:  
SHOOT_DAY_003/X41A/HDRI/X41A_DEEP_BG  
After we've looped over every dataset in the shoot folder, each folder will have a source path, and a destination path. We then use the shutil module to move each file from source -> destination; thereby sorting all the data into its new correct position.   
  
Finally, we use a simple for loop to look over the original shoot-data folders and delete them as long as they are empty (Which they now should be).

### --Executions--
We have now established all of the functions we need to process a shoot-day folder, all we need to do is start calling certain functions.  
  
First, we call **get_slate()**. This populates our SLATE_LIST constant  
Secondly, we call **make_slates()**. This will create all of the new slate folders we need to sort data into.  
Finally, we call **sort_data()**. This will now begin to move all of the datasets into their new folders and then clear the original, and now empty shoot-data folders.  
### --Create report--
After the sorting process has completed, a user-input field will appear on the command terminal asking if you'd like a report. The user simply responds with "y" or "n". If their answer is yes, we then call **generate_report()** from the "generate_report.py" file.  
### --Rename shoot folder--
A quick addition at the end of the script that allows the shoot folder to be tagged for ingestion.  
This section has a few user settings so this tool can fit into their pipeline a bit better.  
  
Users can turn the rename on/off by changing the rename variable to "True" or "False". In a similiar manner, they can change the suffix variable to whatever they want in case their pipeline looks for specfic tags for ingestion.
***
## generate_report.py

This file will create a .yaml report file for users. I decided to use yaml as it is still fairly readable to humans but can still be used to intergrate with other platforms like shotGrid or fTrack later on.  
  
### --Imports--
This files requires the following modules: os, yaml, getpass, datetime
* **os** allows to navigate file paths and get file information like byte count (Size in MB and GB)
* **yaml** allows us create and manipulate yaml file types
* **getpass** allows us to get information like who the current user is
* **datetime** allows us to time-stamp this report with date/time info using your PC's clock
<img width="429" height="94" alt="imports" src="https://github.com/user-attachments/assets/ce81f8b9-a476-4f83-8a34-c30721f1e815" />

### --Functions--
This entire script is essentially this single function. Although it is quite a lengthy function, it is broken into 4 chunks of code.  
  
**- Chunk 1 / Variable fetching -**  
These lines of code look through the shoot-day filepath and folders, assigning value to a few variables discussing amount of slates, shoot-day number, and location. This will help with the creation of the yaml file aswell as populating some of the shoot-day details.  
<img width="484" height="190" alt="chunk_01" src="https://github.com/user-attachments/assets/06339671-a687-456a-9b77-40e0a5807612" />

  
**- Chunk 2 / File size determination -**  
By walking through each slate folder and their subsequent items, we add the amount of bytes to a variable called, "total_bytes". After this data is collected, we simply do some basic conversion into megabytes and gigabytes to display to the user in a more familiar manner.  
<img width="601" height="233" alt="chunk_02" src="https://github.com/user-attachments/assets/ce981277-7d86-423f-9988-60efee1e07d5" />

  
**- Chunk 3 / User info and Date/Time -**  
This is where we use 2 of our imported modules, "getpass" and "datetime".  
We simply grab this information and store it variables we can call later when filling in all of the details into the yaml file.  
<img width="599" height="216" alt="chunk_03" src="https://github.com/user-attachments/assets/5feeb7c9-3de3-4ec3-821b-c5904bc5067f" />

  
**- Chunk 4 / yaml creation and populating information -**  
Finally, we use for-loops and f-strings to create a shoot-day report with a time-stamp, author tag, and file count/size for each slate.  
<img width="771" height="510" alt="chunk_04" src="https://github.com/user-attachments/assets/eee2840f-ee19-4300-bb40-f0871148738d" />

## Installation
1. Download the latest version of "Slate Sorter" here -> [DOWNLOAD](url)
2. You should find a ShowTools folder, and inside of that will be SlateSorter. Open this folder and confirm you have the following files:  
  
   In future, all new tools will be placed inside of this "ShowTools" folder


![file_structure](https://github.com/user-attachments/assets/3ea9ca86-23ea-45df-92b7-8867676bfe3f)



3. Double-click on "slate_sorter_install.bat"
4. Verify installation by right-clicking on a folder and navigate to "send-to", and look for "sort_by_slate"

![verify_step](https://github.com/user-attachments/assets/a45502ff-db3a-4ede-82f3-3a0158e1f038)

5. Congrats! The tool is ready for use.

***

## Pre-sorting your data

In order for this tool to work as expected, it requires pre-sorted shoot data. This should look like a folder containing data like "HDRI/PANO/SET-REF/TEXTURES/LIDAR/ETC". The folders don't have to be named exactly like the example and contain as many or as few data types your production requires. These folders will contain of all of your renamed data folders, for example, these HDRI's:

![expected_folder_structure](https://github.com/user-attachments/assets/73d2f32a-23ca-47bc-b601-e70fb2266eee)

## Using the tool
1. Navigate to the shoot_day folder needing to be sorted.
2. Right-Click and "send to" -> sort_by_slate
3. A Command Terminal will appear asking if you would like to generate a report
4. Type "y" for yes and "n" for no, upper-case and lower-case are both acceptable.
5. Your shoot_day folder will now be tagged with the "_sorted" suffix and now be sorted by slate.
6. Inside of your folder, you will now see a large collection of slate folders, where the corresponsing data is nested inside. Along with this, a .yaml report file will be be present in the shoot_day folder, this will list all set-ups and capture data present per slate.

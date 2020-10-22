# Design
This document gives us the design of our text parser.
## <u>Environment</u>
The implementation will be in Python 3, with Tkinter for the GUI.
## <u>Design</u>
* Main Function has a choose file button and its trigger function contains all other buttons of the interface
* Similar to the choose file button all the other buttons have their trigger functions whose functionality was added by all the team members.
* The refresh button reloads the selected file and gives results based on updated changes on the same file. 
* The choose keywords button is used to upload a keywords file that contains all the keywords which one needs to look in the main text file. The keywords in the keywords file should be separated by a line.
* The analyze button is used to see the least and most frequent word in the main text file, also histograms to see details of few most occurring words.
_____________
### Q1. What if there is more than one word with the highest frequency?
In this case, the program will output the list of all the words with the highest frequency. </br>
_____________
### Q2. What if the keywords file is left empty?
In this case, the analysis for keywords will return an empty result.
_____________
### Q3. What if the main text file is left empty?
In this case, the analysis button will return an empty result.
_____________
### Q4. What if the main text file uploaded is not the right one?
The choose file button will always be present on the GUI and you can always easily switch your main text file.
_____________
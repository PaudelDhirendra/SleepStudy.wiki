This guide provides step-by-step instructions to convert sleep staging data from Philips Sleepware into a Compumedics-compatible XML annotation format for use in Profusion software or downstream analysis tools.
________________________________________
Prerequisites
Ensure the following:
•	Philips Sleepware G3 (or compatible version) installed
•	Compumedics Profusion software (for import/export operations)
•	Original sleep study file (.rml or .edf)
•	Microsoft Excel (or compatible spreadsheet software)
•	Basic knowledge of file export/import workflows
________________________________________
Step 1: Open Study in Philips Sleepware
Launch Philips Sleepware and open the sleep study using either:
•	The .rml study file, or
•	The associated data folder
This loads the full polysomnographic recording, including signals and scoring. 
________________________________________
Step 2: Export Raw EDF Data
1.	From the main menu, go to File > Export > Raw Data.
2.	Choose EDF (European Data Format) as the export type.
3.	Select a destination folder and save the file.
✅ This EDF file contains all raw physiological signals (EEG, EOG, EMG, airflow, etc.) and will be used later in Profusion.

________________________________________
Step 3: Export Sleep Stages to CSV
1.	Navigate to the Sleep Stages tab or scoring module.
2.	Click Export or Save As and choose CSV (Comma-Separated Values) format.
3.	Save the file (e.g., sleep_stages.csv).
💡 The CSV will contain one row per 30-second epoch, with a column indicating the sleep stage (e.g., WK, N1, N2, N3, REM).

________________________________________
Step 4: Import EDF into Profusion and Export Blank XML Template
1.	Open Compumedics Profusion.
2.	Launch the Study Manager.
3.	Click Import Study and select the EDF file exported earlier.
4.	Wait for the import to complete, then open the study.
5.	Go to File > Export > Score Data.
6.	Choose XML Format and save the file (e.g., blank_scoring.xml).
✅ This creates a valid Compumedics-style XML file with correct headers and an empty <SLEEPSTAGES> section:
<?xml version="1.0" encoding="utf-8"?>
<CMPPSGSCOREDATA><AUTHOR></AUTHOR>....
⌄
<SLEEPSTAGES>
    <!-- Sleep stages will be inserted here -->
</SLEEPSTAGES>

________________________________________
Step 5: Convert Sleep Stages to XML Using Excel
1.	Open the exported sleep_stages.csv file in Microsoft Excel.
2.	Identify the column containing sleep stage labels (e.g., Column C).
3.	In a new column, enter the following nested IF formula:

=IF(C2="N1", "<SLEEPSTAGE>1</SLEEPSTAGE>",
 IF(C2="N2", "<SLEEPSTAGE>2</SLEEPSTAGE>",
 IF(C2="N3", "<SLEEPSTAGE>3</SLEEPSTAGE>",
 IF(C2="REM", "<SLEEPSTAGE>5</SLEEPSTAGE>",
 IF(C2="WK", "<SLEEPSTAGE>0</SLEEPSTAGE>","")))))
Replace C2 with the actual cell reference of the first epoch’s stage. 
4.	Copy the formula down for all epochs.
5.	Select the entire column of generated XML tags and copy them.
📌 Tip: You can use “Paste Special > Values” to avoid formula issues.
________________________________________
Step 6: Insert XML Tags into the Scoring File
1.	Open the blank_scoring.xml file in a text editor (e.g., Notepad++, VS Code, or Sublime Text).
2.	Locate the <SLEEPSTAGES> section:
xml
1
2
3
⌄
<SLEEPSTAGES>
    <!-- Sleep stages will be inserted here -->
</SLEEPSTAGES>
3.	Delete any placeholder comments and paste the XML stage lines from Excel:
xml
1
2
3
4
5
6
7
⌄
<SLEEPSTAGES>
    <SLEEPSTAGE>0</SLEEPSTAGE>
    <SLEEPSTAGE>0</SLEEPSTAGE>
    <SLEEPSTAGE>1</SLEEPSTAGE>
    <SLEEPSTAGE>2</SLEEPSTAGE>
    ...
</SLEEPSTAGES>
4.	Save the file as converted_scoring.xml.
✅ The XML is now ready for import or archival.
________________________________________
Step 7: Import Scoring Back into Profusion (Optional)
1.	In Profusion, open the imported study.
2.	Go to Tools > Import Score Data (or File > Import > Score Data).
3.	Select your converted_scoring.xml file.
4.	Confirm that the sleep stages are now visible in the hypnogram.

________________________________________
Step 8: Final Export (EDF + XML)
Now that scoring is applied:
•	Export to EDF+: Embeds annotations into the EDF file.
•	Export to XML: Saves scoring separately for sharing or backup.
Go to:
File > Export > Study
Choose format: EDF+ with Annotations or XML Scoring Only 
✅ This ensures full compatibility with other systems and preserves your converted staging.
________________________________________
Example: Final XML Output
xml
1
2
3
4
5
6
7
8
9
10
⌄
<SLEEPSTAGES>
    <SLEEPSTAGE>0</SLEEPSTAGE>
    <SLEEPSTAGE>0</SLEEPSTAGE>
    <SLEEPSTAGE>1</SLEEPSTAGE>
    <SLEEPSTAGE>2</SLEEPSTAGE>
    <SLEEPSTAGE>3</SLEEPSTAGE>
    <SLEEPSTAGE>5</SLEEPSTAGE>
    <SLEEPSTAGE>2</SLEEPSTAGE>
    ...
</SLEEPSTAGES>
________________________________________
Summary
	
1	Open study in Philips Sleepware
2	Export raw data as EDF
3	Export sleep stages as CSV
4	Import EDF into Profusion
5	Export blank XML scoring template
6	Convert CSV stages to XML using Excel
7	Paste into XML file
8	(Optional) Re-import into Profusion and export final data
________________________________________

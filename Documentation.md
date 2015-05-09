### Introduction

GEDCOM View and Compare offer the user the following central features:
Comparison of persons available in two different GEDCOM files
Creation of new data sets which merge the information based on the comparison results
Output of data in the GEDCOM format and/or in the XML format
System Requirements

### Operating Systems

Windows XP
Windows Vista

### Minimum Hardware

Hard to say... I tested my program on a Dual Core Intel Pentium D920  Stepping:B1 with 2.8 GHz and 2 GB RAM
.NET Framework

GECOM View and Compare requires .NET version 3.5.

### UI Overview

The UI of GEDCOM View and Compare V1.0 is quite simple. It consists of a menu bar, two text windows and five buttons for actions you can perform with the input files.

![Gedcom View Compare UI](https://02b1e94d-a-62cb3a1a-s-sites.googlegroups.com/site/gedcomviewcompare/documentation/GVC_MainWindow.png?attachauth=ANoY7cqhZf44vcQOvl2iq25RVAZnVs7Bk29RS5Vx_1-wj0H-NoxT-NIZ9Kh6_d-pThl3mAmBwjWIQt6gqRyy2KLAk6qM0QKoIX_OGVBaYZ1B71vqnHc4gHotx6H7JOa9bGSlAEtg36jj43LaPlTyEu4TkTlrLVZFoUi4B6RBinjJxWUXsqpinnP_dKVsiGA_6gFEn7314UOX0y6D7nsUpJ4xCjeDzvpPr6d0sghJzt5jcwznN4HUkiaKfzrkGnmTRqZMJeq75qIj&attredirects=0)

### File Menu

The File menu has two entries: Open File(s) and Save File(s) As... As indicated by the "File(s)", the file dialog always comes twice - once for the left file window and once for the right. 
Text Windows

The text windows are display only and are intended to show the text in the GEDCOM files. Additionally, those persons missing in the two files, where the program can only determine a match between the two files by comparing only the mere names of the persons, etc. are highlighted by color coding the corresponding passages in the GEDCOM text.
Data Action Buttons

The five data action button offer the possibility to perform sorting and comparison actions on the data visible in the text windows. For details see below.
File Menu

The two file dialogs "Open File(s)" and "Save File(s) As..." offer the possibility to open and save two files in parallel.
When you click on the Open File(s) a standard file dialog will open, which is related to the left of the text windows. Choosing a GEDCOM file (extension .ged) will start a parsing routine converting the GEDCOM file to a document format suitable to the text window. In parallel an XML data structure in memory is created which is used on the one hand by the program internally to do comparison and file merging ("Action Buttons"). On the other hand, the XML data structure can be saved via the Save File(s) As... dialogs. After having finished the paring routine for the first file the GEDCOM data is displayed in the text window, and immediately the file dialog for the right text window appears. You can now load another GEDCOM file, which is prerequisite for comparison and file merging operations, or you click "Cancel", and the text window will remain blank.
When you click on Save File(s) As... a standard save file dialog will open giving you the possibility to save your data. The supported output formats are GEDCOM (extension .ged) and XML (extension .xml). The GEDCOM format can be used for exchanging genealogical data. The XML format can be used to visualize the content of the GEDCOM files in a more user friendly way. An XSLT style file is coming with the ZIP file containing the GEDCOM View and Compare executable. This style file must be placed in the same folder as the executable and is called when you display the XML file in an XML viewer (for instance Microsoft Internet Explorer). This standard style file formats the XML data in a tabluar form and highlights entries for persons which are either available only in one file or can only be matched via the person's name or who cannot determined without ambiguities.
Action Buttons

### Surname Sort

Sorts the person data in the file(s) by surname and outputs the result in the text window(s). Besides the sort the content of the data is not modified. You can save the result of the sort action either as GEDCOM or XML via the "Save File(s) As..." menu item.
Compare

Prerequisite: both text windows are filled with GEDCOM data sets.
Compares the availability of persons in the two data sets. Each person record is given a comparison indicator depending on the level of matching quality. This indicator is stored in the XML representation of the GEDCOM data and visualized in the text windows by color coding each person per match quality. GEDCOM View and Compare uses four levels of matching quality:
"match": Person is available in both data sets. A match is assumed if the GEDCOM UID attribute equals in both files, or if selected GEDCOM data fields carry the same information
"name-match": Weak match based in the information given in GEDCOM "NAME" field. A name match only indicates that a person with the same name is available in both files.
"ambiguous": The name of one person (GEDCOM NAME) in the first data set is occurring more than once in the second data set.
"missing": The program could not find the person available in the first file in the other file because the three tests above did not yield a result.
Difference

Prerequisite: Compare action has been performed for both files
Creates new data sets (GEDCOM & XML) with the persons having the "missing" attribute (see above). To create consistent data, the family information (GEDCOM FAMS & FAMC) is evaluated and those persons are added as well to the data set.
Intersection

Prerequisite: Compare action has been performed for both files
Creates new data sets (GEDCOM & XML) with all persons available in both data sets. A good portion of the persons will be duplicate in the new file (attributes "match", "name-match" and "ambiguous"). GEDCOM View and Compare removes duplicates by evaluating the amount of information available for one person. If one person record with a match partner form the other file contains more information, this person is kept and the record with less information will be removed from the new data set.
Union

Prerequisite: Compare action has been performed for both files
Creates new data sets (GEDCOM & XML) with all persons available in both data sets. Duplicate entries are not removed from the new data set.
Output Window for the New Data Set

The new data set is displayed in a new window. You can save the data (GEDCOM & XML) by clicking on the "Save" button at the bottom of the window.
Working with XML Output Files

As GEDCOM View and Compare offers the possibility to store the data from the original GEDCOM files in the XML format, the user can work on this data with all the possibilities offered by XML. From a normal end user's point of view - I believe - a tabular sorted tabular view on the data offers the best possibility to get an overview on the data. Thus, in the GEDCOM View and Compare ZIP-file comes with a XSLT style sheet (file "Stylesheet.xsl") which formats the XML output in a tabular form sorted by the field "NAME" together with color coding depending on the match level.
Users familiar with XSLT can either modify the style sheet coming with the ZIP-file or they can write their own style files to meet their requirements. Whatever the case is, make sure that the modified/new style file is stored in the same location as the GEDCOM VIew and Compare executable and is named "Stylesheet.xsl" or that you adjust the link to the style file in the XML data file.
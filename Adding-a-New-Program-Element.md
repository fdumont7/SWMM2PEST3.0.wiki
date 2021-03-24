# What is a Program Element?
A program element is any element of swmm that can be adjusted and calibrated. Examples of program elements are Subcatchments, LID Controls, Junctions, etc.

# Adding a new Program Element
## Determining what parameters to add
Parameters pest can calibrate must be numeric. To decide what parameters to add find an example input file that has the Program Element in it and look at what parameters have numeric values and have data that would be compared to observation data.
## Adding Tab to GUI
1. Open QT Designer (tools->External Tools->Qt Designer)
2. Open MainFrame.ui
3. Under object inspector right click tabInner and select insert page->after current page
4. Right click horizontalLayout under any of the previous tabs and click copy. 
5. On the designer screen make sure you are on you're new tab and right click in the new tab and select paste.
6. Make sure the layout that appears is in line with the layout on other tabs
7. Right click on the new tab in the object inspector and select change object name
8. Click on tabInner and open Property Editor (View->Property Editor)
9. Make sure you are on the new tab on the designer screen and on the property editor look for currentTabText and change it to the program elements name.
10. Rename tab "tabProgramElement" where ProgramElement is replaced with the name of the new program element.
11. Rename any parts under this new tab that have the name of the program element you copied from.
12. Save file.
13. In the folder the UI file is in type in Command Prompt : pyuic5 MainFrame.ui > MainFrameUI.py
14. Move new MainFrame.py file into PY_UI_Files folder and replace old one.
## Code

***

### Make a new Class

***


Create a new class titled "ProgramElement.py" with ProgramElement replaced with the name of the element that is being added

Template:
<pre>
#programElement.py

# Project: SWMM2PEST
# Version: V.0
# Date:   MM/DD/YYYY (version V.0; author: John Smith)
#
# Class type for programElements and all its parameters as variables


from Core.Subcatchments import DataField
class programElement():

    def __init__(self, PE_index, name):
        self.PE_index = PE_index
        self.name = name

        self.parameter1 = DataField('parameter1', "Parameter1",self.name, index = 0)
        self.parameter2 = DataField('parameter2', "Parameter2",self.name, index = 0)
        …
        self.parameterN = DataField('parameterN', 'ParameterN', self.name, index = 0)
        
        self.detailed_report_file = ''



    def get_index(self):
        return self.PE_index

    def get_parameterElement_data_as_list(self):
        return [self.parameter1, self.parameter2, …, self.parameterN]

    def get_all_selected_pars(self):

        list_of_selected_pars = []

        for parameter in self.get_ParameterElement_data_as_list():

            if parameter.check_if_selected_for_estimation():
                print(parameter.name)
                print('get_all_selected_pars')
                list_of_selected_pars.append(parameter)

        print("List of selected pars: ")
        print(list_of_selected_pars)

        return list_of_selected_pars
</pre>


***

### Add to ReadSections.py

***

add to imports:
<pre>From Core.ProgramElement import ProgramElement</pre>

#### in def __init__:

before pass:
<pre>
self.programElement_data = []
</pre>

#### in def read_subcatchment_data:

At the end of the for loop
<pre>
if lines[line_num] == "[ProgramElements]\n":
    PE_items = self.read_section_data(lines, line_num)
	
    print("ProgramElements: ")
    print(PE_items)
	
    PE_index = 0
	
    for item in PE_items:
        if len(item) > 1:
        item = item.split()
        PE_index = PE_index + 1
        #check an example input file for order of parameters for which number to put in item
        PE = ProgramElement(jun_index, item[0])
        PE.parameter1.value = item[1]
        PE.parameter2.value = item[2]
        . . .
        PE.parameterN.value = item[N]
        self.programElement_data.append(PE)
</pre>

In the return statement add:

<pre> self.programElement_data </pre>





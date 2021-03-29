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

At any point where you see ProgramElement, replace with the program elements name. Anywhere where you see PE, replace with a shortened version of the program elements name.
***

### Make a new Class

***


Create a new class titled "ProgramElement.py" under the core file with ProgramElement replaced with the name of the element that is being added

Template:
<pre>
#programElement.py

# Project: SWMM2PEST
# Version: V.0
# Date:   MM/DD/YYYY (version V.0; author: firstname lastname)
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

***

### Add Methods to MainFrame.py under class MainFrame

***
Template:
<pre>
# ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# ProgramElement
# ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

def InitiateProgramElementUIForm(self):  # Initialize ProgramElement UI Form
    for i in range(len(self.programElement_data)):
        self.programElement_data[i].parameter1_line_edit_form = Ui_Form()
        self.programElement_data[i].parameter2_line_edit_form = Ui_Form()
        . . .  
        self.programElement_data[i].parameterN_line_edit_form = Ui_Form()

def clickedSlotProgramElement(self, item):
    for i in range(len(self.programElement_data)):
        if self.programElement_data[i].name == item.text():
            self.current_PE = self.programElement_data[i]

    self.displaySubAndLIDWindow(item, "ProgramElement")

def saveProgramElementParametersValue(self):
    if self.current_programElement != None:
        self.saveParameterValues("ProgramElement",self.current_programElement.parameter1)
        self.saveParameterValues("ProgramElement",self.current_programElement.parameter2)
	. . .
        self.saveParameterValues("ProgramElement",self.current_programElement.parameterN)

def readProgramElementParametersValue(self):
    print(self.current_programElement.name)
    self.readParameterValues("ProgramElement",self.current_programElement.parameter1)
    self.readParameterValues("ProgramElement",self.current_programElement.parameter2)
    . . .
    self.readParameterValues(self.current_programElement.parameterN)
</pre>

***

### Add Program element code to other methods in MainFrame

***
#### in def __init__:
before self.inp_fname='':
<pre> current_PE = None </pre>
#### In loadPestCalibrationWindow:
before write_sections_data = write_sections(self.subcatchments_data, self.lid_controls_data)
<pre>self.saveProgramElementParameterValue()</pre>

#### In loadMainFrame:
before self.InitiateLIDUIForm:
<pre>
self.programElement_data = all_data[N] 
	
programElements_listItems = []
	
for i in range(len(self.programElement_data)):
    programElements_listItems.append(QtWidgets.QListWidgetItem(self.programElement_data[i].name))

for i in range(len(programElements_listItems)):
    self.mainFrame.listProgramElement.addItem((programElements_listItems[i])) # Display ProgramElement name in Main Frame

self.mainFrame.listProgramElement.itemClicked[QtWidgets.QListWidgetItem].connect(self.clickedSlotProgramElement)
</pre>
before self.run_swmm():
<pre> self.InitiateProgramElementUIForm </pre>

#### In displaySubandLIDWindow:
At the end of the method:
<pre>
if type_of == "Program Element":
    for i in reversed(range(self.mainFrame.formLayout_PE.count())):  # clear formLayout_PE
        self.mainFrame.formLayout_PE.itemAt(i).widget().setParent(None)

    # save current program element data (lower limit, uper limit, Fixed, None
    self.saveProgramElementParametersValue()

    # read current Program Element data (lower limit, upper limit, fixed, None
    self.readProgramElementParametersValue()

    parameter1_edit = self.createLineEdit(self.current_PE.parameter1)
    parameter2_edit = self.createLineEdit(self.current_PE.parameter2)
    ...
    parameterN_edit = self.createLineEdit(self.current_PE.parameterN)

    self.mainFrame.formLayout_PE.addRow(self.current_PE.parameter1.label, parameter1_edit)
    self.mainFrame.formLayout_PE.addRow('', self.current_PE.parameter1_line_edit_form.horizontalLayoutWidget)
    
    self.mainFrame.formLayout_PE.addRow(self.current_PE.parameter2.label, parameter2_edit)
    self.mainFrame.formLayout_PE.addRow('', self.current_PE.parameter1_line_edit_form.horizontalLayoutWidget)
    
    ...
    
    self.mainFrame.formLayout_PE.addRow(self.current_PE.parameterN.label, parameterN_edit)
    self.mainFrame.formLayout_PE.addRow('', self.current_PE.parameterN_line_edit_form.horizontalLayoutWidget)
</pre>
#### in saveParameterValues:
before lower_limit = tempFormUI.lineEdit_LowerLimit.text():
<pre>
#Program Elements Parameters
if type_of == "ProgramElement":
if parameter.name == 'parameter1':
    tempFormUI = self.current_con.parameter1_line_edit_form
elif parameter.name =='parameter2':
    tempFormUI = self.current_con.parameter2_edit_form
. . .
elif parameter.name == 'parameterN':
    tempFormUI = self.current_con.parameterN_line_edit_form
</pre>
#### in readParameterValues:
before if (self.current_sub is not None) and (parameter.name in vars(self.current_sub).keys()):
<pre>
#Program Elements Parameters
if type_of == "ProgramElement":
if parameter.name == 'parameter1':
    tempFormUI = self.current_con.parameter1_line_edit_form
elif parameter.name =='parameter2':
    tempFormUI = self.current_con.parameter2_edit_form
. . .
elif parameter.name == 'parameterN':
    tempFormUI = self.current_con.parameterN_line_edit_form
</pre>



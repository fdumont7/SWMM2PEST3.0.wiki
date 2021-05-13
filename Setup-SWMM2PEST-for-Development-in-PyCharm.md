# General Setup

1. [Download PyCharm Community edition](https://www.jetbrains.com/pycharm/download/#section=windows) 
2. Clone SWMM2PEST3.0 onto local machine ([instructions on how to clone a repository](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository))
3. Install [python version 3.9](https://www.python.org/downloads/release/python-392/)
3. Open SWMM2PEST3.0 in PyCharm
4. Setup project interpreter (see below for instructions)
5. Run from MainFrame.py

# Setting up project interpreter
1. Go to file->settings->Project:SWMM2PEST3.0->Project Interpreter 
2. Click on settings (⚙) then click add...
3. Make sure Virtualenv Environment is selected on the left hand side
4. Select New environment
5. Choose the location you would like to save the virtual environment (The default location should be fine)
6. Under base interpreter find python.exe where you installed python to (typically C:\Users\user\AppData\Local\Programs\Python\Python39\python.exe) and select OK
7. Select OK then on the Project:SWMM2PEST3.0-> Project Interpreter page select the + button the right
8. Search and install the following libraries:
    * PyQt5
    * PyQt5Designer
    * numpy
    * spotpy
    * pyqtgraph


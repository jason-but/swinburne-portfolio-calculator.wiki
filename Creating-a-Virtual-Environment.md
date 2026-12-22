A Python virtual environment will create a sub-directory on your system with all relevant parts of the Portfolio Calculator, required libraries, and Python self-contained. This means that it will not impact on your system installation. The virtual environment can be removed by simply deleting the directory, reverting your system to a clean state. 

In order to create the Virtual Environment, you must be running a shell 

On Windows this means either Command.com or PowerShell 

On Linux or Mac this means a Terminal session 

Once you are in the folder/directory under which you wish to create the Virtual Environment, execute: 

python –m venv portfoliotest 

This will create a new directory called portfoliotest and install the Python Virtual Environment in that folder. 

Entering and the Virtual Environment 

Before you can do anything within the Virtual Environment, you must enter it. Windows PowerShell will not let you enter the environment by default. In order to do so you must either: 

Set-ExecutionPolicy Unrestricted -Scope Process 
This will temporarily allow you to launch the Virtual Environment for this PowerShell session only. If you use this option, you will be required to run this every time you want to use this Virtual Environment 

Set-ExecutionPolicy RemoteSigned -Scope CurrentUser 
This will permanently change the PowerShell settings to allow you to launch the Virtual Environment in the future without entering this command 

To launch the Virtual Environment, first change into the newly created portfoliotest directory. Then execute: 

Linux or Mac 

. bin/activate 

Windows Command.com 

Scripts\activate.bat 

Windows PowerShell 

Scripts\activate.ps1 

 

After running these commands, the command line prompt should change and contain the prefix (portfoliotest) to signify that you are now inside the Virtual Environment 

All commands now entered will run inside this Virtual Environment. 

You can leave the Virtual Environment by either executing deactivate, or by closing the Shell. 
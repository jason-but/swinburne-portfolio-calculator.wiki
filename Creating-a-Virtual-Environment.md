A Python virtual environment will create a sub-directory on your system with all relevant parts of the **Portfolio Calculator**, required libraries, and Python self-contained. This means that it will not impact on your system installation. The virtual environment can be removed by simply deleting the directory, reverting your system to a clean state.

> [!NOTE]
> Creating a Virtual Environment is not required, you can install the **Portfolio Calculator** as a global system-wide package.
> Advantages of a Virtual Environment:
> - The **Portfolio Calculator** will not interfere with other Python programs/packages.
> - Other Python programs/packages will not interfere with the **Portfolio Calculator**.
> - Removing the **Portfolio Calculator** from your system is as simple as deleting the Virtual Environment.
>
> Disadvantages of a Virtual Environment:
> - Need to enter the environment every time you make a change.
> - Need to enter the environment to run the **Portfolio Calculator** applications.

# Creating the Virtual Environment

In order to create the Virtual Environment, you must be running a shell

 - On Windows this means either `command.com` or `PowerShell`.
 - On Linux or Mac this means a Terminal session.

Once you are in the folder/directory under which you wish to create the Virtual Environment, execute: 

```bash
python –m venv portfolio
```

This will create a new directory called `portfolio` and install the Python Virtual Environment in that folder.

> [!NOTE]
> All further instructions on this page assume your Virtual Environment is called `portfolio`. You can of course name it whatever you like.

# Entering the Virtual Environment 

Before you can do anything within the Virtual Environment, you must enter it.

## Entering the Virtual Environment on Linux or Mac

To launch the Virtual Environment, first change into the newly created `portfolio` directory, then execute:

```bash
. bin/activate
```

## Entering the Virtual Environment on Windows

> [!WARNING]
> Windows `PowerShell` will not let you enter the environment by default. In order to do so you must execute either:
> 1. `Set-ExecutionPolicy Unrestricted -Scope Process`\
>    This will temporarily allow you to launch the Virtual Environment for this PowerShell session only. If you use this option, you will be required to run this every time you want to use this Virtual Environment.
> 2. `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`\
>    This will permanently change the PowerShell settings to allow you to launch the Virtual Environment in the future without entering this command.

To launch the Virtual Environment, first change into the newly created `portfolio` directory, then:

1. If using `command.com`, execute:
   ```bash
   Scripts\activate.bat
   ```
2. If using Windows PowerShell , execute:
   ```bash
   Scripts\activate.ps1
   ```
 
## After running command

Once the command to enter the Virtual Environment has been executed, the command line prompt should change and contain the prefix `(portfolio)` to signify that you are now inside the Virtual Environment.

# Installing and Running the Portfolio Calculator

> [!WARNING]
> You must install and run all **Portfolio Calculator** commands from within the Virtual Environment.

Please see installation instructions at [Installing the Calculator](Installing-the-Calculator)

# Leaving the Virtual Environment

If you ever need to leave the Virtual Environment, execute:

```bash
deactivate
```

Alternatively, you can close your Shell application.

# Re-entering the Virtual Environment

If you ever need to re-enter the Virtual Environment, either because you accidentally left it, or you have rebooted your computer since the install, simply follow the steps above to **Enter the Virtual Environment**

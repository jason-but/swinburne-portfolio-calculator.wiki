The **Portfolio Configuration Validator** is one of the four applications installed by this package. It is intended to be used by the **Unit Convenor** to develop and test the [Portfolio Rubric File](Creating-the-Portfolio-Rubric-File) prior to providing it to students and other staff.

> [!NOTE]
> This application is a more complex version and less user friendly version of the [Portfolio Rubric Viewer](Portfolio-Rubric-Viewer). It is
> intended to be used to prepare and debug problems in the [Portfolio Rubric File](Creating-the-Portfolio-Rubric-File). While students and
> other staff can use this application, it will **NOT** provide any more insightful information that the other - more useful - programs
> provide.

The application name is `portfolio_chkconfig`

***
# Command help 

Executing the command with the `-h` or `--help` parameters will print usage to the screen. The output is shown below.

```bash
$ portfolio_chkconfig -h
usage: portfolio_chkconfig [-c CANVASAPI_CONFIG] [-n] [-h] [-v] [-V] portfolio_config

Check and validate a Portfolio TOML Configuration file. Once the format and contents of the file are validated, an interactive interface is provided to allow inspection of the Portfolio parameters and calculation process

Portfolio configuration:
  portfolio_config      Path to the Portfolio TOML Configuration file

Canvas:
  -c, --canvasapi_config CANVASAPI_CONFIG
                        Path to the TOML Configuration file containing your Canvas API Token

Output:
  -n, --no-display      Do not display Portfolio Configuration, only validate the TOML file

Extra functionality:
  -h, --help            Show this help message and exit
  -v, --verbose         Verbose mode. Causes portfolio_chkconfig to print debugging messages while running. Multiple -v options increase the verbosity. The maximum is 2.
  -V, --version         show program's version number and exit

Part of the swinburne_portfolio_calculator package (v0.0.1)
```

The application supports multiple options and parameters as listed below:
| Parameter             | Description                                                                     |
|-----------------------|---------------------------------------------------------------------------------|
| `portfolio_config`    | (**Required**) TOML file to be validated                                        |
| `-c canvasapi_config` | (**Optional**) TOML file containing your Canvas API Token (see: [Canvas API Token File](Creating-the-Canvas-Configuration-File)) |
| `-n`                  | (**Optional**) Do not run the Portfolio Browser after validation                |
| `-v` or `-vv`         | (**Optional**) Increase verbosity of logging to help debug the TOML file errors |

The steps for validation below will call this program with different parameters at each step.

***
# Validating the Portfolio Rubric File

Before releasing the [Portfolio Rubric File](Creating-the-Portfolio-Rubric-File) to students and staff, you need to validate it.

> [!NOTE]
> All the instructions below assume you have called your [Portfolio Rubric File](Creating-the-Portfolio-Rubric-File) `abc12345.toml`

> [!TIP]
> The steps below need to be processed whilst creating/editing the TOML file as per the instructions at [Portfolio Rubric File](Creating-the-Portfolio-Rubric-File). It is recommended that you keep both these Wiki pages open.

***
## Step 1 - Validate TOML File Formatting

The first step is to validate that you have not made any syntax errors in your TOML file. Execute: 

```bash
portfolio_chkconfig –n abc12345.toml
```

This program will load the TOML file and validate the formatting. If there are no issues, it will print to the screen that the Portfolio configuration has been validated. See below for an example screenshot for a successful validation.
<img width="2109" alt="chkconfig_noerrors" src="https://github.com/user-attachments/assets/f6b50006-344b-49c6-92a7-88cd955e51cc" />


If there are Syntax errors in your file, it will locate and display exactly what you got wrong. In the example below, I have deliberately created an error:
<img width="2109" alt="chkconfig_errors" src="https://github.com/user-attachments/assets/49114af5-e332-48cd-8f76-38c09fe311f7" />

In this case the error messages are telling me that the section `[grading]` is missing the `max_bonus_marks` configuration item. It also is listing the entire `[grading]` section to show what has been set.

> [!TIP]
> The error messages are an automated part of the Python system and are geared towards a programmer. Some of the messages are obvious,
> others less so. Perhaps ask the AI to decode them if you do not understand.

> [!NOTE]
> The validator will not only ensure that you have all the required parameters, but that they are of the correct type and format. Please read the error messages carefully.

If you are having issues trying to figure things out, you can get the application to print some debugging messages by attaching either `-v` or `-vv` to the end of the command line (see above for more information) 

> [!WARNING]
> The application will terminate at the first error it finds, if you have multiple errors, you will need to execute the application multiple times in order to correct them all.

***
## Step 2 – Validate Canvas Configuration 

Now that you have confirmed the format of your Portfolio Configuration TOML file, you now need to validate it against the Canvas Shell to ensure that you have properly specified both the Unit and Assessment information within the Configuration file. 

In order to do this, you need to give permission for the Portfolio Calculator tools to access Canvas on your behalf, this is done via a Canvas API Token that you should have already generated and saved as per the instructions in [Canvas API Token File](Creating-the-Canvas-Configuration-File)

You will now run the `portfolio_chkconfig` application with the Canvas TOML file as an option. Assuming you saved your Canvas Token in a file called `canvas.toml`, execute the command:

```bash
portfolio_chkconfig –n abc12345.toml -c canvas.toml
```

> [!TIP]
> Notice that we are still using the `–n` flag to ensure that we are not displaying the configuration detail. This will come later. Also
> notice the use of the new optional command (`-c`) to specify the Canvas configuration file.

As before, the program will load and validate the format of your Portfolio Configuration file, it will then use the Canvas Token to connect to Canvas and: 

 - Ensure there is a Unit you have access to that matches the Unit Code in the Portfolio configuration 
 - Access the most recent version of that Unit on Canvas 
 - Ensure that the Portfolio Base and Portfolio Bonus assignments you specified in the Portfolio configuration exist as assignments within Canvas
 - Ensure that all Portfolio Assessments you specified in the `[assessments]` block in the Portfolio configuration exist as assignments within Canvas
 - If your Portfolio supports a **Free Spin**, ensure that the **Free Spin** assignment you specified in the Portfolio configuration exists as an assignment within Canvas 

If there are no issues, you will see output similar to below confirming that the Portfolio Configuration TOML file matches the Canvas shell assessments:
<img width="2109" alt="chkcanvas_noerrors" src="https://github.com/user-attachments/assets/ddea5f19-44c0-430e-a611-a25ab2d6dbe2" />

If any of these tests fail, an appropriate error message will be displayed to help you fix the errors in your Portfolio Configuration file, see example below where two assessment names do not exist on Canvas:

<img width="2109" alt="chkcanvas_errors" src="https://github.com/user-attachments/assets/d21b70ec-541e-46db-be11-d35650cf9fd9" />

> [!TIP]
> If you are having trouble understanding the problem, appending `–v` or `–vv` to the command will display extra information as to the issues. 

***
## Step 3 – Validate Portfolio Details 

Once your TOML file has been validated for correctness, and you have confirmed that it is properly configured to communicate with Canvas, you can re-run the `portfolio_chkconfig` application to both validate and provide an interactive interface to inspect the Portfolio configuration. 

To do this, simple remove the `-n` flag from the command and execute: 

```bash
portfolio_chkconfig abc12345.toml
```

> [!NOTE]
> You do not need to remove usage of the `–c` option to verify against Canvas. It is recommended to do this as Canvas Validation takes time
> and once you have completed this at Step 2, there is no need to keep specifying this option unless you absolutely need to confirm the
> Canvas setup again. 

The interactive session will fill the screen with a tabbed interface where each tab will display a different aspect of the Portfolio Configuration. If the content does not fit on the screen, it will be accompanied by a scroll bar: 

 - **Summary Tab** – A brief summary of the Portfolio setting and grading scheme 
 - **Canvas Tab** – A list of all the configured Portfolio Assessments within Canvas, along with all available grades 
 - **X Portfolio Tab** – Each tab provides information for a Portfolio at that level. In most cases there will be four tabs (HD, D, C, P). Each tab will list the minimum requirements to achieve that Portfolio level AND how Bonus Marks are calculated at that level 
 - **Fail Portfolio Tab** – Describes how a final mark is calculated if a student Fails the Portfolio 
 - **Model Tab** – A low-level view of the configured TOML file as seen by the actual Calculator when calculating results 

This interface is a text version of the `portfolio_rubric` GUI. More details about how to read the data is available at [Portfolio Rubric Viewer](Portfolio-Rubric-Viewer). (Screenshot below)
<img width="2109" alt="textviewer" src="https://github.com/user-attachments/assets/59f71f55-fefb-492c-b823-d993aab68620" />

You can Navigate the Application via: 

 - Mouse – The interface is fully driveable via the mouse by clicking on the tab headers. The mouse can also be used to manage the scroll bars
 - Keyboard:
    - Tab can be used to swap focus between the tabs themselves and the Tab content 
    - If the tabs are selected, Left and Right arrows can be used to move between the Tabs
    - If the content is selected, Up and Down arrows can be used to manage the scroll bar
    - The footer contains a list of shortcuts that always work to select each individual Tab

The footer contains five more options, 1) Quit; 2) Show Help; 3) Change Theme; 4) Save Screenshot; and 5) palette. All of these options can be selected either by clicking on them with the mouse, or entering the displayed keypress. 

The functionality of these options are: 
| Key      | Label             | Functionality |
|----------|-------------------|---------------|
| `q`      | `Quit`            | Obviously terminates the application |
| `F1`     | 'Show Help`       | Brings up a panel to the right with a detailed description of all the navigation options. This panel is ONLY removable via the pallete option below |
| `F2`     | `Change Theme`    | The user interface has 21 different themes that you can select from to change the display. Selecting this will open a theme selected in the top left of screen |
| `F3`     | `Save Screenshot` | Take a screenshot of the current display and save it to file |
| `Ctrl-p` | `palette`         | Opens a menu in the top left of the screen with options to perform each of the four items listed above including the option to Hide the Help Panel |

> [!TIP]
> You may find it more convenient to validate the Portfolio details using the [Portfolio Rubric Viewer](Portfolio-Rubric-Viewer).

***
# Releasing the Validated TOML File

Once you have confirmed and validated your TOML file, you should make it available to students and other staff.

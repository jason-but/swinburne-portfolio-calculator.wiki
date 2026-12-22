Creating the Portfolio TOML File 

Please use the provided template and instructions to put together a TOML file to describe your Portfolio 
It would be easier if your TOML file is located in your Virtual Environment directory. All the examples below assume a TOML file called abc12345.toml 

 Application portfolio_chkconfig – Validate the Portfolio TOML File 

The first of the two installed applications in portfolio_chkconfig 

You may check the options for running this by executing the command with the –h flag. The output will be as below: 

(portfoliotest) jbut ~/Documents/portfoliotest $ portfolio_chkconfig –h 
usage: portfolio_chkconfig [-n] [-h] [-v] [-V] portfolio_config 
 
Check and validate a Portfolio TOML Configuration file. Once the format and contents of the file are validated, a scrollable interface is provided to allow inspection of the Portfolio parameters and calculation process 
 
Portfolio configuration: 
  portfolio_config  Path to the Portfolio TOML Configuration file 
 
Canvas; 
  -c, --canvasapi_config CANVASAPI_CONFIG 
                    Path to the TOML Configuration file containing your Canvas API Token 
 
Output: 
  -n, --no-display  Do not display Portfolio Configuration, only validate the TOML file 
 
Extra functionality: 
  -h, --help        Show this help message and exit 
  -v, --verbose     Verbose mode. Causes portfolio_chkconfig to print debugging messages while running. Multiple -v options increase the verbosity. The maximum is 2. 
  -V, --version     show program's version number and exit 
 
Part of the swinburne_portfolio_calculator package (v0.0.1) 

Step 1 – Validate TOML File Formatting 

The first step is to validate that you have not made any syntax errors in your TOML file. Please execute: 

portfolio_chkconfig –n abc12345.toml 

This program will load the TOML file and validate the formatting. If there are no issues, it will print to the screen that the Portfolio configuration has been validated. 

If there are Syntax errors in your file, it will locate and display exactly what you got wrong 

NOTE: The error messages are an automated part of the Python system and are geared towards a programmer. Some of the messages are obvious, others less so. Perhaps ask the AI to decode them if you do not understand 

If you are having issues trying to figure things out, you can get the application to print some debugging messages by attaching either -v or -vv to the end of the command line (see help message above for more information) 

Step 2 – Validate Canvas Configuration 

Now that you have confirmed the format of your Portfolio Configuration TOML file, you now need to validate it against the Canvas Shell to ensure that you have properly specified both the Unit and Assessment information within the Configuration file. 

In order to do this, you need to give permission for the Portfolio Calculator tools to access Canvas on your behalf, this is done via a Canvas Token. 

The Canvas API Key 

The first step is to generate a Canvas API Token. To generate a key, you must login to Canvas and: 

Click on Account in the top left of the page 

Select Settings from the menu that appears 

Scroll to the bottom of the Approved Integrations section 

Click on + New access token 

On the page to create: 

Provide a Purpose for the Access Token. This can be whatever you like but you can call it Portfolio Calculator if you have no imagination 

Set Expires as the Token expiry date. I set mine to never. Setting another date means you will need to regenerate the token at some point 

Click on Generate Token 

The token will be displayed to screen, copy and paste it into a file immediately. Once you exit from the page, Canvas will not allow you to view it again 

The Token itself MUST be kept private. This token will allow any application or user to access all of your Canvas Shells and update change anything. Do NOT provide this token to other people or students. Do not save this token in a shared directory 

You may revoke your Token at any point via the Account->Settings page if it is compromised in any way or you no longer need it 

Once you have generated your token, you need to save it in a TOML file in the Virtual Environment folder 

The contents of this file need to match: 

# ── Canvas API Token ──────────────────────────────────────────────────── 
# This file contains the API Token to allow the Portfolio Calculator to 
# access Canvas to download/upload results 
# 
# NOTE: The contents of this file are sensitive, DO NOT SHARE 
# ──────────────────────────────────────────────────────────────────────── 
canvas_token = ”paste-your-long-canvas-token-here”  
 

The commented contents can be modified, but it is important that: 

The entire Canvas Token from the Canvas web site is pasted into this file 

The Token as provided MUST be contained within quotation marks 

Validating Configuration 

You will now run the portfolio_chkconfig application with the Canvas TOML file as an option. Assuming you saved your Canvas Token (as above) in a file called canvas.toml, execute the command: 

portfolio_chkconfig –n abc12345.toml -c canvas.toml 

Notice that we are still using the –n flag to ensure that we are not displaying the configuration detail. This will come later. Also notice the use of the new optional command (-c) to specify the Canvas configuration file. 

As before, the program will load and validate the format of your Portfolio Configuration file, it will then use the Canvas Token to connect to Canvas and: 

Ensure there is a Unit you have access to that matches the Unit Code in the Portfolio configuration 

Access the most recent version of that Unit on Canvas 

Ensure that the Portfolio Base and Portfolio Bonus assignments you specified in the Portfolio configuration exist as assignments within Canvas 

Ensure that all Portfolio Assessments you specified in the [assessments] block in the Portfolio configuration exist as assignments within Canvas 

If your Portfolio supports a Free Spin, ensure that the Free Spin assignment you specified in the Portfolio configuration exists as an assignment within Canvas 

If any of these tests fail, an appropriate error message will be displayed to help you fix the errors in your Portfolio Configuration file. If you are having trouble understanding the problem, appending –v or –vv to the command will display extra information as to the issues. 

Step 3 – Validate Portfolio Details 

Once your TOML file has been validated for correctness, and you have confirmed that it is properly configured to communicate with Canvas, you can re-run the portfolio_chkconfig application to both validate and provide an interactive interface to inspect the Portfolio configuration. 

To do this, simple remove the -n flag from the command and execute: 

portfolio_chkconfig abc12345.toml 

NOTE: You do not need to remove usage of the –c option to verify against Canvas. I have specified this as the Canvas Validation takes time and once you have completed this at Step 2, there is no need to keep specifying this option unless you absolutely need to confirm the Canvas setup again. 

The interactive session will fill the screen with a tabbed interface where each tab will display a different aspect of the Portfolio Configuration. If the content does not fit on the screen, it will be accompanied by a scroll bar: 

Summary Tab – A brief summary of the Portfolio setting and grading scheme 

Canvas Tab – A list of all the configured Portfolio Assessments within Canvas, along with all available grades 

X Portfolio Tab – Each tab provides information for a Portfolio at that level. In most cases there will be four tabs (HD, D, C, P). Each tab will list the minimum requirements to achieve that Portfolio level AND how Bonus Marks are calculated at that level 

Fail Portfolio Tab – Describes how a final mark is calculated if a student Fails the Portfolio 

Model Tab – A low-level view of the configured TOML file as seen by the actual Calculator when calculating results 

You can Navigate the Application via: 

Mouse – The interface is fully driveable via the mouse by clicking on the tab headers. The mouse can also be used to manage the scroll bars 

Keyboard: 

Tab can be used to swap focus between the tabs themselves and the Tab content 

If the tabs are selected, Left and Right arrows can be used to move between the Tabs 

If the content is selected, Up and Down arrows can be used to manage the scroll bar 

The footer contains a list of shortcuts that always work to select each individual Tab 

The application also supports a handful of other Features 

The footer contains five more options, 1) Quit; 2) Show Help; 3) Change Theme; 4) Save Screenshot; and 5) palette. All of these options can be selected either by clicking on them with the mouse, or entering the displayed keypress. 

The functionality of these options are: 

Quit – Obviously terminates the application 

Show Help – Brings up a panel to the right with a detailed description of all the navigation options. This panel is ONLY removable via the pallete option below 

Change Theme – The user interface has 21 different themes that you can select from to change the display. Selecting this will open a theme selected in the top left of screen 

Save Screenshot – Take a screenshot of the current display and save it to file 

palette – Opens a menu in the top left of the screen with options to perform each of the four items listed above including the option to Hide the Help Panel 

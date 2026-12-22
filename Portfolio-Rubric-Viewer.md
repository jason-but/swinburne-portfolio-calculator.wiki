The **Portfolio Rubric Viewer** is one of the four applications installed by this package. It is intended to be executed by all users (students or staff) to:
 - Display information about the portfolio configuration file provided by the Unit Convenor
 - Display the rubric settings and requirements to achieve each grade
 - Display grade calculation information

The application name is `portfolio_rubric`

***
# Command help

Executing the command with the `-h` or `--help` parameters will print usage to the screen. The output is shown below.

```bash
$ portfolio_rubric -h
usage: portfolio_rubric [-h] [-V] portfolio_config

Portfolio Rubric Viewer - Graphical tool to view the Portfolio Rubric, rules, and calculation process. The configuration file is validated on startup. If valid, the configuration is displayed in a tabbed interface, otherwise the validation errors are displayed.

Portfolio configuration:
  portfolio_config  Path to the Portfolio TOML Configuration file

Extra functionality:
  -h, --help        Show this help message and exit
  -V, --version     show program's version number and exit

Part of the swinburne_portfolio_calculator package (v0.0.1)
```

***
# Running the viewer

> [!TIP]
> The Portfolio TOML Configuration file will be provided by the Unit Convenor and will typically be available for download on Canvas

Assuming the portfolio file is named `abc12345.toml`, you can execute the viewer by running `portfolio_rubric abc12345.toml`

> [!WARNING]
> - If there is an error in the provided TOML file, the application will display a summary of the error, please notify the Unit Convenor so that they can fix it
> - Do **NOT** modify the provided TOML file

Once the TOML file is loaded and validated, a GUI program will run with multiple tabs summarising the Portfolio. The contents of these tabs are summarised below.

***
## Overview Tab

The Overview Tab provides a basic summary of the Portfolio Rubric. The screenshot below is for the **TNE30024** Portfolio from Sem 1 2027.
<img width="2002" alt="viewer_overview" src="https://github.com/user-attachments/assets/a417a374-5081-4ab9-a7fb-20c6d571c466" />

In this case you can see that:
 - If you pass the Portfolio, the **Base Grade** will be one of 50, 60, 70, or 80
 - You can earn **Bonus Marks** in the range 0 to 15 inclusive
 - If you fail the Portfolio, the **Base Grade** will be one of 0, 20, 25, 30, 35, 40, 45
 - This Portfolio supports the concept of a **Free Spin**

> [!TIP]
> Not all Portfolio/Units will support the **Free Spin** concept. Where implemented it is done as a considered part of the Grading Rubric.
> Where excluded, this is a deliberate decision based on the Portfolio Design.

***
## Canvas Tab

The Canvas Tab provides a list of the assessments within Canvas that make up the Portfolio, and the grades achievable for each of these assessments. The screenshot below is for the **TNE30024** Portfolio from Sem 1 2027.
<img width="2002" alt="viewer_canvas" src="https://github.com/user-attachments/assets/2118e35e-d37c-4900-acfc-d715fe6603ba" />

For this example you can firstly see the configured Canvas URL, followed by two tables.

### Portfolio Assessments

This table lists all the Canvas Assessments that make up the Portfolio
 - The first column lists the actual Assessment name in Canvas
 - The second column lists the short-name used to display the assessment in the Calculator
 - The third column lists the available grades a student can score for this assessment
 - The fourth column is only listed **IF** the Portfolio supports the **Free Spin**. Hovering over the ℹ️ icon will display more information about how the **Free Spin** work. This column indicates whether an assessment can be considered for a **Free Spin**

### Other Assessments

This table lists other Canvas Assessments relevant to the Portfolio

***
## Individual Grade Tabs

The next set of tabs show the requirements and calculations to achieve a grade at the nominated level. The screenshot below is for the **Distinction** grade in the **TNE30024** Portfolio from Sem 1 2027.
<img width="2002" alt="viewer_grade" src="https://github.com/user-attachments/assets/18fa2ef8-33d8-4397-9826-1fd9a0f592cd" />

The display is split into two sections, the left describes how the **Base Mark** is allocated for this grade, while the right describes how the **Bonus Marks** are allocated for this grade.

### Base Grade Calculation

This section begins with a list of rules of the requirements to get this **Base Grade** along with the actual allocated grade.

The table displays the minimum requirements in each of the assessments to achieve this **Base Grade**.

If the Portfolio supports a **Free Spin**, hovering over the ℹ️ icon will provide more information about how this is applied.

### Bonus Mark Calculation

This section begins with a list of rules for how the **Bonus Marks** are calculated, starting with a calculation of your bonus weight, and then the conversion from the bonus weight to **Bonus Marks**

The table lists the weights achieved for each assessment

> [!TIP]
> Negative weights are common for Portfolios with a **Free Spin**:
> - This ensures you are not rewarded further than the actual **Free Spin** itself
> - Only one negative will apply as a maximum of one assessment can be claimed with the **Free Spin**
> - If the bonus weight is negative, you will **NOT** receive negative **Bonus Marks**, **Bonus Marks** (in this case) are capped to the range [0, 15]

***
## Fail Tab

The Fail Tab provides a summary of how your final **Base Marks** are calculated if you **Fail** the Portfolio. The screenshot below is for the **TNE30024** Portfolio from Sem 1 2027.
<img width="2002" alt="viewer_fail" src="https://github.com/user-attachments/assets/f37b2e3f-7c94-4421-b00d-8f6e5195ec62" />

The screen first explains the rules in calculation before providing a Table of marks.

> [!WARNING]
> In this example, the maximum grade achievable for a Failed Portfolio is 45, only marks within the **Fail Mark Bands** will be allocated.

***
### Special Cases Tab

This Tab is **ONLY** present if the Unit Convenor has determined that some Portfolio outcomes are a **Special Case**. The screenshot below is for the **TNE20002** Portfolio from Sem 1 2027 where such a case exists.
<img width="2002" alt="viewer_special" src="https://github.com/user-attachments/assets/6b6881be-b88b-4b0c-b4dc-8375c2738037" />

A **Special Case** is defined by a student meeting an exact outcome for all assessments in the Portfolio. In this case, the default calculator is **NOT** used and a fixed grade is allocated instead.

For the example above, a **Base Mark** of 36 with 4 **Bonus Marks** will be awarded if the student has achieved exactly **ALL** the results on the left table. Normally, a fail for **MidSemSkills** assessment would result in a **Base Mark** of 30(P), however this **Special Case** allows for a different result.

***
# Summary

The `portfolio_rubric` application is intended to be used to explain how the calculator arrives at its final grades in a simple and easy to read to format.

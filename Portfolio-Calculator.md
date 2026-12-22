The **Portfolio Calculator** is one of the four applications installed by this package. It is intended to be executed by all users (students or staff) to:

 - Display current assessment grades
 - Calculate the current Portfolio Grade
 - Calculate a grade where all unsubmitted assessments either achieve the minimum passing grade or the maximum grade
 - Allow users to select grades for unsubmitted assessments to see the impact on the final grade

> [!NOTE]
> The application behaves differently when executed by Students vs Staff:
> - Students will see a calculator that provides only their results
> - Staff will have a dropdown box allowing them to run the tool for all selected students

The application name is `portfolio_calculator`

> [!WARNING]
> No screenshots are provided here as doing so will display student results.

***
# Command help 

Executing the command with the `-h` or `--help` parameters will print usage to the screen. The output is shown below.

```bash
$ portfolio_calculator -h
usage: portfolio_calculator [-s ID [ID ...]] [-c CLASS [CLASS ...]] [-h] [-v] [-V] portfolio_config canvasapi_config

Portfolio Explorer - Interactive NiceGUI tool to view current Portfolio results and explore possible outcomes for unsubmitted assessments When run by a staff member, all (filtered) students in the unit can be selected. When run by a student, only their own results are available.

Portfolio configuration:
  portfolio_config      Path to the Portfolio TOML Configuration file
  canvasapi_config      Path to the TOML Configuration file containing your Canvas API Token

Canvas:
  -s, --filter-students ID [ID ...]
                        Only select specified students
  -c, --filter-classes CLASS [CLASS ...]
                        Only select students where CLASS is part of the Section Name (NOTE: If --filter-students) is also specified will select students that meet both conditions

Extra functionality:
  -h, --help            Show this help message and exit
  -v, --verbose         Verbose mode. Causes portfolio_calculator to print debugging messages while running. Multiple -v options increase the verbosity. The maximum is 2.
  -V, --version         show program's version number and exit

Part of the swinburne_portfolio_calculator package (v0.0.1)
```

> [!NOTE]
> Only brief usage information is provided due to this program still being in testing phase.

# Required Files

The Unit Convenor will provide you with the [Portfolio Rubric File](Creating-the-Portfolio-Rubric-File). This file must be passed to the program as the `portfolio_config` parameter.

You must create the Canvas Token TOML file as per [Canvas API Token File](Creating-the-Canvas-Configuration-File). This file must be passed to the program as the `canvasapi_config` parameter.

# Student Users

The `-s` and `-c` options have no functionality for students.

Run the program as:

```bash
portfolio_calculator portfolio.toml canvas.toml`
```

# Staff Users

The `-s` and `-c` options have the same functionality as for the [Portfolio Resulting](Portfolio-Resulting) application.

As an example, to run the program for students in **Lab 1-3**, execute:

```bash
portfolio_calculator portfolio.toml canvas.toml`-c "Lab 1-3"
```

# Usage

Should hopefully be self-explanatory

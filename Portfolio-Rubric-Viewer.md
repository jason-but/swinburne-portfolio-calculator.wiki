The **Portfolio Rubric Viewer** is one of the four applications installed by this package. It is intended to be executed by all users (students or staff) to:
 - Display information about the portfolio configuration file provided by the Unit Convenor
 - Display the rubric settings and requirements to achieve each grade
 - Display grade calculation information

The application name is `portfolio_rubric`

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

# Running the viewer

> [!TIP]
> The Portfolio TOML Configuration file will be provided by the Unit Convenor and will typically be available for download on Canvas

Assuming the portfolio file is named `abc12345.toml`, you can execute the viewer by running `portfolio_rubric abc12345.toml`

> [!WARNING]
> - If there is an error in the provided TOML file, the application will display a summary of the error, please notify the Unit Convenor so that they can fix it
> - Do **NOT** modify the provided TOML file

Once the TOML file is loaded and validated, a GUI program will run with multiple tabs summarising the Portfolio. The contents of these tabs are summarised below.

## Overview Tab

The Overview Tab provides a basic summary of the Portfolio Rubric. The screenshot below is for the **TNE30024** Portfolio from Sem 1 2027.
<img width="2002" height="1535" alt="viewer_overview" src="https://github.com/user-attachments/assets/a417a374-5081-4ab9-a7fb-20c6d571c466" />

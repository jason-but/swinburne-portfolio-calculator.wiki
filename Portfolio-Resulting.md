The **Portfolio Results Tool** is one of the four applications installed by this package. It is intended to be used by **Teaching Staff** to get final results and result details for all students in the Unit or within a nominated class. The program will download all assessments, calculate final Portfolio **Base** and **Bonus Marks**, and optionally:
 - Generate a spreadsheet with results
 - Upload calculated results back to Canvas

> [!NOTE]
> Students may use application however their access/functionality is limited:
> - Spreadsheet generation will only download their own details/results
> - Students are unable to upload results back to Canvas
> The [Portfolio Calculator](Portfolio-Calculator) is more useful in that it allows experimenting with the impact of different results for
> unsubmitted assessments. This tool only calculates the final result.

The application name is `portfolio_results`

> [!WARNING]
> No screenshots are provided here as doing so will display student results.

***
# Command help 

Executing the command with the `-h` or `--help` parameters will print usage to the screen. The output is shown below.

```bash
$ portfolio_results -h
usage: portfolio_results [-s ID [ID ...]] [-c CLASS [CLASS ...]] [-o] [-x PATH [FILENAME ...]] [-u] [-h] [-v] [-V] portfolio_config canvasapi_config

Portfolio Calculator - description placeholder

Portfolio configuration:
  portfolio_config      Path to the Portfolio TOML Configuration file
  canvasapi_config      Path to the TOML Configuration file containing your Canvas API Token

Canvas:
  -s, --filter-students ID [ID ...]
                        Only select specified students
  -c, --filter-classes CLASS [CLASS ...]
                        Only select students where CLASS is part of the Section Name (NOTE: If --filter-students) is also specified will select students that meet both conditions
  -o, --select-offering
                        Select from all offerings of the Unit instead of the most recent

Output:
  -x, --excel-path PATH [FILENAME ...]
                        Generate Excel Spreadsheet containing Portfolio results. PATH specifies the location to save the file. FILENAME specifies the filename (must end in ".xslx"). If not specified and filename will be created using the Unit Name in the Portfolio configuration file
                        (portfolio_config)
  -u, --upload-canvas   Upload calculated Portfolio results back to Canvas Gradebook

Extra functionality:
  -h, --help            Show this help message and exit
  -v, --verbose         Verbose mode. Causes portfolio_results to print debugging messages while running. Multiple -v options increase the verbosity. The maximum is 2.
  -V, --version         show program's version number and exit

Part of the swinburne_portfolio_calculator package (v0.0.1)
```

The application supports multiple options, the two required options are:
| Parameter          | Description                                                                                                       |
|--------------------|-------------------------------------------------------------------------------------------------------------------|
| `portfolio_config` | TOML file containing Portfolio configuration (see: [Portfolio Rubric File](Creating-the-Portfolio-Rubric-File))   |
| `canvasapi_config` | TOML file containing your Canvas API Token (see: [Canvas API Token File](Creating-the-Canvas-Configuration-File)) |

See the descriptions above for usage of the other options.

> [!NOTE]
> All examples below assume that the Portfolio file is called `abc12345.toml` and the Canvas Token file is called `canvas.toml`

***
# Obtaining a Results Summary

Running the application without selecting one of the output options will:
 - Connect to Canvas
 - Download and calculate Portfolio Results for **ALL** students in the **MOST RECENT** offering of the Unit as specified in the Portfolio Configuration file
 - Display a summary of the final grade distribution to screen

Execute:
```bash
portfolio_results abc12345.toml canvas.toml
```

***
# Modification of Canvas Interaction

The application provides a handful of flags that modify how it interacts with Canvas. These flags are **NOT** mutually exclusive, so you can combine them at will. Providing none of these three flags specify the default interaction as listed above, where the calculator will run on: 
 1. The **MOST RECENT** offering of the Unit in Canvas.
 2. **ALL** students enrolled in the Unit.

## Select Offering (`-o`/`--select-offering`)

If you specify this flag, then after communicating with Canvas, the application will provide a menu listing all available offerings of this Unit within Canvas. It will then prompt you to select which semester/year you wish to calculate results for.

> [!TIP]
> Use this flag if you wish to (re)calculate results for Units offered in previous semesters.

This is optional as in most cases you want to calculate results for the current Unit. It should be used sparingly, particularly where the calculation rubric changes from semester-to-semester as results will be calculated using the current rubric. 

## Filter Students (`-s`/`--filter-students`)

This parameter allows you to provide a list of student IDs to the application. If provided, then:

 - Access Canvas and **ONLY** download student information for the listed IDs **IF** they are enrolled in the Canvas Shell (specification of an ID not enrolled in the Unit will not cause a problem but obviously that student will not be included in the output).
 - Download Portfolio assessments for the filtered students.
 - Calculate the results for the filtered students.

An example of using this parameter to calculate results for only four students is:

```bash
portfolio_results abc12345.toml canvas.toml -s 123456789 234567890 987654321 876543210
```

Downloading the Canvas Gradebook is particularly slow, this option is useful if you only want results for a handful of students as it can dramatically decrease the time taken speaking to Canvas.

> [!TIP]
> Use this option if you need to get results for only one or two students, or if you believe there is an error in the calculation for a
> particular student. This option in combination with the debug mode (`-vv`) can be useful as it will print detailed information about how
> the student grade was calculated, and reduces the on-screen clutter. It can be used to good effect to speed up the debugging process.

## Filter Classes (`-c`/`--filter-classes`)

This parameter allows you provide a list of Class (or Lab) IDs as defined in the Canvas Section filter. If provided, only students enrolled in the nominated Classes will have results calculated.

An example of using this parameter to calculate results for students in two labs is:

```bash
portfolio_results abc12345.toml canvas.toml -c “Lab 1-2" “Lab 1-4"
```

In this case, the calculated results will only be performed for students enrolled in Sections that start with **Lab 1-2** and **Lab 1-4**. You can see the current Section names by browsing to the **Canvas Gradebook**, then select **Apply Filters**, and select **Sections**.

> [!TIP]
> This option can be used by the Convenor to prepare a bespoke spreadsheet for a Lab/Class supervisor that only includes their students.
>
> The Lab Supervisor can also run the program themselves to self-generate a Portfolio Results Spreadsheet for their classes.

You do need to be careful with the Class names provided as the filtering is done based on whether the provided string is contained within the **Section** name. As such:

 - **Lab** will match all Lab classes and therefore likely all students.
 - **THU** will match all labs and tutorial classes run on a Thursday.

Typically provision of the Lab/Class string and corresponding numbers is enough to uniquely identify a single class.

## Combining Filter-Students and Filter-Classes

When both filtering options are provided in tandem, then only students who match both filters will be selected. In simple terms, you can consider this option as:

> Select all students nominated by `--student-filter` but **ONLY** if those students are enrolled in one of the classes nominated by `--class-filter`

## Combination with Application Output Options

The Canvas Interaction options (`-o`, `-s`, and `-c`) can be combined with any of the output options in the next section. These (Canvas options) impact on which students are selected for calculation, not on what is done post-calculation.

***
# Result Output Options

By default, the application will download Portfolio Assessments and calculate the Portfolio **Base** and **Bonus Marks** for all selected students. Then a simple grade distribution will be printed to screen.

The application also provides two options for different mechanisms for outputting results. These options can be used both separately and together.

## Generate a Spreadsheet (`-x`/`--excel-path`)

Specification of this option will cause the calculator to output the Portfolio results to an Excel spreadsheet. This parameter can be provided in two different ways: 
 - `--excel-path directory` - The application will create an Excel Spreadsheet in the specified directory. The Spreadsheet filename will be in the format `ABC12345_Portfolio.xlsx`, where `ABC12345` is the Unit Code as defined in the Portfolio configuration file.
 - `--excel-path directory filename` - The application will create an Excel Spreadsheet in the specified directory. The spreadsheet filename will be `filename`

> [!NOTE]
> The application will check that `directory` is an existing directory name and that `filename` – if provided – is a valid filename and ends
> in `.xlsx`

The Spreadsheet will contain multiple pages, including: 

 - **Summary** sheet with summary of Portfolio details and grade distribution.
 - **Results** sheet listing:
   - All students.
   - Their Portfolio Base/Bonus/Total marks.
   - Summary statement of which assessments led to receiving their Base Mark.
   - Row coloured Green if student scored highest Portfolio band.
   - Row coloured Red if student failed Portfolio.
 - **Details** sheet listing: 
   - All students.
   - Their Portfolio Base/Bonus/Total marks.
   - Colour-coded student result for each Portfolio assessment.
   - If the Portfolio supports a **Free Spin**, a colour-coded column indicating whether that student used their **Free Spin** during semester or not.
 - Pairs of **Results**/**Details** for each Portfolio Grade Level:
   - Containing only students whose total mark reaches the nominated Portfolio Level.
   - No colour coding of highest/Fail in Results spreadsheet.
   - If no student result falls into a band, that pair of Spreadsheets is **NOT** included in the output.
 - **Possible <Max Level>** sheet (eg. **Possible HD** but changes depending on highest Portfolio **Base Grade**).
   - List students who have currently failed but **COULD** still achieve a HD if all pending submissions are graded at the highest possible level.
   - Worksheet will **ONLY** be present **IF** any students meet the criteria above.
   - Similar to **Details** sheets except student result for each assessment will be:
     - All non-submitted assessments will display the highest grade the student could achieve.
     - Colour coded as 1) Green for submitted and passed; 2) Red for submitted and failed; and 3) Blue for not submitted and signifies potential result.
 - **Fail Results** sheet listing:
   - All failing students.
   - Their Portfolio Base/Bonus/Total marks.
   - Summary statement of which assessments are missing from their Portfolio causing them to Fail.
   - Summary statement of all their results for all portfolio items.
 - **Fail Details** sheet listing:
   - All failing students.
   - Their Portfolio Base/Bonus/Total marks.
   - Colour-coded student result for any mandatory Portfolio assessment items that at least **ONE** student has failed. *This reduces the columns down to only those relevant for these students failing*.
 - **Possible Pass** sheet listing:
   - All failing students.
   - Similar to Details sheets except student result for each assessment will be:
     - All non-submitted assessments will display the lowest possible passing grade the student could achieve.
     - Colour coded as 1) Green for submitted and passed; 2) Red for submitted and failed; and 3) Blue for not submitted and signifies potential result.

> [!NOTE]
> The **Possible <Max Level>** worksheet is intended to be used near the end of semester to determine which students may still achieve
> the highest grades to prioritise marking their Projects or similar final assessments first.

> [!NOTE]
> The **Possible Pass** worksheet is intended to be used to help identify what students need to complete in order to pass, **AND** their
> likely passing grade if they are given an opportunity to Pass any missing mandatory assessments.

> [!TIP]
> All **Result** and **Details** sheets have a filter applied, allowing you to filter and sort the data on those worksheets.

## Upload to Canvas (`-u`/`--upload-canvas`)

> [!WARNING]
> This option is to be used **ONLY** by the Unit Convenor to finalise results in Canvas.

> [!NOTE]
> This option will fail for student users.

If specified, then this will cause the application to upload the Portfolio **Base Mark**, along with feedback on why this **Base Mark** was calculated, and the Portfolio **Bonus Marks** back to the Canvas Gradebook using the assessment names from the Portfolio configuration file.

> [!NOTE]
> This feature is currently **not implemented** until further testing is complete.

***
# Debugging Options

As a predominately staff tool, the application supports outputting debug messages while running to help decipher any issues.

### `-v`/`--verbose``

Specifying this flag will increase the level of output while the program is running. It may help identify any obvious issues.

### `-vv`/`--verbose --verbose`

Specifying the flag twice will increase the level of output.  In particular, this will cause detailed information about how each student’s Base/Bonus grade was calculated.

> [!WARNING]
> This option will print **A LOT** of text to the screen, approximately one full screen worth for each student, so specifying this while
> calculating all student results will not be useful. Instead, this is particularly useful to debug an unexpected result for a handful of
> students. Running the program selecting a single student with this level of debugging can help you determine exactly why a grade was
> calculated for that student, and more importantly, if the grade was correct or there is an error in your Portfolio configuration file.

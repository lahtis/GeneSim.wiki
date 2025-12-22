# NameGen v1.2.0 - User Manual
**NameGen** is a powerful C-based command-line utility designed to generate authentic Finnish names from seven historical periods (1860s–1920s). It supports single characters, couples, and full families with logical age-consistency and professional data export options.

## 1. Quick Start
**Installation**
1. Ensure namegen executable and config.ini are in the same folder.
2. Ensure the /data folder (containing the CSV name files) is in the same directory.
3. Windows Users: For correct Finnish characters (ä, ö), run chcp 65001 in your terminal before launching.

## Running Modes
* Interactive Mode: Simply run ./namegen without arguments to follow the step-by-step wizard.
* CLI Mode: Use flags (see below) for automation, batch generation, and data export.

# 2. Command Line Arguments
**Core Flags**

Flag (Short) | Flag (Long) | Description | Default
-- | -- | -- | --
-n <num> | --count | Number of units (names/couples/families) to create. | 1
-p <1-7> | --period | Historical era (1=1860s, 7=1920s, 0=Random). | 7
-g <M/F> | --gender | Gender (M/F). | M
-A | --age | Include birth year/age in output. | Off
-s <num> | --seed | (v1.2.0) Fixed seed for reproducible results. | Random

## 2.1 Output Formatting (v1.2.0)

Flag (Short) | Flag (Long) | Description
-- | -- | -- 
-o <type> | --output | Format: text (default), json, or csv.
-v | --verbose | Show debug info (e.g., how many names were loaded).

## 2.2 Generation Modes
Flag | Mode | Description
-- | -- | -- 
none | singe | Generates individual names.
-P | Couple | Generates a pair (M+F) with a shared surname.
-F | Family | Generates a full family (Parents + Children).
-R | Random | Used with -F to randomize number of kids (1-5).

## 2.3 Name Customization
* -M <1-3>: Set maximum number of middle names.
* -m <0-100>: Probability (%) of receiving a middle name.
* -S <name>: Force a specific surname for everyone generated.
* -L: Disable surname generation entirely.

# 3. Professional Usage Examples
## 3.1. Narrative Creation (Text)
Generate 3 female names from the 1890s (Period 4) with middle name changes and birth years:

`namegen.exe --period 4 --count 3 --female --middle-change 45 --age`

Helga Elvira Salo (b. 1893)<br>
Eliina Tuominen (b. 1891)<br>
Alli Tuominen (b. 1898)

## 3.2. Game Asset Pipeline (JSON)
Generate a reproducible family using a Seed. This ensures the exact same family is created every time the command is run—perfect for game builds:

`./namegen --family --random-kids --age --seed 998877 --output json`

`{"first":"Toivo","middle":"Oskari","last":"Johansson","maiden":"","birth":1910}`
`{"first":"Svea","middle":"Amalia","last":"Johansson","maiden":"Lehtonen","birth":1912}`
`{"first":"Veli","middle":"","last":"Johansson","maiden":"","birth":1936}`
`{"first":"Toini","middle":"Irene","last":"Johansson","maiden":"","birth":1939}`
`{"first":"Selma","middle":"","last":"Johansson","maiden":"","birth":1940}`

## 3.3. Database Population (CSV)
Generate 100 random individuals from the 1910s and save them to a spreadsheet-ready file:

`./namegen -n 100 -p 6 -A --output csv > population.csv`

# 4. Technical Specifications (v1.2.0)
* Determinism: The --seed flag ensures that the random number generator produces the same sequence. This affects name selection, middle name counts, and age generation identically across all output formats.
* Data Validity: 
* JSON: Outputs a standard JSON array of objects.
* CSV: Uses a 5-column structure: Firstname, Middlenames, Lastname, Gender, BirthYear.
* Encoding: All data is processed in UTF-8.

# 5. Troubleshooting
* Error: "Could not load data": Check that your config.ini points to the correct path for the CSV files in the /data folder.
* Wrong Characters on Windows: Run chcp 65001 to enable UTF-8 support in the Command Prompt.
* JSON is invalid: Ensure you are using version 1.2.0, as previous versions had a bug where the birth year was outside the brackets.
# NameGen : User Manual

NameGen is a C-language program designed to generate realistic Finnish names (first, middle, and surnames) from **seven distinct historical periods** (ranging from the 1860s to the 1920s).

# 1. Overview and Requirements

| Feature | Description |
| :--- | :--- |
| **Usage Modes** | Command Line (batch) or Interactive Mode. |
| **Functions** | Single Name Generation, Couples, Families. |
| **Requirements** | The executable (`namegen.exe` or `namegen` ) and the configuration file (`config.ini`) must be in the **same folder**. The data folder (`data/FI-fi/`) must be located within the execution directory. |

# 2. Launching and Usage Modes
The program recognizes two usage modes based on whether it is run with or without command-line arguments.

## 2.1 Command Line Mode (Recommended)
This is the best method for generating larger batches of names.

Running program in flags in Linux:

    namegen [FLAGS] [VALUES]

Running program in flags in Windows:

    namegen.exe [FLAGS] [VALUES]

## 2.2 Interactive Mode
Run the program without any flags. The program will prompt you for the necessary parameters sequentially.

Running program in Linux:

    namegen

Running program in Windows:

    namegen.exe 

# 3. Command Line Arguments (Flags)
Use the flag -h to see all options directly within the program.

General Flags
Flag (Short) | Flag (Long) | Description | Default
-- | -- | -- | --
-p <num> | --period <num> | Select the generation period (1–7),  0=Random. | 7 (1920s)
-g <M/F> | --gender <M/F> | Select the gender to generate (M or F). | M
-n <num> | --count <num> | Number of names to generate. | 1
-M <num> | --max-middle-names <num> | Maximum number of middle names (1–3). | 1
-m <num> | --middle-chance <num> | Chance of including a middle name (0–100 %). | 50
-A | --age | Includes the year of birth after the name. | Disabled
-S <surname> | --set-last-name <name> | Excludes the surname from the output. | Included
-L | --no-last-name | Does not generate a last name. |
-v | --verbose | Prints debugging information (e.g., loaded name counts). | Disabled
-h | --help | Displays the help message and exits. | 
-V | --version | Print program version information. | 

Generation Mode Flags (Choose One)

Flag (Short) | Flag (Long) | Purpose | Note
-- | -- | -- | --
-P | --couple | Creates a couple (M+F). Overrides the -g flag. |  
-F | --family | Creates a family. Requires -S or -R flags. |  
-R | --random-kids | Used with -F. Randomizes the number of children (1–5). |  

# 4. Example Commands

## 4.1. Single Name Generation (1 name)
Generate one (1) men name from period 5 (1900s), with a maximum of 2 middle names, at a 65% chance, including the year of birth.

Running program in Linux at flags.

    namegen -p 6 -g M -A -M 2 -m 65

Running program in Windows at flags.

    namegen.exe -p 6 -g M -A -M 2 -m 75

## 4.2. Single Name Generation (3 names)
  Generate three (3) female names from period 5 (1900s), with a maximum of 2 middle names, at a 75% chance, including the year of birth.

Running program in Linux at flags.

    namegen -p 5 -g F -n 3 -A -M 2 -m 75

Running program in Windows at flags.

    namegen.exe -p 5 -g F -n 3 -A -M 2 -m 75

    Expected Output:
    Helmi Lyydia Mäkinen (Born: 1902)
    Sofia Kerttu Laine (Born: 1908)
    Elsa Lehtonen (Born: 1905)

## 4.3. Family Generation
   Generate one family from period 6 (1910s), with a random number of children (1-5) and including the ages.

Running program in Linux at flags.:

    namegen -p 6 -F -R -A

Running program in Windows at flags.:

    namegen.exe -p 6 -F -R -A

    Expected Output:<br>
    --- Family 1 (Period 6) ---
    Father: Onni Kinnunen (Born: 1913)
    Mother: Lyyli Kinnunen (Born: 1916)
    Child 1 (F): Jenny Sofia Kinnunen
    Child 2 (M): Hannes Kinnunen

# 5. Interactive Mode
When you run namegen or namegen.exe without any flags, the program starts in Interactive Mode.

    Interactive Menu Logic (Example):
    Select period (1=1860–69 2=1870–79 3=1880–89 4=1890–99 5=1900–09 6=1910–19 7=1920–29, 0=Random):
    Couple/Family: Generate names for a couple (M+F)? (1=Yes, 0=No, default 0):
    Generate a full family (Parents + Kids)? (1=Yes, 0=No, default 0):
    Randomize number of children (1-5)? (1=Yes, 0=No, default 0):
    How many children to generate (1-10, default 2):
    How many families to generate (default 1):
    Max middle names (1-3, default 1):
    Middle name chance (0-100, default 50):
    Include birth year/age? (1=Yes, 0=No, default 0):
    ...

You find latest user manual in doc folder at tar-package.
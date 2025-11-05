# NameGen : User Manual

NameGen is a C-language program designed to generate realistic Finnish names (first, middle, and surnames) from **seven distinct historical periods** (ranging from the 1860s to the 1920s).

# 1. Overview and Requirements

| Feature | Description |
| :--- | :--- |
| **Usage Modes** | Command Line (batch) or Interactive Mode. |
| **Functions** | Single Name Generation, Couples, Families. |
| **Requirements** | The executable (`namegen.exe`) and the configuration file (`config.ini`) must be in the **same folder**. The data folder (`data/FI-fi/`) must be located within the execution directory. |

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
-h | --help | Displays the help message and exits. | -
-v | --verbose | Prints debugging information (e.g., loaded name counts). | Disabled
-p <num> | --period <num> | Select the generation period (1–7). | 7 (1920s)
-g <M/F> | --gender <M/F> | Select the gender to generate (M or F). | M
-n <num> | --count <num> | Number of names to generate. | 1
-M <num> | --max-middle <num> | Maximum number of middle names (1–3). | 1
-m <chance> | --middle-chance <chance> | Chance of including a middle name (0–100). | 50
-A | --age | Includes the year of birth after the name. | Disabled
-E | --exclude-surname | Excludes the surname from the output. | Included

Generation Mode Flags (Choose One)

Flag (Short) | Flag (Long) | Purpose | Note
-- | -- | -- | --
-P | --couple | Creates a couple (M+F). Overrides the -g flag. |  
-F | --family | Creates a family. Requires -S or -R. |  
-R | --random-kids | Used with -F. Randomizes the number of children (1–5). |  
-S <num> | --fixed-kids <num> | Used with -F. Sets a fixed number of children. |  

# 4. Example Commands

## 4.1. Single Name Generation (3 names)
  Generate three (3) female names from period 5 (1900s), with a maximum of 2 middle names, at a 75% chance, including the year of birth.

Running program in Linux at flags.

    namegen -p 5 -g F -n 3 -A -M 2 -m 75

Running program in Windows at flags.:

    namegen.exe -p 5 -g F -n 3 -A -M 2 -m 75

    Expected Output:<br>
    Helmi Lyydia Mäkinen (Born: 1902)<br>
    Sofia Kerttu Laine (Born: 1908)<br>
    Elsa Lehtonen (Born: 1905)<br>

## 4.2. Family Generation
   Generate one family from period 6 (1910s), with a random number of children (1-5) and including the ages.

Running program in Linux at flags.:

    namegen -p 6 -F -R -A

Running program in Windows at flags.:

    namegen.exe -p 6 -F -R -A

    Expected Output:<br>
    --- Family 1 (Period 6) ---<br>
    Father: Onni Kinnunen (Born: 1913)<br>
    Mother: Lyyli Kinnunen (Born: 1916)<br>
    Child 1 (F): Jenny Sofia Kinnunen<br>
    Child 2 (M): Hannes Kinnunen<br>

# 5. Interactive Mode
When you run namegen or namegen.exe without any flags, the program starts in Interactive Mode.

    Interactive Menu Logic (Example):<br>
    Period: Select period (1=1860s - 7=1920s, 0=Random):<br>
    Couple/Family: Generate names for a couple (M+F)? (1=Yes, 0=No, default 0):<br>
    ...

You find latest user manual in doc folder at tar-package.
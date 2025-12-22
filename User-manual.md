# NameGen v1.3.0 (Xmas-Edition) - User Manual

**NameGen** is a powerful C-based command-line utility designed to generate authentic Finnish names from seven historical periods (1850–1920). It supports single characters, couples, and full families with logical age-consistency and professional data export options.

## 1. Quick Start

### Installation
1. Ensure `namegen.exe` is in a folder with the `/data` and `/docs` directories.
2. **Windows Users:** For correct Finnish characters (ä, ö), the program attempts to set UTF-8, but you can manually run `chcp 65001` in your terminal if needed.
3. Run the included `generate_samples.bat` to see the engine in action immediately.

### Running Modes
* **Interactive Mode:** Run `namegen.exe` without arguments to follow the step-by-step wizard.
* **CLI Mode:** Use flags (see below) for automation, batch generation, and data export.

---

## 2. Command Line Arguments

### Core Flags
| Flag (Short) | Flag (Long) | Description | Default |
| :--- | :--- | :--- | :--- |
| `-n <num>` | `--count` | Number of units (names/couples/families) to create. | 1 |
| `-p <1-7>` | `--period` | Historical era (1=1850, 7=1920, 0=Random). | 7 |
| | `--male` | Force male gender for single names. | Random |
| | `--female` | Force female gender for single names. | Random |
| `-A` | `--age` | Include birth year/age in output. | Off |
| `-s <num>` | `--seed` | Fixed seed for reproducible results. | Random |
| | `--lp <fi/en>` | Set language for help/guidelines (Finnish/English). | en |

### 2.1 Output Formatting
| Flag (Short) | Flag (Long) | Description |
| :--- | :--- | :--- |
| `-o <type>` | `--output` | Format: `plain` (default), `json`, or `csv`. |
| `-v` | `--verbose` | Show debug info (e.g., loading stats). |
| | `--stdout` | Force output to console even if redirected. |

### 2.2 Generation Modes
| Flag | Mode | Description |
| :--- | :--- | :--- |
| (none) | `--single` | Generates individual names (Default). |
| | `--couple` | Generates a pair (M+F) with shared logic. |
| | `--family` | Generates a full family (Parents + Children). |

### 2.3 Name & Family Customization
* `--middle-chance <0-100>`: Probability (%) of receiving a middle name.
* `--maiden-name`: Show maiden names for wives (e.g., *nee Laitinen*).
* `--shared-surname`: Force couples/families to share the same last name.
* `--force-manual`: Disable the automatic period-based name filtering.

---

## 3. Professional Usage Examples

### 3.1. Narrative Creation (Text)
Generate 3 female names from the 1890s (Period 4) with a 45% middle name chance and birth years:
`namegen.exe --period 4 --count 3 --female --middle-chance 45 --age`

> **Output:**
> Helga Elvira Salo (b. 1893)
> Eliina Tuominen (b. 1891)
> Alli Virtanen (b. 1898)

### 3.2. Game Asset Pipeline (JSON)
Generate a reproducible family using a Seed. This ensures the exact same family is created every time — perfect for game builds:
`namegen.exe --family --age --seed 998877 --output json --maiden-name`



### 3.3. Database Population (CSV)
Generate 100 random individuals from the 1910s and save them to a spreadsheet-ready file:
`namegen.exe -n 100 -p 6 -A --output csv > population.csv`

---

## 4. Technical Specifications

* **Determinism:** The `--seed` flag ensures the random number generator produces the same sequence. This affects name selection, middle names, and age generation identically across all formats.
* **Period Logic:** If data for a specific period is missing, the engine uses a "closest-match" fallback system to maintain historical groundedness.
* **Data Integrity:** * **JSON:** Standardized array of objects.
    * **CSV:** 5-column structure: *Firstname, Middlenames, Lastname, Gender, BirthYear*.
* **Encoding:** All data is processed in **UTF-8**.

---

## 5. Troubleshooting
* **Error: "Could not load data":** Ensure the `data/` folder exists in the same directory as the executable and contains the required CSV files.
* **Wrong Characters on Windows:** The program attempts to set the console to UTF-8 automatically. If it fails, run `chcp 65001` before use.
* **Language help not found:** Ensure the `docs/` folder contains `guidelines_fi.txt` and `guidelines_en.txt`.
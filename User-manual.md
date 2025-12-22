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
`namegen.exe --family --age --seed 998877 --output json --maiden-name
# Welcome to the GeneSim - Namegen Wiki (v1.2.0)
Namegen is an open-source, command-line based Finnish name simulator. It is the ultimate tool for game developers, TTRPG creators, and narrative designers who require historically accurate, culturally authentic, and uniquely structured Finnish names from the late 19th and early 20th centuries.

# 👨‍👩‍👧‍👦 Build a Complete Family Legacy
Single Character Creation Generate unique characters with deep historical roots. The program doesn't just randomize names; it builds an identity based on the chosen era.

* Gender Control: Specify male or female names, or let the generator decide.
* Layered Middle Names: Design names with depth and tradition by setting 0–3 middle names (e.g., Jaakko Johannes Eemil Virtanen).
* Age & Era Synchronization: Fully supports the --age flag, which calculates a logical birth year based on the selected historical period.

**Couple & Family Generation Mode** Instantly populate your world with believable relationships.

* Couple Mode: Create a pair with shared surnames and era-appropriate birth years.
* Family Mode: Generate complete nuclear families where parent and child birth years are mathematically and biologically consistent.
* Genealogical Accuracy: Includes support for maiden names (o.s. / nee) to facilitate complex family trees.

# 🛡️ Reliability for Production Pipelines
Version 1.2.0 elevates Namegen from a creative tool to a reliable data engine for professional asset pipelines.

* Deterministic Seeding (--seed): Lock the randomness. Using the same seed guarantees the exact same name, age, and family structure every time—essential for maintaining consistency across game builds.
* Period-Specific Realism: Select specific eras (1860s to 1920s). Only historically accurate data is used, ensuring your world remains believable.
* Production-Ready Export: * JSON: Validated, schema-correct output ready for direct injection into Unity, Unreal, or web databases.
**  CSV: Standardized spreadsheet format for bulk population management in Excel or Google Sheets.

# 🎯 Ultimate Control for Content Creators
* Bulk Generation: Use CLI flags for mass asset creation (e.g., -n 100 -p 5 --output json to create 100 historical characters).
* Interactive Mode: Run the program without flags for a user-friendly, prompt-based experience.
* Surname Override: Force a specific surname (e.g., -S Nieminen) for all generated characters—ideal for clans, factions, or specific family lines.
* Automated Verification: Includes a Python-based test suite (test.py) to ensure data integrity, JSON validity, and seed consistency.

# 🚀 Quick Start Examples

**Bash**

Generate 1 family with ages and a fixed seed

 `./namegen --family --count 1 --age --seed 1233`

Export 50 historical names to a JSON file

 `./namegen --count 50 --period 3 --output json --age > population.json`

Create 10 males with 3 middle names from the 1880s

 `./namegen --count 10 --gender m --middle 3 --period 2`


# Technical Specifications

| Technical Specifications |  |
| :--- | :--- | 
Language: | Pure C. |
Compatibility:  | Designed to work on both Windows and Linux environments (using #ifdef constructs). |
Version: |  1.2.0  | (Development stage). |
Lisence: |  GPL 3.0  |  |
Data is based on: | https://www.tuomas.salste.net/suku/kela-etunimet.html#M1 research. There are a lot of historical names. |
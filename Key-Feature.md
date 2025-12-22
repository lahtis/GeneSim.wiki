# 1. Build Instant, Believable Relationships
* Couple & Family Generation: Instantly create married couples or full nuclear families. The engine automatically handles shared surnames and ensures birth years are mathematically and biologically consistent between parents and children.
* Layered Middle Names: Design identities with depth. Set a maximum of three (3) middle names to generate authentic-sounding Finnish names (e.g., Jaakko Johannes Eemil Virtanen).
* Interactive or Automated: Available via both user-friendly interactive prompts and high-speed command-line flags.

# 2. Reliability for Production Pipelines (v1.2.0 Updates)
We provide more than just names; we provide reliable production assets for your workflow.

* Deterministic Seeding (--seed): Lock the randomness. By using a specific seed, you can recreate the exact same characters and families across different sessions—vital for maintaining consistency in game builds or narrative wikis.
* Period-Specific Realism: Select the exact historical era (from the 1860s to the 1920s). The engine filters for era-appropriate names, ensuring your world remains grounded in reality.
* Validated Data Export: * JSON: Validated, schema-correct output for direct engine integration (Unity, Unreal).
* CSV: Standardized spreadsheet format for bulk population management.

# 3. Ultimate Control for Content Creators
Designed for both bulk generation and granular detail:

* Batch Scripting: Use flags to generate thousands of assets at once (e.g., -p 5 -n 100 to create 100 people from the early 1900s).
* Surname Overrides: Force a specific surname (e.g., -S Nieminen) for all generated characters—ideal for creating members of a specific in-game clan or noble house.
* Fine-Tuned Probability: Control the middle name occurrence chance (0–100%) to match the social status or complexity needed for your setting.
* Hardened Engine: Optimized in pure C for speed, featuring input buffer cleaning and strict memory management to ensure zero crashes during long generation runs.

The v1.2.0 Difference: A Summary

Feature	| In the Old Version | In v1.2.0 (Now)
|-- |-- | --
Consistency | Random every time | Reproducible via --seed
JSON Export | Experimental/Broken | v100% Validated & Standardized
CSV Export | Basic Text | Professional Spreadsheet Format
Family Logic | Basic Pairs | Full Family Support with Age Logic
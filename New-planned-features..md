# Roadmap & Quality Assurance (v1.3.0)

This page tracks the technical evolution of NameGen. The transition from v1.2.0 to v1.3.0 focused heavily on moving from an "experimental" codebase to a "production-ready" architecture.

---

### 1. Priority A: Robustness and Remediation
These were critical fixes required to ensure the program doesn't crash or corrupt data when handling large datasets.

| Improvement item | Reason | Status |
| :--- | :--- | :---: |
| **Dynamic Memory** | Moving away from `MAX_NAMES` to `realloc`-based growth to prevent buffer overflows. | **PARTIAL** |
| **CSV Handling** | Robust parsing that handles quotes and ensures data validity. | **DONE** |
| **UTF-8 Validation** | Fixed `isalpha` issues to fully support Finnish characters (Å, Ä, Ö). | **DONE** |
| **Error Handling** | Replaced unsafe `strcpy` with bounds-checked alternatives and added `NULL` checks for `fopen`. | **DONE** |

---

### 2. Priority B & C: Usability, CLI and Features
Improvements to the user experience and the flexibility of the command-line interface.

| Improvement | Main benefit | Status |
| :--- | :--- | :---: |
| **Testability** | Implementation of `getopt_long()` and `--seed <n>` for deterministic results. | **DONE** |
| **Output formats** | Native support for `--json` and `--csv` for data pipeline integration. | **DONE** |
| **Data management** | Improved directory handling (CLI arguments for data paths). | **DONE** |
| **Weighted Names** | More realistic distribution of common vs. rare names based on historical frequency. | **DONE** |

---

### 3. Priority D: Code Quality and Testing
Focus on long-term maintainability and automated quality control.

| Improvement target | Main benefit | Status |
| :--- | :--- | :---: |
| **Modular Division** | Split monolithic `main.c` into `args.c`, `generator.c`, `logic.c`, and `output.c`. | **DONE** |
| **CI and Tests** | Introduction of the Python-based automated test suite (`test_namegen.py`). | **DONE** |
| **Code Style** | Unified naming conventions and consistent indentation across the project. | **DONE** |

---

## 🛠️ Known Limitations & Future Work
While v1.3.0 is a massive leap forward, we have identified the following areas for v1.4.0:
* **Full Dynamic Memory:** Complete the transition to 100% dynamic allocation for all internal buffers.
* **Localization:** Expand from FI/EN to other Nordic languages (SE/NO).
* **GUI Wrapper:** A simple graphical interface for users who prefer not to use the CLI.

---
*Developed with a focus on reliability and historical accuracy as part of the GeneSim project.*
# Development and Build System

Namegen v1.2.0 has been refactored into a modular architecture to ensure scalability, ease of maintenance, and professional-grade data handling.

## 📂 Project Structure

The project is organized into logical directories to separate source code from headers and build artifacts:

* **`src/`**: Implementation files (`.c`).
    * `main.c`: Application entry point and core logic.
    * `args.c`: Command-line argument parsing and interactive mode.
    * `generator.c`: Simulation engine, historical logic, and seeding.
    * `output.c`: Formatter for Text, JSON, and CSV exports.
* **`include/`**: Header files (`.h`) containing function prototypes and definitions.
* **`bin/`**: (Created after build) Contains the final executable.
* **`obj/`**: (Created after build) Contains temporary object files.

---

## 🛠️ Build System (Makefile)

The project uses a standard `Makefile` to automate compilation. This ensures that the modular structure is correctly linked and that the build process is reproducible across Linux and Windows (via MinGW).

### Key Makefile Commands

| Command | Action |
| :--- | :--- |
| `make` | Compiles the project and creates the executable in `bin/namegen`. |
| `make clean` | Removes all temporary build files (`obj/`) and binaries (`bin/`). |
| `make test` | Builds the project and runs the `test.py` automation suite. |

### Compilation Logic
The Makefile is designed to be **dynamic**. It automatically detects any new `.c` files added to the `src/` directory, so you don't have to update the build script manually as the project grows.

---

## 🚀 Building from Source

To build Namegen on a Linux system or Windows (with GCC installed), follow these steps:

1. **Clone or download** the repository.
2. **Open a terminal** in the project root directory.
3. **Compile** by running:
   ```bash
   make
4. Run the program:

`./bin/namegen --help`

### 🧪 Automated Testing
We maintain high data quality through automated testing. The build system integrates directly with our Python test suite:

`make test`

The test suite validates:
* JSON Integrity: Ensures output is 100% schema-compliant.
* CSV Formatting: Verifies correct column alignment.
* Deterministic Seeding: Confirms that the --seed flag produces identical results across runs.

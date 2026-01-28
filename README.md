# Project Scaffold

A clean Python project scaffold with Cursor AI team rules and persona enforcement.

## Test Results ✓

### Main Application Test
**Status:** ✅ PASSED

```bash
py main.py
```

**Output:** `Hello, World!`

The main.py file executes successfully and produces the expected output.

### Virtual Environment Test
**Status:** ✅ PASSED

The virtual environment was created and can be activated successfully:

```bash
.\.venv\Scripts\Activate.ps1
py main.py
```

**Output:** `Hello, World!`

### Persona Detection Test
**Status:** ✅ PASSED

The setup script correctly detects multiple personas:
- Found 2 personas: `team-dev-avi-systems-thinker.mdc` and `team-dev-tamar-pragmatic-deliverer.mdc`
- Setup script will prompt to choose one and remove the other

## Quick Start

### First-Time Setup

```powershell
.\setup.ps1
```

The setup script will:
1. Check Python installation
2. Create virtual environment
3. Activate virtual environment
4. Upgrade pip
5. Install dependencies (if any)
6. **Enforce single persona rule** (prompts if multiple found)

### Run the Application

```powershell
# Activate virtual environment (if not already active)
.\.venv\Scripts\Activate.ps1

# Run the application
py main.py
```

### Add Dependencies

Edit `requirements.txt` and add your dependencies:

```txt
requests>=2.31.0
python-dotenv>=1.0.0
```

Then run:

```powershell
pip install -r requirements.txt
```

## Project Structure

```
MakeLab/
├── .cursor/              # Cursor AI configuration
│   ├── commands/         # Custom commands
│   └── rules/            # Team rules and personas
├── .gitignore           # Git ignore patterns
├── .venv/               # Virtual environment (created by setup)
├── main.py              # Application entry point
├── requirements.txt     # Python dependencies
├── setup.ps1            # Setup script
└── README.md            # This file
```

## Team Rules

This scaffold includes Cursor AI team rules:
- **Core Rules:** End-to-end ownership, testing standards, clarity over cleverness
- **Coding Patterns:** Simple solutions, avoid duplication, clean code
- **Personas:**
  - **Avi (Systems Thinker):** Architecture-focused, maintainability
  - **Tamar (Pragmatic Deliverer):** Execution-focused, simplicity

The setup script ensures only one persona is active at a time.

## Known Issues

- Python may show a warning: `Could not find platform independent libraries <prefix>`
  - This is a Python installation configuration issue on Windows
  - The warning does not affect functionality - all code executes correctly
- PowerShell may show environment variable warnings
  - This is cosmetic and does not affect execution

## Next Steps

1. Run the setup script: `.\setup.ps1`
2. Choose your active persona (if prompted)
3. Start building your application in `main.py`
4. Add dependencies to `requirements.txt` as needed
5. Follow the team rules for code quality and standards

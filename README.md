# Common Lisp Development Environment Setup

This Ansible playbook sets up a complete Common Lisp development environment on macOS with SBCL, Quicklisp, and essential libraries.

## Prerequisites

- macOS
- Ansible installed (`pip install ansible`)
- Homebrew installed

## What Gets Installed

- **SBCL**: Steel Bank Common Lisp compiler
- **Quicklisp**: Common Lisp package manager  
- **Libraries**:
  - bordeaux-threads (cross-platform threading)
  - usocket (universal socket library)
  - cl-json (JSON parsing)
  - flexi-streams (flexible stream handling)

## Usage

### Run the full setup:
```bash
ansible-playbook setup-common-lisp.yml
```

### Run specific components:
```bash
# Install only SBCL
ansible-playbook setup-common-lisp.yml --tags sbcl

# Install only Quicklisp
ansible-playbook setup-common-lisp.yml --tags quicklisp

# Install only libraries
ansible-playbook setup-common-lisp.yml --tags libraries

# Run verification tests
ansible-playbook setup-common-lisp.yml --tags verify

# Run comprehensive tests
ansible-playbook setup-common-lisp.yml --tags test
```

### Testing Your Installation

**Run comprehensive tests:**
```bash
ansible-playbook test-common-lisp.yml
```

**Run specific test categories:**
```bash
# Pre-flight checks only
ansible-playbook test-common-lisp.yml --tags preflight

# Core functionality tests
ansible-playbook test-common-lisp.yml --tags test,verify

# Library-specific tests
ansible-playbook test-common-lisp.yml --tags libraries

# Integration tests
ansible-playbook test-common-lisp.yml --tags integration

# Performance tests
ansible-playbook test-common-lisp.yml --tags performance

# Advanced functionality tests
ansible-playbook test-common-lisp.yml --tags advanced
```

## Customization

Edit `vars.yml` to customize the installation:

- **quicklisp_url**: URL for Quicklisp installer
- **cl_libraries**: List of libraries to install via Quicklisp
- **additional_libraries**: Uncomment to install more libraries

## Creating a New Common Lisp Project

Use the included `create-cl-project.yml` playbook to generate a complete Common Lisp project with proper structure, testing, and build automation:

```bash
ansible-playbook create-cl-project.yml
```

The playbook will prompt you for:
- **Parent directory**: Where to create your project (e.g., `~/dev` or `/home/user/projects`)
- **Project name**: Your project's name in kebab-case (e.g., `my-awesome-project`)
- **Package name**: The main package name in uppercase (e.g., `MY-AWESOME-PROJECT`)

### What Gets Created

The playbook generates a complete project structure:

```
my-project/
├── my-project.asd     # ASDF system definition with test system
├── src/
│   ├── package.lisp   # Package definitions
│   └── main.lisp      # Main source code with hello-world example
├── tests/
│   ├── package.lisp   # Test package definitions
│   └── main.lisp      # FiveAM test suite with example tests
├── Makefile           # Build automation (test, standalone, clean)
└── README.md          # Project documentation
```

### Features Included

- **ASDF System**: Complete system definition with test system
- **Testing**: FiveAM framework pre-configured with example tests
- **Build System**: Makefile with targets for testing and building executables
- **Quicklisp Integration**: Automatically symlinked to `~/quicklisp/local-projects/`
- **Documentation**: Generated README with usage instructions

### Using Your New Project

After creation, you can:

```bash
# Navigate to your project
cd ~/dev/my-project

# Run tests
make test

# Build standalone executable
make standalone
./my-project

# Load in REPL
sbcl
(ql:quickload :my-project)
(my-project:main)

# Run tests in REPL
(ql:quickload :my-project/tests)
```

## Post-Installation

1. Start SBCL REPL:
   ```bash
   sbcl
   ```

2. Load libraries in SBCL:
   ```lisp
   (ql:quickload 'bordeaux-threads)
   (ql:quickload 'usocket)
   (ql:quickload 'cl-json)
   (ql:quickload 'flexi-streams)
   ```

3. Your `~/.sbclrc` is automatically configured to load Quicklisp

## Reinstallation

The playbook is idempotent and can be run multiple times safely. To force a clean reinstall:

1. Remove existing installation:
   ```bash
   rm -rf ~/quicklisp
   rm ~/.sbclrc
   brew uninstall sbcl
   ```

2. Run the playbook again:
   ```bash
   ansible-playbook setup-common-lisp.yml
   ```

## Troubleshooting

- **SBCL not found**: Ensure Homebrew is installed and in PATH
- **Quicklisp fails**: Check internet connection and firewall settings
- **Library installation fails**: Some libraries may have system dependencies

## File Structure

```
.
├── setup-common-lisp.yml    # Main installation playbook
├── test-common-lisp.yml     # Comprehensive test suite
├── vars.yml                 # Configuration variables
└── README.md               # This file
```

## Test Coverage

The test suite (`test-common-lisp.yml`) includes:

### Pre-flight Checks
- ✓ SBCL installation verification
- ✓ Homebrew availability
- ✓ Quicklisp directory existence
- ✓ .sbclrc configuration file

### Core Functionality Tests
- ✓ SBCL basic operations and arithmetic
- ✓ .sbclrc auto-loading configuration
- ✓ Quicklisp package manager functionality
- ✓ REPL functionality

### Library-Specific Tests
- ✓ bordeaux-threads: Thread support verification
- ✓ usocket: Socket creation testing
- ✓ cl-json: JSON encoding/decoding
- ✓ flexi-streams: Stream handling

### Integration Tests
- ✓ Multi-library interaction
- ✓ JSON + threading + streams working together
- ✓ Error handling and recovery
- ✓ Performance and memory management

### Advanced Tests
- ✓ Package system functionality
- ✓ File I/O operations
- ✓ Memory usage monitoring

All tests include proper error handling and will fail fast if any component is not working correctly.
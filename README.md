# BashScripting

A collection of beginner-friendly Bash shell scripts for learning the fundamentals of Bash scripting.

## Scripts

### `intro.sh`
A simple introductory script that prints a short conversation with pauses between each line using `sleep`.

**Run:**
```bash
bash intro.sh
```

### `variables.sh`
Demonstrates the use of variables, user input (`read`), and command substitution (`$(command)`) in Bash.

- Prompts the user for their name
- Uses `whoami` to display the current user
- Uses `date` to display the current date and time

**Run:**
```bash
bash variables.sh
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/NANDANKUMAR14/BashScripting.git
   cd BashScripting
   ```

2. Make a script executable (optional):
   ```bash
   chmod +x intro.sh
   ./intro.sh
   ```

## Prerequisites

- A Unix-like operating system (Linux, macOS, or WSL on Windows)
- Bash shell (version 4+ recommended)

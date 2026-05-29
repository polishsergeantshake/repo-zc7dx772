# repo-zc7dx772

## Getting Started

This guide walks you through cloning the repository and running a basic program on **Windows**, **macOS**, and **Linux**.

### Prerequisites

Make sure [Git](https://git-scm.com/downloads) is installed on your system. Open a terminal (or command prompt on Windows) and verify:

```bash
git --version
```

You will also need [Python 3](https://www.python.org/downloads/) (version 3.7 or later) to run the example program.

### Cloning the Repository

#### Windows

Open **Command Prompt** or **PowerShell** and run:

```cmd
git clone https://github.com/polishsergeantshake/repo-zc7dx772.git
cd repo-zc7dx772
```

#### macOS

Open **Terminal** (found in Applications → Utilities) and run:

```bash
git clone https://github.com/polishsergeantshake/repo-zc7dx772.git
cd repo-zc7dx772
```

#### Linux

Open your terminal emulator and run:

```bash
git clone https://github.com/polishsergeantshake/repo-zc7dx772.git
cd repo-zc7dx772
```

### Running a Basic Program

The repository includes a simple **Hello, World!** script to verify everything is set up correctly.

#### Windows

```cmd
python hello.py
```

> **Note:** If `python` is not recognized, try `python3` or `py` instead.

#### macOS

```bash
python3 hello.py
```

#### Linux

```bash
python3 hello.py
```

You should see the following output:

```
Hello, World! Welcome to repo-zc7dx772.
```

### Troubleshooting

| Problem | Solution |
|---|---|
| `git` is not recognized | Install Git from [git-scm.com](https://git-scm.com/downloads) and restart your terminal. |
| `python` / `python3` is not recognized | Install Python from [python.org](https://www.python.org/downloads/) and make sure it is added to your system PATH. |
| Permission denied when cloning | Ensure you have read access to the repository. If using SSH, verify your SSH key is configured. |
| SSL certificate errors | Run `git config --global http.sslVerify true` and ensure your system certificates are up to date. |

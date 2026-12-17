# API Sentinel — Learning Journal

## Session 1 — Project setup and fundamentals

### Python fundamentals
- Python interpreter and bytecode.
- Python execution compared with C++ compilation.
- Executing Python code using the -c flag.
- Locating the Python interpreter using sys.executable.

### Virtual environments
- Dependency isolation and version conflicts.
- Creating and activating virtual environments.
- Difference between PATH and sys.path.
- Standard library and third-party packages.
- Diagnosing ModuleNotFoundError.

### Package management
- Installing packages using python3 -m pip.
- Direct and transitive dependencies.
- Version pinning and reproducibility.
- pip list, pip freeze, pip show and pip check.
- Managing requirements.txt.

### Linux fundamentals
- Directory listing and hidden files.
- Environment variables.
- Pipes and output redirection.
- The difference between > and >>.

### Git fundamentals
- Working directory, staging area and local repository.
- Tracked, untracked and ignored files.
- Branches and HEAD.
- Selective staging and reviewing diffs.
- Conventional Commits and atomic commits.
- Inspecting commit history.

### DSA connections
- Dependency graphs and shared dependencies.
- Git history as a directed acyclic graph (DAG).

### Mistakes corrected
- python3 -m pip ensures interpreter consistency.
- PATH and sys.path serve different purposes.
- requirements.txt does not update automatically.
- Commit messages should use imperative mood.
- Dependency management changes use chore.

### Practical exercises completed
- Created and activated a virtual environment.
- Demonstrated package isolation using Pytest.
- Installed and verified HTTPX 0.29.0.
- Inspected dependency relationships.
- Generated requirements.txt.
- Reviewed and committed two independent changes.
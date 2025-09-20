# Release 0.1

## Due Date

September 19th by midnight.

## Overview

You are tasked with building a **Repository Context Packager** command-line tool that analyzes local git repositories and creates a text file containing repository content optimized for sharing with Large Language Models (LLMs).

When developers want to get help from ChatGPT or other LLMs about their code, they often struggle with how to share their codebase effectively. They might copy-paste individual files, but this loses important context about the project structure, dependencies, and relationships between files. Your tool will solve this by automatically collecting and formatting repository content into a single, well-structured text file that can be easily shared with any LLM.

Your tool will scan a local repository directory, collect relevant files and information, and output a formatted text document that includes:
- Basic git information
- Project structure overview
- File contents with clear separators
- Basic metadata

## What You're Building

You are building a CLI tool that takes a repository (or parts of it) as input and outputs a formatted text file containing the repository's content in a structure that's easy for LLMs to understand.

**Example Usage (assuming the tool is named `tool-name` until you pick a name):**
```bash
# Package the current directory
tool-name .

# Package a specific repo directory
tool-name /home/student1/Seneca/major-project

# Package specific files
tool-name src/main.js src/utils.js

# Package with output file
tool-name . -o my-project-context.txt

# Package only JavaScript files
tool-name . --include "*.js"
```

**Example Output Format:**
````markdown
# Repository Context

## File System Location

/absolute/path/to/repo/being/analyzed

## Git Info

- Commit: e45f8911e2ca40223faf2309bf1996443f2df336
- Branch: main
- Author: Kim Lee <kim.lee@email.com>
- Date: Thu Aug 28 16:07:19 2025 -0400

## Structure
```
src/
  main.js
  utils/
    helper.js
package.json
```

## File Contents

### File: package.json
```json
{
  "name": "my-project",
  "version": "1.0.0"
}
```

### File: src/main.js
```javascript
const helper = require('./utils/helper');

function main() {
  console.log('Hello World');
}
```

### File: src/utils/helper.js
```javascript
function formatString(str) {
  return str.trim();
}

module.exports = { formatString };
```

## Summary
- Total files: 3
- Total lines: 14
````

This first release is designed to expose you to the common workflows and tools involved in contributing to open source projects on GitHub. In order to give every student a similar learning experience, we will all be working on the same project.

## Learning Goals

In addition to the actual code you will write, the ultimate goal of this first release is to help you gain experience in many aspects of open source development, specifically:

* programming language by building a real-world tool
* learning about file system operations, text processing, and CLI development
* understanding repository structure and common development patterns
* working with the basics of git, including branches, commits, etc.
* creating open source projects on GitHub
* writing about your own work via your Blog

## Getting Started

1. Choose your programming language
2. Set up your GitHub repository
3. Implement basic CLI argument parsing
4. Add file/directory reading functionality
5. Implement the output format
6. Add git integration
7. Choose and implement 2 optional features

## Features

### Required Features (implement ALL)

To begin, your tool must include all of the following:

1. **Project Setup**: Create a GitHub repo with a clear name, LICENSE file using an approved open source license, and proper README.md file.

2. **Basic CLI Interface**: 
   - `--version` or `-v` flag prints tool name and version
   - `--help` or `-h` flag prints usage information
   - Accept one or more file and directory paths as arguments

3. **File Discovery**: Your tool should be able to:
   ```bash
   # Analyze current directory
   tool-name .
   
   # Analyze specific directory
   tool-name ./src
   
   # Analyze specific files
   tool-name file1.js file2.py
   ```

4. **Basic Output Format**: Generate output that includes:
   - Absolute path to repo in the filesystem. All other paths can be relative to this.
   - If the directory is a git repo, include basic git information about the current commit (commit SHA, branch, author, date), otherwise "Not a git repository"
   - A project structure tree (showing directories and files). You can figure out the best way to represent this.
   - File contents with clear headers and separators
   - Basic summary statistics (file count, total lines, etc.)

5. **Standard Streams**: 
   - Output the packaged content to `stdout` by default
   - Write errors, messages, and any debug info to `stderr`

6. **File Reading**: Read and include the contents of text files in the output package. For very large files (>16KB), consider truncating with a note about the truncation or come up with another way to "shorten" the file so that we can include some of it.

7. **Error Handling**: Handle permission and other errors gracefully, skipping files that can't be processed and note them in `stderr`. Provide helpful error messages for common issues.

### Optional Features (implement at least 2)

Pick at least 2 of the following to implement:

1. **Output to File**: 
   ```bash
   tool-name . -o output.txt
   tool-name . --output context-package.md
   ```

2. **File Filtering by Extension**:
   ```bash
   # Only include JavaScript files
   tool-name . --include "*.js"
   
   # Include multiple extensions
   tool-name . --include "*.js,*.py,*.md"
   ```

3. **File Exclusion**:
   ```bash
   # Exclude test files
   tool-name . --exclude "*test*"
   
   # Exclude multiple patterns
   tool-name . --exclude "*.log,node_modules,*.tmp"
   ```

4. **Gitignore Integration**: Automatically exclude files and directories listed in `.gitignore`

5. **Token Counting**: Provide estimated token counts using a simple approximation (e.g., ~4 characters per token for English text):
   ```bash
   tool-name . --tokens
   # Output: Estimated tokens: 1,247
   ```

6. **Size Limits**: Allow limiting output size:
   ```bash
   # Limit to files under 1KB each
   tool-name . --max-file-size 1024
   
   # Stop when total output reaches ~4000 tokens
   tool-name . --max-tokens 4000
   ```

7. **Different Output Formats**:
   ```bash
   # Output as JSON
   tool-name . --format json

   # Output as YAML
   tool-name . --format yaml
   
   # Output as Markdown (default)
   tool-name . --format markdown
   ```

8. **Binary File Handling**: Detect binary files (e.g., `.jpg`, `.exe`, `.pdf`, etc.) and either skip them or include just their metadata (filename, size, type)

## Implementation Notes

- Start simple: get basic file reading and directory traversal working first
- Focus on text files initially (source code, documentation, config files)
- Use your language's standard library for file operations when possible
- Use existing libraries for features like glob patterns or tree display
- Test with your own project directory as you build it

## Getting Help

For this assignment, everyone must create their own project, but that doesn't mean you can't talk to your colleagues. At every stage of your work, make sure you ask for help, share ideas, and get feedback from others in the class. You're also welcome to program together and help each other and/or use AI to help solve problems. However, you are required to do the project yourself, since you will be extending and maintaining this code throughout the term.  It's critical that you know how everything works and don't copy/paste code you don't understand and didn't write.

## Requirements

You will be graded on the following:

* GitHub Repo exists with LICENSE and README.md
* README.md clearly explains what the tool does, how to install/run it, and includes examples
* Source code implements all required features and works correctly
* Source code implements at least 2 optional features
* Code is well-organized with good naming and comments
* Blog post documents your experience building the tool and links to your repo
* Add Info to Table Below

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name                | Blog Post (URL)                                                                                                                                   | GitHub Repo (URL)                                         | Language   |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|------------|
| Abdulgafar Tajudeen | [Blog](https://dev.to/tajudeen_abdulgafar_e0363/repository-context-packager-v001-release-emp) | [GitHub](https://github.com/Abdulgafar4/repo-context-packager) | TypeScript |
| Aubrey Du | [Blog](https://dev.to/aubreyddd/experience-in-building-a-cli-tool-1b18) | [Repository-Context-Packager](https://github.com/AubreyDDD/Repository-Context-Packager) | JavaScript |
| Cynthia Fotso | [Blog](https://dev.to/cynthia_f/my-experience-in-building-the-cli-tool-4mnf) | [GitHub Repo](https://github.com/CynthiaFotso/Repository-Context-Packager) | JavaScript |   
| Wen-Hao Yang |[Blog](https://dev.to/whyang9701/repo-dump-cli-tool-5e08) | [Repopal](https://github.com/whyang9701/repopal) |TypeScript
| Sheng-Lin Yang | [Blog](https://dev.to/slyang08/my-experience-with-cli-tool-1874) | [Repo-snapshot](https://github.com/slyang08/repo-snapshot) | TypeScript |
| Elshad Humbatli | [Blog](https://dev.to/elsad_humbetli_0971c995ce/building-a-cli-tool-that-made-my-life-easier-a29) | [GitHub Repo](https://github.com/ElshadHu/RepositoryContextPackager) | C++ |
| David Rivera | [Blog](https://dev.to/david_rivera_8d845b35931e/why-i-chose-rust-for-my-osd600-project-and-what-i-learned-5gh1)| [Repo](https://github.com/RiverDave/rust-cli-tool) | Rust |
| Oleksandra Kordonets | [Blog](https://dev.to/oleksandrakordonets/the-repo-packager-my-osd600-cli-that-helps-me-learn-faster-213i) | [Repo](https://github.com/OleksandraKordonets/Repository-Context-Packager) | C++ |
| Steven Hur | [Blog](https://dev.to/jongwan93/building-my-own-cli-tool-a-better-way-to-share-code-with-llms-1708)| [Repository](https://github.com/Jongwan93/Repo_Code_packager.git) | Python |
| Hitesh Sachdeva | [Blog](https://dev.to/hsachdeva9/building-share-my-repo-my-journey-contributing-to-open-source-c6d)| [share-my-repo](https://github.com/hsachdeva9/share-my-repo) | Python |
| Kyle Homen | [Blog](https://dev.to/kphero/my-experience-in-building-the-context-repository-packager-tool-4l5b) | [repository-context-packager](https://github.com/kphero/repository-context-packager/) | Python | 
| Karthika Krishnan | [Blog](https://dev.to/kkrishnan10/release-01-2eo0) | [ContextWeaver](https://github.com/kkrishnan10/ContextWeaver/tree/main) | Python | 
| Abhinav | [Blog](https://dev.to/abhinavintech/from-0-to-01-4ki6) | [Repo-Contextor](https://github.com/Abhinavintech/Repo-Contextor.git) | Python |
| Baihua Chen | [Blog](https://www.parkerchenca.com/en/article/272f0ccf-d7f8-8047-befa-f1688cd01bcf) | [repo2context](https://github.com/BHChen24/repo2context) | Go |
| Hok Kan Cheung | [Blog](https://dev.to/denisc96/completion-of-release-01-of-my-first-open-source-project-36c1) | [Repo-Context-Packager](https://github.com/DenisC96/Repo-Context-Packager) | Python |
| Dharam Ghevariya | [Blog](https://dev.to/dharam_ghevariya_0d946c37/introducing-repo-contextr-v01-27aj) | [Contextr](https://github.com/dharamghevariya/repo-contextr) | Python |
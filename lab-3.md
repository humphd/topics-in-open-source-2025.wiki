# Lab 3

## Due Date

Friday Sept 27 by Midnight.

## Overview

This week we are going to practice using git to manage multiple simultaneous changes in a single project, and use git merges.  To do this we'll continue to add some features to our 0.1 repos. This lab will help you practice the following:

- creating multiple branches to work on new features and fix bugs
- working on multiple code changes in parallel on separate topic branches
- adding features to existing code
- using `git merge` to do `fast-forward` and `three-way-recursive` merges
- fixing merge conflicts
- how to find and identify commits on GitHub

## Step 1. Pick your Features

You are going to make changes to your own 0.1 repo (i.e., you can work on your own code this week).  Pick 2 of the following features to add to your project. In your project's GitHub repo, file Issues for each of the two features you want to add, and discuss the changes you will make in the Issue's descriptions.  Make sure the Issues are complete and detailed.

### 1. **Verbose Mode Flag**
Add a `--verbose` or `-v` flag that prints detailed progress information to `stderr` as the tool processes files.
```bash
tool-name . --verbose
# Outputs: "Processing directory: src/", "Reading file: main.js", etc.
```

### 2. **Line Number Display**
Add a `--line-numbers` or `-l` flag that includes line numbers in the file content output.
```markdown
### File: src/main.js
```javascript
1: const helper = require('./utils/helper');
2: 
3: function main() {
4:   console.log('Hello World');
5: }
```

### 3. **File Size Display**
Enhance the file headers to show file sizes alongside filenames.
```markdown
### File: src/main.js (247 bytes)
```javascript
const helper = require('./utils/helper');
```

### 4. **Last Modified Timestamps**
Add file modification timestamps to each file header in the output.
```markdown
### File: src/main.js (Modified: 2024-01-15 14:30:22)
```javascript
const helper = require('./utils/helper');
```

### 5. **Directory-Only Mode**
Add a `--dirs-only` or `-d` flag that shows only the directory structure without file contents.
```bash
tool-name . --dirs-only
# Shows structure tree but skips the "File Contents" section
```

### 6. **Custom File Separators**
Add a `--separator` option to customize the separator between files in the output.
```bash
tool-name . --separator "==="
# Uses === instead of the default separator between files
```

### 7. **Statistics Enhancement**
Expand the summary section to include more detailed statistics like file types breakdown, largest files, etc.
```markdown
## Summary
- Total files: 15
- Total lines: 342
- File types: .js (8), .md (3), .json (2), .css (2)
- Largest file: src/main.js (89 lines)
```

### 8. **Content Preview Mode**
Add a `--preview` flag that shows only the first N lines of each file instead of full content.
```bash
tool-name . --preview 5
# Shows only first 5 lines of each file with "... (truncated)" note
```

### 9. **Content Search**
Add a `--grep` option that only includes files containing a specific pattern.
```bash
tool-name . --grep "TODO"
# Only includes files that contain the word "TODO"
```

### 10. **Minified File Detection**
Add a `--skip-minified` flag that automatically detects and skips minified files (very long lines, no whitespace).
```bash
tool-name . --skip-minified
# Skips files like bundle.min.js, style.min.css automatically
```

### 11. **Custom Exclusion Patterns**
Add a `--exclude-pattern` option that accepts regex patterns for more advanced file exclusion.
```bash
tool-name . --exclude-pattern "test.*\.js$"
# Excludes files matching the regex pattern
```
## Step 2. Create Topic Branches

For each of your chosen features, create a new, separate **topic branch**.  For example, if you filed Issue #10 and Issue #11 you need to create 2 new topic branches off of `main`:

```sh
$ git checkout main
$ git checkout -b issue-10
$ git checkout -b issue-11
```

All work for Issue #10 should happen on the `issue-10` branch.  All work for Issue #11 should happen on the `issue-11 branch`.  None of your work should happen on `main` (we'll only merge there).  All work should be done on one of the **topic branches** you just made.

NOTE: you switch between your branches using `git checkout issue-10` or `git checkout issue-11` (use your branch names).  You can only switch branches if your working directory is **clean** (i.e., you committed any changes).

## Step 3. Implement Your Features

Throughout the week work on your two features.  You are free to discuss strategies and ideas with your classmates, but you must do your own work in the respective branches you created above (no pull requests this time, sorry!).

Your two features will likely involve modifying the same files and/or functions.  This is fine and to be expected.  Resist the desire to share any code between branches!  Keep all work for each feature in its own topic branch, and touch as little code as possible in each branch.  The less code you change, the easier it will be to merge everything later.

You can work on the features one after the other, or in parallel, but you may not merge until both are done!  With software, it's common and often helpful to do more than one thing at a time: if you get stuck on one, you can switch to the other.

One of git's powers is to allow you to have many different versions of the same code all in existence at the same time.  This lets you quickly move back and forth between different projects on the same repository, without having to worry about losing your work.

Remember to `git add` and `git commit` as you go, and put all your commits on the correct branch.  Every change for Issue #10 goes on the issue-10 branch, etc.

## Step 4. Merge Your First Feature Branch

When you have completed both features, and each branch contains the necessary code, it's time to **merge**.

We merge **into** a branch, so start by switching to your default branch (i.e., `main`) and merge the first feature branch (e.g., issue-10):

```sh
$ git checkout main
$ git merge issue-10
```

This merge should go smoothly, and assuming you haven't changed anything on `main` since you created your topic branches, git will do a **`fast-forward` merge**.  Confirm that it did, using `git log`.  If it didn't, determine why not.

## Step 5. Merge You Second Feature Branch

After you've merged your first branch, it's time to merge the second (e.g., `issue-11`):

```sh
$ git checkout main
$ git merge issue-11
```

This merge will likely require a **`three-way recursive` merge**, since git can't `fast-forward` your `main` branch.  You may also need to deal with merge conflicts.

Make sure you fix any/all merge conflicts before you complete the merge.  If you need help, ask on Teams.

When you're done, the `main` branch should contain the code for both feature branches, and both features should be working. Make sure your merges didn't break anything! 

Test, test, test, and test again.  Is the `main` branch still working?  Do you need to fix anything before going to the next step?  If so, commit to `main` to correct the problem(s).  Keep track of this, and discuss in your blog below.

## Step 6. Push your Main Branch to GitHub

Push your fully merged and tested `main` branch to GitHub:

```sh
$ git push origin main
```

## Step 7. Close your Issues

Close your original issues, and provide a link in the comments to the merge commit on GitHub that closes the feature.  On GitHub the URL for a commit follows this format:

https://github.com/username/project-name/commit/commit-sha

For example, the `11a9e21d73df8cbd67db7163b42b30e052fbcca0` commit (which we can shorten to `11a9e21`) for this repo is at:

https://github.com/Seneca-CDOT/topics-in-open-source-2021/commit/11a9e21d73df8cbd67db7163b42b30e052fbcca0

When you close your issue, add a comment like this:

> Closed by https://github.com/Seneca-CDOT/topics-in-open-source-2021/commit/11a9e21d73df8cbd67db7163b42b30e052fbcca0

## Step 8. Write a Blog Post

Write a blog post about the process of working in parallel branches in your project.  In your post, include links to everything you discuss (e.g., the project repo, your issues, your merge commits).

Discuss what you did, the changes you made for your features, and the process of doing your merges.  What problems did you have?  What did you learn?  What would you do differently next time?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name | Blog Post (URL) | Issues URLs | Merge Commit URLs |
|------|-----------------|-------------|-----------------|
| Aubrey Du | [Blog Post](https://dev.to/aubreyddd/experience-in-working-with-parallel-branches-29e2) | [issue#7](https://github.com/AubreyDDD/Repository-Context-Packager/issues/7) & [issue#8](https://github.com/AubreyDDD/Repository-Context-Packager/issues/8) | [Fast-forward](https://github.com/AubreyDDD/Repository-Context-Packager/commit/fa874c8741401c025426be35a1daf5dd871a2306) & [Conflict-merge](https://github.com/AubreyDDD/Repository-Context-Packager/commit/2a927ed00ebb9238ff39d4c90727bf5751d17095) |
| Hok Kan Cheung | [Blog Post](https://dev.to/denisc96/adding-features-to-my-open-source-project-in-different-branches-16ao) | [issue#13](https://github.com/DenisC96/Repo-Context-Packager/issues/13) & [issue#14](https://github.com/DenisC96/Repo-Context-Packager/issues/14) | [Fast-forward](https://github.com/DenisC96/Repo-Context-Packager/commit/b8d081ed7a50e30b5607019e78ad5013ed110daa) & [Conflict-merge](https://github.com/DenisC96/Repo-Context-Packager/commit/fafbe6dc0fdafe4e1d33323a28cfa6f283d0099b) |
| Cynthia Fotso | [Blog Post](https://dev.to/cynthia_f/working-with-parallel-branches-in-my-project-gdj) | [issue#13](https://github.com/CynthiaFotso/Repository-Context-Packager/issues/13) & [issue#14](https://github.com/CynthiaFotso/Repository-Context-Packager/issues/14) | [Fast-forward](https://github.com/CynthiaFotso/Repository-Context-Packager/commit/1fecb08c492e9567f122db3c940e2b0a96096c62) & [Conflict-merge](https://github.com/CynthiaFotso/Repository-Context-Packager/commit/202e57c3171a9693ca1dc35c7cc21a57170e977d) |
| Hitesh Sachdeva | [Blog Post](https://dev.to/hsachdeva9/working-in-parallel-branches-lessons-from-my-project-1945) | [issue#6](https://github.com/hsachdeva9/share-my-repo/issues/6) & [issue#7](https://github.com/hsachdeva9/share-my-repo/issues/7) | [Fast-forward](https://github.com/hsachdeva9/share-my-repo/commit/c25f16824508f83493152da24da89bd89a64073a) & [Conflict-merge](https://github.com/hsachdeva9/share-my-repo/commit/9b57bc49d484e869d6e56931428b7e2df8f161ab) |
| Dharam Ghevariya | [Blog Post](https://dev.to/dharam_ghevariya_0d946c37/working-with-the-two-parallel-branches-in-git-17m8) | [issue#9](https://github.com/dharamghevariya/repo-contextr/issues/9) & [issue#10](https://github.com/dharamghevariya/repo-contextr/issues/10) | [Fast-forward](https://github.com/dharamghevariya/repo-contextr/commit/afcc16197af0923cfd064fbb96a5ddb92c234df6) & [Conflict-merge](https://github.com/dharamghevariya/repo-contextr/commit/1cde6c1974043e68843cf13c1e591e300037b4a1) |
| Abhinav | [TBD]() | [issue#5](https://github.com/Abhinavintech/Repo-Contextor/issues/5) & [issue#4](https://github.com/Abhinavintech/Repo-Contextor/issues/4) | [Fast-forward](https://github.com/Abhinavintech/Repo-Contextor/commit/5a239b1cd8acaf1c5b67910f454de7e87e0a1e37) & [Merge-Conflict](https://github.com/Abhinavintech/Repo-Contextor/commit/b5716acc28f02381cfc48e5fc38da59cc7ce5136) |
| Sheng-Lin Yang | [Blog Post (WIP)](https://dev.to/slyang08/osd600lab3-git-branches-usage-2p4p-temp-slug-1428763?preview=c814b089d0ff05940251a3af572019d548c49cc2c6833f6358c84169ed09827de4f429868a8dcea4b43421954ccd73623c08a6f4455300026b715f30) | [issue-8](https://github.com/slyang08/repo-snapshot/issues/8) & [issue-9](https://github.com/slyang08/repo-snapshot/issues/9) | [Fast-forward](https://github.com/slyang08/repo-snapshot/commit/9b8994b28f743980f81b1ab8fb9f2c284e0ced19) & [three-way recursive](https://github.com/slyang08/repo-snapshot/commit/d2ec713035d208ba02288b9ec74334c7a0d1e6d6) |
| Oleksandra Kordonets | [Blog Post](https://dev.to/oleksandrakordonets/osd600-lab3-fi) | [issue#11](https://github.com/OleksandraKordonets/Repository-Context-Packager/issues/11) & [issue#12](https://github.com/OleksandraKordonets/Repository-Context-Packager/issues/12) | [Fast-forward](https://github.com/OleksandraKordonets/Repository-Context-Packager/commit/a92b2a63de0ebeba6589eb7d9a1eab183d43b821) & [Conflict-merge](https://github.com/OleksandraKordonets/Repository-Context-Packager/commit/5a4942349eb87caf77969f3535dde151d52e83ec) |
| Steven Hur | [Blog Post](https://dev.to/jongwan93/developing-two-features-at-once-with-git-branches-merge-2l0m) | [issue#7](https://github.com/Jongwan93/Repo_Code_packager/issues/7) & [issue#8](https://github.com/Jongwan93/Repo_Code_packager/issues/8) | [first-merge](https://github.com/Jongwan93/Repo_Code_packager/commit/4e7f57eeb3e85c45dbdc60def78d54728b6b0e3c) & [second-merge](https://github.com/Jongwan93/Repo_Code_packager/commit/03c367520e5be68f77f177936a7df25bb0def13e) |
| Kyle Homen | [Blog Post](https://dev.to/kphero/osd600-lab-3-4e4a) | [issue#8](https://github.com/kphero/repository-context-packager/issues/8) & [issue#9](https://github.com/kphero/repository-context-packager/issues/9) | [Fast-forward](https://github.com/kphero/repository-context-packager/commit/03b8c2fdbb78fce94cf2a2387d0786d955a3d79d) & [Conflict merge](https://github.com/kphero/repository-context-packager/commit/e031085c8441b9db22931a0a09d5cd31afd1a0e0) |
| Baihua Chen | [Blog Post](https://www.parkerchenca.com/en/article/27af0ccf-d7f8-808f-9430-f0700e07d8f9) | [issue#19](https://github.com/BHChen24/repo2context/issues/19) & [issue#20](https://github.com/BHChen24/repo2context/issues/20) | [Fast-forward](https://github.com/BHChen24/repo2context/commit/c9ae3957f1fa1749659181ba6c0773c1a7c9d0b8) & [Conflict merge](https://github.com/BHChen24/repo2context/commit/4817fc097517a3c6a7daa8bbd7bcd1d02f25e2a3) |
| Elshad Humbatli | [Blog Post](https://dev.to/elsad_humbetli_0971c995ce/git-branching-and-merge-strategies-4b4l) | [issue#9](https://github.com/ElshadHu/RepositoryContextPackager/issues/9) & [issue#10](https://github.com/ElshadHu/RepositoryContextPackager/issues/10) | [Fast-forward](https://github.com/ElshadHu/RepositoryContextPackager/commit/4831ea3b4f65ac141354c3d01523f72be65cb372) & [three-way recursive](https://github.com/ElshadHu/RepositoryContextPackager/commit/e714be72bdf5da1ee7954e7417a3d55643005896) |
| Wen-Hao Yang | [Blog Post](https://dev.to/whyang9701/the-parallel-branches-on-git-4j6j) | [issue#9](https://github.com/whyang9701/repopal/issues/9) & [issue#10](https://github.com/whyang9701/repopal/issues/10) | [Fast-forward](https://github.com/whyang9701/repopal/commit/cd176422037ffb31979515a495e580ce2fbb2d4) & [Conflict-merge](https://github.com/whyang9701/repopal/commit/56cd1e76329e63e4289d7ef4bb0e0ed69134bdd6) |
| **Abdulgafar Tajudeen** | [Blog Post](https://dev.to/tajudeen_abdulgafar_e0363/parallel-branch-development-with-git-1lgm) | [issue#12](https://github.com/Abdulgafar4/repo-context-packager/issues/12) & [issue#13](https://github.com/Abdulgafar4/repo-context-packager/issues/13) | [Fast-forward](https://github.com/Abdulgafar4/repo-context-packager/commit/e83e05f4bc0de9cd23611356cad96e1148cfc409) & [Recursive](https://github.com/Abdulgafar4/repo-context-packager/commit/ce0650471dcb660e8363bcf3746127ffaaf90f7f) |
| Name               | Blog Post                                                                 | Issues                                                                                           | Merge Type                            |
|--------------------|---------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|---------------------------------------|
| Karthika Krishnan  | [Lab 3 Blog](https://dev.to/kkrishnan10/lab-3-osd600-pg8)                  | [Issue #3 – Verbose Mode](https://github.com/kkrishnan10/ContextWeaver/issues/3), [Issue #4 – Line Numbers](https://github.com/kkrishnan10/ContextWeaver/issues/4) | Fast-forward & Conflict (Merge)       |

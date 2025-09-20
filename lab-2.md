# Lab 2

## Due Date

Friday Sept 19 by Midnight.

## Overview

This week we are going to practice contributing and submitting Pull Requests to other repos we don't own. This lab will help you gain experience doing the following:

- forking and cloning other projects
- creating branches to work on new features and fix bugs
- working on code you didn't write, trying to maintain the original style and not break things 
- learning more about file system operations and timestamp handling
- creating pull requests
- collaborating with other developers on GitHub
- reviewing code changes
- updating your pull requests to include fixes for review comments

## Step 1. Pick another Student Project

Use Teams to pick another student's 0.1 project. You can work on **any** project other than your own, and you do **not** need to work with the same partner as last week. Ideally, make sure no one else is working on this repo if possible (one student per repo for this lab is ideal, but not a requirement). You can start by messaging the owner.

## Step 2. Add a New Feature: Recent Changes Filter

When working with Repository Context Packagers and LLMs, it's often useful to focus on files that have been recently modified rather than the entire codebase. This helps provide more relevant context about active development areas and recent changes that might need attention.

You are asked to add a new command-line flag: `--recent` or `-r`. When the program is run with the `--recent`/`-r` flag set, it will only include files that have been modified within the last 7 days (use "7 days" as a the default, but this could be configurable, if you have extra time) in the output.

**Example Usage:**
```bash
# Only package files modified in the last 7 days
tool-name . --recent

# Can be combined with other flags
tool-name . -r --output recent-changes.txt
```

**Expected Output Changes:**
The tool should add a new section to its output format and only include recent files:

```markdown
## File Contents
[Only the recently modified files would be included here]
```

**Optional Enhancement:** If you have extra time and interest, you can also include when each file was last modified (e.g., "Modified: src/main.js (2 days ago)") in the Recent Changes section.

## Step 3. File an Issue

Search through the existing Issues to make sure no one has filed an Issue for this feature yet. If there is one already, move on to another project repo.

If there isn't, file an **Issue** to add this new feature. Describe what you want to do in detail, and mention that you'd like to work on this. Give enough information for the project owner to understand what you plan on doing, and give feedback about how they want it done.

## Step 4. Fork, Clone, Branch

**Fork** the other student's project on GitHub, then **clone** your fork. Next, create a branch for your work. If you filed Issue #5, name your new branch `issue-5`:

```sh
git checkout -b issue-5
```

Do all of your changes (i.e., all of your commits) on this branch, **not** the `main` branch.

## Step 5. Write the Code

First, read the existing code. Get a sense of how it's organized (files, classes, functions), and make sure you can run it. If the code is broken before you begin making changes, it will be hard to test your work. If you're unclear about how something is written, ask the owner for tips. Remember, open source is a team sport. You don't need to struggle on your own in silence. Use the community to discuss your work and get help.

You will need to make the following changes to your partner's repo:

### Implementation Steps

1. **Add the CLI flag**: Find where your partner handles command-line flags and add support for `--recent` and `-r`

2. **Implement file timestamp checking**: Create a function to check if a file was modified within the last 7 days using file system timestamps

3. **Filter the file list**: Modify the existing file discovery logic to only include recent files when the flag is set

4. **Add the summary section**: Include a "Recent Changes" section in the output that shows how many recent files were found

### Implementation Hints

**File Timestamp Checking Logic (pseudo-code):**

```
function isRecentlyModified(filePath, days = 7):
    try:
        fileStats = getFileSystemStats(filePath)
        lastModifiedTime = fileStats.modificationTime
        currentTime = getCurrentTime()
        
        timeDifference = currentTime - lastModifiedTime
        daysDifference = convertToDays(timeDifference)
        
        return daysDifference <= days
    catch FileNotFoundError:
        return false
```

**Key concepts you'll need to research in your target language:**
- How to get file system statistics/metadata
- How to extract the "last modified" timestamp from file stats
- How to calculate the difference between two timestamps
- How to convert time differences to days

**Integration Points:**
- Find where command-line arguments are parsed and add the new flag
- Locate the file discovery/filtering logic and add the timestamp check
- Find where the output sections are generated and add the "Recent Changes" section
- Make sure the file contents section only includes recent files when the flag is used

**Example Integration Flow:**
```
1. Parse command line → detect if --recent flag is set
2. Discover files → for each file, check if isRecentlyModified()
3. Filter file list → keep only recent files if flag is set
4. Generate output → add "Recent Changes" summary section
5. Include file contents → process only the filtered file list
```

Once you understand the existing code, start making changes in order to implement your feature. Make sure you write your code as closely to the style of the original author as possible. Make it look like the same person wrote all the code. Pay attention to how they name things, how they do formatting, where they put things, etc. You're not trying to rewrite their code in **your** style, but write new code in **their** style.

**Try to change as little as possible in the existing code**. Don't start rewriting everything because you like a different style. Don't touch code that is unrelated to your changes. Don't fix bugs unrelated to your current work (that should be done in another issue, pull request, branch). Be focused! **Touch only the code you need to in order to make your changes work**. Write as little code as possible, while still making sure the feature works. NOTE: if you do find other bugs while you are working, feel free to file additional issues in the other student's repo.

As you work, **commit** changes to your branch. For example, you might start by adding support for the `--recent` and `-r` flags. Once that's written, you should commit your code before proceeding further. Your commits should be small, and tell a story: "Add --recent and -r flags", "Implement file timestamp checking", "Add Recent Changes output section", etc.

Make sure your changes don't break the original code. Test, test, test, and test again. Test with files that are recent, files that are old, and edge cases like files that don't exist. When you are satisfied that things are working, proceed to step 6.

## Step 6. Update the Docs or Other files

Because your code is adding a feature, it's likely that you need to update other non-code files as well. For example, the docs (README) will need to be updated with info about this new feature, including:

- How to use the `--recent` flag
- What "recent" means (last 7 days)
- An example of the output format
- How it can be combined with other flags

There could be other files that need to be updated as well (help text, usage examples, etc.).

Making changes to a project often involves updating code, tests, dependencies, etc. Make sure you look for all the places you need to update things. Include all of these related changes in your branch.

## Step 7. Create a Pull Request

When you're finished Steps 1-6, create a **Pull Request**. Start by pushing your branch to your fork on GitHub (i.e. your `origin`). Assuming you were working on a branch called `issue-5`:

```sh
git push origin issue-5
```

Obviously you should rename `issue-5` to the actual branch name you are using.

Follow [these steps](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) to create a Pull Request from your branch. Pay attention to the following:

1. Pick the correct branch in your repo (e.g., `issue-5` for you and `master` or `main` for the original repo). You want your work to get merged into the original project's `master` or `main` branch eventually
2. Write a complete **title** for your pull request. For example, "Add support for --recent/-r flag to filter recently modified files"
3. Write a complete **description** of what you did, including info that this `Fixes #5` (or whatever Issue number you are fixing). [GitHub will automatically link an Issue and Pull Request for you if you use the correct syntax](https://docs.github.com/en/free-pro-team@latest/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword). In your description, talk about what you changed in the code, how you did it, explain why you made certain choices, and discuss any problems you encountered or bugs you know about. Make sure the project owner can understand why and what you want to change with your pull request. Be detailed!

## Step 8. Get Feedback and Update your Pull Request

Find the original repo's owner on Slack, and politely ask them to review your Pull Request. It is almost guaranteed that they will ask you to make changes (NOTE: if you are reviewing someone else's changes to your repo, please ask them to change something so they can practice this part, even if it's small).

When you are asked to make changes, go back to your code and make sure you are on the same branch that you submitted. For example, `git checkout issue-5` to get on the `issue-5` branch.

Edit the code to address the reviewer's comments. Make sure you deal with all of them! When you're done, add another commit to this branch:

```sh
git checkout issue-5
git add file1
git commit -m "Updating x, y, and z based on review feedback"
git push origin issue-5
```

Again, change `issue-5` to whatever branch you are working on. Once you've done this, go back to the Pull Request on GitHub and leave a comment telling the reviewer you have completed all their changes, and what you did to accomplish them.

Repeat this cycle as many times as necessary for the [project owner to Approve your changes](https://docs.github.com/en/enterprise/2.13/user/articles/approving-a-pull-request-with-required-reviews) and [merge your work](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/merging-a-pull-request).

NOTE: if you are merging another student's work on your `main` branch, make sure you pull these changes into your local machine afterward (assuming you are working on the `main` branch):

```sh
git checkout main
git pull origin main
```

This will bring all of the new code changes into the repo on your local machine so that you can build on top of them. If you forget to do this, the changes will be included in your repo on GitHub but **not** in your locally cloned repo.

Also, make sure the original Issue gets closed once the Pull Request is merged. It might have happened automatically, depending on whether or not the original issue included the text `Fixes #5` (or whatever the issue number is) in the description.

## Step 9. Write a Blog Post

Write a blog post about the process of contributing a code change to another project. In your post, include links to everything you discuss (e.g., the project repo, your issue, your pull request). Discuss what you did, the changes you made for your feature, and the process of getting your work accepted. What problems did you have? What did you learn? What would you do differently next time?

Talk about the technical aspects: How did file timestamps work in the language you were working with? What challenges did you face integrating with the existing codebase? How did you handle edge cases?

If your repo received a pull request, please also talk about what it was like to get a submission. How much did you need the author to change? How did that process go? What did you learn about code review?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)            | Your PR (URL) | PR(s) to Your Repo, if any (URL) |
|---------------|----------------------------|---------------|----------------------------------|
| David Rivera | [Blog](https://dev.to/david_rivera_8d845b35931e/osd600-lab-2-32ag) | [repo-context-package](https://github.com/Abdulgafar4/repo-context-packager/pull/10) | [PR](https://github.com/RiverDave/rust-cli-tool/pull/28) |
| Karthika Krishnan | [Blog Post](https://dev.to/kkrishnan10/lab-2-43hi) | [PR](https://github.com/Jongwan93/Repo_Code_packager/pull/4) | N/A |                       
| Kyle Homen | [Blog](https://dev.to/kphero/osd600-lab-2-544l) | [Repo-Context-Packager](https://github.com/DenisC96/Repo-Context-Packager/pull/12) | [repository-context-packager](https://github.com/kphero/repository-context-packager/pull/7) |
| Abhinav | [Blog](https://dev.to/abhinavintech/commitment-2kh6)| [Share-my-repo](https://github.com/hsachdeva9/share-my-repo/pull/5) | [Repo-Contextor](https://github.com/Abhinavintech/Repo-Contextor/pull/3) |
| Baihua Chen | [Blog](https://www.parkerchenca.com/en/article/272f0ccf-d7f8-804a-98a4-c19be1e18de3) | [rust-cli-tool](https://github.com/RiverDave/rust-cli-tool/pull/28) | N/A |
| Steven Hur | [Blog](https://dev.to/jongwan93/my-first-pull-request-a-deep-dive-into-open-source-contribution-3n2c) | [Repo-Context-Packager](https://github.com/DenisC96/Repo-Context-Packager/pull/11) | [Repo-Code-Packager](https://github.com/Jongwan93/Repo_Code_packager/pull/6)  |
| Oleksandra Kordonets | [Blog Post](https://dev.to/oleksandrakordonets/osd600-lab2-4fig) | [repo-context-package](https://github.com/ElshadHu/RepositoryContextPackager/pull/6) | [Repository-Context-Packager](https://github.com/OleksandraKordonets/Repository-Context-Packager/pull/10) |
| Wen-Hao Yang | [Blog](https://dev.to/whyang9701/how-to-contribute-a-feature-to-someone-elses-repository-2lo) | [Repository-Context-Packager](https://github.com/AubreyDDD/Repository-Context-Packager/pull/6) | [repopal](https://github.com/whyang9701/repopal/pull/8) |
| Hitesh Sachdeva | [Blog](https://dev.to/hsachdeva9/contributing-a-code-change-to-an-open-source-project-188l) | [Repo-Contextor](https://github.com/Abhinavintech/Repo-Contextor/pull/3) | [share-my-repo](https://github.com/hsachdeva9/share-my-repo/pull/5) |
| Aubrey Du | [Blog](https://dev.to/aubreyddd/experience-with-contributing-to-open-source-project-212f) | [repo-snapshot](https://github.com/slyang08/repo-snapshot/pull/7) | [Repository-Context-Packager](https://github.com/AubreyDDD/Repository-Context-Packager/pull/6) |
| Sheng-Lin Yang | [Blog](https://dev.to/slyang08/osd600lab2-how-to-contribute-a-feature-to-a-repository-11le) | [repopal](https://github.com/whyang9701/repopal/pull/8) | [repo-snapshot](https://github.com/slyang08/repo-snapshot/pull/7) |
| Hok Kan Cheung | [Blog](https://dev.to/denisc96/first-pull-request-on-open-source-project-by-classmate-2g0o) | [repository-context-packager](https://github.com/kphero/repository-context-packager/pull/7) | [Repo-Context-Packager PR #11](https://github.com/DenisC96/Repo-Context-Packager/pull/11) & [Repo-Context-Packager PR #12](https://github.com/DenisC96/Repo-Context-Packager/pull/12) |
| Cynthia Fotso | [Blog](https://dev.to/cynthia_f/osd-600-lab-2-4na6) | [repo-contextr](https://github.com/dharamghevariya/repo-contextr/pull/2) | [Pull request to my repo](https://github.com/CynthiaFotso/Repository-Context-Packager/pull/12) |
| Abdulgafar Tajudeen | [Blog](https://dev.to/tajudeen_abdulgafar_e0363/repository-context-packager-v001-release-emp) | [ContextWeaver](https://github.com/kkrishnan10/ContextWeaver/pull/2) | [Repo-Context-Packager](https://github.com/Abdulgafar4/repo-context-packager/pull/10) |
| Elshad Humbatli | [Blog](https://dev.to/elsad_humbetli_0971c995ce/first-pull-request-4l1) | [PR](https://github.com/OleksandraKordonets/Repository-Context-Packager/pull/10) | [To-my-Repo](https://github.com/ElshadHu/RepositoryContextPackager/pull/6)
| Dharam Ghevariya | [Blog](https://dev.to/dharam_ghevariya_0d946c37/raising-pr-to-another-repository-583a) | [PR](https://github.com/CynthiaFotso/Repository-Context-Packager/pull/12) | [PR-to-my-repo](https://github.com/dharamghevariya/repo-contextr/pull/2)

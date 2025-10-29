# Lab 6

## Due Date

Monday Oct 27 by Midnight.

## Overview

Over the next two weeks, we are going to extend our 0.1 projects by exploring the features of another similar open source project, [Repomix](https://repomix.com/).  We'll also use this lab in order to explore how it works, and get inspiration for our own tools.

This lab will help you practice the following:

- evaluating existing open source projects for inspiration and ideas when building your own solutions
- reading the code for an existing open source project
- prototyping a new feature and implementing a working proof-of-concept
- planning future work via Issues

## Step 1: Learning Repomix

Please read the [Repomix Guide](https://repomix.com/guide/). Pay special attention to features in Repomix that you don't have in your own tool.  In the open source world, it's fine to copy where licenses allow it. [Repomix's License](https://github.com/yamadashy/repomix/blob/main/LICENSE) allows you to *"use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software,"* as long as you accept and maintain the license.

You are asked to pick a feature of Repomix that you think is interesting. You are free to pick whatever feature you like.

# Step 4: Read the Code

Reading source code is a critical skill.  The best way to do it is to have a goal--it's hard to read source code like a book (i.e., you don't sit down and start reading at `main()`!).  You want to use tools to help you navigate around and find what you're looking for.  We'll practice reading-with-a-goal by using Repomix and your chosen Feature from the previous step.

You are asked to try and locate all of the code related to your feature.  This includes:

- implementation
- tests
- build or configuration settings
- docs
- Pull Requests and Issues related to the original work

Here are some strategies we can use:

1. [git grep](https://git-scm.com/book/en/v2/Git-Tools-Searching).  Git has built-in search capabilities.  Whenever you `clone` a repo, you can use `git grep` to search within the tracked files and folders.  For example, you might look for a keyword like a function name, a string you see in the UI, etc.
2. [GitHub Code Search](https://github.com/features/code-search).  GitHub also has many advanced search features built into the UI.  Using it you can navigate files and folders, look at type information (e.g., click a function to see where it's defined or referenced).  There are lots of [powerful features to explore](https://www.youtube.com/watch?v=ujVY8xqkflQ).
3. [Using AI](https://chat.openai.com/).  Large Language Models (LLMs) are excellent for helping us understand what existing code is doing.

# Step 5: Write Your Code Reading Results

Create a blog post explaining what you learned about how your feature is implemented.  Be detailed and technical!  Include links to files or lines of code you reference.  Give a summary of what the feature is and how it works.  Next, talk about how the code that makes it work is organized and written.  Give examples of things you learned while reading the code (e.g., styles of programming or ways of solving problems you've never thought about before), aspects that were hard to understand, and anything you're still trying to decipher.  Also talk about the strategies you used to read the code.  Were you able to learn everything you needed from GitHub?  Did you need to use AI to help?  What worked best?

Often code reading is something we do to get a sense vs. a perfect understanding of how software works.  Don't pressure yourself to be perfect, but also don't give up easily.  If you get stuck, take a break and come back to it again another day.

# Step 6: Plan your Feature and File Issues

Now it's your turn to implement something similar in your own project.  Plan how you'll implement a prototype of this feature using GitHub Issues.  File Issues in your repo to document what needs to be done and ideas on how you'll approach the work.  The smaller you can make each Issue, the easier it will be to fix them.

Next, prototype the feature in your project.  Prototyping means building just enough of a feature in order to understand how the finished version might work.  It doesn't need to be 100% complete or perfect.  With a prototype, going fast is more important than being meticulous and detail oriented.

Create a branch and start implementing your code, committing to git as you knock-off various bits of the work.

When you're done, you should have something that can be squashed and merged into your default branch.  It can be a simple proof-of-concept (missing key elements), as long as it works and proves your idea.

# Step 7: File Follow-Up Issues

By the of the lab, for any aspects of the feature that you can't get done, file more Issues to be fixed later on.  Challenge yourself to stay on schedule, and convert unfinished work into Issues to be solved in subsequent releases.  Figure out what you need to cut in order to ship something on time.  Shipping on time is more important than being perfect and never shipping. Software is never done, so it's important to learn to embrace the chaos of rolling releases and ongoing bug fixes. 

# Step 8: Write a Blog Post about your Feature

After you're all done, write about your project's new feature.  Here are some ideas to touch on in your post:

- Describe your feature.  How does it work?  What problem(s) does it solve?  What does it do?
- What did you build it?
- How did Repomix inspire your feature?
- What did you do similarly to Repomix, and what did you do differently?
- What are your next steps for the feature and how can people get involved to help you move it forward (e.g., issues you've filed)

Remember, make sure you include URLs to everything you discuss.

## Submission

When you have completed all the requirements above, please add your details below, copying the template:

***

### Student Name

1. Blog Post about Code Reading Analysis of Repomix Feature: https://dev.to/{your-name}/reading-repomix-code
1. Blog Post about Writing the same Feature in your Project: https://dev.to/{your-name}/announcing-my-new-feature
1. GitHub Commit https://github.com/{your-username}/{your-repo}/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca


### Oleksandra Kordonets

1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/oleksandrakordonets/code-reading-analysis-understanding-the-repomix-compress-feature-264p)
1. [Blog Post about Writing the same Feature in your Project](https://dev.to/oleksandrakordonets/adding-a-compress-feature-to-my-cli-tool-28mc)
1. [GitHub Commit](https://github.com/OleksandraKordonets/Repository-Context-Packager/commit/f41d59ad28426e5bb7e65b6f3986b35718eecfd6)
***

### Kyle Homen

1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/kphero/reading-the-code-repomix-15gd)
1. [Blog Post about Writing the same Feature in your Project](https://dev.to/kphero/osd-lab-6-1nak)
1. [GitHub Commit](https://github.com/kphero/repository-context-packager/commit/1f08bf3f9c6e708a14a360c0b5fc332c908fec39)
***

### Dharam Ghevariya

1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/dharam_ghevariya_0d946c37/token-count-optimization-feature-on-repomix-528h)
1. [Blog Post about Writing the same Feature in your Project](https://dev.to/dharam_ghevariya_0d946c37/implementing-token-count-optimization-in-repo-contextr-1bkg)
1. [GitHub Commit](https://github.com/dharamghevariya/repo-contextr/commit/d64a09bb9c37fd89c2fa9aa415bbfd3568683bf2)
***

### Sheng-Lin Yang

1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/slyang08/understanding-a-new-feature-from-repomix-1gf)
1. [Blog Post about Writing the same Feature in your Project](https://dev.to/slyang08/new-feature-with-token-count-3ic)
1. [GitHub Commit](https://github.com/slyang08/repo-snapshot/commit/6a343dc425c9c47a1fd7b2b78c0659895b30917e)
***

### Baihua Chen

1. [Blog Post about Code Reading Analysis of Repomix Feature](https://www.parkerchenca.com/en/article/299f0ccf-d7f8-8038-bdce-e2eaeb126e8c)
1. [Blog Post about Writing the same Feature in your Project](https://www.parkerchenca.com/en/article/299f0ccf-d7f8-8096-b7ea-fbe88c540de7)
1. [GitHub PR](https://github.com/BHChen24/repo2context/pull/31) | [GitHub Commits](https://github.com/BHChen24/repo2context/pull/31/commits) Have several commits for the feature.
***

### Karthika Krishnan

1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/kkrishnan10/code-reading-analysis-repomix-ignore-feature-mem)
1. [Blog Post about Writing the same Feature in your Project](https://dev.to/kkrishnan10/lab-6-writing-the-git-aware-ignore-feature-in-my-project-5420)
1. [GitHub Commit](https://github.com/kkrishnan10/ContextWeaver/commit/96dc41e559440927ec1ccde8335e6cfa25b68302)
***

### Steven Hur

1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/jongwan93/a-deep-dive-into-repomix-how-a-simple-style-flag-powers-multiple-output-formats-1caa)
1. [Blog Post about Writing the same Feature in your Project](https://dev.to/jongwan93/multi-format-outputs-for-repocodepackager-2i17)
1. [GitHub Commit](https://github.com/Jongwan93/Repo_Code_packager/commit/bf25830b018228b956bac86640b0626430368e82)
***

### Elshad Humbatli

1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/elsad_humbetli_0971c995ce/code-analysis-repomix-3pbg)
1. [Blog Post about Writing the same Feature in your Project](https://dev.to/elsad_humbetli_0971c995ce/token-count-tree-feature-from-repomix-inspiration-to-c-implementation-4n3i)
1. [GitHub Commit](https://github.com/ElshadHu/RepositoryContextPackager/commit/43143cabc2a7fc749a46f23f01b9f545f7004fdc)
***
### Wen-Hao Yang

1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/whyang9701/what-is-my-way-to-trace-feature-in-the-new-project-39o6)
1. [Blog Post about Writing the same Feature in your Project](https://dev.to/whyang9701/new-remote-feature-in-the-repopal-49jc)
1. [GitHub Commit](https://github.com/whyang9701/repopal/commit/84e0a1524bfc18e109d1f8c4cfd1435aa4d04c9f)
***

### Aubrey Du

1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/aubreyddd/exploring-repomix-and-learning-from-its-feature-733)
1. [Blog Post about Writing the same Feature in your Project](https://dev.to/aubreyddd/implementing-new-feature-in-repository-context-packager-2n83)
1. [GitHub Commit](https://github.com/AubreyDDD/Repository-Context-Packager/commit/a1e2eee8e183aed702e0d5add098806a0befa03b)
***

### David Rivera
1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/david_rivera_8d845b35931e/osd600-lab-6-repomixs-token-count-tree-feature-and-its-prototyping-in-rust-2a2m)
1. [Github Commit](https://github.com/RiverDave/rust-cli-tool/pull/39/commits)
***
### Hitesh Sachdeva

1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/hsachdeva9/understanding-the-gitignore-feature-in-repomix-a-technical-deep-dive-4lf)
1. [Blog Post about Writing the same Feature in your Project](https://dev.to/hsachdeva9/adding-gitignore-support-to-share-my-repo-a-new-feature-to-streamline-repository-analysis-3f95)
1. [GitHub Commit](https://github.com/hsachdeva9/share-my-repo/commit/a3e2c02fbe35a4d9a556d8ea54d39001271c458f)
***

### David Rivera
1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/david_rivera_8d845b35931e/osd600-lab-6-repomixs-token-count-tree-feature-and-its-prototyping-in-rust-2a2m)
1. [Github Commit](https://github.com/RiverDave/rust-cli-tool/pull/39/commits)
***

### Hok Kan Cheung

1. [Blog Post about Code Reading Analysis of Repomix Feature](https://dev.to/denisc96/read-and-learn-from-open-source-projects-4ch5)
1. [Blog Post about Writing the same Feature in your Project](https://dev.to/denisc96/adding-new-feature-inspired-by-other-projects-mco)
1. [GitHub Commit](https://github.com/DenisC96/Repo-Context-Packager/commit/269aa774986aa11d3679cb601cead391c9a71424)
***


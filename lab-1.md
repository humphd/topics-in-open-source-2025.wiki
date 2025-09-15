# Lab 1

## Due Date

Friday September 12th by midnight.

NOTE: this lab requires you to have completed **some** of your [[Release 0.1|release-0.1]] before you can continue.  However, your [[Release 0.1|release-0.1]] does ***not*** need to be completely finished before you do this lab.

## Overview

So far your [[Release 0.1|release-0.1]] has been an individual project.  Lab 1 will change that so you begin working on the code in a community.  This lab will help you practice the following:

- using Teams to network and collaborate with community members
- learning how to "release early, release often" vs. waiting for a project to be "perfect"
- thoroughly test and review code you didn't write
- identify bugs, missing features, and other issues in a GitHub repository
- file useful GitHub Issues
- have the open source community test and review your own code
- collaborate with the wider open source community on GitHub 

## Step 1. Networking on Teams

Use MS Teams to find a partner for this lab (you can work with many different people in the course, you don't have to be partners forever) to review and test your Release 0.1 code.  You can work with anyone in the course, just let people know in Teams that you're looking for a partner.

Each student needs to:

1. complete enough of Release 0.1 to get something reviewed (does not need to be finished)
1. find a partner in the class via Teams to collaborate with on this lab
1. review, test, and file GitHub Issues in your partner's project repo
1. have another student review, test, and file issues in your project repo.  You can review/test the code of the student who reviews/tests yours, or you can work with another student (i.e., you don't both have to be each other's partner).  If someone has already reviewed/tested a particular repo, move on to one that hasn't been reviewed/tested yet; however, it's fine if multiple people work on the same repo, too.
1. fix and close all issues filed by your reviewer

NOTE: even if your Release 0.1 code isn't perfect (no code is ever perfect!), or isn't finished, you can still have someone review and test it. Software is never done.

## Step 2. Review and Test

Each project needs to be reviewed and tested by another student.  This means doing each of the following steps, and keeping track of what does and doesn't work, what is and isn't clear, etc:

1. find and fork the repo on GitHub
1. clone the fork locally (i.e., to your own machine)
1. follow the instructions in the project's `README.md` file (make sure it has one!) to set up the project on your machine
1. follow the `README.md` instructions to run the project in various ways
1. read the code from start to finish, see below.

## Step 3. Review and File Issues

You are asked to do a ***detailed review*** of the project and its code.

> [!NOTE]
> This is ***not*** a review of the developer, only the code.  Reviews should help developers, and their software, get better, and aren't meant to belittle or make people feel small or incompetent.  Use this process to encourage and collaborate with one another.  Remember: writing software is HARD, and we need each other's help to do it well.

Use GitHub Issues (async communication), Teams (sync text/audio/video/screenshare) to discuss things as you work with your partner. For each problem, bug, or improvement you find, [file a GitHub Issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue) in the original repo.  Make sure your issues are clear and include enough information to be useful.  A good issue has both a concise **Title** and also a thorough **Description** with text, screenshots, screencasts, etc. to help the developer understand the problem.

Here are some suggestions of steps to take and actions to test, but you are welcome to add more:

- Does the project have an appropriate open source `LICENSE` file? Is the copyright and license information done correctly (name, year, etc)?
- Does the `README.md` exist?  Is it clear? Could any info be added to help improve the documentation? Was any of the information wrong?  Was any information missing or assumed?
- Were there any mistakes in the README (typos, errors, formatting)? Was proper [Markdown](https://guides.github.com/features/mastering-markdown/) used?
- Did you have any problems doing the setup, installing the necessary dependencies, etc (version issues, OS issues, etc)?
- Does the `-v` or `--version` flag print the tool's name and version?
- Does the `-h` or `--help` flag print a useful help message?  Could the help message be improved?

- Does the tool allow working with the current directory?  What if you give no path (does it assume the current directory)?
- What happens if you pass a folder name?
- What happens if you pass two file names?
- What happens if the filename has a space or another special character in it?
- Does the output go to `stdout`?
- Do log messages and errors go to `stderr`?
- Does the tool generate the expected output?
- Could the output be improved in any way?
- What happens if you pass a folder that contains a large file, or a filename that points to a large file?
- Does the tool provide useful error messages when things fail?  Is there any information or formatting you could add that might improve this?
- Are at least 2 optional features implemented?  Are they discussed in the `README`?  Do they work as expected?  Can you break them with various input or steps?  List those steps/input in your issue. 
- Did you notice any issues while reading the source code? Are there formatting issues?  Could the code be cleaned up?  Is it using any incorrect or inefficient methods?  Are there better ways to write any of it?  Make detailed suggestions in your issues to show how you'd improve it.  Saying "this is not good" isn't helpful or enough.  Explain why and make suggestions about how to improve.
- Was the code easy to understand?  Could it be simplified?
- Were any parts of the code overly complex?  Could they use a comment to help document what's going on?
- Are there any features that are missing that you think other users would need?
- Finally, what did you like about the code and/or project?  Did you learn anything while reading and testing the code? Make sure your feedback discusses this along with any bugs.

If you get to the end of Step 3 and can't find any Issues to file, start again and try harder!  I expect each reviewer to file ***at least 4 or 5 issues*** minimum for a project this size.  Issues can and should be small and focused on a single thing.  Software is never finished, and can always be improved.

## Step 4. Have Your Project Reviewed and Tested

The same way that you reviewed and tested another student's repo for Steps 2 and 3, have another student review and test yours.  This can be the same person that you reviewed, or someone else.  Support them as they do it, answering any questions they have as they work.

> [!TIP]
> Testing and code review is about helping us write the best software possible.  Don't take criticism personally, use it as a chance to grow.  Everyone gets their code reviewed in open source, and it's normal that you will make mistakes.  There's nothing wrong with you if someone finds a bug in your code, or suggests ways to improve things.  This is how we build high quality software.  You're not a bad programmer if you make a mistake: we all make mistakes.  Accept your reviewer's feedback as something meant to help your project get better.

## Step 5. Fix Your Issues

After your code has been tested and reviewed, take some time to fix your issues **before** submitting Release 0.1.  You are free to fix your code yourself, or submit fixes to the project you review.  We'll focus on Pull Requests next week, so it's not necessary this week, if you're not feeling ready.

Once you fix the Issues your partner filed on your GitHub repo, comment on them and close them.

## Step 6. Blog About the Process and Outcomes

When you're finished Steps 1-5, write a blog post.  In your post, talk about the following:

- How did you go about doing your code reviews?  Do you prefer an async or sync approach?  Why?
- What was it like testing and reviewing someone else's code?  Did you run into any problems?  Did anything surprise you?
- What was it like having someone test and review your code?  Were you surprised by anything?
- What kind of issues came up in your testing and review?  Discuss a few of them in detail.
- Provide links to issues you filed, and summarize what you found
- Provide links to issues that were filed on your repo, and what they were about
- Were you able to fix all your issues?  What was that like?
- What did you learn through the process of doing the testing and reviewing?

Whenever possible, your blog post should contain links to the things you discuss (repos, issues, people, etc).

## Getting Help

For this to work, you're going to have to leverage your community.  Teams will be a critical tool for us all this week, as we try to find others to work with, run into problems, and need help.  Be vocal on Teams and GitHub; don't wait for people to find you.

## Submission

When you have completed all the requirements above, please submit your work by add your details to the table below.

NOTE: in order to edit this wiki, you must accept the GitHub invitation you were sent for this repository.  If you don't have one, please talk to your professor.

| Name                | Blog Post (URL)                                                                 | Repo you Reviewed (URL)                                   | Your Repo (URL)                                           | GitHub Name of Student Who Reviewed Your Repo |
|---------------------|---------------------------------------------------------------------------------|----------------------------------------------------------|-----------------------------------------------------------|-----------------------------------------------|
| Baihua Chen         | [OSD600 Lab 1](https://www.parkerchenca.com/en/article/26cf0ccf-d7f8-80a8-9f93-f0437c08ddf0) | [RepositoryContextManager](https://github.com/ElshadHu/RepositoryContextManager) & [rust-cli-tool](https://github.com/RiverDave/rust-cli-tool) | [repo2context](https://github.com/BHChen24/repo2context) | [RiverDave](https://github.com/RiverDave) for rust-cli-tool & [ElshadHu](https://github.com/ElshadHu) for RepositoryContextManager |
| Oleksandra Kordonets| [OSD600 - Lab1](https://dev.to/oleksandrakordonets/osd600-lab1-33mp)             | [Repo I Reviewed](https://github.com/CynthiaFotso/Repository-Context-Packager) | [Repository-Context-Packager](https://github.com/OleksandraKordonets/Repository-Context-Packager) | [CynthiaFotso](https://github.com/CynthiaFotso) |
| Humbatli Elshad     | [OSD600 Lab 1](https://dev.to/elsad_humbetli_0971c995ce/review-outcomes-3k4d)   | [repo2context](https://github.com/BHChen24/repo2context) | [RepositoryContextManager](https://github.com/ElshadHu/RepositoryContextManager) | [BHChen24](https://github.com/BHChen24) |
| Kyle Homen          | [OSD600 Lab 1](https://dev.to/kphero/osd600-lab-1-3a54)                         | [Repo-Context-Packager](https://github.com/DenisC96/Repo-Context-Packager) | [repository-context-packager](https://github.com/kphero/repository-context-packager) | [DenisC96](https://github.com/DenisC96) |
| Wenhao Yang         | [OSD600 Lab 1](https://dev.to/whyang9701/the-experience-about-file-issue-on-github-eg7) | [Repository-Context-Packager](https://github.com/AubreyDDD/Repository-Context-Packager) | [repopal](https://github.com/whyang9701/repopal) | [slyang08](https://github.com/slyang08) |
| Hok Kan Cheung      | [OSD600_Lab1](https://dev.to/denisc96/peer-review-on-open-source-projects-bm9)  | [repository-context-packager](https://github.com/kphero/repository-context-packager) & [Repo_Code_packager](https://github.com/Jongwan93/Repo_Code_packager) & [Repository-Context-Packager](https://github.com/OleksandraKordonets/Repository-Context-Packager) | [Repo-Context-Packager](https://github.com/DenisC96/Repo-Context-Packager) | [kphero](https://github.com/kphero) & [Jongwan93](https://github.com/Jongwan93) |
| Hitesh Sachdeva     | [OSD600 - Lab1](https://dev.to/hsachdeva9/code-review-and-testing-lessons-learned-osd600lab1-11p8) | [Repo-Context-Packager](https://github.com/CynthiaFotso/Repository-Context-Packager) | [share-my-repo](https://github.com/hsachdeva9/share-my-repo) | [Abhinavintech](https://github.com/Abhinavintech/Repo-Contextor) |
| Aubrey Du           | [OSD600 Lab 1](https://dev.to/aubreyddd/my-first-open-source-code-review-experience-5f65) | [repo-snapshot](https://github.com/slyang08/repo-snapshot) | [Repository-Context-Packager](https://github.com/AubreyDDD/Repository-Context-Packager) | [whyang9701](https://github.com/whyang9701) |
| Cynthia Fotso       | [My blog post](https://dev.to/cynthia_f/osd-600-lab-1-4128)                     | [Repo I reviewed](https://github.com/OleksandraKordonets/Repository-Context-Packager) | [My Repo URL](https://github.com/CynthiaFotso/Repository-Context-Packager) | [OleksandraKordonets](https://github.com/OleksandraKordonets) |
| Dharam Ghevariya    | [Blog Post](https://dev.to/dharam_ghevariya_0d946c37/building-contextr-a-cli-tool-to-package-repository-context-for-llms-j9g) | [repo-context-packager](https://github.com/Abdulgafar4/repo-context-packager) | [Contextr](https://github.com/dharamghevariya/contextr) | [Abdulgafar4](https://github.com/Abdulgafar4) |
| Abdulgafar Tajudeen | [Peer Review](https://dev.to/tajudeen_abdulgafar_e0363/peer-review-651)          | [Contextr](https://github.com/dharamghevariya/contextr)  | [repo-context-packager](https://github.com/Abdulgafar4/repo-context-packager) | [Dharam Ghevariya](https://github.com/dharamghevariya) |
| Sheng-Lin Yang | [Reflection of OSD600 lab-1](https://dev.to/slyang08/reflection-of-osd600-lab-1-56g3) | [repopal](https://github.com/whyang9701/repopal) | [repo-snapshot](https://github.com/slyang08/repo-snapshot) | [Aubrey Du](https://github.com/AubreyDDD) |
| Abhinav | [Blog Post](https://dev.to/abhinavintech/code-review-as-a-beginner-2bh5) | [share-my-repo](https://github.com/hsachdeva9/share-my-repo) | [Repo-Contextor](https://github.com/Abhinavintech/Repo-Contextor) | [Hitesh Sachdeva](https://github.com/hsachdeva9/share-my-repo)
| David Rivera | [Blog Post](https://dev.to/david_rivera_8d845b35931e/osd600-2-let-the-show-begin-17g) | [repo2context](https://github.com/BHChen24/repo2context) | [rust-cli-tool](https://github.com/RiverDave/rust-cli-tool) | [BHChen24](https://github.com/BHChen24)
| Karthika Krishnan | [Blog Post](https://dev.to/kkrishnan10/osd600-lab-1-reviewing-code-3gjh) | [Repository-Context-Packager](https://github.com/CynthiaFotso/Repository-Context-Packager) | [Stirling-PDF](https://github.com/kkrishnan10/Stirling-PDF) | [hsachdeva9](https://github.com/hsachdeva9/share-my-repo/commits?author=hsachdeva9)  |
| Steven Hur | [Blog Post](https://dev.to/jongwan93/osd600-first-step-p02) | [Repo-Context-Packager](https://github.com/DenisC96/Repo-Context-Packager) | [Repo_Code_packager](https://github.com/Jongwan93/Repo_Code_packager) | [DenisC96](https://github.com/DenisC96)  |

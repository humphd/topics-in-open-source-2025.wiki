# Lab 4

## Due Date

Friday Oct 3rd by Midnight.

## Overview

This week we are going to practice using git remotes and merges to collaborate with our peers on some code changes.

To accomplish this we'll once again add a new feature to our 0.1 Release app repos. This lab will help you practice the following:

- creating branches to work on new features and fix bugs
- working on a more complex code change in another project you didn't write
- working with and parsing TOML files
- using `git remote` and sharing commits, branches
- using tracking branches
- understanding the difference between `git push`, `git pull`, and `git fetch`
- working with Draft Pull Requests on GitHub
- reviewing and testing a branch from another repo locally
- using `git merge`
- using `git push` to update a remote repo
- manually closing pull requests by merging/pushing

**NOTE:** it is *highly* recommended that you watch this week's video on git remotes before you start this lab. We're going to use a number of features of git that are important to understand going forward, so please ask questions if you get stuck.

## New Feature: Support using a TOML "dotfile" config file

### Description

Users want to be able to specify all of their options to your tool in a [TOML](https://toml.io/en/) formatted configuration file that they store in the the repo, instead of having to pass them all as command line arguments every time.  For example, consider the following config file, `.your-toolname-config.toml`:

```toml
# NOTE: not every option may be implemented, but this is an example of how various config options might look
output = "output.txt"
include = "*.js"
exclude = "*test*"
max_file_size = 1024
format = "json"
# etc...
```

Then, when the user runs your tool, it will search for a config file in current dir and use those values.  Or, if the user specifies values via args, those will override the default ones in the config.

NOTE: there are [many open source TOML implementations](https://github.com/toml-lang/toml/wiki#implementations) you can use to parse the config file.  Don't write the parser yourself, pick a well maintained library instead.

### Requirements

1. The tool should look in the current dir for a "dotfile" TOML config (i.e., a file that starts with `.` and contains default options in TOML format)
1. If the file is missing, ignore this
1. If the file is present but can't be parsed as TOML, exit with an appropriate error message.
1. If the file exists and no command line args override any values, the values in the config file should be used
1. The program should ignore any options in the config file it doesn't recognize (i.e., make it easy to add things later).

## Step 1. Pick a Repo to Work in and File an Issue

You are asked to add this new config file feature to another student's repo.  Pick a **new repo** from the [0.1 Submissions list](https://github.com/humphd/topics-in-open-source-2025/wiki/release-0.1#submission), ideally one that you have **NOT** worked on before. You may **NOT** add it to your own repo. Only one student can add the feature per repo.  You don't need to work as partners on each other's repos, but you can if you like.

Before you begin, check to see if an Issue is already filed for this feature.  If it is, move on to another repo. If not, file a new Issue, letting the owner know what you intend to do, and start talking to them about how you should do it via Teams or in comments in the Issue on GitHub.

NOTE: if you notice two people filing the same issue in your repo, make sure you close the second one as a duplicate of the first.

## Step 2. Create and Work on a Topic Branch

Fork and clone your partner's repo to begin your work.

Create a new topic branch for this work.  If you filed Issue 6, consider naming your branch `issue-6`.  You could also name it `config-file`, the naming is up to you.

Do all of your work on this branch, committing every significant change as you go.

You should also `git push` your branch to your fork on a regular basis.  To do so (substitute your branch name for issue-6):

```sh
$ git push origin issue-6
``` 

The `origin` remote is the repo from which you cloned, and is automatically created when you clone a repo.

You can find your work on GitHub using the appropriate URL for your branch, for example:

https://github.com/{your-username}/{your-fork-repo-name}/tree/{your-branch-name}

## Step 3. Collaborate with the Repo Owner

Create a [Draft Pull Request](https://github.blog/2019-02-14-introducing-draft-pull-requests/) at the start of the week and continually add more commits to it as you do your work over the week.  A Draft PR is a work-in-progress, and you can keep updating it until it's ready for review, at which point you can [change its status to "Ready for review"](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review).

Throughout the week, as you work on the config file feature, keep in regular contact with the owner of the repo. Don't wait until things are finished to get in touch. You are likely going to run into problems, have questions, or need advice on how they want something handled.  Work in the open and force yourself to communicate and help one another.

## Step 4. Complete the Feature

When you have completed the feature, `commit` and `push` all the changes on your branch to your fork:

```sh
$ git checkout issue-6
$ git push origin issue-6
```

Let the other student know that you're done in the GitHub Issue. [Mark your Draft PR to "Ready for review"](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review), and ask the owner of the repo to review and test your code.

## Step 5. Reviewing and Testing via Remotes

When you are reviewing and testing a PR, you often need to both read the code and also test the functionality locally.  We know how to clone a repo, but how do we work with a different repo that we didn't clone? The answer is to add a git remote.

If your repo is being worked on by another student, get the **name of their fork** and **the name of the branch** they are working on.  Next, add them as a remote to your local repo:

```sh
$ git remote add <name-of-student> <https://git-url-of-other-studnet-fork.git>
```

The `https://...git` URL is the same one you'd use to clone this repo (i.e., it is **NOT** the web URL you use in a browser, notice the `.git` extension). You can name the remote anything you like.  Just remember what you called it.  You can use `git remote` to list your remotes later, if you forget.

Next, `git fetch` their work into your local repo:

```sh
$ git fetch <name-of-student>
```

Using `git fetch` will download all the commits and branches in the remote repo to your local repo, but **NOT** merge anything (i.e., it's safe to do on any current branch).  Everything they have in their repo is now copied to your git repo.

Next set up a [tracking branch](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches) in your local repo, so you can track the work on their branch (substitute the name of the student and branch):

```sh
$ git checkout -b <branch-name> <name-of-student>/<branch-name>
```

This will create a branch in your repo that points to the same commit as the other student's repo and branch.

Use this branch to review and test their work.  If you notice any issues, or something doesn't work, make comments in the pull request.  Ask the author to fix their work.

NOTE: if you ever need to update your local tracking branch to see new changes that the other student has pushed to their fork, you can do that with `git pull` (assuming tracking branch is called `issue-6`):

```sh
$ git checkout issue-6
$ git pull <name-of-student> issue-6
```

If you have any trouble working with git during this process, make sure you ask for help in Teams.  It is important that you understand how these commands work, so don't skip anything, and don't give up if you're confused!

## Step 6. Merge the Feature When Ready

For the owner of the original repo: once you are satisfied that the feature is complete, and the pull request is done, try merging it manually and pushing to your repo:

```sh
$ git fetch <name-of-student>
$ git checkout main
$ git merge <student-name>/issue-6
$ git push origin main
```

Merging the work and pushing to the main branch should automatically close the pull request.

## Step 7. Write a Blog Post

Write a blog post about the process of working on this new feature using remotes.  First, how did the code itself go?  Did you run into any problems?  How did you tackle the work?  Second, how did it go using git?  Did you find any of it difficult?  How did you get around this?  What would you do differently next time?  What did you learn from the experience?

## Submission

When you have completed all the requirements above, please add your details to the table below.
| Name          | Blog Post (URL)         | Issue URL     | PR URL | Merge Commit URL on upstream default branch |
|---------------|-------------------------|---------------|--------|-----------------------|
| Hok Kan Cheung          | [Blog Post](https://dev.to/denisc96/adding-new-feature-and-using-git-remote-to-manage-pull-request-to-repo-5di)         | [Issue I posted to Jongwan93](https://github.com/Jongwan93/Repo_Code_packager/issues/9) / [Issue in my Repo](https://github.com/DenisC96/Repo-Context-Packager/issues/15)     | [PR I made to Jongwan93](https://github.com/Jongwan93/Repo_Code_packager/pull/10) / [PR in my Repo](https://github.com/DenisC96/Repo-Context-Packager/pull/16) | [Merge Commit by Jongwan93](https://github.com/Jongwan93/Repo_Code_packager/commit/c1f6ec99f1808ba4c1924a06f40ae446efecc591) / [Merge Commit in my Repo](https://github.com/DenisC96/Repo-Context-Packager/commit/ad104df2608fc8cc7e375ce8921513b084cdc3e4) | 
| Wen-Hao Yang | [Blog Post](https://dev.to/whyang9701/github-draft-pull-request-is-interesting-216d)         | [Issue I posted](https://github.com/slyang08/repo-snapshot/issues/10) / [Issue in my Repo](https://github.com/whyang9701/repopal/issues/11)     | [PR I made](https://github.com/slyang08/repo-snapshot/pull/11) / [PR in my Repo](https://github.com/whyang9701/repopal/pull/12) | [Merge Commit by slyang08](https://github.com/slyang08/repo-snapshot/commit/a7e7d2d2f7c6dcaad5d9aade93df1681ddee6345) / [Merge Commit in my Repo](https://github.com/whyang9701/repopal/commit/4c4aee099f94dd69460b150306208f9750aa146f) | 
| Steven Hur | [Blog Post](https://dev.to/jongwan93/tackling-config-files-and-git-remotes-tomli--1jf1)         | [Issue I posted](https://github.com/DenisC96/Repo-Context-Packager/issues/15) / [Issue in my Repo](https://github.com/Jongwan93/Repo_Code_packager/issues/9)     | [PR I made](https://github.com/DenisC96/Repo-Context-Packager/pull/16) / [PR in my Repo](https://github.com/Jongwan93/Repo_Code_packager/pull/10) | [Merge Commit by DenisC96](https://github.com/DenisC96/Repo-Context-Packager/commit/ad104df2608fc8cc7e375ce8921513b084cdc3e4) / [Merge Commit in my Repo](https://github.com/Jongwan93/Repo_Code_packager/commit/c1f6ec99f1808ba4c1924a06f40ae446efecc591) | 
| Oleksandra Kordonets | [Blog Post](https://dev.to/oleksandrakordonets/adding-toml-config-support-to-a-cli-tool-556) | [Issue I posted](https://github.com/hsachdeva9/share-my-repo/issues/8) | [PR I made](https://github.com/hsachdeva9/share-my-repo/pull/9) | [Merge Commit by hsachdeva9](https://github.com/hsachdeva9/share-my-repo/commit/b39a2601ea42dbd84178c6d20f24a4d579ff67b3) |
| Hitesh Sachdeva | [Blog Post](https://dev.to/hsachdeva9/my-experience-adding-toml-config-and-using-git-remotes-1gj8)     | [Issue I posted](https://github.com/kphero/repository-context-packager/issues/10) / [Issue in my Repo](https://github.com/hsachdeva9/share-my-repo/issues/8)     | [PR I made](https://github.com/kphero/repository-context-packager/pull/12) / [PR in my Repo](https://github.com/hsachdeva9/share-my-repo/pull/9) | [Merge Commit by kphero](https://github.com/kphero/repository-context-packager/pull/12/commits/73e1b582e0f642347c79ba3cf4491ab1fd06e999) / [Merge Commit in my Repo](https://github.com/hsachdeva9/share-my-repo/commit/b39a2601ea42dbd84178c6d20f24a4d579ff67b3) |
| Dharam Ghevariya | [Blog post](https://dev.to/dharam_ghevariya_0d946c37/adding-toml-config-file-support-to-an-open-source-cli-project-2c9c) | [Issue I posted](https://github.com/CynthiaFotso/Repository-Context-Packager/issues/15) / [Issue in my Repo](https://github.com/dharamghevariya/repo-contextr/issues/15) | [PR I made](https://github.com/CynthiaFotso/Repository-Context-Packager/pull/16) / [PR in my Repo](https://github.com/dharamghevariya/repo-contextr/pull/16) | [Merge Commit by CynthiaFotso]() / [Merge Commit in my Repo](https://github.com/dharamghevariya/repo-contextr/commit/4f5586a7378273f7732d618062845cb0ef1c4a82) |
| Aubrey Du| [Blog Post](https://dev.to/aubreyddd/contributing-to-another-project-with-new-feature-implemented-42b0)| [Issue](https://github.com/whyang9701/repopal/issues/11)| [PR](https://github.com/whyang9701/repopal/pull/12) | [Merge Commit](https://github.com/whyang9701/repopal/commit/4c4aee099f94dd69460b150306208f9750aa146f) |
| Kyle Homen | [Blog Post](https://dev.to/kphero/osd600-lab-4-5f7d)| [Issue I posted](https://github.com/ElshadHu/RepositoryContextPackager/issues/11) / [Issue in my Repo](https://github.com/kphero/repository-context-packager/issues/10) | [PR I made](https://github.com/ElshadHu/RepositoryContextPackager/pull/12) / [PR in my Repo](https://github.com/kphero/repository-context-packager/pull/12) | [Merge Commit by ElshadHu](https://github.com/ElshadHu/RepositoryContextPackager/commit/00200bf42390c556cccba0c025f69ed1518a580a) / [Merge Commit in my Repo](https://github.com/kphero/repository-context-packager/pull/12/commits/73e1b582e0f642347c79ba3cf4491ab1fd06e999) |
| Baihua Chen | [Blog Post](https://www.parkerchenca.com/en/article/280f0ccf-d7f8-80de-be56-cc0613e65877)| [Issue I posted](https://github.com/dharamghevariya/repo-contextr/issues/15) / [Issue in my Repo](https://github.com/BHChen24/repo2context/issues/26) | [PR I made](https://github.com/dharamghevariya/repo-contextr/pull/16) / [PR in my Repo](https://github.com/BHChen24/repo2context/pull/27) | [Merge Commit by dharamghevariya](https://github.com/dharamghevariya/repo-contextr/commit/0d40584978ddbedcdcbf4af6cf32de1b2af44958) / [Merge Commit in my Repo](https://github.com/BHChen24/repo2context/commit/9556fe50973d0fce6d1b30b33fe94cbe72174e67) |
| Cynthia Fotso | [Blog Post](https://dev.to/cynthia_f/adding-a-new-toml-feature-using-git-remotes-and-merges-on-a-repository-2mjn) | [Issue I posted](https://github.com/BHChen24/repo2context/issues/26) / [Issue in my Repo](https://github.com/CynthiaFotso/Repository-Context-Packager/issues/15) |  [PR I made](https://github.com/BHChen24/repo2context/pull/27) / [PR in my Repo](https://github.com/CynthiaFotso/Repository-Context-Packager/pull/16) | [Merge Commit by BHChen24](https://github.com/BHChen24/repo2context/commit/9556fe50973d0fce6d1b30b33fe94cbe72174e67) / [Merge Commit in my Repo](https://github.com/CynthiaFotso/Repository-Context-Packager/pull/16/files)
| Karthika Krishnan | [Blog Post](https://dev.to/kkrishnan10/adding-toml-config-support-and-reviewing-prs-1jjp) | [Issue I posted](https://github.com/Abhinavintech/Repo-Contextor/issues/6) / [Issue in my Repo](https://github.com/kkrishnan10/ContextWeaver/issues/5) | [PR I made](https://github.com/Abhinavintech/Repo-Contextor/pull/7) / [PR in my Repo](https://github.com/kkrishnan10/ContextWeaver/pull/6) | [Merge Commit by Abhinavintech](https://github.com/Abhinavintech/Repo-Contextor/commit/682153b169db66d3a72e9cabdd1f3448a3b2986d)/ [Merge Commit in my Repo](https://github.com/kkrishnan10/ContextWeaver/commit/cba1d99e0799503658b931b38785c1a9ee46e8c4)
| Sheng-Lin Yang | [Blog Post](https://dev.to/slyang08/osdlab4-draft-pull-request-new-feature-with-toml-17en) | [Issue I posted](https://github.com/AubreyDDD/Repository-Context-Packager/issues/9) / [Issue in my Repo](https://github.com/slyang08/repo-snapshot/issues/10) | [PR I made](https://github.com/AubreyDDD/Repository-Context-Packager/pull/10) / [PR in my Repo](https://github.com/slyang08/repo-snapshot/pull/11) | [Merge Commit in by whyang9701](https://github.com/slyang08/repo-snapshot/commit/a7e7d2d2f7c6dcaad5d9aade93df1681ddee6345) / [Merge Commit in my Repo](https://github.com/AubreyDDD/Repository-Context-Packager/commit/96a45a9582825677d5b7479ce4a2ca218158e839) |
David Rivera | TBD | [Issue I posted](https://github.com/issues/recent?issue=kkrishnan10%7CContextWeaver%7C5) | [PR I made](https://github.com/kkrishnan10/ContextWeaver/pull/6) | [Merge Commit in by kkrishnan10](https://github.com/kkrishnan10/ContextWeaver/commit/cba1d99e0799503658b931b38785c1a9ee46e8c4) |
| Elshad Humbatli | [Blog Post](https://dev.to/elsad_humbetli_0971c995ce/git-adventures-toml-config-24il) | [Issue I posted](https://github.com/Abdulgafar4/repo-context-packager/issues/15) / [Issue in my Repo](https://github.com/ElshadHu/RepositoryContextPackager/issues/11) | [PR I made](https://github.com/Abdulgafar4/repo-context-packager/pull/16) / [PR in my Repo](https://github.com/ElshadHu/RepositoryContextPackager/pull/12) | [Merge Commit by Abdulgafar4](https://github.com/Abdulgafar4/repo-context-packager/commit/077ddb060bb70b8d4b23aef2afbc7d8e080e5782) / [Merge Commit in my Repo](https://github.com/ElshadHu/repo-context-packager/commit/4671c184755804c4793ffc0b195fe7dec1e5d3f5)
Abhinav | [Blog]() | [Issue in my repo](https://github.com/Abhinavintech/Repo-Contextor/issues/6) | | [Merge commit by karthikakris](https://github.com/Abhinavintech/Repo-Contextor/commit/682153b169db66d3a72e9cabdd1f3448a3b2986d) 
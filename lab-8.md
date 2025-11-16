# Lab 8

## Due Date

Friday November 14 by Midnight. 

## Overview

This week we are focused on managing project complexity through the use of Continuous Integration (CI) Pipelines, Test Automation, and reproducible environments. We will build on the work you did writing tests in Lab 7, and use automated ways to run our tests, and systems to continually guarantee that these tests are run before we merge or ship new versions.

This lab will help you learn to work with [GitHub Actions Workflows](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions), and also learn about test coverage.

**NOTE: if you have already set up CI in your repo, you can do steps 4, 5, and 6 instead**

## Step 2: Add Continuous Integration

### What is CI?

Our test framework has been integrated and we've written a number of tests, but so far they only run if you remember to run them.  Developers are human and make mistakes.  It's easy to forget to run the tests before pushing new code or merging a pull request.  What if that new code breaks our tests?

A central idea of testing on a large project is that no developer is ever allowed to **break the main branch**.  If someone's changes would break the tests, we can't merge them; if we do, we'll introduce a bug that will derail the work of other developers on the project until it gets fixed, and also affect users.

To help us keep the default branch working at all times, we need to add Continuous Integration (aka CI) to our project.  CI is a method whereby we build and run our tests (i.e., integrate everything in our project) automatically whenever anything is pushed to the repo, or a new pull request is made.  With CI we do this *continually* and ideally on every change.  This lets us monitor the effect of a given change and assess its quality.  

For CI to work, we need dedicated machines to be available to checkout our code, build it, and run our tests.  We could set up our own machines and have them listen for various events on GitHub in order to trigger a build; or we can use any number of existing CI cloud providers who will do this for us.  Many of these are free for open source developers.

### GitHub Actions

GitHub provides its own CI service called [GitHub Actions](https://github.com/features/actions).  Actions allow us to automate workflows in response to events in a GitHub repo (e.g., merging to main, creating a pull request, etc).

We can [add a GitHub Action via the GitHub UI for our repo](https://docs.github.com/en/free-pro-team@latest/actions/guides/setting-up-continuous-integration-using-workflow-templates).  Doing so will create a new file [YAML file](https://learnxinyminutes.com/docs/yaml/) with information about when to trigger the action, and which steps to perform.

You can read more about how to create a CI workflow for your language using these GitHub guides:

* [Building and testing Node.js](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-nodejs#running-on-a-different-operating-system)
* [Building and testing Python](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-python)
* [Building and testing Go](https://docs.github.com/en/actions/tutorials/build-and-test-code/go)
* [Building and testing Rust](https://docs.github.com/en/actions/tutorials/build-and-test-code/rust)

There are also [starter workflow files for many other languages](https://github.com/actions/starter-workflows/tree/main/ci), including [dotnet core](https://github.com/actions/starter-workflows/blob/main/ci/dotnet-core.yml), [C/C++](https://github.com/actions/starter-workflows/blob/main/ci/c-cpp.yml), [Rust](https://github.com/actions/starter-workflows/blob/main/ci/rust.yml), [Go](https://github.com/actions/starter-workflows/blob/main/ci/go.yml), etc.

### Create a GitHub Actions Workflow

In your repo, create a GitHub Actions Workflow that runs your tests.  It should be triggered `on` any `push` to your default branch (e.g., `main`), and for any `pull_request` to your default branch.  You can add, edit, and commit the file directly in GitHub.  When you do, it should trigger a build that you can inspect in the Actions tab of your repo.

NOTE: if you commit the `.yml` workflow file via the GitHub web page, make sure you `git pull origin master` to your local repo so that you also get this change on your local machine's repo!

## Step 3. Create a Pull Request to Test your CI

To make sure that our CI workflow is correct, we'll try creating a pull request against our own repo.

Pick a third area of your code that needs some tests, for example another function.  Create a new branch for this work (e.g., `add-more-tests`) and write your new tests.  Use your coverage tool to help you know when you've done enough work.

When all of your tests are passing, commit your new test cases to the `add-more-tests` branch, and push this branch to your `origin` (don't merge it to master):

```sh
$ git push origin add-more-tests
```

When this completes, git will let you create a new Pull Request (or you can do it manually via the GitHub UI).  Create a pull request from your `add-more-tests` branch to your `main` branch.

NOTE: this might seem odd to you--why would I ever make a pull request to my own repo?  As strange as this sounds, it's often done in projects where a community of developers is working, and one of the people owns the repo.  This allows the owner to also have their code reviewed and go through CI.

In GitHub, make sure your pull request has [triggered your CI workflow](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow), and you have a report of whether it is running, passed, or failed.  If you don't see this in the pull request, something is wrong in Step 2, and you should go back to investigate.

If you do see your CI workflow being run, congratulations!  Try making another commit that breaks the tests (e.g., make a new commit on your branch that breaks the logic in your function, so the tests will fail).  Push this broken commit to GitHub and watch your CI build to make sure it fails as you expect.  Go and inspect the workflow's logs to see the error message that your tests produced.  Does it make sense to you?

Once you can confirm that a failed test will break your CI workflow, and know how to inspect the logs, make another change to fix the failing test and push it.  Confirm that this change fixes the CI and everything is green.

Once you have successfully passed, failed, and passed CI again, go ahead and merge your pull request to master.

## Step 4. Add Tests to Another Project

Now that you've done all the hard work of setting up automated tests, code coverage, and CI, you might as well include more more tests!

For this step, find a partner in the class and send each other a pull request that adds one more test case to their project.  If you're feeling brave, pick a partner that uses a different language/framework than you.  It's great to get experience writing tests in different environments.

Work with your partner to figure out which function or file you should add tests for and learn how to use their testing tools.  If anything is unclear to you, file issues to have the owner improve their repo's documentation.

Do all of your work in a separate branch and send a pull request when you are finished and the tests run locally.  Make sure that GitHub's CI runs the pull request's new tests and passes before this gets merged.  If anything fails or needs fixing, do that in the pull request by adding more commits.

## Step 5. (Optional) Integrate your Linter to the CI Workflow

In the same way that we added automated testing to our CI workflow, you can also add a command line script to run your linter and other static analysis tools.  You might do this by overloading your `test` script to call both the linter and your test runner one after the other; or you might add a dedicated script just for the linter.

Many projects run linters before the automated tests, and a successful CI build will mean passing all lint and test conditions.  This is done to help developers remember to run the linting steps, and avoid merging silly typos and bugs that could be easily caught at development time.  It also reduces the amount that a reviewer has to do, since they know that linting and test cases are being checked by the CI machines.

## Step 6. (Optional) Development Containers

While you're creating a reproducible testing environment, why not also create a reproducible development environment!  GitHub and other providers support running [Dev Containers](https://code.visualstudio.com/docs/devcontainers/create-dev-container) within [GitHub Codespaces](https://docs.github.com/en/codespaces).  A Dev Container is a pre-configured development environment you can run inside a Docker container, either locally, or remotely in a cloud instance (e.g., on GitHub Codespaces). By setting up a dev container for your project, you make it as simple as clicking one button for a new developer to start working on the code.

Follow the instructions to [create a dev container](https://code.visualstudio.com/docs/devcontainers/create-dev-container) for your repo and try running it in VSCode locally, then add [Codespaces](https://docs.github.com/en/codespaces/managing-codespaces-for-your-organization/enabling-or-disabling-github-codespaces-for-your-organization) to your repo.

See if you can get a friend to make a change to your project using only GitHub Codespaces and your dev container.

## Step 7: Write a Blog Post

When you have completed all of the required steps above, please write a detailed blog post.  In your post, discuss the following:

- How did you set up your GitHub Actions CI Workflow?  What did the YAML for this workflow look like?
- How did your partner's repo and testing setup differ from yours?  What was it like writing tests for a project you didn't create?
- What do you think of CI now that you've set it up for yourself?
- If you did the optional challenges, talk about how that went and what you learned.

When you have completed all the requirements above, please add your details to the table below.

| Name | Blog Post (URL)| Your Repo's Successful GitHub Actions Run (URL)| Testing PR to Another Repo |
|------|----------------|------------------------------------------------|----------------------------|
| Aubrey Du | [Blog](https://dev.to/aubreyddd/setting-up-ci-workflow-a-journey-of-testing-and-automation-dlo)| [Github Action](https://github.com/AubreyDDD/Repository-Context-Packager/actions/runs/19305368603)| [PR](https://github.com/slyang08/repo-snapshot/pull/17)|
| Hok Kan Cheung | [Blog](https://dev.to/denisc96/setting-up-github-actions-ci-workflow-for-my-open-source-project-2g4a) | [Github Action](https://github.com/DenisC96/Repo-Context-Packager/actions/runs/19322459199) | [PR](https://github.com/Jongwan93/Repo_Code_packager/pull/19) |
| Steven Hur | [Blog](https://dev.to/jongwan93/setting-up-cicd-with-github-actions-1ap9) | [Github Action](https://github.com/Jongwan93/Repo_Code_packager/actions/runs/19318896735) | [PR](https://github.com/DenisC96/Repo-Context-Packager/pull/23) |
| Baihua Chen | [Blog](https://www.parkerchenca.com/en/article/2aaf0ccf-d7f8-80e0-9dbd-fb5f1348e8de) | [Github Action](https://github.com/BHChen24/repo2context/actions/runs/19313227973) | [PR](https://github.com/hsachdeva9/share-my-repo/pull/15) |
| Cynthia Fotso | [Blog](https://dev.to/cynthia_f/setting-up-continuous-integration-workflow-and-running-tests-in-another-repository-4d74) | [GitHub Action](https://github.com/CynthiaFotso/Repository-Context-Packager/actions/runs/19359923323) | [PR](https://github.com/BHChen24/repo2context/pull/37)
| Hitesh Sachdeva | [Blog](https://dev.to/hsachdeva9/setting-up-ci-automated-testing-and-linting-for-my-share-my-repo-project-2caj) | [GitHub Action](https://github.com/hsachdeva9/share-my-repo/actions/runs/19355792388) | [PR](https://github.com/OleksandraKordonets/Repository-Context-Packager/pull/18)
| Dharam Ghevariya | [Blog](https://dev.to/dharam_ghevariya_0d946c37/my-experience-creating-ci-workflows-and-contributing-tests-to-an-existing-project-3hpc) | [GitHub Actions](https://github.com/dharamghevariya/repo-contextr/actions/runs/19350702949) | [PR](https://github.com/Abhinavintech/Repo-Contextor/pull/11) |
| Oleksandra Kordonets | [Blog](https://dev.to/oleksandrakordonets/setting-up-ci-and-writing-tests-for-another-project-3a6) | [GitHub Actions](https://github.com/OleksandraKordonets/Repository-Context-Packager/actions/runs/19376332096) | [PR](https://github.com/kphero/repository-context-packager/pull/18) |
| Karthika Krishnan | [Blog](https://dev.to/kkrishnan10/lab-8-osd-600-43k2) | [GitHub Actions](https://github.com/kkrishnan10/ContextWeaver/actions/runs/19378028268) | [PR](https://github.com/RiverDave/rust-cli-tool/pull/47) |
| Sheng-Lin Yang | [Blog](https://dev.to/slyang08/setting-up-ci-and-automated-testing-cf0) | [GitHub Actions](https://github.com/slyang08/repo-snapshot/actions/runs/19377067650) | [PR](https://github.com/whyang9701/repopal/pull/19) |
| Elshad Humbatli | [Blog](https://dev.to/elsad_humbetli_0971c995ce/my-battle-with-cicd-cmake-windows-and-cross-platform-pain-51nk) | [GitHub Action](https://github.com/ElshadHu/RepositoryContextPackager/actions/runs/19379772403/job/55455808351) | [PR](https://github.com/Abdulgafar4/repo-context-packager/pull/19) |
| Abhinav | [Blog](https://dev.to/abhinavintech/building-robust-cicd-pipeline-3kkg) | [Github Actions](https://github.com/dharamghevariya/repo-contextr/actions/runs/19382095402) | [PR](https://github.com/dharamghevariya/repo-contextr/pull/21) |
| Kyle Homen | [Blog](https://dev.to/kphero/osd600-lab-8-3315) | [GitHub Actions](https://github.com/kphero/repository-context-packager/actions/runs/19376442554) | [PR](https://github.com/hsachdeva9/share-my-repo/pull/17) |
| Abdulgafar Tajudeen | [Blog](https://dev.to/tajudeen_abdulgafar_e0363/building-confidence-ci-local-tests-1fn4) | [GitHub Actions](https://github.com/Abdulgafar4/repo-context-packager/actions) | [PR](https://github.com/ElshadHu/RepositoryContextPackager/pull/17) |
| Wen-Hao Yang | [Blog](https://dev.to/whyang9701/meet-github-actions-1kop) | [GitHub Actions](https://github.com/whyang9701/repopal/actions/runs/19374029365) | [PR](https://github.com/AubreyDDD/Repository-Context-Packager/pull/15) |
| David Rivera | [Blog](https://dev.to/david_rivera_8d845b35931e/lab-8-ci-pipelines-60i) | [GitHub Actions](https://github.com/RiverDave/rust-cli-tool/actions/runs/19392511083/job/55487999278) | [PR](https://github.com/BHChen24/repo2context/pull/38) |



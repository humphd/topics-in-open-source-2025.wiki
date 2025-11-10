# Release 0.2

## Due Date

Friday October 31 by Midnight, with **weekly** blog posts and updates to the wiki below throughout October

## Overview

This second release is meant to get you contributing to real open source projects, furthering your git, GitHub, and open source experience.

For the month of October, we will be participating in [Hacktoberfest](https://hacktoberfest.com/), a yearly event to encourage new people to get involved in the open source community.

I have created a [video to discuss Hacktoberfest and this release in more detail](https://www.youtube.com/watch?v=HvRUFzIT2jY), which you are encouraged to watch before you begin.

You can also read my [blog](https://blog.humphd.org/observations-on-hacktoberfest-2018/) [posts](https://blog.humphd.org/hacktoberfest-2019/) about Seneca open source students doing Hacktoberfest in the past

## Learning Goals

The goal of this second release is to help you gain experience and confidence in contributing to open source projects through direct involvement in a number of real projects.  As a result, you will learn more about what it's like to work within the open source development community.  Finally, you will participate in a global event, and get a chance to network in the industry.

This release will also help you to continue to develop your blogging skills, and practice software planning, estimating, and scheduling, as you work to complete your pull requests each week.

## Hacktoberfest

Start by registering with your GitHub info on the [Hacktoberfest web page](https://hacktoberfest.com/).  You might also want to join the official [Hacktoberfest Discord server](https://discord.com/invite/digitalocean), in order to get help or find interesting projects.

> [!NOTE]
> This year, Hacktoberfest has increased the number of required PRs to 6 from 4. For the course requirements, I will continue to expect you to do 4 quality PRs only, and if you choose to complete all 6 in order to qualify for the Hacktoberfest rewards, that will be something you do personally.

You are then asked to **complete 4 pull requests** during October, doing roughly **1 pull request per week**.  All 4 PRs must be completed by Oct 31, and you are asked to work on **3 separate repos/projects** (i.e., you can't do all 4 PRs in one project).  You will also be required to **blog each week about your progress** (see below).  The complete list of rules for Hacktoberfest are [here](https://hacktoberfest.com/participation).

You are expected to make **steady progress** through your 4 pull requests.  That is, each one should build on the previous one in some way.  You can't, for example, fix 4 spelling mistakes--but you could fix one for your first PR.  Rather, use each pull request as an opportunity to try something new, and to push yourself a little bit further.  Your 4th PR should be more complex and larger than your third, etc.

You shouldn't take on huge issues in projects you don't understand and overwhelm yourself.  But you should challenge yourself to work just a bit outside your current skill and comfort zones.  The goal is to progress in your experience, competence, and confidence.

NOTE: many people "cheat" at Hacktoberfest by creating repositories that are simply lists of words, movie titles, algorithms, etc and aren't really open source projects.  Please refrain from contributing to these repos.  Make sure you are picking issues from existing, real open source projects.  If you're not sure, ask your professor.

### Picking Open Source Projects

You can work on any GitHub hosted open source project, but be aware of the following:

1. You may not work on a student project, or a project for another class (e.g., I will not count PRs to repos from 0.1)
1. Look for repos with the [Hacktoberfest topic](https://github.com/topics/hacktoberfest) and/or [Issues with the Hacktoberfest label](https://github.com/search?q=label%3Ahacktoberfest&state=open&type=Issues). If you want to work on a repo/issue that doesn't have the "Hacktoberfest" topic or label, ask the maintainers of the project if they can add it for your PR when merging.
1. Look at the open source projects that previous Seneca students worked on during Hacktoberfest in [2018](https://github.com/humphd/hacktoberfest-at-seneca-2018/wiki/Student-Submissions), [2019](https://wiki.cdot.senecacollege.ca/wiki/OSD_%26_DPS909_Fall_2019_-_Release_0.2#Submission), [2020](https://github.com/Seneca-CDOT/topics-in-open-source-2020/wiki/release-0.2#submission), [2021](https://github.com/Seneca-CDOT/topics-in-open-source-2021/wiki/release-0.2#submission), [2022](https://github.com/Seneca-CDOT/topics-in-open-source-2022/wiki/release-0.2#submission).
1. You should avoid "Hacktoberfest" specific repos, which are created simply to allow people to create silly PRs (i.e., "add your name to this list!").  Pick real open source projects.
1. You should avoid projects that are abandoned or no longer actively maintained.  Pick active projects, where you can get your work merged.
1. You need to work on 3 different GitHub repos during the month.
 
If you are unsure whether a repo or project is acceptable, ask your professor.

### Finding Issues to Work on

When you're new to open source, finding good issues takes time (often a lot of time), so be patient and leave yourself plenty of time.  Also be aware that there will be tens-of-thousands of other people contributing to Hacktoberfest, and competing with you for issues.

Here are some links to queries and tools for finding potential issues to work on:

* [Awesome For Beginners](https://github.com/MunGell/awesome-for-beginners) - a list of open source projects in various languages that are known to be welcoming to new developers
* [Issues labelled 'Hacktoberfest'](https://github.com/search?l=&o=desc&q=label%3Ahacktoberfest+state%3Aopen&s=updated&type=Issues) - be aware that there will likely be a lot of competition for these
* [Issues labelled 'good first issue'](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+sort%3Acomments-asc+is%3Apublic+label%3A%22good+first+issue%22) - sorted by least commented.  Try different ways of sorting them, for example [by newest](https://github.com/issues?page=2&q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22+sort%3Acreated-desc)
* [Up For Grabs](https://up-for-grabs.net/#/) - curated list of projects with beginner-friendly issues
* [Finding Open Source Projects on GitHub](https://help.github.com/en/articles/finding-open-source-projects-on-github) - an article on different ways to search for projects on GitHub

Some other tips when searching for issues on GitHub:

* You can specify the `user` field, if you want to limit your search to an organization or company, for example [user:microsoft](https://github.com/search?q=is%3Aopen+is%3Aissue+user%3AMicrosoft+label%3A"good+first+issue"&type=Issues) would show only issues belonging to Microsoft repos.
* You can limit to a particular programming language using the `language` field, `language:python`.

### Fixing Your Issues

I have created two videos to walk you through the process of contributing to open source projects on GitHub:
- [Adding a feature to a small project](https://www.youtube.com/watch?v=s28g7yfU-vo)
- [Fixing a bug in a large project](https://www.youtube.com/watch?v=mNuHA7vH6Wc)

When you find an issue that you want to work on, you are encouraged to **leave a comment** telling the project maintainers.  This will help signal to other developers that you are working on it, and (hopefully) not submit a fix.  Some people don't follow this rule, and submit fixes anyway.  If this happens to you, talk to your professor.

Submit a pull request for your fix, following all guidelines for the project (see their `README.md` and `CONTRIBUTING.md` docs).  Make sure your pull request is high quality, doesn't touch lines/files that aren't related to your fix, and has proper indenting and code formatting.  Pay attention to small things.

**You are expected to make any fixes that your reviewers request** in subsequent commits.  Be professional in your communication and the code you submit.  Submitting a pull request, but then abandoning it when you get feedback, is not acceptable.

### Getting Help

At every stage of your work, make sure you ask for help, and get feedback from others in the community by asking questions.  Don't struggle on your own and get stuck, or miss the due date.

Please use Slack to help with communication.  If you can't get a maintainer for a repository to respond to your Issues, or give feedback on reviews, you should try and reach out on Slack.  If that doesn't work, consider switching to contribute to another repository.

### Weekly Blogging

Each week during October you will be asked to **blog** about your progress.  These blogs will help you stay on track, and spread your work out during the month.  **You cannot possibly do this assignment the week or night before it is due, so manage your time well.**

Your blog posts should include things like:

* Which issue did your work on? Always include links to URLs so readers can find them.
* What was the issue about?
* What did you need to do to prepare the fix?  Was there much setup?
* What did you need to learn in order to make the fix?
* Explain the code for your fix.  How does it work?
* If possible, include some kind of demo of the code before/after the fix (not all issues will lend themselves to this, but if you can, consider using screenshots, etc).
* What research did you do?  Were there aspects of the issue that you found difficult?
* Did you have any interesting interactions with the project maintainers?
* What did you find difficult?  How did you overcome this?
* Link to your Pull Request

## Requirements

You will be graded on the following.  Please make sure you have addressed everything that makes sense below:

* Four (4) approved Pull Requests completed on time (i.e., not all in the final week) and including at least 3 different project repos.
* Clear progression in your work (i.e., you did more than fix 4 spelling mistakes).  Talk about this in your final blog post.
* Professional and respectful interactions in your issue with maintainers, good communication in issues and pull requests.
* Pull Requests should reference the Issue Number in its description (e.g., "Fixes #7: Add feature to do ..."), and include sufficient information about changes you made
* All work is done on a new branch (e.g., if you are fixing Issue 123, use `issue-123` as your branch name)
* Proper code to fix your Issues
* Code follows style of the original repository author(s)
* All review comments have been addressed, and subsequent commits have been added to correct any problems.  Ideally your Pull Request is merged.
* Weekly Blog Posts
    * Discussion of the changes you made.  What was your process?  What did you learn?  What would you do differently next time, or what worked and you would do again?
    * Link to the Issues you filed, and discuss the bug/problem/addition you wanted to address.
    * Link to the Pull Requests you created, and discuss the fix.
    * Discussion of what you did to address your review comments.
* Final recap blog post about everything you did in October, how you've progressed, and what you learned.

## Submission

Please add a section for yourself to this wiki page, copy/pasting the template below.  Each week you should update your data for blogs, pull requests and issues you are working on:

### Template

#### [GitHubUserName](https://github.com/GitHubUserName) - Student Name

##### Issues

- https://github.com/example/issues/1
- https://github.com/example2/issues/2
- https://github.com/example3/issues/3
- https://github.com/example4/issues/4

##### Pull Requests

- https://github.com/example/pull/1
- https://github.com/example2/pull/2
- https://github.com/example3/pull/3
- https://github.com/example4/pull/4

##### Blog Posts

- https://student.blog.com/hacktoberfest-week-one
- https://student.blog.com/hacktoberfest-week-two
- https://student.blog.com/hacktoberfest-week-three
- https://student.blog.com/hacktoberfest-week-four
- https://student.blog.com/hacktoberfest-recap

---

#### [OleksandraKordonets](https://github.com/OleksandraKordonets) - Oleksandra Kordonets

##### Issues

- https://github.com/AryanVBW/NIRMAAN/issues/3
- https://github.com/tonybaloney/vscode-pets/issues/813
- https://github.com/physicshub/physicshub.github.io/issues/14
- https://github.com/tonybaloney/vscode-pets/issues/809

##### Pull Requests

- https://github.com/AryanVBW/NIRMAAN/pull/6
- https://github.com/tonybaloney/vscode-pets/pull/815
- https://github.com/physicshub/physicshub.github.io/pull/89
- https://github.com/tonybaloney/vscode-pets/pull/832

##### Blog Posts

- https://dev.to/oleksandrakordonets/hacktoberfest-contribution-readme-creation-4l24
- https://dev.to/oleksandrakordonets/adding-a-new-feature-to-vscode-pets-project-221f
- https://dev.to/oleksandrakordonets/fixing-the-bouncingball-trail-background-bug-4p9f
- https://dev.to/oleksandrakordonets/how-i-fixed-vanishing-pets-in-vscode-pets-41ep
- https://dev.to/oleksandrakordonets/october-recap-my-first-hacktoberfest-5ci8

---

#### [RiverDave](https://github.com/RiverDave) - David Rivera

##### Issues

1. https://github.com/llvm/llvm-project/issues/160386
2. https://github.com/iree-org/iree/issues/22047
3. https://github.com/gfx-rs/wgpu/issues/7105

##### Pull Requests
**Issue 1:**
  - https://github.com/llvm/llvm-project/pull/161028
  - https://github.com/llvm/llvm-project/pull/161212


**Issue 2:**
  - https://github.com/iree-org/iree/pull/22236

**Issue 3:**
- https://github.com/gfx-rs/wgpu/pull/8432


##### Blog Posts

- https://dev.to/david_rivera_8d845b35931e/a-high-level-overview-of-address-spaces-their-place-in-clangir-5e0k
- https://student.blog.com/hacktoberfest-week-two
- https://dev.to/david_rivera_8d845b35931e/the-process-of-immersing-myself-in-a-new-oss-project-wgpu-43a
- https://student.blog.com/hacktoberfest-week-four


---

#### [ElshadHu](https://github.com/ElshadHu) - Elshad Humbatli

##### Issues

- https://github.com/physicshub/physicshub.github.io/issues/16
- https://github.com/vahidvdn/realworld-design-patterns/issues/20
- https://github.com/OpsiMate/OpsiMate/issues/410
- https://github.com/OpsiMate/OpsiMate/issues/470

##### Pull Requests

- https://github.com/physicshub/physicshub.github.io/pull/28
- https://github.com/vahidvdn/realworld-design-patterns/pull/40
- https://github.com/OpsiMate/OpsiMate/pull/417
- https://github.com/OpsiMate/OpsiMate/pull/506

##### Blog Posts

- https://dev.to/elsad_humbetli_0971c995ce/how-i-made-my-first-successful-hacktoberfest-pull-request-50a2
- https://dev.to/elsad_humbetli_0971c995ce/diving-into-design-patterns-via-hacktoberfest-1gd1
- https://dev.to/elsad_humbetli_0971c995ce/contributing-while-fixing-api-key-validation-3lm3
- https://dev.to/elsad_humbetli_0971c995ce/how-i-implemented-search-for-audit-logs-during-my-hacktoberfest-journey-121h
- https://dev.to/elsad_humbetli_0971c995ce/hacktoberfest-recap-3fnk
---

#### [BHChen24](https://github.com/BHChen24) - Baihua Chen

##### Issues

- https://github.com/TemaDeveloper/library_proj/issues/17
- https://github.com/JessieVela/cat-card-battle/issues/23
- https://github.com/OpsiMate/OpsiMate/issues/517
- https://github.com/OpsiMate/OpsiMate/issues/371

##### Pull Requests

- https://github.com/TemaDeveloper/library_proj/pull/18
- https://github.com/JessieVela/cat-card-battle/pull/24
- https://github.com/OpsiMate/OpsiMate/pull/521
- https://github.com/OpsiMate/OpsiMate/pull/537

##### Blog Posts

- https://www.parkerchenca.com/en/article/280f0ccf-d7f8-80ce-aab1-d3d8ecf1e0a3 (Week 1, Updated)
- https://www.parkerchenca.com/en/article/284f0ccf-d7f8-80c1-9236-e7025226e10b (Week 2)
- https://www.parkerchenca.com/en/article/299f0ccf-d7f8-8036-882d-e00c8b303b4d (Week 3)
- https://www.parkerchenca.com/en/article/29df0ccf-d7f8-8034-bd26-ee506df0836d (Week 4)
- https://www.parkerchenca.com/en/article/29df0ccf-d7f8-803d-8197-d8d3d7fb35b2 (Recap)

---

#### [Abdulgafar4](https://github.com/Abdulgafar4) - Abdulgafar Tajudeen

##### Issues

- https://github.com/physicshub/physicshub.github.io/issues/15
- https://github.com/physicshub/physicshub.github.io/issues/15
- https://github.com/OpsiMate/OpsiMate/issues/466
- https://github.com/TemaDeveloper/library_proj/issues/13

##### Pull Requests

- https://github.com/physicshub/physicshub.github.io/pull/46
- https://github.com/physicshub/physicshub.github.io/pull/70
- https://github.com/OpsiMate/OpsiMate/pull/482
- https://github.com/TemaDeveloper/library_proj/pull/20

##### Blog Posts

- https://dev.to/tajudeen_abdulgafar_e0363/improved-theme-system-36h6
- https://dev.to/tajudeen_abdulgafar_e0363/fixing-dark-mode-issues-7cg
- https://dev.to/tajudeen_abdulgafar_e0363/adding-url-history-to-integration-creation-92i
- https://dev.to/tajudeen_abdulgafar_e0363/building-a-frontend-only-authentication-system-knp
- https://dev.to/tajudeen_abdulgafar_e0363/my-hacktoberfest-2025-journey-55n

---

#### [Jongwan93](https://github.com/Jongwan93) - Steven Hur

##### Issues

- https://github.com/StanfordVL/BEHAVIOR-1K/issues/1845
- https://github.com/scikit-learn/scikit-learn/issues/32315
- https://github.com/dagster-io/dagster/issues/32574
- https://github.com/optuna/optuna/issues/6305

##### Pull Requests

- https://github.com/StanfordVL/BEHAVIOR-1K/pull/1882
- https://github.com/scikit-learn/scikit-learn/pull/32444
- https://github.com/scikit-learn/scikit-learn/pull/32445
- https://github.com/dagster-io/dagster/pull/32650
- https://github.com/optuna/optuna/pull/6320
- https://github.com/optuna/optuna/pull/6323

##### Blog Posts

- https://dev.to/jongwan93/my-first-pull-request-for-open-source-project-3jp4
- https://dev.to/jongwan93/my-second-pr-how-i-bounced-back-and-contributed-to-scikit-learn-3a51
- https://dev.to/jongwan93/fixing-type-hints-for-callable-objects-with-custom-signatures-in-dagster-3j73
- https://dev.to/jongwan93/optuna-f-string-refactoring-2043
- https://dev.to/jongwan93/open-source-journey-29cm (recap)

---

#### [AubreyDDD](https://github.com/AubreyDDD) - Aubrey Du

##### Issues

- https://github.com/flowglad/flowglad/issues/539
- https://github.com/erxes/erxes/issues/6423
- https://github.com/hiero-ledger/hiero-sdk-python/issues/377
- https://github.com/architech-devs/make-it-oss/issues/35

##### Pull Requests

- https://github.com/flowglad/flowglad/pull/549
- https://github.com/erxes/erxes/pull/6480
- https://github.com/hiero-ledger/hiero-sdk-python/pull/413
- https://github.com/architech-devs/make-it-oss/pull/38

##### Blog Posts

- https://dev.to/aubreyddd/my-first-hacktoberfest-contribution-experience-3jn4
- https://dev.to/aubreyddd/hacktoberfest-pr-a-tiny-code-change-5165
- https://dev.to/aubreyddd/hacktoberfest-pr-cleaning-up-code-44d3
- https://dev.to/aubreyddd/hacktoberfest-contribution-feature-implement-in-make-it-oss-3dco
- https://dev.to/aubreyddd/my-hacktoberfest-2025-journey-from-first-pr-to-four-projects-2c0l

---

#### [kphero](https://github.com/kphero) - Kyle Homen

##### Issues

- https://github.com/hiero-ledger/hiero-sdk-python/issues/363
- https://github.com/sumanth-0/100LinesOfPythonCode/issues/876
- https://github.com/HouZenKai/ShooterCarnival/issues/6
- https://github.com/godotengine/godot/issues/112226

##### Pull Requests

- https://github.com/hiero-ledger/hiero-sdk-python/pull/411
- https://github.com/sumanth-0/100LinesOfPythonCode/pull/1069
- https://github.com/HouZenKai/ShooterCarnival/pull/90
- https://github.com/godotengine/godot/pull/112262

##### Blog Posts

- https://dev.to/kphero/hacktoberfest-week-1-53mh
- https://dev.to/kphero/hacktoberfest-week-2-5115
- https://dev.to/kphero/hacktoberfest-week-3-563i
- https://dev.to/kphero/hacktoberfest-week-4-3agh
- https://dev.to/kphero/hacktoberfest-recap-218n

---

#### [dharamghevariya](https://github.com/dharamghevariya) - Dharam Ghevariya

##### Issues

- https://github.com/cloudinary-community/cloudinary-util/issues/237
- https://github.com/cloudinary-community/cloudinary-util/issues/233
- https://github.com/cloudinary-community/cloudinary-util/issues/232
- https://github.com/cloudinary-community/next-cloudinary/issues/592
- https://github.com/OpsiMate/OpsiMate/issues/251

##### Pull Requests

- https://github.com/cloudinary-community/cloudinary-util/pull/238
- https://github.com/cloudinary-community/cloudinary-util/pull/240
- https://github.com/cloudinary-community/cloudinary-util/pull/241
- https://github.com/cloudinary-community/next-cloudinary/pull/636
- https://github.com/OpsiMate/OpsiMate/pull/535

##### Blog Posts

- https://dev.to/dharam_ghevariya_0d946c37/first-week-of-hacktoberfest-7of
- https://dev.to/dharam_ghevariya_0d946c37/continuing-the-hacktoberfest-with-cloudinary-4aip
- https://dev.to/dharam_ghevariya_0d946c37/tackling-bigger-challenges-and-exploring-new-repositories-in-hacktoberfest-2g37

---
#### [hsachdeva9](https://github.com/hsachdeva9) - Hitesh Sachdeva

 #### Issues

- https://github.com/tylerapear/NESY-Engine/issues/61
- https://github.com/OpenCTI-Platform/opencti/issues/12824
- https://github.com/kestra-io/kestra/issues/12090
- https://github.com/KaotoIO/kaoto/issues/2637

 #### Pull Requests

- https://github.com/tylerapear/NESY-Engine/pull/68
- https://github.com/OpenCTI-Platform/opencti/pull/12967
- https://github.com/kestra-io/kestra/pull/12148
- https://github.com/KaotoIO/kaoto/pull/2669

####  Blog Posts

- https://dev.to/hsachdeva9/my-first-pr-into-the-hactoberfest-3da3
- https://dev.to/hsachdeva9/-fixing-playbook-update-drawer-title-in-opencti-371g
- https://dev.to/hsachdeva9/hactoberfests-week-3-fixing-a-type-casting-issue-in-kestras-chunk-pebble-filter-124f
- https://dev.to/hsachdeva9/hacktoberfest-week-4-improving-datamapper-logic-in-kaoto-1l14
- https://dev.to/hsachdeva9/wrapping-up-hacktoberfest-2025-1766
---

#### [DenisC96](https://github.com/DenisC96) - Hok Kan Cheung

##### Issues

- https://github.com/amitmerchant1990/notepad/issues/57
- https://github.com/niccokunzmann/open-web-calendar/issues/951
- https://github.com/januschung/math-worksheet-generator/issues/51
- https://github.com/januschung/math-worksheet-generator/issues/53

##### Pull Requests

- https://github.com/amitmerchant1990/notepad/pull/58
- https://github.com/niccokunzmann/open-web-calendar/pull/986
- https://github.com/januschung/math-worksheet-generator/pull/52
- https://github.com/januschung/math-worksheet-generator/pull/55

##### Blog Posts

- https://dev.to/denisc96/hacktoberfest-the-first-pull-request-4ek7
- https://dev.to/denisc96/hacktoberfest-week2-bug-fixing-15ka
- https://dev.to/denisc96/hacktoberfest-3rd-pull-request-adding-new-feature-5baa
- https://dev.to/denisc96/hacktoberfest-last-pull-request-writing-test-3ljj
- https://dev.to/denisc96/hacktoberfest-recap-4p9p

---
#### [kkrishnan10](https://github.com/kkrishnan10) - Karthika Krishnan

 #### Issues

- https://github.com/pwndbg/pwndbg/issues/324
- https://github.com/responsively-org/responsively-app/issues/1407
- https://github.com/public-apis/public-apis/issues
- https://github.com/Seed-Pursuit/Hacktoberfest-2025-DSA/issues/18

 #### Pull Requests

- https://github.com/pwndbg/pwndbg/pull/335
- https://github.com/responsively-org/responsively-app/pull/1436
- https://github.com/public-apis/public-apis/pull/4862
- https://github.com/Seed-Pursuit/Hacktoberfest-2025-DSA/pull/33

####  Blog Posts

- https://dev.to/kkrishnan10/week-1-my-first-open-source-contribution-hacktoberfest-2025-28p
- https://dev.to/kkrishnan10/improving-responsively-app-documentation-week-2-of-hacktoberfest-2c60
- https://dev.to/kkrishnan10/week-3-adding-a-new-api-to-the-public-apis-repository-11p
- https://dev.to/kkrishnan10/hacktoberfest-week-4-51jo

---

#### [slyang08](https://github.com/slyang08) - Sheng-Lin Yang

##### Issues

- https://github.com/uptouplaksh/Open-Source-DS-Algo/issues/28
- https://github.com/arya2004/gobanter/issues/6
- https://github.com/DFanso/commit-msg/issues/85
- https://github.com/ludo-technologies/pyscn/issues/175

##### Pull Requests

- https://github.com/uptouplaksh/Open-Source-DS-Algo/pull/91
- https://github.com/arya2004/gobanter/pull/25
- https://github.com/DFanso/commit-msg/pull/126
- https://github.com/ludo-technologies/pyscn/pull/213

##### Blog Posts

- https://dev.to/slyang08/first-contribution-in-hacktoberfest-5eh7
- https://dev.to/slyang08/first-golang-project-i-contributed-aa1
- https://dev.to/slyang08/open-source-contribution-cli-project-with-llm-4p3c
- https://dev.to/slyang08/circular-dependency-check-in-python-58p2
- https://dev.to/slyang08/experiences-in-hacktoberfest-2025-pal

---
#### [whyang9701](https://github.com/whyang9701) - Wen-Hao Yang

##### Issues

- https://github.com/rolldown/tsdown/issues/530 (Closed as not planned) 
- https://github.com/soybeanjs/soybean-admin/issues/834
- https://github.com/tylerapear/NESY-Engine/issues/55
- https://github.com/tryandromeda/andromeda/issues/181
- https://github.com/lxc/incus/issues/2594


##### Pull Requests

- https://github.com/soybeanjs/soybean-admin/pull/845
- https://github.com/tylerapear/NESY-Engine/pull/76
- https://github.com/lxc/incus/pull/2595
- https://github.com/tryandromeda/andromeda/pull/188

##### Blog Posts

- https://dev.to/whyang9701/javascript-bundlers-1e1k
- https://dev.to/whyang9701/browser-scrollbar-color-in-the-dark-mode-29db
- https://dev.to/whyang9701/nes-like-game-engine-204b
- https://dev.to/whyang9701/be-a-contributor-of-incus-36p6
- https://dev.to/whyang9701/build-a-watch-option-for-typescript-runtime-in-rust-1if1
- https://dev.to/whyang9701/hacktoberfest-2025-n3k
---
#### [CynthiaFotso](https://github.com/CynthiaFotso) - Cynthia Fotso

##### Issues

- https://github.com/hiero-ledger/hiero-sdk-python/issues/680
- https://github.com/Colin-Stark/eventServer/issues/18

##### Pull Requests

- https://github.com/hiero-ledger/hiero-sdk-python/pull/696
- https://github.com/Colin-Stark/eventServer/pull/19

##### Blog Posts

- https://dev.to/cynthia_f/hacktoberfest-contribution-hiero-sdk-python-2cg6
- https://dev.to/cynthia_f/hacktoberfest-participation-event-server-3932

---
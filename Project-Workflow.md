We will use GitHub to organize all project work. At the end of the semester, you will have a GitHub repository with your project source code that you can share with your friends, other students, or prospective employers. You can choose to make the repository public or private. You can also choose to include it in your resume or a list of extracurricular activities. You retain all rights to your project source code.

Our general goal in COMS E2132 is to introduce you to the elementary software development workflow used by both the industry and academia (research labs). Since there is a lot of variety (different organizations have different cultures), we will only focus on the widely shared basics. We will use GitHub pull requests (PRs), GitHub issues, Git branches, comments on Git commits, and other features provided by Git (the tool) and GitHub (the platform). At the end of the semester, you should not only be able to share your own projects on GitHub, you should also be able to contribute to projects started by others.

We will follow the steps outlined in the following diagram:

![Project workflow](images/project-workflow.png)

In the first step, you create a new (empty) GitHub repository for your project. You can choose to make the repository public or private, that is up to you. **If you use a private repository, make sure to invite the instructor and the TAs to it so we can access it.**

## 1. Submit Proposal

Then create a README.md file at the top-level of your project repository and briefly describe your project idea in the file. We have prepared a [template](README-Template.md) to help you get started. Please keep the README.md file up-to-date as you make progress. We will use the file to get an overview of the state of your project.

Please note that it is fine to deviate from the original project proposal, e.g., if you encounter a problem, could not obtain the data that you need, etc. The README.md file is meant to guide you, but we will not subtract points if you do not implement everything you originally proposed. We will look for progress over time, rather than any particular set of features.

## 2. Obtain TA Approval

The second step is to get your project idea (as described in the README.md file) approved by the TAs. We will take a look at your project description mainly to make sure that your project has the right amount of work for four-to-six weeks. Our goal is to make sure that your project idea:
* requires incremental software development (i.e., is not too simple);
* has bulk of the work done in Python;
* is not too ambitious and can be developed in approximately six weeks;
* does not involve data that you will not be able to obtain or use.

You will receive feedback from the TAs or the instructor via a GitHub comment on your README.md file. If a TA or the instructor suggests modifications, please update your README.md file accordingly (with additional commits). When you are done, please add a follow-up comment to let the TA know that your README has been updated.

Once your project idea has been approved, you can start working on your project.

## 3. Milestone 1

Milestone 1 is an intermediate milestone where we check up on your partial progress. You will let the TAs and the instructor know that you have reached milestone 1 by creating the "milestone1" Git tag in your project repository. **Do not forget to push the Git tag from your local clone to GitHub**.

Milestone 1 indicates partial progress. We will not try to run any parts of your program at this stage. You should have an overall architecture of your project figured out. There should be empty (or incomplete) Python files, classes, or functions. You can also consider describing the overall structure of your application in the README.md file.

**This milestone is graded.**

## 4. Milestone 2

Milestone 2 indicates that your program is mostly complete. When you reach this stage, create the Git tag "milestone2" and push it to GitHub to let us know that we can check your work. We would like to try to run your program at this point, so please make sure your README.md documents how to install and run your program.

**This milestone is graded.**

## 5. Conclusion

This is the final milestone. Use this step to make final touches to your project, e.g., to update the README.md file or any other documentation. Create the tag "release" when you are done with this milestone.

**This milestone is graded.**

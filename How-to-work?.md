# How to work?

Make sure you've got a [toolchain]() setup.

## General guidelines

- Try to be as verbose as possible, write comments and document any code you're writing.

- Since you would be working asynchronously: respect everybody's time and finish tasks before the week's deadline. Your task may be a prerequisite for someone else to start working.

## Workflow

Use our GitHub org in two different ways

1. Discussion around psh: (Discussions, Projects and this Wiki)
2. Code about psh: (Issues, PRs and Acrions)

Don't use the WhatsApp group for anything project related, use it as a means to organize group calls and share informal updates. 

> Most of the links and info would get lost in a flood of messages before you know it! It also prevents any unwarranted distractions when you're at work. (No one's sending you cat videos on GitHub) :octocat: :shipit: 

### Non codebase related.
Projects: Use project dashboard to get a birds eye view of tasks due for the week.

Discussions: Chat and drop links about shell building, POSIX, git, tech help, or any issues.

### Codebase related
Issues: Suggest new ideas, report bugs and suggest different solutions before they get finalized and you start work on them.

PR: After discussions on issues, run git pull make a new branch with your name or the feature you are trying to code and 
get to work on your local system.

Once you're happy with your code, run git status, stage all the files and finally write a commit message briefly stating changes. 

Tip: Try using the ref: <#issue number> so they are referenced in GitHub after you make a push.

Finally push your branch and you'll see a URL suggesting you open a PR against that branch

Open the PR, make sure you tag any mentor or other folks using the comments or ask for any help resolving merge conflicts.

Once everything goes well, the PR is closed and your code is now merged into main for everyone to use. Now locally, switch your branch to main and git pull to see changes. We've setup to auto delete the branch after a successful merge.

## Codebase

The project is structured as follows:

```
src
-main.c
bin
docs
README
```
Thanks for your interest in contributing to our project! Here's an outline of the workflow we use for contributions.

> [!NOTE]
> I've done my best to make these instructions as seamless and accurate as possible. However, if you find a discrepancy or problem with them, please don't hesitate to open a new issue explaining what's wrong so that I can update them!
# Find an issue to work on
The [issue tracker](https://github.com/AutomatonBuilderGUI/AutomatonBuilderGUI/issues) is where we keep track of things we'd like to do for the project. This includes:
- [New features and improvements (marked "enhancement")](https://github.com/AutomatonBuilderGUI/AutomatonBuilderGUI/issues?q=is%3Aopen+is%3Aissue+label%3Aenhancement)
- [Things we'd like to change in the code that may not improve the user experience but will help development move faster and/or more smoothly (marked "refactor")](https://github.com/AutomatonBuilderGUI/AutomatonBuilderGUI/issues?q=is%3Aopen+is%3Aissue+label%3Arefactor)
- [Bugs in the software that degrade the user experience (marked "bug")](https://github.com/AutomatonBuilderGUI/AutomatonBuilderGUI/issues?q=is%3Aopen+is%3Aissue+label%3Abug)
Additionally, we have the tag ["good first issue" for issues that should be relatively easy to complete and close](https://github.com/AutomatonBuilderGUI/AutomatonBuilderGUI/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22).

Once you've found an issue that you want to work on, leave a comment on it to indicate that you're claiming it. If GitHub allows you to assign yourself to the issue, you can do that as well. I will try to set issue assignments as they come up so that we can quickly tell at a glance who is assigned to what issue(s).
# Create a new branch and make your changes
If you haven't already, [create a fork of AutomatonBuilderGUI](https://github.com/AutomatonBuilderGUI/AutomatonBuilderGUI/fork) by clicking the "Fork" button at the top of the repository's main page:
![CleanShot 2024-10-01 at 13 39 29@2x](https://github.com/user-attachments/assets/5da935ae-d4ae-4fb3-82bb-3265de4a21d8)

Once you have a fork on your own GitHub account, clone it to your computer.

First, make sure that your fork's `main` branch is synchronized with the main AutomatonBuilderGUI repository. There should be a button on your fork's GitHub page to do this.

Once your `main` branch is up to date, check out a new branch from it:
```zsh
git checkout -b my-feature-branch
```
At this point, you're free to start modifying the code in order to fix your issue!

> [!WARNING]
> Make sure you're only committing the **relevant code for the issue you're working on**. Extra changes that don't pertain to your issue or the purpose of the PR you submit may be rejected.
> 
> If you come across other bugs or bits of messy code, open a new issue for them so that you (or someone else) can come back to them later and fix them in a separate PR. This helps us keep a clean commit graph.
# Submit a pull request
Once you feel you've fulfilled the scope of your issue, it's time to file a pull request! If you just pushed changes to your branch on your fork, GitHub may pop up a window on the main repository's page saying something like:
> **your-branch** had recent pushes less than a minute ago

with a button for "Compare & Pull Request" next to it. You can press this to open up the pull request page. If this doesn't appear, then you can open a PR by following these steps:
1. Click the "Pull requests" tab at the top.
2. Click the green "New pull request" button on the right-hand side of the page.
3. Click "compare across forks".
4. For "head repository", select your fork of the repository.
5. For "compare", select your issue branch.

For the PR title, provide a concise description of the functionality, fixes, etc that your changes are making. In the description, you can provide more detail on what exactly the PR is doing. It's a good idea to link the issue the PR is addressing; you can do this by writing a hash symbol and then the issue's ID. For example, typing `#3` will refer to [this issue](https://github.com/AutomatonBuilderGUI/AutomatonBuilderGUI/issues/3).

After your PR has been submitted, I will look over the code changes, then pull and test it. If there are issues, we may need to discuss them, and/or changes may need to be made to the code.

Things that might cause the PR merge to be held up:
- The program has bugs that significantly degrade the user experience.
- The PR makes changes to the code beyond the scope of the issue being addressed.
- There are commented-out code lines or blocks, `console.log` statements, etc in the files.

Otherwise, if everything looks good, it'll be merged in! 

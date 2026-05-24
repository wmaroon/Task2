Task 2 Git Branch Starting Point (after adding documentation folder and README.md)



dev: Add encouraging message for players

documentation: Add version comment documenting quit feature

feature2: Implement max attempts logic and game over condition

feature3: done

hotfix: Fix randomInt to properly include max value in range

main: Initial Number guessing game



Step 8 Section - Learning Summary





Difference Merge vs Rebase vs Squash vs Cherry-pick



Merge combines one branch into another while preserving the branch history. Creates a merge commit and shows where branches split and came back together.



Rebase moves a feature branch so its commits appear after the latest commits from another branch. This keeps history more linear, but it rewrites commit history.



Squash combines multiple commits in a line into one cleaner commit. It's for messy development commits to simplify before merge.



Cherry-pick copies a commit from one branch onto another branch. Used for hotfixes because one urgent fix can be applied without merging an entire branch.



History



feature1 used merge. Its history shows a merge commit, which preserves the fact that feature1 was developed separately and then brought together with dev.



feature2 used rebase first, then was updated from dev later. Its history is cleaner than feature1 because the commits were replayed on top of dev, but the original branch structure is less obvious.



feature3 had several small messy commits that were squashed into one commit. Cleaner because the completed feature appeared as one change.



The hotfix branch was cherry-picked into main. Main was merged back into dev.



When I Would Use Each Strategy In Real Projects



Merge when I want to preserve the full branch history on shared branches or team projects.



Rebase for my own local feature branch before merging so the overall history is cleaner.



Squash is perfect for when there is a series of commits that are all in order and fixing the same thing. I would use it to clean up small sequential commits.



Cherry-pick is good when a specific fix needs to be copied to another branch. Good when you don't want/need the whole branch.



Notes



The dev branch now contains the completed feature work with the hotfix. History is now mostly linear, with feature branches integrating work. This assignment showed that resolving conflicts is not just deleting markers; it requires combining the intended behavior from both branches and then testing the result.


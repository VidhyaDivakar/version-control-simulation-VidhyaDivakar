# Project Reflection

## Steps to create and manage branches

1. Utimately, the branches were included to show unique features added to the same file. First and foremost, I made sure that I am inside the current folder and in `main branch` before creating other branches.
2. For adding a new feature "header", I created a new branch `feature/header` made changes and commited.
3. Next, I made sure to move back to `main` folder and created another branch `feature/footer`, made changes and committed the changes.
4. To create a conflict, I made a similar changes to the `feature/header` branch.
5. Next, I moved back to main and then merged all the branches one by one. When trying to `merge`the `feature/header branch` it Resulted in conflict.

## Steps to handle conflict

1. In the `index.html`, VSCode showed conflict with the Current changes, Incoming changes with green and blue. Also, it showed `<<<< HEAD` with current change and `>>>>`with incoming changes.
2. VSCODE also gave me options to `Accept Current Changes`, `Accept Incoming Changes`, `Accept Both Changes`, `Reject Changes`.
3. I made sure, I read through the codes very cautiously to understand what caused the error.
4. As a developer, with my own discreetion, I decided to keep both the changes and resolved the conflict.
5. Then commited my changes and pushed the code in to my remote repo.
6. I also checked the status of the repo using `$ git status`

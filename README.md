"# Git_-_Github" 
🔹 Basic Git Interview Questions
Q1. What is Git?
Answer:
Git is a distributed version control system used to track changes in source code and collaborate with teams.

Q2. Difference between Git and GitHub?
Answer:

Git → Tool for version control

GitHub → Cloud platform to host Git repositories

Q3. Command to initialize a Git repository?
git init

Q4. How do you check file status?
git status

Q5. Command to add files to staging area?
git add <file>
git add .

Q6. Command to save changes?
git commit -m "message"

🔹 Branching Interview Questions
Q7. How to create a new branch?
git branch branch_name

Q8. How to switch branches?
git checkout branch_name


OR (new way)

git switch branch_name

Q9. Create and switch branch in one command?
git checkout -b branch_name

Q10. How to merge branches?
git merge branch_name

🔹 Remote Repository Questions
Q11. How to connect local repo to GitHub?
git remote add origin <repo_url>

Q12. How to push code to GitHub?
git push origin main

Q13. Difference between git pull and git fetch?
Answer:

git fetch → Downloads changes only

git pull → Downloads + merges changes

🔹 Undo & Fix Mistakes (Very Important)
Q14. How to unstage a file?
git reset <file>

Q15. How to discard local changes?
git checkout -- <file>

Q16. Difference between git reset and git revert?
Answer:

git reset → Deletes commit history (local use)

git revert → Safely undoes commit (team use)

Q17. How to change last commit message?
git commit --amend

🔹 Stash Interview Questions
Q18. What is git stash?

Answer:
Temporarily saves unfinished work without committing.

git stash
git stash apply

🔹 Log & History
Q19. How to view commit history?
git log
git log --oneline

Q20. What is git reflog?
Answer:
Shows all Git actions including deleted commits.

git reflog

🔹 PR (Pull Request) Interview Question
Q21. What is a Pull Request?

Answer:
A Pull Request is a request to review and merge code changes from one branch into another.

🔹 Conflict Interview Question
Q22. What is a merge conflict?

Answer:
Occurs when Git cannot automatically merge code changes.

Fix:

Open conflicted file

Resolve manually

git add .

git commit

🔹 Configuration Commands
Q23. Set username & email?
git config --global user.name "Your Name"
git config --global user.email "email@example.com"

🔹 Common Interview One-Liners
Question	Short Answer
Staging area?	Area before commit
HEAD?	Current commit pointer
Detached HEAD?	Not on any branch
Fork?	Copy of repo
Tag?	Version marker
🔹 Top 10 Must-Remember Commands (Interview)
git init
git status
git add .
git commit -m ""
git branch
git checkout -b
git merge
git pull
git push
git stash

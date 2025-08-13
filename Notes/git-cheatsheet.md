# Git quick ref

## New repo
git init
git add .
git commit -m "init"
git branch -M main
git remote add origin <url>
git push -u origin main

echo "# euphoria_docs" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:xecronix/<project-name>.git
git push -u origin main

## Daily work
git pull --rebase
git checkout -b feat/<name>
git add -A
git commit -m "feat: …"
git push -u origin HEAD

## PR hygiene
git fetch origin
git rebase origin/main
git push --force-with-lease

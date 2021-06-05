# How to develop / git workflow
1. make sure main is updated then create feature branch off of `main`
   ```
   git pull origin main
   git branch <my-feature-branch>
   git checkout <my-feature-branch>
   ```
2. do work on `<my-feature-branch>`
  - commit regularly
3. push feature to github
```
git push origin <my-feature-branch>
```
4. make a Pull Request to merge into `main`
  - make sure base is `main`
  - respond to feedback from PR
5. when PR is approved, merge to `main`
  - 1. merge
  - 2. squash and merge


git status
git log


main branch git log
commit 2
commit 1


feature branch
commit 4
commit 3

regular merge - main branch will look like this
commit 4
commit 3
commit 2
commit 1

squash and merge - main branch will look like this
commit "3" fix: move button over
commit 2
commit 1


updating feature-branch with updated main
git checkout main
git pull origin main
git checkout feature-branch

1. merge main into feature-branch

git log feature branch
commit 4
merge commit : merge main
commit 3
commit 2
commit 1


2. rebase main
git checkout main
git pull origin main
git checkout feature-branch
git rebase main


dont resolve `package-lock.json`
delete the package-lock
reinstall: npm install
then save and commit plock



branch naming
feat/name-of-feature
rt/name-of-feature
rthai/name-of-feature
roz/name-of-feature

writing good commits
google conventional commits

feat: name of feature
bug:
fix:
docs(readme): add section about commits

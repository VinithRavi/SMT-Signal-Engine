# Contributing

The `main` branch is **protected**. Direct commits/pushes to `main` are blocked — every change
must go through a branch and a pull request that you review and merge.

## Workflow

```bash
git checkout main
git pull

git checkout -b my-change          # 1. branch off main
# ...edit files...
git commit -am "describe change"   # 2. commit on the branch
git push -u origin my-change       # 3. push the branch

gh pr create                       # 4. open a pull request
# review the diff on GitHub, resolve any conversations
gh pr merge --squash --delete-branch   # 5. merge into main
```

## Branch protection rules on `main`

- Pull request required before merging (applies to admins too).
- Force-pushes and branch deletion are blocked.
- Conversation resolution required before merge.

> Required approvals are set to **0** because GitHub does not allow approving your own pull
> request. As the sole maintainer, your **merge** is the approval gate. If a collaborator is
> added later, raise the required approval count to 1.

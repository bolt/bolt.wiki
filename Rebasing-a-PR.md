For various reasons, sometimes you may need to rebase your PR branch against Bolt's repository prior to merge.

The following example makes the following assumptions:
  * PR branch is called `your-branch-name`
  * PR targets the `X.Y` release branch

Adjust `your-branch-name` and `X.Y` below to match your PR, then you can execute the following:

```
git checkout your-branch-name
git remote add bolt https://github.com/bolt/bolt.git
git fetch --all
git rebase bolt/release/X.Y
git push --force
```
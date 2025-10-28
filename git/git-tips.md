```sh
# Cleanup branches
git branch | grep -v "main" | xargs git branch -D

# Tag
git tag -a v0.0.2 -m "Sharded apps"
git push origin v0.0.2

git tag -d v0.0.2                 # remove locally
git push origin :refs/tags/v0.0.2 # remove remote

# Remove branches
git push -d origin health-checks # remote
git branch -d health-checks      # local

# Refresh credentials on MacOS
git config --global credential.helper osxkeychain

# Rename branch
git branch -m <old-name> <new-name>

# Reverting
git revert --no-commit <commit>
```

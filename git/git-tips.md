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


# Configure user / email
git config --global user.email "bede.apps@gmail.com"
git config --global user.name "Frederico Bede"

# Rename branch
git branch -m <old-name> <new-name>

# Reverting
git revert --no-commit <commit>

# Configure a bare repo
gcl --bare git@github.com:fred-bd/tools-tips-and-docs.git tips-and-docs/.bare
cd tips-and-docs
echo "gitdir: $PWD/.bare" > .git
```

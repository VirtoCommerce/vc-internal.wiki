1. Set vc-community as "upstream" repository: `git remote add upstream https://github.com/VirtoCommerce/vc-community.git`.
1. Fetch from upstream repository: `git fetch upstream`.
1. Merge upstream repository: `git merge upstream/BranchName` (BranchName is a branch of vc-community you want to merge).
1. Update platforVersion in "module.manifest" files to current platform version.
1. Push to the repository: `git push`.
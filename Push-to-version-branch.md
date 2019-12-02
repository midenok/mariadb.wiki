### Before push (!!!)
1. Local full release build with all plugins and storages compiled by GCC.
2. Local small release build (no plugins).
3. Make sure no submodule changes are in commit (`--ignore-submodules=none` or `--ignore-submodules=dirty`)!
4. Update commit date:
```
LANG= GIT_COMMITTER_DATE="`date`" git commit --amend --no-edit --date "`date`"
```

```
git rebase -r -x "git desub && git touch" mariadb/10.3
```
### Merge commits
```
git checkout mariadb/10.4
git merge mariadb/bb-10.4-merge^2
```
#### If merge fails:
```
git diff mariadb/bb-10.4-merge
```
#### Other
```
git checkout mariadb/bb-10.4-merge .
git commit -m 'Merge 10.3 into 10.4'
```
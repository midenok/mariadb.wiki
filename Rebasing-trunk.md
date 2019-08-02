1. Update `base` to new revision `mariadb-10.4.7`:
```
git co base
git reset --hard mariadb-10.4.7
git push
```
2. Increment tag
```
git tag versioning-1.0.14
git push --tags
```
3. Rebase trunk onto new base, resolve conflicts
```
git co trunk
git rebase --onto base versioning-1.0.13
```
4. Update dependencies
```
git rebase -r -x ~/bin/calculate-deps.sh base
```
5. Run final test and push
```
make -j8 && mtrv && mtrp && git pushf2
```
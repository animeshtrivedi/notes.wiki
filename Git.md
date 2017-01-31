#### How to delete commits 

delete remote commits 

```
git reset --hard id 
git push remote_id (origin) +master 
```

delete local commits 

```
git reset --hard origin/<branch_name> 
```

#### Edit last committed message 
```
git commit --amend
```
https://help.github.com/articles/changing-a-commit-message/

#### Pulling changes from the `master` to `branch` 

```
git pull origin master
git push origin branch
```

#### Discarding stuff from the local directory 

http://stackoverflow.com/questions/52704/how-do-i-discard-unstaged-changes-in-git

```
git checkout .
```

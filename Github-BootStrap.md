## How to make a pull request
1. Make a new private develop branch: 
```
	git checkout -b “yourGitName/issueNumber_issue_discription”
```
This will make your branch name straightforward. 

2. After completing some codes, check the following things before you make a new commit:
+ Run scripts/check.sh to check the python code style and run test files
+ Run the code locally and test features
+ Whether automatically generated codes should be added
+ Remove unused/comment code, unused import for example

3. Make a new commit. 
```
	/***Add all changed files into new commit***/
	git add . 

	/***You can choose to create a new commit***/
	git commit -m "commit message"

	/***There are just few changes need to be committed***/
	/***You can choose to use --amend***/
	git commit --amend
```
	This will help everyone to check where the bug was created and the details of your work.

4. After committing our code locally, we should merge dev branch into local branch first
```
    /***Pull the latest status of origin repo***/
    git pull

    /***Merge the latest team dev branch***/
    git pull origin backend

    /***After dealing with the conflits ***/
    git merge --continue
```

5. Push the branch to the remote repo
```
	git push origin <your branch name>
```

6. Open the github website, and create a new pull request. Remember to choose a milestone, a reviewer and an assignee. A reviewer is responsible for code review in order to find any mistakes in the code. An assignee will decide to submit the merge request. (Reviewers and assignees can be the same people).

## How to manage commits
### Reset current HEAD to the specified state
1. Use git log to view the log history, for example:
```
commit 4e1d2a69adac5f67fea4a67e665ee2a7b179c25e (HEAD -> ventus/issue40_receive_sensor_data, origin/ventus/issue40_receive_sensor_data)
Merge: 64a4075 b3af43b
Author: VentusXu09 <ventusxu0905@gmail.com>
Date:   Wed Mar 4 15:51:34 2020 -0500

    Merge branch 'sub_model' of https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-backend into ventus/issue40_receive_sensor_data

commit b3af43b6963538345d911742b49ec414dbe9f2f0 (origin/sub_model, sub_model)
Author: Ricardo-1894 <Ricardo_1894@outlook.com>
Date:   Wed Mar 4 15:34:20 2020 -0500
```
Pay attention to the code after the first commit "4e1d2a". We use this code to represent this commit. You can use the whole code but 6 letters are enough.

2. We find that some changes in the first commit lead to some errors and we want to investigate the code before these changes:
```
	git reset b3af43
```
After investigation, we need to shift back to the first commit and fix the errors
```
	git reset 4e1d2a
```

3. The latest commit leads to horrible errors and it's quite difficult to fix it. We want to shift to the second commit and remove the first commit.
```
	git reset --hard b3af43
```
The difference between reset hard or not:

	If we use the '--hard', all commits after the target commit will be removed. You can use git log command to check the difference. While we may reset hard by mistake, then we can use git reflog to find the commit code we need.

### Reapply commits on top of another base tip
To be continued

### Apply the changes introduced by some existing commits
To be continued

## Tips
1. Sometimes we haven't finished our work yet, but we need to checkout to another branch. And we also don't want to git add changed files. In this case, we can use git stash command to buffer the current work.
```
	/***Push the changes****/
	git stash 

	/***Pop the changes*****/
	git stash pop
```



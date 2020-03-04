## How to make a pull request
1. git checkout -b “yourGitName/issueNumber_issue_discription”. This will make your branch name straightforward.
2. After committing your code locally, pull from remote and deal with conflicts. Then you can push it to the remote.
3. Create a pull request, remember to choose a milestone,  a reviewer and an assignee. A  reviewer is responsible for code review in order to find any mistakes in the code. An assignee will decide to submit the merge request. (Reviewers and assignees can be the same people). I found Zenhub allows us to add more details in the pull request, maybe we can try it.
4. Make pull requests to merge your dev branch into develop branch. After finishing each Sprint, we will merge the develop branch to the master branch.

### Other points: 
1. After completing some work, you should make a new commit. This will help everyone to check where the bug was created and the details of your work.
2. Make sure all the things have been done before you push it to the remote git. And also check whether there are unnecessary files added to the commit. Too many commits will make the log quite complex and unreadable. (You can search git rebase to merge several commits)

## How to merge different repos
1. Get your team repo master branch into a state that you want. 

2. From one computer
+ 2a) Clone the clsass repo to that machine
+ 2b) cd into the class repo
+ 2c) git checkout <your team branch>
+ 2d) cd into your team repo master branch
+ 2e) cp files into class repo

3. This will physically copy files into class repo. After that push the changes to class repo branch on origin, make sure that travis is green (runs the tests, etc ) and open a PR against the class repo master branch

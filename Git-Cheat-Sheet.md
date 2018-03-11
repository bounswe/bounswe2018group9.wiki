This page contains the mostly used git commands and their usage areas. Please refer to [Learn Git](https://github.com/bounswe/bounswe2018group9/wiki/Learn-Git) page for detailed info.

## Configure Your Git Profile 
|    Usage      |     Command     |
| :---------------------: | :--------------------------: | 
| Set your name | git config --global user.name "[name]" |
| Set your e-mail | git config --global user.email "[email address]" |

## Create Repositories 
|    Usage      |     Command     |
| :---------------------: | :--------------------------: | 
| Initialize a repository | git init|
| Clone a repository | git clone |

## Make Changes  
|    Usage      |     Command     |
| :---------------------: | :--------------------------: | 
| Lists all new or modified files to be committed | git status|
| Add your modified files | git add [file]|
| Commit your changes | git commit -m "Commit Message"|
| Push to master | git push origin master |
| Unstage a file | git reset [file]|
| Show the file differences | git diff [path]|

## Group Changes/Branches
|    Usage      |     Command     |
| :---------------------: | :--------------------------: | 
| List all local branches | git branch|
| Create a new branch | git branch [branch-name]|
| Switch to a specific branch | git checkout [branch-name]|
| Merge the current branch with the given branch | git merge [branch] |
| Delete the given branch | git branch -d [branch-name]|
| Show the differences between the given branches | git diff [first-branch]...[second-branch]|

# How to's
## Work in isolation
* First you should create a new local branch for your work e.g clang-tests.
   * `git branch "your-branch-name"`
* Switch to the newly created branch
   * `git checkout "your-branch-name"`
* Make your changes.
* For merging with master branch, checkout to master branch.
   * `git checkout master`
* Sync your local master with remote master.
   * `git pull origin master`
* Merge your branch with `master`
   * `git merge "your-branch-name"`
   * In the case of a conflict:
      * Open your text editor, and navigate to the file that has merge conflicts.
      * To see the beginning of the merge conflict in your file, search the file for the conflict marker `<<<<<<<`.
      * When you open the file in your text editor, you'll see the changes from the HEAD or base branch after the line `<<<<<<< HEAD`
      * Next, you'll see `=======`, which divides your changes from the changes in the other branch, followed by `>>>>>>> BRANCH-NAME`
      * Decide if you want to keep only your branch's changes, keep only the other branch's changes, or make a brand new change, which may incorporate changes from both branches. 
      * Delete the conflict markers `<<<<<<<, =======, >>>>>>> ` and make the changes you want in the final merge.
      * Finally add your changes and commit. `git add .` & `git commit -m "Resolved merge conflict by..."` 
* Finally push your changes to remote repository.
   * `git add .`
   * `git commit -m "Message"`
   * `git push origin master`

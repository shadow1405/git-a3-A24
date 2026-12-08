\# Git Hands-on Assignment 3 – Answers



\*\*Student ID:\*\* A24  

\*\*Topic:\*\* Git Conflicts, Stash, Revert, Reset and Reflog



\## 1. Explain the Git conflict markers



A conflicted block looks like this:



```text

<<<<<<< HEAD

Mess timings: 8:00 AM to 9:30 AM

=======

Mess timings: 7:00 AM to 8:30 AM

>>>>>>> warden-update

```



\- `<<<<<<< HEAD` indicates the changes in the current branch.

\- `=======` separates the two conflicting versions.

\- `>>>>>>> warden-update` indicates the changes from the incoming branch.



We resolve the conflict by choosing or combining the required changes and removing all conflict markers.



\## 2. Why is git revert better than git reset for an already-shared wrong notice?



`git revert` creates a new commit that reverses the changes made by an earlier commit. It preserves the existing commit history and is safer for shared repositories.



`git reset` moves the branch pointer backwards and can rewrite history. This may cause problems for other collaborators who have already received the commits.



Therefore, `git revert` is better for undoing an incorrect notice that has already been shared.



\## 3. Difference between soft, mixed and hard reset



| Reset type | Commit removed from current branch? | Changes staged? | Changes in working files? |

|---|---|---|---|

| `--soft` | Yes | Yes | Yes |

| `--mixed` | Yes | No | Yes |

| `--hard` | Yes | No | No, tracked changes are discarded |



\## 4. How can we recover after git reset --hard?



We can recover a previous commit using `git reflog`.



Steps:



1\. Run `git reflog` to view previous HEAD positions.

2\. Find the hash of the lost commit.

3\. Copy the required commit hash.

4\. Run `git reset --hard <commit-hash>`.

5\. Run `git log --oneline` to verify the recovery.



\## 5. When is git stash better than a WIP commit, and when is it worse?



\*\*Git stash is better when:\*\*

\- We need to temporarily save unfinished work.

\- We want to switch branches quickly.

\- We do not want to create an unnecessary commit.



\*\*A WIP commit is better when:\*\*

\- We want a permanent checkpoint.

\- We need to share unfinished work with teammates.

\- We want the changes to remain visible in commit history.



Git stash is temporary, whereas a WIP commit becomes part of the repository history.




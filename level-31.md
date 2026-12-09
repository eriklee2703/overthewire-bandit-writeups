# Level 30 -> Level 31: Discovering Hidden Information in Git Tags

## Objective:
Download the Git repository at `ssh://bandit30-git@bandit.labs.overthewire.org/home/bandit30-git/repo on port 2220`. Use the same password from `bandit30` to access `bandit30-git`. 

## Key Concepts & Commands:
- `Git tags`: References to specific points in a repository's history, usually used to mark versions or releases.
- `git tag`: Lists the tags in a repository.
- `git show`: Displays information for a specified tag, commit, or other Git objects.

## Investigation & Troubleshooting 
- After downloading the Git repository just like the previous level, I cloned it into a folder named `repo-level-30` to keep my folders organized.

```bash
GIT_SSH_COMMAND="ssh -p 2220" git clone ssh://bandit30-git@bandit.labs.overthewire.org/home/bandit30-git/repo repo-level-30
```

- Inside the repository was a `README.md` file. The file itself however, was essentially empty.

```bash
cat README.md
...
+just an epmty file... muahaha
```
- I tried viewing the commit history with `git log`, but didn't show any additional commits. I also checked for any other branches using  `git branch -a`, but did not list any new branches to investigate.
- That's when I learned another place I can search: Git tags. Tags are like sticky notes for branches where they reference specific points in a repository's history. They're most commonly used to mark version updates or releases.
- There are two types of tags: lightweight and annotated tags. Lightweight tags are simple references to a commit, similar to a bookmark. Annotated tags provide additional information, such as release notes, date, and a message.
- To view tags in the repository, I used `git tag`.

```bash
git tag

secret
```
- I identified a tag named `secret`. To view its contents, I used `git show`
followed by the tag name.

```bash
git show secret
[Bandit 31 password]
```
- Here, I was able to find the password for `bandit31`.

## Lessons Learned
In this lab, I learned tags can be used to identify specific points a repository's history. Although they're most commonly used to mark versions or releases, they can also be used to make notes on the commit history or branches. I also learned the difference between lightweight and annotated tags and how they can be useful when working with Git.

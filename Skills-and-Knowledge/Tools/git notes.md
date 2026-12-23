- Use Husky on frontend
	- Makes rules for committing
- Setup rules for AI agent to consider git messages and chunks
	- patch mode?
	- 

# Worktree
```
_git worktree add_ [-f] [--detach] [--checkout] [--lock [--reason <string>]]
		   [--orphan] [(-b | -B) <new-branch>] <path> [<commit-ish>]
_git worktree list_ [-v | --porcelain [-z]]
_git worktree lock_ [--reason <string>] <worktree>
_git worktree move_ <worktree> <new-path>
_git worktree prune_ [-n] [-v] [--expire <expire>]
_git worktree remove_ [-f] <worktree>
_git worktree repair_ [<path>…​]
_git worktree unlock_ <worktree>
```

New repo on github
git remote add origin https://github.com/username/repo-name.git
git branch -M main
git push -u origin main

If license
git remote add origin https://github.com/username/repo-name.git
git branch -M main
git pull origin main --allow-unrelated-histories
git push -u origin main

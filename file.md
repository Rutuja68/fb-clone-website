# GitHub 403 Permission Denied Error

### Error
```bash
remote: Permission to repository denied to Rutuja68.
fatal: unable to access: 403
```

### Reason
- Repository owner: `rutujamore22`
- Logged-in GitHub account: `Rutuja68`
- The logged-in account does not have permission to push code to the repository.

### Solutions

**1. Get Repository Access**
1. Open the GitHub repository.
2. Go to Settings → Collaborators.
3. Owner adds your GitHub username.
4. Accept the invitation.
5. Push the code.

```bash
git push origin main
```

**2. Push to Your Own Repository**

Create a repository under your GitHub account and update the remote URL.

```bash
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```

Push the code:

```bash
git push -u origin main
```

### Important Commands

| Command | Purpose |
|---|---|
| `git remote -v` | Check remote URL |
| `git remote set-url origin URL` | Change remote URL |
| `git push origin main` | Push code |
| `git status` | Check Git status |

### Remember
**403 Forbidden:** GitHub denies access because the authenticated account does not have the required repository permissions.

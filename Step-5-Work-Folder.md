# Work folder setup

Keep all work repos in `~/work/`, and Git uses your work email there automatically.

## 1. Make the folder

```bash
mkdir -p ~/work
```

## 2. Create `~/.gitconfig-work`

```ini
[user]
    email = you@company.com
```

## 3. Add this to the end of `~/.gitconfig`

```ini
[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work
```

Keep the `/` at the end of `~/work/`.

## Check

Inside any repo in `~/work/`:

```bash
git config user.email
# you@company.com
```

Anywhere else it prints your personal email.

---

Previous: [Git settings](Step-4-Git-Setup) · Next: [Daily use](Daily-Use)

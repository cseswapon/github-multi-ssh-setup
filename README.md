# Using Multiple GitHub Accounts with SSH Keys

This guide explains how to set up **multiple GitHub accounts** (e.g., Personal & Office) on the same machine using SSH keys.

---

## **0. Generate SSH Keys for Each Account**

```bash
# Personal GitHub account
ssh-keygen -t ed25519 -C "cseswaponsaha@gmail.com" -f ~/.ssh/id_ed25519_personal

# Office GitHub account
ssh-keygen -t ed25519 -C "otatbpdevelopment@gmail.com" -f ~/.ssh/id_ed25519_office
````

> The `-C` flag is for adding an email label.
> The `-f` flag sets the output file name.

---

## **1. Add SSH Keys to the SSH Agent**

```bash
# Start the SSH agent
eval "$(ssh-agent -s)"

# Add the private keys (not the .pub files)
ssh-add ~/.ssh/id_ed25519_personal
ssh-add ~/.ssh/id_ed25519_office
```

---

## **2. Copy Public Keys and Add to GitHub**

```bash
cat ~/.ssh/id_ed25519_personal.pub
cat ~/.ssh/id_ed25519_office.pub
```

* Go to [GitHub → Settings → SSH and GPG Keys](https://github.com/settings/keys)
* Click **New SSH key**, paste the content, and save.

---

## **3. Configure SSH for Multiple Accounts**

Edit the SSH config file:

```bash
nano ~/.ssh/config
```

Add the following:

```ssh-config
# Personal GitHub account
Host github.com-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal

# Office GitHub account
Host github.com-office
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_office
```

---

## **4. Clone Repositories Using the Correct Host**

```bash
# Personal account
git clone git@github.com-personal:USERNAME/REPO_NAME.git

# Office account
git clone git@github.com-office:USERNAME/REPO_NAME.git
```

---

## **5. Verify the Connection**

```bash
ssh -T git@github.com-personal
ssh -T git@github.com-office
```

If successful, you’ll see:

```
Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```

---

### ✅ Summary
* Previous SSH keys checking `ls -al ~/.ssh`
* Separate SSH keys for each account
* Add keys to `ssh-agent`
* Configure `~/.ssh/config`
* Clone with the correct custom host

---

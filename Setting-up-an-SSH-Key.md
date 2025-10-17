## 1. Check for Existing SSH Keys

Run:
```sh
ls -al ~/.ssh
```
Files such as id_rsa or id_ed25519 indicate an existing SSH key. If no key exists, generate a new one.

## 2. Generate a New SSH Key

Run the command, replacing <email> with the service email address:
```sh
ssh-keygen -t ed25519 -C "<email>"
```

## 3. Add the SSH Key to the ssh-agent

Start the ssh-agent:
```sh
eval "$(ssh-agent -s)"
```

Add the SSH key:
```sh
ssh-add ~/.ssh/id_ed25519
```

## 4. Copy the Public Key

Copy the public key contents:
```sh
cat ~/.ssh/id_ed25519.pub
```

## 5. Add the SSH Key to GitHub, GitLab etc.

1. Navigate to GitHub → Settings → SSH and GPG keys → New SSH key
2. Paste the copied key into the Key field
3. Provide a descriptive title (e.g., “MacBook Pro”)
4. Click Add SSH key

## 6. Test the Connection

Verify the SSH key:
```sh
ssh -T git@github.com
```
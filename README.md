## Prerequisites
- Ansible installed on the control machine
- SSH key-based access to the target hosts (e.g. `ssh-copy-id user@host`)
- Hosts reachable over Tailscale


## Workstation setup (SSH agent + Ansible)

Ansible can't prompt for an SSH key passphrase, so the key has to be loaded
into a long-running `ssh-agent` first. Shell: fish.

### One-time setup

1. Enable the systemd user agent:

   ```fish
   systemctl --user enable --now ssh-agent.service
   ```

   (If the unit isn't found, try `ssh-agent.socket`.)

2. Point fish at the agent socket (universal variable, persists across sessions):

   ```fish
   set -Ux SSH_AUTH_SOCK $XDG_RUNTIME_DIR/ssh-agent.socket
   ```

3. Load keys into the agent automatically on first use. Add to `~/.ssh/config`:

   ```
   Host *
       AddKeysToAgent yes
   ```

4. After a login or reboot, run one plain `ssh pepis@gensou` and enter the
   passphrase once. After that, Ansible works in any terminal.

### Running playbooks

```fish
ansible-playbook playbooks/first.yaml --ask-become-pass
```

`--ask-become-pass` (`-K`) is the sudo password. It does not cover SSH login.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Permission denied (publickey,password)` / `ssh_askpass: No such file` | Key not loaded in agent | `ssh-add -l`, then `ssh pepis@gensou` to load it |
| `Could not open a connection to your authentication agent` | `SSH_AUTH_SOCK` unset or agent not running | Check `echo $SSH_AUTH_SOCK` and `systemctl --user status ssh-agent` |
| `sudo: interactive authentication is required` / `No start of json char found` | Sudo needs a password | Add `-K`, or set up NOPASSWD sudo for the Ansible user |
| Python interpreter discovery warning | Harmless | Optionally set `ansible_python_interpreter` in inventory |

### Quick checks

```fish
echo $SSH_AUTH_SOCK     # should be $XDG_RUNTIME_DIR/ssh-agent.socket
ssh-add -l              # should list your ed25519 key
ssh pepis@gensou        # should log in without prompting
```

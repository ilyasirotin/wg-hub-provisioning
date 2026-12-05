# Manual steps before the first run

The playbook does everything else (see README). On a fresh Debian 13
server only one step is manual: creating the service account. Ansible
maintains its sudoers entry but never creates the account itself.

## Service account

As `root`, on the server's public address (port 22 temporarily open in
the provider's cloud firewall):

```bash
adduser ops
usermod -aG sudo ops
mkdir -p /home/ops/.ssh
cp ~/.ssh/authorized_keys /home/ops/.ssh/
chown -R ops:ops /home/ops/.ssh
chmod 700 /home/ops/.ssh
chmod 600 /home/ops/.ssh/authorized_keys
echo 'ops ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/ops
chmod 0440 /etc/sudoers.d/ops
```

Reconnect as `ops` and make sure `sudo` works before running the
playbook:

```bash
ssh ops@<public-ip> sudo true
```

# Ansible node setup

Provisions a new Linux node for the Docker Swarm infrastructure in this
repository:

- creates a swap file first (default 2G, `vm.swappiness=10`) so package
  installs do not get OOM-killed on low-memory nodes
- installs Docker CE on a supported RHEL-family distribution
- adds `docker_engine_users` (default `almalinux`) to the `docker` group so
  those users can run docker without sudo. Group membership grants
  root-equivalent control of the host through the Docker daemon with no sudo
  password; set `docker_engine_users: []` to skip group membership entirely
- initializes a new Swarm or joins an existing one
- applies Swarm node labels
- installs, enables, and configures `firewalld`, restricting Swarm ports to a
  configured private interface (or keeping them local-only on single-node
  clusters) and opening published ports separately
- hardens sshd with a managed block at the top of the main `sshd_config`,
  before the `sshd_config.d` Include, so the values win sshd's
  first-obtained-value rule over every drop-in - including RHEL's stock
  `50-redhat.conf` with its `X11Forwarding yes` (key-only login,
  `PermitRootLogin no`, `MaxAuthTries`, session limits), validated with
  `sshd -t` and `sshd -T` and rolled back automatically if it does not take
  effect
- installs `fail2ban` from EPEL with an `sshd` jail that bans through firewalld
- writes `/etc/systemd/journald.conf.d/99-persistent.conf` so journald logs
  survive reboots; a volatile journal lost the causal window of the nat DOCKER
  chain incident
- optionally deploys or updates the existing
  [compose.portainer.yml](../compose.portainer.yml) when `portainer_deploy` is
  true

The ssh hardening verification has a documented scope: `sshd -T` proves the
effective settings for the global, root, and Ansible login-user contexts, and a
static scan of the main `sshd_config` and the `sshd_config.d` drop-ins rejects
hardening directives inside `Match` blocks. Files pulled in through other
`Include` directives are not statically scanned, and `Match` overrides for
users other than root and the login user are not verified - audit those
manually with `sshd -T -C user=<name>` if you use them.

The playbook does not deploy the infra or monitoring stacks, and it does not
render `.env` or create Docker secrets. It is intended for new nodes: the Docker
role renders `/etc/docker/daemon.json` from `docker_engine_daemon_options` and
replaces the existing file rather than merging it, so registry or networking
settings already in that file are lost unless they are included in the
variables. Set `docker_engine_manage_daemon_config: false` to leave the file
untouched. If the rendered file differs, Docker is restarted.

## Prerequisites

- Ansible with Python 3 on the control node.
- SSH access to the target nodes. Both plays run with `become: true`, so the SSH
  user needs root or sudo privileges; add `-K` to the playbook commands when
  sudo requires a password.
- AlmaLinux/RHEL/Rocky/CentOS 8, 9, or 10. Docker CE repository support must be
  verified before extending `docker_engine_supported_major_versions`.
- A private-network interface shared by the Swarm nodes **on multi-node
  clusters**. When `firewall_manage` is true (the default), the playbook
  installs, starts, and enables `firewalld`; set `firewall_swarm_interface` to
  that interface on each node and the playbook assigns it to the `internal`
  zone and opens `2377/tcp`, `7946/tcp`, `7946/udp`, and `4789/udp` there.
  On a single-node cluster leave `firewall_swarm_interface` empty: firewalld
  unconditionally accepts loopback traffic and a one-node cluster only talks
  to itself, so the Swarm ports stay local-only and are not opened on any
  interface. Join runs fail without an interface - set it before adding a
  second node. Portainer's `9443/tcp` is opened separately
  in the `public` zone, and the `ssh` service stays allowed in `public` so a
  standard sshd remains reachable after firewalld starts; add any non-standard
  sshd port to `firewall_extra_ports` as well. Add `80/tcp` and `443/tcp` to
  `firewall_extra_ports` when Traefik runs on the node.
- Outbound HTTPS access to `dl.fedoraproject.org` for the first provisioning
  run: `fail2ban` is not in the base repositories, so the playbook downloads the
  EPEL release package from Fedora. Set `fail2ban_install_epel: false` if EPEL
  is configured another way, and add control-node, VPN, or office sources to
  `fail2ban_ignoreip` so administrative SSH cannot ban itself.
- Regular-user SSH access on every node: the playbook disables password
  authentication and prohibits root login entirely
  (`ssh_hardening_permit_root_login: no`, keys included), so inventory must
  connect as a non-root user with sudo. See
  [Create the initial almalinux user](#create-the-initial-almalinux-user) for a
  ready-to-use `almalinux` account with password sudo. The hardening block is
  validated and rolled back if invalid or ineffective, but that cannot undo a
  running daemon that rejects your authentication method - set
  `ssh_hardening_password_authentication: true` on hosts that still need
  password logins, or raise `ssh_hardening_permit_root_login` per host if root
  access is genuinely required.

Docker manages iptables rules for published container ports, but it does not
open `firewalld` for Swarm control and overlay traffic. When the playbook
manages `firewalld` on a multi-node cluster, set `firewall_swarm_interface` to
the private interface (leave it empty for single-node clusters), or
set `firewall_manage: false` to manage rules outside Ansible; then restrict
Swarm ports to the private network and configure published-port rules
externally. If external management leaves firewalld stopped, also override
`fail2ban_banaction`: the default (`firewallcmd-multiport`) applies bans
through firewalld, so switch to an action that does not depend on it (for
example `iptables-multiport`) or set `fail2ban_manage: false`.
The interface binding moves that
interface into firewalld's `internal` zone; published ports remain in `public`.
The `internal` zone trusts the network and applies all of that zone's default
and locally configured rules, not just the Swarm ports listed above. Use only
an interface connected to the trusted private network.

## Install the collection

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
```

## Configure the inventory

```bash
cp inventory.example.yml inventory.yml
cp group_vars/all.yml.example group_vars/all.yml
```

`inventory.yml` and `group_vars/all.yml` are ignored by git. Replace the example
addresses and labels.

- `new_nodes` contains the hosts provisioned by this run.
- `swarm_managers` is used to deploy Portainer once. For a worker-only run, keep
  an existing manager in this group and leave it out of `new_nodes`. The
  existing manager is not provisioned by this run; before joining a worker,
  verify that its private-interface Swarm firewall rules are already present,
  or create equivalent rules externally. If it was provisioned as single-node,
  temporarily add the manager to `new_nodes`, set `firewall_swarm_interface`,
  and run `ansible-playbook node-setup.yml --limit <manager> --tags firewall`
  (the firewall role only runs on `new_nodes`), then remove the manager from
  `new_nodes` again; setting `firewall_swarm_interface` only on the worker run
  is not enough.
- `swarm_role` must be `init`, `join_manager`, or `join_worker`.
- `swarm_node_labels` is a map applied with `docker node update --label-add`.
  Use string values such as `"true"` to match the compose placement
  constraints.

## Create the join token file

Only `join_manager` and `join_worker` need a token.

```bash
cp secrets/swarm.yml.example secrets/swarm.yml
chmod 600 secrets/swarm.yml
```

Set `swarm_join_token` in `secrets/swarm.yml`. Get it from an existing manager
and use the token type that matches `swarm_role`:

```bash
docker swarm join-token worker -q
# or
docker swarm join-token manager -q
```

`swarm_manager_addr` belongs in `group_vars/all.yml`; use the manager's
private-network host without `:2377`. It must match the manager's
`--advertise-addr`: the playbook verifies membership against it, and a node
already in another Swarm fails with an error instead of joining silently.

## Create the initial almalinux user

The playbook does not create users. The example inventory connects as
`ansible_user: almalinux`, so provision that account on each new node before
the first run. Obtain a root shell first: a cloud-init user session may not be
root, and the commands below require privilege. Use the provider's root console
or serial console, or escalate from the cloud-init user with `sudo -i`:

```bash
useradd -m -G wheel almalinux
passwd almalinux
echo '%wheel ALL=(ALL) ALL' | tee /etc/sudoers.d/wheel
chmod 0440 /etc/sudoers.d/wheel
visudo -c
```

RHEL-family images ship the `%wheel` rule commented out in `/etc/sudoers`, so
`-G wheel` alone grants no sudo rights; the validated drop-in enables sudo with
a password without editing the main file (sudoers.d file names must not contain
`.` or `~`). The sudo password is independent of SSH authentication: sudo
prompts for it on `sudo` even when you logged in with a key.

Install the control node's public key next, before the playbook's hardening
disables password logins. From the control node, while the fresh image's sshd
still accepts passwords for the new account:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub almalinux@<host>
```

If password SSH is unavailable, append the key from the existing session on
the node instead (paste the contents of the control node's `.pub` file):

```bash
install -d -m 700 -o almalinux -g almalinux /home/almalinux/.ssh
echo '<control-node public key>' >> /home/almalinux/.ssh/authorized_keys
chown almalinux:almalinux /home/almalinux/.ssh/authorized_keys
chmod 600 /home/almalinux/.ssh/authorized_keys
```

Verify `ssh almalinux@<host>` from the control node before the first playbook
run: the key must match the private key named by `ansible_ssh_private_key_file`
in the inventory (the example uses `~/.ssh/id_ed25519`), and hardening keeps
`PubkeyAuthentication` enabled, so this key remains the login method after the
run.

Docker access needs no extra step: the `docker_engine` role appends
`docker_engine_users` (default: `almalinux`) to the `docker` group. Membership
applies to new login sessions, so log out and back in after the first run
before running `docker` without sudo.

### Allow password SSH logins (optional)

Hardening defaults to key-only login
(`ssh_hardening_password_authentication: false`). To let `almalinux` log in
with a password, set the variable before the run - per host in
`inventory.yml` or for every host in `group_vars/all.yml` - and re-apply the
ssh role:

```bash
cd ansible
ansible-playbook node-setup.yml --limit <host> --tags ssh
```

Keep an existing session open while testing the new authentication method:
the hardening block is rolled back on validation failure, but a rollback
cannot restore an authentication method the running daemon already rejected.
Root login stays prohibited (`ssh_hardening_permit_root_login: no`) regardless
of this setting, and fail2ban keeps banning repeated password failures - add
your control-node, VPN, or office addresses to `fail2ban_ignoreip` first.

## Bootstrap the first manager

```bash
cd ansible
ansible-playbook node-setup.yml --limit node1
```

This installs Docker, initializes Swarm, and applies the manager labels.
Portainer is deployed only when `portainer_deploy` is true. After it finishes,
put a worker token into `secrets/swarm.yml`.

## Add workers or managers

Run joins one role at a time, with a token that matches that role. A manager
token joins the target as a manager, so do not share one `swarm_join_token`
across a mixed set of managers and workers. Join workers with a worker token:

```bash
cd ansible
ansible-playbook node-setup.yml \
  -e @secrets/swarm.yml \
  --limit node2
```

Join additional managers with a manager token in `secrets/swarm.yml` and a run
limited to those hosts:

```bash
ansible-playbook node-setup.yml \
  -e @secrets/swarm.yml \
  --limit <new-manager>
```

For a worker node with labels, `swarm_label_delegate` must name an existing
manager that is present in the inventory. Label updates are delegated there
because `docker node update` only works on managers.

Portainer runs only when `portainer_deploy` is true and the first manager listed
in `swarm_managers` is in the play; otherwise Portainer is not touched. The
first listed manager must be the one that holds the `portainer_data` volume
when preserving existing data, because the volume is node-local and the role
does not move it. On a fresh Swarm, no manager holds `portainer_data` before
the first deployment; the first listed manager becomes the volume holder. Set
`portainer=true` on that manager before deploying. On an existing multi-manager
Swarm, if the first manager retains `swarm_role: init`, a full provisioning run
containing it must set `swarm_expected_cluster_id` to the existing `Cluster.ID`
(readable with `docker info --format '{{.Swarm.Cluster.ID}}'`); otherwise its
identity assertion fails before Portainer labeling. Alternatively, run on a
manager `docker node update --label-add portainer=true <swarm-node>`, where
`<swarm-node>` is the first manager's Swarm node name or ID from `docker node
ls` (the inventory alias may differ; running it on that manager with `self` as
the node also works), and use the Portainer-only `--tags portainer` run below,
which skips provisioning. Setting `swarm_node_labels` in inventory does not apply the label
by itself; run provisioning to apply it, including putting the first manager in
`new_nodes` for that run when using a worker-only inventory, or add the label
directly with `docker node update --label-add portainer=true <node>`. Keep
`portainer=true` on exactly one manager, the one holding `portainer_data`, and
remove the label from every other node before deploying, including any stale
`portainer=true` or `portainer: "true"` entries in `swarm_node_labels`. Removing
a Swarm label is not enough when inventory still contains it; a full
provisioning run would add it again. The role does not add this label
automatically. The deploy fails if the first listed manager is not labeled.

Port `9443` is published through the Swarm routing mesh, so it is reachable on
every node, and the firewall role opens `9443/tcp` in the public zone whenever
`firewall_extra_ports` lists it. Restrict 9443/tcp on every Swarm node in a way
this playbook does not override (keep it out of `firewall_extra_ports` and
manage the rule outside `firewall_manage`), then set `portainer_deploy: true`
and run with the join inputs. A public-zone input rule alone may not block
Docker's Swarm ingress forwarding, so keep the upstream restriction active
during first deployment:

```bash
cd ansible
ansible-playbook node-setup.yml -e @secrets/swarm.yml
```

Running the playbook deploys Portainer; it does not verify ingress access. After
Portainer is running, test `9443/tcp` on every node from a source that should be
allowed and from one that should be denied.

Use a full-inventory run only when `new_nodes` contains a single join role; if it
mixes managers and workers, use the per-role `--limit` runs above so each role
gets its matching token.

Without `-e @secrets/swarm.yml` a full-inventory run fails the join validation
for the example worker and aborts the run (`any_errors_fatal`), so Portainer
never deploys. To deploy or update only Portainer, limit the run to that first
manager and select only the `portainer` tag so the provisioning roles do not
run. If inventory labels are used, apply them first with a provisioning run or
`docker node update`; `--tags portainer` skips provisioning and will fail the
label check if the manager remains unlabeled:

```bash
ansible-playbook node-setup.yml --limit <first-manager> --tags portainer
```

## Configuration reference

| Variable                                | Default                 | Purpose                                                                                                                                       |
| --------------------------------------- | ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `swap_manage`                           | `true`                  | Create the swap file before package installs; set `false` per host to opt out                                                                 |
| `swap_file_path`                        | `/swapfile`             | Location of the swap file                                                                                                                     |
| `swap_file_size`                        | `2G`                    | Initial size; an existing file is never resized                                                                                               |
| `swap_file_create_command`              | `fallocate -l ...`      | Command used to create the file; override where fallocate is unsuitable (e.g. btrfs)                                                          |
| `swap_swappiness`                       | `10`                    | Kernel `vm.swappiness` written to `/etc/sysctl.d/99-swap.conf`                                                                                |
| `swarm_role`                            | none                    | `init`, `join_manager`, or `join_worker`                                                                                                      |
| `swarm_manager_addr`                    | none                    | Existing manager host for joins                                                                                                               |
| `swarm_join_token`                      | none                    | Manager or worker join token, supplied externally                                                                                             |
| `swarm_advertise_addr`                  | primary IPv4            | Address advertised to the cluster; set per host to a private address when the primary IPv4 is not private                                     |
| `swarm_node_labels`                     | `{}`                    | Labels applied to the node                                                                                                                    |
| `swarm_label_delegate`                  | none                    | Existing manager used to label workers                                                                                                        |
| `docker_engine_remove_conflicts`        | `false`                 | Remove Docker-conflicting packages (example file sets `true`)                                                                                 |
| `docker_engine_conflict_packages`       | podman/buildah/runc set | Explicit package list for conflict removal                                                                                                    |
| `docker_engine_manage_daemon_config`    | `true`                  | Render and replace `/etc/docker/daemon.json`; set `false` to leave it untouched                                                               |
| `docker_engine_daemon_options`          | `log-driver: journald`  | Docker daemon JSON options                                                                                                                    |
| `docker_engine_users`                   | `[almalinux]`           | Existing users appended to the `docker` group (root-equivalent access); the role fails if a listed user does not exist; `[]` skips membership |
| `firewall_manage`                       | `true`                  | Install, start, and configure `firewalld`; set `false` to manage rules outside Ansible                                                        |
| `firewall_swarm_interface`              | empty                   | Private interface for Swarm ports; empty = skip adding Swarm rules (existing firewalld rules may still expose those ports)                    |
| `firewall_swarm_zone`                   | `internal`              | Zone for Swarm-only ports                                                                                                                     |
| `firewall_public_zone`                  | `public`                | Zone for published ports                                                                                                                      |
| `firewall_packages`                     | `[firewalld]`           | Packages installed when managing the firewall                                                                                                 |
| `firewall_allow_ssh`                    | `true`                  | Keep the `ssh` service allowed in the public zone                                                                                             |
| `firewall_extra_ports`                  | `9443/tcp`              | Additional published ports                                                                                                                    |
| `ssh_hardening_manage`                  | `true`                  | Render the sshd hardening block; set `false` to leave sshd untouched                                                                          |
| `ssh_hardening_config_path`             | `/etc/ssh/sshd_config`  | Target file; the hardening block is inserted at the top                                                                                       |
| `ssh_hardening_password_authentication` | `false`                 | Allow password logins; set `true` on hosts without key access                                                                                 |
| `ssh_hardening_permit_root_login`       | `no`                    | Root login disabled entirely (keys included); inventory needs a regular sudo user                                                             |
| `ssh_hardening_max_auth_tries`          | `3`                     | Authentication attempts per connection before disconnect                                                                                      |
| `ssh_hardening_client_alive_interval`   | `300`                   | Idle-session probe interval; with the count, drops dead sessions after 10 minutes                                                             |
| `ssh_hardening_extra_options`           | `{}`                    | Additional directive/value pairs appended to the hardening block                                                                              |
| `fail2ban_manage`                       | `true`                  | Install and configure fail2ban; set `false` through the role's `when` in the playbook                                                         |
| `fail2ban_install_epel`                 | `true`                  | Download the EPEL release package when fail2ban is missing                                                                                    |
| `fail2ban_epel_url`                     | Fedora latest-N rpm     | Source of the EPEL release package                                                                                                            |
| `fail2ban_epel_gpg_key_url`             | Fedora EPEL key         | Signing key imported before the release package is installed                                                                                  |
| `fail2ban_bantime`                      | `10m`                   | Ban duration for the sshd jail                                                                                                                |
| `fail2ban_findtime`                     | `10m`                   | Window in which failures count                                                                                                                |
| `fail2ban_maxretry`                     | `5`                     | Failures before a ban                                                                                                                         |
| `fail2ban_banaction`                    | `firewallcmd-multiport` | How bans are applied (firewalld direct rules)                                                                                                 |
| `fail2ban_ssh_port`                     | `22`                    | Port watched by the sshd jail                                                                                                                 |
| `fail2ban_ignoreip`                     | localhost ranges        | Sources exempt from banning                                                                                                                   |
| `portainer_deploy`                      | `false`                 | Deploy or update Portainer                                                                                                                    |
| `portainer_stack_name`                  | `portainer`             | Docker stack name                                                                                                                             |
| `journald_manage`                       | `true`                  | Write the persistent-journald drop-in; `false` leaves journald untouched                                                                      |
| `journald_storage`                      | `persistent`            | `Storage=` value in `/etc/systemd/journald.conf.d/99-persistent.conf`                                                                         |

`group_vars/all.yml.example` sets `docker_engine_remove_conflicts: true`, so
copying the example enables removal of the listed conflicting packages on hosts
without Docker CE.

The root `.gitignore` excludes `inventory.yml`, `group_vars/all.yml`, join
tokens, and retry files.

## Validation

On the control node:

```bash
cd ansible
ansible-playbook --syntax-check -i inventory.example.yml node-setup.yml
ansible-lint node-setup.yml roles/
```

On a provisioned node, run the Docker commands with `sudo` or as a user in the
`docker` group so the Docker socket is accessible:

```bash
swapon --show
sysctl vm.swappiness
grep -w swap /etc/fstab
sudo sshd -t
sudo sshd -T | grep -E '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|maxauthtries)'
sudo docker version
sudo docker info
firewall-cmd --state
firewall-cmd --get-active-zones
firewall-cmd --zone=internal --list-ports
firewall-cmd --zone=public --list-ports
systemctl is-enabled firewalld fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

`fail2ban-client status sshd` shows the jail's current failures and banned
addresses; if it reports that the jail does not exist, inspect
`journalctl -u fail2ban` for backend or filter errors.

Verify persistent journald on a provisioned node:

```bash
# The drop-in must contain the [Journal] section and Storage=persistent.
sudo cat /etc/systemd/journald.conf.d/99-persistent.conf

# Journal files must live on disk under /var/log/journal.
sudo ls /var/log/journal
sudo journalctl --disk-usage

# A fresh entry must be written to the persistent journal. Query the on-disk
# directory explicitly so a volatile /run/log/journal cannot satisfy the check.
sudo logger -t journald-check "persistent journal verification $(date +%s)"
sudo journalctl --directory=/var/log/journal -t journald-check -n 1 --no-pager
```

Before rebooting, record the current boot ID where it will survive the reboot:

```bash
sudo tr -d '-' < /proc/sys/kernel/random/boot_id | sudo tee /root/pre-reboot-boot-id
```

After the reboot, query the journal by that exact boot ID:

```bash
sudo journalctl --list-boots
sudo journalctl --boot="$(sudo cat /root/pre-reboot-boot-id)" -n 1 --no-pager
```

If a provisioning run fails while restarting journald, the drop-in is already
on disk but journald keeps its old configuration; a later run sees no template
change and does not retry the restart. Apply it manually before continuing:

```bash
sudo systemctl restart systemd-journald
sudo journalctl --flush
```

Cluster commands must run on a manager; they fail on workers:

```bash
sudo docker node ls
sudo docker node inspect self
sudo docker stack services portainer
```

`portainer` is the default stack name; replace it with your configured
`portainer_stack_name`. When `portainer_deploy` is false the role skips a new
deployment; an existing stack is not removed and may still be running.

To inspect a worker, run `docker node inspect <worker-name-or-id>` on a manager.

Runtime verification requires a real target host. The repository checks only
syntax and lint unless a host is available.

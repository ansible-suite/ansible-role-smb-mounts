# smb_mounts

1. [Overview](#overview)
1. [Requirements](#requirements)
1. [Example `requirements.yml` for Ansible site](#example-requirementsyml-for-ansible-site)
1. [Encrypt the password with Ansible Vault](#encrypt-the-password-with-ansible-vault)
1. [Example playbook](#example-playbook)
1. [Example `group_vars`](#example-group_vars)
     * [For Server-like](#for-server-like)
     * [For Workstation](#for-workstation)
1. [Default variables](#default-variables)
1. [Development](#development)
1. [License](#license)

# Role: ansible-suite.smb_mounts

## Overview

This role configures SMB/CIFS shares on Debian-based systems. It:

- installs `cifs-utils`,
- creates access groups and adds the allowed users to them,
- stores the credentials of each share in `/etc/samba/credentials/<name>.cred`,
  readable only by `root`,
- creates the mount points,
- adds the shares to `/etc/fstab`.

The role does **not** mount the shares immediately, it only configures them in
`/etc/fstab`.

Two mount modes are available, selected by `smb_mount_mode`:

- `server_like` mounts the shares at boot, after `networking.service`,
- `workstation` does not mount the shares automatically (`noauto`).

## Requirements

This role requires the `ansible.posix` collection for the mount module. It is listed in
`meta/requirements.yml`. Installing the role does not install the collection, so
install it separately or add it to your `requirements.yml`.

```bash
ansible-galaxy collection install ansible.posix
```

The role uses `apt`, so it works only on Debian-based systems.

## Example `requirements.yml` for Ansible site

```yaml
---
roles:
  - name: ansible-suite.smb_mounts
    src: git+https://github.com/ansible-suite/ansible-role-smb-mounts.git

collections:
  - name: ansible.posix
```

Install both with `ansible-galaxy install -r requirements.yml`.

## Encrypt the password with Ansible Vault

```bash
ansible-vault encrypt_string 'SecretPassword123' --name 'password'
```

Generated output can be used in the `password` field of the `smb_shares` variable.

## Example playbook

Replace the server, share and the shortened vault string with real values.

```yaml
---
- hosts: all
  become: true
  vars:
    smb_shares:
      - name: "backup_nas"
        mount_point: "/mnt/backup"
        share_path: "//192.168.1.100/Backup"
        username: "backup_user"
        password: !vault |
          $ANSIBLE_VAULT;1.1;AES256
          36393661...
  roles:
    - ansible-suite.smb_mounts
```

## Example `group_vars`

### For Server-like

This example is for a server-like environment where the SMB shares are mounted with specific permissions and access controls.

```yaml
smb_mount_mode: server_like

smb_shares:
  - name: "backup_nas"
    mount_point: "/mnt/backup"
    share_path: "//192.168.1.100/Backup"
    username: "backup_user"
    password: !vault |
      $ANSIBLE_VAULT;1.1;AES256
      36393661...
    uid: "root"
    gid: "root"
    dir_mode: "0755"
    file_mode: "0644"
    # allowed_users is omitted here. Only root can write, others can only read.

  - name: "media_share"
    domain: "MYDOMAIN"
    mount_point: "/mnt/media"
    share_path: "//192.168.1.100/Media"
    username: "media_user"
    password: !vault |
      $ANSIBLE_VAULT;1.1;AES256
      66393661...
    uid: "root"
    gid: "media_share_users"
    dir_mode: "0770"
    file_mode: "0660"
    allowed_users:
      - alice
      - bob
```

### For Workstation

```yaml
---
smb_mount_mode: workstation

smb_shares:
  - name: "backup_nas"
    mount_point: "/mnt/backup"
    share_path: "//192.168.1.100/Backup"
    username: "backup_user"
    password: !vault |
      $ANSIBLE_VAULT;1.1;AES256
      36393661...
    uid: "root"
    gid: "root"
    dir_mode: "0755"
    file_mode: "0644"
    # allowed_users is omitted here. Only root can write, others can only read.

  - name: "media_share"
    domain: "MYDOMAIN"
    mount_point: "/mnt/media"
    share_path: "//192.168.1.100/Media"
    username: "media_user"
    password: !vault |
      $ANSIBLE_VAULT;1.1;AES256
      66393661...
    uid: "root"
    gid: "media_share_users"
    dir_mode: "0770"
    file_mode: "0660"
    allowed_users:
      - alice
      - bob
```


## Default variables

#### smb_mount_mode
**String**. Mount mode, a key of `smb_mode_opts` (`server_like` or `workstation`).

``` yml
smb_mount_mode: server_like
```

#### smb_mode_opts
**Dictionary**. Mount options added to `/etc/fstab` for each mount mode.

``` yml
smb_mode_opts:
  server_like:
    - _netdev
    - nofail
    - x-systemd.requires=networking.service
    - x-systemd.after=networking.service

  workstation:
    - _netdev
    - noauto
```

#### smb_shares
**List**. SMB shares to configure. Each item can contain:

- `name` (required): unique name of the share and its credentials file.
- `mount_point` (required): local directory where the share is mounted.
- `share_path` (required): path to the share, e.g. `//server/share`.
- `username` (required): user name for SMB authentication.
- `password` (required): password, preferably encrypted with Ansible Vault.
- `domain`: Windows domain, `WORKGROUP` if not set.
- `uid`: owner of the mounted files, `0` if not set.
- `gid`: group of the mounted files, `0` if not set. A group name other than
  `root` is created if `group` is not set. A numeric group is not created.
- `group`: group name, takes precedence over `gid`. It is created unless it is `root`.
- `group_id`: GID of the created group, used when `gid` is not numeric.
- `allowed_users`: local users added to the group. Requires `group` or `gid`.
  Skipped in check mode.
- `mount_mode`: permissions of the mount point directory, `0755` if not set.
- `dir_mode`: permissions of directories on the share, `0755` if not set.
- `file_mode`: permissions of files on the share, `0644` if not set.
- `extra_opts`: list of additional mount options.

``` yml
smb_shares: []
```


## Development

README.md is **not generated manually**. It is assembled from `docs/*.md` and
comments in `defaults/main.yml` (and `vars/*.yml`):

```bash
make        # help
make doc    # regenerate README.md
make lint   # ansible-lint + yamllint
```

The following rules apply to `defaults/main.yml` and `vars/`:
- Code comments must be in English.
- Give every variable its own block, the easiest approach is to copy
  an existing variable block.
- Write documentation in the comment above the variable. Manually maintained
  sections of the README are in `docs/` (`00`–`02`, `70`–`80`).


## License

[MIT](LICENSE)


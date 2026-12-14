user
====

Configure system and normal groups and users. This role configures the following. Groups are created before users.

* Creates or removes groups.
* Creates user and user group.
* Disable or removes a user.
* Set user SSH `authorized_keys`.
  * Where user access from.
  * What abilities can be performed.
* Optional set UID and GID.

Version
-------

* `4.0.1` --- Added support for ansible 2.22
* `4.0.0` --- Added support for ubuntu 26.04, removed support for ubuntu 20.04
* `3.1.1` --- Updated molecule test setup
* `3.1.0` --- Added support for RHEL10. The role now supports os_family = redhat.
* `3.0.2` --- Move testing to Ansible Molecule
* `3.0.1` --- Make `exclusive` an option, not hardcoded.
* `3.0.0` --- Add Ansible-core 2.16. Removed support for Ubuntu xenial and bionic
* `2.2.0` --- added support for Ubuntu 24.04
* `2.1.0` --- added `password_nolock`, for situations we're not changing password
* `2.0.1` --- bug fix, ansible-lint
* `2.0.0` --- updated to ansible 2.12.9
* `1.7.0` --- added RHEL9 and CentOS Stream 8 support
* `1.6.2` --- removed extra slashes in `authorized_keys` when using `allow_ips`
* `1.6.1` --- bugfix
* `1.6.0` --- added Jammy Removed CentOS8
* `1.5.0` --- added RHEL8 Removed CentOS6 and Ubuntu 14.04
* `1.4.0` --- added option for creating and removing arbitrary groups
* `1.3.0` --- remove ubuntu precise from testing
* `1.2.0` --- updated with ubuntu focal
* `1.1.6` --- tested with Ansible 2.9.11
* `1.1.5` --- prepare for github
* `1.1.4` --- do not try to remove sudoers file in `check_mode`
* `1.1.3` --- fixed unnecessary password updates
* `1.1.2` --- default to hard coded `/bin/bash` if `shell` is undefined
* `1.1.1` --- remove unused issue tracker from meta
* `1.1.0` --- set `user_default_restrict` to an empty string
* `1.0.0` --- initial version
* `master` --- latest development version

Requirements
------------

This role supports

* RedHat Based OS, version 8,9,10
* Ubuntu 22.04, 24.04, 26.04
* CentOS 7
* CentOS Stream 8

Role Variables
--------------

* `user_default_allow_ips` --- list of source ip addresses, default `[]`
* `user_default_restrict` --- comma separated string with restrictions for login, default `""`. Available restrictions
    * `agent-forwarding` --- allow forward SSH agent
    * `port-forwarding` --- allow port forwarding
    * `pty` --- allow tty
    * `restrict` --- limit all, always use first
    * `X11-forwarding` --- allow X forwarding
    * See other options with `man sshd`
* `user_groups` --- list of dicts with all groups, default `[]`. Dict elements is defined as following
    * `enabled` --- is the group enabled or not, default `false`
    * `gid` --- GID value as integer, default auto generate
    * `group` --- Linux group name, __required__
    * `system` --- is the group a system grou, default `false`
* `user_users` --- list of dicts with all users, default `[]`. Dict list elements is defined as following
    * `allow_ips` --- list of source ip addresses, default `user_default_allow_ips`
    * `comment` --- user GECOS, default `""`
    * `create_home` --- create home directory, default `true`
    * `enabled` --- is the user enabled or not, default `false`
    * `enable_sudo_password` --- enable password check on sudo - use with `sudo`, default `false`
    * `gid` --- GID value as integer, default auto generate
    * `groups` --- list of extra groups for the user, default `[]`
    * `group` --- users main group, default username
    * `key` --- file with one ssh key on each line, default `''`
    * `exclusive` --- remove ssh keys not listed here, default `true`
    * `password` --- set password hash for user - create new password with `mkpasswd -m sha512crypt`, default not set
    * `password_nolock` --- don't lock password even if it is empty or not defined, default `false`
    * `remove` --- remove user files when `enabled == false`, default `false`
    * `restrict` --- subset of restrictions, default `user_default_restrict`
    * `shell` --- set user default shell, default `bash`
    * `sudo` --- enable password less sudo for user, default `false`
    * `system` --- is user a system user, default `false`
    * `uid` --- UID value as integer, default auto generate
    * `user` --- Linux user name, __required__

Dependencies
------------

None

Example Playbook
----------------

Variables are kept in the `host_vars` or `group_vars` folder usually. Defining everything in playbook is not recommended. This is just an example.

    - hosts: servers
      vars:
      roles: user
      user_default_allow_ips:
        - 0.0.0.0/0
      user_default_restrict: restrict,pty
      user_groups:
        - group: g1
          enabled: true
        - group: g2
          system: true
          enabled: true
        - group: g3
          gid: 4000
          enabled: true
      user_users:
        - user: sysuser1
          create_home: false
          enabled: true
          system: true
        - user: sysuser2
          create_home: true
          enabled: true
          system: true
        - user: user1
          comment: User Name,Building and room or contact person,Office Phone,Home Phone,Email
          enabled: true
        - user: user1
          enabled: false
          remove: true
        - user: user2
          comment: User Name,Building and room or contact person,Office Phone,Home Phone,Email
          enabled: true
          group: usergroup2
          groups:
            - adm
            - users
          gid: 2000
          uid: 2000
          allow_ips:
            - 10.0.0.0/8
            - 192.168.1.0/24
          key: |
            ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIHkCVF05JvfkrfOOESivOxV4N8+A/EMEkF7/nCQMRoQg
            ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINy/2ldIkVhcgUAF3XkMyjfhXxuMHn0yK/1vqJwXFiue
          exclusive: true
          shell: /bin/sh
          restrict: restrict,X11-forwarding,pty
          # password 'user2'
          password: $6$W7eiMn9W7lWln0ea$H7Ys/saS9vPt4ng.dKQeExzbR8tFTIOn/MZ.C7HmVCsL..5SDHgnX4lvAE6JjQjCou2fcUPgkwQ1qInySeoMp.
          sudo: true
          enable_sudo_password: true
        - user: user3
          enabled: true
          key: |
            ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMFqjOZQuNPahtMmEWocMpW1oN7sukT+PmcWSqFdmSaj
          sudo: true

### Add custom values in recipe

Append to default lists in `group_vars` or `host_vars`.

#### Append to list element

* In `group_vars` or `host_vars`.
    ```
    user_users_custom:
      - user: user4
        key: |
          ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINWIFe749/NkJcpEW1H8DtUJrnbNdvexBPiEeXyp6/uY
        enabled: true
    ```
* In playbook, merge defaults with your custom values.
    ```
    pre_tasks:
      - name: add custom user_users
        set_fact:
          user_users: '{{ user_users + user_users_custom|default([]) }}'
    ```

Testing
-------

Testing is done using Ansible Molecule. It uses our libvirt-provision role as backend.

Testing is done on Almalinux and Ubuntu.

To run test:

```bash
molecule test
```

To run test step by step run:

```bash
molecule create
molecule converge
molecule idempotence
molecule verify
molecule destroy
```

License
-------

GPLv2

Author Information
------------------

Created 2020 by IT Infrastructure at MET Norway
Contactpoint: [IT Infrastructure Basis Team](mailto:it-is-basis@met.no)

###### set vim: spell spelllang=en:

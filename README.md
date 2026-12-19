apt_source
==========
[![Ansible Lint](https://github.com/oxivanisher/role-apt_source/actions/workflows/ansible-lint.yml/badge.svg)](https://github.com/oxivanisher/role-apt_source/actions/workflows/ansible-lint.yml)

This role configures the mirror for apt sources for Debian and Ubuntu based systems on x86 and also arm for Raspberry Pi.

Role Variables
--------------

| Name                               | Comment                                  | Default value                        |
| ---------------------------------- | ---------------------------------------- | ------------------------------------ |
| apt_source_debian_source_mirror    | The mirror URL for Debian to be used     | `http://mirror.init7.net/debian`     |
| apt_source_ubuntu_source_mirror    | The mirror URL for Ubuntu to be used     | `http://mirror.init7.net/ubuntu`     |
| apt_source_linuxmint_source_mirror | The mirror URL for Linux Mint to be used | `https://mirror.init7.net/linuxmint` |
| apt_source_manage_linuxmint        | Manage the Linux Mint repository file (`official-package-repositories`). Set to `false` to keep changes made via Software Sources | `true` |

Dependencies
------------

None

Example Playbook
----------------
```yaml
- name: Debian clients
  hosts: debian
  roles:
    - role: oxivanisher.linux_base.apt_source
```

License
-------

BSD

Author Information
------------------

This role is part of the [oxivanisher.linux_base](https://galaxy.ansible.com/ui/repo/published/oxivanisher/linux_base/) collection, and the source for that is located on [github](https://github.com/oxivanisher/collection-linux_base).

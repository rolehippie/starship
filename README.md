# starship

[![Source Code](https://img.shields.io/badge/github-source%20code-blue?logo=github&logoColor=white)](https://github.com/rolehippie/starship)
[![General Workflow](https://github.com/rolehippie/starship/actions/workflows/general.yml/badge.svg)](https://github.com/rolehippie/starship/actions/workflows/general.yml)
[![Readme Workflow](https://github.com/rolehippie/starship/actions/workflows/docs.yml/badge.svg)](https://github.com/rolehippie/starship/actions/workflows/docs.yml)
[![Galaxy Workflow](https://github.com/rolehippie/starship/actions/workflows/galaxy.yml/badge.svg)](https://github.com/rolehippie/starship/actions/workflows/galaxy.yml)
[![License: Apache-2.0](https://img.shields.io/github/license/rolehippie/starship)](https://github.com/rolehippie/starship/blob/master/LICENSE)
[![Ansible Role](https://img.shields.io/badge/role-rolehippie.starship-blue)](https://galaxy.ansible.com/rolehippie/starship)

Ansible role to install starship shell prompt.

## Sponsor

Building and improving this Ansible role have been sponsored by my current and previous employers like **[Cloudpunks GmbH](https://cloudpunks.de)** and **[Proact Deutschland GmbH](https://www.proact.eu)**.

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [starship_arch](#starship_arch)
  - [starship_download](#starship_download)
  - [starship_group](#starship_group)
  - [starship_install_directory](#starship_install_directory)
  - [starship_owner](#starship_owner)
  - [starship_version](#starship_version)
- [Discovered Tags](#discovered-tags)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

- Minimum Ansible version: `2.10`

## Default Variables

### starship_arch

Architecture of the static binary

#### Default value

```YAML
starship_arch: "{{ {'x86_64': 'x86_64-unknown-linux-musl', 'i386': 'i686-unknown-linux-musl', 'i686': 'i686-unknown-linux-musl', 'aarch64': 'aarch64-unknown-linux-musl', 'arm64': 'aarch64-unknown-linux-musl', 'armv6l': 'arm-unknown-linux-musleabihf', 'armv7l': 'arm-unknown-linux-musleabihf', 'riscv64': 'riscv64gc-unknown-linux-musl'}.get(ansible_facts['architecture'], 'x86_64-unknown-linux-musl') }}"
```

### starship_download

URL to the archive of the release to install

#### Default value

```YAML
starship_download: https://github.com/starship/starship/releases/download/v{{ starship_version }}/starship-{{ starship_arch }}.tar.gz
```

### starship_group

Group who will own the binary file

#### Default value

```YAML
starship_group: root
```

### starship_install_directory

Directory in which to install the binary

#### Default value

```YAML
starship_install_directory: /usr/bin
```

### starship_owner

User who will own the binary file

#### Default value

```YAML
starship_owner: root
```

### starship_version

Version of the release to install

#### Default value

```YAML
starship_version: 1.28.0
```

## Discovered Tags

**_starship_**

## Dependencies

- None

## License

Apache-2.0

## Author

[Thomas Boerger](https://github.com/tboerger)

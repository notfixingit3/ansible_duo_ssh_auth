<p align="center">
  <img src=".github/logo.png" alt="ansible_duo_ssh_auth logo" width="180">
</p>

<h1 align="center">Deploy DUO for SSH</h1>

<p align="center">
  <a href="https://github.com/notfixingit3/ansible_duo_ssh_auth/actions/workflows/ci.yml"><img src="https://github.com/notfixingit3/ansible_duo_ssh_auth/actions/workflows/ci.yml/badge.svg" alt="lint"></a>
  <img src="https://img.shields.io/github/last-commit/notfixingit3/ansible_duo_ssh_auth" alt="last commit">
  <img src="https://img.shields.io/badge/Ubuntu-22.04%20%7C%2024.04%20%7C%2026.04-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu 22.04 | 24.04 | 26.04">
  <img src="https://img.shields.io/badge/AlmaLinux-9%20%7C%2010-9cf?logo=almalinux&logoColor=white" alt="AlmaLinux 9 | 10">
  <img src="https://img.shields.io/badge/Amazon%20Linux-2023-FF9900?logo=amazonwebservices&logoColor=white" alt="Amazon Linux 2023">
</p>

Ansible playbook that installs and wires up Duo Security two-factor authentication for SSH logins (publickey + Duo push via keyboard-interactive PAM).

## Note: See extra/README.md 
If you want to first add a user that can bypass duo for future playbook runs  
If you change the username from ansible, make sure you add it to groups with !username

## To install
* Edit hosts file or use your own
* Edit vars/vars.yml and set your information from DUO Application Unix
* Additional settings can be set by editing templates/pam_duo.conf.j2 See: https://duo.com/docs/loginduo#duo-configuration-options
* ansible-playbook -i hosts tasks/main.yml

## Supported
* Ubuntu 22.04 (jammy)
* Ubuntu 24.04 (noble)
* Ubuntu 26.04 (resolute)
* AlmaLinux 9
* AlmaLinux 10
* Amazon Linux 2023

Amazon Linux 2027 is in public preview, but Duo does not publish packages for it yet

x86_64 only, Duo does not publish arm64 packages

## Adding a new release
* Add the version to tasks/subtasks/check_supported.yml
* Add files/sshd_config_<suffix> and files/sshd_<suffix> (copy the closest existing OS and adjust)
* For Ubuntu the apt repo resolves automatically from the release codename
* For RHEL-family add the yum baseurl to the distro facts in tasks/subtasks/install.yml
* Add a platform to molecule/default/molecule.yml

## Testing
Molecule tests run the playbook in Docker containers (Ubuntu 22.04/24.04, AlmaLinux 9/10, Amazon Linux 2023) and verify the Duo package, PAM stack and sshd config

* pipx install molecule
* pipx inject molecule "molecule-plugins[docker]"
* molecule test

On Apple Silicon the containers run under amd64 emulation. The almalinux10 platform needs x86-64-v3, which QEMU does not provide, so it will fail locally unless Rosetta emulation is enabled in Docker Desktop. The full matrix runs in CI on every push.

## Change Log
12/12/2026 - Bump GitHub Actions (checkout v7, setup-python v7)  
11/27/2026 - Add molecule tests and lint CI  
11/27/2026 - Add AlmaLinux 9/10 and Amazon Linux 2023 support  
11/27/2026 - Add 26.04 support, fix 24.04 sshd/pam never being deployed, replace deprecated apt_key  
5/8/2025 - Bump for 24.04  
11/7/2023 - Verified working on DO and Azure  
11/4/2023 - Initial creation  


## Sometimes the lie is easier to live with ~ Tom
